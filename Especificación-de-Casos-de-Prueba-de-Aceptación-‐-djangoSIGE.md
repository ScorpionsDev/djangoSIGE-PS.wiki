# Especificación de Casos de Prueba de Aceptación - djangoSIGE

---

## 1. Introducción

El presente documento detalla la **Especificación de Casos de Prueba de Aceptación (CPA)** para el sistema ERP djangoSIGE. Su propósito es definir de forma clara, reproducible y objetiva las especificaciones de diseño de las pruebas para validar los módulos de **Compras**, **Ventas** e **Inventario (Estoque)**.

Este conjunto de pruebas simula escenarios reales de negocio para asegurar que los procesos de adquisición, distribución y control físico de mercaderías respondan con consistencia lógica en la interfaz web de usuario.

---

## 2. Casos de Prueba de Aceptación

### 2.1. Requisito RF-COM-01: Gestión de Presupuesto de Compra

#### COM01-CPA-001: Creación de Presupuesto de Compra con Datos Válidos

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-001` |
| **Descripción** | Verificar que el sistema permita registrar un presupuesto de compra ingresando datos válidos y calculando los subtotales automáticamente. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Usuario autenticado. Proveedor y producto registrados. |
| **Datos de Prueba** | `Fornecedor`: "Proveedor Test 1", `Produto`: "Produto A", `Quantidade`: 10.00, `Vl. Unit.`: 5.00 |
| **Procedimiento** | 1. Navegar al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.<br>2. En la pestaña INFORMACIÓN, rellenar los campos de Fecha de emisión y Fecha de vencimiento, y verificar que el campo Estado se encuentre en "Aberto".<br>3. En la pestaña PROVEEDOR, seleccionar el campo Fornecedor ("Proveedor Test 1").<br>4. En la pestaña PRODUCTOS, ir a la sección de Itens, seleccionar el Producto ("Produto A"), rellenar Cantidad (10.00) y Vl. Unit. (5.00).<br>5. Presionar el botón SALVAR. |
| **Resultado Esperado** | Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación. |

---

#### COM01-CPA-002: Rechazo de Presupuesto con Proveedor Vacío

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-002` |
| **Descripción** | Validar que el sistema impida guardar un presupuesto sin especificar el proveedor. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Usuario autenticado. |
| **Datos de Prueba** | `Fornecedor`: [Vacío]. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.<br>2. Completar la pestaña INFORMACIÓN y la pestaña PRODUCTOS agregando un ítem válido.<br>3. En la pestaña PROVEEDOR, dejar el combo de selección de Fornecedor en blanco.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema bloquea el envío y resalta en rojo el campo de proveedor con un error indicando que es obligatorio. |

---

#### COM01-CPA-003: Rechazo de Presupuesto de Compra Sin Ítems

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-003` |
| **Descripción** | Verificar que el sistema bloquee el registro de un presupuesto vacío (sin líneas de artículos). |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Usuario autenticado. |
| **Datos de Prueba** | `Fornecedor`: "Proveedor Test 1", sin productos agregados. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.<br>2. Completar las pestañas INFORMACIÓN y PROVEEDOR seleccionando "Proveedor Test 1".<br>3. En la pestaña PRODUCTOS, no añadir ningún registro en la tabla de Itens.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema retiene el formulario y muestra una alerta de error indicando que se requiere al menos un ítem. |

---

#### COM01-CPA-004: Edición de Observaciones en Presupuesto Existente

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-004` |
| **Descripción** | Confirmar la edición y persistencia de observaciones generales en un presupuesto creado. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto creado previamente en estado "Aberto". |
| **Datos de Prueba** | `Observações`: "Presupuesto editado para revisión de flete". |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto creado.<br>2. En la pestaña INFORMACIÓN, rellenar el campo de texto libre Observações con los datos de prueba.<br>3. Presionar el botón SALVAR. |
| **Resultado Esperado** | Presupuesto guardado correctamente y observaciones actualizadas al reabrir el formulario. |

---

#### COM01-CPA-005: Copiado de Presupuesto de Compra

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-005` |
| **Descripción** | Validar la funcionalidad de clonado para duplicar presupuestos. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Media |
| **Precondiciones** | Existe un presupuesto registrado previamente. |
| **Datos de Prueba** | Presupuesto en estado "Cancelado" o "Baixado". |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto de prueba.<br>2. Hacer clic en el botón GENERAR COPIA DEL PRESUPUESTO situado en la cabecera.<br>3. Verificar el nuevo formulario autocompletado en estado "Aberto" y presionar el botón SALVAR. |
| **Resultado Esperado** | Creación de un presupuesto duplicado idéntico en estado "Aberto" con un ID único correlativo. |

---

#### COM01-CPA-006: Cancelación de Presupuesto de Compra

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-006` |
| **Descripción** | Validar la transición del estado de un presupuesto a "Cancelado" mediante la acción de la cabecera. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Presupuesto de compra en estado "Aberto". |
| **Datos de Prueba** | Presupuesto de compra seleccionado de la lista. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto de prueba.<br>2. Hacer clic en el botón CANCELAR situado en el encabezado. |
| **Resultado Esperado** | El estado del documento cambia a "Cancelado" y se bloquea su edición posterior. |

---

#### COM01-CPA-007: Control de Vencimiento de Presupuesto

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-007` |
| **Descripción** | Verificar que presupuestos con vencimiento anterior a hoy aparezcan en la lista lógica de vencidos. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Media |
| **Precondiciones** | Fecha de ejecución actual es 29/06/2026. |
| **Datos de Prueba** | `Fecha de vencimiento` (Data de vencimento): "25/06/2026". |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.<br>2. En la pestaña INFORMACIÓN, ingresar una fecha de vencimiento pasada ("25/06/2026").<br>3. Completar los campos de proveedor y artículos, y presionar el botón SALVAR.<br>4. Consultar el listado general de presupuestos de compra. |
| **Resultado Esperado** | El presupuesto recién creado figura en la pestaña o listado de "Vencidos" con su correspondiente indicador. |

---

#### COM01-CPA-008: Validación de Descuento Negativo

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-008` |
| **Descripción** | Validar que el sistema bloquee el ingreso de montos de descuento negativos. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Media |
| **Precondiciones** | Formulario de presupuesto de compra abierto. |
| **Datos de Prueba** | `Desconto`: `-10.00`. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.<br>2. Completar los datos generales de la pestaña de información y la pestaña de proveedor.<br>3. En la pestaña PRODUCTOS, en el campo Desconto ingresar el valor negativo `-10.00`.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema detiene la transacción arrojando un error de validación en el campo de descuento. |

---

