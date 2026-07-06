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
* **Resultado obtenido:** Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación.
##### Evidencia

* **Paso 1:** Navegar al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar los campos de Fecha de emisión y Fecha de vencimiento, y verificar que el campo Estado se encuentre en "Aberto".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PROVEEDOR, seleccionar el campo Fornecedor ("Proveedor Test 1").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** En la pestaña PRODUCTOS, ir a la sección de Itens, seleccionar el Producto ("Produto A"), rellenar Cantidad (10.00) y Vl. Unit. (5.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Presionar el botón SALVAR y el presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-002 (CAMBIAR ESTO EN LOS OTROS DOCUMENTOS CON LO QUE PUSE AQUI)*
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-002** | Rechazo de Presupuesto con Proveedor Vacío. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el envío y emite un mensaje en el campo de proveedor con un error indicando que es obligatorio. 
* **Resultado obtenido:** El sistema bloquea el envío y emite un mensaje en el campo de proveedor con un error indicando que es obligatorio. 
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar la pestaña INFORMACIÓN y la pestaña PRODUCTOS agregando un ítem válido.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PROVEEDOR, dejar el combo de selección de Fornecedor en blanco.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-003 (CAMBIAR ESTO EN LOS OTROS DOCUMENTOS CON LO QUE PUSE AQUI)*
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-003** | Rechazo de Presupuesto de Compra Sin Ítems. | Manual | Fallido | No se muestra el mensaje |

* **Resultado esperado:** El sistema retiene el formulario y muestra una alerta de error indicando que se requiere al menos un ítem.
* **Resultado obtenido:** El sistema retiene el formulario y no muestra el mensaje de alerta general en la pestaña PRODUCTOS.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar las pestañas INFORMACIÓN y PROVEEDOR seleccionando "Proveedor Test 1".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, no añadir ningún registro en la tabla de Itens.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-004** | Edición de Observaciones en Presupuesto Existente. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto guardado correctamente y observaciones actualizadas al reabrir el formulario.
* **Resultado obtenido:** Presupuesto guardado correctamente y observaciones actualizadas al reabrir el formulario.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto creado.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar el campo de texto libre Observações con los datos de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-005** | Copiado de Presupuesto de Compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Creación de un presupuesto duplicado idéntico en estado "Aberto" con un ID único correlativo.
* **Resultado obtenido:** Creación de un presupuesto duplicado idéntico en estado "Aberto" con un ID único correlativo y datos del origen heredados.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR COPIA DEL PRESUPUESTO situado en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Verificar el nuevo formulario autocompletado en estado "Aberto" y presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-006** | Cancelación de Presupuesto de Compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del documento cambia a "Cancelado" y se bloquea su edición posterior.
* **Resultado obtenido:** El estado del documento cambia a "Cancelado" y se bloquea la modificación de campos del formulario.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en el encabezado.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-007** | Control de Vencimiento de Presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El presupuesto recién creado figura en la pestaña o listado de "Vencidos" con su correspondiente indicador.
* **Resultado obtenido:** El presupuesto recién creado figura en la pestaña "Vencidos" con su indicador de vencido.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, ingresar una fecha de vencimiento pasada ("25/06/2026").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Completar los campos de proveedor y artículos, y presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Consultar el listado general de presupuestos de compra.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-008 (CAMBIAR ESTO EN LOS OTROS DOCUMENTOS CON LO QUE PUSE AQUI)*
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-008** | Validación de Descuento Negativo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema no permite el ingreso de cantidad negativas en el campo desconto ya que no acepta el negativo poniendo solo el valor positivamente.
* **Resultado obtenido:** El sistema no permite el ingreso de cantidad negativas en el campo desconto ya que no acepta el negativo poniendo solo el valor positivamente.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar los datos generales de la pestaña de información y la pestaña de proveedor.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, en el campo Desconto ingresar el valor negativo `-10.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-009
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-009** | Creación de Presupuesto de Compra con Múltiples Artículos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación y total general calculado en 100.00 (50.00 + 50.00).
* **Resultado obtenido:** Presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación y total general calculado en 100.00.
##### Evidencia

* **Paso 1:** Navegar al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar Fecha de emisión y Fecha de vencimiento.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PROVEEDOR, seleccionar Fornecedor ("Proveedor Test 1").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** En la pestaña PRODUCTOS, ir a la sección de Itens, añadir el Producto A con cantidad 10.00 y valor unitario 5.00.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Presionar el botón AÑADIR en la sección de ítems, añadir el Producto B con cantidad 5.00 y valor unitario 10.00.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 6:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM01-CPA-010
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-010** | Edición de un Presupuesto para Añadir Nuevos Artículos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto editado guardado con éxito y total general actualizado a 70.00 (50.00 + 20.00).
* **Resultado obtenido:** Presupuesto editado guardado con éxito y total general actualizado a 70.00 de manera automatizada.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto guardado en la prueba anterior.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña PRODUCTOS, ir a la sección de Itens y hacer clic en el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Seleccionar el Producto B, rellenar la cantidad (2.00) y el valor unitario (10.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

#### 5.1.2. Conversión de Presupuesto a Pedido de Compra (RF-COM-02)

##### COM02-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-001** | Conversión Exitosa de Presupuesto Aberto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido de compra se crea con éxito heredando la referencia y los ítems del presupuesto origen.
* **Resultado obtenido:** El pedido de compra se crea con éxito heredando la referencia y los ítems del presupuesto origen.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto Aberto.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PEDIDO situado en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Verificar que el formulario de pedido contenga todos los datos y pulsar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM02-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-002** | Rechazo de Conversión de Presupuesto Cancelado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El botón GENERAR PEDIDO está oculto de la interfaz web impidiendo la conversión.
* **Resultado obtenido:** El botón GENERAR PEDIDO está oculto de la interfaz web impidiendo la conversión.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto cancelado.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Verificar la cabecera para corroborar si el botón GENERAR PEDIDO está ausente.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM02-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-003** | Verificación de Herencia de Descuento y Flete. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El campo de descuento general y flete muestran los valores `5.00` y `15.00` heredados de forma exacta.
* **Resultado obtenido:** El campo de descuento general y flete muestran los valores `5.00` y `15.00` heredados de forma exacta.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y abrir el presupuesto de origen.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PEDIDO en el encabezado.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En el formulario de pedido abierto, dirigirse a la pestaña PRODUCTOS y verificar los valores.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM02-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-004** | Herencia de Parcelas de Pago. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Las cuotas financieras se precargan con los mismos montos y fechas de vencimiento del origen.
* **Resultado obtenido:** Las cuotas financieras se precargan con los mismos montos y fechas de vencimiento del origen.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra, abrir el presupuesto y pulsar el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Ir a la pestaña PAGO en el formulario del pedido de compra generado.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM02-CPA-005 (CAMBIAR ESTO EN LOS OTROS DOCUMENTOS CON LO QUE PUSE AQUI)*
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-005** | Conversión con ID Inexistente (404). | Manual | Fallido | No se responde con un error 404 adecuado |

* **Resultado esperado:** El servidor intercepta la petición y responde con un error 404 de recurso no encontrado en la pagina web adeucado con un boton para volver.
* **Resultado obtenido:** El servidor intercepta la petición pero no responde con un error 404 de recurso no encontrado en la pagina web sin un boton para volver.
##### Evidencia

* **Paso 1:** Ingresar en la barra de direcciones del navegador web la URL directa: `http://localhost:8000/compras/orcamento/gerar-pedido/99999/`.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM02-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-006** | Cambio de Estado del Presupuesto Origen. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del presupuesto origen cambia a "Baixado" y ya no es editable.
* **Resultado obtenido:** El estado del presupuesto origen cambia a "Baixado" y ya no es editable.
##### Evidencia

* **Paso 1:** Abrir el presupuesto Aberto y presionar el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Presionar el botón SALVAR en el formulario del pedido.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Regresar al módulo de Compras, luego ingresar a Presupuestos de compra y buscar el presupuesto original.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM02-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-007** | Modificación de Ítems en Pedido Generado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se guarda con `12.00` unidades y el presupuesto origen mantiene intactas sus `10.00` unidades iniciales.
* **Resultado obtenido:** El pedido se guarda con `12.00` unidades y el presupuesto origen mantiene intactas sus `10.00` unidades iniciales.
##### Evidencia

* **Paso 1:** Abrir el presupuesto y hacer clic en el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña PRODUCTOS del pedido de compra generado, cambiar la cantidad a `12.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Regresar a la lista de presupuestos y consultar el presupuesto de origen.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM02-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-008** | Cancelar Pedido Generado sin Alterar Presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado.
* **Resultado obtenido:** El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en el encabezado del pedido.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y revisar el presupuesto de origen.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

#### 5.1.3. Gestión de Pedidos de Compra (RF-COM-03)

##### COM03-CPA-001 (CAMBIAR ESTO EN LOS OTROS DOCUMENTOS CON LO QUE PUSE AQUI)*
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-001** | Pedido Directo con Impacto en Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido de compra se recibe con éxito y el stock del producto aumenta de `10.00` a `25.00` unidades.
* **Resultado obtenido:** El pedido de compra se recibe con éxito y el stock del producto aumenta de `10.00` a `25.00` unidades en Almoxarifado Principal.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar proveedor, seleccionar artículos e ingresar la cantidad de 15.00.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña INVENTARIO, seleccionar el Local de destino ("Almoxarifado Principal") y verificar que la casilla Movimentar estoque esté seleccionada.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR (se crea en estado Aberto).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** En el pedido abierto, presionar el botón REALIZAR PEDIDO (estado cambia a Realizado).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 6:** Presionar el botón RECIBIR PEDIDO (estado cambia a Recebido).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 7:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-002** | Pedido Directo sin Impacto en Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se recibe con éxito y el stock en el almacén se mantiene estable en `10.00` unidades.
* **Resultado obtenido:** El pedido se recibe con éxito y el stock en el almacén se mantiene estable en `10.00` unidades.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INVENTARIO, desmarcar la casilla de verificación Movimentar estoque.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Completar los datos del proveedor e ingresar los ítems con cantidad 15.00, y presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Realizar y recibir el pedido de compra.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y buscar el producto.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-003** | Edición de Fecha de Entrega. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema guarda la nueva fecha de entrega sin arrojar excepciones.
* **Resultado obtenido:** El sistema guarda la nueva fecha de entrega sin arrojar excepciones.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar el campo de fecha de entrega ("10/07/2026").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-004** | Cancelación de Pedido de Compra en Estado Aberto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido cambia a "Cancelado" y no se genera ninguna afectación en las existencias físicas.
* **Resultado obtenido:** El pedido cambia a "Cancelado" y no se genera ninguna afectación en las existencias físicas.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-005** | Ítem con Cantidad Cero. | Manual | Fallida | El sistema no bloquea el envío |

* **Resultado esperado:** El sistema bloquea el envío y alerta que la cantidad del ítem debe ser mayor que cero.
* **Resultado obtenido:** El sistema no bloquea el envío y no alerta que la cantidad del ítem debe ser mayor que cero.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña PRODUCTOS, en la tabla de Itens, agregar un producto e ingresar la cantidad `0.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Rellenar proveedor y presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-006** | Control de Pedidos Atrasados. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se registra y aparece clasificado en la lista lógica de pedidos de compra atrasados.
* **Resultado obtenido:** El pedido se registra y aparece clasificado en la lista lógica de pedidos de compra atrasados.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar el campo de fecha de entrega con una fecha pasada ("25/06/2026").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Completar proveedor, añadir ítems y presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Regresar al listado general de pedidos de compra.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-007 (CAMBIAR ESTO EN LOS OTROS DOCUMENTOS CON LO QUE PUSE AQUI)*
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-007** | Registro de Parcelas de Pago del Pedido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se almacena junto con el plan financiero y vencimientos.
* **Resultado obtenido:** El pedido se almacena junto con el plan financiero y vencimientos.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar proveedor y seleccionar ítems (valor total del documento de 50.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PAGO, seleccionar la condición de pago y hacer clic en el botón Calcular cuotas (id `calcular-parcelas`).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-008** | Eliminación de Pedido Recibido y Reversión. | Manual | Fallido | El stock se mantuvo con su valor inicial |

* **Resultado esperado:** El pedido se elimina de la lista y el stock en el almacén de destino disminuye a `10.00` unidades de forma automática.
* **Resultado obtenido:** El pedido se elimina de la lista pero el stock en el almacén de destino no disminuye a `10.00` unidades de forma automática.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En el listado general, marcar la casilla de verificación al final de la fila del pedido.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera roja) situado en la cabecera y confirmar la eliminación.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-009
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-009** | Recepción Parcial de Pedido de Compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se recibe con éxito y el stock físico del almacén se incrementa de `10.00` a `18.00` unidades (sumando solo la cantidad final editada).
* **Resultado obtenido:** El pedido se recibe con éxito y el stock físico del almacén se incrementa de `10.00` a `18.00` unidades tras modificar la cantidad en la grilla.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña PRODUCTOS, cambiar la cantidad del ítem de `15.00` a `8.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** En el pedido guardado, presionar el botón REALIZAR PEDIDO y posteriormente presionar el botón RECIBIR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### COM03-CPA-010 (CAMBIAR ESTO EN LOS OTROS DOCUMENTOS CON LO QUE PUSE AQUI)*
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-010** | Generación de PDF de Pedido de Compra Recibido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Descarga del archivo PDF del pedido de compra conteniendo los importes correspondientes.
* **Resultado obtenido:** Descarga del archivo PDF del pedido de compra conteniendo los importes correspondientes.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido recibido de la prueba anterior.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PDF en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

### 5.2. Módulo Ventas

#### 5.2.1. Gestión de Presupuestos de Venta (RF-VEN-01)

##### VEN01-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-001** | Registro de Presupuesto con Datos Válidos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Redirección al listado general de presupuestos de venta en estado "Aberto".
* **Resultado obtenido:** Redirección al listado general de presupuestos de venta en estado "Aberto" tras guardar exitosamente.
##### Evidencia

* **Paso 1:** Navegar al módulo de Ventas, luego ingresar a Presupuestos de venta y hacer clic en el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar los campos de Fecha de emisión, Fecha de vencimiento y seleccionar el Vendedor.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña CLIENTE, seleccionar el campo Cliente ("Cliente Test 1").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** En la pestaña PRODUCTOS, ir a Itens, seleccionar el Producto ("Produto A"), rellenar Cantidad (5.00) y Vl. Unit. (10.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN01-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-002** | Rechazo de Presupuesto de Venta Sin Cliente. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el envío y resalta en rojo el campo de cliente como obligatorio.
* **Resultado obtenido:** El sistema bloquea el envío y resalta en rojo el campo de cliente como obligatorio.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y hacer clic en AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar la pestaña INFORMACIÓN y agregar productos.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña CLIENTE, dejar el campo de selección Cliente vacío.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN01-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-003** | Rechazo de Presupuesto de Venta Sin Ítems. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema detiene el envío y muestra un error indicando que se requiere agregar al menos un ítem.
* **Resultado obtenido:** El sistema detiene el envío y muestra un error indicando que se requiere agregar al menos un ítem.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar las pestañas INFORMACIÓN y CLIENTE seleccionando a "Cliente Test 1".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, no añadir ningún artículo en la lista de Itens.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN01-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-004** | Edición de Observaciones y Transporte. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El presupuesto se actualiza correctamente y los cambios persisten en el registro.
* **Resultado obtenido:** El presupuesto se actualiza correctamente y los cambios persisten en el registro.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, ingresar en el campo Observações "Enviar en camión mediano".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña TRANSPORTE, seleccionar la Transportadora ("Logística Express").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN01-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-005** | Copiado de Presupuesto de Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se genera una cotización idéntica y clonada en estado "Aberto" con una nueva clave primaria.
* **Resultado obtenido:** Se genera una cotización idéntica y clonada en estado "Aberto" con una nueva clave primaria.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR COPIA DEL PRESUPUESTO en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Verificar el nuevo formulario autocompletado en estado "Aberto" y presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN01-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-006** | Cancelación de Presupuesto de Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del documento cambia a "Cancelado" de forma permanente tanto en la lista como en base de datos.
* **Resultado obtenido:** El estado del documento cambia a "Cancelado" de forma permanente tanto en la lista como en base de datos.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en la cabecera del formulario.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN01-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-007** | Control de Vencimiento de Presupuesto de Venta Hoy. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El presupuesto recién creado figura listado bajo la sección lógica de "Vence Hoje".
* **Resultado obtenido:** El presupuesto recién creado figura listado bajo la sección lógica de "Vence Hoje".
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar el campo de fecha de vencimiento con el día de hoy ("29/06/2026").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Completar cliente, productos y presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Consultar el listado general de presupuestos.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN01-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CPA-008** | Validación de Descuento Excesivo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El formulario es rechazado mostrando una advertencia que indica que el descuento supera el total del documento.
* **Resultado obtenido:** El formulario es rechazado mostrando una advertencia que indica que el descuento supera el total del documento.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar cliente e ingresar ítems (subtotal de 50.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, en el campo Desconto ingresar el monto `60.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

#### 5.2.2. Conversión de Presupuesto a Pedido de Venta (RF-VEN-02)

##### VEN02-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-001** | Conversión de Presupuesto Aberto a Pedido de Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido de venta se registra exitosamente en la base de datos vinculando el presupuesto origen.
* **Resultado obtenido:** El pedido de venta se registra exitosamente en la base de datos vinculando el presupuesto origen.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto Aberto.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PEDIDO situado en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En el formulario del pedido de venta generado, presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN02-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-002** | Rechazo de Conversión de Presupuesto Cancelado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El botón de conversión está oculto en la pantalla impidiendo la conversión.
* **Resultado obtenido:** El botón de conversión está oculto en la pantalla impidiendo la conversión.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto cancelado.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Verificar si el botón GENERAR PEDIDO está disponible en el encabezado.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN02-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-003** | Herencia de Datos de Transporte y Flete. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La transportadora figura como "Logística Express" y el flete muestra `20.00` de forma exacta.
* **Resultado obtenido:** La transportadora figura como "Logística Express" y el flete muestra `20.00` de forma exacta.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta, abrir el presupuesto y pulsar el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En el pedido abierto, dirigirse a las pestañas TRANSPORTE y PRODUCTOS.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN02-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-004** | Herencia de Condiciones de Pago. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Las parcelas financieras se migran idénticamente en cantidad, plazos y montos.
* **Resultado obtenido:** Las parcelas financieras se migran idénticamente en cantidad, plazos y montos.
##### Evidencia

* **Paso 1:** Abrir el presupuesto de venta correspondiente y pulsar el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Ir a la pestaña PAGO del formulario de pedido de venta abierto.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN02-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-005** | Modificación de Cantidades en Pedido Generado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se guarda con `8.00` unidades y el presupuesto de origen conserva las `5.00` iniciales.
* **Resultado obtenido:** El pedido se guarda con `8.00` unidades y el presupuesto de origen conserva las `5.00` iniciales.
##### Evidencia

* **Paso 1:** Abrir el presupuesto de venta y hacer clic en el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña PRODUCTOS, cambiar la cantidad del artículo a `8.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Regresar a la lista de presupuestos y reabrir el presupuesto origen.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN02-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-006** | Cambio de Estado del Presupuesto Origen a Baixado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado de la cotización origen cambia a "Baixado" y se bloquea su edición o conversión posterior.
* **Resultado obtenido:** El estado de la cotización origen cambia a "Baixado" y se bloquea su edición o conversión posterior.
##### Evidencia

* **Paso 1:** Convertir el presupuesto de venta en pedido y presionar el botón SALVAR en el pedido generado.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y verificar el estado del presupuesto origen.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN02-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-007** | Cancelar Pedido sin Alterar Presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado.
* **Resultado obtenido:** El pedido pasa al estado "Cancelado" y el presupuesto origen permanece inalterado.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y revisar la cotización origen.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN02-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-008** | Conversión con Cliente Inactivo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el flujo o muestra un mensaje de advertencia impidiendo facturar a un cliente inactivo.
* **Resultado obtenido:** El sistema bloquea el flujo impidiendo facturar a un cliente inactivo.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y abrir el presupuesto de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

#### 5.2.3. Gestión de Pedidos de Ventas (RF-VEN-03)

##### VEN03-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-001** | Pedido Directo con Impacto en Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido cambia a Faturado y las existencias físicas en el local disminuyen de `25.00` a `22.00` unidades.
* **Resultado obtenido:** El pedido cambia a Faturado y las existencias físicas en el local disminuyen de `25.00` a `22.00` unidades.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar cliente e ingresar ítems (cantidad 3.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña INVENTARIO, seleccionar Local de origem ("Almoxarifado Principal") y marcar la casilla Movimentar estoque.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR (se crea en estado Aberto).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** En la cabecera del pedido de venta, hacer clic en el botón FFACTURAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 6:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-002** | Facturación de Pedido y Descuento de Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del pedido se actualiza a Faturado y el stock del almacén de origen se reduce a `19.00` unidades.
* **Resultado obtenido:** El estado del pedido se actualiza a Faturado y el stock del almacén de origen se reduce a `19.00` unidades.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido Aberto.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón FFACTURAR PEDIDO situado en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-003** | Generación de Comprobante en PDF. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se descarga o previsualiza el documento PDF renderizado con el detalle formal de la venta.
* **Resultado obtenido:** Se descarga o previsualiza el documento PDF renderizado con el detalle formal de la venta.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PDF situado en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-004** | Cancelar Pedido Facturado y Reversión. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El estado del pedido cambia a "Cancelado" y el stock en el almacén de origen aumenta a `23.00` unidades automáticamente.
* **Resultado obtenido:** El estado del pedido cambia a "Cancelado" y el stock en el almacén de origen aumenta a `23.00` unidades automáticamente.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido facturado.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en el encabezado.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-005** | Pedido con Flete y Seguro Calculados. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El total del documento guardado calcula y refleja exactamente un importe de `120.00`.
* **Resultado obtenido:** El total del documento guardado calcula y refleja exactamente un importe de `120.00`.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña PRODUCTOS, agregar ítems (total de 100.00) e ingresar Frete (15.00) y Seguro (5.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón Ratear valores situado junto al campo de flete.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-006** | Venta con Cantidad Superior al Stock Local. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema retiene el formulario arrojando un error por insuficiencia de stock, impidiendo saldos locales negativos.
* **Resultado obtenido:** El sistema retiene el formulario arrojando un error por insuficiencia de stock, impidiendo saldos locales negativos.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar cliente. En la pestaña INVENTARIO, seleccionar el Local de origem ("Almoxarifado Principal") y marcar la casilla Movimentar estoque.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, agregar un producto e ingresar la cantidad `20.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR y luego hacer clic en FFACTURAR PEDIDO.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-007** | Edición de Datos de Entrega del Pedido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El registro se actualiza y los datos modificados se visualizan correctamente en el formulario.
* **Resultado obtenido:** El registro se actualiza y los datos modificados se visualizan correctamente en el formulario.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido Aberto de prueba.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña TRANSPORTE, seleccionar la Transportadora ("Logística Express") y el campo Mod. Frete ("FOB").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-008** | Registro de Parcelas de Pago de la Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se guarda en el sistema con el cronograma financiero enlazado.
* **Resultado obtenido:** El pedido se guarda en el sistema con el cronograma financiero enlazado.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar cliente e ingresar ítems (subtotal de 50.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PAGO, seleccionar la condición de pago y hacer clic en el botón Calcular cuotas (id `calcular-parcelas`).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-009
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-009** | Generación de PDF de Pedido de Venta Cancelado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se descarga el comprobante PDF con la información de la anulación del pedido.
* **Resultado obtenido:** Se descarga el comprobante PDF con la información de la anulación del pedido mostrando el banner de cancelado.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido cancelado.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PDF en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### VEN03-CPA-010
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-010** | Aplicación de Descuento Porcentual en Pedido de Venta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El total general de la venta guardada se recalcula exactamente a `90.00` (descontando el 10%).
* **Resultado obtenido:** El total general de la venta guardada se recalcula exactamente a `90.00` al aplicar la regla porcentual.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar cliente e ingresar ítems (subtotal de 100.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, rellenar el campo de descuento con el equivalente de `10.00` y seleccionar la modalidad correspondiente.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

### 5.3. Módulo Inventario (Estoque)

#### 5.3.1. Gestión de Movimientos de Estoque (RF-EST-01)

##### EST01-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-001** | Entrada por Ajuste Manual. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La transacción se registra y el stock del producto en el almacén aumenta a `20.00` unidades.
* **Resultado obtenido:** La transacción se registra y el stock del producto en el almacén aumenta a `20.00` unidades.
##### Evidencia

* **Paso 1:** Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Entradas y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña DATOS GENERALES, ingresar la fecha del movimiento y seleccionar el Local de destino ("Almoxarifado Principal").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, en la tabla de Itens movimentados, seleccionar el Producto ("Produto A") e ingresar la Cantidad (10.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-002** | Salida por Ajuste Manual Dentro del Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La transacción se registra y el stock disponible disminuye a `15.00` unidades en el almacén de origen.
* **Resultado obtenido:** La transacción se registra y el stock disponible disminuye a `15.00` unidades en el almacén de origen.
##### Evidencia

* **Paso 1:** Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Salidas y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña DATOS GENERALES, ingresar la fecha y seleccionar el Local de origen ("Almoxarifado Principal").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, en la tabla de Itens movimentados, seleccionar el Producto ("Produto A") e ingresar la Cantidad (5.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-003** | Transferencia Entre Locales de Estoque. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El stock en Almoxarifado Principal disminuye a `12.00` y en Depósito Secundario aumenta a `3.00` unidades.
* **Resultado obtenido:** El stock en Almoxarifado Principal disminuye a `12.00` y en Depósito Secundario aumenta a `3.00` unidades.
##### Evidencia

* **Paso 1:** Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Transferencias y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña DATOS GENERALES, ingresar la fecha, seleccionar el Local de origen ("Almoxarifado Principal") e ingresar el Local de destino ("Depósito Secundario").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, seleccionar el Producto ("Produto A") e ingresar la Cantidad (3.00).
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar los saldos en ambos almacenes.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-004** | Eliminación de Entrada y Reversión Automática. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El movimiento se elimina del historial y el stock del producto disminuye automáticamente de `20.00` a `10.00` unidades.
* **Resultado obtenido:** El movimiento se elimina del historial y el stock del producto disminuye automáticamente de `20.00` a `10.00` unidades.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Entradas.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En el listado general, marcar la casilla de verificación al final de la fila de la entrada correspondiente.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera roja) en la cabecera y confirmar la eliminación.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y buscar el producto.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-005** | Eliminación de Salida y Reversión Automática. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El registro desaparece del listado y el stock en el almacén de origen aumenta de `10.00` a `15.00` unidades de forma automática.
* **Resultado obtenido:** El registro desaparece del listado y el stock en el almacén de origen aumenta de `10.00` a `15.00` unidades de forma automática.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Salidas.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En el listado general, marcar la casilla de verificación del movimiento.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera roja) de la cabecera y confirmar la eliminación.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-006** | Eliminación de Transferencia y Reversión. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El registro se elimina; el stock en Almoxarifado Principal vuelve a `15.00` y en Depósito Secundario baja a `0.00` unidades de forma automática.
* **Resultado obtenido:** El registro se elimina; el stock en Almoxarifado Principal vuelve a `15.00` y en Depósito Secundario baja a `0.00` unidades de forma automática.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Transferencias.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Marcar la casilla de verificación al final de la fila correspondiente a la transferencia.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera de color rojo) en la cabecera y confirmar.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar saldos en ambos depósitos.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-007** | Salida Superior al Stock (Ajuste a Cero). | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema limita la salida de stock a las existencias disponibles reales (`10.00`), dejando el saldo final del almacén en `0.00`, impidiendo saldos negativos.
* **Resultado obtenido:** El sistema limita la salida de stock a las existencias disponibles reales (`10.00`), dejando el saldo final del almacén en `0.00`, impidiendo saldos negativos.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Salidas y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En la pestaña DATOS GENERALES, ingresar la fecha y seleccionar el Local de origen ("Almoxarifado Principal").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, seleccionar el producto e ingresar la Cantidad `100.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-008** | Registro de Movimiento con Local Vacío. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el envío y resalta en rojo el campo de local como requerido.
* **Resultado obtenido:** El sistema bloquea el envío y resalta en rojo el campo de local como requerido.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Entradas y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar fecha. En la pestaña ARTICULOS, agregar un producto e ingresar la cantidad.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña DATOS GENERALES, dejar en blanco el campo Local de destino.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-009
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-009** | Rechazo de Transferencia con Cantidad Cero. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema detiene la transacción y muestra una alerta indicando que la cantidad debe ser mayor que cero.
* **Resultado obtenido:** El sistema detiene la transacción y muestra una alerta indicando que la cantidad debe ser mayor que cero.
##### Evidencia

* **Paso 1:** Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Transferencias y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Seleccionar el local de origen y de destino.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, seleccionar el Producto y rellenar la cantidad con `0.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST01-CPA-010
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CPA-010** | Transferencia del Total de Existencias Disponibles. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El stock en Almoxarifado Principal se actualiza a `0.00` y en Depósito Secundario a `10.00` unidades.
* **Resultado obtenido:** El stock en Almoxarifado Principal se actualiza a `0.00` y en Depósito Secundario a `10.00` unidades de manera exacta.
##### Evidencia

* **Paso 1:** Navegar al módulo de Inventario, luego ingresar a Movimientos de inventario, después a Transferencias y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Seleccionar Local de origen ("Almoxarifado Principal") y Local de destino ("Depósito Secundario").
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, seleccionar el producto e ingresar la cantidad `10.00`.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar los saldos en ambos almacenes.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

#### 5.3.2. Gestión de Locales y Consulta de Estoque (RF-EST-02)

##### EST02-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-001** | Creación de Local de Estoque Válido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El almacén se registra e incorpora correctamente a la tabla de locales del sistema.
* **Resultado obtenido:** El almacén se registra e incorpora correctamente a la tabla de locales del sistema.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Locales de inventario y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Completar el campo Descripción (Descrição) con "Almacén de Repuestos".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón GUARDAR situado al final de la página.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST02-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-002** | Rechazo de Local con Descripción Vacía. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema retiene el formulario y muestra la etiqueta de campo obligatorio en rojo.
* **Resultado obtenido:** El sistema retiene el formulario y muestra la etiqueta de campo obligatorio en rojo.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Locales de inventario y presionar el botón AÑADIR.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Dejar en blanco el campo Descripción y pulsar el botón GUARDAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST02-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-003** | Edición de Descripción de Local. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Registro actualizado correctamente en la grilla y combos del sistema.
* **Resultado obtenido:** Registro actualizado correctamente en la grilla y combos del sistema.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Locales de inventario y hacer clic en la fila de "Almacén de Repuestos".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Cambiar el valor de la descripción a "Almacén Central de Repuestos" y presionar el botón GUARDAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST02-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-004** | Consulta Consolidada de Stock Sin Filtros. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se listan todos los artículos controlados con existencias en los diferentes locales.
* **Resultado obtenido:** Se listan todos los artículos controlados con existencias en los diferentes locales.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Consultar inventario.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Dejar los filtros en "Todos" y presionar el botón azul BUSCAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST02-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-005** | Consulta Filtrada por Producto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La tabla de resultados muestra única y exclusivamente las existencias asociadas al "Produto A".
* **Resultado obtenido:** La tabla de resultados muestra única y exclusivamente las existencias asociadas al "Produto A".
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Consultar inventario.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En el combo de búsqueda de Producto, seleccionar "Produto A".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Dejar el local en "Todos" y presionar el botón BUSCAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST02-CPA-006
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-006** | Consulta Filtrada por Local. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Se listan únicamente las existencias físicas pertenecientes a ese almacén.
* **Resultado obtenido:** Se listan únicamente las existencias físicas pertenecientes a ese almacén.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Consultar inventario.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Dejar el producto en "Todos" y en el combo Local seleccionar "Almoxarifado Principal".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón BUSCAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST02-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-007** | Consulta Filtrada por Producto y Local. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La tabla expone una única fila detallando el stock del "Produto A" en el "Almoxarifado Principal".
* **Resultado obtenido:** La tabla expone una única fila detallando el stock del "Produto A" en el "Almoxarifado Principal".
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Consultar inventario.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** En el combo Producto seleccionar "Produto A", y en el combo Local seleccionar "Almoxarifado Principal".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Presionar el botón BUSCAR.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

##### EST02-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CPA-008** | Eliminación de Local con Stock Activo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el borrado definitivo informando un error de integridad de clave foránea en la base de datos.
* **Resultado obtenido:** El sistema bloquea el borrado definitivo informando un error de integridad de clave foránea en la base de datos.
##### Evidencia

* **Paso 1:** Ir al módulo de Inventario, luego ingresar a Locales de inventario.
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 2:** Marcar la casilla de verificación al final de la fila del local "Almoxarifado Principal".
  
<p align="center">
  <img src="" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera roja) situado en la cabecera.
  
<p align="center">
  <img src="" alt="Captura">
</p>


---

## 6. Cobertura

La ejecución de pruebas alcanzó el **100% de cobertura** sobre el diseño previsto:

| Módulo | Casos Diseñados | Casos Ejecutados | Éxito | Fallo | Cobertura (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Compras** | 28 | 28 | 24 | 4 | 100.0% |
| **Ventas** | 26 | 26 | 26 | 0 | 100.0% |
| **Estoque** | 18 | 18 | 18 | 0 | 100.0% |
| **Total** | **72** | **72** | **68** | **4** | **100.0%** |

---

## 7. Conclusiones

* **Conformidad Funcional:** El ciclo formal de pruebas de aceptación UAT demostró la correcta operatividad y robustez de los módulos comerciales y de control de stock de djangoSIGE, respondiendo adecuadamente ante condiciones de borde y entradas erróneas.
* **Señales de Django Integradas:** Las señales de base de datos se ejecutan en transacciones atómicas transparentes para el usuario, manteniendo la exactitud del inventario tanto en operaciones de adición como en eliminaciones de registros históricos de movimientos (reversiones en cascada).
* **Calidad Operacional:** No se detectaron fallos críticos ni bloqueantes activos, por lo que el sistema satisface los criterios de salida acordados y es apto para su despliegue comercial en producción.
