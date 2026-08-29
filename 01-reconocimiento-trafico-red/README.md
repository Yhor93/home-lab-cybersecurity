# Reconocimiento y Trafico de Red

**Tipo de lab:** 🔴/🔵 Detección e Investigación (Blue Team)

## 🎯 Objetivo General
> Simular y capturar un escaneo de puertos activo y un ataque de fuerza bruta contra servicios de red, analizando el comportamiento de las cabeceras TCP/IP y patrones de tráfico para identificar IoCs y formular reglas de detección desde la perspectiva de un analista SOC L1.

## 🗺️ Mapeo MITRE ATT&CK
| Táctica | ID Técnica | Nombre | Descripción aplicada | Paso relacionado |
|---|---|---|---|---|
| Reconnaissance | T1595.001 | Active Scanning: Port Scanning | Escaneos TCP SYN, Connect y detección de versiones con Nmap | Pasos 1, 2 y 3 |
| Credential Access | T1110.001 | Brute Force: Password Guessing | Ataque de autenticación paralela sobre servicio SSH con Hydra | Pasos 4 y 5 |

## 🧪 Entorno
```text
Atacante: Kali Linux 2026 - 192.168.100.10 (eth0)
Víctima: Metasploitable 2 (Linux 2.6.24) - 192.168.100.20 (eth0)
Segmento de Red: 192.168.100.0/24 (Red Interna VirtualBox Aislada)
Herramientas: Nmap 7.99, TShark, THC-Hydra v9.7, Wireshark
```

---

## Paso 1: Escaneo TCP SYN Stealth (-sS)

**1. Objetivo del paso**
Determinar el estado de Capa 4 del puerto 80 sin completar el handshake TCP en el objetivo

**2. Hipótesis**
Al enviar un paquete SYN, el servidor responderá SYN-ACK si el puerto está en LISTEN, y Kali abortará la conexión con RST para no dejar sesión establecida.

**3. Acción ejecutada**
```bash
sudo nmap -sS -p 80 192.168.100.20
```

**4. Evidencia **
```text
PORT 80/tcp open http
```

**5. Análisis**
Nmap confirma el puerto abierto mediante raw sockets. La traza en Capa 4 muestra la secuencia SYN $\rightarrow$ SYN-ACK $\rightarrow$ RST con payload de 0 bytes, sin invocar accept() en Capa 7

**6. Conclusión y siguiente paso**
El puerto web está activo; lo siguiente es validar la diferencia de firma frente a un escaneo TCP Connect completo.

---

## Paso 2: Escaneo TCP Connect (-sT)

**1. Objetivo del paso**
Evaluar el puerto 80 completando el Three-Way Handshake mediante la API estándar del sistema operativo

**2. Hipótesis**
Nmap utilizará la llamada connect(), completando la secuencia SYN $\rightarrow$ SYN-ACK $\rightarrow$ ACK $\rightarrow$ RST/FIN y dejando registro en los logs de aplicación. 

**3. Acción ejecutada**
```bash
nmap -sT -p 80 192.168.100.20
```

**4. Evidencia **
```text
80/tcp open http (MAC Address: 08:00:27:7E:05:73)
```

**5. Análisis**
Se confirma el establecimiento formal del socket (ESTABLISHED) en Capa 4 antes de la desconexión, observable en Wireshark a través de una firma de 4 paquetes.

**6. Conclusión y siguiente paso**
Una vez conocido el estado del puerto, corresponde enumerar la versión exacta del servicio mediante sondas de Capa 7

---

## Paso 3: Enumeración de Versiones y Scripts NSE (-sV -sC)

**1. Objetivo del paso**
Extraer el banner de software y metadatos de Capa 7 del servicio HTTP.

**2. Hipótesis**
Nmap transmitirá cargas útiles de aplicación para forzar al servidor web a responder con su software y módulos activos

**3. Acción ejecutada**
```bash
sudo nmap -sV -sC -p 80 192.168.100.20
```

**4. Evidencia **
```text
80/tcp open http Apache httpd 2.2.8 ((Ubuntu) DAV/2) | http-title: Metasploitable2 - Linux
```

**5. Análisis**
El motor de versiones identificó Apache 2.2.8 sobre Ubuntu y el script http-title extrajo el título HTML, demostrando transmisión de datos en Capa de Aplicación.  