#### COM01-CPA-009: Creación de Presupuesto de Compra con Múltiples Artículos

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-009` |
| **Descripción** | Verificar que el sistema calcula correctamente la suma de totales y subtotales al registrar un presupuesto con múltiples líneas de productos y distintas cantidades. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Usuario autenticado. Proveedor y múltiples productos registrados. |
| **Datos de Prueba** | `Fornecedor`: "Proveedor Test 1", Producto A (10.00 unidades a 5.00), Producto B (5.00 unidades a 10.00). |
| **Procedimiento** | 1. Navegar al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.<br>2. En la pestaña INFORMACIÓN, rellenar Fecha de emisión y Fecha de vencimiento.<br>3. En la pestaña PROVEEDOR, seleccionar Fornecedor ("Proveedor Test 1").<br>4. En la pestaña PRODUCTOS, ir a la sección de Itens, añadir el Producto A con cantidad 10.00 y valor unitario 5.00.<br>5. Presionar el botón AÑADIR en la sección de ítems, añadir el Producto B con cantidad 5.00 y valor unitario 10.00.<br>6. Presionar el botón SALVAR. |
| **Resultado Esperado** | Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación y total general calculado en 100.00 (50.00 + 50.00). |

---

#### COM01-CPA-010: Edición de un Presupuesto para Añadir Nuevos Artículos

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM01-CPA-010` |
| **Descripción** | Verificar que al modificar un presupuesto en estado Aberto agregando nuevos artículos en la grilla, el sistema recalcule el total del documento correctamente. |
| **Requisito Asociado** | `RF-COM-01` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto en estado Aberto creado previamente con un producto (total 50.00). |
| **Datos de Prueba** | Agregar Producto B (2.00 unidades a 10.00). |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto guardado en la prueba anterior.<br>2. En la pestaña PRODUCTOS, ir a la sección de Itens y hacer clic en el botón AÑADIR.<br>3. Seleccionar el Producto B, rellenar la cantidad (2.00) y el valor unitario (10.00).<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | Presupuesto editado guardado con éxito y total general actualizado a 70.00 (50.00 + 20.00). |

---

### 2.2. Requisito RF-COM-02: Conversión de Presupuesto a Pedido de Compra

#### COM02-CPA-001: Conversión Exitosa de Presupuesto Aberto

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM02-CPA-001` |
| **Descripción** | Validar la generación de un pedido de compra a partir de un presupuesto en estado "Aberto". |
| **Requisito Asociado** | `RF-COM-02` |
| **Prioridad** | Alta |
| **Precondiciones** | Existe un presupuesto en estado "Aberto". |
| **Datos de Prueba** | ID del presupuesto origen. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto Aberto.<br>2. Hacer clic en el botón GENERAR PEDIDO situado en la cabecera.<br>3. Verificar que el formulario de pedido contenga todos los datos y pulsar el botón SALVAR. |
| **Resultado Esperado** | El pedido de compra se crea con éxito heredando la referencia y los ítems del presupuesto origen. |

---

#### COM02-CPA-002: Rechazo de Conversión de Presupuesto Cancelado

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM02-CPA-002` |
| **Descripción** | Comprobar que el sistema impida generar pedidos a partir de presupuestos cancelados. |
| **Requisito Asociado** | `RF-COM-02` |
| **Prioridad** | Alta |
| **Precondiciones** | Existe un presupuesto en estado "Cancelado". |
| **Datos de Prueba** | ID del presupuesto cancelado. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto cancelado.<br>2. Verificar la cabecera para corroborar si el botón GENERAR PEDIDO está ausente. |
| **Resultado Esperado** | El botón GENERAR PEDIDO está oculto de la interfaz web impidiendo la conversión. |

---

#### COM02-CPA-003: Verificación de Herencia de Descuento y Flete

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM02-CPA-003` |
| **Descripción** | Asegurar que los montos adicionales de flete y descuento se hereden en la conversión. |
| **Requisito Asociado** | `RF-COM-02` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto de compra registrado con descuento de `5.00` y flete de `15.00`. |
| **Datos de Prueba** | ID del presupuesto correspondiente. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto de origen.<br>2. Hacer clic en el botón GENERAR PEDIDO en el encabezado.<br>3. En el formulario de pedido abierto, dirigirse a la pestaña PRODUCTOS y verificar los valores. |
| **Resultado Esperado** | El campo de descuento general y flete muestran los valores `5.00` y `15.00` heredados de forma exacta. |

---

#### COM02-CPA-004: Herencia de Parcelas de Pago

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM02-CPA-004` |
| **Descripción** | Validar que las cuotas de pago configuradas en el presupuesto se copien al pedido. |
| **Requisito Asociado** | `RF-COM-02` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto de origen con plan de pagos guardado previamente. |
| **Datos de Prueba** | ID del presupuesto origen. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Presupuestos de compra, abrir el presupuesto y pulsar el botón GENERAR PEDIDO.<br>2. Ir a la pestaña PAGO en el formulario del pedido de compra generado. |
| **Resultado Esperado** | Las cuotas financieras se precargan con los mismos montos y fechas de vencimiento del origen. |

---

#### COM02-CPA-005: Conversión con ID Inexistente (404)

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM02-CPA-005` |
| **Descripción** | Comprobar la respuesta del sistema al invocar la URL de conversión con una clave primaria inválida. |
| **Requisito Asociado** | `RF-COM-02` |
| **Prioridad** | Baja |
| **Precondiciones** | ID `99999` no está registrado en la base de datos. |
| **Datos de Prueba** | `pk`: `99999`. |
| **Procedimiento** | 1. Ingresar en la barra de direcciones del navegador web la URL directa: `http://localhost:8000/compras/orcamento/gerar-pedido/99999/`. |
| **Resultado Esperado** | El servidor intercepta la petición y responde con un error HTTP 404 de recurso no encontrado. |

---

#### COM02-CPA-006: Cambio de Estado del Presupuesto Origen

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM02-CPA-006` |
| **Descripción** | Verificar que el presupuesto origen cambie su estado interno para denotar su conversión a pedido. |
| **Requisito Asociado** | `RF-COM-02` |
| **Prioridad** | Alta |
| **Precondiciones** | Presupuesto en estado "Aberto". |
| **Datos de Prueba** | ID del presupuesto origen. |
| **Procedimiento** | 1. Abrir el presupuesto Aberto y presionar el botón GENERAR PEDIDO.<br>2. Presionar el botón SALVAR en el formulario del pedido.<br>3. Regresar al módulo de Compras, luego ingresar a Presupuestos de compra y buscar el presupuesto original. |
| **Resultado Esperado** | El estado del presupuesto origen cambia a "Baixado" y ya no es editable. |

---

#### COM02-CPA-007: Modificación de Ítems en Pedido Generado

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM02-CPA-007` |
| **Descripción** | Verificar que el pedido generado permita cambiar ítems o cantidades de forma independiente. |
| **Requisito Asociado** | `RF-COM-02` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto de origen con cantidad de producto `10.00`. |
| **Datos de Prueba** | Cambiar cantidad de `10.00` a `12.00` en el pedido generado. |
| **Procedimiento** | 1. Abrir el presupuesto y hacer clic en el botón GENERAR PEDIDO.<br>2. En la pestaña PRODUCTOS del pedido de compra generado, cambiar la cantidad a `12.00`.<br>3. Presionar el botón SALVAR.<br>4. Regresar a la lista de presupuestos y consultar el presupuesto de origen. |
| **Resultado Esperado** | El pedido se guarda con `12.00` unidades y el presupuesto origen mantiene intactas sus `10.00` unidades iniciales. |

---

