# Portafolio SOC  Yorman Quintana

# 🛡️ Ruta de Laboratorios Prácticos: SOC L1 & Blue Team

Analista de Ciberseguridad en formación, con enfoque en operaciones SOC (Nivel 1) y Blue Team. Este repositorio documenta una ruta de 6 laboratorios prácticos, construidos y documentados con metodología de investigación (**objetivo → hipótesis → evidencia → análisis → conclusión**), simulando el ciclo completo de trabajo de un analista SOC: desde la detección de actividad maliciosa en red hasta la correlación de eventos en un SIEM.

---

## 🚀 Ruta de Laboratorios

Los labs están diseñados en escala: cada nivel construye sobre el anterior, y el Nivel 6 integra todos los entornos previos bajo un mismo SIEM (Wazuh), demostrando correlación de eventos de punta a punta.

| # | Lab | Plantilla | Qué demuestra | Técnicas / Herramientas clave | Estado |
| :-: | :--- | :--- | :--- | :--- | :-: |
| **1** | **Reconocimiento y Tráfico de Red** | 🔴 **A**<br>Investigación / Detección | Detección de actividad de red maliciosa | • `Nmap`<br>• `Wireshark`<br>• `Hydra` | 🔲 Pendiente |
| **2** | **Investigación de Endpoint Linux Comprometido** | 🔴 **A**<br>Investigación / Detección | Análisis forense básico post-incidente | • `auth.log`<br>• `bash_history`<br>• Procesos/cron sospechosos | 🔲 Pendiente |
| **3** | **Protocolos Locales y MITM** | 🔴 **A**<br>Investigación / Detección | Interceptación y análisis de tráfico local | • ARP/DNS Spoofing<br>• `Wireshark` | 🔲 Pendiente |
| **4** | **Hardening y Auditoría Defensiva** | 🔵 **B**<br>Hardening / Auditoría | Reducción de superficie de ataque | • `Lynis`<br>• CIS Benchmarks<br>• `fail2ban`<br>• Políticas SSH | 🔲 Pendiente |
| **5** | **Endpoint Windows: Sysmon y Logs de Eventos** | 🔴 **A**<br>Investigación / Detección | Cobertura de detección fuera de Linux | • `Sysmon`<br>• Event IDs (4624, 4625, 4688)<br>• PowerShell logging | 🔲 Pendiente |
| **6** | **Detección y Correlación con SIEM (Wazuh)** | 🔴 **A (Capstone)**<br>Investigación / Detección | Correlación de eventos de todos los labs anteriores | • `Wazuh` (Manager + Agentes)<br>• Reglas de detección<br>• Dashboards personalizados | 🔲 Pendiente |

> 💡 **Nota clave sobre el Nivel 6:** Este laboratorio final despliega agentes `Wazuh` en los entornos de los Niveles 1, 2, 4 y 5, correlacionando en un solo SIEM los eventos generados por los ejercicios anteriores y cerrando el ciclo completo de detección, defensa y monitoreo.

---

## 🛠️ Stack Técnico General

*   **Sistemas Operativos:** Windows (Host) · Ubuntu · Kali Linux · Windows Server / Cliente (`Sysmon`)
*   **Virtualización:** VirtualBox
*   **Análisis de Red:** `Wireshark` · `TShark` · `Nmap`
*   **Ofensivo (Controlado):** `Hydra` · ARP/DNS Spoofing
*   **Defensivo & Auditoría:** `Lynis` · CIS Benchmarks · `fail2ban`
*   **Detección & SIEM:** `Wazuh` · `Sysmon`
*   **Frameworks de Referencia:** MITRE ATT&CK

---

## 📚 Certificaciones y Formación Relacionada

*   🎓 **ISC2 Certified in Cybersecurity (CC)** — _Curso completado_
*   🛡️ **Cisco Junior Cybersecurity Analyst Career Path (120h)** — _En progreso_
*   🔴 **TryHackMe SOC Level 1 Path** — _En progreso_
*   🔵 **Google Cybersecurity Certificate** — _En progreso_

---

## 🧠 Metodología

Cada laboratorio sigue una de dos plantillas según su naturaleza:

*   **Plantilla A Investigación de Incidentes y Detección:** Para labs ofensivos y de monitoreo (triaje de tráfico, ataques simulados, análisis de endpoint, SIEM). Incluye mapeo a **MITRE ATT&CK**, identificación de **IoCs** (Indicadores de Compromiso) y recomendaciones de contención.
*   **Plantilla B Hardening, Auditoría y Bastionado:** Para labs defensivos (reducción de superficie de ataque, auditorías, políticas de acceso). Incluye mapeo a mitigaciones **MITRE**, evidencia de métricas antes/después y comparativa de mejora.

### 📝 Estructura de Documentación
Cada paso dentro de un laboratorio documenta rigurosamente el flujo: **Objetivo ➡️ Hipótesis ➡️ Acción Ejecutada ➡️ Evidencia ➡️ Análisis ➡️ Conclusión**. El objetivo no es solo mostrar comandos ejecutados, sino plasmar el razonamiento analítico detrás de cada decisión, simulando flujos de trabajo y metodologías utilizados por un  **Analista SOC L1** en un entorno real.


