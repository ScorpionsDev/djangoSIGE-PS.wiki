# Informe de Ejecución de Pruebas de Aceptación - djangoSIGE

---

## 1. Portada

<p align="center">
  <b>UNIVERSIDAD NACIONAL DE SAN AGUSTÍN</b><br>
  <b>FACULTAD DE INGENIERÍA DE PRODUCCIÓN Y SERVICIOS</b><br>
  <b>ESCUELA PROFESIONAL DE INGENIERÍA DE SISTEMAS</b>
</p>

<p align="center">
  <img src="https://www.unsa.edu.pe/wp-content/uploads/sites/3/2018/05/Logo-UNSA.png" alt="Logo UNSA" width="180" />
</p>

**Curso:** Pruebas de Software  
**Docente:** Ing. Robert Edison Arisaca Mamani  
**Semestre:** VII  
**Proyecto:** Sistema ERP djangoSIGE - Informe de Ejecución de Pruebas de Aceptación (UAT) para los Módulos de Compras, Ventas e Inventario (Estoque)  
**Fecha de Elaboración:** 30 de junio de 2026  
**Arequipa - Perú**

---

## 2. Control de Versiones

| Versión | Autor(es) | Descripción del Cambio | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Equipo QA | Creación del informe de ejecución para los casos de prueba de aceptación de los módulos de Compras, Ventas e Inventario. | 30/06/2026 |

---

## 3. Introducción

### 3.1. Propósito
El presente informe documenta formalmente la ejecución de las **Pruebas de Aceptación de Usuario (UAT)** para el sistema ERP djangoSIGE. Tiene como objetivo registrar los resultados reales, corroborar la conformidad funcional de las transacciones comerciales y del inventario físico, e identificar posibles incidencias o comportamientos anómalos antes de recomendar la puesta en producción del software.

### 3.2. Alcance
Este informe detalla los resultados obtenidos al ejecutar los **72 casos de prueba** que cubren los requisitos de negocio clave en:
* **Módulo de Compras (28 casos):** Registro de presupuestos, flujos de conversión automatizada y recepción de pedidos.
* **Módulo de Ventas (26 casos):** Elaboración de cotizaciones de venta, facturación de pedidos, amortización de cuotas y descarga física de inventario.
* **Módulo de Inventario / Estoque (18 casos):** Movimientos manuales de almacén, transferencias y la consistencia en reversión de stock por señales en cascada.

### 3.3. Referencias
* Estándar ISO/IEC/IEEE 29119 para documentación de pruebas de software.
* Plan de Pruebas de Aceptación - djangoSIGE.
* Especificación de Casos de Prueba de Aceptación - djangoSIGE.

---

## 4. Entorno de Pruebas

Para asegurar la predictibilidad de las pruebas y el aislamiento de los saldos lógicos de inventario, se utilizó un entorno de pruebas idéntico al especificado en el plan de pruebas:
* **Configuración:** Ejecución local mediante Docker y Docker Compose (PostgreSQL, Django v3.2/Python 3.12, NGINX).
* **Navegadores:** Google Chrome (v110+) y Mozilla Firefox (v108+).
* **Sistemas Operativos:** Linux Ubuntu 22.04 LTS.

---

## 5. Resultados de Ejecución

### 5.1. Módulo Compras

#### 5.1.1. Gestión de Presupuestos de Compra (RF-COM-01)

##### COM01-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-001** | Creación de Presupuesto de Compra con Datos Válidos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación.
* **Resultado obtenido:** Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación y total calculado en 50.00.
* **Evidencia:** *(Captura de pantalla del formulario completado y el listado general con el registro en estado Aberto)*

---

##### COM01-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-002** | Rechazo de Presupuesto con Proveedor Vacío. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el envío y resalta en rojo el campo de proveedor con un error indicando que es obligatorio.
* **Resultado obtenido:** El sistema bloquea el envío y resalta en rojo el campo de proveedor con el mensaje "Este campo é obrigatório.".
* **Evidencia:** *(Captura del formulario retenido y resaltado en color rojo)*

---

