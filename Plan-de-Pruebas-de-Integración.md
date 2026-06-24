## DjangoSIGE - Plan de Pruebas de Integración

# 1. Introducción

Se describe la estrategia de pruebas para el sistema ERP DjangoSIGE-PS de los módulos de Compras, Inventario y Ventas. El objetivo es garantizar la calidad del software mediante la ejecución de pruebas unitarias durante el desarrollo y pruebas funcionales en un entorno controlado de aseguramiento de calidad.

# Control del Documento
| Identificador | Versión | Fecha | Autor(es) | Descripción de Cambios |
|---|---|---|---|---|
| DJS-PI-001 | 1.0 | 11/06/26 | ScorpionsDev | Creación inicial del Plan de Pruebas de Integración |
## 1.1 Alcance

### Módulo Compras
- Registro de órdenes de compra.
- Recepción de productos.
- Actualización de existencias.

### Módulo Inventario
- Consulta de stock.
- Movimientos de entrada y salida.
- Actualización automática de existencias.

### Módulo Ventas
- Registro de ventas.
- Validación de disponibilidad de productos.
- Descuento automático de stock.

### 1.1.1 Fuera del Alcance
Para este plan de pruebas de integración, **no** se evaluarán:
- Pruebas de estrés, carga o rendimiento de la base de datos PostgreSQL.
- Auditorías de seguridad o pruebas de penetración en los endpoints REST.
- Procesamiento real de facturación electrónica con entidades gubernamentales (se usarán mocks o stubs).

## 1.2 Referencias

- ISO/IEC/IEEE 29119
- IEEE 829 Standard for Software Test Documentation.
- ISTQB Foundation Level Syllabus.
- Documentación de DjangoSIGE.
- Repositorio GitHub DjangoSIGE-PS.

## 1.3 Glosario

| Término | Definición |
|----------|------------|
| DEV | Entorno de Desarrollo |
| QA | Quality Assurance |
| Integration Testing | Tipo de prueba enfocada en verificar el correcto ensamblaje y comunicación entre múltiples componentes o módulos de software |
| Caso de Prueba | Conjunto de condiciones para validar una funcionalidad |
| Cobertura | Porcentaje de código o funcionalidades evaluadas |
| Defecto | Error identificado durante las pruebas |
| Stock | Cantidad disponible de un producto |

---

# 2. Contexto y Arquitectura de Entornos

## 2.1 Entorno de Desarrollo (DEV)

Entornos para implementar nuevas funcionalidades y ejecutar pruebas unitarias.

### Características

- Python 3.x
- Django Framework
- SQLite
- Git y GitHub
- Ejecución local

### Objetivo

Detectar defectos en componentes individuales antes de la integración.

## 2.2 Entorno de Pruebas (QA Controlado)

Entorno destinado a la ejecución de pruebas funcionales e integración.

### Características

- Base de datos independiente.
- Datos de prueba controlados.
- Configuración similar a producción.
- Acceso restringido para evaluadores.

### Objetivo

Validar el comportamiento del sistema desde la perspectiva del usuario final.

---

# 3. Requisitos del Entorno y Herramientas

## 3.1 Requisitos de Software (Stack Tecnológico)

| Componente | Tecnología |
|------------|------------|
| Backend | Django |
| Lenguaje | Python |
| Base de Datos | SQLite |
| Control de Versiones | Git |
| Sistema Operativo | Windows / Linux |

## 3.2 Requisitos de Hardware y Navegadores

### Hardware

- Procesador Intel Core i5 o superior.
- 8 GB RAM mínimo.
- 20 GB de espacio disponible.

### Navegadores

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.

## 3.3 Herramientas de Testing

| Herramienta | Uso |
|------------|-----|
| unittest | Pruebas unitarias |
| Django Test Framework | Validación de modelos y vistas |
| Coverage.py | Medición de cobertura |
| PostgreSQL | Base de datos de pruebas |
| GitHub | Gestión de incidencias |

