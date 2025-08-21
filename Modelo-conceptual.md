<img width="380" height="685" alt="image" src="https://github.com/user-attachments/assets/1e089272-5e01-4af5-8d5c-26c2a4b1acd5" />

----------------------------------------------

| Concepto           | Descripción                                                                                   | Observaciones |
|--------------------|-----------------------------------------------------------------------------------------------|---------------|
| Usuario            | Representa a las personas que usan la aplicación para comprar ropa importada.                 | Cada usuario gestiona su propio casillero. |
| CasilleroVirtual   | Representa el espacio digital donde el usuario guarda las prendas que desea importar.          | Se pueden editar o eliminar prendas en cualquier momento. |
| Prenda             | Representa las prendas disponibles para compra. Incluye datos como peso, precio, talla y color.| El peso de la prenda influye en el cálculo del costo de envío. |
| Caja               | Representa el contenedor físico de envío, donde se calcula cuántas prendas caben según el peso.| El costo de importación depende del peso total de la caja. |
| Marca              | Representa la marca de la prenda.                                                             | Una marca puede tener varias prendas. |
| Usuario–Casillero  | Relaciona a un usuario con su casillero virtual.                                               | Relación 1 a 1. |
| Casillero–Prenda   | Relaciona el casillero con las prendas que contiene.                                           | Relación de muchos a muchos. |
| Prenda–Marca       | Relaciona una prenda con su marca correspondiente.                                             | Relación muchos a 1. |
| Casillero–Caja     | Relaciona el casillero con las cajas que agrupa según peso.                                    | Relación 1 a muchos. |






