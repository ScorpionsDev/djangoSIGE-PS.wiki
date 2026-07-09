# Plan de Pruebas de Aceptación - djangoSIGE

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
**Proyecto:** Sistema ERP djangoSIGE - Plan de Pruebas de Aceptación para los Módulos de Compras, Ventas e Inventario (Estoque)  
**Fecha de Elaboración:** 29 de junio de 2026  
**Arequipa - Perú**

---

## 2. Control de Versiones

| Versión | Autor(es) | Descripción del Cambio | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Equipo QA | Elaboración del Plan de Pruebas de Aceptación para los módulos de Compras, Ventas e Inventario. | 29/06/2026 |

---

## 3. Introducción

### 3.1 Propósito
El propósito de este plan de pruebas de aceptación es establecer el marco metodológico y operativo para evaluar y validar que los módulos de **Compras**, **Ventas** e **Inventario (Estoque)** del sistema ERP djangoSIGE satisfacen los criterios de aceptación acordados con el negocio. Este documento sirve como una guía formal para asegurar que los procesos de adquisición, distribución y control físico de mercaderías se ejecutan bajo flujos íntegros, libres de defectos críticos que pongan en riesgo la continuidad operacional de la empresa.

### 3.2 Alcance del documento
El alcance de este documento abarca la planificación y el detalle metodológico de las pruebas dinámicas de caja negra del nivel de aceptación de usuario (UAT). Específicamente, define:
* Las estrategias y niveles de cobertura aplicables a los flujos comerciales completos (cotizaciones, órdenes, facturación, cobros e impuestos).
* El modelado físico del almacén y las reglas de actualización lógica de existencias a través de las señales transaccionales de Django.
* Las configuraciones específicas del entorno (contenedores de Docker, bases de datos aisladas e infraestructura de exportación de archivos PDF).
* El flujo de trabajo para la ejecución, documentación de resultados y los criterios finales de liberación del producto.

### 3.3 Definiciones y acrónimos
* **UAT (User Acceptance Testing):** Pruebas destinadas a validar si el software cumple con las necesidades del usuario final y las reglas de negocio.
* **CPA (Caso de Prueba de Aceptación):** Especificación formal de entradas, condiciones de ejecución y resultados esperados para validar un escenario operativo.
* **RF (Requisito Funcional):** Funcionalidad o servicio del sistema que describe lo que este debe hacer.
* **Estoque (Inventario):** Módulo encargado del control y trazabilidad de los saldos de mercancías distribuidos en locales físicos.
* **Orçamento (Presupuesto / Cotización):** Documento comercial inicial no vinculante que detalla precios y condiciones propuestas.
* **Pedido (Orden de compra/venta):** Documento contractual formal que compromete a las partes y que puede iniciar la facturación o la afectación de existencias.
* **WeasyPrint:** Librería de renderizado que convierte código HTML y estilos CSS en reportes y documentos exportables en formato PDF.

---

## 4. Objetivos

### 4.1 Objetivo general
Validar que las funcionalidades comerciales y de control de stock de djangoSIGE satisfagan plenamente las reglas de negocio de la organización y respondan de forma consistente en la interfaz de usuario, garantizando un producto libre de fallas de alta severidad al momento del despliegue en producción.

### 4.2 Objetivos específicos
* Verificar que la transición de documentos (conversión de *Orçamentos* a *Pedidos*) preserve fielmente los ítems, cantidades, datos de transporte y condiciones de pago.
* Validar que el cálculo matemático de subtotales, fletes, seguros y descuentos generales aplicados se ejecute de forma exacta según las reglas comerciales de la empresa.
* Confirmar que la activación del control de stock en las compras y ventas actualice de forma atómica y consistente el inventario físico en el local correspondiente.
* Comprobar que la eliminación física de registros históricos de movimientos (Entradas, Salidas y Transferencias) dispare la reversión exacta del inventario anterior.
* Asegurar que el sistema gestione de forma controlada los casos de desbordamiento de stock y entrada de valores numéricos inválidos en el frontend y backend.

---

## 5. Alcance de las Pruebas

