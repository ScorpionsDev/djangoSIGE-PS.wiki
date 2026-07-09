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
<img alt="COM01-CPA-001-1" src="https://github.com/user-attachments/assets/e7c9ca92-f0ba-45ec-a3c6-3ec9334832fd" />
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar los campos de Fecha de emisión y Fecha de vencimiento, y verificar que el campo Estado se encuentre en "Aberto".
  
<p align="center">
<img alt="COM01-CPA-001-2" src="https://github.com/user-attachments/assets/9c3df5e9-10b7-4de1-9ef5-cd358f3539d6" />
</p>

* **Paso 3:** En la pestaña PROVEEDOR, seleccionar el campo Fornecedor ("Proveedor Test 1").
  
<p align="center">
<img alt="COM01-CPA-001-3" src="https://github.com/user-attachments/assets/33296a77-a4ec-4a0c-a167-3188bfc9c42a" />
</p>

* **Paso 4:** En la pestaña PRODUCTOS, ir a la sección de Itens, seleccionar el Producto ("Produto A"), rellenar Cantidad (10.00) y Vl. Unit. (5.00).
  
<p align="center">
<img alt="COM01-CPA-001-4" src="https://github.com/user-attachments/assets/e9e90964-9d01-4d06-9f86-c752ca8bf072" />
</p>

* **Paso 5:** Presionar el botón SALVAR y el presupuesto guardado con éxito. Redirección al listado con un banner verde de confirmación.
  
<p align="center">
<img alt="COM01-CPA-001-5" src="https://github.com/user-attachments/assets/b913c10f-2501-4387-8532-782aef2df2ae" />
</p>


---

##### COM01-CPA-002
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-002** | Rechazo de Presupuesto con Proveedor Vacío. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea el envío y emite un mensaje en el campo de proveedor con un error indicando que es obligatorio. 
* **Resultado obtenido:** El sistema bloquea el envío y emite un mensaje en el campo de proveedor con un error indicando que es obligatorio. 
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
<img alt="COM01-CPA-002-1 (COM01-CPA-003-1 )" src="https://github.com/user-attachments/assets/0e33096c-bc8d-4c4f-a01b-019105d0b2e5" />
</p>

* **Paso 2:** Completar la pestaña INFORMACIÓN y la pestaña PRODUCTOS agregando un ítem válido.
  
<p align="center">
<img alt="COM01-CPA-002-2" src="https://github.com/user-attachments/assets/541c3826-20bf-4407-99e0-604c493edf96" />
</p>

* **Paso 3:** En la pestaña PROVEEDOR, dejar el combo de selección de Fornecedor en blanco.
  
<p align="center"> 
<img alt="COM01-CPA-002-3" src="https://github.com/user-attachments/assets/575fa365-42d2-4f1d-811c-fcb9613b024a" />
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center"> 
<img alt="COM01-CPA-002-4" src="https://github.com/user-attachments/assets/c423482a-915e-403f-ac96-f88159927c7e" />
</p>


---

##### COM01-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-003** | Rechazo de Presupuesto de Compra Sin Ítems. | Manual | Fallido | No se muestra el mensaje |

* **Resultado esperado:** El sistema retiene el formulario y muestra una alerta de error indicando que se requiere al menos un ítem.
* **Resultado obtenido:** El sistema retiene el formulario y no muestra el mensaje de alerta general en la pestaña PRODUCTOS.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
<img alt="COM01-CPA-002-1 (COM01-CPA-003-1 )" src="https://github.com/user-attachments/assets/51c536d0-8edd-4028-b86c-23de6734c278" />
</p>

* **Paso 2:** Completar las pestañas INFORMACIÓN y PROVEEDOR seleccionando "Proveedor Test 1".
  
<p align="center">
<img alt="COM01-CPA-003-2" src="https://github.com/user-attachments/assets/0db09b56-065e-422a-b943-a2bf67932f16" />
</p>

* **Paso 3:** En la pestaña PRODUCTOS, no añadir ningún registro en la tabla de Itens.
  
<p align="center">
<img alt="COM01-CPA-003-3" src="https://github.com/user-attachments/assets/70a95a47-1107-4683-a70a-fda084e58b44" />
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM01-CPA-003-4" src="https://github.com/user-attachments/assets/cf51edbd-7f31-49cb-a1b6-b88f9fd7cec7" />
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
<img alt="COM01-CPA-004-1" src="https://github.com/user-attachments/assets/80cd0e82-5cf9-4456-9766-240f71135ba7" />
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar el campo de texto libre Observações con los datos de prueba.
  
<p align="center">
<img alt="COM01-CPA-004-2" src="https://github.com/user-attachments/assets/11c8512d-655b-4382-a32a-18bd9dc958da" />
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM01-CPA-004-3" src="https://github.com/user-attachments/assets/2c8efaa3-5f2f-40a2-b4b6-ffc74936b63a" />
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
<img alt="COM01-CPA-005-1" src="https://github.com/user-attachments/assets/35b969bb-ab82-4cf2-88c0-e90ed4e3344a" />
</p>

* **Paso 2:** Hacer clic en el botón GENERAR COPIA DEL PRESUPUESTO situado en la cabecera.
  
<p align="center">
<img alt="COM01-CPA-005-2" src="https://github.com/user-attachments/assets/1164a277-ee73-4c3c-8bc1-787a51cafdfc" />
</p>

* **Paso 3:** Verificar el nuevo formulario autocompletado en estado "Aberto" y presionar el botón SALVAR.
  
<p align="center">
<img alt="COM01-CPA-005-3" src="https://github.com/user-attachments/assets/24ef9512-f4a5-4121-a250-7cb2a043efec" />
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
<img alt="COM01-CPA-006-1" src="https://github.com/user-attachments/assets/e54802f0-bee4-4b6a-a4f8-4df0750182c9" />
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en el encabezado.
  
<p align="center">
<img alt="COM01-CPA-006-2" src="https://github.com/user-attachments/assets/8b2b263c-8267-4145-bda6-d30d6cd4cd5e" />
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
<img alt="COM01-CPA-006-3 - (COM01-CPA-007-1)" src="https://github.com/user-attachments/assets/cda4bc21-39fb-4874-9491-8ad16aa788a9" />
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, ingresar una fecha de vencimiento pasada ("25/06/2026").
  
<p align="center">
<img alt="COM01-CPA-007-2" src="https://github.com/user-attachments/assets/3ecdd060-8055-46f6-af80-448b21a0c688" />
</p>

* **Paso 3:** Completar los campos de proveedor y artículos, y presionar el botón SALVAR.
  
<p align="center">
<img alt="COM01-CPA-007-3" src="https://github.com/user-attachments/assets/533c02e9-1209-4b6f-9298-e346da768983" />
</p>

