# Implantación de Servidor Web Nginx

Este repositorio documenta la instalación, configuración y casos prácticos de uso de Nginx como alternativa a Apache en la asignatura de Implantación de Aplicaciones Web (IAW).

## 1. Introducción
**Nginx** (pronunciado "engine-x") es un servidor web de código abierto, proxy inverso, equilibrador de carga y caché HTTP. Fue creado para resolver el "problema C10k" (manejar 10.000 conexiones concurrentes). A diferencia de los servidores tradicionales, Nginx utiliza una **arquitectura basada en eventos** y asíncrona, lo que lo hace extremadamente ligero y rápido, especialmente para servir contenido estático y gestionar altas cargas de tráfico.

## 2. Comparativa: Nginx vs. Apache

| Característica | Apache HTTP Server | Nginx |
| :--- | :--- | :--- |
| **Arquitectura** | Basada en procesos o hilos (un hilo por conexión). | Basada en eventos (asíncrona, no bloqueante). |
| **Contenido Estático** | Bueno, pero consume más recursos. | Excelente, sirve estáticos mucho más rápido. |
| **Contenido Dinámico** | Lo procesa nativamente (ej. `mod_php`). | Requiere un procesador externo (ej. `PHP-FPM`). |
| **Configuración** | Descentralizada (permite archivos `.htaccess`). | Centralizada (solo en archivos `.conf` principales). |
| **Rendimiento** | Se degrada con muchas conexiones concurrentes. | Mantiene el rendimiento bajo alta concurrencia. |

## 3. Instalación

Para instalar Nginx en un sistema basado en Debian/Ubuntu, utilizamos los siguientes comandos:

```bash
# Actualizar repositorios
sudo apt update

# Instalar Nginx
sudo apt install nginx -y

# Comprobar estado del servicio
sudo systemctl status nginx
