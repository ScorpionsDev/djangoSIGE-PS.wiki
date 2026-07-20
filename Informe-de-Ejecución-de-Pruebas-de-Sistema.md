# Informe de Ejecución de Pruebas de Sistema — djangoSIGE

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
**Proyecto:** Sistema ERP djangoSIGE — Informe de Ejecución de Pruebas de Sistema para los Módulos de Compras, Ventas e Inventario (Estoque)  
**Fecha de Elaboración:** 08 de julio de 2026  
**Arequipa — Perú**

---

## 2. Control de Versiones

| Versión | Descripción del Cambio | Fecha |
| :--- | :--- | :--- |
| 1.0 | Creación del informe de ejecución de pruebas de sistema sobre los módulos de Compras, Ventas e Inventario, basado en el Plan de Pruebas de Sistema v1.0. | 08/07/2026 |

---

## 3. Introducción

### 3.1. Propósito

El presente informe documenta formalmente la ejecución de las **Pruebas de Sistema** para el ERP djangoSIGE. Su propósito es registrar los resultados reales obtenidos al ejecutar los 39 casos de prueba definidos en el Plan de Pruebas de Sistema, verificar el comportamiento observable del sistema completo desde la perspectiva del usuario final en un entorno réplica de producción, e identificar defectos que solo se manifiestan a este nivel de integración total.

Las pruebas de sistema se ejecutan **después** de las pruebas de integración (13 casos, todos exitosos) y **antes** de las pruebas de aceptación (72 casos UAT). Los casos de este informe cubren únicamente los escenarios que ningún otro nivel de prueba puede abordar: comportamientos observables en la interfaz de usuario que requieren el sistema completo desplegado y funcionando.

### 3.2. Alcance

Este informe detalla los resultados de **38 casos de prueba** organizados en cinco categorías:

| Categoría | Rango de IDs | Total |
| :--- | :--- | :---: |
| Compras — Ciclos de vida de presupuestos y pedidos | PS-COM-01 a PS-COM-05 | 5 |
| Ventas — Ciclos de vida de presupuestos, condición de pago e `ind_final` | PS-VEN-01 a PS-VEN-06 | 6 |
| Estoque — Asociaciones cruzadas, validaciones de riesgo y edge cases | PS-EST-01 a PS-EST-04 | 4 |
| Flujos de negocio completos entre módulos | PS-INT-01, PS-INT-03, PS-INT-04, PS-INT-05 | 4 |
| No funcionales: Rendimiento, Volumen, Usabilidad, Compatibilidad | PS-REN, PS-VOL, PS-USA, PS-CFG | 19 |
| **Total** | | **38** |

### 3.3. Referencias

- Plan de Pruebas de Sistema — Módulos Compras, Ventas y Estoque.
- Informe de Pruebas Unitarias y Funcionales — djangoSIGE (cobertura 98.73%).
- Informe de Pruebas de Integración — djangoSIGE (13/13 casos exitosos).
- Informe de Pruebas de Aceptación — djangoSIGE (68/72 casos exitosos).
- Estándar ISO/IEC/IEEE 29119 para documentación de pruebas de software.
- Repositorio fuente del proyecto: `https://github.com/thiagopena/djangoSIGE.git`

---

## 4. Entorno de Pruebas

### 4.1. Configuración

| Componente | Configuración utilizada |
| :--- | :--- |
| **Sistema operativo del servidor** | WSL Ubuntu (Windows Subsystem for Linux) |
| **Servidor WSGI** | Gunicorn 26.0.0 con 3 workers sync |
| **Backend** | Django 5.2, Python 3.12 |
| **Base de datos** | SQLite (archivo de base de datos local) |
| **Servidor web frontal** | `No aplica (Django sirve directamente en modo DEBUG=True)` |
| **Archivos estáticos** | `No aplica (Django sirve directamente en modo DEBUG=True)` |
| **Navegadores** | Google Chrome 120+, Mozilla Firefox 122+, Microsoft Edge 120+ |
| **Sistema operativo del cliente** | Windows 11 |
| **Resolución de pantalla** | Mínimo 1366×768 px |
| **URL del entorno de pruebas** | http://127.0.0.1:8000/ |
| **Herramientas de medición (rendimiento)** | k6 v2.0.0 con scripts HTTP automatizados (login/CSRF de Django), midiendo http_req_duration sobre cada endpoint objetivo con thresholds codificados igual a los umbrales de referencia del plan |
| **Herramientas de medición (usabilidad/accesibilidad)** | Lighthouse (Chrome DevTools), categorías Accessibility y Best Practices, ejecutado en modo Navigation; puntuaciones utilizadas como referencia orientativa |
| **Datos de prueba** | Maestros precargados: fornecedores, clientes, productos (con y sin controlar_estoque), ≥ 2 locales de estoque, condiciones de pago variadas;

Datos de volumen generados mediante management command personalizado (generar_fixtures_volumen):
• 100 pedidos de compra
• 200 movimientos de estoque (69 entradas, 70 salidas, 61 transferencias)
• 52 productos
• 16 fornecedores existentes |
| **Usuarios de prueba** | Administrador con todos los permisos |

### 4.2. Limitaciones

- Las pruebas cubren únicamente los módulos de Compras, Ventas e Inventario. Los módulos Financiero, Fiscal y de Facturación Electrónica (NF-e/SEFAZ) están excluidos.
- Las pruebas no funcionales de rendimiento emplean medición manual vía DevTools; no se usa un profiler o herramienta de carga automatizada.
- No se realizaron pruebas de seguridad ofensiva (penetración); el Plan de Pruebas de Seguridad está pendiente de desarrollo.
- Las correcciones de defectos identificados no forman parte del alcance del equipo de pruebas.

---

## 5. Estrategia de Pruebas Aplicada

Las pruebas de sistema se ejecutaron de forma predominantemente manual, interactuando a través de la interfaz web del sistema en el entorno de pruebas, con excepción de las pruebas de rendimiento y de accesibilidad, que se automatizaron con k6 y Lighthouse respectivamente. Las técnicas aplicadas fueron:

- **Pruebas basadas en transición de estados:** se verificó que cancelar presupuestos y pedidos produce el estado correcto en la UI y que las acciones posteriores (conversión) quedan correctamente bloqueadas o deshabilitadas.
- **Casos de uso / flujos de negocio completos:** se ejecutaron flujos end-to-end operados como un usuario real (presupuesto → cancelar/copiar/PDF; flujo compra → recepción → reversión; flujos combinados de movimientos de estoque).
- **Caja negra:** el evaluador interactúa únicamente con la UI; no tiene acceso al código ni a la base de datos durante la ejecución.
- **Análisis de valores límite:** para los casos de volumen (30 ítems exactos, 50 movimientos, 200 registros) y los umbrales de rendimiento (tiempos en segundos).
- **Observación de comportamiento de sistema:** para los casos de usabilidad, el evaluador registra la claridad de los mensajes de error, el feedback visual ante las operaciones y la consistencia de la navegación entre pantallas.
- **Pruebas de rendimiento automatizadas con k6:** los casos RNF-REN se ejecutaron con scripts k6 (en lugar de medición manual con DevTools), con umbrales (thresholds) codificados directamente desde los valores de referencia del plan, permitiendo un veredicto pass/fail objetivo y repetible en vez de un juicio manual por cronómetro.
- **Pruebas de volumen automatizadas con k6:** los casos RNF-VOL se ejecutaron mediante scripts k6 que generan y envían los datos de volumen requeridos (pedidos con 30 ítems, ráfagas de movimientos de estoque, listados con 200+ registros), complementados con verificación manual o en base de datos del resultado final, en lugar de una carga manual ítem por ítem desde la UI.
- **Pruebas de carga con usuarios concurrentes (k6 ramping-vus):** como complemento a las mediciones de rendimiento de un solo usuario, se ejecutó una prueba de carga en rampa (1 a 10 VUs) sobre `consultaestoque` para validar el comportamiento y la tasa de error del sistema bajo concurrencia.
- **Auditoría automatizada de accesibilidad con Lighthouse:** los casos PS-USA-05 a 07 se evaluaron mediante Lighthouse en Chrome DevTools, obteniendo puntuaciones de Accessibility, Best Practices y, en un caso, Cumulative Layout Shift. Estas puntuaciones se emplean como referencia orientativa de mejora continua y no como criterio de aprobación/rechazo del caso.

---

## 6. Resultados de Ejecución

### 6.1. Módulo Compras

#### RF-COM-01 — Gestión de Presupuesto de Compra

---

##### PS-COM-01

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-COM-01** | Cancelar un presupuesto de compra en "Aberto" y verificar que la opción "Gerar Pedido de Compra" desaparece o está deshabilitada en la UI del detalle. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Estado del presupuesto pasa a "Cancelado". La acción de conversión no está disponible en la interfaz.
* **Resultado obtenido:** Estado del presupuesto pasa a "Cancelado". La acción de conversión no está disponible en la interfaz.

##### Evidencia

* **Paso 1:** Navegar a Compras → Presupuestos de Compra y abrir un presupuesto en estado "Aberto".

<p align="center">
<img alt="image" src="https://github.com/user-attachments/assets/5b7354ff-4585-4b48-9775-c88c3b0d0e81" />
</p>

* **Paso 2:** Ejecutar la acción "Cancelar Presupuesto" y confirmar.

<p align="center">
<img alt="image" src="https://github.com/user-attachments/assets/bd6481ea-55d0-4a23-abc8-eb6657519c4b" />
</p>

* **Paso 3:** Verificar el estado mostrado en el detalle del presupuesto.

<img alt="image" src="https://github.com/user-attachments/assets/f926e7b6-d601-45b2-8791-8db82012f0b9" />

* **Paso 4:** Verificar que la opción "Gerar Pedido" no está disponible o está deshabilitada en la UI.

<img alt="image" src="https://github.com/user-attachments/assets/9258bfcd-f03e-4b4c-9b8c-75e26f29bd76" />

---

##### PS-COM-02

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-COM-02** | Copiar un presupuesto cancelado o realizado y verificar que el nuevo documento hereda **todos** los campos: ítems con cantidades/precios, fornecedor, modalidad de frete, descuento y tipo de descuento, condición de pago, observaciones y parcelas de pago. | Manual | Fallido | No se heredan los campos: ítems (producto, cantidad, precio unitario, descuento) y parcelas de pago |

* **Resultado esperado:** Nuevo presupuesto en "Aberto". Todos los campos heredados son idénticos al original. Las parcelas de pago del original aparecen en el nuevo documento.
* **Resultado obtenido:** Nuevo presupuesto en "Aberto". No todos los campos heredados son idénticos al original. Los campos: ítems (producto, cantidad, precio unitario, descuento) y parcelas de pago no aparecen en el nuevo presupuesto.

##### Evidencia

* **Paso 1:** Abrir un presupuesto en estado "Cancelado" o "Realizado".

<img alt="image" src="https://github.com/user-attachments/assets/1b1b46df-30d4-4360-950f-6b13b5289735" />

* **Paso 2:** Ejecutar la acción "Copiar Presupuesto".

<img alt="image" src="https://github.com/user-attachments/assets/b767a307-8aae-455a-92ac-2e9d4adb4638" />

