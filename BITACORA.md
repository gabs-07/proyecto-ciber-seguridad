# Bitácora de trabajo

Registro de las actividades realizadas durante el proyecto, incluidos los incidentes técnicos y su resolución. Las horas y fechas son aproximadas; ajústenlas a su calendario real de trabajo.

> Esta bitácora documenta el **qué** y el **cómo** de cada fase. La evidencia gráfica está en `evidencias/` y el detalle completo en `reportes/`.

---

## Fase 0 — Preparación y reconstrucción del laboratorio

- Instalación de Oracle VirtualBox e importación de las VMs: **Kali Linux 2026.3** (atacante) y **Metasploitable2** (víctima).
- Configuración de red **solo-anfitrión (Host-Only)** con DHCP en `192.168.56.0/24` y modo promiscuo "Permitir todo" para la sonda de detección.
- **Incidente:** la VM original del laboratorio se dañó → se reconstruyó todo el entorno desde cero.
- Preparación de Kali: `sudo` sin contraseña para la cuenta de trabajo y desactivación del bloqueo de pantalla durante las sesiones.

## Fase 1 — Pentest (Equipo Rojo)

- Identificación de la IP de Kali: `ip a` → `192.168.56.102` (eth0). *(evidencia: `E-net_ip_kali.png`)*
- Descubrimiento de hosts: `nmap -sn 192.168.56.0/24` → víctima en `.101`. *(`E-descubrimiento_nmap_sn.png`)*
- Escaneo de servicios: `nmap -sS -sV` → hallazgo de **vsftpd 2.3.4** en el puerto 21. *(`E10_nmap_completo.png`)*
- **Incidente:** el módulo de Metasploit `vsftpd_234_backdoor` falló por un error de validación de opciones (payload global atascado, `LHOST`). **Solución:** explotación manual con Netcat (determinista).
- Explotación: usuario con `:)` dispara el backdoor en el 21; shell de root en el 6200. `id` → `uid=0(root)`. *(`E11_E12_exploit_root.png`)*
- Clasificación: **CVE-2011-2523**, CVSS 9.8; técnicas MITRE T1595 / T1190 / T1059.

## Fase 2 — Detección (Equipo Azul)

- Instalación de **Suricata 8.0.8** y descarga del ruleset Emerging Threats (`suricata-update`).
- Configuración de `suricata.yaml`: `HOME_NET = [192.168.56.0/24]` e inclusión de `local.rules`.
- Creación de 3 reglas personalizadas: `sid 1000001` (backdoor vsFTPd), `1000002` (shell 6200), `1000003` (escaneo SYN).
- **Incidente:** las reglas propias no se cargaban (Suricata procesaba un solo archivo). **Diagnóstico:** `local.rules` no estaba incluido en `rule-files`. **Solución:** se añadió la entrada y se reinició Suricata de forma limpia (matar por PID + limpiar pidfile). Resultado: **2 archivos, 53 703 reglas, 0 fallidas**. *(`E2-02_reglas_cargadas.png`, `E2-03_reglas_personalizadas.png`)*
- Re-ejecución del ataque → **11 alertas** en `fast.log` (reglas propias + `id returned root` de ET). *(`E2-01_alertas_detectadas.png`)*

## Fase 3 — Endurecimiento y gobierno (Cierre)

- Programa de seguridad alineado a NIST CSF 2.0 e ISO/IEC 27001:2022; registro de riesgos (R-01 a R-06); arquitectura Zero Trust (NIST SP 800-207).
- Verificación **antes**: el ataque concede root. *(`E3-01_antes_root.png`)*
- Endurecimiento combinado (vía el propio shell del backdoor): rotación de `msfadmin` (`chpasswd`), firewall `iptables` DROP en 21 y 6200, y `killall vsftpd`. *(`E3-02_endurecimiento.png`)*
- Verificación **después**: puertos `filtered`, sin shell → **ATAQUE BLOQUEADO**; riesgo R-01 mitigado. *(`E3-03_despues_bloqueado.png`)*

## Documentación y herramientas

- Redacción de los reportes por fase y del **reporte final integrador** (índice general, índice de tablas, índice de figuras, Arial 11, figuras referenciadas).
- Herramientas de demostración en vivo: `demo_lab.py` (terminal), `demo_web.py` (panel web local) y `demo_dashboard.html` (guía visual offline).
- Publicación del proyecto en este repositorio.

---

### Pendientes / notas para la entrega

- Cada integrante debería realizar sus propios *commits* desde su cuenta para reflejar su contribución individual.
- Completar la tabla de contribución individual en el reporte final.
- Tomar *snapshots* "Vulnerable" y "Endurecido" de la víctima para la demostración en vivo.