##### COM01-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-003** | Rechazo de Presupuesto de Compra Sin Ítems. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema retiene el formulario y muestra una alerta de error indicando que se requiere al menos un ítem.
* **Resultado obtenido:** El sistema retiene el formulario mostrando el mensaje de alerta general en la pestaña PRODUCTOS.
* **Evidencia:** *(Captura del error de validación en la pestaña de productos)*

---

##### COM01-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-004** | Edición de Observaciones en Presupuesto Existente. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto guardado correctamente y observaciones actualizadas al reabrir el formulario.
* **Resultado obtenido:** Presupuesto guardado correctamente y observaciones actualizadas en base de datos.
* **Evidencia:** *(Captura de pantalla de la edición y posterior consulta de observaciones)*

---

##### COM01-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-005** | Copiado de Presupuesto de Compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Creación de un presupuesto duplicado idéntico en estado "Aberto" con un ID único correlativo.
* **Resultado obtenido:** Creación de un presupuesto duplicado idéntico en estado "Aberto" con un ID único correlativo y datos del origen heredados.
* **Evidencia:** *(Captura del nuevo presupuesto generado con la opción de clonado)*

---

##### COM01-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-006** | Cancelación de Presupuesto de Compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del documento cambia a "Cancelado" y se bloquea su edición posterior.
* **Resultado obtenido:** El estado del documento cambia a "Cancelado" y se bloquea la modificación de campos del formulario.
* **Evidencia:** *(Captura del presupuesto en estado Cancelado con campos bloqueados)*

---

##### COM01-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-007** | Control de Vencimiento de Presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El presupuesto recién creado figura en la pestaña o listado de "Vencidos" con su correspondiente indicador.
* **Resultado obtenido:** El presupuesto recién creado figura en la pestaña "Vencidos" con su indicador de vencido.
* **Evidencia:** *(Captura del listado general en la pestaña Vencidos)*

---

##### COM01-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-008** | Validación de Descuento Negativo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema detiene la transacción arrojando un error de validación en el campo de descuento.
* **Resultado obtenido:** El sistema detiene la transacción arrojando un error en el campo indicando que no se admiten valores negativos.
* **Evidencia:** *(Captura de pantalla de la validación del descuento negativo)*

---

##### COM01-CPA-009
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-009** | Creación de Presupuesto de Compra con Múltiples Artículos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación y total general calculado en 100.00 (50.00 + 50.00).
* **Resultado obtenido:** Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación y total general calculado en 100.00.
* **Evidencia:** *(Captura de pantalla de la grilla con los dos artículos agregados y el total consolidado)*

---

##### COM01-CPA-010
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-010** | Edición de un Presupuesto para Añadir Nuevos Artículos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto editado guardado con éxito y total general actualizado a 70.00 (50.00 + 20.00).
* **Resultado obtenido:** Presupuesto editado guardado con éxito y total general actualizado a 70.00 de manera automatizada.
* **Evidencia:** *(Captura de la grilla de productos modificada y del valor recalculado en el listado)*

---

#### 5.1.2. Conversión de Presupuesto a Pedido de Compra (RF-COM-02)

##### COM02-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-001** | Conversión Exitosa de Presupuesto Aberto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido de compra se crea con éxito heredando la referencia y los ítems del presupuesto origen.
* **Resultado obtenido:** El pedido de compra se crea con éxito heredando la referencia y los ítems del presupuesto origen.
* **Evidencia:** *(Captura del pedido generado con la referencia al orçamento origen)*

---

##### COM02-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-002** | Rechazo de Conversión de Presupuesto Cancelado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El botón GENERAR PEDIDO está oculto de la interfaz web impidiendo la conversión.
* **Resultado obtenido:** El botón GENERAR PEDIDO está oculto de la interfaz web impidiendo la conversión.
* **Evidencia:** *(Captura del orçamento cancelado sin el botón de conversión en cabecera)*

---

