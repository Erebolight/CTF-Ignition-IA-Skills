# Reporte de Penetración — HTB Ignition

- **Objetivo:** ignition.htb (10.129.1.27)
- **Fecha:** 2026-07-14
- **Alcance:** Máquina de laboratorio autorizada (Hack The Box), pentest consentido.
- **Tester:** Javier Mauricio Carrasco Guzman
- **Metodología:** OWASP WSTG (skill `performing-web-application-penetration-test`)

---

## Resumen ejecutivo

La máquina Ignition expone una única aplicación web: una tienda de e-commerce
**Magento 2** sobre nginx. El panel de administración (`/admin`) es accesible
públicamente y la cuenta de administrador utiliza una **contraseña débil**
(`qwerty123`). Como Magento **no aplica bloqueo de cuenta ni límite de intentos**
por defecto, fue posible adivinar la credencial mediante un ataque de fuerza
bruta acotado y obtener acceso administrativo completo a la tienda.

Con acceso al panel se capturó la flag del laboratorio. En un entorno real, este
mismo acceso permitiría manipular pedidos, precios, clientes (PII), y —a través
de las funciones de administración de Magento— escalar a ejecución de código en
el servidor.

**Riesgo global: ALTO.**

---

## Metodología y fases

| Fase | Acción | Evidencia |
|------|--------|-----------|
| Recon puertos | `nmap -p-` → solo 80/tcp | `scans/01_allports.*` |
| Versión servicio | `nmap -sC -sV` → nginx 1.14.2 | `scans/02_port80.*` |
| Fingerprint web | Magento 2 (tema Luma), CSP de e-commerce | `web/fingerprint.txt` |
| Mapeo contenido | `/admin` (200), `/customer/account/login`, `/rest/all/schema` | `web/paths.txt` |
| Auth testing | Fuerza bruta acotada del login admin | `loot/admin_login_attempts.txt` |
| Explotación | Login `admin:qwerty123` → dashboard | `web/dashboard.html` |

---

## Finding WEB-001 — Contraseña débil en el panel de administración de Magento

- **ID:** WEB-001
- **Severidad:** Alta (CVSS 3.1: 8.8 — `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`)
- **URL afectada:** `POST http://ignition.htb/admin/index/index/`
- **Parámetro:** `login[password]`

### Descripción
El panel administrativo de Magento está expuesto en la ruta por defecto
(`/admin`) sin restricción de red ni segundo factor. La cuenta `admin` usa la
contraseña `qwerty123`, que cumple la política mínima de Magento (letras +
números, ≥7 caracteres) pero es trivialmente adivinable. Magento no implementa
bloqueo de cuenta ni rate-limiting por defecto en el login administrativo, lo
que permite ataques de fuerza bruta/diccionario sin obstáculos.

### Pasos de reproducción
1. Obtener un `form_key` y cookie `PHPSESSID` frescos con `GET /admin/`.
2. Enviar `POST /admin/index/index/` con:
   `form_key=<fk>&login[username]=admin&login[password]=qwerty123`
3. La sesión queda autenticada; `GET /admin/admin/dashboard/` devuelve el panel.
4. Verificado con el script `exploits/mag_login.sh`.

### Petición HTTP (resumen)
```
POST /admin/index/index/ HTTP/1.1
Host: ignition.htb
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=<sesion>

form_key=<fk>&login[username]=admin&login[password]=qwerty123
```

### Impacto
Acceso administrativo total a la tienda: gestión de pedidos y clientes (PII),
manipulación de precios/catálogo, y potencial ejecución remota de código en el
servidor a través de funciones de admin de Magento (plantillas, importaciones,
extensiones). En este laboratorio permitió leer la flag:
`797d6c988d9dc5865e010b9410f247e0` (mostrada en el dashboard).

### Remediación
- Establecer una contraseña de administrador larga y aleatoria (gestor de
  contraseñas); rotar todas las credenciales de admin existentes.
- Activar **Captcha** y **bloqueo de cuenta** en el login admin
  (Stores → Configuration → Advanced → Admin → Security).
- Cambiar la URL del admin de la ruta por defecto (`admin`) a una personalizada.
- Restringir el acceso al panel por IP / VPN a nivel de nginx.
- Implementar **2FA** (Magento lo incluye de serie desde 2.4).
- Mantener Magento actualizado.

---

## Finding WEB-002 — Panel de administración expuesto en ruta por defecto

- **ID:** WEB-002
- **Severidad:** Media (CVSS 3.1: 5.3 — `AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`)
- **URL afectada:** `GET http://ignition.htb/admin/`

### Descripción
El backend administrativo es accesible desde Internet en la ruta predecible
`/admin`, sin restricción por IP ni VPN. Esto reduce la barrera para ataques de
fuerza bruta y explotación de CVEs del backend, y facilita la enumeración del
producto/versión.

### Remediación
Cambiar la ruta del admin, restringir por IP/VPN y no exponer el backend a redes
no confiables. (Ver también controles de WEB-001.)

---

## Credenciales y flag obtenidas

| Recurso | Valor |
|---------|-------|
| Admin Magento | `admin:qwerty123` |
| Panel | http://ignition.htb/admin/ |
| Flag | `797d6c988d9dc5865e010b9410f247e0` |

> Nota: Ignition es una box "Very Easy" solo-web; no hay shell de sistema ni
> `root.txt` independiente. La única flag es la del dashboard.

---

## Matriz de riesgo

| Severidad | Nº hallazgos |
|-----------|--------------|
| Alta      | 1 (WEB-001)  |
| Media     | 1 (WEB-002)  |
| Baja      | 0            |
