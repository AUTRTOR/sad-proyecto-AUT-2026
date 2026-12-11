# Proyecto SAD

Este proyecto es para el módulo de Seguridad y Alta Disponibilidad (SAD) de 2º de ASIR. Básicamente, consiste en montar una pequeña red de empresa usando máquinas virtuales con VirtualBox y Vagrant, y probar diferentes medidas de seguridad.

## 1. Estructura de la red

La red está dividida en varias partes para tener los equipos y servidores separados.

### Gateway y router (gw)

Es el equipo principal de la red. Utiliza Ubuntu 24.04 y se encarga de conectar las diferentes redes entre sí, además de controlar el tráfico y hacer de firewall y VPN

### Red de Gestión e Intranet

Es la red donde están los servidores internos de la empresa.

- **idp:** servidor Ubuntu con OpenLDAP para gestionar usuarios.
- **backup-srv:** servidor Alpine encargado de realizar copias de seguridad de los demás servidores mediante `rsync` y `cron`.

### Red de Empleados

Es la red donde están los ordenadores de los trabajadores.

- **adminpc:** equipo utilizado por el administrador para gestionar el resto de máquinas mediante SSH y scripts.
- **empleado:** equipo que simula el ordenador de un trabajador normal.

La navegación de los empleados está controlada mediante el proxy.

### DMZ

En la DMZ están los servicios que tienen que estar más accesibles desde el exterior.

- **proxy:** servidor Ubuntu con Squid que controla y filtra la navegación de los empleados.
- **www:** servidor Alpine que aloja la página web de la empresa y DVWA, utilizado para realizar prácticas de Pentesting.

## 2. Despliegue del proyecto

Para poder utilizar el proyecto necesitamos tener instalados:

- Git
- VirtualBox
- Vagrant

Primero clonamos el repositorio:

```bash
git clone https://github.com/AUTRTOR/sad-proyecto-AUT-2026.git
```

Entramos en la carpeta y levantamos todas las máquinas virtuales:

```bash
cd SAD
vagrant up
```

Cuando termine, podemos comprobar que las máquinas están funcionando correctamente con:

```bash
vagrant status
```

Por último, podemos acceder a cualquier máquina mediante SSH usando Vagrant. Por ejemplo, para entrar en el servidor web:

```bash
vagrant ssh www
```


# Práctica 4 – Cortafuegos perimetral con nftables

En esta práctica hemos configurado un cortafuegos perimetral utilizando nftables para controlar el tráfico entre las diferentes zonas de la empresa

El objetivo es proteger la red interna, limitar las conexiones que se pueden realizar entre las máquinas y permitir únicamente los servicios necesarios

## 1. Preparación del entorno

Primero preparamos el repositorio para trabajar en la práctica y creamos una rama nueva para guardar los cambios

También configuramos Git para evitar problemas con los finales de línea de los archivos de configuración y scripts

## 2. Máquina externo

Añadimos una nueva máquina llamada `externo` al Vagrantfile

Esta máquina representa un equipo que se encuentra fuera de la empresa y nos permite comprobar qué servicios se pueden ver desde Internet

También creamos su script de aprovisionamiento para instalar las herramientas necesarias

## 3. Configuración inicial del gateway

Modificamos el aprovisionamiento del gateway para que utilice nuestro número de clase y genere automáticamente las direcciones de las redes

Además, sustituimos la configuración anterior de iptables por nftables, que será la herramienta que utilizaremos para crear las reglas del cortafuegos

## 4. Archivos de configuración

Creamos los archivos necesarios para gestionar las reglas del cortafuegos

Por un lado, utilizamos `gw/nftables.conf` para guardar las reglas y, por otro, `gw/aplicar.sh` para comprobar que la configuración es correcta antes de cargarla

De esta forma, si hay algún error en las reglas, evitamos sustituir la configuración que ya está funcionando

## 5. Planificación del cortafuegos

Antes de empezar a crear las reglas, analizamos las diferentes zonas de la empresa y los riesgos que existen en cada una

También preparamos una matriz de flujos para indicar qué conexiones están permitidas entre Internet, la DMZ, la LAN y la red de Gestión

Con esta planificación dejamos claro qué servicios necesita cada máquina y qué conexiones deben bloquearse

## 6. Protección del gateway

Configuramos las reglas de entrada y salida del propio gateway mediante nftables

Establecemos una política restrictiva para que, por defecto, se bloquee el tráfico que no esté permitido expresamente

Permitimos las conexiones necesarias, como el acceso SSH desde adminpc, las respuestas a conexiones existentes y los servicios que necesita el propio gateway para funcionar

