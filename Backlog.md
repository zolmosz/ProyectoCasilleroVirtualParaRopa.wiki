# Product Backlog Priorizado

| Código | HU | PHU* | Sprint1 | Sprint2 | Responsable |
|--------|----|------|---------|---------|-------------|
| HU001 | Registrar usuario en la aplicación móvil | M | X |   |   |
| HU002 | Inicio de sesión | S | X |   |   |
| HU003 | Recuperar y cambiar contraseña | S |   | X |   |
| HU004 | Crear y administrar casillero virtual | L | X |   |   |
| HU005 | Explorar marcas, outlets y ofertas | L |   | X |   |
| HU006 | Buscar productos específicos | M |   | X |   |
| HU007 | Calcular capacidad de envío | M | X |   |   |
| HU008 | Calcular costo de envío estimado | L |   | X |   |
| HU009 | Confirmar compra desde el casillero | L |   | X |   |
| HU010 | Editar perfil personal | M |   | X |   |
| HU011 | Gestionar métodos de pago | L |   | X |   |
| HU012 | Recibir notificaciones de estado | M | X |   |   |
| HU013 | Consultar historial de compras | M |   | X |   |
| HU014 | Aplicar cupones o descuentos | S |   | X |   |
| HU015 | Evaluar experiencia de compra | S |   | X |   |

PHU* = Puntos de Historia de Usuario (Story Points)  
S = Small, M = Medium, L = Large

# Sprint Backlog (1)

| Código | HU | PHU* | Responsable |
|--------|----|------|-------------|
| HU001 | Registrar usuario en la aplicación móvil | M |   |
| HU002 | Inicio de sesión | S |   |
| HU004 | Crear y administrar casillero virtual | L |   |
| HU007 | Calcular capacidad de envío | M |   |
| HU012 | Recibir notificaciones de estado | M |   |


# Sprint Backlog (2)

| Código | HU | PHU* | Responsable |
|--------|----|------|-------------|
| HU003 | Recuperar y cambiar contraseña | S |   |
| HU005 | Explorar marcas, outlets y ofertas | L |   |
| HU006 | Buscar productos específicos | M |   |
| HU008 | Calcular costo de envío estimado | L |   |
| HU009 | Confirmar compra desde el casillero | L |   |
| HU010 | Editar perfil personal | M |   |
| HU011 | Gestionar métodos de pago | L |   |
| HU013 | Consultar historial de compras | M |   |
| HU014 | Aplicar cupones o descuentos | S |   |
| HU015 | Evaluar experiencia de compra | S |   |

## TAREAS

### HU001 – Registrar usuario en la aplicación móvil
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 1.1 | Diseñar formulario de registro con campos (correo, contraseña, nombre) | 2 |
| 1.2 | Implementar validación de correo y longitud mínima de contraseña | 3 |
| 1.3 | Programar lógica de registro en base de datos con contraseñas en hash | 4 |
| 1.4 | Implementar confirmación de registro por correo | 3 |
| 1.5 | Realizar pruebas unitarias de autenticación | 2 |
| 1.6 | Documentar endpoints de registro | 1 |
**Subtotal HU001: 15 horas**

---

### HU002 – Inicio de sesión
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 2.1 | Diseñar pantalla de login con correo y contraseña | 2 |
| 2.2 | Implementar validación de credenciales | 3 |
| 2.3 | Conectar login con base de datos de usuarios | 3 |
| 2.4 | Implementar manejo de errores en login | 2 |
| 2.5 | Realizar pruebas unitarias de login | 2 |
**Subtotal HU002: 12 horas**

---

### HU003 – Recuperar y cambiar contraseña
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 3.1 | Diseñar pantalla de recuperación de contraseña | 2 |
| 3.2 | Implementar validación de correo registrado | 2 |
| 3.3 | Programar envío de enlace para restablecer contraseña | 3 |
| 3.4 | Implementar cambio de contraseña con validaciones | 3 |
| 3.5 | Realizar pruebas de recuperación de contraseña | 2 |
**Subtotal HU003: 12 horas**

---

### HU004 – Crear y administrar casillero virtual
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 4.1 | Diseñar estructura de casillero en la base de datos | 4 |
| 4.2 | Implementar pantalla de creación de casillero | 3 |
| 4.3 | Permitir agregar y eliminar productos del casillero | 4 |
| 4.4 | Implementar edición de casillero | 3 |
| 4.5 | Realizar pruebas de gestión de casillero | 2 |
**Subtotal HU004: 16 horas**

