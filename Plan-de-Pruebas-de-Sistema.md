# Plan de Pruebas de Sistema
## Módulos: Compras, Ventas y Estoque (Inventario) — Sistema djangosige

## 1. Introducción

djangosige es un sistema de gestión empresarial (ERP) desarrollado en Django que administra los procesos comerciales de una empresa. Este plan de pruebas cubre tres módulos centrales y fuertemente interrelacionados:

- **Compras**: gestión de presupuestos y pedidos de compra a fornecedores, con conversión de presupuesto a pedido y recepción de mercadería.
- **Ventas**: gestión de presupuestos y pedidos de venta a clientes, condiciones de pago y cálculo de impuestos de venta (ICMS/ICMS-ST/IPI/FCP).
- **Estoque (Inventario)**: gestión de locales de estoque y de los movimientos de entrada, salida y transferencia, con actualización automática de existencias.

Los tres módulos comparten un ciclo de negocio: una compra recibida genera una **entrada** de estoque; una venta despachada genera una **salida** de estoque; y el estoque puede moverse internamente mediante **transferencias** entre locales. Por esta razón, además de pruebas funcionales por módulo, este plan incluye pruebas de integración entre Compras–Estoque y Ventas–Estoque.

Este documento fue elaborado revisando directamente el código fuente disponible (modelos, formularios y rutas URL) de los tres módulos, por lo que los casos de prueba reflejan reglas de negocio reales identificadas en la implementación: cálculo de descuentos por valor fijo o porcentaje, cálculo de impuestos por ítem, estados de presupuestos y pedidos, señal de reversión de estoque al eliminar movimientos, y restricciones de integridad referencial, entre otras.

---

## 2. Objetivos

### 2.1 Objetivo general
Verificar que los módulos de Compras, Ventas y Estoque del sistema djangosige cumplan con los requisitos funcionales definidos, garantizando la correcta gestión de presupuestos, pedidos, movimientos de estoque y sus respectivos cálculos e integraciones, antes de su paso a producción.

### 2.2 Objetivos específicos
- Validar los flujos completos de presupuesto → pedido → recepción/despacho en Compras y Ventas.
- Verificar la correcta gestión de los movimientos de estoque (entrada, salida y transferencia) y su impacto sobre las existencias.
- Validar las reglas de cálculo de descuentos (valor fijo vs. porcentual) e impuestos (ICMS, IPI, ICMS-ST, FCP) en los ítems de compra y venta.
- Confirmar que las transiciones de estado (Aberto, Realizado, Cancelado, Recebido, etc.) se comporten según lo esperado y de forma consistente.
- Verificar la actualización automática del stock (`estoque_atual`) ante el alta y la eliminación de movimientos de estoque.
- Identificar defectos, inconsistencias de datos o vacíos de validación antes de la liberación del sistema.
- Validar las restricciones de integridad referencial (por ejemplo, locales de estoque protegidos contra eliminación si están en uso).

---

## 3. Alcance

### 3.1 Requisitos funcionales cubiertos

| Código | Módulo | Nombre del Requisito / Proceso | Prioridad |
| :--- | :--- | :--- | :--- |
| RF-COM-01 | Compras | Gestión de Presupuesto de Compra | Alta |
| RF-COM-02 | Compras | Conversión de Presupuesto a Pedido | Alta |
| RF-COM-03 | Compras | Gestión de Pedidos de Compra | Alta |
| RF-VEN-01 | Ventas | Gestión de Presupuesto de Venta | Alta |
| RF-VEN-02 | Ventas | Conversión de Presupuesto a Pedido de Venta | Alta |
| RF-VEN-03 | Ventas | Gestión de Pedidos de Venta | Alta |
| RF-EST-01 | Estoque | Gestión de Movimientos de Estoque (Entrada, Salida, Transferencia) | Alta |
| RF-EST-02 | Estoque | Gestión de Locales y Consulta de Estoque | Media |

### 3.2 Dentro del alcance
- Pruebas funcionales de los tres módulos a nivel de sistema (caja negra), incluyendo formularios, listados, filtros, generación de PDF y endpoints AJAX de consulta (`infocompra`, `infovenda`, `infocondpagamento`).
- Pruebas de las reglas de cálculo incluidas en la gestión de presupuestos y pedidos (descuentos, impuestos, totales, rateo de costos).
- Pruebas de transición de estados de presupuestos y pedidos.
- Pruebas de integración entre Compras–Estoque y Ventas–Estoque.
- Pruebas de validación de datos (campos obligatorios, valores mínimos/no negativos, formatos de fecha y decimal).
- Pruebas de integridad referencial relacionadas con `LocalEstoque` (`on_delete=PROTECT`).

