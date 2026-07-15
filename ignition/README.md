# HTB — Ignition

Directorio de trabajo. Rellena la IP en `box.env` cuando arranques la instancia.

## Cómo empezar

1. Conecta la VPN de HTB y arranca la máquina Ignition.
2. Pon la IP en `box.env` (línea `IP=`) y añádela a `/etc/hosts`:
   ```bash
   echo "<IP>  ignition.htb" | sudo tee -a /etc/hosts
   ```
3. Abre Claude Code **en esta carpeta** (`~/htb/ignition`) — sesión nueva, para que carguen las 158 skills.
4. Pega el prompt inicial de abajo.

## Prompt inicial

> Estoy resolviendo la máquina de Hack The Box **Ignition** (autorizada, es un laboratorio).
> La IP está en `box.env` y ya la mapeé a `ignition.htb` en /etc/hosts.
> Empieza por reconocimiento: host discovery y enumeración completa de servicios.
> Guarda cada salida en `scans/`. Ve fase por fase y espera mi OK antes de cada acción.

## Estructura

- `scans/` — nmap, enum de servicios, gobuster/ffuf
- `web/`   — hallazgos de la app web (Ignition expone una tienda)
- `loot/`  — credenciales, hashes, flags
- `exploits/` — PoCs y payloads
- `notes/` — apuntes libres

## Fases y qué skill pedir en cada una

| Fase | Frase que dispara la skill | Skill |
|---|---|---|
| Recon / puertos | "host discovery y enum de servicios" | `conducting-network-penetration-test` |
| Enum web | "enumera la web y busca vhosts/directorios" | `performing-web-application-penetration-test` |
| Subdominios/vhost | "busca subdominios y virtual hosts" | `performing-subdomain-enumeration-with-subfinder` |
| Headers/config | "audita las cabeceras de seguridad" | `performing-security-headers-audit` |
| Login / auth | "prueba fuerza bruta y auth débil en el login" | `performing-web-application-penetration-test` |
| Inyección | según aparezca: SQLi, XXE, SSTI, deserialización | `exploiting-sql-injection-with-sqlmap`, `testing-for-xxe-injection-vulnerabilities`, `exploiting-template-injection-vulnerabilities`, `exploiting-insecure-deserialization` |
| Foothold → shell | "estabiliza la shell" | (cubierto por la skill de pentest) |
| Privesc Linux | "soy <user>, busca vías a root" | `performing-privilege-escalation-on-linux`, `performing-privilege-escalation-assessment` |

## Recordatorios

- Solo terreno autorizado (HTB lo es). No lo apuntes a nada fuera de scope.
- Los `scripts/agent.py` de las skills solo se ejecutan si tú lo apruebas.
- Flags: `loot/user.txt`, `loot/root.txt`.
