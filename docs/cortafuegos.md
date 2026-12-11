# Política del cortafuegos


## 1. Zonas de riesgo
La siguiente tabla contiene cada una de las zonas, qué máquinas contiene, quién puede llegar a ella, nivel de confianza (ninguna, baja, mnedia, alta) y qué se perdería si cayese.

| Zona                           | Red en el proyecto                     | Quién llega                                    | Confianza                                     | Si cae...                               |
| :----------------------------- | :------------------------------------- | :--------------------------------------------- | :-------------------------------------------- | :-------------------------------------- |
| **WAN / Internet**             | `eth0` y `eth1` del `gw`               | Cualquiera                                     | Ninguna                                       | No es nuestra                           |
| **DMZ** (zona desmilitarizada) | `172.1.N.0/24` (`www`, `proxy`)        | Internet, para servicios concretos             | Baja: damos por hecho que puede caer          | Se pierde el servicio público           |
| **LAN de empleados**           | `172.2.N.0/24` (`adminpc`, `empleado`) | Solo desde dentro                              | Media: los usuarios abren correos y descargan | Datos de la oficina y un punto de salto |
| **Gestión**                    | `172.3.N.0/24` (`idp`)                 | Solo quien administra o consulta el directorio | Alta                                          | Las identidades de toda la empresa      |


## 2. Matriz de flujos
Plasmará la política de neustro cortafuegos, que posteriormente implementaremos a base de reglas de nftables. En cada


| Origen ↓ / Destino →  | Internet                          | DMZ                                         | LAN   | Gestión              |
| :--                   | :--                               | :--                                         | :--   | :--                  |
| **Internet**          | —                                 | Ej.: web 80/443                             | Nada  | Nada                 |
| **DMZ**               | Ej.: actualizaciones, hora, DNS   | —                                           | Nada  | acceso a IDP:389 TCP |
| **LAN**               | R3. Cualquier protocolo y puerto  | R4. 80 y 443 de www. R5. SSH de adminpc     | —     | acceso a IDP:389 TCP |
| **Gestión**           | Ej.: actualizaciones, hora, DNS   | Nada                                        | Nada  | —                    |



## 3. Política de seguridad de la empresa
Lo que no aparezca, está prohibido.

### Protección del propio `gw`:

| Nº    | Regla                                                                                                        |
| :---- | :----------------------------------------------------------------------------------------------------------- |
| G1    | Tráfico `loopback` permitido                                                                                 |
| G2    | Respuesta a conexiones ya permitidas                                                                         |
| G3    | SSH hacia el `gw` **sólo desde `adminpc`**                                                                   |
| G4    | Hacer ping al `gw`, solo desde DMZ, LAN e Gestión; **nunca desde Internet**                                  |
| G5    | El `gw` puede: hacer ping, consultar DNS (53), actualizarse (80 y 443) y sincronizar la hora (NTP, UDP 123)  |

### Protección de la red:

| Nº    | Regla                                                                                                        |
| :---- | :----------------------------------------------------------------------------------------------------------- |
| R1    | Las redes internas salen a Internet con la IP del `gw` (SNAT)                                                |
| R2    | Desde Internet sólo se llega a la web de `www` (80 y 443), a través de la IP `203.0.113.254` (DNAT)          |
| R3    | La LAN sale a Internet con cualquier protocolo y puerto, siempre que **la conexión la inicie ella**          |
| R4    | Desde la LAN se puede acceder a la web de `www` (80 y 443)                                                   |
| R5    | `adminpc` y sólo `adminpc`, pueden entrar por SSH a las máquinas de la DMZ y al idp                          |
| R6    | **La DMZ y Gestión** sólo pueden iniciar conexiones hacia Internet para actualizarse (80 y 443), DNS (53, TCP y UDP) y hora (UDP 123)  |
| R7    | **Nada** de la DMZ puede iniciar conexiones hacia la LAN                                                     |


# 4 Procedimiento para agregar una nueva regla al cortafuegos
1. agrego la regla al fichero `cortafuegos.md` 
2. Ejecuto el script `/vagrant/gw/aplicar.sh` para **validar** y **aplicar** la nueva regla.