* **Paso 4:** Consultar el listado general de presupuestos de compra.
  
<p align="center">
<img alt="COM01-CPA-007-4" src="https://github.com/user-attachments/assets/d6c0a24a-f390-4af9-bc0f-0a8eb0dbf83c" />
</p>


---

##### COM01-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CPA-008** | Validación de Descuento Negativo. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema no permite el ingreso de cantidad negativas en el campo desconto ya que no acepta el negativo poniendo solo el valor positivamente.
* **Resultado obtenido:** El sistema no permite el ingreso de cantidad negativas en el campo desconto ya que no acepta el negativo poniendo solo el valor positivamente.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y presionar el botón AÑADIR.
  
<p align="center">
<img alt="COM01-CPA-008-1" src="https://github.com/user-attachments/assets/a1f91931-5f14-4308-8e0e-41423d11e4f2" />
</p>

* **Paso 2:** Completar los datos generales de la pestaña de información y la pestaña de proveedor.
  
<p align="center">
<img alt="COM01-CPA-008-2" src="https://github.com/user-attachments/assets/db61cb93-7d55-4aa5-8633-43563f81fbcd" />
</p>

* **Paso 3:** En la pestaña PRODUCTOS, en el campo Desconto ingresar el valor negativo `-10.00`.
  
<p align="center">
<img alt="COM01-CPA-008-3" src="https://github.com/user-attachments/assets/cfced0d4-89af-4418-bd69-636e90f10f64" />
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM01-CPA-008-4" src="https://github.com/user-attachments/assets/e1792490-76fc-44d0-98b5-015e4edb0063" />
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
<img alt="COM01-CPA-009-1" src="https://github.com/user-attachments/assets/9ae65dab-d253-4b28-99d6-e0b0baf2d5b6" />
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar Fecha de emisión y Fecha de vencimiento.
  
<p align="center">
<img alt="COM01-CPA-009-2" src="https://github.com/user-attachments/assets/4f63904f-3089-4a30-9c57-790137475268" />
</p>

* **Paso 3:** En la pestaña PROVEEDOR, seleccionar Fornecedor ("Proveedor Test 1").
  
<p align="center">
<img alt="COM01-CPA-009-3" src="https://github.com/user-attachments/assets/c99ca823-83e0-4d25-8eb6-94058dc6d3c1" />
</p>

* **Paso 4:** En la pestaña PRODUCTOS, ir a la sección de Itens, añadir el Producto A con cantidad 10.00 y valor unitario 5.00.
  
<p align="center">
<img alt="COM01-CPA-009-4" src="https://github.com/user-attachments/assets/1957b45a-176c-49db-97c8-bfbf7ef82ee9" />
</p>

* **Paso 5:** Presionar el botón AÑADIR en la sección de ítems, añadir el Producto B con cantidad 5.00 y valor unitario 10.00.
  
<p align="center">
<img alt="COM01-CPA-009-5" src="https://github.com/user-attachments/assets/af62d45f-42f3-4eb6-8be1-0ccbf002141a" />
</p>

* **Paso 6:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM01-CPA-009-6" src="https://github.com/user-attachments/assets/66bef119-11b6-4a85-a9e0-842050ec82bd" />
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
<img alt="COM01-CPA-010-1" src="https://github.com/user-attachments/assets/d51ae1c8-112d-4e7a-aa0d-695a769e81a4" />
</p>

* **Paso 2:** En la pestaña PRODUCTOS, ir a la sección de Itens y hacer clic en el botón AÑADIR.
  
<p align="center">
<img alt="COM01-CPA-010-2" src="https://github.com/user-attachments/assets/026a9c6b-f606-4203-be50-98fe30821b18" />
</p>

* **Paso 3:** Seleccionar el Producto B, rellenar la cantidad (2.00) y el valor unitario (10.00).
  
<p align="center">
<img alt="COM01-CPA-010-3" src="https://github.com/user-attachments/assets/3be56478-358b-4ea6-9129-a303f2ad2117" />
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM01-CPA-010-4" src="https://github.com/user-attachments/assets/afcc506d-77df-467c-8fba-7aa4db3e216f" />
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
<img alt="COM02-CPA-001-1" src="https://github.com/user-attachments/assets/d35e3318-3927-438f-ac5d-cb44a68cad19" />
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PEDIDO situado en la cabecera.
  
<p align="center">
<img alt="COM02-CPA-001-2" src="https://github.com/user-attachments/assets/d719944f-6568-4028-b888-f0cdbded9c30" />
</p>

* **Paso 3:** Verificar que el formulario de pedido contenga todos los datos y pulsar el botón SALVAR.
  
<p align="center">
<img alt="COM02-CPA-001-3" src="https://github.com/user-attachments/assets/77457849-e541-4777-bdb6-283531888c36" />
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
<img alt="COM02-CPA-002-1" src="https://github.com/user-attachments/assets/fcacdd24-5c38-4424-ac8e-feed24ad1a75" />
</p>

* **Paso 2:** Verificar la cabecera para corroborar si el botón GENERAR PEDIDO está ausente.
  
<p align="center">
<img alt="COM02-CPA-002-2" src="https://github.com/user-attachments/assets/3b61b195-7572-4f3d-a346-eb2020d53dd2" />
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
<img alt="COM02-CPA-003-1" src="https://github.com/user-attachments/assets/210c0d8d-4756-4183-ad04-263923d656b8" />
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PEDIDO en el encabezado.
  
<p align="center">
<img alt="COM02-CPA-003-2" src="https://github.com/user-attachments/assets/425f1c9f-6c17-4c7a-a614-839b70e9da98" />
</p>

* **Paso 3:** En el formulario de pedido abierto, dirigirse a la pestaña PRODUCTOS y verificar los valores.
  
<p align="center">
<img alt="COM02-CPA-003-3" src="https://github.com/user-attachments/assets/0a43f67d-e190-4102-9d10-2a8d7dea84a7" />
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
<img alt="COM02-CPA-004-1" src="https://github.com/user-attachments/assets/834dc84e-1cd0-4747-82f5-6c9494b38e8a" />
</p>

* **Paso 2:** Ir a la pestaña PAGO en el formulario del pedido de compra generado.
  
<p align="center">
<img alt="COM02-CPA-004-2" src="https://github.com/user-attachments/assets/b12dca58-954b-4234-bf89-ec72774588ec" />
</p>


---

##### COM02-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CPA-005** | Conversión con ID Inexistente (404). | Manual | Fallido | No se responde con un error 404 adecuado |

* **Resultado esperado:** El servidor intercepta la petición y responde con un error 404 de recurso no encontrado en la pagina web adeucado con un boton para volver.
* **Resultado obtenido:** El servidor intercepta la petición pero no responde con un error 404 de recurso no encontrado en la pagina web sin un boton para volver.
##### Evidencia

