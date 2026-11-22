
# 03 - Servicio SSH

## Introducción

En esta etapa se configuró el acceso remoto mediante SSH en CentOS Stream 10. Se modificó el puerto predeterminado del servicio para utilizar el puerto TCP 2222 y se realizaron pruebas de conexión desde Windows.

## 1. Arquitectura y Requisitos

Los elementos utilizados para el acceso remoto son:

| Elemento | Configuración |
|---|---|
| Servicio | OpenSSH |
| Servicio del sistema | sshd |
| Puerto predeterminado | 22 TCP |
| Puerto configurado | 2222 TCP |
| Archivo de configuración | /etc/ssh/sshd_config |
| Usuario remoto | estebancentos |
| Nombre utilizado | ssh.esteban.lab |
| Dirección IP | 192.168.56.101 |
| Cliente de conexión | PowerShell / MobaXterm |

SSH permite administrar el servidor de forma remota mediante una conexión cifrada.

## 2. Despliegue y Configuración

### Respaldo de la configuración original

Antes de modificar el archivo de configuración se realizó una copia de seguridad:

```bash
sudo mkdir -p /root/backups_interciclo
sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.bak
sudo ls -lh /root/backups_interciclo/
```

<img width="634" height="104" alt="evidencia 17" src="https://github.com/user-attachments/assets/e4bcc7e0-f6fa-4531-90cb-dbf4f339f1b6" />

La captura muestra el respaldo del archivo `sshd_config`.

### Comprobación del estado inicial de SSH

Se revisó el estado del servicio:

```bash
sudo systemctl status sshd --no-pager
```

También se consultó el puerto configurado inicialmente:

```bash
sudo grep -nE '^[[:space:]]*Port' /etc/ssh/sshd_config
```

<img width="632" height="459" alt="evidencia 18" src="https://github.com/user-attachments/assets/5ea15662-9ecf-4076-9460-cb2a95fe3355" />

En la captura se observa que inicialmente el servicio escuchaba en el puerto 22.

### Modificación del puerto SSH

Se editó el archivo:

```bash
sudo nano /etc/ssh/sshd_config
```

Se estableció el siguiente parámetro:

```text
Port 2222
```

<img width="632" height="777" alt="evidencia 19" src="https://github.com/user-attachments/assets/c1c44598-8b41-4e4e-bd1c-d53c3505c2e1" />

La configuración muestra el nuevo puerto establecido para el servicio SSH.

### Validación de la configuración

Antes de continuar se verificó la sintaxis del archivo:

```bash
sudo sshd -t
```

Este comando permite comprobar que la configuración de SSH no tenga errores de sintaxis.

## 3. Aseguramiento de Seguridad SELinux/Firewall

### Configuración de SELinux

Se consultaron los puertos permitidos para el tipo de servicio SSH:

```bash
sudo semanage port -l | grep ssh_port_t
```

Se agregó el puerto 2222 al tipo correspondiente de SELinux:

```bash
sudo semanage port -a -t ssh_port_t -p tcp 2222
```

Después se volvió a consultar la configuración:

```bash
sudo semanage port -l | grep ssh_port_t
```

<img width="632" height="114" alt="evidencia 20" src="https://github.com/user-attachments/assets/ae49d5ff-fd18-4ce4-8091-d925fd929bf9" />

La salida muestra los puertos TCP 2222 y 22 asociados al tipo `ssh_port_t`.

### Configuración del Firewall

Se permitió el nuevo puerto en el firewall:

```bash
sudo firewall-cmd --permanent --add-port=2222/tcp
```

<img width="632" height="55" alt="evidencia 21" src="https://github.com/user-attachments/assets/19c03427-4725-47e2-a10f-b2043d6683bc" />

La salida del comando muestra `success`, indicando que la regla fue agregada correctamente.

### Configuración del archivo hosts en Windows

Se agregó una asociación entre la dirección IP del servidor y el nombre `ssh.esteban.lab` en el archivo `hosts` de Windows:

```text
192.168.56.101 ssh.esteban.lab
```
<img width="1411" height="672" alt="evidencia 22" src="https://github.com/user-attachments/assets/3734f54d-0258-4a58-844d-3d720c7bdb2a" />

Esta configuración permite utilizar el nombre del servidor para realizar la conexión SSH desde Windows.

## 4. Pruebas de Aceptación y Troubleshooting

### Prueba de conectividad

Desde PowerShell se comprobó la resolución y conectividad del nombre del servidor:

```powershell
ping ssh.esteban.lab
```

La salida mostró respuestas desde `192.168.56.101`.

### Prueba de conexión SSH

Se realizó la conexión utilizando el puerto 2222:

```powershell
ssh -p 2222 estebancentos@ssh.esteban.lab
```
<img width="1427" height="681" alt="evidencia 23" src="https://github.com/user-attachments/assets/3e928cf5-def5-4c74-9975-c5f7fa09efc9" />


La captura muestra la conexión remota y el inicio de sesión en el servidor CentOS Stream 10.

### Resultado

El servicio SSH quedó configurado para utilizar el puerto TCP 2222. Se incorporó el puerto a la política de SELinux y se agregó una regla al firewall.

La prueba desde PowerShell muestra el acceso remoto al servidor utilizando el usuario `estebancentos` y el nombre `ssh.esteban.lab`.