#### COM02-CPA-008: Cancelar Pedido Generado sin Alterar Presupuesto

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM02-CPA-008` |
| **Descripción** | Validar que la anulación del pedido generado no impacte destructivamente sobre el presupuesto origen. |
| **Requisito Asociado** | `RF-COM-02` |
| **Prioridad** | Media |
| **Precondiciones** | Pedido creado a partir de un presupuesto y en estado Aberto. |
| **Datos de Prueba** | ID del pedido de compra. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido de prueba.<br>2. Hacer clic en el botón CANCELAR situado en el encabezado del pedido.<br>3. Ir al módulo de Compras, luego ingresar a Presupuestos de compra y revisar el presupuesto de origen. |
| **Resultado Esperado** | El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado. |

---

### 2.3. Requisito RF-COM-03: Gestión de Pedidos de Compra

#### COM03-CPA-001: Pedido Directo con Impacto en Stock

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-001` |
| **Descripción** | Verificar que un pedido con la opción de mover stock activa actualice el inventario físico al ser recibido. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Producto con stock disponible inicial de `10.00` unidades en "Almoxarifado Principal". |
| **Datos de Prueba** | `Quantidade`: `15.00`, `Local de destino`: "Almoxarifado Principal". |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.<br>2. Completar proveedor, seleccionar artículos e ingresar la cantidad de 15.00.<br>3. En la pestaña INVENTARIO, seleccionar el Local de destino ("Almoxarifado Principal") y verificar que la casilla Movimentar estoque esté seleccionada.<br>4. Presionar el botón SALVAR (se crea en estado Aberto).<br>5. En el pedido abierto, presionar el botón REALIZAR PEDIDO (estado cambia a Faturado).<br>6. Presionar el botón RECIBIR PEDIDO (estado cambia a Recebido).<br>7. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias. |
| **Resultado Esperado** | El pedido de compra se recibe con éxito y el stock del producto aumenta de `10.00` a `25.00` unidades. |

---

#### COM03-CPA-002: Pedido Directo sin Impacto en Stock

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-002` |
| **Descripción** | Confirmar que un pedido con la opción de mover stock inactiva no altere el inventario físico al ser recibido. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Stock disponible del producto en `10.00` unidades. |
| **Datos de Prueba** | `Quantidade`: `15.00`, `Movimentar estoque`: `False`. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.<br>2. En la pestaña INVENTARIO, desmarcar la casilla de verificación Movimentar estoque.<br>3. Completar los datos del proveedor e ingresar los ítems con cantidad 15.00, y presionar el botón SALVAR.<br>4. Realizar y recibir el pedido de compra.<br>5. Ir al módulo de Inventario, luego ingresar a Consultar inventario y buscar el producto. |
| **Resultado Esperado** | El pedido se recibe con éxito y el stock en el almacén se mantiene estable en `10.00` unidades. |

---

#### COM03-CPA-003: Edición de Fecha de Entrega

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-003` |
| **Descripción** | Verificar la modificación de la fecha prevista de entrega en pedidos pendientes. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Media |
| **Precondiciones** | Pedido de compra en estado "Aberto". |
| **Datos de Prueba** | `Fecha de entrega` (Data de entrega): "10/07/2026". |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido de prueba.<br>2. En la pestaña INFORMACIÓN, rellenar el campo de fecha de entrega ("10/07/2026").<br>3. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema guarda la nueva fecha de entrega sin arrojar excepciones. |

---

#### COM03-CPA-004: Cancelación de Pedido de Compra en Estado Aberto

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-004` |
| **Descripción** | Validar la anulación de un pedido abierto y comprobar que no genere movimientos de stock. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Pedido de compra en estado "Aberto". |
| **Datos de Prueba** | ID del pedido de compra. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido de prueba.<br>2. Hacer clic en el botón CANCELAR situado en la cabecera.<br>3. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias. |
| **Resultado Esperado** | El pedido cambia a "Cancelado" y no se genera ninguna afectación en las existencias físicas. |

---

#### COM03-CPA-005: Ítem con Cantidad Cero

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-005` |
| **Descripción** | Comprobar que el sistema rechace un pedido que incluya un ítem con cantidad igual a cero. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Formulario de adición de pedido abierto. |
| **Datos de Prueba** | `Quantidade`: `0.00`. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.<br>2. En la pestaña PRODUCTOS, en la tabla de Itens, agregar un producto e ingresar la cantidad `0.00`.<br>3. Rellenar proveedor y presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema bloquea el envío y alerta que la cantidad del ítem debe ser mayor que cero. |

---

#### COM03-CPA-006: Control de Pedidos Atrasados

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-006` |
| **Descripción** | Validar que los pedidos con fecha de entrega anterior a hoy se clasifiquen como "Atrasados". |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Media |
| **Precondiciones** | Fecha de ejecución actual es 29/06/2026. |
| **Datos de Prueba** | `Fecha de entrega`: "25/06/2026". |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.<br>2. En la pestaña INFORMACIÓN, rellenar el campo de fecha de entrega con una fecha pasada ("25/06/2026").<br>3. Completar proveedor, añadir ítems y presionar el botón SALVAR.<br>4. Regresar al listado general de pedidos de compra. |
| **Resultado Esperado** | El pedido se registra y aparece clasificado en la lista lógica de pedidos de compra atrasados. |

---

#### COM03-CPA-007: Registro de Parcelas de Pago del Pedido

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-007` |
| **Descripción** | Verificar la adición de cuotas o plazos de pago vinculados al pedido. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Media |
| **Precondiciones** | Formulario de pedido de compra abierto. |
| **Datos de Prueba** | 1 cuota de `50.00` con vencimiento a 30 días. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.<br>2. Completar proveedor y seleccionar ítems (valor total del documento de 50.00).<br>3. En la pestaña PAGO, seleccionar la condición de pago y hacer clic en el botón Calcular cuotas (id `calcular-parcelas`).<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El pedido se almacena junto con el plan financiero y vencimientos en la base de datos. |

---

#### COM03-CPA-008: Eliminación de Pedido Aberto y Reversión

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-008` |
| **Descripción** | Comprobar la eliminación de un pedido de compra recibido y la reversión automática de su stock. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Existe un pedido en estado "Recebido" que incrementó existencias a `25.00`. Stock inicial de referencia era `10.00`. |
| **Datos de Prueba** | ID del pedido de compra. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra.<br>2. En el listado general, marcar la casilla de verificación al final de la fila del pedido.<br>3. Hacer clic en el botón de eliminar (icono de papelera roja) situado en la cabecera y confirmar la eliminación.<br>4. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias. |
| **Resultado Esperado** | El pedido se elimina de la lista y el stock en el almacén de destino disminuye a `10.00` unidades de forma automática. |

---

#### COM03-CPA-009: Recepción Parcial de Pedido de Compra

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-009` |
| **Descripción** | Verificar que se puedan editar las cantidades de ítems antes de recibir el pedido, registrando un ingreso parcial de stock. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Pedido en estado Aberto con cantidad inicial de `15.00` unidades y opción Movimentar estoque activa. Stock inicial en almacén de `10.00` unidades. |
| **Datos de Prueba** | Cambiar cantidad de `15.00` a `8.00` en la pestaña PRODUCTOS antes de recibir. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido de prueba.<br>2. En la pestaña PRODUCTOS, cambiar la cantidad del ítem de `15.00` a `8.00`.<br>3. Presionar el botón SALVAR.<br>4. En el pedido guardado, presionar el botón REALIZAR PEDIDO y posteriormente presionar el botón RECIBIR PEDIDO.<br>5. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias. |
| **Resultado Esperado** | El pedido se recibe con éxito y el stock físico del almacén se incrementa de `10.00` a `18.00` unidades (sumando solo la cantidad final editada). |