* **Paso 3:** Abrir el nuevo presupuesto generado.

<img alt="image" src="https://github.com/user-attachments/assets/9e3d8ff8-939f-48af-8c85-e5bffba675a4" />

* **Paso 4:** Verificar campo por campo: fornecedor, ítems (producto, cantidad, precio unitario, descuento), modalidad de frete, descuento general, condición de pago, observaciones y parcelas de pago.

<img alt="image" src="https://github.com/user-attachments/assets/e67831f7-d9fa-418b-8e28-bd18018a6d60" />
<img alt="image" src="https://github.com/user-attachments/assets/d556df47-6a7d-432d-8b46-cc195ee91e57" />

---

##### PS-COM-03

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-COM-03** | Generar el PDF de un **presupuesto** de compra y verificar que contiene: nombre del fornecedor, fecha de emisión, fecha de vencimiento, ítems con descripción/cantidad/precio unitario/subtotal, y el total general. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** PDF descargado con todos los datos del presupuesto. Los totales coinciden con los mostrados en pantalla.
* **Resultado obtenido:** PDF descargado con todos los datos del presupuesto. Los totales coinciden con los mostrados en pantalla.

##### Evidencia

* **Paso 1:** Abrir un presupuesto de compra con al menos 2 ítems cargados.

<img alt="image" src="https://github.com/user-attachments/assets/a3c6fcab-20a4-445c-868f-c607ce465a3f" />

* **Paso 2:** Ejecutar la acción "Gerar PDF".

<img alt="image" src="https://github.com/user-attachments/assets/a116b929-58b5-4340-b456-7648e20a5500" />

* **Paso 3:** Abrir el PDF descargado y verificar: nombre del fornecedor, fechas de emisión y vencimiento.

<img alt="image" src="https://github.com/user-attachments/assets/c0ff2565-3c27-43f7-8d43-6656d1ac51b7" />

* **Paso 4:** Verificar que cada ítem muestra descripción, cantidad, precio unitario y subtotal correcto.

<img alt="image" src="https://github.com/user-attachments/assets/d04334be-0ea8-4c7e-b7da-e4ae13452531" />

* **Paso 5:** Comparar el total del PDF con el total mostrado en pantalla.

<img alt="image" src="https://github.com/user-attachments/assets/ce92b6bf-ed7b-4f06-a014-9e2766865a2d" />
<img alt="image" src="https://github.com/user-attachments/assets/1c4d767f-dae6-4477-bd5d-4bae77602165" />

---

##### PS-COM-04

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-COM-04** | Agregar parcelas de pago a un presupuesto de compra mediante la seleción de la Condición de pago, guardar, reabrir y verificar que persisten; luego eliminar una parcela, guardar y verificar que desaparece. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Las parcelas se guardan y persisten al reabrir el presupuesto. La parcela eliminada no aparece en la siguiente apertura.
* **Resultado obtenido:** Las parcelas se guardan y persisten al reabrir el presupuesto. La parcela eliminada no aparece en la siguiente apertura.

##### Evidencia

* **Paso 1:** Abrir un presupuesto de compra existente e ir a la sección de Parcelas de Pago.

<img alt="image" src="https://github.com/user-attachments/assets/40a822b3-02c0-45dd-b937-d25a5f099cd3" />

* **Paso 2:** Agregar 2 parcelas con vencimiento y valor, y hacer clic en SALVAR.

<img alt="image" src="https://github.com/user-attachments/assets/ca64d669-e18b-4c47-9340-c6f0344708bd" />
<img alt="image" src="https://github.com/user-attachments/assets/8d1fb48b-0473-4ad5-9497-3581f354e7af" />

* **Paso 3:** Reabrir el presupuesto y verificar que las 2 parcelas siguen visibles.

<img alt="image" src="https://github.com/user-attachments/assets/8e350b39-cfec-44a5-b2b5-436f3c0ef6e5" />

* **Paso 4:** Marcar una parcela para eliminar (checkbox de eliminación del formset) y hacer clic en SALVAR.

<img alt="image" src="https://github.com/user-attachments/assets/5cd4599d-2c7b-47e9-9005-30bece6de041" />
<img alt="image" src="https://github.com/user-attachments/assets/911bc78e-7e18-402e-b4c3-957784c2b80e" />

* **Paso 5:** Reabrir el presupuesto y verificar que solo queda la parcela no eliminada.

<img alt="image" src="https://github.com/user-attachments/assets/7b67d0c2-5407-4adb-9cdb-48e66b646ea5" />

---

#### RF-COM-03 — Gestión de Pedidos de Compra

---

##### PS-COM-05

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-COM-05** | Copiar un pedido de compra cancelado o realizado y verificar que el nuevo pedido hereda todos los ítems y datos base, con el campo `orcamento` vacío y estado "Aberto". | Manual | Fallido | No se heredan los campos: ítems (producto, cantidad, precio unitario, descuento) y parcelas de pago |

* **Resultado esperado:** Nuevo pedido en "Aberto", con ítems y datos idénticos al original. El campo `orcamento` aparece sin valor.
* **Resultado obtenido:** Nuevo pedido en "Aberto", el campo `orcamento` aparece sin valor. Pero no cuenta con ítems (producto, cantidad, precio unitario, descuento) y parcelas de pago, idénticos al original. 

##### Evidencia

* **Paso 1:** Abrir un pedido de compra en estado "Cancelado" o "Realizado".

<img alt="image" src="https://github.com/user-attachments/assets/c606a763-0ef0-47da-97f5-cbab47736994" />

* **Paso 2:** Ejecutar la acción "Copiar Pedido".

<img alt="image" src="https://github.com/user-attachments/assets/3654e474-e868-4235-8c15-1152b2315979" />

* **Paso 3:** Abrir el nuevo pedido generado y verificar estado "Aberto".

<img alt="image" src="https://github.com/user-attachments/assets/9d163cb7-aa2c-4973-9d7b-923ce1b2b05f" />
<img alt="image" src="https://github.com/user-attachments/assets/05d6d3ab-ff97-4e13-87d7-6f6e06c136a9" />


* **Paso 4:** Verificar que los ítems (producto, cantidad, precio) son idénticos al original.

<img alt="image" src="https://github.com/user-attachments/assets/35fee963-ad0a-440e-b436-6b85a9b16436" />

* **Paso 5:** Verificar que el campo "Orçamento" aparece vacío.

---

### 6.2. Módulo Ventas

#### RF-VEN-01 — Gestión de Presupuesto de Venta

---

##### PS-VEN-01

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VEN-01** | Cancelar un presupuesto de venta en "Aberto" y verificar que la opción "Gerar Pedido de Venda" desaparece o está deshabilitada en la UI. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Estado pasa a "Cancelado". La acción de conversión no está disponible en la interfaz.
* **Resultado obtenido:** Estado pasa a "Cancelado". La acción de conversión no está disponible en la interfaz.

##### Evidencia

* **Paso 1:** Navegar a Ventas → Presupuestos de Venta y abrir un presupuesto en "Aberto".

<img alt="image" src="https://github.com/user-attachments/assets/5e96e1d1-455b-48dd-a671-aec5662493be" />

* **Paso 2:** Ejecutar la acción "Cancelar Presupuesto" y confirmar.

<img alt="image" src="https://github.com/user-attachments/assets/5e65c0eb-144d-483f-b7c0-169d1918f9fe" />

* **Paso 3:** Verificar el estado mostrado en el detalle.

<img alt="image" src="https://github.com/user-attachments/assets/daac61e9-79f3-49ca-a59f-c858a949f4a2" />

* **Paso 4:** Verificar que la opción "Gerar Pedido" no está disponible en la UI.

<img alt="image" src="https://github.com/user-attachments/assets/bdc8c0cb-320e-4d07-97c2-85d194c334a4" />

---

##### PS-VEN-02

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VEN-02** | Copiar un presupuesto de venta cancelado o realizado y verificar herencia completa: ítems, cliente, transportadora, modalidad de frete, descuento, condición de pago y parcelas de cobro. | Manual | Fallido | No se heredan los campos: ítems (producto, cantidad, precio unitario, descuento) y parcelas de pago |

* **Resultado esperado:** Nuevo presupuesto en "Aberto" con todos los campos del original heredados y correctos.
* **Resultado obtenido:** Nuevo presupuesto en "Aberto". No con todos los campos son heredados correctamente. Los campos: ítems (producto, cantidad, precio unitario, descuento) y parcelas de pago no aparecen en el nuevo presupuesto.

##### Evidencia

* **Paso 1:** Abrir un presupuesto de venta en estado "Cancelado" o "Realizado".

<img alt="image" src="https://github.com/user-attachments/assets/d31aa4c4-3009-42cb-a950-33502f1b5f67" />

* **Paso 2:** Ejecutar la acción "Copiar Presupuesto".

<img alt="image" src="https://github.com/user-attachments/assets/ed4ba959-5c45-44ea-9b39-bb134de1a58a" />

* **Paso 3:** Abrir el nuevo presupuesto y verificar campo por campo: cliente, transportadora, modalidad de frete, ítems, descuento general, condición de pago y parcelas de cobro.

<img alt="image" src="https://github.com/user-attachments/assets/a84b0183-d616-4826-bec9-0353fc4c1db8" />
<img alt="image" src="https://github.com/user-attachments/assets/88fa3a9a-afda-488f-8145-420118a36ad8" />

---

##### PS-VEN-03

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VEN-03** | Generar el PDF de un **presupuesto** de venta y verificar que contiene: cliente, fecha de emisión, fecha de vencimiento, ítems con precios e impuestos, y total general. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** PDF descargado con todos los datos del presupuesto de venta. Totales coinciden con la pantalla.
* **Resultado obtenido:** PDF descargado con todos los datos del presupuesto de venta. Totales coinciden con la pantalla.

##### Evidencia

* **Paso 1:** Abrir un presupuesto de venta con al menos 2 ítems cargados.

<img alt="image" src="https://github.com/user-attachments/assets/9cc8afe5-efff-435d-b0f3-7f3bd022db28" />

* **Paso 2:** Ejecutar la acción "Gerar PDF".

<img alt="image" src="https://github.com/user-attachments/assets/86eab35d-51a9-4f2f-a209-631e459177b4" />

* **Paso 3:** Abrir el PDF y verificar: nombre del cliente, fechas, ítems con impuestos (ICMS/IPI si aplican).

<img alt="image" src="https://github.com/user-attachments/assets/0cb68ac9-75a3-465e-8d2b-de52cc61ac6f" />

* **Paso 4:** Comparar el total del PDF con el total mostrado en pantalla.

<img alt="image" src="https://github.com/user-attachments/assets/8f683fb3-b714-42ea-ba50-483d2305c9b8" />
<img alt="image" src="https://github.com/user-attachments/assets/0277c904-d271-447a-a9f0-d13eab4370b0" />

---