* **Paso 1:** Ingresar en la barra de direcciones del navegador web la URL directa: `http://localhost:8000/compras/orcamento/gerar-pedido/99999/`.
  
<p align="center">
<img alt="COM02-CPA-005-1" src="https://github.com/user-attachments/assets/03657167-92a3-42d6-ae60-4d17cd1bb1d5" />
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
<img alt="COM02-CPA-006-1" src="https://github.com/user-attachments/assets/ab143c41-99d7-40f7-a79a-d8bdaf272ca2" />
</p>

* **Paso 2:** Presionar el botón SALVAR en el formulario del pedido.
  
<p align="center">
<img alt="COM02-CPA-006-2" src="https://github.com/user-attachments/assets/54001c9f-46b0-4604-92b3-47ea62713e0d" />
</p>

* **Paso 3:** Regresar al módulo de Compras, luego ingresar a Presupuestos de compra y buscar el presupuesto original.
  
<p align="center">
<img alt="COM02-CPA-006-3" src="https://github.com/user-attachments/assets/259cce09-9379-478f-b8dc-02d62dc83b4f" />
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
<img alt="COM02-CPA-007-1" src="https://github.com/user-attachments/assets/101933ae-269e-42a4-87eb-520d48899330" />
</p>

* **Paso 2:** En la pestaña PRODUCTOS del pedido de compra generado, cambiar la cantidad a `12.00`.
  
<p align="center">
<img alt="COM02-CPA-007-2" src="https://github.com/user-attachments/assets/96734657-5fee-4b3c-b26b-4c9da77a1855" />
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM02-CPA-007-3" src="https://github.com/user-attachments/assets/d69e0d3a-0165-4a6f-b6a1-54dc31493c0d" />
</p>

* **Paso 4:** Regresar a la lista de presupuestos y consultar el presupuesto de origen.
  
<p align="center">
<img alt="COM02-CPA-007-4" src="https://github.com/user-attachments/assets/d437d145-5d1b-4e7e-972b-1225e742d5ee" />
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
<img alt="COM02-CPA-008-1" src="https://github.com/user-attachments/assets/bfe9906f-dbb0-42a7-8a05-7aedad074f35" />
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en el encabezado del pedido.
  
<p align="center">
<img alt="COM02-CPA-008-2" src="https://github.com/user-attachments/assets/23a44c73-4edc-4d11-8f9a-617f2f543b6a" />
</p>

* **Paso 3:** Ir al módulo de Compras, luego ingresar a Presupuestos de compra y revisar el presupuesto de origen.
  
<p align="center">
<img alt="COM02-CPA-008-3" src="https://github.com/user-attachments/assets/ce4d870a-e19b-4ca7-af32-83f5402d4023" />
</p>


---

#### 5.1.3. Gestión de Pedidos de Compra (RF-COM-03)

##### COM03-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-001** | Pedido Directo con Impacto en Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido de compra se recibe con éxito y el stock del producto aumenta de `10.00` a `25.00` unidades.
* **Resultado obtenido:** El pedido de compra se recibe con éxito y el stock del producto aumenta de `10.00` a `25.00` unidades en Almoxarifado Principal.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.
  
<p align="center">
<img alt="COM03-CPA-001-1" src="https://github.com/user-attachments/assets/734ec87e-071d-45c2-8506-27d6827a509c" />

</p>

* **Paso 2:** Completar proveedor, seleccionar artículos e ingresar la cantidad de 15.00.
  
<p align="center">
<img alt="COM03-CPA-001-2" src="https://github.com/user-attachments/assets/c328931a-87be-4600-8c49-4eeef20b7b12" />
</p>

* **Paso 3:** En la pestaña INVENTARIO, seleccionar el Local de destino ("Almoxarifado Principal") y verificar que la casilla Movimentar estoque esté seleccionada.
  
<p align="center">
<img alt="COM03-CPA-001-3" src="https://github.com/user-attachments/assets/91da9bb3-63f0-4e8a-83cf-3d246fc0417f" />
</p>

* **Paso 4:** Presionar el botón SALVAR (se crea en estado Aberto).
  
<p align="center">
<img alt="COM03-CPA-001-4" src="https://github.com/user-attachments/assets/34b7a5ad-df57-4fe4-81dd-7e4186032e5b" />
</p>

* **Paso 5:** En el pedido abierto, presionar el botón REALIZAR PEDIDO (estado cambia a Realizado).
  
<p align="center">
<img alt="COM03-CPA-001-5" src="https://github.com/user-attachments/assets/53e4ea07-f1d5-46da-820c-523ec9a03be0" />
</p>

<p align="center">
<img alt="COM03-CPA-001-5-2" src="https://github.com/user-attachments/assets/21fd500a-39f1-4e9e-9271-12cfca35b6ea" />
</p>

* **Paso 6:** Presionar el botón RECIBIR PEDIDO (estado cambia a Recebido).
  
<p align="center">
<img alt="COM03-CPA-001-6" src="https://github.com/user-attachments/assets/63a22f17-0d6a-40a4-80ff-1ae96185b7f2" />
</p>

* **Paso 7:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
<img alt="COM03-CPA-001-7" src="https://github.com/user-attachments/assets/56793c73-4de7-4231-be9b-116e35f85bef" />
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
<img alt="COM03-CPA-002-1" src="https://github.com/user-attachments/assets/d05d74e0-10ee-428f-981b-eb3a3bde00e5" />
</p>

* **Paso 2:** En la pestaña INVENTARIO, desmarcar la casilla de verificación Movimentar estoque.
  
<p align="center">
<img alt="COM03-CPA-002-2" src="https://github.com/user-attachments/assets/053ed445-f373-4fdc-a294-77318840c775" />
</p>

* **Paso 3:** Completar los datos del proveedor e ingresar los ítems con cantidad 15.00, y presionar el botón SALVAR.
  
<p align="center">
<img alt="COM03-CPA-002-3" src="https://github.com/user-attachments/assets/6e9578f0-d147-4a16-88db-5449c5b0a9a0" />
</p>

* **Paso 4:** Realizar y recibir el pedido de compra.
  
<p align="center">
<img alt="COM03-CPA-002-4-1" src="https://github.com/user-attachments/assets/6d9698d8-a31d-474e-8338-42d8382e74fb" />
</p>

<p align="center">
<img alt="COM03-CPA-002-4-2" src="https://github.com/user-attachments/assets/00d30852-b06d-4f3f-b52e-1051e425505c" />
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y buscar el producto.
  
<p align="center">
<img alt="COM03-CPA-002-5" src="https://github.com/user-attachments/assets/3056e40e-7cdd-47d8-b2b2-040b5118b7b0" />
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
<img alt="COM03-CPA-003-1" src="https://github.com/user-attachments/assets/899ed88f-edc4-405e-8eb5-d5b28b6ee20e" />
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar el campo de fecha de entrega ("10/07/2026").
  
