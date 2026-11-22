
# 01 - Servicio DNS

## Introducción

En esta etapa se configuró el servicio DNS utilizando BIND en CentOS Stream 10. El objetivo es permitir la resolución del nombre del servidor web mediante el dominio `esteban.lab`.

## 1. Arquitectura y Requisitos

El servicio DNS utiliza los siguientes elementos:

| Elemento | Configuración |
|---|---|
| Software | BIND |
| Paquetes | bind y bind-utils |
| Dominio | esteban.lab |
| Puerto | 53 TCP/UDP |
| Archivo principal | /etc/named.conf |
| Archivo de zona | /var/named/esteban.lab.zone |
| Servicio | named |

El servicio DNS permite asociar nombres de dominio con direcciones IP. En este proyecto se utiliza para resolver el nombre `web.esteban.lab` hacia la dirección `192.168.56.101`.

## 2. Despliegue y Configuración

### Instalación de BIND

Primero se actualizó la caché de metadatos de los repositorios:

```bash
sudo dnf makecache
```

Después se instalaron los paquetes necesarios:

```bash
sudo dnf install -y bind bind-utils
```

Para comprobar los paquetes instalados se utilizó:

```bash
rpm -q bind bind-utils
```
<img width="638" height="533" alt="evidencia 6" src="https://github.com/user-attachments/assets/178a44ce-b724-4fd5-8d8b-d1db923bbacb" />

<img width="638" height="638" alt="evidencia 6 1" src="https://github.com/user-attachments/assets/94332bfa-ba54-4d41-93f1-fc8d4e05c6f7" />

<img width="638" height="306" alt="evidencia 6 2" src="https://github.com/user-attachments/assets/8fc01f5f-9d9c-49a9-b990-7aa04b674a11" />


La capturas muestra el proceso de instalación de BIND y la verificación de los paquetes instalados.

### Respaldo del archivo de configuración

Antes de realizar cambios se creó una copia de seguridad del archivo principal:

```bash
sudo cp -a /etc/named.conf /root/backups_interciclo/named.conf.$(date +%F_%H%M%S)
```

Para comprobar el respaldo:

```bash
sudo ls -lh /root/backups_interciclo/
```
<img width="630" height="121" alt="evidencia 7" src="https://github.com/user-attachments/assets/cde2541c-b794-49d7-b43b-89ace373e1a4" />

Se observa la copia de seguridad del archivo `named.conf` dentro del directorio de respaldos.

### Configuración de BIND

El archivo principal del servicio DNS se encuentra en:

```text
/etc/named.conf
```

Para visualizar su contenido se utilizó:

```bash
sudo cat /etc/named.conf
```
<img width="638" height="551" alt="evdencia 8 " src="https://github.com/user-attachments/assets/47ec7f35-a384-42bd-a0d4-c56bb739eb49" />

<img width="638" height="654" alt="evidencia 8 1" src="https://github.com/user-attachments/assets/44d4b5f4-2379-441c-9078-6db6c3ea765a" />

En esta configuración se revisan las opciones generales del servicio DNS, el puerto de escucha y los parámetros de funcionamiento.

### Configuración y validación de la zona

El archivo de zona utilizado para el dominio es:

```text
/var/named/esteban.lab.zone
```

Se asignaron permisos al archivo:

```bash
sudo chmod 640 /var/named/esteban.lab.zone
```

Luego se comprobó la zona con:

```bash
sudo named-checkzone esteban.lab /var/named/esteban.lab.zone
```
<img width="638" height="126" alt="evidencia 9" src="https://github.com/user-attachments/assets/a5364c45-8fa0-4627-a88d-8bf574ac8310" />

El resultado mostrado fue:

```text
zone esteban.lab/IN: loaded serial 2026112101
OK
```

Esto indica que la comprobación de sintaxis y carga de la zona fue satisfactoria.

## 3. Aseguramiento de Seguridad SELinux/Firewall

Se verificó la configuración del servicio DNS y se habilitó el servicio DNS en el firewall.

Comandos utilizados:

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --zone=public --add-service=dns
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-all
```
<img width="638" height="62" alt="evidencia 10" src="https://github.com/user-attachments/assets/b8a5ddd9-8169-4894-83b1-cdc69a96f992" />

<img width="638" height="586" alt="evidencia 10 1" src="https://github.com/user-attachments/assets/2de4fdfb-7a5e-4f32-927a-0ff56eab24a9" />

La salida muestra que el servicio `dns` está permitido en la zona `public`.

También se comprobó el modo de SELinux:

```bash
getenforce
```

El resultado observado fue `Enforcing`.

## 4. Pruebas de Aceptación y Troubleshooting

### Validación de configuración

Se ejecutó el siguiente comando para revisar la configuración de BIND:

```bash
sudo named-checkconf
```

La comprobación se realizó antes de iniciar el servicio.

### Inicio y comprobación del servicio

Se habilitó e inició el servicio DNS:

```bash
sudo systemctl enable --now named
```

Para revisar su estado:

```bash
sudo systemctl status named
```

<img width="638" height="464" alt="evidencia 11" src="https://github.com/user-attachments/assets/5d519999-8a1c-4bff-9cc0-3e3e25f479f5" />

La salida muestra el servicio `named` en estado `active (running)`.

### Prueba de resolución DNS

Se realizó una consulta local utilizando `dig`:

```bash
dig @127.0.0.1 web.esteban.lab
```

<img width="638" height="427" alt="evidencia 12" src="https://github.com/user-attachments/assets/2398f4d8-cead-4efd-85a9-41877fb08d18" />

El resultado muestra:

```text
status: NOERROR
web.esteban.lab.    IN    A    192.168.56.101
```

Esto confirma que el servidor DNS resolvió correctamente el nombre `web.esteban.lab` hacia la dirección IP `192.168.56.101`.

### Resultado

El servicio BIND quedó instalado, configurado y activo. La zona `esteban.lab` pasó la comprobación con `named-checkzone` y la consulta DNS mediante `dig` devolvió el resultado esperado.