##### COM02-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-003** | Verificación de Herencia de Descuento y Flete. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El campo de descuento general y flete muestran los valores `5.00` y `15.00` heredados de forma exacta.
* **Resultado obtenido:** El campo de descuento general y flete muestran los valores `5.00` y `15.00` heredados de forma exacta.
* **Evidencia:** *(Captura de la pestaña PRODUCTOS del pedido generado)*

---

##### COM02-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-004** | Herencia de Parcelas de Pago. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Las cuotas financieras se precargan con los mismos montos y fechas de vencimiento del origen.
* **Resultado obtenido:** Las cuotas financieras se precargan con los mismos montos y fechas de vencimiento del origen.
* **Evidencia:** *(Captura de la pestaña PAGO del pedido de compra generado)*

---

##### COM02-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-005** | Conversión con ID Inexistente (404). | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El servidor intercepta la petición y responde con un error HTTP 404 de recurso no encontrado.
* **Resultado obtenido:** El servidor intercepta la petición y responde con un error HTTP 404 de recurso no encontrado.
* **Evidencia:** *(Captura de pantalla de la página de error HTTP 404)*

---

##### COM02-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-006** | Cambio de Estado del Presupuesto Origen. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del presupuesto origen cambia a "Baixado" y ya no es editable.
* **Resultado obtenido:** El estado del presupuesto origen cambia a "Baixado" y ya no es editable.
* **Evidencia:** *(Captura del presupuesto origen con el estado Baixado)*

---

##### COM02-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-007** | Modificación de Ítems en Pedido Generado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se guarda con `12.00` unidades y el presupuesto origen mantiene intactas sus `10.00` unidades iniciales.
* **Resultado obtenido:** El pedido se guarda con `12.00` unidades y el presupuesto origen mantiene intactas sus `10.00` unidades iniciales.
* **Evidencia:** *(Captura de pantalla de los dos registros abiertos con cantidades distintas)*

---

##### COM02-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-008** | Cancelar Pedido Generado sin Alterar Presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado.
* **Resultado obtenido:** El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado.
* **Evidencia:** *(Captura de pantalla de la lista de presupuestos con el orçamento origen intacto)*

---

#### 5.1.3. Gestión de Pedidos de Compra (RF-COM-03)

##### COM03-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-001** | Pedido Directo con Impacto en Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido de compra se recibe con éxito y el stock del producto aumenta de `10.00` a `25.00` unidades.
* **Resultado obtenido:** El pedido de compra se recibe con éxito y el stock del producto aumenta de `10.00` a `25.00` unidades en Almoxarifado Principal.
* **Evidencia:** *(Captura de la consulta de inventario mostrando el saldo de 25.00)*

---

##### COM03-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-002** | Pedido Directo sin Impacto en Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se recibe con éxito y el stock en el almacén se mantiene estable en `10.00` unidades.
* **Resultado obtenido:** El pedido se recibe con éxito y el stock en el almacén se mantiene estable en `10.00` unidades.
* **Evidencia:** *(Captura de la consulta de inventario mostrando el saldo estable)*

---

##### COM03-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-003** | Edición de Fecha de Entrega. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema guarda la nueva fecha de entrega sin arrojar excepciones.
* **Resultado obtenido:** El sistema guarda la nueva fecha de entrega sin arrojar excepciones.
* **Evidencia:** *(Captura del pedido de compra guardado con la nueva fecha de entrega)*

---

##### COM03-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-004** | Cancelación de Pedido de Compra en Estado Aberto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido cambia a "Cancelado" y no se genera ninguna afectación en las existencias físicas.
* **Resultado obtenido:** El pedido cambia a "Cancelado" y no se genera ninguna afectación en las existencias físicas.
* **Evidencia:** *(Captura del pedido cancelado y de la consulta de inventario estable)*

---

##### COM03-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-005** | Ítem con Cantidad Cero. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el envío y alerta que la cantidad del ítem debe ser mayor que cero.
* **Resultado obtenido:** El sistema bloquea el envío y alerta que la cantidad del ítem debe ser mayor que cero.
* **Evidencia:** *(Captura del error de formulario retenido)*

---