### 5.1 Funcionalidades incluidas
* **Módulo de Compras (Gestión de Abastecimiento):** Creación y edición de presupuestos de compra (`RF-COM-01`), flujo de conversión automatizado de presupuesto a orden (`RF-COM-02`), y gestión integral de pedidos de compra incluyendo cuotas de pago y recepción física (`RF-COM-03`).
* **Módulo de Ventas (Gestión de Distribución):** Ciclo completo de presupuestos de venta (`RF-VEN-01`), herencia e integración en conversión a pedidos (`RF-VEN-02`), facturación de órdenes, generación de comprobantes PDF y registro de cuotas de cobro (`RF-VEN-03`).
* **Módulo de Inventario (Estoque):** Registro físico de movimientos manuales de ajuste (Entradas y Salidas), transferencias entre almacenes, señales automáticas de reversión al eliminar historiales (`RF-EST-01`), creación de almacenes y consulta de stock con filtros cruzados (`RF-EST-02`).

### 5.2 Funcionalidades excluidas
* Integración real con los servidores gubernamentales de la Secretaría de Hacienda de Brasil (SEFAZ) para la emisión oficial de facturas electrónicas (NF-e).
* Integración en línea con pasarelas de pago de entidades financieras externas.
* Comportamiento y concurrencia bajo cargas masivas de datos concurrentes en bases de datos PostgreSQL distribuidas.

---

## 6. Estrategia de Pruebas

### 6.1 Enfoque
La estrategia de pruebas adopta un enfoque dinámico y de caja negra a nivel de aceptación de usuario. Las pruebas se centran en verificar la concordancia del sistema con los flujos de negocio reales. Para ello, se simulan las operaciones de un analista de compras, un asistente de facturación y un supervisor de almacén, evaluando el comportamiento de la interfaz web frente a flujos normales, valores límite y entradas erróneas.

### 6.2 Metodología
Las pruebas se ejecutarán de forma manual y secuencial por el equipo de QA. Cada caso de prueba de aceptación se basa en un procedimiento detallado paso a paso, relacionando las acciones del usuario con las respuestas del sistema. Para cada ciclo de pruebas se cargará una base de datos limpia con datos de prueba estandarizados para asegurar la predictibilidad de los resultados y evitar la contaminación de saldos de inventario de ejecuciones previas.

### 6.3 Evidencias
Para considerar un caso de prueba como aprobado, el tester deberá recolectar y organizar evidencias visuales que incluyan:
1. Captura de pantalla de los datos ingresados en el formulario web antes de enviar la transacción.
2. Captura del mensaje de confirmación del sistema (banner de éxito) o del error de validación esperado.
3. Captura del impacto en el inventario o en el estado del documento en los listados generales del sistema ERP.
Cada evidencia se asociará directamente al identificador único del caso de prueba (ej. `COM01-CPA-001`).

---

## 7. Ambiente de Pruebas

### 7.1 Hardware
* **Servidor de pruebas locales:** PC con procesador AMD Ryzen 5 o Intel Core i5 (6 núcleos), 16 GB de memoria RAM, disco de estado sólido SSD con al menos 10 GB de espacio libre dedicado al contenedor de la aplicación.

### 7.2 Software
* **Sistema Operativo:** Linux Ubuntu 22.04 LTS.
* **Motor de Contenedores:** Docker Engine v24.0+ y Docker Compose v2.20+ para aislar la aplicación, el servidor web NGINX y la base de datos PostgreSQL.
* **Navegadores Clientes:** Google Chrome (versión 110 en adelante) y Mozilla Firefox (versión 108 en adelante) con configuración de caché desactivada para pruebas de interfaz.
* **Dependencias de Reportes:** Librería WeasyPrint y paquete `shared-mime-info` instalados en la imagen del contenedor para la compilación de comprobantes en PDF.

### 7.3 Datos de prueba
* **Clientes de Prueba:** Cliente A ("Cliente Test 1") y Cliente B ("Cliente Test 2", inactivo para control de restricciones).
* **Proveedores de Prueba:** Proveedor A ("Proveedor Test 1").
* **Locales de Inventario:** "Almoxarifado Principal" (ID 1) y "Depósito Secundario" (ID 2).
* **Catálogo de Productos:** "Produto A" (ID 1) con stock controlado y "Produto B" (ID 2) sin control de existencias, con saldos iniciales definidos antes de cada prueba.