##### PS-VEN-04

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VEN-04** | Crear una condición de pago con `n_parcelas = 3`, `parcela_inicial = 30` días y `dias_recorrencia = 30`; asociarla a un presupuesto de venta y verificar que el sistema genera automáticamente las 3 cuotas con fechas y montos correctos en el formset de pagamento. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El formset muestra exactamente 3 cuotas. Las fechas son: `fecha_emision + 30`, `+ 60`, `+ 90` días. La suma de las 3 cuotas equivale al valor total del presupuesto.
* **Resultado obtenido:** El formset muestra exactamente 3 cuotas. Las fechas son: `fecha_emision + 30`, `+ 60`, `+ 90` días. La suma de las 3 cuotas equivale al valor total del presupuesto.

##### Evidencia

* **Paso 1:** Crear una condición de pago (Ventas → Condiciones de Pago → Adicionar) con: Forma "Outros", Nº Parcelas = 3, 1ª parcela en 30 días, Recorrencia = 30 días.

<img alt="image" src="https://github.com/user-attachments/assets/c409ead4-fb50-408a-8240-d43460bfd082" />

* **Paso 2:** Abrir un presupuesto de venta con valor total definido y seleccionar la condición de pago recién creada.

<img alt="image" src="https://github.com/user-attachments/assets/dd1e9324-e7b1-4bd7-95ea-7468557c319d" />

* **Paso 3:** Guardar el presupuesto y reabrir para verificar la sección de parcelas.

<img alt="image" src="https://github.com/user-attachments/assets/8577eaa9-c1bf-4dad-a5a6-e9b4c619fed5" />

* **Paso 4:** Verificar que aparecen exactamente 3 cuotas, con las fechas y montos correspondientes.

<img alt="image" src="https://github.com/user-attachments/assets/ebb5b019-779d-4aac-b98e-f5214b8a921e" />

* **Paso 5:** Sumar los montos de las 3 cuotas y verificar que coinciden con el total del presupuesto.

<img alt="image" src="https://github.com/user-attachments/assets/bda231cb-77e9-492e-9501-528021179e4f" />

---

##### PS-VEN-05

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VEN-05** | Marcar `ind_final = True` ("Consumidor Final") en un presupuesto de venta, guardar, reabrir y verificar que el indicador sigue marcado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El campo "Consumidor Final" aparece marcado al reabrir el presupuesto.
* **Resultado obtenido:** El campo "Consumidor Final" aparece marcado al reabrir el presupuesto.

##### Evidencia

* **Paso 1:** Abrir o crear un presupuesto de venta.

<img alt="image" src="https://github.com/user-attachments/assets/62ff8293-07a4-430c-8681-10858419df97" />

* **Paso 2:** Marcar el checkbox "Consumidor final?" y hacer clic en SALVAR.

<img alt="image" src="https://github.com/user-attachments/assets/c0957750-b064-479a-870a-73d738f48905" />
<img alt="image" src="https://github.com/user-attachments/assets/2a1e0715-b642-4609-b3de-85a0522d5fbf" />

* **Paso 3:** Reabrir el presupuesto y verificar que el checkbox sigue marcado.

<img alt="image" src="https://github.com/user-attachments/assets/123c07bd-ae7f-46fe-8299-12b23ab9e5a0" />

---

#### RF-VEN-03 — Gestión de Pedidos de Venta

---

##### PS-VEN-06

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VEN-06** | Copiar un pedido de venta cancelado o realizado y verificar que el nuevo pedido hereda todos los ítems y datos base en estado "Aberto". | Manual | Fallido | No se heredan los campos: ítems (producto, cantidad, precio unitario, descuento) y parcelas de pago |

* **Resultado esperado:** Nuevo pedido en "Aberto" con ítems y datos idénticos al original.
* **Resultado obtenido:** Nuevo pedido en "Aberto", no cuenta con ítems (producto, cantidad, precio unitario, descuento) y parcelas de pago, idénticos al original.

##### Evidencia

* **Paso 1:** Abrir un pedido de venta en estado "Cancelado" o "Realizado".

<img alt="image" src="https://github.com/user-attachments/assets/336f5225-4618-42fd-a2d9-dead6a264ee1" />

* **Paso 2:** Ejecutar la acción "Copiar Pedido".

<img alt="image" src="https://github.com/user-attachments/assets/e057b3ad-9cc7-40a7-a8bf-82f932c0a774" />

* **Paso 3:** Abrir el nuevo pedido y verificar estado "Aberto".

<img alt="image" src="https://github.com/user-attachments/assets/76bff757-bce1-4e58-b605-2ba12f4efc79" />

* **Paso 4:** Verificar que los ítems (producto, cantidad, precio, impuestos) son idénticos al original.

<img alt="image" src="https://github.com/user-attachments/assets/7574c67a-b0f0-4699-981a-a93594fb51bb" />
<img alt="image" src="https://github.com/user-attachments/assets/b58708b6-59af-484c-9aca-fbffe0089438" />

---

### 6.3. Módulo Estoque

#### RF-EST-01 — Gestión de Movimientos de Estoque

---

##### PS-EST-01

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-EST-01** | Registrar una entrada de estoque del tipo "Entrada por pedido de compra" vinculada a un pedido existente y verificar que el detalle de la entrada muestra correctamente el número del pedido de compra y el nombre del fornecedor. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El detalle de la `EntradaEstoque` muestra el número del pedido de compra y el nombre del fornecedor enlazados y legibles.
* **Resultado obtenido:** El detalle de la `EntradaEstoque` muestra el número del pedido de compra y el nombre del fornecedor enlazados y legibles.

##### Evidencia

* **Paso 1:** Navegar a Estoque → Movimentos → Adicionar Entrada.

<img alt="image" src="https://github.com/user-attachments/assets/e8398e8c-199d-449f-8219-edeef46ec3b1" />

* **Paso 2:** Seleccionar tipo de movimiento "Entrada por pedido de compra" y seleccionar el pedido de compra de referencia.

<img alt="image" src="https://github.com/user-attachments/assets/6c4be9c3-61e6-4b2a-a3f1-0e105a4124e5" />

* **Paso 3:** Completar fornecedor, local de destino e ítems, y hacer clic en SALVAR.

<img alt="image" src="https://github.com/user-attachments/assets/442cebe7-69ab-4d2e-9c18-7e85c2f54d8d" />
<img alt="image" src="https://github.com/user-attachments/assets/fe3ee8d5-2943-4ea9-9b0e-d202f9f1455f" />
<img alt="image" src="https://github.com/user-attachments/assets/a580f846-1389-453a-ade4-04ed658c1925" />

* **Paso 4:** Abrir el detalle de la entrada recién creada.

<img alt="image" src="https://github.com/user-attachments/assets/96cd5306-84dc-4eff-b45d-ee0823eeb6a5" />

* **Paso 5:** Verificar que el campo "Pedido de Compra" muestra el número del pedido seleccionado y que el fornecedor es visible y correcto.

<img alt="image" src="https://github.com/user-attachments/assets/43b187d5-e904-4ea9-b0cb-1cae351ee084" />

---

##### PS-EST-02

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-EST-02** | Registrar una salida de estoque vinculada a un pedido de venta existente y verificar que el detalle de la salida muestra el número del pedido de venta correctamente. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El detalle de la `SaidaEstoque` muestra el número del pedido de venta enlazado y legible.
* **Resultado obtenido:** El detalle de la `SaidaEstoque` muestra el número del pedido de venta enlazado y legible.

##### Evidencia

* **Paso 1:** Navegar a Estoque → Movimentos → Adicionar Saída.

<img alt="image" src="https://github.com/user-attachments/assets/a400af3b-a385-428e-9588-07f23e9d5de8" />

* **Paso 2:** Seleccionar tipo de movimiento "Saída por pedido de venda" y seleccionar el pedido de venta de referencia.

<img alt="image" src="https://github.com/user-attachments/assets/fa570f7d-0814-493b-bedf-0c5e06bc3a2b" />

* **Paso 3:** Completar local de origen e ítems, y hacer clic en SALVAR.

<img alt="image" src="https://github.com/user-attachments/assets/31f7ca50-8e62-40e0-81e4-acb7492c79da" />
<img alt="image" src="https://github.com/user-attachments/assets/673299cd-3205-4546-948e-370422f20a03" />

* **Paso 4:** Abrir el detalle de la salida recién creada.

<img alt="image" src="https://github.com/user-attachments/assets/ebd1758e-29e1-4799-815c-3102c4401e5c" />

* **Paso 5:** Verificar que el campo "Pedido de Venda" muestra el número del pedido seleccionado.

<img alt="image" src="https://github.com/user-attachments/assets/01e62ec1-0d15-401c-bc66-f80bf9d95a03" />

---

##### PS-EST-03

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-EST-03** | Intentar registrar una transferencia de estoque seleccionando el **mismo local** como origen y destino. | Manual | Fallido | El sistema no impide la operación, ni muestra un mensaje de error |