##### COM03-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-006** | Control de Pedidos Atrasados. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se registra y aparece clasificado en la lista lógica de pedidos de compra atrasados.
* **Resultado obtenido:** El pedido se registra y aparece clasificado en la lista lógica de pedidos de compra atrasados.
* **Evidencia:** *(Captura del listado en la sección Atrasados)*

---

##### COM03-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-007** | Registro de Parcelas de Pago del Pedido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se almacena junto con el plan financiero y vencimientos en la base de datos.
* **Resultado obtenido:** El pedido se almacena junto con el plan financiero y vencimientos en la base de datos.
* **Evidencia:** *(Captura de la pestaña PAGO con la cuota financiera configurada)*

---

##### COM03-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-008** | Eliminación de Pedido Aberto y Reversión. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se elimina de la lista y el stock en el almacén de destino disminuye a `10.00` unidades de forma automática.
* **Resultado obtenido:** El pedido se elimina de la lista y el stock en el almacén de destino disminuye a `10.00` unidades de forma automática.
* **Evidencia:** *(Captura del listado sin el pedido y consulta de inventario reversada)*

---

##### COM03-CPA-009
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-009** | Recepción Parcial de Pedido de Compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se recibe con éxito y el stock físico del almacén se incrementa de `10.00` a `18.00` unidades (sumando solo la cantidad final editada).
* **Resultado obtenido:** El pedido se recibe con éxito y el stock físico del almacén se incrementa de `10.00` a `18.00` unidades tras modificar la cantidad en la grilla.
* **Evidencia:** *(Captura de la consulta de inventario mostrando el saldo parcial cargado de 18.00)*

---

##### COM03-CPA-010
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-010** | Generación de PDF de Pedido de Compra Recibido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Descarga del archivo PDF del pedido de compra conteniendo la leyenda del estado "Recebido" y los importes correspondientes.
* **Resultado obtenido:** Descarga del archivo PDF del pedido de compra conteniendo la leyenda de estado e importes correspondientes en la carpeta local.
* **Evidencia:** *(Captura del documento PDF abierto en el visualizador del sistema)*

---

### 5.2. Módulo Ventas

#### 5.2.1. Gestión de Presupuestos de Venta (RF-VEN-01)

##### VEN01-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-001** | Registro de Presupuesto con Datos Válidos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Redirección al listado general de presupuestos de venta en estado "Aberto".
* **Resultado obtenido:** Redirección al listado general de presupuestos de venta en estado "Aberto" tras guardar exitosamente.
* **Evidencia:** *(Captura del presupuesto de venta en el listado general)*

---

##### VEN01-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-002** | Rechazo de Presupuesto de Venta Sin Cliente. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el envío y resalta en rojo el campo de cliente como obligatorio.
* **Resultado obtenido:** El sistema bloquea el envío y resalta en rojo el campo de cliente como obligatorio.
* **Evidencia:** *(Captura del formulario de presupuesto de venta con error de cliente)*

---

##### VEN01-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-003** | Rechazo de Presupuesto de Venta Sin Ítems. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema detiene el envío y muestra un error indicando que se requiere agregar al menos un ítem.
* **Resultado obtenido:** El sistema detiene el envío y muestra un error indicando que se requiere agregar al menos un ítem.
* **Evidencia:** *(Captura de la pestaña PRODUCTOS con el error correspondiente)*

---

##### VEN01-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-004** | Edición de Observaciones y Transporte. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El presupuesto se actualiza correctamente y los cambios persisten en el registro.
* **Resultado obtenido:** El presupuesto se actualiza correctamente y los cambios persisten en el registro.
* **Evidencia:** *(Captura de la pestaña INFORMACIÓN y TRANSPORTE tras la edición)*

---

##### VEN01-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-005** | Copiado de Presupuesto de Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se genera una cotización idéntica y clonada en estado "Aberto" con una nueva clave primaria.
* **Resultado obtenido:** Se genera una cotización idéntica y clonada en estado "Aberto" con una nueva clave primaria.
* **Evidencia:** *(Captura de la copia generada)*

---

