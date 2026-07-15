# Post para LinkedIn — HTB Ignition

## Versión principal

🚩 Máquina completada: **Ignition** (Hack The Box) — con un giro: la resolví haciendo **pentesting asistido por IA**. 🤖

Ignition es "Very Easy", pero deja una lección que vale para cualquier entorno real: la seguridad no siempre se rompe con un 0-day; muchas veces cae por una contraseña débil.

Y esta vez probé algo distinto en el "cómo": usé **Claude Code** con una skill de pentest web (metodología OWASP WSTG) como copiloto. La IA proponía cada comando y explicaba su propósito; yo aprobaba cada acción fase por fase antes de tocar la máquina. Human-in-the-loop de principio a fin.

🔎 El proceso, paso a paso:

1️⃣ Reconocimiento con nmap → un único puerto abierto, el 80 (nginx).
2️⃣ La web pedía un virtual host concreto (ignition.htb), así que lo añadí a /etc/hosts para que cargara bien.
3️⃣ Enumeración → identifiqué que era una tienda Magento 2 y que el panel de administración estaba expuesto en /admin.
4️⃣ Aquí lo interesante: en vez de fuerza bruta a ciegas, crucé DOS datos → la política de contraseñas de Magento (mínimo 7 caracteres, letras + números) con las listas de contraseñas más comunes de 2023. El único candidato que cumplía ambas cosas: qwerty123.
5️⃣ admin:qwerty123 → acceso al panel → flag. 🎯

🤖 ¿Qué aportó la IA y qué NO?
• Aceleró la enumeración, la correlación de resultados y toda la documentación (writeup + reporte con CVSS).
• NO sustituyó el criterio: la autorización, la validación de cada hallazgo y las decisiones de scope siguieron siendo 100% humanas.
Mi conclusión: la IA es un multiplicador para el analista, no un reemplazo. El que decide y responde sigue siendo la persona.

💡 Sobre la vulnerabilidad:
Una contraseña puede "cumplir la política" y aun así ser trivial de adivinar. Lo que falló:
• Contraseña débil y predecible.
• Sin bloqueo de cuenta ni límite de intentos.
• Panel de administración expuesto en la ruta por defecto.

La defensa: 2FA, bloqueo tras varios intentos, rutas de admin no predecibles y restricción por IP/VPN.

Seguimos sumando. 🧠🔐

#HackTheBox #CyberSecurity #PenTesting #Ciberseguridad #EthicalHacking #InfoSec #Magento #RedTeam #AIpentesting #IA #AprendizajeContinuo

---

## Versión corta (alternativa)

🚩 Ignition (Hack The Box) — completada, y esta vez con IA de copiloto. 🤖

Un único puerto (80), una tienda Magento 2 y un panel de admin expuesto. La entrada no fue un exploit sofisticado: fue cruzar la política de contraseñas de Magento con las contraseñas más comunes de 2023 → admin:qwerty123.

La resolví con Claude Code + una skill de pentest web (OWASP WSTG) en modo human-in-the-loop: la IA proponía, yo aprobaba y validaba cada paso. Acelera enumeración y documentación; el criterio sigue siendo humano.

Lección: "cumplir la política" no significa "seguro". Faltaba 2FA, bloqueo de intentos y ocultar el panel de admin.

#HackTheBox #Ciberseguridad #PenTesting #InfoSec #EthicalHacking #AIpentesting

---

## English version (main)

🚩 Box completed: **Ignition** (Hack The Box) — with a twist: I solved it doing **AI-assisted pentesting**. 🤖

Ignition is rated "Very Easy", but it carries a lesson that applies to any real environment: security doesn't always break with a 0-day — very often it falls to a weak password.

This time I tried something different in the "how": I used **Claude Code** with a web-pentest skill (OWASP WSTG methodology) as a copilot. The AI proposed each command and explained its purpose; I approved every action phase by phase before touching the machine. Human-in-the-loop from start to finish.

🔎 The process, step by step:

1️⃣ Recon with nmap → a single open port, 80 (nginx).
2️⃣ The site expected a specific virtual host (ignition.htb), so I added it to /etc/hosts to load properly.
3️⃣ Enumeration → identified a Magento 2 store with the admin panel exposed at /admin.
4️⃣ The interesting part: instead of blind brute force, I crossed TWO data points → Magento's password policy (min. 7 chars, letters + numbers) with the most common passwords of 2023. The only candidate meeting both: qwerty123.
5️⃣ admin:qwerty123 → panel access → flag. 🎯

🤖 What the AI added — and what it did NOT:
• It sped up enumeration, correlation of results, and all the documentation (writeup + CVSS report).
• It did NOT replace judgment: authorization, validation of each finding, and scope decisions stayed 100% human.
My takeaway: AI is a force multiplier for the analyst, not a replacement. The one who decides and is accountable is still the person.

💡 On the vulnerability:
A password can "meet the policy" and still be trivial to guess. What failed here:
• Weak, predictable password.
• No account lockout or rate limiting.
• Admin panel exposed on the default path.

The fix: 2FA, lockout after several attempts, non-default admin routes, and IP/VPN restriction.

Onward. 🧠🔐

#HackTheBox #CyberSecurity #PenTesting #EthicalHacking #InfoSec #Magento #RedTeam #AIpentesting #AI #ContinuousLearning

---

## English version (short)

🚩 Ignition (Hack The Box) — done, this time with AI as a copilot. 🤖

One open port (80), a Magento 2 store, and an exposed admin panel. The way in wasn't a fancy exploit: it was crossing Magento's password policy with the most common passwords of 2023 → admin:qwerty123.

I solved it with Claude Code + a web-pentest skill (OWASP WSTG) in human-in-the-loop mode: the AI proposed, I approved and validated every step. It speeds up enumeration and documentation; the judgment stays human.

Lesson: "meets the policy" doesn't mean "secure". Missing 2FA, attempt lockout, and a hidden admin panel.

#HackTheBox #CyberSecurity #PenTesting #InfoSec #EthicalHacking #AIpentesting

---

## Notas de publicación

- Adjunta 1-2 capturas: el dashboard de Magento (tapando la flag si quieres) y/o la salida de nmap.
- Mejor NO publicar la flag completa (es spoiler del reto); si acaso, difumínala.
- Etiqueta a Hack The Box si quieres alcance.
- Mejores horas: martes-jueves, mañana.
