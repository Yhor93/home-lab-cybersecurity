# 02 - Investigación Endpoint: Procesos, Sockets y Evasión de Logs.

**Tipo de lab:** 🔴/🔵 Detección e Investigación

## 🎯 Objetivo General
> Correlacionar puertos de red anómalos con su jerarquía de procesos locales (PID/PPID) para identificar un bind shell activo, demostrando empíricamente la ineficacia de los logs de autenticación (auth.log) ante accesos directos de Capa 7.

## 🗺️ Mapeo MITRE ATT&CK
| Táctica | ID Técnica | Nombre | Descripción aplicada | Paso relacionado |
|---|---|---|---|---|
| Execution | T1059.004 | Command and Scripting Interpreter: Unix Shell | Acceso directo a /bin/bash vía puerto 1524 | Paso 3 |
| Defense Evasion | T1562 | Impair Defenses | Evasión de PAM y alteración de visibilidad de logs | Paso 4 |
| Credential Access | T1003.008 | OS Credential Dumping: /etc/shadow | Extracción de hashes locales | Paso 3 |

## 🧪 Entorno
```text
Tipo de Red: Interna VirtualBox (Aislada estáticamente 192.168.100.0/24).  
Atacante: Kali Linux (192.168.100.10).  
Objetivo: Metasploitable 2 (192.168.100.20).  
Herramientas: ps, netstat, nc, tail.
```

---

## Paso 1: Paso 1: Auditoría de Identidad y Procesos (Módulo 1)

**1. Objetivo:**
Identificar al usuario actual y mapear los procesos padre del sistema (PID 1 y PID 2).

**2. Hipótesis:**
El sistema revelará a /sbin/init y [kthreadd] como los procesos de origen administrados por el usuario

**3. Acción:**
```bash
whoami y ps -ef | head -n 10
```

**4. Evidencia:**
```text
![Árbol de Procesos](evidencia/ms2_ps_ef.png) (Nota: Toma captura de la salida donde se ven las columnas UID, PID y PPID)
```

**5. Análisis/Remediación:**
Se valida que, independientemente del usuario actual (msfadmin), el Kernel y los demonios base operan bajo el UID 0 (root).

**6. Conclusión:**
Con la jerarquía base entendida, se procede a mapear los procesos vinculados a la red.

---

## Paso 2: Correlación Socket-Proceso (Módulo 2)

**1. Objetivo:**
Identificar el binario responsable de mantener el puerto TCP 1524 en estado LISTEN.

**2. Hipótesis:**
La herramienta de auditoría local revelará un PID de Capa 7 atado directamente al socket de Capa 4, el cual no es visible con un escaneo remoto de red.

**3. Acción:**
```bash
sudo netstat -tulnp | grep 1524
```

**4. Evidencia:**
```text
![Socket Bind](evidencia/ms2_netstat_1524.png) (Nota: Toma captura específica de la línea que muestra 4491/xinetd).
```

**5. Análisis/Remediación:**
El demonio súper-servidor xinetd (PID 4491) está escuchando en todas las interfaces (0.0.0.0) y atando el tráfico al puerto 1524.

**6. Conclusión:**
Se aísla el vector de entrada; se requiere interactuar ofensivamente para evaluar el impacto.

---

## Paso 3: Paso 3: Interacción Ofensiva y Extracción (Módulo 3)

**1. Objetivo:**
Materializar el acceso remoto y validar el nivel de privilegios obtenidos.

**2. Hipótesis:**
Al conectarse al puerto 1524, el servicio xinetd (ejecutado por root) heredará sus privilegios al bash, otorgando acceso de súper-usuario sin requerir contraseña.

**3. Acción:**
```bash
nc 192.168.100.20 1524 y cat /etc/shadow
```

**4. Evidencia:**
```text
![Shadow Dump](evidencia/kali_nc_shadow.png) (Nota: Toma captura desde tu Kali Linux mostrando el volcado del archivo con el hash MD5 de root).
```

**5. Análisis/Remediación:**
Se confirma Ejecución Remota de Código (RCE) y Bypass de Autenticación con Escalada de Privilegios automática. Se extraen hashes (MD5) listos para cracking offline.

**6. Conclusión:**
El compromiso es total. Se debe evaluar la telemetría generada en los registros del sistema.

---

## Paso 4: Análisis Forense de Logs (Módulo 4)

**1. Objetivo:**
Buscar indicadores de la conexión atacante en el registro de autenticación del sistema.

**2. Hipótesis:**
El archivo /var/log/auth.log no registrará la intrusión debido a que el bind shell evade el módulo PAM.

**3. Acción:**
```bash
sudo tail -n 20 /var/log/auth.log
```

**4. Evidencia:**
```text
![Auth Log Clean](evidencia/ms2_auth_log.png) (Nota: Utiliza la captura de las 13 líneas de CRON que extrajiste previamente).
```

**5. Análisis/Remediación:**
Ausencia total de registros asociados a la IP atacante (192.168.100.10) o al puerto 1524. Los únicos eventos (CRON) son operaciones legítimas internas.

**6. Conclusión:**
La dependencia exclusiva de logs de autenticación (SIEM tradicional) genera falsos negativos críticos.

---

## 🔍 IoCs
| Tipo | Valor | Contexto |
|---|---|---|
| Puerto | TCP/1524 | Bind Shell Activo (ingreslock) |
| Proceso | xinetd | Demonio anómalo vinculado a intérprete bash |

## 🛡️ Reglas de Detección
```text
IF process == "xinetd" AND action == "bind_port" AND port == 1524 THEN alert("Posible Bind Shell Evasivo")
```

## 📋 Resumen Ejecutivo
* **Logros:** Identificación de vulnerabilidad crítica (RCE + LPE) mediante auditoría local y extracción exitosa del archivo /etc/shadow.
* **Aprendizaje:** Un SOC requiere implementar monitorización de endpoints (EDR) para correlacionar Sockets y PIDs en tiempo real, ya que los accesos que eluden la validación de PAM (Capa 7 directa a Capa 4) son completamente invisibles para los analizadores de logs tradicionales.