##### VEN01-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-006** | Cancelación de Presupuesto de Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del documento cambia a "Cancelado" de forma permanente tanto en la lista como en base de datos.
* **Resultado obtenido:** El estado del documento cambia a "Cancelado" de forma permanente tanto en la lista como en base de datos.
* **Evidencia:** *(Captura del presupuesto en estado Cancelado)*

---

##### VEN01-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-007** | Control de Vencimiento de Presupuesto de Venta Hoy. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El presupuesto recién creado figura listado bajo la sección lógica de "Vence Hoje".
* **Resultado obtenido:** El presupuesto recién creado figura listado bajo la sección lógica de "Vence Hoje".
* **Evidencia:** *(Captura del listado con el presupuesto classified en Vence Hoje)*

---

##### VEN01-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-008** | Validación de Descuento Excesivo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El formulario es rechazado mostrando una advertencia que indica que el descuento supera el total del documento.
* **Resultado obtenido:** El formulario es rechazado mostrando una advertencia que indica que el descuento supera el total del documento.
* **Evidencia:** *(Captura del error de descuento superior al valor del documento)*

---

#### 5.2.2. Conversión de Presupuesto a Pedido de Venta (RF-VEN-02)

##### VEN02-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-001** | Conversión de Presupuesto Aberto a Pedido de Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido de venta se registra exitosamente en la base de datos vinculando el presupuesto origen.
* **Resultado obtenido:** El pedido de venta se registra exitosamente en la base de datos vinculando el presupuesto origen.
* **Evidencia:** *(Captura del pedido de venta generado con la referencia correcta)*

---

##### VEN02-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-002** | Rechazo de Conversión de Presupuesto Cancelado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El botón de conversión está oculto en la pantalla impidiendo la conversión.
* **Resultado obtenido:** El botón de conversión está oculto en la pantalla impidiendo la conversión.
* **Evidencia:** *(Captura de la cotización cancelada sin botón de generación)*

---

##### VEN02-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-003** | Herencia de Datos de Transporte y Flete. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La transportadora figura como "Logística Express" y el flete muestra `20.00` de forma exacta.
* **Resultado obtenido:** La transportadora figura como "Logística Express" y el flete muestra `20.00` de forma exacta.
* **Evidencia:** *(Captura de las pestañas TRANSPORTE y PRODUCTOS del pedido)*

---

##### VEN02-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-004** | Herencia de Condiciones de Pago. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Las parcelas financieras se migran idénticamente en cantidad, plazos y montos.
* **Resultado obtenido:** Las parcelas financieras se migran idénticamente en cantidad, plazos y montos.
* **Evidencia:** *(Captura de la pestaña PAGO del pedido de venta)*

---

##### VEN02-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-005** | Modificación de Cantidades en Pedido Generado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se guarda con `8.00` unidades y el presupuesto de origen conserva las `5.00` iniciales.
* **Resultado obtenido:** El pedido se guarda con `8.00` unidades y el presupuesto de origen conserva las `5.00` iniciales.
* **Evidencia:** *(Captura de las cantidades en ambos formularios)*

---

##### VEN02-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-006** | Cambio de Estado del Presupuesto Origen a Baixado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado de la cotización origen cambia a "Baixado" y se bloquea su edición o conversión posterior.
* **Resultado obtenido:** El estado de la cotización origen cambia a "Baixado" y se bloquea su edición o conversión posterior.
* **Evidencia:** *(Captura de la cotización origen en estado Baixado)*

---

##### VEN02-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-007** | Cancelar Pedido sin Alterar Presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado.
* **Resultado obtenido:** El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado.
* **Evidencia:** *(Captura de la cotización de origen intacta)*

---

##### VEN02-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-008** | Conversión con Cliente Inactivo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el flujo o muestra un mensaje de advertencia impidiendo facturar a un cliente inactivo.
* **Resultado obtenido:** El sistema bloquea el flujo impidiendo facturar a un cliente inactivo.
* **Evidencia:** *(Captura del error de validación de cliente)*

---

#### 5.2.3. Gestión de Pedidos de Ventas (RF-VEN-03)