---

### HU005 – Explorar marcas, outlets y ofertas
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 5.1 | Diseñar vista de exploración con marcas y filtros | 3 |
| 5.2 | Implementar conexión con API de productos/ofertas | 4 |
| 5.3 | Implementar paginación o scroll infinito | 3 |
| 5.4 | Agregar opción de ver detalles del producto | 3 |
| 5.5 | Realizar pruebas de exploración | 2 |
**Subtotal HU005: 15 horas**

---

### HU006 – Buscar productos específicos
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 6.1 | Diseñar barra de búsqueda con filtros (nombre, marca, categoría) | 3 |
| 6.2 | Implementar búsqueda en base de datos de productos | 3 |
| 6.3 | Optimizar búsqueda con autocompletado | 4 |
| 6.4 | Implementar paginación de resultados | 2 |
| 6.5 | Realizar pruebas de búsqueda | 2 |
**Subtotal HU006: 14 horas**

---

### HU007 – Calcular capacidad de envío
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 7.1 | Definir reglas de peso y capacidad por caja | 3 |
| 7.2 | Programar algoritmo de cálculo de capacidad | 4 |
| 7.3 | Conectar algoritmo con casillero del usuario | 3 |
| 7.4 | Implementar visualización del cálculo en la app | 3 |
| 7.5 | Realizar pruebas de cálculo | 2 |
**Subtotal HU007: 15 horas**

---

### HU008 – Calcular costo de envío estimado
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 8.1 | Diseñar lógica de cálculo en base a peso del paquete | 4 |
| 8.2 | Implementar tabla de tarifas por peso | 3 |
| 8.3 | Conectar cálculo con casillero del usuario | 3 |
| 8.4 | Mostrar desglose del costo al usuario | 3 |
| 8.5 | Realizar pruebas de estimación de costos | 2 |
**Subtotal HU008: 15 horas**

---

### HU009 – Confirmar compra desde el casillero
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 9.1 | Diseñar pantalla de confirmación de compra | 2 |
| 9.2 | Implementar flujo de checkout vinculado al casillero | 4 |
| 9.3 | Integrar validación de métodos de pago | 4 |
| 9.4 | Confirmar estado de pedido en base de datos | 3 |
| 9.5 | Realizar pruebas del flujo de compra | 3 |
**Subtotal HU009: 16 horas**

---

### HU010 – Editar perfil personal
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 10.1 | Diseñar formulario de edición de datos (nombre, dirección, etc.) | 3 |
| 10.2 | Implementar actualización en base de datos | 3 |
| 10.3 | Agregar validaciones de campos | 2 |
| 10.4 | Permitir carga/cambio de foto de perfil | 3 |
| 10.5 | Realizar pruebas de edición de perfil | 2 |
**Subtotal HU010: 13 horas**

---

### HU011 – Gestionar métodos de pago
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 11.1 | Diseñar módulo de gestión de tarjetas y cuentas | 3 |
| 11.2 | Implementar encriptación de datos sensibles | 4 |
| 11.3 | Conectar con pasarela de pagos | 5 |
| 11.4 | Permitir agregar, editar y eliminar métodos de pago | 3 |
| 11.5 | Realizar pruebas de integración | 3 |
**Subtotal HU011: 18 horas**

---

### HU012 – Recibir notificaciones de estado
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 12.1 | Configurar sistema de notificaciones push | 4 |
| 12.2 | Implementar notificaciones para cambios de estado de compra | 3 |
| 12.3 | Diseñar plantilla de notificación | 2 |
| 12.4 | Probar envío de notificaciones en dispositivos móviles | 3 |
**Subtotal HU012: 12 horas**

---

### HU013 – Consultar historial de compras
| ID  | Actividad | Horas Estimadas |
|-----|-----------|-----------------|
| 13.1 | Diseñar pantalla de historial con lista de compras | 3 |
| 13.2 | Implementar consulta de compras en base de datos | 4 |
| 13.3 | Agregar filtros por fecha, estado o producto | 3 |
| 13.4 | Realizar pruebas del historial | 2 |
**Subtotal HU013: 12 horas**

---

