# Sprint Review 2

## Sprint Review - Sprint 2

### Información General

| Campo | Detalle |
|---|---|
| Fecha | 23 de octubre de 2025 |
| Hora | 9:00 AM |
| Participantes | Developers: Tania Catalina Lugo Hernández, Nicolás Ramírez Olmos |

---

### Objetivo del Sprint

El objetivo de este Sprint fue implementar la funcionalidad completa de gestionar el casillero virtual, junto con la gestión del peso y la búsqueda de productos dentro de dicho casillero, de esta manera lograr darle un correcto seguimiento al cumplimiento de las HU.

---

### Historias de Usuario Entregadas

| Código | Nombre de la Historia | Estado | Responsable |
|---|---|---|---|
| HU005 | Eliminar artículos del casillero | Completada | nramirezo3@ucentral.edu.co |
| HU006 | Explorar marcas disponibles | Completada | tlugoh@ucentral.edu.co |
| HU007 | Buscar marca por nombre | Completada | nramirezo3@ucentral.edu.co |
| HU008 | Ver costo estimado de importación al agregar prendas | Completada | tlugoh@ucentral.edu.co |

---

### Requerimientos Funcionales Implementados

- RQ-3: Permitir a los clientes crear y administrar su casillero virtual donde podrán agregar, editar o eliminar prendas seleccionadas antes de realizar la importación.  
- RQ-4: Permitir a los clientes visualizar un catálogo de prendas filtrando por marca, talla, color, precio y tipo de prenda.  
- RQ-8: Una vez seleccionadas todas las prendas a comprar desde el panel del casillero virtual, al aprobar la compra se mostrará una ventana de resumen de todos los productos a pagar, en esta se incluirá información de peso, costo, tipo de prendas, lugar de entrega y tiempo estimado de llegada.  

---

### Resumen técnico de funcionalidades

#### Backend
Se implementaron todas las funcionalidades y llamados desde los recursos tanto del casillero como del artículo, estableciendo una asociación de 1 a 1 entre usuario y casillero y una relación de 1 a muchos entre casillero y artículos.  
Esto asegura que cada usuario registrado dentro de la aplicación no pueda acceder a otro casillero que no le corresponda.  
También se configuró la búsqueda por características de los productos en la pantalla del casillero, sin embargo, no bajo todos los parámetros establecidos en la HU (esta funcionalidad se mejorará para el próximo Sprint).

#### Frontend
Se desarrollaron las pantallas para la gestión del casillero y para agregar artículos dentro del mismo.  
Toda la lógica de los llamados al backend quedó establecida correctamente, generando las respuestas adecuadas en la base de datos, lo cual fue comprobado mediante pruebas en **Talend API Tester** (respuestas 200 exitosas).

---

### Demostración de funcionamiento
[Video de Review Sprint #2](https://youtu.be/Mr56v3cGjTQ)

---

### Cumplimiento Sprint #2

| Métrica | Resultado |
|---|---|
| Historias de usuario planificadas | 4 |
| Historias completadas | 4/4 (100%) |
| Porcentaje de cumplimiento | 100% |

---

### Próximos Pasos

Para el siguiente Sprint se planea implementar las historias HU009, HU010 y HU013, relacionadas con:
- Estimar el costo total del envío.
- Confirmar la compra desde el casillero.
- Recibir notificaciones del estado del envío.
