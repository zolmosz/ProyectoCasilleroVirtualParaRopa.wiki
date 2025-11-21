
![Diagrama de Despliegue - Upper](https://github.com/user-attachments/assets/d86b1a8f-a49d-4129-a5da-292ac94d96f3)

El diagrama de despliegue muestra una estructura lógica de lo que es la arquitectura física de la solución Upper, en este se muestran como se interconectan los distintos componentes entre sí cumpliendo la función de "nodos", además de esto, se presenta el orden de la distribución tanto de los recursos de nube como de los recursos locales necesarios para el correcto funcionamiento de la aplicación.

El procesamiento de las tareas o servicios se distribuye en los siguiente segmentos:

- APK: Ejecuta la parte relacionada con el front conectado a los respectivos llamados a los endpoints del back
- Backend Java/Quarkus: Este back se puede desplegar de manera local de momento.
- Base de datos (PostgreSQL / Render): Gestiona el almacenamiento de la información manipulada por el back pero enviada desde el front.

# Arquitectura General del Despliegue

# 1. Dispositivo Android
 * En este se ejecuta el APK y se consumen los respectivos servicios creados en el backend por medio de la interfaz de usuario.

# 2. Servidor Backend (JAR)
 * Este fue construido en Quarkus y se encarga de exponer todos los endpoints REST para gestionar los usuarios, sus compras y el historial de dichas compras.

# 3. Base de Datos PostgreSQL (Render)
 * Se encuentra la base de datos desplegada propiamente en un servicio en la nube llamado "Render" y almacena todos los datos ingresados desde el APK y procesados por los correspondientes endpoints.