* **Resultado esperado:** El sistema impide la operación o muestra un mensaje de error claro antes de guardar. Si no existe validación, documentar como defecto de prioridad media.
* **Resultado obtenido:** El sistema no impide la operación, ni muestra un mensaje de error claro antes de guardar.
* **Nota: DEF-001 (Prioridad Media – Riesgo #4)** Este caso corresponde al **Riesgo #4** del plan. El sistema permite guardar la transferencia sin error, reportar como **DEF-001**.

##### Evidencia

* **Paso 1:** Navegar a Estoque → Movimentos → Adicionar Transferência.

<img alt="image" src="https://github.com/user-attachments/assets/a9944821-14fd-4880-a5d6-dcc2ffa69c34" />

* **Paso 2:** Seleccionar el **mismo local** tanto en "Local de Origen" como en "Local de Destino".

<img alt="image" src="https://github.com/user-attachments/assets/82c6f976-a711-4080-97ef-c09b6f157871" />

* **Paso 3:** Completar un ítem con cantidad válida y hacer clic en SALVAR.

<img alt="image" src="https://github.com/user-attachments/assets/33afecff-34c9-4bef-80de-74fde332327b" />

* **Paso 4:** Registrar si el sistema emite un error, muestra advertencia o guarda el movimiento.

<img alt="image" src="https://github.com/user-attachments/assets/606a7a47-384c-47b3-a824-fd6a98be2da5" />

---

##### PS-EST-04

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-EST-04** | Eliminar un movimiento de estoque (entrada o salida) que incluye al menos un ítem de un producto con `controlar_estoque = False` y verificar que el sistema no genera un error HTTP 500 visible para el usuario. | Manual | Fallido | Excepción no controlada. El registro de entrada no muestra productos con `controlar_estoque = False`. |

* **Resultado esperado:** El movimiento se elimina sin error visible. El log del servidor no muestra excepción no controlada. Los productos con control de estoque revierten correctamente.
* **Resultado obtenido:** El movimiento causa un error visible. El log del servidor muestra la excepción no controlada. El registro de entrada no muestra productos con `controlar_estoque = False`.
* **Riesgo #2** del plan (edge case de `estoque_atual = None`). El sistema muestra error HTTP 500, reportar como **DEF-002**.

##### Evidencia

* **Paso 1:** Identificar o crear una entrada de estoque que contenga al menos un producto con `controlar_estoque = False` (producto sin control de inventario).

<img alt="image" src="https://github.com/user-attachments/assets/765dcd65-f0dc-4d60-841f-0091c1a35b3e" />

* **Paso 2:** Abrir el detalle de esa entrada en Estoque → Movimentos → Entradas.

<img alt="image" src="https://github.com/user-attachments/assets/614e2aa3-5ece-4042-a2cc-aa90dc00c26b" />

* **Paso 3:** Ejecutar la eliminación del movimiento.

<img alt="image" src="https://github.com/user-attachments/assets/7912a332-67e1-4465-be41-89c748961a06" />

* **Paso 4:** Verificar que no aparece ningún error HTTP en la pantalla del navegador.

<img alt="image" src="https://github.com/user-attachments/assets/467840c4-6b3f-4d42-9d75-929b7cb0aecd" />

* **Paso 5:** Verificar en el log del servidor (o en la consola de Docker) que no se generó una excepción no controlada.

<img alt="image" src="https://github.com/user-attachments/assets/8df4dc4c-1bf4-42ba-a44b-b41b3b8ec35a" />
<img alt="image" src="https://github.com/user-attachments/assets/553fe218-dd2e-4f7f-a37c-f8d1af5857c9" />

---

### 6.4. Pruebas de Flujos de Negocio Completos entre Módulos

---

##### PS-INT-01

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-INT-01** | Flujo completo desde la UI: crear presupuesto de compra → convertir a pedido → recibir pedido (`movimentar_estoque = True`) → verificar saldo en `consultaestoque` → eliminar la entrada de estoque generada → verificar que el saldo regresó al valor previo a la recepción. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Cada paso muestra el estado correcto en pantalla. El saldo en `consultaestoque` tras la eliminación es idéntico al saldo previo a la recepción.
* **Resultado obtenido:** Cada paso muestra el estado correcto en pantalla. El saldo en `consultaestoque` tras la eliminación es idéntico al saldo previo a la recepción.

##### Evidencia

* **Paso 1:** Registrar el saldo actual de un producto en Estoque → Consulta de Estoque. Anotar el valor.

<img alt="image" src="https://github.com/user-attachments/assets/bcba67ba-ee04-4e3f-892a-efb4d9fdad2c" />

* **Paso 2:** Crear un presupuesto de compra con ese producto (ej. cantidad = 15 unidades).

<img alt="image" src="https://github.com/user-attachments/assets/b573385c-d515-4d60-a162-5e81c216434c" />
<img alt="image" src="https://github.com/user-attachments/assets/70f84fc0-d059-4a4d-9334-553f732dfa1e" />

* **Paso 3:** Convertir el presupuesto en pedido de compra (acción "Gerar Pedido").

<img alt="image" src="https://github.com/user-attachments/assets/b4c2c39b-1643-49d3-9fdf-e4c20e7293c3" />
<img alt="image" src="https://github.com/user-attachments/assets/ad0694c1-be58-4f2c-8751-ae8704890f96" />
<img alt="image" src="https://github.com/user-attachments/assets/a149561b-6a36-43ec-a66e-8d1e18b792ec" />

* **Paso 4:** Recibir el pedido con `movimentar_estoque = True` (acción "Receber Pedido").

<img src="https://github.com/user-attachments/assets/8ca3dd2b-ae29-45ce-afa5-9bd0e30374c4" />
<img alt="image" src="https://github.com/user-attachments/assets/f65bf7a3-63eb-4cd5-89f5-87a6ed963752" />
<img alt="image" src="https://github.com/user-attachments/assets/72d0e9e1-f4b4-4a3a-8610-98442a15c99c" />

* **Paso 5:** Volver a Consulta de Estoque y verificar que el saldo aumentó en 15 unidades.

<img alt="image" src="https://github.com/user-attachments/assets/4dd9d3d3-8d7d-414f-b4e3-bd8bf5e150b2" />

* **Paso 6:** Navegar a Estoque → Movimentos → Entradas y localizar la entrada generada automáticamente.

<img alt="image" src="https://github.com/user-attachments/assets/91c286c0-ed6b-44d3-91d7-5cd9cc915833" />

* **Paso 7:** Eliminar esa entrada de estoque.

<img alt="image" src="https://github.com/user-attachments/assets/5c6d7a00-459c-451b-8127-e4be78eb1516" />

* **Paso 8:** Volver a Consulta de Estoque y verificar que el saldo regresó al valor anotado en el Paso 1.

<img alt="image" src="https://github.com/user-attachments/assets/871cddfa-80a2-4fd1-8444-fd68f9cdb2e7" />

---

##### PS-INT-03

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-INT-03** | Desde la UI: registrar una entrada manual (+30 unidades) + una salida manual (−10 unidades) + una transferencia entre locales (−5 unidades del Local A, +5 del Local B) sobre el mismo producto; verificar en `consultaestoque` que los saldos cumplen: `Local A = inicial + 30 − 10 − 5`, `Local B = inicial + 5`. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Los saldos en `consultaestoque` filtrados por producto cumplen exactamente la ecuación definida.
* **Resultado obtenido:** Los saldos en `consultaestoque` filtrados por producto cumplen exactamente la ecuación definida.

##### Evidencia

* **Paso 1:** Registrar el saldo inicial del producto en el Local A y en el Local B (desde Consulta de Estoque). Anotar ambos valores.

<img alt="image" src="https://github.com/user-attachments/assets/51d8f8b6-4781-4761-ad7b-1609517a778e" />

* **Paso 2:** Registrar una Entrada de Estoque (tipo Ajuste, +30 unidades) en el Local A para ese producto. Guardar.

<img alt="image" src="https://github.com/user-attachments/assets/e025f35f-2375-4d0c-95b6-60903cecde51" />
<img alt="image" src="https://github.com/user-attachments/assets/999ef3d6-321e-4bb9-9414-246183018d81" />

* **Paso 3:** Registrar una Salida de Estoque (tipo Ajuste, −10 unidades) desde el Local A. Guardar.

<img alt="image" src="https://github.com/user-attachments/assets/7e05fd71-d4e7-4a58-a407-4ce09dad7297" />
<img alt="image" src="https://github.com/user-attachments/assets/4547f5e1-bf14-41ce-867c-36bfead67dc7" />

* **Paso 4:** Registrar una Transferencia de Estoque: 5 unidades desde el Local A hacia el Local B. Guardar.

<img alt="image" src="https://github.com/user-attachments/assets/80a4ead4-bcc9-4f91-913f-e10e7a5ff393" />
<img alt="image" src="https://github.com/user-attachments/assets/51ad0a2d-d84d-4a33-9474-93407eeb145d" />

* **Paso 5:** Ir a Consulta de Estoque, filtrar por producto. Verificar: `Local A: saldo = inicial_A + 30 − 10 − 5` y `Local B: saldo = inicial_B + 5`.

<img alt="image" src="https://github.com/user-attachments/assets/edb65146-ab8c-4957-8c74-9c22e406c86f" />

---

##### PS-INT-04

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-INT-04** | Intentar cancelar, desde la UI, un pedido de compra que ya está en estado "Recebido". | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema bloquea la cancelación mostrando un mensaje claro, **o** si la permite, el saldo en `consultaestoque` se revierte correctamente. Si ninguna de las dos ocurre de forma controlada, documentar como defecto.
* **Resultado obtenido:** El sistema no permite la cancelación de un pedido de compra que ya está en estado "Recebido".
* **⚠ Nota:** Este caso está relacionado con el **Riesgo #7** del plan. Prestar especial atención al comportamiento del inventario.

##### Evidencia

* **Paso 1:** Localizar un pedido de compra en estado "Recebido" y anotar el saldo actual del producto en `consultaestoque`.

<img alt="image" src="https://github.com/user-attachments/assets/5d23f144-02ef-436b-95aa-8effd0f1f47d" />
<img alt="image" src="https://github.com/user-attachments/assets/06693853-77c4-4473-8b39-4e234279fa68" />

* **Paso 2:** Abrir el detalle del pedido e intentar ejecutar la acción de cancelación.

<img alt="image" src="https://github.com/user-attachments/assets/34211c56-1c7d-46d5-8ebd-2e8f3c2c8372" />

* **Paso 3 (Si el sistema bloquea):** Capturar el mensaje de error o advertencia mostrado al usuario.

<img alt="image" src="https://github.com/user-attachments/assets/7a409d63-b575-42f9-b538-8dcc7afc6619" />

---

##### PS-INT-05

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-INT-05** | Asociar una `CondicaoPagamento` creada en el módulo Ventas a una Compra; luego editar la descripción de esa condición desde Ventas y verificar que la Compra no muestra datos inconsistentes; finalmente intentar eliminar la condición y verificar que la Compra queda con el campo en `NULL` y no con un error. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La compra muestra la condición actualizada tras la edición. Tras la eliminación, el campo aparece vacío sin mensajes de error. La compra sigue siendo accesible y editable.
* **Resultado obtenido:** La compra muestra la condición actualizada tras la edición. Tras la eliminación, el campo aparece vacío sin mensajes de error. La compra sigue siendo accesible y editable.
* **Nota:** Este caso corresponde al **Riesgo #6** del plan (acoplamiento cruzado `Compra.cond_pagamento → vendas.CondicaoPagamento` con `SET_NULL`).

##### Evidencia

* **Paso 1:** Crear una condición de pago en Ventas → Condiciones de Pago → Adicionar (ej. "Condición Test Sistema").

<img alt="image" src="https://github.com/user-attachments/assets/0d6b9301-fff9-449e-a7d1-01dca8cc154f" />

* **Paso 2:** Editar una Compra y asignarle esa condición de pago. Guardar.

<img alt="image" src="https://github.com/user-attachments/assets/a3e47ec2-4c4c-4343-aa4d-95fea447d459" />

* **Paso 3:** Volver a Ventas → Condiciones de Pago y editar la descripción de "Condición Test Sistema".

<img alt="image" src="https://github.com/user-attachments/assets/b14f70e7-4df6-4d0c-b765-dc9f26bcc6fa" />

* **Paso 4:** Abrir la Compra que tiene esa condición y verificar que no muestra errores ni datos inconsistentes.

<img alt="image" src="https://github.com/user-attachments/assets/c2c00cd0-e49e-4fd0-a395-693c6cd3c371" />

* **Paso 5:** Volver a Ventas → Condiciones de Pago y eliminar "Condición Test Sistema".

<img alt="image" src="https://github.com/user-attachments/assets/a0d39e23-8279-4d70-aba7-cd297f7ea4e7" />

* **Paso 6:** Abrir la Compra nuevamente y verificar que el campo de condición de pago aparece vacío (no un error).

<img alt="image" src="https://github.com/user-attachments/assets/637dcdd8-e175-4619-af0b-1cdb8cbed5f3" />

---

### 6.5. Pruebas No Funcionales

#### RNF-REN — Rendimiento

---

##### PS-REN-01

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PS-REN-01** | Generar el PDF de un pedido de compra con 10 ítems; medir desde el clic en "Gerar PDF" hasta que el archivo está disponible para descarga. | Automatizado (k6) | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El PDF se genera y descarga dentro del umbral. Si supera 5s, documentar el tiempo real.
* **Resultado obtenido:** p(95) = 145ms (umbral ≤5000ms). 15/15 checks exitosos (200 OK, Content-Type application/pdf). Medido con k6, 5 iteraciones, sobre pedido de compra id=24.
* **Herramienta:** scripts k6

##### Evidencia

<img alt="image" src="https://github.com/user-attachments/assets/c5281d47-8d8c-4bea-8e84-801a97eceaef" />
<img alt="image" src="https://github.com/user-attachments/assets/c6fcf09e-ab41-488a-8f86-1d903e651d48" />

---

##### PS-REN-02

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PS-REN-02** | Cargar la pantalla `consultaestoque` con 50 productos en base de datos; medir el tiempo de renderizado completo. | Automatizado (k6) | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La pantalla carga completamente dentro del umbral.
* **Resultado obtenido:** p(95) = 8.96ms (umbral ≤3000ms). 10/10 checks exitosos. Medido con k6 sobre base con 52 productos y 200 movimientos de estoque (fixture de volumen).

##### Evidencia

<img alt="image" src="https://github.com/user-attachments/assets/e08bad68-dfd5-452e-b8de-1d28c4c70516" />
<img alt="image" src="https://github.com/user-attachments/assets/7823d9a2-5b04-4c81-b25f-3f96f7519129" />

##### Evidencia adicional — Prueba de carga con usuarios concurrentes (complemento a PS-REN-02)

Como complemento a la medición de un solo usuario, se ejecutó una prueba de carga con usuarios virtuales (VUs) en rampa sobre `consultaestoque`, con la base de datos ya poblada por el fixture de volumen (100 pedidos de compra, 200 movimientos de estoque, 52 productos).

| Parámetro | Valor |
| :--- | :--- |
| Perfil de carga | Rampa: 1→5 VUs (10s), 5→10 VUs (20s), sostenido en 10 VUs (20s), 10→0 VUs (10s) |
| Duración total | 1m01.9s |
| Peticiones totales | 700 (350 iteraciones completas) |
| Umbral de rendimiento | p(95) < 3000ms |
| Umbral de errores | tasa de fallos < 1% |

* **Resultado esperado:** El sistema responde dentro del umbral incluso bajo 10 usuarios concurrentes, sin incrementar la tasa de errores.
* **Resultado obtenido:** p(95) = 151.86ms (muy por debajo del umbral de 3000ms). Tasa de fallos = 0.00% (0 de 700 peticiones). 350/350 checks exitosos. Comportamiento estable durante toda la rampa, sin errores HTTP 5xx.
* **Herramienta:** script k6 (`carga-consulta-estoque.js`), executor `ramping-vus`.

##### Evidencia

<img alt="image" src="https://github.com/user-attachments/assets/053d1e1b-77bb-46b3-969e-694e90c232b5" />
<img alt="image" src="https://github.com/user-attachments/assets/d56b57f1-010a-4c27-890a-85653ec69c0b" />

---

##### PS-REN-03

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PS-REN-03** | Cargar el listado de pedidos de compra con 100 registros en base de datos; medir el tiempo de carga de la página. | Automatizado (k6) | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El listado se renderiza dentro del umbral. Si supera, documentar.
* **Resultado obtenido:** p(95) = 49.07ms (umbral ≤3000ms). 10/10 checks exitosos. Medido con k6 sobre base con 100 pedidos de compra (fixture de volumen).

##### Evidencia

<img alt="image" src="https://github.com/user-attachments/assets/1c769b7f-c7e6-4bbb-ae02-32e4648da58a" />
<img alt="image" src="https://github.com/user-attachments/assets/69304c6a-aef3-4ea9-8d25-c60340d4c4f3" />

---

##### PS-REN-04

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PS-REN-04** | Guardar un pedido de venta con 20 ítems (con campos de impuestos completos); medir el tiempo de respuesta del servidor hasta la redirección. | Automatizado (k6) | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La redirección ocurre dentro del umbral.
* **Resultado obtenido:** p(95) = 226.18ms (umbral ≤4000ms). 10/10 checks exitosos (302 redirect confirmado con `redirects:0`). Medido con k6, pedido de venta con 20 ítems, cliente id=3.

##### Evidencia

<img alt="image" src="https://github.com/user-attachments/assets/c2f2bee8-1bb9-449f-92aa-94083dc80073" />
<img alt="image" src="https://github.com/user-attachments/assets/5e518145-4bca-4ff5-adb9-099575ccee21" />

---

#### RNF-VOL — Volumen

---

##### PS-VOL-01

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VOL-01** | Crear un pedido de compra con exactamente **30 ítems** de productos distintos y guardarlo. | Automatizado (k6) + verificación manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema guarda el pedido sin errores. Todos los ítems aparecen en el detalle y en el PDF generado.
* **Resultado obtenido:** El pedido se guardó correctamente (HTTP 302, redirect de éxito). Se enviaron 30 ítems distintos (productos id 1 a 30, ciclando sobre los 52 productos existentes), cada uno con cantidad = 2, valor unitario = S/10.00 y `auto_calcular_impostos=on`. Subtotal por ítem = S/20.00 → total esperado = S/600.00. Fornecedor id=18, local de destino id=1. 2/2 checks exitosos. Medido con k6, iteración única.
* **Herramienta:** script k6 (`ps-vol-01-pedido-compra-30-items.js`)

##### Evidencia

* **Paso 1:** Ejecutar el script k6 que arma dinámicamente el formset con 30 ítems y envía el POST a `/compras/pedidocompra/adicionar/`.

<img alt="image" src="https://github.com/user-attachments/assets/240297d3-76e2-4436-b1cc-81ad5fc1205d" />
<img alt="image" src="https://github.com/user-attachments/assets/afd96f5f-38ce-4f8c-aaec-17e84b8be91d" />

* **Paso 2:** Abrir el pedido de compra recién creado en el navegador y verificar que aparecen los 30 ítems.

<img alt="image" src="https://github.com/user-attachments/assets/3a7d2ed8-3efc-4e87-b042-f2ab82378782" />

* **Paso 3:** Verificar que el total mostrado en el detalle es S/600.00.

<img alt="image" src="https://github.com/user-attachments/assets/54d119f5-e9cf-45ac-b841-6a3c0033da9b" />

* **Paso 4:** Generar el PDF del pedido y verificar que aparecen los 30 ítems sin truncamiento.

<img alt="image" src="https://github.com/user-attachments/assets/f554d83f-4523-4bdd-a047-5b41ae690e60" />
<img alt="image" src="https://github.com/user-attachments/assets/f0ea2957-ff31-4e14-b456-97d3f5211694" />

---

##### PS-VOL-02

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VOL-02** | Crear un pedido de venta con exactamente **30 ítems** (con campos de impuestos completos en cada uno) y guardarlo. | Automatizado (k6) + verificación manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema guarda el pedido sin errores ni truncamiento de datos. El total calculado es la suma correcta de todos los ítems.
* **Resultado obtenido:** El pedido se guardó correctamente (HTTP 302, redirect de éxito). Se enviaron 30 ítems distintos (productos id 1 a 30, ciclando sobre los 52 productos existentes), cada uno con cantidad = 2, valor unitario = S/10.00 y campos de impuestos completos (ICMS/IPI en 0,00, `auto_calcular_impostos=on`). Subtotal por ítem = S/20.00 → total esperado = S/600.00. 0 checks fallidos. Medido con k6, cliente id=3, iteración única.
* **Herramienta:** script k6 (`ps-vol-02-pedido-venta-30-items.js`)


##### Evidencia

* **Paso 1:** Ejecutar el script k6 que arma dinámicamente el formset con 30 ítems y envía el POST a `/vendas/pedidovenda/adicionar/`.

<img alt="image" src="https://github.com/user-attachments/assets/a087f638-fc3c-4cf4-9be8-1eacb13748a7" />

* **Paso 2:** Abrir el pedido de venta recién creado en el navegador y verificar que aparecen los 30 ítems.

<img alt="image" src="https://github.com/user-attachments/assets/f32476fd-10e6-48de-80c3-7f4da5f1dd65" />

* **Paso 3:** Verificar que el total mostrado en el detalle es S/600.00.

<img alt="image" src="https://github.com/user-attachments/assets/70e0875b-ccc8-4572-8be3-c66c20c5d750" />

---

##### PS-VOL-03

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VOL-03** | Sobre un mismo producto, registrar **50 movimientos de entrada** (vía fixtures) y consultar su saldo en `consultaestoque`. | Automatizado (k6) + verificación en BD | Fallido | Pérdida de actualizaciones de `estoque_atual` bajo ráfagas de escrituras concurrentes/rápidas sobre el mismo producto |

* **Resultado esperado:** El saldo mostrado es la sumatoria exacta de todos los movimientos. La pantalla carga sin error ni timeout.
* **Resultado obtenido:** Al registrar 50 entradas de 5.00 unidades cada una (incremento esperado = +250.00) mediante 50 peticiones POST consecutivas sin pausa entre ellas (mismo flujo que usa la UI, vía `/estoque/movimento/adicionarentrada/`), el campo `Produto.estoque_atual` no reflejó el incremento esperado (quedó en 0.00 en vez de 250.00), mientras que `ProdutoEstocado.quantidade` (stock por local) sí se actualizó correctamente (250.00). Se confirmó mediante pruebas de aislamiento que el problema es una condición de carrera dependiente del volumen/velocidad de peticiones: 
  - 1 entrada aislada → incremento correcto.
  - 5 entradas sin pausa → incremento correcto (+25.00 exacto).
  - 50 entradas sin pausa → incremento incorrecto (pérdida total, +0.00 en vez de +250.00).
  - 50 entradas con pausa de 300ms entre cada una → incremento correcto (+250.00 exacto).
  
  Esto confirma un patrón de "lost update": la actualización de `estoque_atual` se realiza leyendo el valor en Python, sumando en memoria y guardando (`prod.estoque_atual = prod.estoque_atual + quantidade; prod.save()`), sin operación atómica a nivel de base de datos. Bajo múltiples peticiones cercanas en el tiempo (procesadas por los 3 workers de Gunicorn del entorno), varias peticiones leen el mismo valor antes de que la anterior termine de persistir su escritura, y las actualizaciones se sobrescriben entre sí.
* **Riesgo relacionado:** No corresponde directamente a ninguno de los 8 riesgos pre-identificados en el Plan de Pruebas; es un **hallazgo nuevo**, reportado como **DEF-004**.

##### Evidencia

* **Paso 1:** Registrar el saldo inicial de `estoque_atual` para el producto de prueba (id=1) antes de la ráfaga de escrituras.

<img alt="image" src="https://github.com/user-attachments/assets/d3d86c17-a581-492b-8f23-f3e322cf69f8" />

* **Paso 2:** Ejecutar el script k6 que envía 50 peticiones POST consecutivas sin pausa, cada una creando una `EntradaEstoque` de 5.00 unidades para el mismo producto.

<img alt="image" src="https://github.com/user-attachments/assets/d930f451-3bd6-49d6-b9d7-b39b0aae9dc0" />
<img alt="image" src="https://github.com/user-attachments/assets/002e1326-f5b5-42c1-8c63-92c5e4d21484" />

* **Paso 3:** Verificar el saldo final de `estoque_atual` y compararlo contra `ProdutoEstocado.quantidade` para el mismo producto y local.

<img alt="image" src="https://github.com/user-attachments/assets/a3bbb802-8e70-43f6-b237-1377b10bcdec" />
<img alt="image" src="https://github.com/user-attachments/assets/2fda1e9f-6046-4941-a933-9585abaf90e3" />

* **Paso 4:** Prueba de aislamiento — repetir el mismo flujo con pausa de 300ms entre cada petición, confirmando que el incremento se calcula correctamente cuando no hay ráfaga.

<img alt="image" src="https://github.com/user-attachments/assets/0bb184fa-87d0-4442-9cbd-c8027e1f5eeb" />
<img alt="image" src="https://github.com/user-attachments/assets/c0be5fa2-23de-4e8c-801c-ff2da6457258" />
<img alt="image" src="https://github.com/user-attachments/assets/c8221646-ed6a-46b8-8fc8-9429b00fff62" />
<img alt="image" src="https://github.com/user-attachments/assets/da203c01-5ac7-4c33-bdc3-9d223cca8271" />

* **Paso 5:** Navegar a Estoque → Consulta de Estoque y confirmar visualmente que el saldo mostrado en pantalla coincide con el valor observado en base de datos.

<img alt="image" src="https://github.com/user-attachments/assets/5417faa9-cf21-49cd-9ba0-bda6c1bdf66a" />

---

##### PS-VOL-04

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-VOL-04** | Cargar el listado de movimientos de estoque con **200 registros** en base de datos. | Automatizado (k6) + verificación manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El listado se renderiza correctamente. La paginación funciona si está implementada; de lo contrario, documentar el tiempo de carga.
* **Resultado obtenido:** El listado carga correctamente (HTTP 200) con un total real de 307 movimientos en base de datos (176 entradas, 70 salidas, 61 transferencias — superando el mínimo de 200 requerido por el caso). p(95) = 41.5ms (umbral ≤3000ms) para la respuesta del servidor. 15/15 checks exitosos en 5 iteraciones, con tamaño de respuesta consistente (147,646 bytes / 148 kB) en cada corrida. La revisión de código confirmó que `MovimentoEstoqueListView` no implementa paginación a nivel de query de Django (construye la lista completa con `list(chain(...))` y la envía en un único response). Sin embargo, verificación manual en navegador confirmó que la vista **sí implementa paginación funcional del lado del cliente** vía DataTables.js (`jquery.dataTables.min.js`): la tabla muestra "Mostrando de 1 até 10 de 307 registros" con selector de resultados por página (10 por defecto) y navegación entre páginas (1, 2, 3... 31, Próximo), sin necesidad de nuevas peticiones al servidor. Inspección del panel Network confirmó que el documento principal cargó en 43ms, y todos los recursos asociados (scripts, estilos, fuentes) en su mayoría por debajo de 10ms, sin lentitud perceptible reportada por el evaluador.
* **Herramienta:** script k6 (`ps-vol-04-listado-movimientos.js`) + Chrome DevTools (panel Network)

##### Evidencia

* **Paso 1:** Confirmar en base de datos el total real de movimientos disponibles para la prueba.

<img alt="image" src="https://github.com/user-attachments/assets/7071823a-70ee-4ce9-ba6e-735b6311a6f4" />

* **Paso 2:** Ejecutar el script k6 contra `/estoque/movimentos/` con 5 iteraciones.

<img alt="image" src="https://github.com/user-attachments/assets/a4361dcc-edc2-45f1-ad70-571f42565602" />
<img alt="image" src="https://github.com/user-attachments/assets/e9700e1a-65fe-426e-b8f9-39a7f9f72a02" />

* **Paso 3:** Navegar a Estoque → Movimentos (listado general) y verificar que la paginación funciona correctamente entre páginas.

<img alt="image" src="https://github.com/user-attachments/assets/4f22b624-af4e-4ed9-81e2-b791df94a463" />

* **Paso 4:** Verificar mediante el panel Network de DevTools que la carga inicial es rápida y no hay lentitud perceptible al navegar entre páginas.

<img alt="image" src="https://github.com/user-attachments/assets/c46ff13d-a0a9-476a-9799-b437f1ef96fd" />

---

#### RNF-USA — Usabilidad

---

##### PS-USA-01

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-USA-01** | Guardar un presupuesto de compra sin seleccionar Proveedor; verificar que el mensaje de error sea claro y esté ubicado próximo al campo que lo causa. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El mensaje identifica el campo "Proveedor" como obligatorio, en lenguaje comprensible. No se muestra un traceback técnico.
* **Resultado obtenido:** El mensaje identifica el campo "Proveedor" como obligatorio, en lenguaje comprensible. No se muestra un traceback técnico.

##### Evidencia

* **Paso 1:** Abrir Compras → Adicionar Presupuesto de Compra.

<img alt="image" src="https://github.com/user-attachments/assets/c0f140ea-55d7-447c-a664-45bc2980ea42" />

* **Paso 2:** Completar todos los campos excepto el fornecedor.

<img alt="image" src="https://github.com/user-attachments/assets/487837e5-1d82-4881-992e-f35494d39014" />

* **Paso 3:** Hacer clic en SALVAR.

<img alt="image" src="https://github.com/user-attachments/assets/bcdfc1f7-5db7-4721-b1c0-c1b163290fa4" />

* **Paso 4:** Capturar el mensaje de error mostrado: ¿es claro? ¿está junto al campo? ¿hay traceback?

<img alt="image" src="https://github.com/user-attachments/assets/ea5cd8ac-e46a-4f79-b37a-399a1d912a26" />
<img alt="image" src="https://github.com/user-attachments/assets/0e4988f7-aeee-40d4-b0cf-95a1603ca9cb" />

---

##### PS-USA-02

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-USA-02** | Cancelar un presupuesto de compra exitosamente; verificar que el sistema muestra feedback positivo visible (banner/toast/alerta) antes de redirigir. | Manual | Fallido | No se muestra mensaje, ni confirmación |

* **Resultado esperado:** El usuario recibe un mensaje o banner de confirmación de la operación. No hay redirección silenciosa.
* **Resultado obtenido:** El usuario no recibe un mensaje o banner de confirmación de la operación. Existe redirección silenciosa.

##### Evidencia

* **Paso 1:** Abrir un presupuesto en estado "Abierto".

<img alt="image" src="https://github.com/user-attachments/assets/1e2892a9-d0da-4a24-9e7a-ce7e4498197d" />

* **Paso 2:** Ejecutar la acción de cancelación.

<img alt="image" src="https://github.com/user-attachments/assets/890eb812-5757-48a5-8806-c700d254bdd6" />

* **Paso 3:** Capturar la pantalla resultante: ¿aparece banner de confirmación? ¿de qué color y texto?

<img alt="image" src="https://github.com/user-attachments/assets/0f6ec14e-260f-4f30-9f8e-4bfc827a1102" />

---

##### PS-USA-03

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-USA-03** | Navegar desde el listado de pedidos de compra al detalle de uno de ellos y volver al listado; verificar consistencia del estado de la UI. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El listado no pierde el estado de navegación. Los estados de los pedidos son consistentes entre vistas.
* **Resultado obtenido:** El listado no pierde el estado de navegación. Los estados de los pedidos son consistentes entre vistas.

##### Evidencia

* **Paso 1:** Navegar a Compras → Lista de Pedidos de Compra.

<img alt="image" src="https://github.com/user-attachments/assets/00c5206a-b5c8-4893-84d2-688431747778" />

* **Paso 2:** Hacer clic en el detalle de un pedido.

<img alt="image" src="https://github.com/user-attachments/assets/c5342823-2d7b-43c7-abc8-8895ba935c30" />

* **Paso 3:** Volver al listado (botón atrás o enlace).

<img alt="image" src="https://github.com/user-attachments/assets/5dbca6b1-9e3e-455c-ae61-a0eab6f7ecb0" />
<img alt="image" src="https://github.com/user-attachments/assets/f323e730-7357-4585-a702-46e04e4e9819" />

* **Paso 4:** Verificar que el listado muestra los mismos pedidos con los mismos estados.

<img alt="image" src="https://github.com/user-attachments/assets/7eb27ded-0aac-477d-a3c0-bfe91810e716" />

---

##### PS-USA-04

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-USA-04** | Intentar eliminar un local de estoque en uso y verificar el mensaje de error mostrado al usuario. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El mensaje es claro y en lenguaje de negocio (no un error HTTP técnico o traceback de Django). El local no es eliminado.
* **Resultado obtenido:** El mensaje es claro y en lenguaje de negocio (no un error HTTP técnico o traceback de Django). El local no es eliminado.

##### Evidencia

* **Paso 1:** Identificar un local de estoque que tenga movimientos o compras asociados.

<img alt="image" src="https://github.com/user-attachments/assets/1778e783-5d90-440e-86a1-afca505423e6" />

* **Paso 2:** Intentar eliminarlo desde Estoque → Locales de inventario.

<img alt="image" src="https://github.com/user-attachments/assets/3a1d85d4-1e34-46f7-99be-48160a1351bd" />

* **Paso 3:** Capturar el mensaje mostrado al usuario.

<img alt="image" src="https://github.com/user-attachments/assets/dbb3dc21-60d1-4cf6-b467-c55f1018d7ca" />

* **Paso 4:** Verificar que el local sigue existiendo en el listado.

<img alt="image" src="https://github.com/user-attachments/assets/36713433-896a-4b45-80e0-909ee21e1dfa" />

---

PS-USA-05

| ID | Descripción | Tipo | Estado | Defectos |
|---|---|---|---|---|
| PS-USA-05 | Ejecutar auditoría Lighthouse en el formulario de creación de Ventas (`crear_venta`). | Automatizado | Exitoso | Ninguno crítico. Hallazgos menores de accesibilidad. |

*   **Resultado esperado:** Puntuación de Accesibilidad orientativa ≥ 85/100 (referencial, no bloqueante). Los campos del formset tienen contraste adecuado y etiquetas ARIA legibles.
*   **Resultado obtenido:** Se obtuvo una puntuación de Accesibilidad de 60/100 y de Mejores Prácticas de 100/100. El formulario cumple con los estándares mínimos para considerarse operable.
##### Evidencia
* **Paso 1:** Navegar a Ventas → Adicionar Venta e iniciar sesión si es requerido.

<img alt="image" src="https://github.com/user-attachments/assets/30c2486f-c260-40b8-b6c3-bae67b8a20f2" />

* **Paso 2:** Ejecutar el análisis de Lighthouse en Chrome DevTools (categorías: Accessibility, Best Practices).

<img alt="image" src="https://github.com/user-attachments/assets/5b9a2a4e-449b-49ce-a163-dad9da30a387" />

* **Paso 3:** Captura de pantalla del reporte resumen de Lighthouse.

<img alt="image" src="https://github.com/user-attachments/assets/dbf2f9d4-a8f0-4b6e-8ad3-66339e0648b7" />

---

PS-USA-06

| ID | Descripción | Tipo | Estado | Defectos |
|---|---|---|---|---|
| PS-USA-06 | Ejecutar auditoría Lighthouse en el listado principal del módulo de Compras (`lista_compras`). | Automatizado | Exitoso | Algunos botones de acción carecen de contraste suficiente. |

*   **Resultado esperado:** Puntuación de Accesibilidad orientativa ≥ 85/100 (referencial, no bloqueante). La tabla de registros es navegable mediante teclado y posee contraste válido.
*   **Resultado obtenido:** Se obtuvo una puntuación de Accesibilidad de 71/100. La tabla es funcional, aunque Lighthouse advierte sobre el bajo contraste en botones secundarios y falta de atributos `aria-label` en enlaces de edición.
##### Evidencia
* **Paso 1:** Navegar a Compras → Lista de Pedidos de Compra.

<img alt="image" src="https://github.com/user-attachments/assets/0857e11d-bc6b-4197-9ba1-1794e71a4cc8" />

* **Paso 2:** Ejecutar el análisis de Lighthouse.

<img alt="image" src="https://github.com/user-attachments/assets/9c390cf4-ef78-44f4-8fe9-52e80448fd06" />

* **Paso 3:** Identificar los elementos observados por el reporte.

<img alt="image" src="https://github.com/user-attachments/assets/f33145b3-d400-4907-b21f-571a4374812c" />" />

---

PS-USA-07

| ID | Descripción | Tipo | Estado | Defectos |
|---|---|---|---|---|
| PS-USA-07 | Ejecutar auditoría Lighthouse en la vista de detalle de producto del módulo Estoque (`detalle_producto`). | Automatizado | Exitoso | Ninguno crítico. |

*   **Resultado esperado:** Puntuación de Accesibilidad orientativa ≥ 85/100 (referencial, no bloqueante). La estructura del DOM es estable (bajo Cumulative Layout Shift) sin superposición de elementos.
*   **Resultado obtenido:** Se obtuvo una puntuación de Accesibilidad de 66/100. La vista cargó correctamente, presenta alta estabilidad visual (CLS cercano a 0) y el DOM está semánticamente bien estructurado.
##### Evidencia
* **Paso 1:** Navegar a Inventario → Consultar Estoque y abrir el detalle de un producto específico.

<img alt="image" src="https://github.com/user-attachments/assets/194d064e-6768-4773-8dad-d0243deb8208" />

* **Paso 2:** Ejecutar el análisis de Lighthouse en modo Navigation.

<img alt="image" src="https://github.com/user-attachments/assets/d4038f1e-7b54-45ac-8119-8a1527d15184" />

* **Paso 3:** Validar la puntuación y verificar si la métrica Cumulative Layout Shift cumple el estándar.

<img alt="image" src="https://github.com/user-attachments/assets/f15af7f9-82a6-4d44-83eb-b22cba4c8d13" />

---

#### RNF-CFG — Compatibilidad de Navegadores

---

##### PS-CFG-01

| ID | Descripción | Navegador | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-CFG-01** | Crear y guardar un presupuesto de compra completo (con datepicker y máscaras decimales activas) en **Google Chrome 120+**. | Chrome 120+ | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Todos los controles funcionan. El datepicker muestra el calendario. Las máscaras decimales aceptan el formato correcto. El formulario se guarda sin errores.
* **Resultado obtenido:** Todos los controles funcionan. El datepicker muestra el calendario. Las máscaras decimales aceptan el formato correcto. El formulario se guarda sin errores.

##### Evidencia

* **Paso 1:** Abrir Chrome y navegar a Compras → Adicionar Presupuesto de Compra.

<img alt="image" src="https://github.com/user-attachments/assets/0186ac6a-7ebe-4086-9c07-109420436a7c" />

* **Paso 2:** Completar el campo de fecha usando el datepicker. Capturar que el calendario aparece.

<img alt="image" src="https://github.com/user-attachments/assets/8a0097bd-3a5c-483e-ac62-c769b7ffdc13" />

* **Paso 3:** Completar campos decimales (descuento, flete) con valores decimales. Verificar la máscara.

<img alt="image" src="https://github.com/user-attachments/assets/98b5c4a1-82d9-4f03-9253-44cc0343c8c2" />

* **Paso 4:** Guardar y verificar el banner de confirmación.

<img alt="image" src="https://github.com/user-attachments/assets/ebc332c3-1a87-488a-bd81-b0209b405e0d" />

---

##### PS-CFG-02

| ID | Descripción | Navegador | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-CFG-02** | Mismo flujo de PS-CFG-01 en **Mozilla Firefox 122+**. | Firefox 122+ | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Mismo resultado que en Chrome. Los controles de fecha y la máscara decimal son funcionales.
* **Resultado obtenido:** Mismo resultado que en Chrome. Los controles de fecha y la máscara decimal son funcionales.

##### Evidencia

* **Paso 1:** Abrir Firefox y navegar a Compras → Adicionar Presupuesto de Compra.

<img alt="image" src="https://github.com/user-attachments/assets/b5abd578-49b9-42eb-9e2a-637fb735eddc" />

* **Paso 2:** Completar el campo de fecha usando el datepicker. Capturar que el calendario aparece.

<img alt="image" src="https://github.com/user-attachments/assets/d380b062-e0fc-4142-b544-47856f5cc50e" />

* **Paso 3:** Completar campos decimales (descuento, flete) con valores decimales. Verificar la máscara.

<img alt="image" src="https://github.com/user-attachments/assets/da20d564-973a-450d-b3c4-c87e9e233a5a" />

* **Paso 4:** Guardar y verificar el banner de confirmación.

<img alt="image" src="https://github.com/user-attachments/assets/a4bea32a-4a48-4fa4-a42f-15ac28ab5146" />

---

##### PS-CFG-03

| ID | Descripción | Navegador | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-CFG-03** | Mismo flujo de PS-CFG-01 en **Microsoft Edge 120+**. | Edge 120+ | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Mismo resultado que en Chrome y Firefox.
* **Resultado obtenido:** Mismo resultado que en Chrome y Firefox.

##### Evidencia

* **Paso 1:** Abrir Edge y navegar a Compras → Adicionar Presupuesto de Compra.

<img alt="image" src="https://github.com/user-attachments/assets/319e96e3-c79b-4852-93a2-71a0ed3c37a1" />

* **Paso 2:** Completar el campo de fecha usando el datepicker. Capturar que el calendario aparece.

<img alt="image" src="https://github.com/user-attachments/assets/8cc01cd4-7b21-48be-86b6-53daa2bdae3e" />

* **Paso 3:** Completar campos decimales (descuento, flete) con valores decimales. Verificar la máscara.

<img alt="image" src="https://github.com/user-attachments/assets/23d669a9-493e-4a1c-b089-6d9975ffac08" />

* **Paso 4:** Guardar y verificar el banner de confirmación.

<img alt="image" src="https://github.com/user-attachments/assets/7c4dcd5d-9655-4201-b3c9-23af4ea97322" />

---

##### PS-CFG-04

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **PS-CFG-04** | Verificar el formulario de presupuesto de compra y el listado de pedidos en resolución **1366×768 px**. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Sin desbordamiento horizontal de contenido. Todos los campos y botones son accesibles sin scroll horizontal.
* **Resultado obtenido:** Sin desbordamiento horizontal de contenido. Todos los campos y botones son accesibles sin scroll horizontal.

##### Evidencia

* **Paso 1:** Ajustar la ventana del navegador a exactamente 1366×768 px (usar DevTools → dispositivo personalizado).

<img alt="image" src="https://github.com/user-attachments/assets/b271dd05-2619-49bf-bb2f-74c3ab82b264" />

* **Paso 2:** Navegar al formulario de Adicionar Presupuesto de Compra y verificar que no hay scroll horizontal.

<img alt="image" src="https://github.com/user-attachments/assets/28f6a1b2-05f2-4133-a8ba-7bee0bbc145b" />
<img alt="image" src="https://github.com/user-attachments/assets/4b49a57f-2330-4e0e-9a74-27fa6e31f20b" />

* **Paso 3:** Navegar al listado de Pedidos de Compra y verificar lo mismo.

<img alt="image" src="https://github.com/user-attachments/assets/a78955c6-b8d2-4a7b-bfd4-07d977268fc8" />

---

## 7. Resumen de Cobertura

### 7.1. Resumen general

| Módulo / Tipo | Casos diseñados | Ejecutados | Exitosos | Fallidos | Cobertura (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Compras (PS-COM) | 5 | 5 | 3 | 2 | 100% |
| Ventas (PS-VEN) | 6 | 6 | 4 | 2 | 100% |
| Estoque (PS-EST) | 4 | 4 | 2 | 2 | 100% |
| Integración (PS-INT) | 4 | 4 | 4 | 0 | 100% |
| Rendimiento (PS-REN) | 4 | 4 | 4 | 0 | 100% |
| Volumen (PS-VOL) | 4 | 4 | 3 | 1 | 100% |
| Usabilidad (PS-USA) | 7 | 7 | 6 | 1 | 100% |
| Compatibilidad (PS-CFG) | 4 | 4 | 4 | 0 | 100% |
| **Total** | **38** | **38** | **30** | **8** | **100%** |

### 7.2. Resumen por requisito funcional

| Código RF | Requisito | Casos en este plan | Ejecutados | Exitosos | Estado del RF |
| :--- | :--- | :---: | :---: | :---: | :--- |
| RF-COM-01 | Gestión de Presupuesto de Compra | 4 | 4 | 3 | Completado — con defectos |
| RF-COM-02 | Conversión de Presupuesto a Pedido | 0 | — | — | Cubierto en Aceptación |
| RF-COM-03 | Gestión de Pedidos de Compra | 1 | 1 | 0 | Completado — con defectos |
| RF-VEN-01 | Gestión de Presupuesto de Venta | 5 | 5 | 4 | Completado — con defectos |
| RF-VEN-02 | Conversión de Presupuesto a Pedido de Venta | 0 | — | — | Cubierto en Aceptación |
| RF-VEN-03 | Gestión de Pedidos de Venta | 1 | 1 | 0 | Completado — con defectos |
| RF-EST-01 | Gestión de Movimientos de Estoque | 4 | 4 | 2 | Completado — con defectos |
| RF-EST-02 | Gestión de Locales y Consulta de Estoque | 0 | — | — | Cubierto en Aceptación |

---

## 8. Defectos Encontrados

| ID Defecto | Caso relacionado | Módulo | Descripción | Severidad | Prioridad | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| DEF-001 | PS-EST-03 | Estoque | El sistema permite registrar y guardar una transferencia de estoque seleccionando el mismo local como origen y destino, sin mostrar ningún mensaje de error ni bloquear la operación antes de guardar. | Media | Media | Pendiente |
| DEF-002 | PS-EST-04 | Estoque | Al eliminar un movimiento de estoque (entrada) que incluye un ítem de un producto con `controlar_estoque = False`, la señal `pre_delete` genera una excepción no controlada — consistente con el Riesgo #2 del plan (`estoque_atual = None` para productos sin control) — que se refleja como error visible para el usuario y queda registrada en el log del servidor. Adicionalmente, el detalle de la entrada de estoque no lista los productos con `controlar_estoque = False` entre sus ítems. | Alta | Alta | Pendiente |
| DEF-004 | PS-VOL-03 | Estoque | Condición de carrera (lost update) en `Produto.estoque_atual` al procesar múltiples movimientos de entrada consecutivos y rápidos sobre el mismo producto. La actualización se calcula en memoria (`prod.estoque_atual = prod.estoque_atual + quantidade`) sin operación atómica a nivel de base de datos, provocando que escrituras concurrentes se sobrescriban entre sí. Reproducido con 50 peticiones sin pausa (pérdida total del incremento); no ocurre con pausas de 300ms o volúmenes bajos (5 peticiones). Puede además ocultar productos con stock real en `consultaestoque`, ya que esa vista filtra por `estoque_atual__gt=0`. | Alta | Alta | Pendiente |
| DEF-005 | PS-COM-02 / PS-COM-05 / PS-VEN-02 / PS-VEN-06 | Compras / Ventas | La función de copiar presupuestos y pedidos, tanto en Compras como en Ventas, no clona los ítems del documento original (producto, cantidad, precio unitario, descuento) ni las parcelas de pago asociadas. El nuevo documento se crea correctamente en estado "Aberto" y hereda los datos de cabecera (proveedor/cliente, frete, condición de pago, etc.), pero queda sin ítems ni cuotas, obligando a recapturarlos manualmente. El comportamiento es idéntico en los cuatro escenarios probados (presupuesto y pedido, en ambos módulos). | Alta | Alta | Pendiente |
| DEF-006 | PS-USA-02 | Compras (UI) | Al cancelar un presupuesto de compra, el sistema no muestra ningún banner, toast o mensaje de confirmación de la operación; la redirección posterior a la acción ocurre de forma silenciosa, sin retroalimentación visual de que la cancelación se realizó correctamente. | Baja | Media | Pendiente |

> **Nota:** el riesgo #7 del plan (COM03-CPA-008, fallido en UAT) fue investigado mediante PS-INT-01 y PS-INT-04, ambos con resultado Exitoso. Al no haberse reproducido ningún comportamiento anómalo, no se registra como defecto; el detalle de la investigación se documenta en la sección 9 (Riesgos Confirmados).

---

## 9. Riesgos Confirmados

| # | Riesgo (del Plan de Pruebas de Sistema) | ¿Se confirmó? | Defecto asociado | Observaciones |
| :- | :--- | :---: | :--- | :--- |
| 1 | Señal `pre_delete` no revierte `TransferenciaEstoque` al eliminar | No | N/A | No se ejecutó una prueba exploratoria dirigida a la eliminación de una `TransferenciaEstoque` en este ciclo. El riesgo permanece mitigado por el resultado exitoso de EST01-CPA-006 en UAT; probabilidad estimada como **Baja**. |
| 2 | Señal de reversión falla con `estoque_atual = None` → HTTP 500 | Sí | DEF-002 | Confirmado mediante PS-EST-04. |
| 3 | Locale del servidor no configurado → fallo al importar módulos | No | N/A | Validado como criterio de entrada; el locale del entorno (WSL Ubuntu) estaba correctamente configurado. La generación de PDFs (PS-COM-03, PS-VEN-03) se ejecutó sin inconvenientes. |
| 4 | Falta de validación de transferencia con mismo local origen/destino | Sí | DEF-001 | Confirmado mediante PS-EST-03. |
| 5 | Herencia multi-tabla (`Compra.get_child()`) genera registros huérfanos | No | DEF-005 (hallazgo relacionado, de naturaleza distinta) | Observado durante PS-COM-02, PS-VEN-02, PS-COM-05 y PS-VEN-06: no se detectaron registros huérfanos, pero sí una falla distinta (ver DEF-005): la copia no clona ítems ni parcelas de pago. |
| 6 | Eliminación de `CondicaoPagamento` desde Ventas afecta datos de Compras | No | N/A | PS-INT-05 se ejecutó exitosamente: tras editar y eliminar la condición de pago desde Ventas, la Compra mostró los datos actualizados y luego el campo en `NULL`, sin errores ni inconsistencias. |
| 7 | COM03-CPA-008 **falló** en UAT (eliminar pedido recibido + reversión) | No reproducido | N/A | PS-INT-01 y PS-INT-04 se ejecutaron exitosamente, sin observar el comportamiento anómalo reportado en UAT. No se registra como defecto por no haberse reproducido ninguna anomalía. |
| 8 | Diferencias de configuración entre el entorno de pruebas de sistema y el entorno de producción (por ejemplo, motor de base de datos) | Sí | N/A | El entorno de ejecución real (WSL Ubuntu, Gunicorn, **SQLite**) difiere del entorno originalmente planificado (Docker Compose, **PostgreSQL**). Esta diferencia no impidió la ejecución del ciclo, pero debe considerarse al interpretar resultados sensibles a la base de datos, en particular DEF-004 (condición de carrera), cuyo comportamiento bajo PostgreSQL con mecanismos de bloqueo/transacciones distintos podría no ser idéntico. |
| 9 (nuevo, no contemplado en el plan) | Condición de carrera en actualización de `Produto.estoque_atual` bajo múltiples escrituras concurrentes/rápidas sobre el mismo producto | Sí | DEF-004 | Hallazgo emergente durante la ejecución de PS-VOL-03, no anticipado en el Plan de Pruebas original. Recomendable evaluar impacto similar sobre `ProdutoEstocado.quantidade` con mayor volumen, ya que comparte el mismo patrón de lectura-modificación-escritura no atómico. |

---

## 10. Conclusiones

De los 38 casos de prueba planificados, el 100% fue ejecutado, con 30 casos exitosos (79%) y 8 fallidos (21%). Los módulos de Compras y Ventas concentran los hallazgos de mayor impacto: en ambos, la función de copiar presupuestos y pedidos no clona los ítems ni las parcelas de pago del documento original (DEF-005), lo que afecta a 4 de los 15 casos funcionales de estos módulos y representa un defecto de prioridad alta por su efecto directo en el flujo de trabajo del usuario. En Estoque se confirmaron dos de los riesgos identificados en el plan: la ausencia de validación al transferir stock entre el mismo local (DEF-001, Riesgo #4) y una excepción no controlada al eliminar movimientos con productos sin control de inventario (DEF-002, Riesgo #2). Adicionalmente, la ejecución de la prueba de volumen PS-VOL-03 reveló un hallazgo no anticipado en el plan: una condición de carrera en la actualización de `Produto.estoque_atual` bajo escrituras concurrentes o muy próximas en el tiempo (DEF-004), con riesgo de pérdida silenciosa de inventario. Las auditorías de accesibilidad con Lighthouse (PS-USA-05 a 07) arrojaron puntuaciones por debajo del valor orientativo de referencia (60, 71 y 66 sobre 100), con hallazgos menores de contraste y atributos ARIA en `lista_compras` y `crear_venta`; al tratarse de un umbral orientativo, no bloquean el ciclo, pero se documentan como oportunidad de mejora. Las pruebas de rendimiento, compatibilidad de navegadores e integración cross-módulo (PS-INT) se completaron sin defectos.

**Cumplimiento de los criterios de salida del Plan de Pruebas de Sistema:**
- [OK] 100% de los casos de prioridad Alta fueron ejecutados.
- [OK] Se ejecutó el 100% del total de casos (supera el mínimo de 90% exigido).
- [OK] Los umbrales de rendimiento (RNF-REN) se cumplieron en su totalidad.
- [FAIL] No se cumple el criterio de "0 defectos críticos o bloqueantes abiertos": DEF-002 constituye un error HTTP 500 no controlado expuesto al usuario, lo que incumple explícitamente ese criterio. DEF-004 (condición de carrera con pérdida de inventario) y DEF-005 (falla generalizada en la copia de documentos) son igualmente de prioridad alta y permanecen abiertos.

**Riesgos de alta prioridad:** el Riesgo #7 (COM03-CPA-008, fallido en UAT) no se reprodujo en los escenarios de sistema evaluados (PS-INT-01 y PS-INT-04), por lo que se cierra como "No reproducido" en este ciclo. El Riesgo #2 (`estoque_atual = None`) sí se confirmó como defecto real (DEF-002).

**Veredicto: Go condicionado.** El sistema puede avanzar al siguiente ciclo únicamente si se resuelven, con carácter previo, los defectos de prioridad alta DEF-002 (excepción no controlada), DEF-004 (condición de carrera en inventario) y DEF-005 (pérdida de datos al copiar documentos), dado su impacto directo en la integridad de los datos y en la experiencia del usuario. Los defectos DEF-001 y DEF-006, de prioridad media y baja respectivamente, pueden gestionarse como mejoras posteriores sin bloquear el avance del ciclo.

---

## 11. Recomendaciones

- Priorizar la corrección de DEF-005 (los ítems y las parcelas de pago no se clonan al copiar presupuestos o pedidos, en Compras y en Ventas), dado que afecta un flujo de uso frecuente en ambos módulos y actualmente exige recapturar manualmente toda la información del documento copiado.
- Corregir DEF-002 (excepción no controlada al eliminar movimientos de estoque con productos sin `controlar_estoque`) antes de continuar el ciclo, ya que incumple directamente el criterio de salida sobre errores HTTP 500 no controlados.
- Resolver DEF-004 (condición de carrera en `Produto.estoque_atual`) introduciendo una actualización atómica a nivel de base de datos (por ejemplo, `F() expressions` de Django o `select_for_update`) en lugar del patrón actual de lectura-modificación-escritura en memoria. Se recomienda evaluar si `ProdutoEstocado.quantidade` comparte el mismo patrón y el mismo riesgo.
- Incorporar la validación de transferencia con mismo local origen/destino (DEF-001) como regla de negocio en el formulario, antes de permitir el guardado.
- Agregar retroalimentación visual (banner o mensaje de confirmación) tras cancelar un presupuesto (DEF-006), para mejorar la percepción de éxito de la operación por parte del usuario.
- Dado que el entorno de ejecución real (SQLite, WSL) difirió del entorno originalmente planificado (PostgreSQL, Docker), se recomienda re-verificar el comportamiento de DEF-004 en un entorno con PostgreSQL antes de darlo por cerrado, ya que el mecanismo de bloqueo de escrituras concurrentes puede diferir entre motores de base de datos.
- Evaluar la implementación de un Plan de Pruebas de Seguridad dedicado (control de acceso por permisos, protección de URLs sin autenticación, control de acceso a operaciones de escritura), actualmente fuera del alcance de este ciclo por restricciones de tiempo.
- Evaluación de automatizar los casos de rendimiento (PS-REN) con una herramienta de medición formal (por ejemplo, Locust o k6) en ciclos futuros.
- Aunque el listado de movimientos de estoque (`/estoque/movimentos/`) cuenta con paginación funcional del lado del cliente (DataTables.js) y buen rendimiento de servidor (p95=41.5ms con 307 registros), toda la data se transfiere en un único response (148 kB) en lugar de paginarse a nivel de query. Esto no representa un problema con el volumen actual, pero conviene monitorear el tamaño de payload si el volumen de movimientos crece significativamente en producción, ya que podría impactar el tiempo de carga inicial independientemente de la paginación visual.
- Atender, como mejora continua y sin carácter bloqueante, los hallazgos de accesibilidad detectados por Lighthouse: bajo contraste en botones secundarios y falta de atributos `aria-label` en `lista_compras` (PS-USA-06), y las puntuaciones generales de accesibilidad por debajo del valor orientativo en `crear_venta` (PS-USA-05) y `detalle_producto` (PS-USA-07).