### 3.3 Fuera del alcance
- Pruebas unitarias de código (responsabilidad del equipo de desarrollo).
- Pruebas de carga, estrés y rendimiento.
- Pruebas de penetración / seguridad ofensiva.
- Módulos no provistos para este ciclo: Cadastro (Produto, Cliente, Fornecedor), autenticación y permisos de usuario, importación/exportación de XML de NF-e, módulo financiero/caja.
- Compatibilidad exhaustiva multi-navegador/multi-dispositivo (se valida solo en el navegador definido en el ambiente de pruebas).
- Localización en idiomas distintos a pt-BR, configurados en el sistema.

---

## 4. Módulos a probar

| Módulo | Funcionalidad | Vistas / Rutas relacionadas (referencia en `urls.py`) |
| :--- | :--- | :--- |
| **Compras** | Presupuestos de compra: alta, edición, listado, vencidos, vencen hoy, cancelar, copiar, generar PDF | `orcamentocompra/adicionar`, `/listaorcamentocompra`, `/editar`, `/vencidos`, `/hoje`, `cancelarorcamentocompra`, `copiarorcamentocompra`, `gerarpdforcamentocompra` |
| **Compras** | Pedidos de compra: alta, edición, listado, atrasados, entrega hoy, cancelar, copiar, recibir, generar PDF, generar desde presupuesto | `pedidocompra/adicionar`, `/listapedidocompra`, `/editar`, `/atrasados`, `/hoje`, `cancelarpedidocompra`, `copiarpedidocompra`, `receberpedidocompra`, `gerarpedidocompra`, `gerarpdfpedidocompra` |
| **Compras** | Consulta AJAX de datos de compra | `infocompra/` |
| **Ventas** | Presupuestos de venta: alta, edición, listado, vencidos, vencen hoy, cancelar, copiar, generar PDF | `orcamentovenda/adicionar`, `/listaorcamentovenda`, `/editar`, `/vencidos`, `/hoje`, `cancelarorcamentovenda`, `copiarorcamentovenda`, `gerarpdforcamentovenda` |
| **Ventas** | Pedidos de venta: alta, edición, listado, atrasados, entrega hoy, cancelar, copiar, generar desde presupuesto, generar PDF | `pedidovenda/adicionar`, `/listapedidovenda`, `/editar`, `/atrasados`, `/hoje`, `cancelarpedidovenda`, `copiarpedidovenda`, `gerarpedidovenda`, `gerarpdfpedidovenda` |
| **Ventas** | Condiciones de pago: alta, edición, listado | `pagamento/adicionar`, `/listacondicaopagamento`, `/editar` |
| **Ventas** | Consultas AJAX | `infovenda/`, `infocondpagamento/` |
| **Estoque** | Locales de estoque: alta, edición, listado | `local/saida/adicionar`, `local/listalocal`, `local/editar` |
| **Estoque** | Consulta de estoque (existencias actuales) | `consultaestoque/` |
| **Estoque** | Movimientos: listado general, entradas, salidas, transferencias (alta, listado, detalle) | `movimentos/`, `movimento/adicionarentrada`, `/listaentradas`, `/editarentrada`, `movimento/adicionarsaida`, `/listasaidas`, `/editarsaida`, `movimento/adicionartransferencia`, `/listatransferencias`, `/editartransferencia` |

---

## 5. Estrategia de pruebas

Se aplicará una estrategia de pruebas funcionales de sistema, ejecutadas principalmente bajo el enfoque de **caja negra**, complementada con pruebas de **caja gris** en los puntos donde se conoce la lógica de negocio interna (cálculo de impuestos, señal de reversión de estoque), dado que esa información permite diseñar casos de prueba más efectivos.

Tipos de prueba a aplicar:

1. **Pruebas funcionales**: validan que cada funcionalidad (CRUD, listados, filtros, generación de PDF) se comporte según lo especificado.
2. **Pruebas de reglas de negocio / cálculo**: validan fórmulas de descuento, impuestos, totales y rateo de costos.
3. **Pruebas de transición de estados**: validan los cambios de estado de Presupuestos y Pedidos (Aberto → Realizado/Cancelado; Aberto → Recebido/Cancelado/Importado).
4. **Pruebas de integración**: validan el flujo cruzado Compras→Estoque y Ventas→Estoque.
5. **Pruebas de validación de datos**: campos obligatorios, valores no negativos, formatos de fecha/decimal.
6. **Pruebas de integridad referencial**: eliminación de locales de estoque referenciados (`on_delete=PROTECT`).
7. **Pruebas de regresión**: reejecución de casos críticos tras la corrección de defectos.
8. **Pruebas exploratorias**: enfocadas en zonas de riesgo identificadas en el código (ver sección 11).

No se incluyen pruebas unitarias automatizadas a nivel de código; el alcance es de sistema/funcional sobre el ambiente desplegado.