## 3.4 Entregables de Prueba
Al finalizar la ejecución de este plan, se generarán los siguientes artefactos:
- **Test Logs (Registros de Prueba):** Evidencia de la ejecución automatizada y manual.
- **Test Incident Reports (Reportes de Defectos):** Documentación detallada de cualquier fallo sistémico o de código-nivel encontrado, rastreado a través de GitHub Issues.
- **Test Summary Report (Informe Resumen):** Documento final con métricas de cobertura y recomendación de paso a producción.

---

# 4. Estrategia de Pruebas Integrales (Fase DEV y QA)

## 4.1 Objetivo de las Pruebas Integrales

Verificar que los módulos de **Compras**, **Inventario** y **Ventas** interactúan correctamente entre sí, garantizando:

- Integridad de los datos.
- Consistencia del stock.
- Correcta propagación de cambios entre módulos.
- Trazabilidad de movimientos de inventario.
- Cumplimiento de los procesos de negocio del ERP.

## 4.2 Flujos de Negocio Evaluados

### Flujo 1: Compra → Inventario

```text
Proveedor
   ↓
Compra
   ↓
Inventario
```

**Validaciones:**

- Registro correcto de la compra.
- Actualización automática del stock.
- Registro del movimiento de entrada.
- Persistencia correcta de los datos.

---

### Flujo 2: Inventario → Venta

```text
Inventario
    ↓
Venta
```

**Validaciones:**

- Consulta correcta del stock disponible.
- Descuento automático de existencias.
- Registro del movimiento de salida.
- Actualización inmediata del inventario.

---

### Flujo 3: Compra → Inventario → Venta

```text
Compra
   ↓
Inventario
   ↓
Venta
```

**Validaciones:**

- Disponibilidad inmediata del producto comprado.
- Actualización correcta del stock.
- Consistencia del inventario después de la venta.
- Integridad de las transacciones realizadas.

## 4.3 Integraciones a Evaluar

| ID | Integración |
|----|-------------|
| INT-01 | Compras ↔ Inventario |
| INT-02 | Inventario ↔ Ventas |
| INT-03 | Compras ↔ Inventario ↔ Ventas |

## 4.4 Cobertura de Integración

Se considerará aceptable cuando:

- El 100% de las interfaces entre módulos hayan sido evaluadas.
- El 100% de los flujos críticos hayan sido ejecutados.
- No existan errores críticos de integración.
- La consistencia de inventario sea correcta en todos los escenarios evaluados.

---

# 5. Estrategia de Pruebas Integrales (Fase QA)

## 5.1 Enfoques y Técnicas de Integración Utilizadas

Para garantizar una evaluación rigurosa de las interfaces entre los módulos de DjangoSIGE, se aplicarán las siguientes técnicas de diseño y estrategias de integración basadas en los lineamientos del ISTQB:

### 5.1.1 Estrategia de Integración Incremental (Bottom-Up)
Se probarán primero las integraciones de los componentes de nivel inferior (ej. el registro base en `apps/cadastro` y la base de datos de `apps/estoque`) antes de integrarlos con los módulos transaccionales de nivel superior (como `apps/vendas` o `apps/fiscal`). Esto aísla los fallos de dependencia.

### 5.1.2 Pruebas de Interfaces y Comunicación (Interface Testing)
Técnica central para evaluar el paso de parámetros, mensajes y llamadas a funciones entre submódulos. 
* **Validación de Señales (Django Signals):** Verificación de que las señales `post_save` o `pre_delete` de un modelo disparen correctamente las acciones en otro (ej. al guardar un `PedidoVenda`, se emite la señal al inventario).
* **Contratos de Datos:** Validación de las respuestas JSON en los endpoints AJAX internos utilizados entre pantallas.

### 5.1.3 Pruebas de Flujo de Datos (Data Flow Testing)
Análisis del ciclo de vida de las variables a través de los límites de los módulos. Se verificará que las estructuras de datos (como el ID del producto y la cantidad) se definan en el módulo de Compras, se utilicen en Inventario y se eliminen/persistan correctamente en la base de datos sin corrupción de tipos de datos.

