# Proyecto Integrador de Computer Security — 6CV1

![Licencia](https://img.shields.io/badge/Licencia-MIT-informational)
![Kali](https://img.shields.io/badge/Kali-Linux-557C94?logo=kalilinux&logoColor=white)
![Suricata](https://img.shields.io/badge/IDS-Suricata%208.0.8-EF3B2D)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-005B94)
![NIST](https://img.shields.io/badge/NIST-CSF%20%7C%20800--61%20%7C%20800--207-0A3161)
![Estado](https://img.shields.io/badge/Estado-Completo-success)

**Instituto Politécnico Nacional · Escuela Superior de Cómputo (ESCOM)**
Ingeniería en Sistemas Computacionales · Computer Security · Semestre 27/1

Ciclo completo de seguridad informática sobre un entorno de laboratorio **autorizado**: ataque (Equipo Rojo), detección (Equipo Azul) y endurecimiento con gobierno (cierre).

| | |
|---|---|
| **Grupo / Semestre** | 6CV1 · 27/1 |
| **Equipo** | Equipo 2 |
| **Integrantes** | Izoteco Zacarias Pedro Uriel · Márquez Cárdenas Israel · Ruiz Estrella Gabriel |
| **Docente** | Rodrigo Ojeda Santillan |
| **Marcos** | MITRE ATT&CK · NIST CSF 2.0 · ISO/IEC 27001:2022 · NIST SP 800-61 · NIST SP 800-207 |

---

> ⚠️ **Aviso ético.** Todo el ejercicio se realizó dentro de un laboratorio virtual **local y autorizado**, en una red **solo-anfitrión (Host-Only) aislada**, sin tráfico hacia Internet ni hacia terceros. Metasploitable2 es una máquina deliberadamente vulnerable. **No uses estas herramientas contra ningún sistema que no sea tuyo o para el que no tengas autorización explícita.**

---

## 🎯 Resumen

Se evaluó la seguridad de un entorno autorizado recorriendo el ciclo completo:

1. **Fase 1 — Ataque (Rojo):** reconocimiento con Nmap, explotación del **backdoor de vsFTPd 2.3.4 (CVE-2011-2523, CVSS 9.8)** y obtención de shell con acceso **root**.
2. **Fase 2 — Detección (Azul):** despliegue de **Suricata** como IDS con reglas personalizadas; la cadena de ataque genera **11 alertas** correlacionadas con MITRE ATT&CK.
3. **Fase 3 — Endurecimiento (Cierre):** controles de la función *Protect* (rotación de credenciales, firewall `iptables`, detención del servicio vulnerable) y verificación **antes/después** que demuestra el ataque **bloqueado**, más el marco de gobierno (NIST CSF / ISO 27001 / Zero Trust).

## 🧱 Arquitectura del laboratorio

| Activo | Sistema | IP | Rol |
|---|---|---|---|
| Atacante / sonda | Kali Linux 2026.3 | `192.168.56.102` | Equipo Rojo (F1) y Azul (F2) |
| Víctima | Metasploitable2 (Ubuntu 8.04) | `192.168.56.101` | Objetivo vulnerable |
| Red | Adaptador solo-anfitrión (DHCP) | `192.168.56.0/24` | Segmento aislado |

## 📁 Estructura del repositorio

```
.
├── reportes/        Documentos .docx de cada fase y el reporte final integrador
├── demo/            Herramientas para la demostración en vivo
│   ├── demo_lab.py        App de terminal (menú por fases)
│   ├── demo_web.py        Panel web local (http://localhost:8080)
│   └── demo_dashboard.html  Guía visual autocontenida (offline)
├── evidencias/      Capturas de pantalla de la práctica real
├── BITACORA.md      Bitácora de trabajo (pasos e incidentes)
└── README.md
```

## 📑 Reportes

| Archivo | Contenido |
|---|---|
| `reportes/Reporte_Final_Integrador.docx` | **Documento final** (índices, Arial 11, las 3 fases con evidencias) |
| `reportes/Fase1_Reporte_Tecnico_Evidencias.docx` | Pentest: reconocimiento → explotación → root |
| `reportes/Fase2_Reporte_Deteccion_Suricata.docx` | Detección con Suricata y alertas |
| `reportes/Fase3_Reporte_Implementacion_Hardening.docx` | Endurecimiento y demo antes/después |
| `reportes/Fase0-1_Playbook.docx` | Playbook de montaje del laboratorio |
| `reportes/Fase2_EquipoAzul.docx` · `Fase3_Gobierno_y_Cierre.docx` | Diseño y gobierno |

## 🚀 Cómo correr la demostración en vivo

Las herramientas se ejecutan en **Kali** (atacante) contra la víctima en `192.168.56.101`.

### Opción A — App de terminal

```bash
cd demo
sudo python3 demo_lab.py
```

Menú con las opciones **0–6**: verificar entorno, reconocimiento, explotar → root, estado de Suricata, lanzar ataque + alertas, endurecer, y verificar bloqueo.

### Opción B — Panel web (recomendado para proyectar)

```bash
cd demo
sudo python3 demo_web.py
# luego abre en el navegador de Kali:
#   http://localhost:8080
# (o desde el anfitrión:  http://192.168.56.102:8080 )
```

Panel con botones por fase que ejecutan los comandos reales y muestran la salida en vivo.

> **Nota:** para que el ataque tenga éxito, la víctima debe estar en su estado **vulnerable**. Las reglas de `iptables` del endurecimiento **no son persistentes**: reinicia Metasploitable2 (o restaura un *snapshot* "Vulnerable") para volver a dejarla explotable. Ejecuta con `sudo` para los escaneos SYN.

Si no tienes el laboratorio a la mano, abre `demo/demo_dashboard.html` en cualquier navegador (funciona offline) para ver el guión y las evidencias.

## 🔗 Trazabilidad (ataque ↔ detección ↔ remediación)

| Técnica ATT&CK | Fase 1 | Fase 2 | Fase 3 |
|---|---|---|---|
| T1046 Network Service Discovery | `nmap -sS` | sid 1000003 | puertos `filtered` |
| T1190 Exploit Public-Facing App | backdoor vsFTPd 2.3.4 | sid 1000001 | servicio detenido + pto 21 filtrado |
| T1059 Command & Scripting Interpreter | shell en 6200 | sid 1000002 | puerto 6200 filtrado |
| T1078 Valid Accounts | `msfadmin` por defecto | `id returned root` (2100498) | credenciales rotadas |

## 🛠️ Tecnologías

Oracle VirtualBox · Kali Linux · Metasploitable2 · Nmap · Netcat · Suricata 8.0.8 · iptables · Python 3.

## 🤖 Uso de Inteligencia Artificial

Se utilizaron herramientas de IA como apoyo en la redacción y estructuración de los reportes, la organización de la documentación y la generación de las herramientas de demostración. La **ejecución técnica** (laboratorio, reconocimiento, explotación, configuración de Suricata, reglas y endurecimiento) se realizó sobre el entorno real del equipo; las evidencias provienen de esa ejecución, revisada y validada por el equipo.