##### VEN03-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-001** | Pedido Directo con Impacto en Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido cambia a Faturado y las existencias físicas en el local disminuyen de `25.00` a `22.00` unidades.
* **Resultado obtenido:** El pedido cambia a Faturado y las existencias físicas en el local disminuyen de `25.00` a `22.00` unidades.
* **Evidencia:** *(Captura de la consulta de inventario tras la facturación)*

---

##### VEN03-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-002** | Facturación de Pedido y Descuento de Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del pedido se actualiza a Faturado y el stock del almacén de origen se reduce a `19.00` unidades.
* **Resultado obtenido:** El estado del pedido se actualiza a Faturado y el stock del almacén de origen se reduce a `19.00` unidades.
* **Evidencia:** *(Captura del pedido facturado y consulta de inventario)*

---

##### VEN03-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-003** | Generación de Comprobante en PDF. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se descarga o previsualiza el documento PDF renderizado con el detalle formal de la venta.
* **Resultado obtenido:** Se descarga o previsualiza el documento PDF renderizado con el detalle formal de la venta.
* **Evidencia:** *(Captura de pantalla del PDF abierto)*

---

##### VEN03-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-004** | Cancelar Pedido Facturado y Reversión. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del pedido cambia a "Cancelado" y el stock en el almacén de origen aumenta a `23.00` unidades automáticamente.
* **Resultado obtenido:** El estado del pedido cambia a "Cancelado" y el stock en el almacén de origen aumenta a `23.00` unidades automáticamente.
* **Evidencia:** *(Captura del inventario restaurado)*

---

##### VEN03-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-005** | Pedido con Flete y Seguro Calculados. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El total del documento guardado calcula y refleja exactamente un importe de `120.00`.
* **Resultado obtenido:** El total del documento guardado calcula y refleja exactamente un importe de `120.00`.
* **Evidencia:** *(Captura del pedido con total calculado de 120.00)*

---

##### VEN03-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-006** | Venta con Cantidad Superior al Stock Local. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema retiene el formulario arrojando un error por insuficiencia de stock, impidiendo saldos locales negativos.
* **Resultado obtenido:** El sistema retiene el formulario arrojando un error por insuficiencia de stock, impidiendo saldos locales negativos.
* **Evidencia:** *(Captura del error en pantalla al intentar facturar)*

---

##### VEN03-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-007** | Edición de Datos de Entrega del Pedido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El registro se actualiza y los datos modificados se visualizan correctamente en el formulario.
* **Resultado obtenido:** El registro se actualiza y los datos modificados se visualizan correctamente en el formulario.
* **Evidencia:** *(Captura de la pestaña TRANSPORTE con datos actualizados)*

---

##### VEN03-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-008** | Registro de Parcelas de Pago de la Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se guarda en el sistema con el cronograma financiero enlazado.
* **Resultado obtenido:** El pedido se guarda en el sistema con el cronograma financiero enlazado.
* **Evidencia:** *(Captura de la pestaña PAGO con el plan de cuotas)*

---

##### VEN03-CPA-009
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-009** | Generación de PDF de Pedido de Venta Cancelado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se descarga el comprobante PDF con la información de la anulación del pedido.
* **Resultado obtenido:** Se descarga el comprobante PDF con la información de la anulación del pedido mostrando el banner de cancelado.
* **Evidencia:** *(Captura del documento PDF generado de la anulación comercial)*

---

##### VEN03-CPA-010
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-010** | Aplicación de Descuento Porcentual en Pedido de Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El total general de la venta guardada se recalcula exactamente a `90.00` (descontando el 10%).
* **Resultado obtenido:** El total general de la venta guardada se recalcula exactamente a `90.00` al aplicar la regla porcentual.
* **Evidencia:** *(Captura de la pestaña PRODUCTOS con el total e importes recalculados)*

---

### 5.3. Módulo Inventario (Estoque)

#### 5.3.1. Gestión de Movimientos de Estoque (RF-EST-01)

##### EST01-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-001** | Entrada por Ajuste Manual. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La transacción se registra y el stock del producto en el almacén aumenta a `20.00` unidades.
* **Resultado obtenido:** La transacción se registra y el stock del producto en el almacén aumenta a `20.00` unidades.
* **Evidencia:** *(Captura de la consulta de inventario consolidada)*