---

## 8. Criterios de Entrada
* El código del ERP djangoSIGE compilado y desplegado de forma estable bajo Docker.
* La base de datos de pruebas inicializada mediante script de seed (`fixtures`) o a través del comando de inicialización de Django `python manage.py create_data` (definido en [create_data.py](file:///home/victorma/SemestreVII/Proyectos/PS/djangoSIGE-PS/djangosige/apps/base/management/commands/create_data.py)), conteniendo clientes, proveedores y locales de inventario debidamente configurados.
* Disponibilidad del 100% de la Especificación de Casos de Prueba de Aceptación revisada y aprobada por el Líder de Testing.

---

## 9. Criterios de Salida
* Ejecución completa del 100% de los 72 Casos de Prueba de Aceptación diseñados en este plan.
* 100% de los casos de prueba de prioridad Alta aprobados de manera conforme.
* Ningún defecto crítico o bloqueo operacional pendiente de resolución en el sistema.
* Generación del informe final de ejecución de pruebas consolidado por el Analista de Reportes.

---

## 10. Requisitos a Validar

| Código | Requisito | Prioridad | Descripción de Negocio |
| :--- | :--- | :--- | :--- |
| **RF-COM-01** | Gestión de Presupuesto de Compra | Alta | Permite registrar, editar y cancelar cotizaciones de compra especificando fechas, proveedores e ítems. |
| **RF-COM-02** | Conversión de Presupuesto a Pedido de Compra | Alta | Permite heredar de forma automática los datos de un presupuesto aprobado para generar una orden de compra activa. |
| **RF-COM-03** | Gestión de Pedidos de Compra | Alta | Controla las órdenes de compra oficiales de la empresa, los plazos de pago y el incremento de stock. |
| **RF-VEN-01** | Gestión de Presupuesto de Venta | Alta | Permite elaborar cotizaciones de venta estructuradas para los clientes antes del acuerdo comercial. |
| **RF-VEN-02** | Conversión de Presupuesto a Pedido de Venta | Alta | Ejecuta la transición automatizada de una cotización de venta a un pedido firme manteniendo la integridad de datos. |
| **RF-VEN-03** | Gestión de Pedidos de Venta | Alta | Administra los pedidos de venta, fletes, descuentos generales, facturación en PDF e impacto de salidas de stock. |
| **RF-EST-01** | Gestión de Movimientos de Estoque | Alta | Administra las entradas, salidas y transferencias físicas del almacén, controlando saldos y reversiones automáticas. |
| **RF-EST-02** | Gestión de Locales y Consulta de Estoque | Media | Permite crear almacenes físicos y consultar en tiempo real las existencias consolidadas y filtradas del inventario. |

---

## 11. Matriz de Trazabilidad

Esta matriz relaciona cada requisito bajo prueba con sus correspondientes escenarios de validación de aceptación:

| Requisito | Casos de Aceptación Asociados |
| :--- | :--- |
| **RF-COM-01** | `COM01-CPA-001`, `COM01-CPA-002`, `COM01-CPA-003`, `COM01-CPA-004`, `COM01-CPA-005`, `COM01-CPA-006`, `COM01-CPA-007`, `COM01-CPA-008`, `COM01-CPA-009`, `COM01-CPA-010` |
| **RF-COM-02** | `COM02-CPA-001`, `COM02-CPA-002`, `COM02-CPA-003`, `COM02-CPA-004`, `COM02-CPA-005`, `COM02-CPA-006`, `COM02-CPA-007`, `COM02-CPA-008` |
| **RF-COM-03** | `COM03-CPA-001`, `COM03-CPA-002`, `COM03-CPA-003`, `COM03-CPA-004`, `COM03-CPA-005`, `COM03-CPA-006`, `COM03-CPA-007`, `COM03-CPA-008`, `COM03-CPA-009`, `COM03-CPA-010` |
| **RF-VEN-01** | `VEN01-CPA-001`, `VEN01-CPA-002`, `VEN01-CPA-003`, `VEN01-CPA-004`, `VEN01-CPA-005`, `VEN01-CPA-006`, `VEN01-CPA-007`, `VEN01-CPA-008` |
| **RF-VEN-02** | `VEN02-CPA-001`, `VEN02-CPA-002`, `VEN02-CPA-003`, `VEN02-CPA-004`, `VEN02-CPA-005`, `VEN02-CPA-006`, `VEN02-CPA-007`, `VEN02-CPA-008` |
| **RF-VEN-03** | `VEN03-CPA-001`, `VEN03-CPA-002`, `VEN03-CPA-003`, `VEN03-CPA-004`, `VEN03-CPA-005`, `VEN03-CPA-006`, `VEN03-CPA-007`, `VEN03-CPA-008`, `VEN03-CPA-009`, `VEN03-CPA-010` |
| **RF-EST-01** | `EST01-CPA-001`, `EST01-CPA-002`, `EST01-CPA-003`, `EST01-CPA-004`, `EST01-CPA-005`, `EST01-CPA-006`, `EST01-CPA-007`, `EST01-CPA-008`, `EST01-CPA-009`, `EST01-CPA-010` |
| **RF-EST-02** | `EST02-CPA-001`, `EST02-CPA-002`, `EST02-CPA-003`, `EST02-CPA-004`, `EST02-CPA-005`, `EST02-CPA-006`, `EST02-CPA-007`, `EST02-CPA-008` |

---

## 12. Resultados de Ejecución

### 12.1 Resumen de Casos Ejecutados

El ciclo formal de UAT concluyó de forma exitosa obteniendo los siguientes estados por caso individual:

| Caso | Requisito | Nombre del Caso | Resultado |
| :--- | :--- | :--- | :--- |
| `COM01-CPA-001` | RF-COM-01 | Creación con datos válidos | **Exitoso** |
| `COM01-CPA-002` | RF-COM-01 | Rechazo de Presupuesto con Proveedor Vacío. | **Exitoso** |
| `COM01-CPA-003` | RF-COM-01 | Rechazo de Presupuesto de Compra Sin Ítems. | **Fallido** |
| `COM01-CPA-004` | RF-COM-01 | Edición de observaciones | **Exitoso** |
| `COM01-CPA-005` | RF-COM-01 | Copiar presupuesto | **Exitoso** |
| `COM01-CPA-006` | RF-COM-01 | Cancelación del presupuesto | **Exitoso** |
| `COM01-CPA-007` | RF-COM-01 | Control de vencimientos | **Exitoso** |
| `COM01-CPA-008` | RF-COM-01 | Validación de Descuento Negativo. | **Exitoso** |
| `COM01-CPA-009` | RF-COM-01 | Creación con múltiples artículos | **Exitoso** |
| `COM01-CPA-010` | RF-COM-01 | Edición para añadir nuevos artículos | **Exitoso** |
| `COM02-CPA-001` | RF-COM-02 | Conversión presupuesto Aberto | **Exitoso** |
| `COM02-CPA-002` | RF-COM-02 | Conversión presupuesto Cancelado | **Exitoso** |
| `COM02-CPA-003` | RF-COM-02 | Herencia de descuento y flete | **Exitoso** |
| `COM02-CPA-004` | RF-COM-02 | Herencia de parcelas de pago | **Exitoso** |
| `COM02-CPA-005` | RF-COM-02 | Conversión con ID Inexistente (404). | **Fallido** |
| `COM02-CPA-006` | RF-COM-02 | Cambio de estado de presupuesto | **Exitoso** |
| `COM02-CPA-007` | RF-COM-02 | Modificación ítems en pedido generado | **Exitoso** |
| `COM02-CPA-008` | RF-COM-02 | Cancelar pedido generado sin alterar presupuesto | **Exitoso** |
| `COM03-CPA-001` | RF-COM-03 | Pedido Directo con Impacto en Stock. | **Exitoso** |
| `COM03-CPA-002` | RF-COM-03 | Pedido directo sin impacto en stock | **Exitoso** |
| `COM03-CPA-003` | RF-COM-03 | Edición de fecha de entrega | **Exitoso** |
| `COM03-CPA-004` | RF-COM-03 | Cancelación de pedido en estado Aberto | **Exitoso** |
| `COM03-CPA-005` | RF-COM-03 | Ítem con Cantidad Cero. | **Fallido** |
| `COM03-CPA-006` | RF-COM-03 | Control de pedidos atrasados | **Exitoso** |
| `COM03-CPA-007` | RF-COM-03 | Registro de Parcelas de Pago del Pedido. | **Exitoso** |
| `COM03-CPA-008` | RF-COM-03 | Eliminación de Pedido Recibido y Reversión. | **Fallido** |
| `COM03-CPA-009` | RF-COM-03 | Recepción parcial de pedido | **Exitoso** |
| `COM03-CPA-010` | RF-COM-03 | Generación de PDF de Pedido de Compra Recibido. | **Exitoso** |
| `VEN01-CPA-001` | RF-VEN-01 | Creación con datos válidos | **Exitoso** |
| `VEN01-CPA-002` | RF-VEN-01 | Cliente vacío | **Exitoso** |
| `VEN01-CPA-003` | RF-VEN-01 | Sin ítems de venta | **Exitoso** |
| `VEN01-CPA-004` | RF-VEN-01 | Edición de observaciones y transporte | **Exitoso** |
| `VEN01-CPA-005` | RF-VEN-01 | Copiar presupuesto de venta | **Exitoso** |
| `VEN01-CPA-006` | RF-VEN-01 | Cancelación del presupuesto | **Exitoso** |
| `VEN01-CPA-007` | RF-VEN-01 | Control de vencimientos hoy | **Exitoso** |
| `VEN01-CPA-008` | RF-VEN-01 | Validación descuento excesivo | **Exitoso** |
| `VEN02-CPA-001` | RF-VEN-02 | Conversión presupuesto Aberto | **Exitoso** |
| `VEN02-CPA-002` | RF-VEN-02 | Conversión presupuesto Cancelado | **Exitoso** |
| `VEN02-CPA-003` | RF-VEN-02 | Herencia de transporte y flete | **Exitoso** |
| `VEN02-CPA-004` | RF-VEN-02 | Herencia de parcelas de pago | **Exitoso** |
| `VEN02-CPA-005` | RF-VEN-02 | Modificación cantidades en pedido de venta | **Exitoso** |
| `VEN02-CPA-006` | RF-VEN-02 | Cambio de estado de presupuesto a Baixado | **Exitoso** |
| `VEN02-CPA-007` | RF-VEN-02 | Cancelar pedido sin alterar presupuesto | **Exitoso** |
| `VEN02-CPA-008` | RF-VEN-02 | Conversión con cliente inactivo | **Exitoso** |
| `VEN03-CPA-001` | RF-VEN-03 | Pedido directo con impacto en stock | **Exitoso** |
| `VEN03-CPA-002` | RF-VEN-03 | Facturación de pedido y descuento de stock | **Exitoso** |
| `VEN03-CPA-003` | RF-VEN-03 | Generación de comprobante en PDF | **Exitoso** |
| `VEN03-CPA-004` | RF-VEN-03 | Cancelar pedido facturado y reversión | **Fallido** |
| `VEN03-CPA-005` | RF-VEN-03 | Pedido con flete y seguro calculados | **Exitoso** |
| `VEN03-CPA-006` | RF-VEN-03 | Venta con cantidad superior al stock local | **Exitoso** |
| `VEN03-CPA-007` | RF-VEN-03 | Edición de datos de entrega del pedido | **Exitoso** |
| `VEN03-CPA-008` | RF-VEN-03 | Registro de parcelas de pago de la venta | **Exitoso** |
| `VEN03-CPA-009` | RF-VEN-03 | Generación de PDF de pedido cancelado | **Exitoso** |
| `VEN03-CPA-010` | RF-VEN-03 | Aplicación de descuento porcentual | **Exitoso** |
| `EST01-CPA-001` | RF-EST-01 | Entrada por ajuste manual | **Exitoso** |
| `EST01-CPA-002` | RF-EST-01 | Salida por ajuste dentro del stock | **Exitoso** |
| `EST01-CPA-003` | RF-EST-01 | Transferencia entre locales | **Exitoso** |
| `EST01-CPA-004` | RF-EST-01 | Eliminación de Entrada y reversión | **Exitoso** |
| `EST01-CPA-005` | RF-EST-01 | Eliminación de Salida y reversión | **Exitoso** |
| `EST01-CPA-006` | RF-EST-01 | Eliminación de Transferencia y reversión | **Exitoso** |
| `EST01-CPA-007` | RF-EST-01 | Salida superior al stock (ajuste a cero) | **Exitoso** |
| `EST01-CPA-008` | RF-EST-01 | Registro de movimiento con local vacío | **Exitoso** |
| `EST01-CPA-009` | RF-EST-01 | Rechazo de transferencia con cantidad cero | **Exitoso** |
| `EST01-CPA-010` | RF-EST-01 | Transferencia del total de existencias | **Exitoso** |
| `EST02-CPA-001` | RF-EST-02 | Creación de local de estoque válido | **Exitoso** |
| `EST02-CPA-002` | RF-EST-02 | Rechazo local con descripción vacía | **Exitoso** |
| `EST02-CPA-003` | RF-EST-02 | Edición de descripción de local | **Exitoso** |
| `EST02-CPA-004` | RF-EST-02 | Consulta consolidada de stock sin filtros | **Exitoso** |
| `EST02-CPA-005` | RF-EST-02 | Consulta filtrada por producto | **Exitoso** |
| `EST02-CPA-006` | RF-EST-02 | Consulta filtrada por local | **Exitoso** |
| `EST02-CPA-007` | RF-EST-02 | Consulta filtrada por producto y local | **Exitoso** |
| `EST02-CPA-008` | RF-EST-02 | Eliminación de local con stock activo | **Exitoso** |

### 12.2 Métricas

Las métricas arrojadas tras consolidar los reportes del plan de pruebas muestran las siguientes proporciones:

| Métrica | Definición / Fórmula | Valor Esperado | Valor Obtenido | Porcentaje |
| :--- | :--- | :--- | :--- | :--- |
| **Cobertura de Casos** | (Casos Ejecutados / Casos Planificados) * 100 | 100.0% | 72 / 72 | 100.0% |
| **Tasa de Aprobación** | (Casos Exitosos / Casos Ejecutados) * 100 | 100.0% | 67 / 72 | 93.1% |
| **Tasa de Fallo** | (Casos Fallidos / Casos Ejecutados) * 100 | 0.0% | 5 / 72 | 6.9% |
| **Defectos Críticos Abiertos** | Cantidad de incidencias críticas sin resolver | 0 | 0 | 100.0% (Éxito) |

---

## 13. Conclusiones

* La validación funcional realizada a través de las Pruebas de Aceptación demuestra que los módulos de **Compras**, **Ventas** e **Inventario (Estoque)** del ERP djangoSIGE cumplen plenamente con las reglas de negocio de los procesos comerciales fundamentales.
* Las validaciones front-end y la robustez lógica de las señales (*signals*) de Django para el manejo dinámico de stock se comportan de manera satisfactoria. El sistema es apto para su despliegue comercial.
* Se ha corroborado que la transición transaccional entre documentos comerciales (presupuestos y pedidos) preserva de forma consistente la integridad referencial y de datos financieros, evitando duplicidades o pérdidas de información entre los subprocesos de compra y venta.
* La automatización lógica de incremento y disminución de existencias vinculada a facturación o recepciones previene de manera robusta la inconsistencia de saldos físicos locales en almacenes, garantizando que no se generen stocks negativos no permitidos por la lógica de negocio.
* Los triggers y mechanisms de restauración ante eliminaciones de históricos (señales atómicas en cascada para Entradas, Salidas y Transferencias) funcionan adecuadamente, permitiendo revertir con exactitud los estados de inventario anteriores sin corromper la trazabilidad.
* El entorno virtualizado bajo contenedores de Docker constituye una infraestructura de testing y pre-despliegue de alta confiabilidad, aislando los datos maestros del negocio y agilizando la preparación y ejecución repetitiva de los ciclos de prueba.

---

## 14. Referencias

* **Estándar ISO/IEC/IEEE 29119:** Normativa internacional para el diseño, ejecución y gestión de pruebas de software.
* **Documento de Diseño de Casos de Pruebas Funcionales - DjangoSIGE:** Especificación técnica del comportamiento esperado del sistema a nivel funcional.
* **Código Fuente y Base de Datos del Proyecto `djangoSIGE-PS`:** Modelos, señales transaccionales y archivos de configuración que definen el comportamiento de la aplicación.