---

## 6. Técnicas a utilizar

| Técnica | Aplicación en este proyecto |
| :--- | :--- |
| **Partición de equivalencia** | Clases válidas e inválidas para campos como cantidad, valor unitario y descuento (positivos vs. negativos); fechas (pasadas, futuras, hoy). |
| **Análisis de valores límite** | Descuento = 0 y valor máximo; fecha de vencimiento exactamente igual a "hoy"; `MinValueValidator(0)` en campos decimales. |
| **Pruebas basadas en transición de estados** | Presupuesto de Compra/Venta: `Aberto → Realizado / Cancelado`. Pedido de Compra: `Aberto → Realizado / Cancelado / Recebido / Importado por XML`. Pedido de Venta: `Aberto → Realizado / Cancelado`. |
| **Tablas de decisión** | Cálculo de `subtotal` según `tipo_desconto` (0 = valor fijo, 1 = porcentual) combinado con presencia/ausencia de impuestos (ICMS, IPI, ICMS-ST, FCP). |
| **Casos de uso / flujos de negocio** | Flujo completo presupuesto → pedido → recepción/despacho → impacto en estoque. |
| **Pruebas de caja negra** | Sobre formularios, listados y generación de reportes PDF. |
| **Pruebas de caja gris** | Sobre la señal `pre_delete` de reversión de estoque y sobre el cálculo interno de impuestos, donde se conoce la lógica del código fuente. |
| **Pruebas exploratorias dirigidas por riesgo** | Sobre los puntos señalados en la sección 11 (Riesgos), como la reversión de stock en transferencias y el manejo de productos sin control de estoque. |

---

## 7. Casos de prueba

A continuación se presenta el catálogo completo de casos de prueba a nivel de sistema. Para la ejecución formal se recomienda expandir cada caso en una ficha detallada con precondiciones, datos de prueba, pasos numerados, resultado esperado y postcondiciones. En el **Anexo A** se incluyen dos ejemplos de ese nivel de detalle como plantilla.

### 7.1 Módulo Compras

#### RF-COM-01 — Gestión de Presupuesto de Compra

| ID | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| CP-COM-01 | Crear presupuesto de compra con todos los datos obligatorios (fornecedor, fecha de emisión, al menos un ítem) | Funcional | Alta | El registro se crea con estado inicial "Aberto" y `valor_total` calculado correctamente. |
| CP-COM-02 | Crear presupuesto de compra sin seleccionar fornecedor | Validación | Alta | El sistema rechaza el guardado e indica el campo obligatorio. |
| CP-COM-03 | Crear presupuesto de compra sin agregar ningún ítem | Validación | Media | El sistema rechaza el guardado o advierte que no hay ítems. |
| CP-COM-04 | Editar un presupuesto existente (fecha de vencimiento, descuento, observaciones) | Funcional | Alta | Los cambios se guardan y se reflejan en el listado y el detalle. |
| CP-COM-05 | Agregar ítem con descuento tipo **valor fijo** y verificar el subtotal | Funcional | Alta | `subtotal = (cantidad × valor_unit) − desconto`; el total de la compra se actualiza. |
| CP-COM-06 | Agregar ítem con descuento tipo **porcentual** y verificar el total sin descuento | Funcional | Alta | `total_sem_desconto = (subtotal × 100) / (100 − desconto)`, consistente con el porcentaje aplicado. |
| CP-COM-07 | Ingresar valores negativos en cantidad, valor unitario o descuento de un ítem | Validación | Alta | El sistema rechaza el valor (`MinValueValidator(0)`). |
| CP-COM-08 | Enviar el formulario dejando una fila de ítem sin producto seleccionado | Validación | Media | La fila vacía se descarta; no se genera un ítem inválido. |
| CP-COM-09 | Listar presupuestos de compra **vencidos** (vencimiento anterior a hoy) | Funcional | Media | Solo se listan los presupuestos con `data_vencimento` anterior a la fecha actual. |
| CP-COM-10 | Listar presupuestos de compra con vencimiento **igual a hoy** | Funcional | Media | Solo se listan los presupuestos con vencimiento igual a la fecha actual. |
| CP-COM-11 | Generar PDF de un presupuesto de compra | Funcional | Media | Se genera un PDF descargable con los datos del presupuesto y sus ítems. |
| CP-COM-12 | Cancelar un presupuesto de compra en estado "Aberto" | Funcional | Alta | El estado cambia a "Cancelado"; no puede convertirse en pedido. |
| CP-COM-13 | Copiar un presupuesto cancelado o realizado | Funcional | Media | Se crea un nuevo presupuesto en estado "Aberto" con los mismos ítems y datos base. |
| CP-COM-14 | Registrar y eliminar parcelas de pago de un presupuesto (formset de pagamento) | Funcional | Media | Las parcelas se agregan y eliminan correctamente, quedando asociadas al presupuesto. |