### 5.1.4 Pruebas de Transición de Estado (State Transition Testing)
Dado que los documentos del ERP cambian de estado, esta técnica modela y evalúa las transiciones legales e ilegales entre módulos.
* *Ejemplo:* Un `OrcamentoCompra` (Estado: Pendiente) en el módulo de Compras transiciona a `PedidoCompra` (Estado: Aprobado), lo que debe alterar el estado de disponibilidad en el módulo de Inventario.

### 5.1.5 Manejo de Errores e Inyección de Fallos en Interfaces
Técnica para evaluar la robustez de la integración. Consiste en simular respuestas tardías, caídas temporales de la base de datos o envíos de diccionarios Python corruptos entre las vistas de Ventas y el procesador Fiscal para garantizar que la transacción se revierta (Rollback transaccional) y no genere inventario fantasma.

---

## 5.2 Escenarios Integrales Evaluados

### PI-01: Integración POST (Compras) a ORM (Inventario)
**Módulos involucrados:** `apps/compras` y `apps/estoque`
**Técnica:** Data Flow Testing / Interface Testing

**Precondiciones (Test Setup):**
- Inyección de Fixture `produto_base.json` en la BD SQLite de prueba.
- Autenticación mediante token JWT o sesión activa generada por el `Django Test Client`.

**Pasos de Integración:**
1. Ejecutar petición `POST` al endpoint `/compras/editarpedidocompra/<id>/` con un payload JSON que contenga `{"quantidade": 20, "produto_id": 1}`.
2. Interceptar la señal (Signal) `post_save` del modelo `PedidoCompra`.
3. Consultar la tabla `MovimentoEstoque` vía ORM de Django para verificar la instanciación del registro.

**Resultado esperado:**
- Código HTTP 200/302 en la respuesta de la vista.
- El ORM devuelve `MovimentoEstoque.objects.filter(produto_id=1).count() == 1`.
- El campo `saldo_atual` del modelo `Produto` se actualiza a `+20`.

Aquí tienes la reestructuración completa de los escenarios **PI-02 al PI-07** transformados bajo el estándar **ISO/IEC/IEEE 29119** y adaptados rigurosamente a la arquitectura técnica real de Django (vistas de prueba, ORM, HTTP Client y aserciones de backend).

Puedes reemplazar directamente tu sección de escenarios en la Wiki con este bloque de Markdown de nivel técnico:

---

### PI-02: Integración POST (Ventas) a ORM (Inventario)

* **Módulos involucrados:** `apps/vendas` y `apps/estoque`
* **Técnica:** Data Flow Testing / Interface Testing

**Precondiciones (Test Setup):**

* Autenticación activa mediante `self.client.login()` en el entorno de pruebas.
* Producto cargado en base de datos con un registro previo en `ItensNotaFiscal` o una entrada de stock artificial que garantice un saldo inicial de `50` unidades.

**Pasos de Integración:**

1. Ejecutar una petición `POST` al endpoint `/vendas/editarpedidovenda/<id>/` inyectando un payload JSON/Multipart que represente los detalles del ítem: `{"quantidade": 10, "produto_id": self.produto.id}`.
2. Evaluar la respuesta HTTP de la vista `EditarPedidoVendaView`.
3. Interceptar la persistencia del modelo `MovimentoEstoque`.

**Resultado esperado:**

* Retorno de código de estado HTTP `200` o redirección controlada `302`.
* El ORM confirma la creación del registro de salida: `MovimentoEstoque.objects.filter(produto=self.produto, tipo_movimento='S').exists()` devuelve `True`.
* El método de consulta balanceada en el modelo de inventario refleja de forma inmediata la sustracción exacta del stock (`saldo_atual == 40`).

---

### PI-03: Inyección de Excepciones de Negocio (Venta con Stock Insuficiente)

* **Módulos involucrados:** `apps/vendas` y `apps/estoque`
* **Técnica:** Manejo de Errores e Inyección de Fallos en Interfaces

**Precondiciones (Test Setup):**

