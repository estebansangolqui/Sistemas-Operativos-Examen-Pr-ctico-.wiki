
# 02 - Servicio HTTPD

## Introducción

En esta etapa se trabajó con el servidor web Apache HTTPD en CentOS Stream 10. Se preparó una página web personalizada para comprobar el funcionamiento del servicio mediante el dominio `web.esteban.lab`.

## 1. Arquitectura y Requisitos

Los elementos utilizados para el servicio web son:

| Elemento | Configuración |
|---|---|
| Servicio | HTTPD |
| Servidor web | Apache |
| Puerto | 80 TCP |
| Directorio web | /var/www/html/ |
| Archivo principal | index.html |
| Dominio | web.esteban.lab |
| Dirección IP | 192.168.56.101 |

Apache permite publicar páginas web para que puedan consultarse desde un navegador mediante una dirección IP o un nombre de dominio.

## 2. Despliegue y Configuración

### Preparación de la página web

Se trabajó con el archivo `index.html`, que contiene información personalizada del proyecto.

La página incluye:

- Bienvenida a CentOS Stream 10.
- Nombre de Esteban Sangolqui.
- Imagen institucional de UcuencaTEC.
- Información relacionada con CentOS Stream.

El archivo editado se preparó para publicarse en el directorio web:

```text
/var/www/html/
```
<img width="635" height="768" alt="evidencia 13" src="https://github.com/user-attachments/assets/7b93595a-13f7-4d33-8222-8adb2efcfda8" />

La captura muestra el código HTML de la página personalizada.

### Comprobación del directorio web

Se verificó la existencia del directorio principal de Apache:

```bash
ls -ld /var/www/html
```
<img width="638" height="40" alt="evidencia 14" src="https://github.com/user-attachments/assets/3b84e1c5-014d-4b60-b1d2-bd318463719e" />

El directorio `/var/www/html` se encuentra disponible para alojar los archivos del sitio web.

### Comprobación del servicio HTTPD

Se consultó el estado del servicio Apache mediante:

```bash
sudo systemctl status httpd
```

<img width="638" height="458" alt="evidencia 15" src="https://github.com/user-attachments/assets/908d4b61-5301-41be-82a4-901b4bde698d" />

La salida muestra que el servicio `httpd` se encuentra en estado `active (running)` y habilitado.

## 3. Aseguramiento de Seguridad SELinux/Firewall

Se comprobó que SELinux continuara en modo `Enforcing`:

```bash
getenforce
```

También se verificó que el firewall estuviera activo y que permitiera el servicio HTTP:

```bash
sudo systemctl status firewalld
sudo firewall-cmd --list-all
```
<img width="638" height="575" alt="15 1" src="https://github.com/user-attachments/assets/2242c79c-d8e9-4b6f-b686-d00d5ff8b9ec" />

En la salida del firewall se observa el servicio `http` dentro de los servicios permitidos de la zona activa.

El servicio web utiliza el puerto TCP 80 para atender las solicitudes HTTP.

## 4. Pruebas de Aceptación y Troubleshooting

### Prueba desde el navegador

Se abrió el dominio del servidor web desde el navegador:

```text
http://web.esteban.lab
```

<img width="1600" height="847" alt="evidencia 16" src="https://github.com/user-attachments/assets/d6bd019c-c351-469c-8a6c-7697b7986675" />

La captura muestra la página personalizada cargada en el navegador, con el nombre del estudiante y la imagen institucional.

### Resultado

El servicio Apache HTTPD se encuentra activo y la página web personalizada se visualiza mediante el dominio `web.esteban.lab`.

La resolución del dominio se apoya en el servicio DNS configurado en la etapa anterior.