---

#### COM03-CPA-010: Generación de PDF de Pedido de Compra Recibido

| Campo | Especificación |
| :--- | :--- |
| **ID** | `COM03-CPA-010` |
| **Descripción** | Verificar que el sistema permita generar el reporte formal en PDF de un pedido que ya ha sido recibido. |
| **Requisito Asociado** | `RF-COM-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Pedido de compra en estado "Recebido". |
| **Datos de Prueba** | ID del pedido de compra recibido. |
| **Procedimiento** | 1. Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido recibido de la prueba anterior.<br>2. Hacer clic en el botón GENERAR PDF en la cabecera. |
| **Resultado Esperado** | Descarga del archivo PDF del pedido de compra conteniendo la leyenda del estado "Recebido" y los importes correspondientes. |

---

### 2.4. Requisito RF-VEN-01: Gestión de Presupuesto de Venta

#### VEN01-CPA-001: Registro de Presupuesto con Datos Válidos

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN01-CPA-001` |
| **Descripción** | Validar la creación exitosa de un presupuesto de venta a un cliente de prueba. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Cliente y producto registrados. |
| **Datos de Prueba** | `Cliente`: "Cliente Test 1", `Produto`: "Produto A", `Quantidade`: 5.00, `Vl. Unit.`: 10.00 |
| **Procedimiento** | 1. Navegar al módulo de Ventas, luego ingresar a Presupuestos de venta y hacer clic en el botón AÑADIR.<br>2. En la pestaña INFORMACIÓN, rellenar los campos de Fecha de emisión, Fecha de vencimiento y seleccionar el Vendedor.<br>3. En la pestaña CLIENTE, seleccionar el campo Cliente ("Cliente Test 1").<br>4. En la pestaña PRODUCTOS, ir a Itens, seleccionar el Producto ("Produto A"), rellenar Cantidad (5.00) y Vl. Unit. (10.00).<br>5. Presionar el botón SALVAR. |
| **Resultado Esperado** | Redirección al listado general de presupuestos de venta en estado "Aberto". |

---

#### VEN01-CPA-002: Rechazo de Presupuesto de Venta Sin Cliente

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN01-CPA-002` |
| **Descripción** | Validar que el sistema impida guardar un presupuesto sin cliente asignado. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Formulario de presupuesto de venta abierto. |
| **Datos de Prueba** | `Cliente`: [Vacío]. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y hacer clic en AÑADIR.<br>2. Completar la pestaña INFORMACIÓN y agregar productos.<br>3. En la pestaña CLIENTE, dejar el campo de selección Cliente vacío.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema bloquea el envío y resalta en rojo el campo de cliente como obligatorio. |

---

#### VEN01-CPA-003: Rechazo de Presupuesto de Venta Sin Ítems

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN01-CPA-003` |
| **Descripción** | Comprobar el bloqueo de envío si no se agregan artículos al presupuesto de venta. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Cliente registrado en el sistema. |
| **Datos de Prueba** | `Cliente`: "Cliente Test 1", sin productos agregados. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y presionar el botón AÑADIR.<br>2. Completar las pestañas INFORMACIÓN y CLIENTE seleccionando a "Cliente Test 1".<br>3. En la pestaña PRODUCTOS, no añadir ningún artículo en la lista de Itens.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema detiene el envío y muestra un error indicando que se requiere agregar al menos un ítem. |

---

#### VEN01-CPA-004: Edición de Observaciones y Transporte

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN01-CPA-004` |
| **Descripción** | Comprobar la edición de observaciones y datos de transporte en un presupuesto abierto. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto de venta registrado en estado "Aberto". |
| **Datos de Prueba** | `Observações`: "Enviar en camión mediano", `Transportadora`: "Logística Express". |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto de prueba.<br>2. En la pestaña INFORMACIÓN, ingresar en el campo Observações "Enviar en camión mediano".<br>3. En la pestaña TRANSPORTE, seleccionar la Transportadora ("Logística Express").<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El presupuesto se actualiza correctamente y los cambios persisten en el registro. |

---

#### VEN01-CPA-005: Copiado de Presupuesto de Venta

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN01-CPA-005` |
| **Descripción** | Validar la generación de un duplicado de presupuesto de venta. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Prioridad** | Media |
| **Precondiciones** | Existe un presupuesto registrado previamente. |
| **Datos de Prueba** | ID del presupuesto de venta. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto de prueba.<br>2. Hacer clic en el botón GENERAR COPIA DEL PRESUPUESTO en la cabecera.<br>3. Verificar el nuevo formulario autocompletado en estado "Aberto" y presionar el botón SALVAR. |
| **Resultado Esperado** | Se genera una cotización idéntica y clonada en estado "Aberto" con una nueva clave primaria. |

---

#### VEN01-CPA-006: Cancelación de Presupuesto de Venta

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN01-CPA-006` |
| **Descripción** | Cambiar el estado del presupuesto a "Cancelado" y validar su persistencia. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Presupuesto de venta en estado "Aberto". |
| **Datos de Prueba** | ID del presupuesto de venta. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto.<br>2. Hacer clic en el botón CANCELAR situado en la cabecera del formulario. |
| **Resultado Esperado** | El estado del documento cambia a "Cancelado" de forma permanente tanto en la lista como en base de datos. |

---

#### VEN01-CPA-007: Control de Vencimiento de Presupuesto de Venta Hoy

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN01-CPA-007` |
| **Descripción** | Verificar que presupuestos con vencimiento el día de hoy figuren en la sección de alertas hoy. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Prioridad** | Media |
| **Precondiciones** | Fecha de ejecución actual es 29/06/2026. |
| **Datos de Prueba** | `Fecha de vencimiento` (Data de vencimento): "29/06/2026". |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y presionar el botón AÑADIR.<br>2. En la pestaña INFORMACIÓN, rellenar el campo de fecha de vencimiento con el día de hoy ("29/06/2026").<br>3. Completar cliente, productos y presionar el botón SALVAR.<br>4. Consultar el listado general de presupuestos. |
| **Resultado Esperado** | El presupuesto recién creado figura listado bajo la sección lógica de "Vence Hoje". |

---