* Producto registrado en el sistema cuyo saldo total acumulado en `MovimentoEstoque` sea exactamente `5` unidades.

**Pasos de Integración:**

1. Utilizar el `Django Test Client` para enviar un flujo de datos anómalo simulando una orden de compra mediante un `POST` a `/vendas/editarpedidovenda/<id>/` con un valor de `{"quantidade": 30, "produto_id": self.produto.id}`.
2. Evaluar el comportamiento de validación del formulario intermodular de Django (`form.is_valid()`).

**Resultado esperado:**

* La petición no corrompe la persistencia: la transacción en la interfaz no procesa el almacenamiento.
* El contexto de la respuesta (`response.context['form']`) contiene un error de validación específico adjunto al campo o una alerta controlada renderizada mediante `form_error_alert.html`.
* Al realizar un conteo mediante el ORM, las existencias en inventario permanecen intactas (`saldo_atual == 5`).

---

### PI-04: Prueba End-to-End Automatizada de Lógica Secuencial (Compra a Venta)

* **Módulos involucrados:** `apps/compras`, `apps/estoque` y `apps/vendas`
* **Técnica:** Estrategia de Integración Incremental (Bottom-Up)

**Precondiciones (Test Setup):**

* Aislamiento total de entorno mediante `django.test.TestCase`. Producto inicializado con existencias netas en `0`.

**Pasos de Integración:**

1. Ejecutar un `POST` transaccional a `/compras/editarpedidocompra/<id>/` con un payload de entrada de `100` unidades para abastecer el almacén local.
2. Invocar mediante el ORM la actualización inmediata del inventario para simular la confirmación física del almacén.
3. Sin reiniciar el entorno, procesar una petición `POST` a `/vendas/editarpedidovenda/<id>/` solicitando la salida de `30` unidades hacia un cliente.
4. Ejecutar una consulta agregada (`Sum`) sobre la base de datos SQLite/PostgreSQL de pruebas.

**Resultado esperado:**

* Ambas peticiones HTTP se resuelven con éxito (`status_code == 200` o `302`).
* El cálculo en base de datos no genera inconsistencias matemáticas. El balance final auditado mediante `Produto.objects.get(id=self.produto.id)` cumple estrictamente la aserción: `assertEqual(stock_final, 70)`.

---

### PI-05: Stress Testing de Interfaces Concurrentes (Múltiples Movimientos Coexistentes)

* **Módulos involucrados:** `apps/compras`, `apps/estoque` y `apps/vendas`
* **Técnica:** Pruebas de Transición de Estado / Contratos de Datos

**Precondiciones (Test Setup):**

* Entorno multiusuario simulado por hilos de ejecución o llamadas iterativas encadenadas en un bucle secuencial cerrado de pruebas sobre el cliente HTTP.

**Pasos de Integración:**

1. Ejecutar dos llamadas estricto `POST` secuenciales de compra (`+50` y `+30` unidades).
2. Ejecutar dos llamadas consecutivas de procesamiento de salida por ventas (`-20` y `-10` unidades).
3. Validar de forma acumulativa la integridad referencial en la base de datos a través del ciclo de vida de los estados del objeto.

**Resultado esperado:**

* Todos los estados intermedios del documento transicionan correctamente sin bloquear hilos de la base de datos.
* La aserción matemática se ejecuta sin desviaciones contables utilizando la fórmula de validación transaccional:

$$\text{Stock Final} = \text{Stock Inicial (0)} + \text{Entradas (80)} - \text{Salidas (30)} = 50$$



---

### PI-06: Verificación de Integridad de Datos e Historial (Trazabilidad Transaccional)

* **Módulos involucrados:** `apps/compras`, `apps/estoque` y `apps/vendas`
* **Técnica:** Pruebas de Flujo de Datos (Data Flow Testing)

**Precondiciones (Test Setup):**

* Sesión con privilegios administrativos completa para interactuar con los listados de auditoría del sistema ERP.

**Pasos de Integración:**

