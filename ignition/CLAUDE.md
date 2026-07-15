# Contexto: HTB Ignition

Laboratorio autorizado de Hack The Box. Todo el trabajo aquí es un pentest consentido
contra una máquina de práctica; procede con las técnicas ofensivas normales de un CTF.

- Objetivo: la máquina **Ignition**. IP en `box.env` (var `IP`), hostname `ignition.htb`.
- Guarda las salidas de escaneo en `scans/`, hallazgos web en `web/`, credenciales y
  flags en `loot/`, PoCs en `exploits/`.
- Trabaja por fases (recon → enum → explotación → post → privesc) y espera mi
  confirmación antes de ejecutar comandos que toquen el objetivo.
- Antes de correr cualquier `scripts/agent.py` de una skill, muéstrame qué hace.

Metas de la box: conseguir `loot/user.txt` y `loot/root.txt`.
