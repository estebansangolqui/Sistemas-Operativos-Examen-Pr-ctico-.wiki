
# 00 - Entorno Base

## Introducción

En este proyecto se realizó la configuración de un servidor virtual utilizando Oracle VirtualBox y el sistema operativo CentOS Stream 10. El servidor se preparó para implementar servicios de red como DNS, HTTPD y SSH, aplicando configuraciones básicas de seguridad y realizando pruebas de funcionamiento.

## 1. Arquitectura y Requisitos

### Arquitectura del entorno

El entorno de trabajo está compuesto por los siguientes elementos:

| Elemento | Configuración |
|---|---|
| Virtualizador | Oracle VirtualBox |
| Sistema operativo | CentOS Stream 10 |
| Nombre del servidor | srv-esteban |
| Usuario | estebancentos |
| Dirección IP del servidor | 192.168.56.101 |
| Dominio principal | esteban.lab |
| Directorio de respaldos | /root/backups_interciclo |
| Seguridad | SELinux Enforcing |

El servidor utiliza interfaces de red virtuales para su conexión. La interfaz `enp0s3` corresponde a la red NAT y la interfaz `enp0s8` se utiliza para la red Host-Only.

### Evidencia 1. Identificación del sistema

<img width="631" height="555" alt="evidencia 1" src="https://github.com/user-attachments/assets/a6df7d0d-2189-4bab-81f9-4e37903e638c" />

La captura muestra la versión de CentOS Stream 10, el usuario del sistema, el nombre inicial del equipo y la prueba de conectividad hacia una dirección externa.

### Evidencia 2. Interfaces de red y seguridad

<img width="631" height="511" alt="evidencia 2" src="https://github.com/user-attachments/assets/941dd98e-b116-48d5-9634-503c3b8f886b" />

Se identifican las interfaces de red, sus direcciones IP y el estado de SELinux mediante el comando `getenforce`, cuyo resultado es `Enforcing`.

## 2. Despliegue y Configuración

### Configuración del nombre del servidor

Se estableció el nombre del equipo como `srv-esteban` mediante el siguiente comando:

```bash
sudo hostnamectl set-hostname srv-esteban
```

Para comprobar el cambio se ejecutó:

```bash
hostnamectl
```
<img width="631" height="538" alt="evidencia 3" src="https://github.com/user-attachments/assets/3f9e18ae-75a7-4532-a4ff-733624c0fccd" />

La salida confirma que el nombre estático del servidor es `srv-esteban`.

### Creación del directorio de respaldos

Se creó un directorio para almacenar copias de seguridad de los archivos de configuración:

```bash
sudo mkdir -p /root/backups_interciclo
sudo ls -ld /root/backups_interciclo
```

<img width="631" height="89" alt="evidencia 4" src="https://github.com/user-attachments/assets/a0a84483-b2bc-4aad-b0bd-deb8fbc0f102" />

El directorio se encuentra creado y disponible para guardar los respaldos del proyecto.

### Configuración de la red

Se configuró una interfaz de red Host-Only para asignar al servidor la dirección IP `192.168.56.101`.

Comandos utilizados para revisar la configuración:

```bash
ip link show
nmcli device status
nmcli connection show
ip -4 -br addr
```
<img width="638" height="635" alt="evidencia 5" src="https://github.com/user-attachments/assets/ca892d69-e230-4b8b-acd9-ffcc10ae58c5" />


La salida muestra la interfaz `enp0s8` con la dirección `192.168.56.101/24`.

## 3. Aseguramiento de Seguridad SELinux/Firewall

Se verificó que SELinux estuviera habilitado en modo obligatorio:

```bash
getenforce
```

Resultado observado:

```text
Enforcing
```

También se comprobó el estado de la red y de los servicios de protección del sistema.

El directorio de respaldos se encuentra en una ubicación administrativa del sistema:

```text
/root/backups_interciclo/
```

## 4. Pruebas de Aceptación y Troubleshooting

Se realizó una prueba de conectividad hacia una dirección externa:

```bash
ping -c 10 8.8.8.8
```

La captura muestra 10 paquetes transmitidos, 10 recibidos y 0 % de pérdida.

También se realizó una prueba hacia la dirección `192.168.56.1`, en la que se observó una pérdida del 100 % de los paquetes. Este resultado se registra como una prueba de diagnóstico no satisfactoria y no como una prueba de aceptación.

### Resultado

El servidor quedó identificado con el nombre `srv-esteban`, con CentOS Stream 10 instalado, SELinux en modo `Enforcing` y la dirección de red Host-Only `192.168.56.101`.

El entorno quedó preparado para configurar los servicios DNS, HTTPD y SSH.