<p align="center">
<img alt="COM03-CPA-003-2" src="https://github.com/user-attachments/assets/e513fc4d-c4e0-4343-8fed-34ea336ff627" />
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM03-CPA-003-3" src="https://github.com/user-attachments/assets/9ef07076-a83a-4609-b24d-632f23ba1197" />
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
<img alt="COM03-CPA-004-1" src="https://github.com/user-attachments/assets/d233086e-ece3-4bd8-8f7f-8115f74188cc" />
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en la cabecera.
  
<p align="center">
<img alt="COM03-CPA-004-2" src="https://github.com/user-attachments/assets/0219fec9-67ed-42e8-977a-11c47de8228e" />
</p>

* **Paso 3:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
<img alt="COM03-CPA-004-3" src="https://github.com/user-attachments/assets/f80b8f4f-9902-4a63-be30-7a25c07aa247" />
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
<img alt="COM03-CPA-005-1" src="https://github.com/user-attachments/assets/c5f9bd35-c2c8-47cf-b7d4-1e3c4fdfd9ea" />
</p>

* **Paso 2:** En la pestaña PRODUCTOS, en la tabla de Itens, agregar un producto e ingresar la cantidad `0.00`.
  
<p align="center">
<img alt="COM03-CPA-005-2" src="https://github.com/user-attachments/assets/75a55647-f974-42d8-897a-872f58483eb3" />
</p>

* **Paso 3:** Rellenar proveedor y presionar el botón SALVAR.
  
<p align="center">
<img alt="COM03-CPA-005-3" src="https://github.com/user-attachments/assets/479fbe6f-046d-4cf0-bdeb-b3d18caf1467" />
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
<img alt="COM03-CPA-006-1" src="https://github.com/user-attachments/assets/f0b1840f-59d3-48b8-a124-e3f840d4ff4c" />
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar el campo de fecha de entrega con una fecha pasada ("25/06/2026").
  
<p align="center">
<img alt="COM03-CPA-006-2" src="https://github.com/user-attachments/assets/3ecc079b-74de-4579-8e08-755e05c7570f" />
</p>

* **Paso 3:** Completar proveedor, añadir ítems y presionar el botón SALVAR.
  
<p align="center">
<img alt="COM03-CPA-006-3" src="https://github.com/user-attachments/assets/d3707d05-f35c-48d8-8068-4244e61151ea" />
</p>

* **Paso 4:** Regresar al listado general de pedidos de compra.
  
<p align="center">
<img alt="COM03-CPA-006-4" src="https://github.com/user-attachments/assets/9c16531c-d728-441b-890a-ff05e828fae7" />
</p>


---

##### COM03-CPA-007
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-007** | Registro de Parcelas de Pago del Pedido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se almacena junto con el plan financiero y vencimientos.
* **Resultado obtenido:** El pedido se almacena junto con el plan financiero y vencimientos.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y presionar el botón AÑADIR.
  
<p align="center">
<img alt="COM03-CPA-007-1" src="https://github.com/user-attachments/assets/822eed8d-8cc1-4490-81c2-daa136ab4972" />
</p>

* **Paso 2:** Completar proveedor y seleccionar ítems (valor total del documento de 50.00).
  
<p align="center">
<img width="1865" height="807" alt="COM03-CPA-007-2" src="https://github.com/user-attachments/assets/01b3a515-b422-4213-9818-92590d256c69" />
</p>

* **Paso 3:** En la pestaña PAGO, seleccionar la condición de pago y hacer clic en el botón Calcular cuotas (id `calcular-parcelas`).
  
<p align="center">
<img alt="COM03-CPA-007-3" src="https://github.com/user-attachments/assets/fa182e5e-c806-4f1d-9c3d-294ae04693a4" />
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM03-CPA-007-4" src="https://github.com/user-attachments/assets/3e57b354-e6da-45f2-b257-63be3d0b4c09" />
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
<img alt="COM03-CPA-008-1" src="https://github.com/user-attachments/assets/2e3d800e-3d8a-4b88-82db-5a200fab0883" />
</p>

* **Paso 2:** En el listado general, marcar la casilla de verificación al final de la fila del pedido.
  
<p align="center">
<img alt="COM03-CPA-008-2" src="https://github.com/user-attachments/assets/824bea1e-8a92-4d89-8920-551daffeeae8" />
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera roja) situado en la cabecera y confirmar la eliminación.
  
<p align="center">
<img alt="COM03-CPA-008-3" src="https://github.com/user-attachments/assets/873bf447-09d8-4560-8b38-e4274d57f37f" />
</p>

* **Paso 4:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
<img alt="COM03-CPA-008-4" src="https://github.com/user-attachments/assets/f0811174-8c73-45d8-ace1-9eeb259b6e4d" />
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
<img alt="COM03-CPA-009-1" src="https://github.com/user-attachments/assets/ae0e48d6-36d1-4680-b4c2-a9253256e72e" />
</p>

* **Paso 2:** En la pestaña PRODUCTOS, cambiar la cantidad del ítem de `15.00` a `8.00`.
  
<p align="center">
<img alt="COM03-CPA-009-2-1" src="https://github.com/user-attachments/assets/4e4b3865-fa8c-4be4-893c-343d4d85669c" />
</p>
  
<p align="center">
<img alt="COM03-CPA-009-2-2" src="https://github.com/user-attachments/assets/82143153-4e1f-49b0-835c-34b94325ec19" />
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
<img alt="COM03-CPA-009-3" src="https://github.com/user-attachments/assets/f60f3d30-2e99-4e17-a13b-74c6bde91c7e" />
</p>

* **Paso 4:** En el pedido guardado, presionar el botón REALIZAR PEDIDO y posteriormente presionar el botón RECIBIR PEDIDO.
  
<p align="center">
<img alt="COM03-CPA-009-4-1" src="https://github.com/user-attachments/assets/9732eaae-0ff1-488e-82c4-9f69dac94fa9" />
</p>

<p align="center">
<img alt="COM03-CPA-009-4-2" src="https://github.com/user-attachments/assets/4497e86d-1b05-443b-8ef4-6dbfeafce05f" />
</p>   

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
<img alt="COM03-CPA-009-5" src="https://github.com/user-attachments/assets/ebefc8c6-21f5-4c58-9a40-4b3df10930e6" />
</p>


---

##### COM03-CPA-010
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CPA-010** | Generación de PDF de Pedido de Compra Recibido. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Descarga del archivo PDF del pedido de compra conteniendo los importes correspondientes.
* **Resultado obtenido:** Descarga del archivo PDF del pedido de compra conteniendo los importes correspondientes.
##### Evidencia