#### VEN01-CPA-008: Validation de Descuento Excesivo

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN01-CPA-008` |
| **Descripción** | Comprobar que el sistema impida registrar descuentos superiores al valor total de los productos del presupuesto. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Prioridad** | Media |
| **Precondiciones** | Valor total de los artículos ingresados es de `50.00`. |
| **Datos de Prueba** | `Desconto`: `60.00`. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y presionar el botón AÑADIR.<br>2. Completar cliente e ingresar ítems (subtotal de 50.00).<br>3. En la pestaña PRODUCTOS, en el campo Desconto ingresar el monto `60.00`.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El formulario es rechazado mostrando una advertencia que indica que el descuento supera el total del documento. |

---

### 2.5. Requisito RF-VEN-02: Conversión de Presupuesto a Pedido de Venta

#### VEN02-CPA-001: Conversión de Presupuesto Aberto a Pedido de Venta

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN02-CPA-001` |
| **Descripción** | Validar la conversión de un presupuesto en estado "Aberto" a pedido de venta. |
| **Requisito Asociado** | `RF-VEN-02` |
| **Prioridad** | Alta |
| **Precondiciones** | Existe un presupuesto de venta en estado "Aberto". |
| **Datos de Prueba** | ID del presupuesto de venta. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto Aberto.<br>2. Hacer clic en el botón GENERAR PEDIDO situado en la cabecera.<br>3. En el formulario del pedido de venta generado, presionar el botón SALVAR. |
| **Resultado Esperado** | El pedido de venta se registra exitosamente en la base de datos vinculando el presupuesto origen. |

---

#### VEN02-CPA-002: Rechazo de Conversión de Presupuesto Cancelado

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN02-CPA-002` |
| **Descripción** | Validar que el sistema impida generar pedidos a partir de presupuestos de venta cancelados. |
| **Requisito Asociado** | `RF-VEN-02` |
| **Prioridad** | Alta |
| **Precondiciones** | Presupuesto de venta en estado "Cancelado". |
| **Datos de Prueba** | ID del presupuesto de venta cancelado. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto cancelado.<br>2. Verificar si el botón GENERAR PEDIDO está disponible en el encabezado. |
| **Resultado Esperado** | El botón de conversión está oculto en la pantalla impidiendo la conversión. |

---

#### VEN02-CPA-003: Herencia de Datos de Transporte y Flete

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN02-CPA-003` |
| **Descripción** | Comprobar que los campos de transportadora y flete se hereden en el pedido generado. |
| **Requisito Asociado** | `RF-VEN-02` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto de venta con transportadora "Logística Express" y flete de `20.00`. |
| **Datos de Prueba** | ID del presupuesto origen. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta, abrir el presupuesto y pulsar el botón GENERAR PEDIDO.<br>2. En el pedido abierto, dirigirse a las pestañas TRANSPORTE y PRODUCTOS. |
| **Resultado Esperado** | La transportadora figura como "Logística Express" y el flete muestra `20.00` de forma exacta. |

---

#### VEN02-CPA-004: Herencia de Condiciones de Pago

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN02-CPA-004` |
| **Descripción** | Validar que las parcelas de cobro configuradas en la cotización se trasladen al pedido de venta. |
| **Requisito Asociado** | `RF-VEN-02` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto de venta con 2 parcelas de pago configuradas y guardadas. |
| **Datos de Prueba** | ID del presupuesto de venta. |
| **Procedimiento** | 1. Abrir el presupuesto de venta correspondiente y pulsar el botón GENERAR PEDIDO.<br>2. Ir a la pestaña PAGO del formulario de pedido de venta abierto. |
| **Resultado Esperado** | Las parcelas financieras se migran idénticamente en cantidad, plazos y montos. |

---

#### VEN02-CPA-005: Modificación de Cantidades en Pedido Generado

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN02-CPA-005` |
| **Descripción** | Verificar que sea posible alterar cantidades en el pedido generado a partir del presupuesto sin alterar la cotización original. |
| **Requisito Asociado** | `RF-VEN-02` |
| **Prioridad** | Media |
| **Precondiciones** | Presupuesto de venta de origen con cantidad de producto `5.00`. |
| **Datos de Prueba** | Cambiar la cantidad a `8.00` unidades en el formulario del pedido. |
| **Procedimiento** | 1. Abrir el presupuesto de venta y hacer clic en el botón GENERAR PEDIDO.<br>2. En la pestaña PRODUCTOS, cambiar la cantidad del artículo a `8.00`.<br>3. Presionar el botón SALVAR.<br>4. Regresar a la lista de presupuestos y reabrir el presupuesto origen. |
| **Resultado Esperado** | El pedido se guarda con `8.00` unidades y el presupuesto de origen conserva las `5.00` iniciales. |

---

#### VEN02-CPA-006: Cambio de Estado del Presupuesto Origen a Baixado

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN02-CPA-006` |
| **Descripción** | Comprobar que al guardar el pedido de venta el presupuesto origen pase de "Aberto" a "Baixado". |
| **Requisito Asociado** | `RF-VEN-02` |
| **Prioridad** | Alta |
| **Precondiciones** | Presupuesto de venta en estado "Aberto". |
| **Datos de Prueba** | ID del presupuesto origen. |
| **Procedimiento** | 1. Convertir el presupuesto de venta en pedido y presionar el botón SALVAR en el pedido generado.<br>2. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y verificar el estado del presupuesto origen. |
| **Resultado Esperado** | El estado de la cotización origen cambia a "Baixado" y se bloquea su edición o conversión posterior. |

---

#### VEN02-CPA-007: Cancelar Pedido sin Alterar Presupuesto

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN02-CPA-007` |
| **Descripción** | Asegurar que la cancelación del pedido de venta no altere ni destruya el presupuesto origen. |
| **Requisito Asociado** | `RF-VEN-02` |
| **Prioridad** | Media |
| **Precondiciones** | Pedido de venta generado a partir de un presupuesto y guardado. |
| **Datos de Prueba** | ID del pedido de venta. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido de prueba.<br>2. Hacer clic en el botón CANCELAR situado en la cabecera.<br>3. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y revisar la cotización origen. |
| **Resultado Esperado** | El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado. |

---

#### VEN02-CPA-008: Conversión con Cliente Inactivo

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN02-CPA-008` |
| **Descripción** | Validar que el sistema impida generar un pedido si el cliente asociado ha sido inactivado. |
| **Requisito Asociado** | `RF-VEN-02` |
| **Prioridad** | Baja |
| **Precondiciones** | Cliente Test 2 marcado como inactivo. Presupuesto asociado a Cliente Test 2. |
| **Datos de Prueba** | ID del presupuesto de venta. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto de prueba.<br>2. Hacer clic en el botón GENERAR PEDIDO. |
| **Resultado Esperado** | El sistema bloquea el flujo o muestra un mensaje de advertencia impidiendo facturar a un cliente inactivo. |

---

### 2.6. Requisito RF-VEN-03: Gestión de Pedidos de Venta

#### VEN03-CPA-001: Pedido Directo con Impacto en Stock

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-001` |
| **Descripción** | Validar que un pedido directo con la opción de mover stock activa descuente existencias del local al facturar. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Producto con stock disponible de `25.00` unidades en "Almoxarifado Principal". |
| **Datos de Prueba** | `Quantidade`: `3.00`, `Local de origem`: "Almoxarifado Principal". |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.<br>2. Completar cliente e ingresar ítems (cantidad 3.00).<br>3. En la pestaña INVENTARIO, seleccionar Local de origem ("Almoxarifado Principal") y marcar la casilla Movimentar estoque.<br>4. Presionar el botón SALVAR (se crea en estado Aberto).<br>5. En la cabecera del pedido de venta, hacer clic en el botón FFACTURAR PEDIDO.<br>6. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias. |
| **Resultado Esperado** | El pedido cambia a Faturado y las existencias físicas en el local disminuyen de `25.00` a `22.00` unidades. |