**6. Conclusión y siguiente paso**
Identificados los servicios expuestos, se procede a monitorear con TShark y simular fuerza bruta sobre el servicio SSH (puerto 22).

---

## Paso 4: Captura CLI con TShark y Detección de Incompatibilidad KEX

**1. Objetivo del paso**
Capturar tráfico SSH en tiempo real aplicando filtros BPF durante la negociación de autenticación.

**2. Hipótesis**
TShark registrará el Three-Way Handshake seguido del intercambio de llaves de Capa 7 entre Hydra y OpenSSH

**3. Acción ejecutada**
```bash
sudo tshark -i eth0 -f "host 192.168.100.20 and tcp port 22" -c 13
```

**4. Evidencia **
```text
Client: Protocol (SSH-2.0-libssh_0.12.0) -> Server: Key Exchange Init -> TCP [FIN, ACK]
```

**5. Análisis**
La traza evidenció que el Three-Way Handshake fue exitoso, pero la sesión se cerró por incompatibilidad en algoritmos MAC entre cliente y servidor legado (error KEX en Capa 7)

**6. Conclusión y siguiente paso**
Tras habilitar compatibilidad hmac-sha1 en Kali, se procede a inyectar el ataque de fuerza bruta y verificar los logs del host.  

---

## Paso 5: Fuerza Bruta SSH y Análisis Forense en Host (/var/log/auth.log)

**1. Objetivo del paso**
Simular adivinación de credenciales (T1110.001) y correlacionar la telemetría de red con los eventos en el servidor

**2. Hipótesis**
Cada intento fallido registrará la IP de origen, puerto efímero y usuario en /var/log/auth.log

**3. Acción ejecutada**
```bash
hydra -l msfadmin -P /usr/share/wordlists/nmap.lst -t 4 ssh://192.168.100.20
```

**4. Evidencia **
```text
sshd[6363]: Failed password for msfadmin from 192.168.100.10 port 42354 ssh2 | PAM service(sshd) ignoring max retries
```

**5. Análisis**
Se corroboraron múltiples conexiones concurrentes (4 hilos) fallidas en intervalos de 1 a 2 segundos provenientes de la IP de Kali Linux.

**6. Conclusión y siguiente paso**
Se consolida la correlación Red-Host y se procede a redactar las reglas de detección para el SOC

---

## 🔍 Indicadores de Compromiso (IoCs)
| Tipo | Valor / Indicador | Contexto |
|---|---|---|
| IPv4 | 192.168.100.10 | Dirección IP de origen del atacante (Kali Linux) |
| IPv4 | 192.168.100.20 | Activo objetivo auditado (Metasploitable 2) |
| Puerto | 80/TCP | Servicio web Apache 2.2.8 expuesto |
| Puerto | 22/TCP | Servicio OpenSSH 4.7p1 auditado bajo fuerza bruta |
| Log Signature | Failed password for msfadmin from 192.168.100.10 | Evento de autenticación fallida en /var/log/auth.log |

## 🛡️ Reglas de Detección
```text
[SIEM Sigma-like Rule]
title: Multiple SSH Authentication Failures (MITRE T1110.001)
logsource: service=auth, product=linux
detection:
    selection:
        process: 'sshd*'
        message|contains: 'Failed password'
    timeframe: 1m
    condition: selection | count(message) by rhost > 5
level: high

[NIDS Suricata Rule]
alert tcp $EXTERNAL_NET any -> $HOME_NET 22 (msg:"SOC - Posible Fuerza Bruta SSH (T1110.001)"; flags:S; threshold:type both, track by_src, count 5, seconds 30; classtype:attempted-recon; sid:1000001; rev:1;)
```

## 📋 Resumen Ejecutivo
* **¿Qué encontré / logré?:** Se mapeó la superficie de red del objetivo identificando puertos abiertos (80/HTTP, 22/SSH), versiones de software y banners en Capa 7. Se demostró la diferencia estructural entre escaneos SYN y Connect, se capturó tráfico con TShark y se verificaron eventos de fuerza bruta concurrentes en los registros /var/log/auth.log de la víctima.
* **¿Qué aprendí / Haría diferente?:** Comprendí la mecánica del Three-Way Handshake y su firma en paquetes (longitud de payload en Capa 4 vs Capa 7), la importancia de la compatibilidad criptográfica (KEX) en SSH, y la necesidad de no asumir nombres de usuario sin una fase previa de enumeración o diccionario de usuarios.
