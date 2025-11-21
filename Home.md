## Proyecto: Casillero Virtual para Ropa Importada
Este proyecto consistirá en el desarrollo de una app móvil para gestionar las compras de prendas de vestir desde el exterior, los miembros que realizarán dicho proyecto son:
|Integrante|Correo|Rol|
|--|--|--|
|Tania Catalina Lugo Hernández|tlugoh@ucentral.edu.co|Desarrolladora|
|Nicolás Ramírez Olmos|nramirezo3@ucentral.edu.co|Desarrollador|
|Giovanny Alexander Briceño|gbricenor@ucentral.edu.co|Asesor|

## Detalle

Este aplicativo tiene un backend que fue desarrollado en Quarkus y un frontend desarrollado en Flutter (propiamente en lenguaje dart).

## Backend

El backend al ser desarrollado en Quarkus es basado en el lenguaje de programación java, se emplearon las respectivas dependencias como Lombok, Hibernate y la respectiva conexión a una base de datos PostgreSQL para gestionar los API o los llamados desde la aplicación por medio de los endpoints RESTful utilizados para cada servicio; además de esto, se utilizó la metodología ágil de SCRUM, esto se refleja en el constante seguimiento de los sprint, los dailys y las reviews ubicadas en esta misma wiki.

## Frontend

Como se hizo mención anteriormente, se utilizó Flutter basado en el lenguaje Dart para desarrollar la aplicación móvil, en esta se dejaron registradas las respectivas pantallas la creación de usuarios, revisión de las marcas, agregar productos o artículos de dichas marcas, una pasarela de pagos (simulada) y un estado final de cómo es el resultado final de la venta realizada, en cada pantalla correspondiente se presentan los datos de los costos, las cantidades y todos los gastos adicionales de importación de los productos; siendo más técnicos ahora, el front se conecta por medio de los llamados al back y todas las modificaciones que se realizan en este apartado, quedan registradas inmediatamente en la base de datos en la nube (render para ser concretos).

Cabe resaltar que este front se alojó en otro repositorio en github, este se encuentra en el siguiente enlace:
[Repositorio Front] (https://github.com/tlugoh-blip/front_casillero_virtual)