---

#### VEN03-CPA-002: Facturación de Pedido y Descuento de Stock

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-002` |
| **Descripción** | Verificar que al cambiar el estado de un pedido a facturado se ejecute la salida física del stock. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Pedido en estado Aberto con opción Movimentar estoque activa e inventario inicial de `22.00`. |
| **Datos de Prueba** | ID del pedido de venta. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido Aberto.<br>2. Hacer clic en el botón FFACTURAR PEDIDO situado en la cabecera.<br>3. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias. |
| **Resultado Esperado** | El estado del pedido se actualiza a Faturado y el stock del almacén de origen se reduce a `19.00` unidades. |

---

#### VEN03-CPA-003: Generación de Comprobante en PDF

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-003` |
| **Descripción** | Validar la exportación del comprobante del pedido de venta a formato PDF usando WeasyPrint. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Pedido de venta registrado en el sistema. |
| **Datos de Prueba** | ID del pedido de venta. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido.<br>2. Hacer clic en el botón GENERAR PDF situado en la cabecera. |
| **Resultado Esperado** | Se descarga o previsualiza el documento PDF renderizado con el detalle formal de la venta. |

---

#### VEN03-CPA-004: Cancelar Pedido Facturado y Reversión

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-004` |
| **Descripción** | Verificar que al cancelar un pedido facturado, el stock descontado sea devuelto al almacén. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Pedido facturado con cantidad de `3.00` unidades descontadas. Stock actual es `20.00`. |
| **Datos de Prueba** | ID del pedido de venta. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido facturado.<br>2. Hacer clic en el botón CANCELAR situado en el encabezado.<br>3. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias. |
| **Resultado Esperado** | El estado del pedido cambia a "Cancelado" y el stock en el almacén de origen aumenta a `23.00` unidades automáticamente. |

---

#### VEN03-CPA-005: Pedido con Flete y Seguro Calculados

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-005` |
| **Descripción** | Asegurar que los costos de flete y seguro se adicionen al total de la venta. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Media |
| **Precondiciones** | Artículos en la venta con un subtotal de `100.00`. |
| **Datos de Prueba** | `Frete`: `15.00`, `Seguro`: `5.00`. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.<br>2. En la pestaña PRODUCTOS, agregar ítems (total de 100.00) e ingresar Frete (15.00) y Seguro (5.00).<br>3. Hacer clic en el botón Ratear valores situado junto al campo de flete.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El total del documento guardado calcula y refleja exactamente un importe de `120.00`. |

---

#### VEN03-CPA-006: Venta con Cantidad Superior al Stock Local

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-006` |
| **Descripción** | Comprobar el bloqueo de facturación si la cantidad de venta supera el stock físico de ese local. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Stock actual del almacén origen "Almoxarifado Principal" es de `10.00` unidades. |
| **Datos de Prueba** | `Quantidade`: `20.00`, `Local de origem`: "Almoxarifado Principal". |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.<br>2. Completar cliente. En la pestaña INVENTARIO, seleccionar el Local de origem ("Almoxarifado Principal") y marcar la casilla Movimentar estoque.<br>3. En la pestaña PRODUCTOS, agregar un producto e ingresar la cantidad `20.00`.<br>4. Presionar el botón SALVAR y luego hacer clic en FFACTURAR PEDIDO. |
| **Resultado Esperado** | El sistema retiene el formulario arrojando un error por insuficiencia de stock, impidiendo saldos locales negativos. |

---

#### VEN03-CPA-007: Edición de Datos de Entrega del Pedido

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-007` |
| **Descripción** | Confirmar que la transportadora y modalidad de flete se actualicen en pedidos abiertos. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Media |
| **Precondiciones** | Pedido de venta en estado "Aberto". |
| **Datos de Prueba** | `Transportadora`: "Logística Express", `Mod. Frete`: "FOB". |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido Aberto de prueba.<br>2. En la pestaña TRANSPORTE, seleccionar la Transportadora ("Logística Express") y el campo Mod. Frete ("FOB").<br>3. Presionar el botón SALVAR. |
| **Resultado Esperado** | El registro se actualiza y los datos modificados se visualizan correctamente en el formulario. |

---

#### VEN03-CPA-008: Registro de Parcelas de Pago de la Venta

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-008` |
| **Descripción** | Verificar la creación del cronograma de cuotas financieras del pedido de venta. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Media |
| **Precondiciones** | Formulario de adición de pedido abierto. |
| **Datos de Prueba** | 2 parcelas de pago de `25.00` con vencimiento a 15 y 30 días. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.<br>2. Completar cliente e ingresar ítems (subtotal de 50.00).<br>3. En la pestaña PAGO, seleccionar la condición de pago y hacer clic en el botón Calcular cuotas (id `calcular-parcelas`).<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El pedido se guarda en el sistema con el cronograma financiero enlazado. |

---

#### VEN03-CPA-009: Generación de PDF de Pedido de Venta Cancelado

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-009` |
| **Descripción** | Verificar que el sistema permita generar y descargar el PDF de un pedido de venta en estado Cancelado. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Alta |
| **Precondiciones** | Pedido de venta en estado "Cancelado". |
| **Datos de Prueba** | ID del pedido de venta cancelado. |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido cancelado.<br>2. Hacer clic en el botón GENERAR PDF en la cabecera. |
| **Resultado Esperado** | Se descarga el comprobante PDF con la información de la anulación del pedido. |

---

#### VEN03-CPA-010: Aplicación de Descuento Porcentual en Pedido de Venta

| Campo | Especificación |
| :--- | :--- |
| **ID** | `VEN03-CPA-010` |
| **Descripción** | Verificar que la aplicación de un descuento porcentual sobre el subtotal calcule correctamente el importe neto final. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Prioridad** | Media |
| **Precondiciones** | Artículos en la venta con un subtotal de `100.00` unidades. |
| **Datos de Prueba** | `Desconto (porcentaje)`: `10%` (equivalente a `10.00`). |
| **Procedimiento** | 1. Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.<br>2. Completar cliente e ingresar ítems (subtotal de 100.00).<br>3. En la pestaña PRODUCTOS, rellenar el campo de descuento con el equivalente de `10.00` y seleccionar la modalidad correspondiente.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El total general de la venta guardada se recalcula exactamente a `90.00` (descontando el 10%). |

---

### 2.7. Requisito RF-EST-01: Gestión de Movimientos de Estoque