#### RF-COM-02 — Conversión de Presupuesto a Pedido

| ID | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| CP-COM-15 | Generar un pedido de compra a partir de un presupuesto vigente | Funcional | Alta | Se crea un `PedidoCompra` enlazado al presupuesto de origen, con los mismos ítems y totales. El presupuesto pasa a estado "Realizado". |
| CP-COM-16 | Intentar generar un pedido desde un presupuesto **ya cancelado** | Validación | Alta | El sistema bloquea la conversión; no se crea el pedido. |
| CP-COM-17 | Verificar que el pedido generado desde presupuesto conserva el campo `orcamento` enlazado correctamente | Funcional | Alta | El `PedidoCompra.orcamento` apunta al presupuesto de origen; el campo se muestra deshabilitado en el formulario. |

#### RF-COM-03 — Gestión de Pedidos de Compra

| ID | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| CP-COM-18 | Crear un pedido de compra directo, sin presupuesto de origen | Funcional | Alta | El pedido se crea con `orcamento` vacío/nulo. |
| CP-COM-19 | Editar un pedido y verificar que los campos "status" y "orçamento" permanecen deshabilitados | Funcional | Media | Ambos campos se muestran pero no son editables desde el formulario (`disabled`). |
| CP-COM-20 | Listar pedidos de compra **atrasados** (entrega vencida, pendiente de recepción) | Funcional | Media | Solo se listan los pedidos con `data_entrega` anterior a hoy y sin estado "Recebido". |
| CP-COM-21 | Listar pedidos de compra con entrega programada para **hoy** | Funcional | Media | Solo se listan los pedidos con `data_entrega` igual a hoy. |
| CP-COM-22 | Generar PDF de un pedido de compra | Funcional | Media | PDF generado con datos e ítems correctos. |
| CP-COM-23 | Cancelar un pedido de compra en estado "Aberto" | Funcional | Alta | El estado cambia a "Cancelado". |
| CP-COM-24 | Copiar un pedido cancelado o realizado | Funcional | Media | Se crea un nuevo pedido en estado "Aberto" con los mismos ítems y datos base. |
| CP-COM-25 | Recibir un pedido de compra con `movimentar_estoque = True` | Funcional | Alta | El estado cambia a "Recebido"; se genera automáticamente una Entrada de Estoque con los ítems del pedido, incrementando el `estoque_atual` de cada producto en el local de destino. |
| CP-COM-26 | Recibir un pedido de compra con `movimentar_estoque = False` | Funcional | Alta | El estado cambia a "Recebido" pero **no** se genera movimiento de estoque. |
| CP-COM-27 | Consultar el endpoint AJAX `infocompra` con una compra existente | Funcional | Media | Retorna los datos de la compra de forma consistente con el registro almacenado. |

---

### 7.2 Módulo Ventas

#### RF-VEN-01 — Gestión de Presupuesto de Venta

| ID | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| CP-VEN-01 | Crear presupuesto de venta con todos los datos obligatorios (cliente, fecha de emisión, al menos un ítem) | Funcional | Alta | El registro se crea con estado inicial "Aberto" y `valor_total` calculado. |
| CP-VEN-02 | Crear presupuesto de venta sin seleccionar cliente | Validación | Alta | El sistema rechaza el guardado e indica el campo obligatorio. |
| CP-VEN-03 | Crear presupuesto de venta sin agregar ningún ítem | Validación | Media | El sistema rechaza el guardado o advierte que no hay ítems. |
| CP-VEN-04 | Editar un presupuesto de venta existente | Funcional | Alta | Los cambios se guardan y se reflejan en el listado y el detalle. |
| CP-VEN-05 | Agregar ítem con descuento tipo **valor fijo** y verificar subtotal e impuestos | Funcional | Alta | El subtotal y los campos de ICMS, IPI, ICMS-ST y FCP se calculan conforme a los porcentajes ingresados. |
| CP-VEN-06 | Agregar ítem con descuento tipo **porcentual** y verificar el total sin descuento | Funcional | Alta | La lógica de porcentaje es consistente con `total_sem_desconto = (subtotal × 100) / (100 − desconto)`. |
| CP-VEN-07 | Verificar el rateo de frete, despesas y seguro entre varios ítems | Funcional | Media | La suma de `valor_rateio_frete`, `valor_rateio_despesas` y `valor_rateio_seguro` por ítem coincide con el total de la venta. |
| CP-VEN-08 | Ingresar valores negativos en cantidad, valor unitario o descuento de un ítem | Validación | Alta | Rechazado por `MinValueValidator(0)`. |
| CP-VEN-09 | Enviar el formulario dejando una fila de ítem sin producto seleccionado | Validación | Media | La fila vacía se descarta; no se genera un ítem inválido. |
| CP-VEN-10 | Listar presupuestos de venta **vencidos** | Funcional | Media | Solo se listan los presupuestos con vencimiento anterior a hoy. |
| CP-VEN-11 | Listar presupuestos de venta con vencimiento **hoy** | Funcional | Media | Solo se listan los presupuestos con vencimiento igual a hoy. |
| CP-VEN-12 | Generar PDF de un presupuesto de venta | Funcional | Media | PDF generado con datos e ítems correctos. |
| CP-VEN-13 | Cancelar un presupuesto de venta en estado "Aberto" | Funcional | Alta | El estado cambia a "Cancelado". |
| CP-VEN-14 | Copiar un presupuesto de venta cancelado o realizado | Funcional | Media | Se crea un nuevo presupuesto en estado "Aberto" con los mismos ítems. |
| CP-VEN-15 | Crear condición de pago y asociarla a un presupuesto; verificar generación de parcelas | Funcional | Alta | Las parcelas generadas respetan `n_parcelas`, `dias_recorrencia` y `parcela_inicial`. |
| CP-VEN-16 | Marcar "Consumidor final" (`ind_final`) en el presupuesto | Funcional | Media | El indicador se persiste correctamente y queda disponible para el cálculo fiscal y el PDF. |