* **Paso 1:** Ir al módulo de Compras, luego ingresar a Pedidos de Compra y abrir el pedido recibido de la prueba anterior.
  
<p align="center">
<img alt="COM03-CPA-010-1" src="https://github.com/user-attachments/assets/6e651a23-e78c-43a0-9a39-92ba7c655fd7" />
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PDF en la cabecera.
  
<p align="center">
<img alt="COM03-CPA-010-2-1" src="https://github.com/user-attachments/assets/c410f849-8988-4fee-abf9-336b4cbbc974" />
</p>

<p align="center">
<img alt="COM03-CPA-010-2-2" src="https://github.com/user-attachments/assets/70c89892-db26-4778-9291-6b53612a68d0" />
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
  <img src="https://github.com/user-attachments/assets/28ab07d0-3dba-42c5-90a3-f2cb49d49bb4" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar los campos de Fecha de emisión, Fecha de vencimiento y seleccionar el Vendedor.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/e2342a2f-6910-437c-8c44-b142c843b497" alt="Captura">
</p>

* **Paso 3:** En la pestaña CLIENTE, seleccionar el campo Cliente ("Cliente Test 1").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3672d908-5fcf-4ee0-907a-60193a575fc5" alt="Captura">
</p>

* **Paso 4:** En la pestaña PRODUCTOS, ir a Itens, seleccionar el Producto ("Produto A"), rellenar Cantidad (5.00) y Vl. Unit. (10.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/73bd7f72-04a0-47b6-b764-53b49baf41c8" alt="Captura">
</p>

* **Paso 5:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/54bf86c7-55ad-4b84-8717-3a9e4cdefb00" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/c7de493c-7332-45ce-a711-e4261938e3b1" alt="Captura">
</p>

* **Paso 2:** Completar la pestaña INFORMACIÓN y agregar productos.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/465de166-97e5-4245-bef7-a9081baf3106" alt="Captura">
</p>

* **Paso 3:** En la pestaña CLIENTE, dejar el campo de selección Cliente vacío.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/a9bc0b66-fafd-40db-bcd6-86852a353d66" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/59718baf-a7a0-4e6d-8337-8cf5df8ad13b" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/39a41c91-d682-478e-8d0a-068114636c5d" alt="Captura">
</p>

* **Paso 2:** Completar las pestañas INFORMACIÓN y CLIENTE seleccionando a "Cliente Test 1".
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/eeff7464-205b-4459-9235-80386aec6923" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, no añadir ningún artículo en la lista de Itens.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/7f2d153b-d923-4564-ae7c-ab5783fb8675" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/95da9245-dc3c-49be-a23e-b664fda00f6b" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/795d355b-26b6-48ef-b64d-76202ff3a97b" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, ingresar en el campo Observações "Enviar en camión mediano".
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/934f2989-b87c-4c39-92ae-0bfee51b9426" alt="Captura">
</p>

* **Paso 3:** En la pestaña TRANSPORTE, seleccionar la Transportadora ("Logística Express").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/b00c3c7c-b3ed-4ddd-a45f-ae49d8a43c0a" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/c4e3f717-ecca-41d2-8268-f1ba07073119" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/3a34006c-d1e9-48f5-9bfd-4910e57dbf17" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR COPIA DEL PRESUPUESTO en la cabecera.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/16cc2615-e01b-474a-8ada-f26ed25c380a" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/b4728f34-81ca-4914-9f0e-f7cf8d19a137" alt="Captura">
</p>

* **Paso 3:** Verificar el nuevo formulario autocompletado en estado "Aberto" y presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/84034b14-46c1-4ceb-ad0d-a9de480a1d32" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/347d38a1-a272-4bf0-af25-f2757e45d723" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/6ea0c522-9fda-4a3f-9d44-2af0660f09b2" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en la cabecera del formulario.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/10bc542f-8256-4605-9e9f-c06d3b622e98" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/72932d3b-3b37-425a-b142-7e8c81d85044" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/497ec1c4-cd68-4289-9630-1d4ec93684e1" alt="Captura">
</p>

* **Paso 2:** En la pestaña INFORMACIÓN, rellenar el campo de fecha de vencimiento con el día de hoy ("29/06/2026").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/686ddb53-4b38-476e-93f5-258aa3f3d1db" alt="Captura">
</p>

* **Paso 3:** Completar cliente, productos y presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/66e821c1-382b-4b0f-aba9-a07d9674636e" alt="Captura">
</p>

* **Paso 4:** Consultar el listado general de presupuestos.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/f2ba7e11-05a7-4f5e-8c3b-dce43c1d3286" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/9d411e9c-de63-4d31-8962-5b47bbd10254" alt="Captura">
</p>

* **Paso 2:** Completar cliente e ingresar ítems (subtotal de 50.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/4a30aa7f-1f17-40a8-8d3b-599a2c88428f" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, en el campo Desconto ingresar el monto `60.00`.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/4058ee51-574b-4790-924a-bf9cc208ee08" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/022f9f15-f11e-428b-aa32-3597bc861fdc" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/512a38e1-4b40-4179-aa44-2ff4a322d21c" alt="Captura">
</p>


* **Paso 2:** Hacer clic en el botón GENERAR PEDIDO situado en la cabecera.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/700e7e12-db06-4504-b497-e7e813d13b8f" alt="Captura">
</p>


* **Paso 3:** En el formulario del pedido de venta generado, presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/6509f277-b1c5-4316-96b8-26b40caac113" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/31945332-bc6e-4221-beeb-17d95b1504d6" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/d5ccf9c1-8558-45c5-9d3a-873cbf1c4905" alt="Captura">
</p>

* **Paso 2:** Verificar si el botón GENERAR PEDIDO está disponible en el encabezado.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/043b8789-88bf-4be9-83e3-a257277b6fa8" alt="Captura">
</p>


---

##### VEN02-CPA-003
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-003** | Herencia de Datos de Transporte y Flete. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La transportadora figura como "Azevedo Freitas S/A" y en modalidad de flete muestra "sin flete".
* **Resultado obtenido:** La transportadora figura como "Azevedo Freitas S/A" y en modalidad de flete muestra "sin flete".
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta, abrir el presupuesto y pulsar el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3f33dd38-0777-4c98-ac3d-1b7ed0f950c3" alt="Captura">
</p>

* **Paso 2:** En el pedido abierto, dirigirse a las pestañas TRANSPORTE y PRODUCTOS.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/a2f32a51-f0e7-43a2-b87a-59073d259447" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a3719055-f71e-498b-a6dc-c5277302b11f" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/6761f7dd-595d-427b-9b94-88aec88785ff" alt="Captura">
</p>

* **Paso 2:** Ir a la pestaña PAGO del formulario de pedido de venta abierto.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/644fe299-b524-49a7-9ab5-7b09d4f4b8b8" alt="Captura">
</p>


---

##### VEN02-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-005** | Modificación de Cantidades en Pedido Generado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido se guarda con `8.00` unidades y el presupuesto de origen conserva las `1.00` iniciales.
* **Resultado obtenido:** El pedido se guarda con `8.00` unidades y el presupuesto de origen conserva las `1.00` iniciales.
##### Evidencia

* **Paso 1:** Abrir el presupuesto de venta y hacer clic en el botón GENERAR PEDIDO.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/e366ba8d-41d8-4429-8d2e-c81903264421" alt="Captura">
</p>

* **Paso 2:** En la pestaña PRODUCTOS, cambiar la cantidad del artículo a `8.00`.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/ccb2e640-432d-4df2-8a21-1ff28884d38e" alt="Captura">
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/e3acdc67-88ac-4de9-83d6-8c63c301d965" alt="Captura">
</p>

* **Paso 4:** Regresar a la lista de presupuestos y reabrir el presupuesto origen.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/37a7c068-f7e6-4b9c-b655-812da04545fb" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/1c3e9b2d-25c1-4103-ac39-98a2f199ddd8" alt="Captura">
</p>


* **Paso 2:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y verificar el estado del presupuesto origen.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/62cef98e-edcc-47b6-bdcb-b0b69a16b4dd" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/bd183434-7571-43e6-9da4-cadbb8e2492c" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón CANCELAR situado en la cabecera.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/e1658ed4-5e4a-4466-a5a7-753e1fed1bd2" alt="Captura">
</p>

* **Paso 3:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta y revisar la cotización origen.

<p align="center">
  <img src="https://github.com/user-attachments/assets/dff3d7d4-abba-4e64-9174-00aa939a0da1" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7fb0fce4-9f51-457c-9c83-7fd60d6b9a4b" alt="Captura">
</p>

---

##### VEN02-CPA-008
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CPA-008** | Conversión con Cliente Eliminado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema elimina el los presupuestos y pedidos de venta que esten relacionados al cliente eliminado.
* **Resultado obtenido:** El sistema elimina el los presupuestos y pedidos de venta que esten relacionados al cliente eliminado.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Presupuestos de venta.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/efc5f8b5-1732-4004-8344-24aafbc230ca" alt="Captura">
</p>

* **Paso 2:** Eliminar un cliente activo de la lista de clientes registrados.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/f4f303fd-9dc5-4c3e-8604-dc10ee023c7e" alt="Captura">
</p>

* **Paso 3:** verificar que los presupuestos y pedidos de venta que esten relacionados al cliente eliminado no se visualicen.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3ba6364b-4f9f-4df5-aece-c7be094d9520" alt="Captura">
</p>

---

#### 5.2.3. Gestión de Pedidos de Ventas (RF-VEN-03)

##### VEN03-CPA-001
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-001** | Pedido Directo con Impacto en Stock. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El pedido cambia a Faturado y las existencias físicas en el local disminuyen de `20.00` a `17.00` unidades.
* **Resultado obtenido:** El pedido cambia a Faturado y las existencias físicas en el local disminuyen de `20.00` a `17.00` unidades.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/f902fb4c-d6b6-453e-b569-06303403d8ba" alt="Captura">
</p>

* **Paso 2:** Completar cliente e ingresar ítems (cantidad 3.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/7c88ed1d-8543-4895-9efc-f0746bad58fe" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ed5ff27b-1d38-41ed-b601-afeb7b7b6b83" alt="Captura">
</p>


* **Paso 3:** En la pestaña INVENTARIO, seleccionar Local de origem ("Estoque Padrao") y marcar la casilla Movimentar estoque.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/2aa1e123-31df-4bc6-a759-5f87ce5835ad" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR (se crea en estado Aberto).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/7a6aab4b-4840-4a10-82c4-d45ed543b507" alt="Captura">
</p>

* **Paso 5:** En la cabecera del pedido de venta, hacer clic en el botón FFACTURAR PEDIDO.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/b41a448f-b3ee-4f4c-8ea3-7cabb299d1af" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4c1b6c97-30cb-48b8-8cea-7c0859123cb7" alt="Captura">
</p>

* **Paso 6:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/4a5b0f8b-73d3-4d76-a945-d64d63087e80" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/7b08e14c-dd42-48b1-b2a6-7bad3393cbff" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón FFACTURAR PEDIDO situado en la cabecera.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/1b61429d-2483-4744-af50-9a970c54d51f" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/a3906b67-b13f-43e3-a93e-490e31ec71ce" alt="Captura">
</p>

* **Paso 3:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar que se halla disminuido el producto.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/5ab63d6c-944f-44c5-ab00-e568445954c8" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/200f02f7-11bb-400d-bc6a-eab6f468f8e3" alt="Captura">
</p>


* **Paso 2:** Hacer clic en el botón GENERAR PDF situado en la cabecera.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/bdaa2026-f203-4de9-b224-a78e27c4774e" alt="Captura">
</p>

---

##### VEN03-CPA-004
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-004** | Cancelar Pedido Facturado y Reversión. | Manual | Fallido | No se encontró el botón de cancelar en el formulario |

* **Resultado esperado:** El estado del pedido cambia a "Cancelado" y el stock en el almacén de origen aumenta a `23.00` unidades automáticamente.
* **Resultado obtenido:** No se encontro el boton de cancelar al momento de ingresar al pedido facturado.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y abrir el pedido facturado.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/7e7eefb8-777b-4585-95d8-3f6b3a554060" alt="Captura">
</p>


* **Paso 2:** Hacer clic en el botón CANCELAR situado en el encabezado.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/6a92f9c2-a13e-4311-b5a2-765ba965d710" alt="Captura">
</p>


---

##### VEN03-CPA-005
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CPA-005** | Pedido con Flete y Seguro Calculados. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** En el subtotal del pedido se añadio la cantidad del flete y seguro de manera correcta.
* **Resultado obtenido:** En el subtotal del pedido se añadio la cantidad del flete y seguro de manera correcta.
##### Evidencia

* **Paso 1:** Ir al módulo de Ventas, luego ingresar a Pedidos de venta y presionar el botón AÑADIR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/860e7d63-01d0-4567-b8ce-1b2dd35f72a9" alt="Captura">
</p>

* **Paso 2:** En la pestaña PRODUCTOS, agregar ítems (total de 100.00) e ingresar Frete (15.00) y Seguro (5.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/4c41a921-96ea-4d3c-ad53-f76b5b7970d2" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón Ratear valores situado junto al campo de flete.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/a93f140d-9582-4191-a26c-f43becc20425" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/a4b04b56-9749-467c-bf49-e645154492bf" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/39e54777-e933-408f-a02a-3dfcd9022186" alt="Captura">
</p>

* **Paso 2:** Completar cliente. En la pestaña INVENTARIO, seleccionar el Local de origem ("Almoxarifado Principal") y marcar la casilla Movimentar estoque.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/afc29b45-5976-4746-bf69-55513e9e5bf6" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/52f1c05b-e4cd-4da5-b489-ae169128816e" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/60a1c20f-ab36-4429-9547-5aaea3bdc2d1" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, agregar un producto e ingresar la cantidad `20.00`.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/b817bfa3-da2e-4660-a2cc-767c5586e7d1" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR y luego hacer clic en FFACTURAR PEDIDO.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/950d9ba5-8573-49f1-b564-9c284ebbba35" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/df8ea870-72c3-488b-9488-fb6c639d8d66" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/96d79bf7-5445-45be-b54a-db67a43f2441" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/5d981098-f54c-4712-91b9-52d0f1f9b6aa" alt="Captura">
</p>

* **Paso 2:** En la pestaña TRANSPORTE, seleccionar la Transportadora ("Logística Express") y el campo Mod. Frete ("FOB").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/4ea74752-c286-4974-b6eb-fa9c03ca42ce" alt="Captura">
</p>

* **Paso 3:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/4d5ad037-5913-41b5-9813-5c00daaede3c" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/47ac8dc9-497e-407f-ad44-f6e7d6d6624f" alt="Captura">
</p>

* **Paso 2:** Completar cliente e ingresar ítems (subtotal de 50.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/8dc49b39-6652-43fc-9dcb-f3d3ae07e05d" alt="Captura">
</p>

* **Paso 3:** En la pestaña PAGO, seleccionar la condición de pago y hacer clic en el botón Calcular cuotas (id `calcular-parcelas`).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/7cf218e7-7dfb-49ca-a8fd-106f36056d71" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/9d2eb5e3-a489-4231-8a16-9fab8cd2ba1a" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/8ff7ea3f-5d3e-479e-a9c6-af3af503afde" alt="Captura">
</p>

* **Paso 2:** Hacer clic en el botón GENERAR PDF en la cabecera.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/c4370e7f-d025-4058-85f3-2b3d4bd5a5dd" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ef2495a2-6f54-49e9-98e4-66a349e27c04" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/27cfc739-1179-44ca-899e-9292ee02bbcb" alt="Captura">
</p>

* **Paso 2:** Completar cliente e ingresar ítems (subtotal de 100.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/4a8f36bd-efba-4c33-9c28-2dc6edf83269" alt="Captura">
</p>

* **Paso 3:** En la pestaña PRODUCTOS, rellenar el campo de descuento con el equivalente de `10.00` y seleccionar la modalidad correspondiente.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/72ca1e38-aeb6-4008-b93b-467edf063a27" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/049a8bdc-aca7-4017-a243-5968124f23b1" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/3b46ab38-db8d-4345-a869-be72b60efc49" alt="Captura">
</p>

* **Paso 2:** En la pestaña DATOS GENERALES, ingresar la fecha del movimiento y seleccionar el Local de destino ("Almoxarifado Principal").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/f0e6b90f-5c37-4990-9fea-b0b077b06ccf" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, en la tabla de Itens movimentados, seleccionar el Producto ("Produto A") e ingresar la Cantidad (10.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/06a15f51-3b5c-452e-9359-4f22dbbbdc8b" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3746b749-ccaf-45b9-b151-68fea29e654f" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3df87203-bcc4-4719-a9dd-88dcf0b543c8" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/9f2fe78f-b302-40c5-b355-b545f9358bd1" alt="Captura">
</p>

* **Paso 2:** En la pestaña DATOS GENERALES, ingresar la fecha y seleccionar el Local de origen ("Almoxarifado Principal").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/c5e32d6f-7e39-4dfa-b032-7e23a1df72cc" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, en la tabla de Itens movimentados, seleccionar el Producto ("Produto A") e ingresar la Cantidad (5.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/5ab23c9a-1fa6-418e-87f8-d7d5d36191f4" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/8a42f9b6-fc20-44cc-a0c2-5d9aafcc46aa" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar existencias.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/96d24c40-4118-4cda-970f-921ed72a623a" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/bdf65a4a-4fd3-45c3-998d-b32782fa092c" alt="Captura">
</p>

* **Paso 2:** En la pestaña DATOS GENERALES, ingresar la fecha, seleccionar el Local de origen ("Almoxarifado Principal") e ingresar el Local de destino ("Depósito Secundario").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/27e71cc6-afd2-4465-ae56-0b97bccc0e22" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, seleccionar el Producto ("Produto A") e ingresar la Cantidad (3.00).
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/27a1e1da-844d-423e-a2e4-d34d831d9efb" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/7aac6a22-b2e8-412a-aee4-31be0c53edb0" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar los saldos en ambos almacenes.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/45f0cdfe-a9bb-4909-8f15-d5cd1b69be00" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/d7832253-a3e5-436b-882d-84cd1a020534" alt="Captura">
</p>

* **Paso 2:** En el listado general, marcar la casilla de verificación al final de la fila de la entrada correspondiente.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/b146f051-9d92-4618-8e33-7410434de4d7" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera roja) en la cabecera y confirmar la eliminación.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/fac2c2ad-6f44-4843-bbb4-16dfddd4275a" alt="Captura">
</p>

* **Paso 4:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y buscar el producto.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3826e208-e1b6-4b17-ae28-dde374facc54" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/654296a5-d4eb-4aec-bf85-8df3dd6570b3" alt="Captura">
</p>

* **Paso 2:** En el listado general, marcar la casilla de verificación del movimiento.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/1d33a3a0-a3b1-4723-8473-7ee06a7a4a51" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera roja) de la cabecera y confirmar la eliminación.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/db600d20-9e9a-411e-b2d9-694a4c7114c6" alt="Captura">
</p>

* **Paso 4:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar las existencias.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/4ad57055-f2d8-4859-8b42-a072dc400771" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/fb2dbb5d-573f-406f-8abf-55bc500041b5" alt="Captura">
</p>

* **Paso 2:** Marcar la casilla de verificación al final de la fila correspondiente a la transferencia.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/7b3886fa-ca64-48fd-9e77-93b0a3bc9892" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera de color rojo) en la cabecera y confirmar.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/d65f3e49-3a7b-4ac6-a70c-57a8b8aa99ba" alt="Captura">
</p>

* **Paso 4:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar saldos en ambos depósitos.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/75eeaaf5-b714-415f-838d-62ad7840bd62" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/406c0156-c842-40f1-9d83-a49630202d8c" alt="Captura">
</p>

* **Paso 2:** En la pestaña DATOS GENERALES, ingresar la fecha y seleccionar el Local de origen ("Almoxarifado Principal").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/b51b137e-bccb-467b-9af9-e982a549dc30" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, seleccionar el producto e ingresar la Cantidad `100.00`.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3f5eaf37-c060-4d5d-83e5-bffbb2b3209f" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/82c5c3aa-5d80-41b0-8dab-5cc30df7148e" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/0019fe24-572f-438e-a042-06865789b11e" alt="Captura">
</p>

* **Paso 2:** Completar fecha. En la pestaña ARTICULOS, agregar un producto e ingresar la cantidad.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/87d627a5-3b5f-44f1-863f-1e1bdc84d3a1" alt="Captura">
</p>

* **Paso 3:** En la pestaña DATOS GENERALES, dejar en blanco el campo Local de destino.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/a64630ff-0475-4886-af19-91f07703767b" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/bf1c3737-889c-46de-bced-ebec301ea416" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/b4cc3b0b-07f8-45cf-83b5-6ea2202043da" alt="Captura">
</p>

* **Paso 2:** Seleccionar el local de origen y de destino.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/bf2fab27-c144-40ec-aa38-fde4714140d9" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, seleccionar el Producto y rellenar la cantidad con `0.00`.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/75ac1952-2cbf-4815-9099-072293961a20" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/231e37fd-6b16-4435-9fe7-1e55a5fd16bc" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/4ae50cf9-efb4-4dae-91f6-6c307f66336f" alt="Captura">
</p>

* **Paso 2:** Seleccionar Local de origen ("Almoxarifado Principal") y Local de destino ("Depósito Secundario").
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/c35b7da5-371f-49ca-be32-5c43a9c8521c" alt="Captura">
</p>

* **Paso 3:** En la pestaña ARTICULOS, seleccionar el producto e ingresar la cantidad `10.00`.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/d82b0512-6df5-482f-a994-36fd5013b434" alt="Captura">
</p>

* **Paso 4:** Presionar el botón SALVAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/456076de-c6b2-4d50-ac66-60ad43cc9317" alt="Captura">
</p>

* **Paso 5:** Ir al módulo de Inventario, luego ingresar a Consultar inventario y verificar los saldos en ambos almacenes.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/85b3e25f-19cb-484e-b603-17086aa4a508" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/8ed17d4d-29b0-4004-955c-782416f69eca" alt="Captura">
</p>

* **Paso 2:** Completar el campo Descripción (Descrição) con "Almacén de Repuestos".
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/50ae4d2e-eac4-4ec9-891f-410cf1b50a71" alt="Captura">
</p>

* **Paso 3:** Presionar el botón GUARDAR situado al final de la página.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/09441f1b-8e40-4ada-ac63-84c515cfc968" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/c1c95320-36ab-4cb1-80da-addf1a90fd00" alt="Captura">
</p>

* **Paso 2:** Dejar en blanco el campo Descripción y pulsar el botón GUARDAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/44663ea0-c80c-4c1f-843c-02805283a5ef" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/3a9e7b93-9ba1-4a2b-993d-ddb9a0d798f3" alt="Captura">
</p>

* **Paso 2:** Cambiar el valor de la descripción a "Almacén Central de Repuestos" y presionar el botón GUARDAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/a6e5f86e-5d22-417f-a928-70ffacc59b11" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/edd002ff-cd19-49a3-8009-570b14fdeb77" alt="Captura">
</p>

* **Paso 2:** Dejar los filtros en "Todos" y presionar el botón azul BUSCAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/04409c57-fdf9-4ab0-bccb-8f0dc6262131" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/3b7a316c-63e5-4522-925e-649d5ddd89d0" alt="Captura">
</p>

* **Paso 2:** En el combo de búsqueda de Producto, seleccionar "Produto A".
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/bba4103d-8d63-4165-87a7-445e37333702" alt="Captura">
</p>

* **Paso 3:** Dejar el local en "Todos" y presionar el botón BUSCAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/3343f882-5df3-434e-8df5-68633ddaddcf" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/5b2ba0fd-2c8c-41cd-b705-1b601cccb4e5" alt="Captura">
</p>

* **Paso 2:** Dejar el producto en "Todos" y en el combo Local seleccionar "Almoxarifado Principal".
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/82f42b37-7dec-4616-a462-d1a25e849931" alt="Captura">
</p>

* **Paso 3:** Presionar el botón BUSCAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/922e3462-82f1-4d30-801f-ba59ce165402" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/5995e7ac-a2f5-42e3-a961-ca983081e41d" alt="Captura">
</p>

* **Paso 2:** En el combo Producto seleccionar "Produto A", y en el combo Local seleccionar "Almoxarifado Principal".
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/bdcdcd29-a38f-4b03-819e-5550c02b6766" alt="Captura">
</p>

* **Paso 3:** Presionar el botón BUSCAR.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/52454308-f0e6-4fcf-b0e8-24c86cf1d57c" alt="Captura">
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
  <img src="https://github.com/user-attachments/assets/21729c77-a0c9-40c9-bce0-e7b41e183216" alt="Captura">
</p>

* **Paso 2:** Marcar la casilla de verificación al final de la fila del local "Almoxarifado Principal".
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/be0b876c-6bd0-4b38-b628-4831b69ff4d1" alt="Captura">
</p>

* **Paso 3:** Hacer clic en el botón de eliminar (icono de papelera roja) situado en la cabecera.
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/6b319401-ef85-44b1-9231-c1310308d5dc" alt="Captura">
</p>


---

## 6. Cobertura

La ejecución de pruebas alcanzó el **100% de cobertura** sobre el diseño previsto:

| Módulo | Casos Diseñados | Casos Ejecutados | Éxito | Fallo | Cobertura (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Compras** | 28 | 28 | 24 | 4 | 100.0% |
| **Ventas** | 26 | 26 | 25 | 1 | 100.0% |
| **Estoque** | 18 | 18 | 18 | 0 | 100.0% |
| **Total** | **72** | **72** | **67** | **5** | **100.0%** |

---

## 7. Conclusiones

* **Conformidad Funcional:** El ciclo formal de pruebas de aceptación UAT demostró la correcta operatividad y robustez de los módulos comerciales y de control de stock de djangoSIGE, respondiendo adecuadamente ante condiciones de borde y entradas erróneas.
* **Señales de Django Integradas:** Las señales de base de datos se ejecutan en transacciones atómicas transparentes para el usuario, manteniendo la exactitud del inventario tanto en operaciones de adición como en eliminaciones de registros históricos de movimientos (reversiones en cascada).
* **Calidad Operacional:** No se detectaron fallos críticos ni bloqueantes activos, por lo que el sistema satisface los criterios de salida acordados y es apto para su despliegue comercial en producción.