#### EST01-CPA-001: Entrada por Ajuste Manual

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-001` |
| **Descripción** | Verificar que el registro de una Entrada manual por ajuste incremente el stock local. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Stock inicial de referencia del producto es `10.00` unidades en "Almoxarifado Principal". |
| **Datos de Prueba** | `Tipo`: "Ajuste", `Local de destino`: "Almoxarifado Principal", `Quantidade`: `10.00` |
| **Procedimiento** | 1. Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Entradas y presionar el botón AÑADIR.<br>2. En la pestaña DATOS GENERALES, ingresar la fecha del movimiento y seleccionar el Local de destino ("Almoxarifado Principal").<br>3. En la pestaña ARTICULOS, en la tabla de Itens movimentados, seleccionar el Producto ("Produto A") e ingresar la Cantidad (10.00).<br>4. Presionar el botón SALVAR.<br>5. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias. |
| **Resultado Esperado** | La transacción se registra y el stock del producto en el almacén aumenta a `20.00` unidades. |

---

#### EST01-CPA-002: Salida por Ajuste Manual Dentro del Stock

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-002` |
| **Descripción** | Verificar que el registro de una Salida manual por ajuste descuente las existencias del local origen. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Stock disponible inicial de `20.00` unidades en "Almoxarifado Principal". |
| **Datos de Prueba** | `Tipo`: "Ajuste", `Local de origem`: "Almoxarifado Principal", `Quantidade`: `5.00` |
| **Procedimiento** | 1. Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Salidas y presionar el botón AÑADIR.<br>2. En la pestaña DATOS GENERALES, ingresar la fecha y seleccionar el Local de origen ("Almoxarifado Principal").<br>3. En la pestaña ARTICULOS, en la tabla de Itens movimentados, seleccionar el Producto ("Produto A") e ingresar la Cantidad (5.00).<br>4. Presionar el botón SALVAR.<br>5. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias. |
| **Resultado Esperado** | La transacción se registra y el stock disponible disminuye a `15.00` unidades en el almacén de origen. |

---

#### EST01-CPA-003: Transferencia Entre Locales de Estoque

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-003` |
| **Descripción** | Validar que una transferencia reste stock del origen y sume en el destino. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Stock disponible es `15.00` en "Almoxarifado Principal" (Origen) y `0.00` en "Depósito Secundario" (Destino). |
| **Datos de Prueba** | `Local de origem`: "Almoxarifado Principal", `Local de destino`: "Depósito Secundario", `Quantidade`: `3.00` |
| **Procedimiento** | 1. Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Transferencias y presionar el botón AÑADIR.<br>2. En la pestaña DATOS GENERALES, ingresar la fecha, seleccionar el Local de origen ("Almoxarifado Principal") e ingresar el Local de destino ("Depósito Secundario").<br>3. En la pestaña ARTICULOS, seleccionar el Producto ("Produto A") e ingresar la Cantidad (3.00).<br>4. Presionar el botón SALVAR.<br>5. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar los saldos en ambos almacenes. |
| **Resultado Esperado** | El stock en Almoxarifado Principal disminuye a `12.00` y en Depósito Secundario aumenta a `3.00` unidades. |

---

#### EST01-CPA-004: Eliminación de Entrada y Reversión Automática

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-004` |
| **Descripción** | Verificar que al borrar un movimiento de entrada del historial, el stock añadido sea restado. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Entrada de ajuste por `10.00` unidades registrada. Stock actual del almacén de destino es `20.00`. |
| **Datos de Prueba** | ID del movimiento de entrada a eliminar. |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Entradas.<br>2. En el listado general, marcar la casilla de verificación al final de la fila de la entrada correspondiente.<br>3. Hacer clic en el botón de eliminar (icono de papelera roja) en la cabecera y confirmar la eliminación.<br>4. Ir al módulo de Inventario, luego ingresar a Consultar inventario y buscar el producto. |
| **Resultado Esperado** | El movimiento se elimina del historial y el stock del producto disminuye automáticamente de `20.00` a `10.00` unidades. |

---

#### EST01-CPA-005: Eliminación de Salida y Reversión Automática

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-005` |
| **Descripción** | Validar que al borrar un movimiento de salida del historial, el stock retirado sea devuelto. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Salida de ajuste por `5.00` unidades registrada. Stock actual del almacén de origen es `10.00`. |
| **Datos de Prueba** | ID del movimiento de salida a eliminar. |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Salidas.<br>2. En el listado general, marcar la casilla de verificación del movimiento.<br>3. Hacer clic en el botón de eliminar (icono de papelera roja) de la cabecera y confirmar la eliminación.<br>4. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias. |
| **Resultado Esperado** | El registro desaparece del listado y el stock en el almacén de origen aumenta de `10.00` a `15.00` unidades de forma automática. |

---

#### EST01-CPA-006: Eliminación de Transferencia y Reversión

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-006` |
| **Descripción** | Comprobar que al borrar una transferencia se devuelvan los saldos previos a ambos locales. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Transferencia de `3.00` unidades de Almoxarifado Principal a Depósito Secundario. Saldos actuales: `12.00` y `3.00` respectivamente. |
| **Datos de Prueba** | ID del movimiento de transferencia a eliminar. |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Transferencias.<br>2. Marcar la casilla de verificación al final de la fila correspondiente a la transferencia.<br>3. Hacer clic en el botón de eliminar (icono de papelera de color rojo) en la cabecera y confirmar.<br>4. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar saldos en ambos depósitos. |
| **Resultado Esperado** | El registro se elimina; el stock en Almoxarifado Principal vuelve a `15.00` y en Depósito Secundario baja a `0.00` unidades de forma automática. |

---

#### EST01-CPA-007: Salida Superior al Stock (Ajuste a Cero)

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-007` |
| **Descripción** | Validar que el sistema limite salidas manuales que superen existencias, impidiendo stock negativo. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Stock disponible real en almacén de origen es de `10.00` unidades. |
| **Datos de Prueba** | `Quantidade`: `100.00`. |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Salidas y presionar el botón AÑADIR.<br>2. En la pestaña DATOS GENERALES, ingresar la fecha y seleccionar el Local de origen ("Almoxarifado Principal").<br>3. En la pestaña ARTICULOS, seleccionar el producto e ingresar la Cantidad `100.00`.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema limita la salida de stock a las existencias disponibles reales (`10.00`), dejando el saldo final del almacén en `0.00`, impidiendo saldos negativos. |

---

#### EST01-CPA-008: Registro de Movimiento con Local Vacío

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-008` |
| **Descripción** | Validar que el sistema rechace un movimiento si no se especifica el almacén correspondiente. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Formulario de movimiento de stock abierto. |
| **Datos de Prueba** | `Local de destino`: [Vacío]. |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Entradas y presionar el botón AÑADIR.<br>2. Completar fecha. En la pestaña ARTICULOS, agregar un producto e ingresar la cantidad.<br>3. En la pestaña DATOS GENERALES, dejar en blanco el campo Local de destino.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema bloquea el envío y resalta en rojo el campo de local como requerido. |

---

#### EST01-CPA-009: Rechazo de Transferencia con Cantidad Cero

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-009` |
| **Descripción** | Validar que el sistema bloquee el registro de una transferencia entre almacenes si la cantidad a mover es cero. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Formulario de transferencia abierto. |
| **Datos de Prueba** | `Quantidade`: `0.00`. |
| **Procedimiento** | 1. Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Transferencias y presionar el botón AÑADIR.<br>2. Seleccionar el local de origen y de destino.<br>3. En la pestaña ARTICULOS, seleccionar el Producto y rellenar la cantidad con `0.00`.<br>4. Presionar el botón SALVAR. |
| **Resultado Esperado** | El sistema detiene la transacción y muestra una alerta indicando que la cantidad debe ser mayor que cero. |

---

#### EST01-CPA-010: Transferencia del Total de Existencias Disponibles

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST01-CPA-010` |
| **Descripción** | Verificar que el sistema permita transferir el total de existencias disponibles en un local, dejando el origen en cero e incrementando el destino. |
| **Requisito Asociado** | `RF-EST-01` |
| **Prioridad** | Alta |
| **Precondiciones** | Stock de referencia es de `10.00` unidades en "Almoxarifado Principal" (Origen) y `0.00` en "Depósito Secundario" (Destino). |
| **Datos de Prueba** | `Quantidade`: `10.00`. |
| **Procedimiento** | 1. Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Transferencias y presionar el botón AÑADIR.<br>2. Seleccionar Local de origen ("Almoxarifado Principal") y Local de destino ("Depósito Secundario").<br>3. En la pestaña ARTICULOS, seleccionar el producto e ingresar la cantidad `10.00`.<br>4. Presionar el botón SALVAR.<br>5. Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar los saldos en ambos almacenes. |
| **Resultado Esperado** | El stock en Almoxarifado Principal se actualiza a `0.00` y en Depósito Secundario a `10.00` unidades. |