---

##### EST01-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-002** | Salida por Ajuste Manual Dentro del Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La transacción se registra y el stock disponible disminuye a `15.00` unidades en el almacén de origen.
* **Resultado obtenido:** La transacción se registra y el stock disponible disminuye a `15.00` unidades en el almacén de origen.
* **Evidencia:** *(Captura de la consulta de inventario posterior a la salida)*

---

##### EST01-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-003** | Transferencia Entre Locales de Estoque. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El stock en Almoxarifado Principal disminuye a `12.00` y en Depósito Secundario aumenta a `3.00` unidades.
* **Resultado obtenido:** El stock en Almoxarifado Principal disminuye a `12.00` y en Depósito Secundario aumenta a `3.00` unidades.
* **Evidencia:** *(Captura de la consulta de inventario mostrando ambos locales)*

---

##### EST01-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-004** | Eliminación de Entrada y Reversión Automática. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El movimiento se elimina del historial y el stock del producto disminuye automáticamente de `20.00` a `10.00` unidades.
* **Resultado obtenido:** El movimiento se elimina del historial y el stock del producto disminuye automáticamente de `20.00` a `10.00` unidades.
* **Evidencia:** *(Captura del listado de Entradas y consulta de inventario)*

---

##### EST01-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-005** | Eliminación de Salida y Reversión Automática. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El registro desaparece del listado y el stock en el almacén de origen aumenta de `10.00` a `15.00` unidades de forma automática.
* **Resultado obtenido:** El registro desaparece del listado y el stock en el almacén de origen aumenta de `10.00` a `15.00` unidades de forma automática.
* **Evidencia:** *(Captura del listado de Salidas y consulta de inventario)*

---

##### EST01-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-006** | Eliminación de Transferencia y Reversión. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El registro se elimina; el stock en Almoxarifado Principal vuelve a `15.00` y en Depósito Secundario baja a `0.00` unidades de forma automática.
* **Resultado obtenido:** El registro se elimina; el stock en Almoxarifado Principal vuelve a `15.00` y en Depósito Secundario baja a `0.00` unidades de forma automática.
* **Evidencia:** *(Captura del listado de Transferencias y consulta de inventario)*

---

##### EST01-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-007** | Salida Superior al Stock (Ajuste a Cero). | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema limita la salida de stock a las existencias disponibles reales (`10.00`), dejando el saldo final del almacén en `0.00`, impidiendo saldos negativos.
* **Resultado obtenido:** El sistema limita la salida de stock a las existencias disponibles reales (`10.00`), dejando el saldo final del almacén en `0.00`, impidiendo saldos negativos.
* **Evidencia:** *(Captura del movimiento guardado y consulta de inventario)*

---

##### EST01-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-008** | Registro de Movimiento con Local Vacío. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el envío y resalta en rojo el campo de local como requerido.
* **Resultado obtenido:** El sistema bloquea el envío y resalta en rojo el campo de local como requerido.
* **Evidencia:** *(Captura del formulario retenido con el error)*

---

##### EST01-CPA-009
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-009** | Rechazo de Transferencia con Cantidad Cero. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema detiene la transacción y muestra una alerta indicando que la cantidad debe ser mayor que cero.
* **Resultado obtenido:** El sistema detiene la transacción y muestra una alerta indicando que la cantidad debe ser mayor que cero.
* **Evidencia:** *(Captura del formulario retenido mostrando el mensaje de alerta sobre la cantidad cero)*

---

##### EST01-CPA-010
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-010** | Transferencia del Total de Existencias Disponibles. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El stock en Almoxarifado Principal se actualiza a `0.00` y en Depósito Secundario a `10.00` unidades.
* **Resultado obtenido:** El stock en Almoxarifado Principal se actualiza a `0.00` y en Depósito Secundario a `10.00` unidades de manera exacta.
* **Evidencia:** *(Captura de la consulta consolidada mostrando el traslado completo sin diferencias lógicas)*

---