#### RF-VEN-02 — Conversión de Presupuesto a Pedido de Venta

| ID | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| CP-VEN-17 | Generar un pedido de venta a partir de un presupuesto vigente | Funcional | Alta | Se crea `PedidoVenda` vinculado al presupuesto, con los mismos ítems y totales. El presupuesto pasa a estado "Realizado". |
| CP-VEN-18 | Intentar generar un pedido desde un presupuesto **ya cancelado** | Validación | Alta | La conversión se bloquea; no se crea el pedido. |
| CP-VEN-19 | Verificar que el pedido generado desde presupuesto conserva el campo `orcamento` enlazado correctamente | Funcional | Alta | `PedidoVenda.orcamento` apunta al presupuesto de origen; el campo se muestra deshabilitado en el formulario. |

#### RF-VEN-03 — Gestión de Pedidos de Venta

| ID | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| CP-VEN-20 | Crear un pedido de venta directo, sin presupuesto de origen | Funcional | Alta | El pedido se crea con `orcamento` vacío/nulo. |
| CP-VEN-21 | Editar un pedido y verificar que "status" y "orçamento" permanecen deshabilitados | Funcional | Media | Ambos campos no son editables desde el formulario. |
| CP-VEN-22 | Listar pedidos de venta **atrasados** | Funcional | Media | Solo se listan los pedidos con entrega vencida y pendientes. |
| CP-VEN-23 | Listar pedidos de venta con entrega programada para **hoy** | Funcional | Media | Solo se listan los pedidos con `data_entrega` igual a hoy. |
| CP-VEN-24 | Generar PDF de un pedido de venta | Funcional | Media | PDF generado con datos e ítems correctos. |
| CP-VEN-25 | Cancelar un pedido de venta | Funcional | Alta | El estado cambia a "Cancelado". |
| CP-VEN-26 | Copiar un pedido de venta cancelado o realizado | Funcional | Media | Se crea un nuevo pedido en estado "Aberto" con los mismos ítems. |
| CP-VEN-27 | Crear y listar condiciones de pago (CRUD completo) | Funcional | Media | El CRUD funciona correctamente; las condiciones quedan disponibles para asociar a una venta. |
| CP-VEN-28 | Consultar los endpoints AJAX `infovenda` e `infocondpagamento` | Funcional | Media | Retornan datos consistentes con la venta y la condición consultadas. |

---

### 7.3 Módulo Estoque (Inventario)

#### RF-EST-01 — Gestión de Movimientos de Estoque