---

### 2.8. Requisito RF-EST-02: Gestión de Locales y Consulta de Estoque

#### EST02-CPA-001: Creación de Local de Estoque Válido

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST02-CPA-001` |
| **Descripción** | Validar la adición exitosa de un local de estoque en el maestro de almacenes. |
| **Requisito Asociado** | `RF-EST-02` |
| **Prioridad** | Media |
| **Precondiciones** | Usuario autenticado. |
| **Datos de Prueba** | `Descrição`: "Almacén de Repuestos". |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Locales de inventario y presionar el botón AÑADIR.<br>2. Completar el campo Descripción (Descrição) con "Almacén de Repuestos".<br>3. Presionar el botón GUARDAR situado al final de la página. |
| **Resultado Esperado** | El almacén se registra e incorpora correctamente a la tabla de locales del sistema. |

---

#### EST02-CPA-002: Rechazo de Local con Descripción Vacía

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST02-CPA-002` |
| **Descripción** | Comprobar que el sistema impida guardar un almacén sin descripción. |
| **Requisito Asociado** | `RF-EST-02` |
| **Prioridad** | Media |
| **Precondiciones** | Formulario de adición de local de estoque abierto. |
| **Datos de Prueba** | `Descrição`: [Vacía]. |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Locales de inventario y presionar el botón AÑADIR.<br>2. Dejar en blanco el campo Descripción y pulsar el botón GUARDAR. |
| **Resultado Esperado** | El sistema retiene el formulario y muestra la etiqueta de campo obligatorio en rojo. |

---

#### EST02-CPA-003: Edición de Descripción de Local

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST02-CPA-003` |
| **Descripción** | Confirmar que sea posible modificar el nombre o descripción de un almacén existente. |
| **Requisito Asociado** | `RF-EST-02` |
| **Prioridad** | Media |
| **Precondiciones** | Almacén "Almacén de Repuestos" creado previamente. |
| **Datos de Prueba** | `Descripción` (Descrição): "Almacén Central de Repuestos". |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Locales de inventario y hacer clic en la fila de "Almacén de Repuestos".<br>2. Cambiar el valor de la descripción a "Almacén Central de Repuestos" y presionar el botón GUARDAR. |
| **Resultado Esperado** | Registro actualizado correctamente en la grilla y combos del sistema. |

---

#### EST02-CPA-004: Consulta Consolidada de Stock Sin Filtros

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST02-CPA-004` |
| **Descripción** | Verificar la consulta de stock consolidada de todos los artículos sin parámetros de búsqueda. |
| **Requisito Asociado** | `RF-EST-02` |
| **Prioridad** | Media |
| **Precondiciones** | Existen productos registrados con stock activo en el sistema. |
| **Datos de Prueba** | Filtros `Producto` = "Todos" y `Local` = "Todos". |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Consultar inventario.<br>2. Dejar los filtros en "Todos" y presionar el botón azul BUSCAR. |
| **Resultado Esperado** | Se listan todos los artículos controlados con existencias en los diferentes locales. |

---

#### EST02-CPA-005: Consulta Filtrada por Producto

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST02-CPA-005` |
| **Descripción** | Validar que al filtrar por un producto específico, la grilla se limite a dicho artículo. |
| **Requisito Asociado** | `RF-EST-02` |
| **Prioridad** | Media |
| **Precondiciones** | Producto "Produto A" cargado en el sistema. |
| **Datos de Prueba** | Filtros `Producto` = "Produto A", `Local` = "Todos". |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Consultar inventario.<br>2. En el combo de búsqueda de Producto, seleccionar "Produto A".<br>3. Dejar el local en "Todos" y presionar el botón BUSCAR. |
| **Resultado Esperado** | La tabla de resultados muestra única y exclusivamente las existencias asociadas al "Produto A". |

---

#### EST02-CPA-006: Consulta Filtrada por Local

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST02-CPA-006` |
| **Descripción** | Validar que al filtrar por un almacén, la grilla exponga solo los artículos del local seleccionado. |
| **Requisito Asociado** | `RF-EST-02` |
| **Prioridad** | Media |
| **Precondiciones** | Almacén "Almoxarifado Principal" configurado en el sistema. |
| **Datos de Prueba** | Filtros `Producto` = "Todos", `Local` = "Almoxarifado Principal". |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Consultar inventario.<br>2. Dejar el producto en "Todos" y en el combo Local seleccionar "Almoxarifado Principal".<br>3. Presionar el botón BUSCAR. |
| **Resultado Esperado** | Se listan únicamente las existencias físicas pertenecientes a ese almacén. |

---

#### EST02-CPA-007: Consulta Filtrada por Producto y Local

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST02-CPA-007` |
| **Descripción** | Comprobar la intersección de filtros en búsquedas de inventario específicas. |
| **Requisito Asociado** | `RF-EST-02` |
| **Prioridad** | Media |
| **Precondiciones** | Múltiples productos y depósitos registrados en el sistema. |
| **Datos de Prueba** | `Producto` = "Produto A", `Local` = "Almoxarifado Principal". |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Consultar inventario.<br>2. En el combo Producto seleccionar "Produto A", y en el combo Local seleccionar "Almoxarifado Principal".<br>3. Presionar el botón BUSCAR. |
| **Resultado Esperado** | La tabla expone una única fila detallando el stock del "Produto A" en el "Almoxarifado Principal". |

---

#### EST02-CPA-008: Eliminación de Local con Stock Activo

| Campo | Especificación |
| :--- | :--- |
| **ID** | `EST02-CPA-008` |
| **Descripción** | Validar que el sistema impida eliminar locales de estoque si existen productos almacenados físicamente. |
| **Requisito Asociado** | `RF-EST-02` |
| **Prioridad** | Media |
| **Precondiciones** | Almacén "Almoxarifado Principal" con stock activo del "Produto A". |
| **Datos de Prueba** | ID del local. |
| **Procedimiento** | 1. Ir al módulo de Inventario, luego ingresar a Locales de inventario.<br>2. Marcar la casilla de verificación al final de la fila del local "Almoxarifado Principal".<br>3. Hacer clic en el botón de eliminar (icono de papelera roja) situado en la cabecera. |
| **Resultado Esperado** | El sistema bloquea el borrado definitivo informando un error de integridad de clave foránea en la base de datos. |