#### 5.3.2. Gestión de Locales y Consulta de Estoque (RF-EST-02)

##### EST02-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-001** | Creación de Local de Estoque Válido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El almacén se registra e incorpora correctamente a la tabla de locales del sistema.
* **Resultado obtenido:** El almacén se registra e incorpora correctamente a la tabla de locales del sistema.
* **Evidencia:** *(Captura del nuevo almacén en la lista de locales)*

---

##### EST02-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-002** | Rechazo de Local con Descripción Vacía. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema retiene el formulario y muestra la etiqueta de campo obligatorio en rojo.
* **Resultado obtenido:** El sistema retiene el formulario y muestra la etiqueta de campo obligatorio en rojo.
* **Evidencia:** *(Captura del formulario de creación de local retenido)*

---

##### EST02-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-003** | Edición de Descripción de Local. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Registro actualizado correctamente en la grilla y combos del sistema.
* **Resultado obtenido:** Registro actualizado correctamente en la grilla y combos del sistema.
* **Evidencia:** *(Captura de la descripción del local modificada en el listado)*

---

##### EST02-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-004** | Consulta Consolidada de Stock Sin Filtros. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se listan todos los artículos controlados con existencias en los diferentes locales.
* **Resultado obtenido:** Se listan todos los artículos controlados con existencias en los diferentes locales.
* **Evidencia:** *(Captura de la consulta general de inventario)*

---

##### EST02-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-005** | Consulta Filtrada por Producto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La tabla de resultados muestra única y exclusivamente las existencias asociadas al "Produto A".
* **Resultado obtenido:** La tabla de resultados muestra única y exclusivamente las existencias asociadas al "Produto A".
* **Evidencia:** *(Captura de los resultados con filtro por producto activo)*

---

##### EST02-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-006** | Consulta Filtrada por Local. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se listan únicamente las existencias físicas pertenecientes a ese almacén.
* **Resultado obtenido:** Se listan únicamente las existencias físicas pertenecientes a ese almacén.
* **Evidencia:** *(Captura de los resultados con filtro por local activo)*

---

##### EST02-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-007** | Consulta Filtrada por Producto y Local. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La tabla expone una única fila detallando el stock del "Produto A" en el "Almoxarifado Principal".
* **Resultado obtenido:** La tabla expone una única fila detallando el stock del "Produto A" en el "Almoxarifado Principal".
* **Evidencia:** *(Captura de la consulta con ambos filtros cruzados)*

---

##### EST02-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-008** | Eliminación de Local con Stock Activo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el borrado definitivo informando un error de integridad de clave foránea en la base de datos.
* **Resultado obtenido:** El sistema bloquea el borrado definitivo informando un error de integridad de clave foránea en la base de datos.
* **Evidencia:** *(Captura de la alerta en pantalla al intentar eliminar local con existencias)*

---

## 6. Cobertura

La ejecución de pruebas alcanzó el **100% de cobertura** sobre el diseño previsto:

| Módulo | Casos Diseñados | Casos Ejecutados | Éxito | Fallo | Cobertura (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Compras** | 28 | 28 | 28 | 0 | 100.0% |
| **Ventas** | 26 | 26 | 26 | 0 | 100.0% |
| **Estoque** | 18 | 18 | 18 | 0 | 100.0% |
| **Total** | **72** | **72** | **72** | **0** | **100.0%** |

---

## 7. Conclusiones

* **Conformidad Funcional:** El ciclo formal de pruebas de aceptación UAT demostró la correcta operatividad y robustez de los módulos comerciales y de control de stock de djangoSIGE, respondiendo adecuadamente ante condiciones de borde y entradas erróneas.
* **Señales de Django Integradas:** Las señales de base de datos se ejecutan en transacciones atómicas transparentes para el usuario, manteniendo la exactitud del inventario tanto en operaciones de adición como en eliminaciones de registros históricos de movimientos (reversiones en cascada).
* **Calidad Operacional:** No se detectaron fallos críticos ni bloqueantes activos, por lo que el sistema satisface los criterios de salida acordados y es apto para su despliegue comercial en producción.
