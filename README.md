# 🛡️ Hack The Box — Writeups

![HTB](https://img.shields.io/badge/Hack%20The%20Box-Writeups-9FEF00?logo=hackthebox&logoColor=black)
![Made with](https://img.shields.io/badge/AI--assisted-Claude%20Code-8A2BE2)
![License](https://img.shields.io/badge/license-MIT-blue)

Colección personal de resoluciones de máquinas de **Hack The Box**, documentadas
paso a paso. Cada writeup cubre el proceso completo: reconocimiento, enumeración,
explotación y remediación — con un enfoque didáctico y orientado a la defensa.

> 🤖 **AI-assisted pentesting (human-in-the-loop):** parte de este trabajo se
> realiza con **Claude Code** apoyado en skills de metodología (OWASP WSTG). La IA
> propone y documenta; la autorización, la validación y el criterio son siempre
> humanos.

> ⚠️ **Ética y alcance:** todas las máquinas son laboratorios **autorizados** de
> Hack The Box. Estas técnicas solo deben usarse en entornos donde tengas permiso
> explícito. Nunca contra sistemas de terceros sin consentimiento por escrito.

---

## 📚 Índice de máquinas

| Máquina | Dificultad | OS | Categoría | Técnica principal | Writeup |
|---|---|---|---|---|---|
| **Ignition** | 🟢 Very Easy | 🐧 Linux | Web | Credencial débil en admin de Magento | [📄](./Ignition/writeup.md) |

<!-- Añade nuevas filas a medida que resuelvas más máquinas -->

**Leyenda de dificultad:** 🟢 Very Easy · 🟡 Easy · 🟠 Medium · 🔴 Hard · ⚫ Insane

---

## 🗂️ Estructura del repositorio

```
htb-writeups/
├── README.md                 # este índice
└── Ignition/
    ├── writeup.md            # resolución paso a paso
    ├── img/                  # capturas (opcional)
    └── ...
```

---

## 🧰 Metodología y herramientas

- **Framework:** OWASP WSTG / PTES (recon → enum → explotación → post → reporte).
- **Recon:** `nmap`, `curl`
- **Enum web:** `gobuster`, `ffuf`, `whatweb`
- **Explotación:** según el caso (SQLi, XXE, SSTI, deserialización, credenciales…)
- **Asistente:** Claude Code (Opus 4.8) con skills de pentest, modo human-in-the-loop.

---

## 🎯 Objetivo del repo

Documentar el aprendizaje de forma reproducible y **útil para la defensa**: cada
writeup termina con las **medidas de remediación**, porque entender el ataque solo
tiene valor si sirve para cerrar la puerta.

---

## 📬 Contacto

- LinkedIn: *www.linkedin.com/in/mauricio-guzman-459004244
- GitHub: Erebolight

---

*Writeups con fines educativos. Hack The Box es una plataforma de entrenamiento
en ciberseguridad legal y autorizada.*