| ID | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| CP-EST-01 | Registrar una entrada de estoque manual (tipo "Ajuste") | Funcional | Alta | Se crea el movimiento y el `estoque_atual` del producto se incrementa en la cantidad indicada. |
| CP-EST-02 | Registrar una entrada de estoque del tipo "Entrada por pedido de compra" vinculada a un pedido | Funcional | Alta | El movimiento queda asociado al pedido de compra y al fornecedor correspondientes. |
| CP-EST-03 | Listar entradas de estoque y ver el detalle de una de ellas | Funcional | Media | El detalle muestra ítems, cantidades y valores correctos. |
| CP-EST-04 | Eliminar una entrada de estoque registrada y verificar reversión del stock | Funcional | Alta | El `estoque_atual` del producto se reduce automáticamente (vía señal `pre_delete`) en la cantidad que había sido sumada. |
| CP-EST-05 | Registrar una salida de estoque manual (tipo "Ajuste") | Funcional | Alta | El `estoque_atual` del producto se reduce en la cantidad indicada. |
| CP-EST-06 | Registrar una salida de estoque vinculada a un pedido de venta | Funcional | Alta | El movimiento queda asociado al pedido de venta correspondiente. |
| CP-EST-07 | Listar salidas de estoque y ver el detalle de una de ellas | Funcional | Media | El detalle muestra ítems, cantidades y valores correctos. |
| CP-EST-08 | Eliminar una salida de estoque registrada y verificar reversión del stock | Funcional | Alta | El `estoque_atual` del producto se incrementa automáticamente (reversión) en la cantidad que había sido restada. |
| CP-EST-09 | Registrar una transferencia de estoque entre dos locales distintos | Funcional | Alta | El estoque del local origen disminuye y el del local destino aumenta en la cantidad transferida. |
| CP-EST-10 | Intentar registrar una transferencia con el mismo local como origen y destino | Validación | Media | El sistema debe impedir o advertir la operación (caso de riesgo, ver sección 11). |
| CP-EST-11 | Eliminar una transferencia de estoque y verificar la reversión en ambos locales | Funcional / Riesgo | Alta | Se verifica si el sistema revierte el ajuste correctamente en ambos locales (ver Riesgo #1 en sección 11). |
| CP-EST-12 | Listar todos los movimientos de estoque | Funcional | Media | Se listan entradas, salidas y transferencias de forma unificada. |
| CP-EST-13 | Seleccionar producto en un ítem de movimiento | Funcional | Media | El selector solo lista productos con `controlar_estoque = True`. |
| CP-EST-14 | Enviar el formulario dejando una fila de ítem de movimiento sin producto | Validación | Media | La fila vacía se descarta sin generar error. |
| CP-EST-15 | Registrar un movimiento con cantidad o valor unitario negativo | Validación | Alta | Rechazado por `MinValueValidator(0)`. |
| CP-EST-16 | Eliminar un movimiento que contenga un producto con `controlar_estoque = False` | Validación / Edge case | Alta | El sistema no genera un error en tiempo de ejecución; la eliminación se maneja de forma controlada. |

#### RF-EST-02 — Gestión de Locales y Consulta de Estoque

| ID | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| CP-EST-17 | Crear un local de estoque con descripción válida | Funcional | Media | El registro se crea y aparece en el listado. |
| CP-EST-18 | Crear un local de estoque sin descripción | Validación | Media | El sistema rechaza el guardado por campo obligatorio. |
| CP-EST-19 | Editar la descripción de un local de estoque existente | Funcional | Media | Los cambios se guardan correctamente. |
| CP-EST-20 | Consultar el estoque y verificar el `estoque_atual` por producto y local | Funcional | Alta | Las cantidades mostradas coinciden con la sumatoria de movimientos registrados. |

---

### 7.4 Pruebas de integración entre módulos

| ID | Requisitos | Caso de prueba | Tipo | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- | :-- |
| CP-INT-01 | RF-COM-02, RF-COM-03, RF-EST-01 | Flujo completo: presupuesto de compra → generación de pedido → recepción → entrada de estoque automática | Integración | Alta | Cada etapa refleja el estado correcto y el estoque final coincide con las cantidades recibidas. |
| CP-INT-02 | RF-VEN-02, RF-VEN-03, RF-EST-01 | Flujo completo: presupuesto de venta → generación de pedido → salida de estoque asociada | Integración | Alta | El estoque se reduce correctamente al despachar la venta. |
| CP-INT-03 | RF-EST-01, RF-EST-02 | Secuencia: entrada + salida + transferencia sobre el mismo producto; verificar saldo final en consulta de estoque | Integración | Alta | El saldo final en la consulta de estoque es matemáticamente consistente con todos los movimientos registrados. |
| CP-INT-04 | RF-COM-03, RF-EST-01 | Intentar cancelar un pedido de compra que ya fue **recibido** (con movimiento de estoque generado) | Integración / Validación | Alta | El sistema impide la cancelación o, si la permite, revierte el estoque de forma consistente. |
| CP-INT-05 | RF-EST-02 | Intentar eliminar un Local de Estoque referenciado por una compra, venta o movimiento (`on_delete=PROTECT`) | Integración / Validación | Media | El sistema impide la eliminación y muestra un mensaje de error de integridad referencial. |
| CP-INT-06 | RF-VEN-01, RF-VEN-03, RF-COM-01, RF-COM-03 | Asociar una Condición de Pago (módulo Ventas) a una Compra (FK cruzada `Compra.cond_pagamento → vendas.CondicaoPagamento`) | Integración | Media | La relación cruzada entre módulos funciona correctamente; no se generan inconsistencias al modificar o eliminar la condición desde Ventas. |

---

## 8. Ambiente de pruebas

| Componente | Detalle |
| :--- | :--- |
| **Backend** | Django (proyecto djangosige), Python 3.x |
| **Base de datos** | Base de datos de pruebas independiente de producción, con datos maestros precargados (fornecedores, clientes, productos, locales de estoque, condiciones de pago) |
| **Locale del servidor** | Debe tener configurado un locale válido para `locale.setlocale(locale.LC_ALL, '')` (usado para formatear montos); de lo contrario el módulo puede fallar al iniciar |
| **Navegador** | Última versión estable de Chrome y Firefox (validar formularios con datepicker y máscaras decimales) |
| **Datos de prueba** | Set de productos con `controlar_estoque = True` y `False`, al menos 2 locales de estoque, fornecedores y clientes activos, condiciones de pago variadas |
| **Generación de PDF** | Validar que el servicio/librería de generación de PDF esté disponible en el ambiente |
| **Accesos** | Usuario(s) de prueba con permisos suficientes sobre los tres módulos, incluyendo `consultar_estoque` y `faturar_pedidocompra` |
| **Aislamiento** | El ambiente debe permitir reiniciar/restaurar datos entre ciclos de prueba (rollback de base de datos o fixtures de Django) |

---

## 9. Cronograma

Cronograma referencial de 6 semanas a partir del inicio del ciclo de pruebas. Las fechas deben ajustarse a la planificación real del proyecto.

| Fase | Actividades | Inicio | Fin | Duración |
| :--- | :--- | :--- | :--- | :--- |
| 1. Planificación y diseño | Revisión de requisitos, detalle de casos de prueba, definición de datos de prueba | 22/06/2026 | 26/06/2026 | 1 semana |
| 2. Preparación de ambiente | Configuración de ambiente, carga de datos maestros y fixtures | 29/06/2026 | 03/07/2026 | 1 semana |
| 3. Ejecución — Compras | Ejecución de CP-COM-01 a CP-COM-27 | 06/07/2026 | 10/07/2026 | 1 semana |
| 4. Ejecución — Ventas | Ejecución de CP-VEN-01 a CP-VEN-28 | 13/07/2026 | 17/07/2026 | 1 semana |
| 5. Ejecución — Estoque e Integración | Ejecución de CP-EST-01 a CP-EST-20 y CP-INT-01 a CP-INT-06 | 20/07/2026 | 24/07/2026 | 1 semana |
| 6. Regresión y cierre | Reejecución de casos tras corrección de defectos, informe final | 27/07/2026 | 31/07/2026 | 1 semana |

---

## 10. Criterios de entrada y salida

### 10.1 Criterios de entrada
- Código de los tres módulos desplegado y estable en el ambiente de pruebas.
- Plan de pruebas y catálogo de casos revisados y aprobados por el responsable del proyecto.
- Base de datos de pruebas con datos maestros cargados (fornecedores, clientes, productos, locales, condiciones de pago).
- Ambiente de pruebas configurado, accesible y con el locale del sistema operativo correctamente establecido.
- Requisitos funcionales (sección 3.1) congelados y aprobados por el equipo funcional.

### 10.2 Criterios de salida
- 100% de los casos de prueba de prioridad **Alta** ejecutados.
- Al menos 95% del total de casos de prueba ejecutados.
- 0 defectos críticos o bloqueantes abiertos (en particular, sin inconsistencias de stock no resueltas).
- Defectos de prioridad alta resueltos, o con plan de mitigación documentado y aceptado.
- Informe de cierre de pruebas documentado y aprobado por los interesados.

---

## 11. Riesgos

| # | Riesgo | Origen en el código | Probabilidad | Impacto | Mitigación |
| :- | :--- | :--- | :--- | :--- | :--- |
| 1 | La señal `pre_delete` que revierte el stock al eliminar un movimiento solo contempla `EntradaEstoque` y `SaidaEstoque`; no hay evidencia de que `TransferenciaEstoque` revierta ambos locales al eliminarse | `reajusta_estoque_produtos` en `movimento.py` — el bloque `else: return` no ejecuta ninguna reversión para transferencias | Media | Alto — inconsistencia de inventario silenciosa | Ejecutar CP-EST-11 como prueba dirigida y reportar como defecto si se confirma. |
| 2 | La señal de reversión no valida si `produto.estoque_atual` es `None` para productos sin control de estoque, lo que puede causar una excepción aritmética en tiempo de ejecución al eliminar movimientos | `operation(produto.estoque_atual, item.quantidade)` sin guarda previa de `None` | Media | Medio — error HTTP 500 al eliminar movimientos con esos productos | Ejecutar CP-EST-16 dirigido a este escenario. |
| 3 | Dependencia del locale del sistema operativo (`locale.setlocale(locale.LC_ALL, '')`) para formatear montos decimales; si el ambiente no tiene un locale válido configurado, el módulo falla en la importación | Presente en `compras/models`, `estoque/models` y `vendas/models` | Baja–Media | Alto — caída total del módulo | Validar configuración del locale como criterio de entrada antes de iniciar pruebas. |
| 4 | No se evidencia validación explícita que impida registrar una transferencia con local origen igual a local destino, ni que impida que el stock quede en valores negativos en salidas o transferencias | `TransferenciaEstoqueForm` y `SaidaEstoqueForm` sin validación cruzada de locales ni de stock mínimo | Media | Medio — datos de inventario inconsistentes | Cubierto por CP-EST-10 y pruebas exploratorias de stock negativo. |
| 5 | Herencia multi-tabla (`Compra → OrcamentoCompra / PedidoCompra`) puede generar registros huérfanos en la tabla padre si se interrumpe una operación de copia o conversión | `Compra.get_child()` lanza excepción si el registro existe en la tabla padre pero no en la hija | Baja | Medio — errores al listar o detallar registros afectados | Verificar integridad en las pruebas de copia y conversión (CP-COM-13, CP-COM-15, CP-VEN-14, CP-VEN-17). |
| 6 | La relación cruzada entre módulos (Compras usa `CondicaoPagamento` definido en Ventas con `on_delete=SET_NULL`) incrementa el acoplamiento; modificaciones en Ventas pueden afectar datos de Compras de forma no evidente | `compras/models.Compra.cond_pagamento` → FK a `vendas.CondicaoPagamento` | Baja | Medio — pérdida silenciosa del dato de condición de pago en compras existentes | Cubierto por CP-INT-06; coordinar pruebas de regresión entre ambos módulos ante cambios en Ventas. |
| 7 | Ausencia de pruebas automatizadas/unitarias incrementa la dependencia de las pruebas manuales de sistema para detectar regresiones en ciclos futuros | General — no se observan archivos de tests en el código provisto | Media | Medio — mayor costo de regresión en cada release | Mantener el catálogo de casos de este plan como suite de regresión base y evaluar su automatización progresiva. |

---

## Anexo A — Ejemplos de caso de prueba detallado

### CP-COM-25 — Recibir pedido de compra con movimentar_estoque = True

| Campo | Detalle |
| :--- | :--- |
| **Requisito** | RF-COM-03 |
| **Precondiciones** | Existe un `PedidoCompra` en estado "Aberto", con al menos 2 ítems cargados, `movimentar_estoque = True`, asociado a un `local_dest` válido. |
| **Datos de prueba** | Pedido #PC-1001, Producto A (cantidad 10), Producto B (cantidad 5), local destino "Depósito Central". Estoque previo Producto A = 20, Producto B = 8. |
| **Pasos** | 1. Ingresar al detalle del pedido #PC-1001. 2. Ejecutar la acción "Receber pedido de compra". 3. Confirmar la operación. |
| **Resultado esperado** | El estado del pedido cambia a "Recebido". Se crea automáticamente una `EntradaEstoque` con tipo "Entrada por pedido de compra", vinculada al pedido y al fornecedor. El `estoque_atual` del Producto A pasa a 30 y el del Producto B a 13 en "Depósito Central". |
| **Postcondiciones** | El pedido no puede volver a recibirse. El movimiento de entrada queda visible en el listado de entradas de estoque. |

---

### CP-EST-11 — Eliminar transferencia y verificar reversión en ambos locales

| Campo | Detalle |
| :--- | :--- |
| **Requisito** | RF-EST-01 |
| **Precondiciones** | Existe una `TransferenciaEstoque` registrada: 15 unidades del Producto C desde "Depósito A" hacia "Depósito B". Estoque actual en "Depósito A" = 35, "Depósito B" = 15 (producto de esa transferencia). |
| **Datos de prueba** | Transferencia #TRANSF-0045, Producto C, cantidad 15. |
| **Pasos** | 1. Ingresar al listado de transferencias de estoque. 2. Seleccionar la transferencia #TRANSF-0045. 3. Ejecutar la eliminación y confirmar. |
| **Resultado esperado** | El sistema elimina la transferencia. El `estoque_atual` del Producto C en "Depósito A" regresa a 50 (+15) y en "Depósito B" regresa a 0 (−15). **Nota:** este caso está marcado como riesgo #1; si la reversión no ocurre en ambos locales, se documenta como defecto. |
| **Postcondiciones** | La transferencia ya no aparece en el listado. Los saldos de ambos locales son consistentes con el historial de movimientos restante. |

