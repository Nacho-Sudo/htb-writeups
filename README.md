# Writeups de Hack The Box

Writeups técnicos de **máquinas retiradas** de Hack The Box, con metodología paso a paso: reconocimiento, enumeración, explotación y post-explotación.

Todas las actividades se realizaron en entornos legales y controlados. Estos writeups cubren **solo máquinas retiradas**, cuya publicación permiten las reglas de Hack The Box. No se publican flags ni credenciales.

## Máquinas

| # | Máquina | SO | Dificultad | Temas | Writeup |
|---|---------|----|-----------|-------|---------|
| 1 | **Support** | Windows | Easy | SMB, análisis de binario .NET, LDAP, RBCD | [Ver](https://nacho-sudo.github.io/htb-writeups/support/) |
| 2 | **AirTouch** | Linux | Medium | SNMP, WPA, Aircrack-ng, web, Evil Twin | [Ver](https://nacho-sudo.github.io/htb-writeups/AirTouch/AirTouch.html) |
| 3 | **Signed** | Windows | Medium | MSSQL, NTLMv2, Silver Ticket | [Ver](https://nacho-sudo.github.io/htb-writeups/Signed/signed-writeup.html) |
| 4 | **Snapped** | Linux | Hard | Nginx UI, descifrado de backup, LPE | [Ver](https://nacho-sudo.github.io/htb-writeups/Snapped/) |

## Metodología

Cada máquina sigue un flujo estructurado:

1. Información de la máquina
2. Reconocimiento (descubrimiento de host y escaneo de puertos)
3. Enumeración (servicios, recursos compartidos, directorios)
4. Explotación (acceso inicial)
5. Post-explotación (escalada de privilegios)
6. Resumen (cadena de ataque)

## Contacto

- Portfolio: https://nacho-sudo.github.io/
- Hack The Box: https://app.hackthebox.com/users/2705371