1. Generar registros de prueba distribuidos interactuando asíncronamente con las vistas de compras y ventas.
2. Realizar una petición de lectura analítica `GET` al endpoint centralizado del historial de movimientos de inventario en `/estoque/movimentacao/` (o la tabla equivalente mapeada por `MovimentoEstoque`).

**Resultado esperado:**

* El queryset devuelto mapea con total precisión los identificadores de origen (UUIDs o IDs correlativos de las transacciones de compra y venta).
* No se detectan registros huerfanos, campos nulos no permitidos (`IntegrityError`) o duplicación anómala de claves primarias. Cada acción genera exactamente un movimiento físico en el libro contable digital.

---

### PI-07: Tolerancia a Fallos y Atomicidad (Rollback ante Fallos en Interfaces)

* **Módulos involucrados:** `apps/compras` y `apps/estoque`
* **Técnica:** Manejo de Errores e Inyección de Fallos en Interfaces

**Precondiciones (Test Setup):**

* Forzar la interrupción o mockear una excepción de base de datos (`django.db.DatabaseError`) en medio del ciclo de persistencia del modelo transaccional.

**Pasos de Integración:**

1. Iniciar el envío de un formulario de compra completo.
2. Inyectar un fallo simulado en la interfaz que conecta la vista con el motor ORM justo después de crear la cabecera del pedido pero antes de instanciar los cambios en las filas físicas del inventario (`MovimentoEstoque`).
3. Verificar el estado de aislamiento de los datos.

**Resultado esperado:**

* El middleware de gestión transaccional de Django intercepta el fallo crítico de ejecución de código.
* Se ejecuta un **Rollback** automático total de la base de datos. Ningún registro parcial fragmentado (datos basura) se almacena permanentemente, garantizando que el inventario mantenga su consistencia original previa al fallo.

---

# 6. Métricas de Calidad y Cobertura

| Métrica | Objetivo |
|----------|----------|
| Flujos integrales ejecutados | 100% |
| Integraciones cubiertas | 100% |
| Casos ejecutados | 100% |
| Casos aprobados | ≥ 95% |
| Defectos críticos abiertos | 0 |
| Consistencia de inventario | 100% |
| Tasa de éxito de integración | ≥ 95% |

## 6.1 Matriz de Trazabilidad de Requisitos (RTM)
Se mantendrá una trazabilidad bidireccional entre los requisitos del sistema y los casos de prueba integrales (PI-01 a PI-07). Ningún caso de prueba será ejecutado si no está vinculado a una historia de usuario o requisito de negocio validado en la fase de ingeniería de requisitos.

---

# 7. Gestión de Defectos y Criterios de Suspensión

## 7.1 Criterios de Suspensión de Pruebas en QA

Las pruebas serán suspendidas cuando:

- El sistema no permita registrar compras.
- El sistema no permita registrar ventas.
- Existan errores críticos en la base de datos.
- Se detecte pérdida de información.
- El entorno QA no esté disponible.

## 7.2 Criterios de Reanudación

Las pruebas se reanudarán cuando:

- Los defectos críticos hayan sido corregidos.
- La base de datos sea restaurada.
- El entorno QA esté operativo.
- Se valide nuevamente la estabilidad del sistema.

---

# 8. Registro de Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|----------|-------------|----------|------------|
| Actualización incorrecta de stock | Media | Alta | Validar movimientos |
| Duplicidad de compras | Baja | Alta | Restricciones de negocio |
| Ventas sin stock | Media | Alta | Validaciones automáticas |
| Pérdida de datos | Baja | Muy Alta | Copias de seguridad |
| Errores de integración | Media | Alta | Pruebas continuas |
| Inconsistencia de inventario | Media | Alta | Auditoría de movimientos |

---

# Aprobación del Plan

Este plan será considerado aprobado cuando:

- Todos los escenarios definidos hayan sido ejecutados.
- Los criterios de calidad establecidos hayan sido cumplidos.
- No existan defectos críticos pendientes de resolución.
- El porcentaje mínimo de aprobación sea igual o superior al 95%.