## 7. Configuración del NAT

Configuramos el NAT para que las máquinas de las redes internas puedan salir a Internet utilizando la dirección del gateway

También preparamos la traducción de destino para que las conexiones externas dirigidas a los puertos 80 y 443 lleguen al servidor web de la DMZ

## 8. Publicación de la página web

Comprobamos que desde la máquina `externo` se puede acceder a la página web publicada en el servidor `www`

Para ello utilizamos `curl` desde la máquina externa y revisamos después el registro de accesos de Nginx

Así comprobamos que la página está disponible desde fuera y que el servidor registra la dirección IP real de la máquina que realiza la conexión

## 9. Filtrado del tráfico entre zonas

Creamos la cadena `paso` dentro de la tabla de filtrado para controlar las conexiones que atraviesan el gateway

Añadimos las reglas necesarias para permitir únicamente los servicios indicados en la política de seguridad

También aplicamos el principio de mínimo privilegio, permitiendo el acceso solamente a las máquinas y servicios que realmente lo necesitan

## 10. Comprobación de las reglas

Ejecutamos la batería de pruebas desde las diferentes máquinas para comprobar que las conexiones permitidas funcionan y que las conexiones prohibidas quedan bloqueadas

De esta manera podemos detectar si alguna regla está permitiendo más tráfico del necesario o si falta algún permiso

## 11. Configuración de los registros

Añadimos reglas de registro para poder identificar el tráfico que está siendo descartado por el cortafuegos

Utilizamos diferentes prefijos para distinguir si el paquete se ha bloqueado al entrar al gateway, al salir de él o al atravesarlo

Después consultamos los registros mediante `journalctl` para localizar las conexiones que han sido bloqueadas

## 12. Diagnóstico de la avería

Durante la práctica simulamos un problema que impedía a los usuarios iniciar sesión utilizando sus cuentas de la empresa

Comprobamos el problema desde la máquina `empleado` y revisamos los registros del gateway para localizar qué conexión estaba siendo bloqueada

También utilizamos `tcpdump` para observar el recorrido de los paquetes y localizar dónde se producía el problema

## 13. Solución del acceso LDAP

Después de localizar el problema, añadimos la regla necesaria para permitir que las máquinas que necesitan utilizar el servicio LDAP puedan comunicarse con el servidor de Gestión

No abrimos toda la red de Gestión, sino que permitimos únicamente la conexión necesaria

Finalmente, repetimos las pruebas para comprobar que los usuarios podían iniciar sesión correctamente

## 14. Automatización de la configuración

Comprobamos que el archivo `gw/provision.sh` carga automáticamente las reglas guardadas en nuestro repositorio

De esta forma, no necesitamos configurar el cortafuegos manualmente cada vez que iniciamos la máquina

También dejamos preparado el procedimiento para aplicar cambios, comprobar las reglas y recuperar el acceso en caso de que nos quedemos fuera del gateway

## 15. La prueba de fuego

Para terminar, comprobamos que toda la configuración funciona correctamente incluso después de destruir y volver a crear el gateway

Primero eliminamos la máquina y después la levantamos de nuevo con Vagrant

```bash
vagrant destroy -f gw
vagrant up gw
```

Una vez creada de nuevo, ejecutamos la batería de pruebas desde las seis máquinas de la práctica para comprobar que todas las reglas se han cargado correctamente

```bash
vagrant ssh gw -c "sudo bash /vagrant/tests/pruebas-cortafuegos.sh"
vagrant ssh adminpc -c "sudo bash /vagrant/tests/pruebas-cortafuegos.sh"
vagrant ssh empleado -c "sudo bash /vagrant/tests/pruebas-cortafuegos.sh"
vagrant ssh www -c "sudo bash /vagrant/tests/pruebas-cortafuegos.sh"
vagrant ssh idp -c "sudo bash /vagrant/tests/pruebas-cortafuegos.sh"
vagrant ssh externo -c "sudo bash /vagrant/tests/pruebas-cortafuegos.sh"
```

Todas las máquinas deben terminar con las pruebas correctas

**Capturas de la prueba de fuego**

![Captura 1](./Prueba_de_fuego_1.png)

![Captura 2](./Prueba_de_fuego_2.png)

Por último, comprobamos que la configuración también se mantiene después de detener y volver a iniciar el gateway

```bash
vagrant halt gw
vagrant up gw
```

Con esta última comprobación verificamos que el cortafuegos se configura automáticamente y que no es necesario modificar nada a mano después de recrear la máquina