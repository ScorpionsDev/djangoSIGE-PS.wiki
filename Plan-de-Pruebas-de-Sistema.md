# Plan de Pruebas de Sistema — Mejorado
## Módulos: Compras, Ventas y Estoque (Inventario) — Sistema djangosige

| | |
|---|---|
| **Proyecto** | djangosige (Sistema de Gestión Empresarial) |
| **Versión del documento** | 3.0 |
| **Fecha de elaboración** | 08/07/2026 |
| **Estado** | Revisión |
| **Módulos evaluados** | Compras, Ventas (Vendas), Estoque (Inventario) |

> **Nota sobre esta versión:** Este plan es la tercera iteración del Plan de Pruebas de Sistema. Respecto a la versión anterior (v2.0), se realizó un cruce adicional contra el **Plan de Pruebas de Aceptación** y el **Plan de Pruebas de Seguridad**. El Plan de Seguridad está actualmente vacío, por lo que no generó exclusiones. Del Plan de Aceptación se identificaron **17 casos funcionales** que ya estaban cubiertos en los 72 casos de UAT ejecutados, y se eliminaron. El plan de sistema queda así concentrado en los escenarios que ningún otro nivel de prueba aborda: comportamientos observables únicamente en el sistema completo desplegado, que los planes de nivel inferior (Unitario/Funcional, Integración) y superior (Aceptación) no verifican.

---

## Tabla de trazabilidad de exclusiones

La siguiente tabla documenta los 17 casos eliminados en esta versión por solapamiento con el Plan de Aceptación, para mantener la trazabilidad de decisiones entre iteraciones del plan.

| Caso eliminado | Descripción | Cubierto en Aceptación por | Estado en UAT |
| :--- | :--- | :--- | :--- |
| PS-COM-05 | Convertir presupuesto vigente en pedido + herencia + estados | COM02-CPA-001, 003, 004, 006 | Exitoso |
| PS-COM-06 | Intentar convertir presupuesto cancelado | COM02-CPA-002 | Exitoso |
| PS-COM-07 | Generar PDF de pedido de compra | COM03-CPA-010 | Exitoso |
| PS-COM-08 | Cancelar pedido de compra | COM03-CPA-004 | Exitoso |
| PS-COM-10 | Recibir pedido con `movimentar_estoque = True` + impacto en stock | COM03-CPA-001 | Exitoso |
| PS-COM-11 | Recibir pedido con `movimentar_estoque = False` | COM03-CPA-002 | Exitoso |
| PS-VEN-06 | Convertir presupuesto venta en pedido + herencia + estados | VEN02-CPA-001, 003, 004, 006 | Exitoso |
| PS-VEN-07 | Intentar convertir presupuesto venta cancelado | VEN02-CPA-002 | Exitoso |
| PS-VEN-08 | Generar PDF de pedido de venta | VEN03-CPA-003 | Exitoso |
| PS-VEN-09 | Cancelar pedido de venta | VEN02-CPA-007, VEN03-CPA-004 | Exitoso |
| PS-EST-02 | Eliminar entrada de estoque + verificar reversión en `consultaestoque` | EST01-CPA-004 | Exitoso |
| PS-EST-04 | Eliminar salida de estoque + verificar reversión | EST01-CPA-005 | Exitoso |
| PS-EST-05 | Registrar transferencia entre locales + impacto en `consultaestoque` | EST01-CPA-003 | Exitoso |
| PS-EST-06 | Eliminar transferencia + verificar reversión en ambos locales *(Riesgo #1)* | EST01-CPA-006 | **Exitoso** *(ver nota en sección 10)* |
| PS-EST-09 | Consultar estoque con filtros combinados | EST02-CPA-005, 006, 007 | Exitoso |
| PS-EST-10 | Eliminar local de estoque en uso (`PROTECT`) + mensaje al usuario | EST02-CPA-008 | Exitoso |
| PS-INT-02 | Flujo completo presupuesto venta → pedido → salida de estoque | VEN03-CPA-001, 002 | Exitoso |

> **Nota sobre PS-EST-06 (Riesgo #1):** El Plan de Aceptación ejecutó EST01-CPA-006 con resultado **Exitoso**, lo que indica que la reversión de stock al eliminar una transferencia funciona correctamente en la práctica. Esto reduce la probabilidad de este riesgo de "Media" a "Baja". Ver actualización en la sección 10.

---

## 1. Introducción

djangosige es un sistema de gestión empresarial (ERP) desarrollado en Django que administra los procesos comerciales de una empresa. Este plan cubre tres módulos centrales:

- **Compras**: gestión de presupuestos y pedidos de compra a fornecedores, con conversión de presupuesto a pedido y recepción de mercadería.
- **Ventas**: gestión de presupuestos y pedidos de venta a clientes, condiciones de pago y cálculo de impuestos (ICMS/ICMS-ST/IPI/FCP).
- **Estoque (Inventario)**: gestión de locales de estoque y movimientos de entrada, salida y transferencia, con actualización automática de existencias.

Las pruebas de sistema se ejecutan **después** de las pruebas de integración y **antes** de las pruebas de aceptación. Su propósito es verificar que el sistema completo e integrado satisface los requisitos funcionales y no funcionales desde la perspectiva del usuario final, en un entorno réplica de producción.

**Posición de este plan en la estrategia de pruebas del proyecto:**

```
Pruebas Unitarias → Pruebas Funcionales → Pruebas de Integración → [SISTEMA] → Pruebas de Aceptación
```

Este plan cubre únicamente lo que ningún otro nivel puede verificar: el comportamiento observable del sistema como un todo operado por un usuario en la interfaz.

---

## 2. Objetivos

### 2.1 Objetivo general
Verificar que el sistema djangosige, desplegado en un entorno réplica de producción, cumple los requisitos funcionales y no funcionales para los módulos de Compras, Ventas y Estoque, desde la perspectiva del usuario final.

### 2.2 Objetivos específicos
- Validar flujos de negocio del ciclo de vida de documentos (ciclos de vida de presupuestos y pedidos: cancelar, copiar, PDF) que requieren el sistema completo para observar su resultado en la UI.
- Verificar que la asociación cruzada entre módulos es visible y correcta para el usuario (pedido compra ↔ entrada de estoque, pedido venta ↔ salida de estoque).
- Confirmar que la generación automática de cuotas desde condiciones de pago es observable y correcta en el formset de la UI.
- Verificar el comportamiento del sistema ante condiciones no funcionales: tiempos de respuesta, volumen de datos, control de acceso por permisos, usabilidad de mensajes de error y compatibilidad de navegadores.
- Identificar defectos que únicamente se manifiestan a nivel de sistema completo.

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

### 3.2 Requisitos no funcionales cubiertos

| Código | Categoría | Descripción en el contexto del proyecto | Prioridad |
| :--- | :--- | :--- | :--- |
| RNF-REN | Rendimiento | Tiempos de respuesta de operaciones críticas: generación de PDF, consulta de estoque, carga de listados de pedidos | Alta |
| RNF-VOL | Volumen | Comportamiento con grandes volúmenes: pedido con 30+ ítems, producto con 50+ movimientos acumulados, listado con 200 registros | Alta |
| RNF-SEG | Seguridad | Control de acceso basado en permisos Django (`faturar_pedidocompra`, `consultar_estoque`); acceso a URLs sin autenticación | Alta |
| RNF-USA | Usabilidad | Claridad de mensajes de error; feedback visual de operaciones; navegación entre pantallas | Media |
| RNF-CON | Confiabilidad | Consistencia del estado del sistema ante sesión expirada, edición concurrente y operaciones con impacto inmediato en inventario | Media |
| RNF-CFG | Configuración | Funcionamiento correcto en Chrome 120+, Firefox 122+, Edge 120+; resolución mínima 1366×768 | Media |

**Categorías no incluidas y justificación:**

| Categoría | Razón de exclusión |
| :--- | :--- |
| Estrés / Carga concurrente | Cubierto en Plan de Integración (PI-05). Prueba de carga formal fuera del presupuesto de este ciclo. |
| Almacenamiento | Responsabilidad de infraestructura Docker, no de la aplicación. |
| Compatibilidad con versiones anteriores | No hay versiones previas en producción. |
| Instalación | Despliegue vía Docker validado como criterio de entrada. |
| Confiabilidad MTBF | Requiere ejecución prolongada en producción, fuera del alcance. |
| Recuperación ante fallos de hardware | Responsabilidad de la infraestructura. |
| Mantenibilidad | Evaluada mediante revisión de código, no prueba dinámica. |
| Documentación / Procedimiento | Plan de Aceptación y equipo de operaciones. |

### 3.3 Dentro del alcance
- Ciclos de vida completos de documentos (cancelar, copiar, generar PDF) operados desde la UI.
- Verificación de la herencia completa de campos al copiar o convertir documentos.
- Visualización de asociaciones cruzadas entre módulos en la UI (pedido ↔ movimiento de estoque).
- Generación automática de cuotas desde condiciones de pago y su display en el formset.
- Comportamiento ante condiciones no funcionales definidas en la sección 3.2.
- Flujos de negocio completos cross-módulo que requieren el sistema íntegro desplegado.
- Pruebas de regresión sobre casos críticos tras corrección de defectos.
- Pruebas exploratorias sobre las zonas de riesgo de la sección 10.

### 3.4 Fuera del alcance

| Categoría de prueba | Plan que la cubre |
| :--- | :--- |
| Validaciones de formulario individuales, cálculos de fórmulas por ítem, `MinValueValidator`, CRUD básico, filtros de listado | Plan de Pruebas Unitarias y Funcionales |
| Interfaces ORM/signals entre módulos, endpoints AJAX, rollback transaccional, trazabilidad de datos entre módulos | Plan de Pruebas de Integración |
| Conversión presupuesto → pedido (ambos módulos), cancelar/copiar pedidos, PDFs de pedidos, recepción de pedidos con/sin stock, transferencias de estoque, reversión de movimientos, consulta de estoque con filtros, eliminación de locales en uso | Plan de Pruebas de Aceptación (72 casos ejecutados) |
| Pruebas de penetración, auditoría de seguridad ofensiva | Plan de Pruebas de Seguridad (pendiente de desarrollo) |
| Integración con SEFAZ (NF-e) | Fuera del alcance del proyecto |
| Módulos Cadastro, autenticación de usuarios, módulo financiero/caja | Fuera de este ciclo |

---

## 4. Módulos a probar

| Módulo | Funcionalidad bajo prueba de sistema (única de este nivel) | Vistas / Rutas clave |
| :--- | :--- | :--- |
| **Compras** | Ciclo de vida del presupuesto: cancelar + verificar bloqueo de conversión en UI, copiar + verificar herencia completa, generar PDF, formset de parcelas | `cancelarorcamentocompra`, `copiarorcamentocompra`, `gerarpdforcamentocompra`, `editarorcamentocompraview` |
| **Compras** | Copiar un pedido de compra (no cubierto en aceptación) | `copiarpedidocompra` |
| **Ventas** | Ciclo de vida del presupuesto de venta: cancelar + bloqueo UI, copiar + herencia, PDF de presupuesto (no pedido), `ind_final`, condición de pago + cuotas automáticas | `cancelarorcamentovenda`, `copiarorcamentovenda`, `gerarpdforcamentovenda`, `editarorcamentovendaview` |
| **Ventas** | Copiar un pedido de venta (no cubierto en aceptación) | `copiarpedidovenda` |
| **Estoque** | Entrada vinculada a pedido de compra + verificar asociación visible en UI; salida vinculada a pedido de venta + asociación visible; transferencia con mismo local (validación de riesgo); eliminar movimiento con producto sin control de estoque (edge case de riesgo) | `movimento/adicionarentrada`, `movimento/adicionarsaida`, `movimento/adicionartransferencia`, `detalharentradaestoqueview`, `detalharsaidaestoqueview` |
| **Transversal** | Flujo completo presupuesto→pedido→recepción→estoque→eliminar entrada→reversión; flujo combinado entrada+salida+transferencia con consistencia matemática; cancelar pedido ya recibido; CondicaoPagamento cruzando Ventas→Compras | Múltiples vistas cruzadas |

---

## 5. Estrategia de pruebas

Las pruebas de sistema se ejecutan sobre el sistema completo desplegado en Docker Compose con PostgreSQL y WeasyPrint. El equipo interactúa **únicamente a través de la interfaz web**, sin acceso directo al código ni a la base de datos durante la ejecución.

El propósito no es demostrar que el sistema funciona, sino identificar comportamientos incorrectos observables solo con el sistema íntegro, que los niveles inferiores de prueba y las pruebas de aceptación no pueden detectar por sus enfoques específicos.

Tipos de prueba aplicados en este nivel:

1. **Pruebas de comportamiento de UI ante el ciclo de vida de documentos:** verificar que cancelar/copiar presupuestos y pedidos produce el estado correcto y la UI refleja las restricciones correspondientes.
2. **Pruebas de herencia de datos entre documentos:** verificar que la copia o conversión preserva todos los campos relevantes (ítems, flete, descuento, condición de pago, parcelas).
3. **Pruebas de salidas del sistema:** calidad y exactitud del contenido de PDFs generados.
4. **Pruebas de asociaciones cruzadas visibles en UI:** movimientos de estoque vinculados correctamente a pedidos de compra/venta.
5. **Pruebas de comportamiento ante condiciones no funcionales:** rendimiento, volumen, seguridad, usabilidad, confiabilidad, compatibilidad.
6. **Pruebas de regresión** sobre casos críticos tras corrección de defectos.
7. **Pruebas exploratorias** sobre zonas de riesgo de la sección 10.

---

## 6. Técnicas a utilizar

| Técnica | Aplicación en este nivel |
| :--- | :--- |
| **Pruebas basadas en transición de estados** | Verificar que el estado post-cancelación bloquea correctamente acciones subsiguientes en la UI (la opción de convertir desaparece o está deshabilitada). |
| **Casos de uso / flujos de negocio** | Flujo completo presupuesto → pedido → recepción/despacho → impacto en estoque → eliminación → reversión, operado por un usuario real en la interfaz. |
| **Pruebas de caja negra** | Todo el catálogo se ejecuta desde la UI. El evaluador solo observa entradas y salidas del sistema. |
| **Análisis de valores límite** | Pruebas de volumen (30 ítems exactos, 50 movimientos, 200 registros) y umbrales de rendimiento (tiempos en segundos). |
| **Partición de equivalencia** | Pruebas de seguridad: usuario con permiso vs. sin permiso; autenticado vs. no autenticado. |
| **Pruebas exploratorias dirigidas por riesgo** | Sobre los riesgos activos de la sección 10 (edge case `controlar_estoque=False`, mismo local en transferencia, herencia multi-tabla). |
| **Observación de comportamiento de sistema** | Para usabilidad y confiabilidad: el evaluador registra si mensajes de error son claros, si la UI se recupera ante sesiones expiradas, si el estado del inventario es inmediatamente consistente. |

---

## 7. Casos de prueba

El catálogo quedó en **39 casos** tras la depuración de tres niveles de solapamiento (Unitario/Funcional, Integración y Aceptación): 19 funcionales + 20 no funcionales. Cada caso incluye una columna que explica por qué es exclusivo de este nivel de prueba.

### 7.1 Módulo Compras — Flujos de sistema

#### RF-COM-01 — Gestión de Presupuesto de Compra

| ID | Caso de prueba | Por qué es exclusivo de este nivel | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| PS-COM-01 | Cancelar un presupuesto de compra en "Aberto" y verificar que la opción "Gerar Pedido de Compra" desaparece o está deshabilitada en la UI del detalle | UAT (COM01-CPA-006) verifica solo el cambio de estado. La verificación de que la acción de conversión deja de estar disponible en la UI requiere observar el renderizado completo del detalle del documento | Alta | Estado del presupuesto pasa a "Cancelado". La acción de conversión no está disponible en la interfaz. |
| PS-COM-02 | Copiar un presupuesto cancelado o realizado y verificar que el nuevo documento hereda **todos** los campos: ítems con cantidades/precios, fornecedor, modalidad de frete, descuento y tipo de descuento, condición de pago, observaciones y parcelas de pago | UAT (COM01-CPA-005) verifica la copia básica. La verificación exhaustiva campo a campo de la herencia requiere abrir el nuevo documento y comparar cada dato con el original | Alta | Nuevo presupuesto en "Aberto". Todos los campos heredados son idénticos al original. Las parcelas de pago del original aparecen en el nuevo documento. |
| PS-COM-03 | Generar el PDF de un **presupuesto** de compra y verificar que contiene: nombre del fornecedor, fecha de emisión, fecha de vencimiento, ítems con descripción/cantidad/precio unitario y subtotal, y el total general | UAT solo cubre PDF de **pedido** (COM03-CPA-010). No hay caso de PDF de `OrcamentoCompra` en el plan de aceptación | Media | PDF descargado con todos los datos del presupuesto. Los totales coinciden con los mostrados en pantalla. |
| PS-COM-04 | Agregar parcelas de pago a un presupuesto de compra mediante el formset, guardar, reabrir y verificar que persisten; luego eliminar una parcela, guardar y verificar que desaparece | UAT (COM02-CPA-004) verifica herencia de parcelas durante conversión. Este caso verifica el ciclo agregar/persistir/eliminar sobre el formset del presupuesto directamente | Media | Las parcelas se guardan y persisten al reabrir el presupuesto. La parcela eliminada no aparece en la siguiente apertura. |

#### RF-COM-02 — Conversión de Presupuesto a Pedido

> Los casos de conversión (exitosa y bloqueada), herencia de datos y cambios de estado ya fueron cubiertos exitosamente en el Plan de Aceptación (COM02-CPA-001 al 008). No se agregan casos de este requisito en este plan.

#### RF-COM-03 — Gestión de Pedidos de Compra

| ID | Caso de prueba | Por qué es exclusivo de este nivel | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| PS-COM-05 | Copiar un pedido de compra cancelado o realizado y verificar que el nuevo pedido hereda todos los ítems y datos base, con el campo `orcamento` vacío y estado "Aberto" | No existe ningún caso de "copiar pedido de compra" en el plan de aceptación | Media | Nuevo pedido en "Aberto", con ítems y datos idénticos al original. `orcamento` aparece sin valor (el pedido original puede o no haber tenido presupuesto asociado). |

---

### 7.2 Módulo Ventas — Flujos de sistema

#### RF-VEN-01 — Gestión de Presupuesto de Venta

| ID | Caso de prueba | Por qué es exclusivo de este nivel | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| PS-VEN-01 | Cancelar un presupuesto de venta en "Aberto" y verificar que la opción "Gerar Pedido de Venda" desaparece o está deshabilitada en la UI | UAT (VEN01-CPA-006) verifica cambio de estado. La verificación de la affordance de conversión en la UI requiere el sistema completo renderizando el detalle | Alta | Estado pasa a "Cancelado". La acción de conversión no está disponible en la interfaz. |
| PS-VEN-02 | Copiar un presupuesto de venta cancelado o realizado y verificar herencia completa: ítems, cliente, transportadora, modalidad de frete, descuento, condición de pago y parcelas de cobro | UAT (VEN01-CPA-005) verifica copia básica, no la exhaustividad de la herencia de cada campo | Alta | Nuevo presupuesto en "Aberto" con todos los campos del original heredados y correctos. |
| PS-VEN-03 | Generar el PDF de un **presupuesto** de venta y verificar que contiene: cliente, fecha de emisión, fecha de vencimiento, ítems con precios e impuestos, y total general | UAT solo cubre PDF de **pedido** (VEN03-CPA-003). No hay caso de PDF de `OrcamentoVenda` en el plan de aceptación | Media | PDF descargado con todos los datos del presupuesto de venta. Totales coinciden con la pantalla. |
| PS-VEN-04 | Crear una condición de pago con `n_parcelas = 3`, `parcela_inicial = 30` días y `dias_recorrencia = 30`; asociarla a un presupuesto de venta y verificar que el sistema genera automáticamente las 3 cuotas con fechas y montos correctos en el formset de pagamento | No existe en el plan de aceptación un caso que verifique la generación automática de cuotas a partir de los parámetros de `CondicaoPagamento` desde la UI del presupuesto | Alta | El formset muestra exactamente 3 cuotas. Las fechas son: `fecha_emision + 30`, `+ 60`, `+ 90` días. La suma de las 3 cuotas equivale al valor total del presupuesto. |
| PS-VEN-05 | Marcar `ind_final = True` ("Consumidor Final") en un presupuesto de venta, guardar, reabrir y verificar que el indicador sigue marcado | No existe en el plan de aceptación. Este campo tiene impacto fiscal en el cálculo de ICMS para consumidores finales de otro estado | Media | El campo "Consumidor Final" aparece marcado al reabrir el presupuesto. |

#### RF-VEN-02 — Conversión de Presupuesto a Pedido de Venta

> Los casos de conversión exitosa, bloqueada y herencia de datos ya fueron cubiertos exitosamente en el Plan de Aceptación (VEN02-CPA-001 al 008). No se agregan casos de este requisito en este plan.

#### RF-VEN-03 — Gestión de Pedidos de Venta

| ID | Caso de prueba | Por qué es exclusivo de este nivel | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| PS-VEN-06 | Copiar un pedido de venta cancelado o realizado y verificar que el nuevo pedido hereda todos los ítems y datos base en estado "Aberto" | No existe ningún caso de "copiar pedido de venta" en el plan de aceptación | Media | Nuevo pedido en "Aberto" con ítems y datos idénticos al original. |

---

### 7.3 Módulo Estoque — Flujos de sistema

#### RF-EST-01 — Gestión de Movimientos de Estoque

| ID | Caso de prueba | Por qué es exclusivo de este nivel | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| PS-EST-01 | Registrar una entrada de estoque del tipo "Entrada por pedido de compra" vinculada a un pedido existente y verificar que el detalle de la entrada muestra correctamente el número del pedido de compra y el nombre del fornecedor | UAT (EST01-CPA-001) verifica entrada por **ajuste manual**. La verificación de la asociación cruzada Compras → Estoque visible en la UI del detalle del movimiento no tiene caso en aceptación | Alta | El detalle de la `EntradaEstoque` muestra el número del pedido de compra y el nombre del fornecedor enlazados y legibles. |
| PS-EST-02 | Registrar una salida de estoque vinculada a un pedido de venta existente y verificar que el detalle de la salida muestra el número del pedido de venta correctamente | UAT (EST01-CPA-002) verifica salida por **ajuste manual**. La asociación Ventas → Estoque visible en el detalle de la salida no tiene caso en aceptación | Alta | El detalle de la `SaidaEstoque` muestra el número del pedido de venta enlazado y legible. |
| PS-EST-03 | Intentar registrar una transferencia de estoque seleccionando el **mismo local** como origen y destino | No existe en aceptación. Es un caso de riesgo (#3 en este plan): el formulario no muestra evidencia de validación cruzada de este campo | Media | El sistema impide la operación o muestra un mensaje de error claro antes de guardar. Si no existe validación, documentar como defecto de prioridad media. |
| PS-EST-04 | Eliminar un movimiento de estoque (entrada o salida) que incluye al menos un ítem de un producto con `controlar_estoque = False` y verificar que el sistema no genera un error HTTP 500 visible para el usuario | No existe en aceptación. Es el riesgo #2: la señal `pre_delete` opera aritméticamente sobre `estoque_atual`, que puede ser `None` para productos sin control | Alta | El movimiento se elimina sin error visible. El log del servidor no muestra excepción no controlada. Los demás productos del movimiento (con control de estoque) sí revierten correctamente. |

#### RF-EST-02 — Gestión de Locales y Consulta de Estoque

> Los casos de consulta con filtros y eliminación de local en uso ya fueron cubiertos exitosamente en el Plan de Aceptación (EST02-CPA-005, 006, 007, 008). No se agregan casos de este requisito en esta sección.

---

### 7.4 Pruebas de flujos de negocio completos entre módulos

Estos casos verifican el ciclo de negocio completo desde la perspectiva del usuario en la UI. Se diferencian del Plan de Integración en que no prueban interfaces técnicas ORM/signals, sino el comportamiento observable del sistema completo.

| ID | Requisitos | Caso de prueba | Por qué es exclusivo de este nivel | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- | :-- |
| PS-INT-01 | RF-COM-02, RF-COM-03, RF-EST-01, RF-EST-02 | Flujo completo desde la UI: crear presupuesto de compra → convertir a pedido → recibir pedido (`movimentar_estoque = True`) → verificar saldo en `consultaestoque` → eliminar la entrada de estoque generada → verificar que el saldo regresó al valor previo a la recepción | Este flujo de 5 pasos con verificación en cada etapa no existe como caso único en ningún plan. UAT (COM03-CPA-001) cubre recibir+stock y COM03-CPA-008 (eliminar pedido recibido + reversión) **falló** en aceptación, indicando que puede haber un defecto en ese flujo | Alta | Cada paso muestra el estado correcto. El saldo en `consultaestoque` tras la eliminación es idéntico al saldo previo a la recepción. Si hay discrepancia, documentar como defecto. |
| PS-INT-03 | RF-EST-01, RF-EST-02 | Desde la UI: registrar una entrada manual (+30 unidades) + una salida manual (−10 unidades) + una transferencia entre locales (−5 unidades del local A, +5 del local B) sobre el mismo producto; verificar en `consultaestoque` que los saldos cumplen: `Local A = inicial + 30 − 10 − 5`, `Local B = inicial + 5` | No existe en aceptación como verificación matemática combinada de los tres tipos de movimiento. El Plan de Integración verifica esto a nivel ORM; aquí se verifica lo que el usuario ve en la UI | Alta | Los saldos en `consultaestoque` filtrados por local y producto cumplen exactamente la ecuación definida. |
| PS-INT-04 | RF-COM-03, RF-EST-01 | Intentar cancelar, desde la UI, un pedido de compra que ya está en estado "Recebido" | UAT (COM03-CPA-008) verifica "Eliminación de Pedido Recibido y Reversión" y **falló**, lo que indica posible defecto en este flujo. Este caso es sobre cancelación (no eliminación), y tampoco existe en aceptación | Alta | El sistema bloquea la cancelación mostrando un mensaje claro, **o** si la permite, el saldo en `consultaestoque` se revierte correctamente. Si ninguna de las dos ocurre de forma controlada, documentar como defecto. |
| PS-INT-05 | RF-VEN-01, RF-VEN-03, RF-COM-01, RF-COM-03 | Asociar una `CondicaoPagamento` creada en el módulo Ventas a una Compra; luego editar la descripción de esa condición desde Ventas y verificar que la Compra no muestra datos inconsistentes; finalmente intentar eliminar la condición y verificar que la Compra queda con el campo en `NULL` (y no con un error) | No existe en aceptación. Verifica la relación FK cruzada `Compra.cond_pagamento → vendas.CondicaoPagamento` con `SET_NULL`, un riesgo de acoplamiento entre módulos | Media | La compra muestra la condición actualizada tras la edición. Tras la eliminación, el campo aparece vacío sin mensajes de error. La compra sigue siendo accesible y editable. |

---

### 7.5 Pruebas no funcionales

#### RNF-REN — Rendimiento

Los umbrales son de referencia. Si el sistema supera un umbral, el evaluador documenta el tiempo real medido y lo registra como observación o defecto según el impacto operativo.

| ID | Caso de prueba | Umbral de referencia | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- | :-- |
| PS-REN-01 | Generar el PDF de un pedido de compra con 10 ítems; medir desde el clic en "Gerar PDF" hasta que el archivo está disponible | ≤ 5 segundos | Alta | El PDF se genera y descarga dentro del umbral. Si supera 5s, documentar el tiempo real. |
| PS-REN-02 | Cargar la pantalla `consultaestoque` con 50 productos en base de datos; medir el tiempo de renderizado completo | ≤ 3 segundos | Alta | La pantalla carga completamente dentro del umbral. |
| PS-REN-03 | Cargar el listado de pedidos de compra con 100 registros; medir el tiempo de carga de la página | ≤ 3 segundos | Media | El listado se renderiza dentro del umbral. Si supera, documentar. |
| PS-REN-04 | Guardar un pedido de venta con 20 ítems (con campos de impuestos completos); medir el tiempo de respuesta del servidor hasta la redirección | ≤ 4 segundos | Media | La redirección ocurre dentro del umbral. |

#### RNF-VOL — Volumen

| ID | Caso de prueba | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- |
| PS-VOL-01 | Crear un pedido de compra con exactamente **30 ítems** de productos distintos y guardarlo | Alta | El sistema guarda el pedido sin errores. Todos los ítems aparecen en el detalle y en el PDF generado. |
| PS-VOL-02 | Crear un pedido de venta con exactamente **30 ítems** (con campos de impuestos completos en cada uno) y guardarlo | Alta | El sistema guarda el pedido sin errores ni truncamiento de datos. El total calculado es la suma correcta de todos los ítems. |
| PS-VOL-03 | Sobre un mismo producto, registrar **50 movimientos de entrada** (vía fixtures) y consultar su saldo en `consultaestoque` | Alta | El saldo mostrado es la sumatoria exacta de todos los movimientos. La pantalla carga sin error ni timeout. |
| PS-VOL-04 | Cargar el listado de movimientos de estoque con **200 registros** en base de datos | Media | El listado se renderiza correctamente. La paginación funciona si está implementada; de lo contrario, documentar el tiempo de carga. |

#### RNF-SEG — Seguridad

| ID | Caso de prueba | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- |
| PS-SEG-01 | Acceder directamente a `/compras/receberpedidocompra/<id>/` con un usuario **sin** el permiso `faturar_pedidocompra` | Alta | El sistema devuelve HTTP 403 o redirige al login. La recepción no se ejecuta. |
| PS-SEG-02 | Acceder directamente a `/estoque/consultaestoque/` con un usuario **sin** el permiso `consultar_estoque` | Alta | El sistema devuelve HTTP 403 o redirige al login. No se muestran datos de inventario. |
| PS-SEG-03 | Sin iniciar sesión, acceder directamente a `/compras/orcamentocompra/listaorcamentocompra/` | Alta | El sistema redirige al login. Ningún dato de la aplicación es visible sin autenticación. |
| PS-SEG-04 | Sin iniciar sesión, acceder directamente a `/estoque/movimentos/` | Alta | El sistema redirige al login. Ningún movimiento de inventario es visible. |
| PS-SEG-05 | Con un usuario de solo lectura (sin permisos de escritura), intentar guardar un nuevo pedido de compra desde la UI | Media | El sistema rechaza el POST (403) o el formulario no procesa la operación. No se crea el pedido. |

#### RNF-USA — Usabilidad

| ID | Caso de prueba | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- |
| PS-USA-01 | Guardar un presupuesto de compra sin seleccionar fornecedor; verificar el mensaje de error | Media | El mensaje identifica el campo "Fornecedor" como obligatorio, en lenguaje comprensible. No se muestra un traceback técnico. |
| PS-USA-02 | Cancelar un presupuesto exitosamente; verificar que el sistema muestra feedback positivo antes de redirigir | Media | El usuario recibe un mensaje o banner de confirmación de la operación. No hay redirección silenciosa. |
| PS-USA-03 | Navegar desde el listado de pedidos de compra al detalle de uno de ellos y volver al listado; verificar consistencia | Media | El listado no pierde el estado de navegación. Los estados de los pedidos son consistentes entre vistas. |
| PS-USA-04 | Intentar eliminar un local de estoque en uso y verificar el mensaje de error mostrado al usuario | Media | El mensaje es claro y en lenguaje de negocio (no un error HTTP técnico o traceback de Django). El local no es eliminado. |

#### RNF-CON — Confiabilidad

| ID | Caso de prueba | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- |
| PS-CON-01 | Con la sesión activa, forzar su expiración e intentar guardar un formulario de pedido de compra que estaba abierto | Media | El sistema redirige al login sin guardar datos parciales ni generar registros corruptos en la base de datos. |
| PS-CON-02 | Abrir el formulario de un presupuesto en dos pestañas simultáneamente; editar y guardar en la primera; luego guardar en la segunda | Media | El sistema no genera registros duplicados. La segunda operación no sobrescribe silenciosamente la primera o muestra un aviso de conflicto. |
| PS-CON-03 | Verificar el saldo en `consultaestoque` inmediatamente después de que la recepción de un pedido genere una entrada de estoque | Alta | El saldo es consistente desde la primera carga de la pantalla, sin necesidad de recargar manualmente. |

#### RNF-CFG — Compatibilidad de navegadores

| ID | Caso de prueba | Prioridad | Resultado esperado |
| :-- | :-- | :-- | :-- |
| PS-CFG-01 | Crear y guardar un presupuesto de compra completo (con datepicker y máscaras decimales) en **Chrome 120+** | Media | Todos los controles funcionan. El formulario se guarda sin errores. |
| PS-CFG-02 | Mismo flujo en **Firefox 122+** | Media | Mismo resultado que en Chrome. |
| PS-CFG-03 | Mismo flujo en **Edge 120+** | Media | Mismo resultado que en Chrome. |
| PS-CFG-04 | Verificar el formulario de presupuesto y el listado de pedidos en resolución **1366×768 px** | Media | Sin desbordamiento horizontal. Todos los campos y botones son accesibles sin scroll horizontal. |

---

## 8. Ambiente de pruebas

| Componente | Detalle |
| :--- | :--- |
| **Entorno de despliegue** | Docker Compose con contenedores independientes para Django y PostgreSQL |
| **Backend** | Django 5.2, Python 3.12 |
| **Base de datos** | PostgreSQL 18 (contenedor aislado, independiente de producción) |
| **Generación de PDF** | WeasyPrint con `shared-mime-info` instalado en la imagen del contenedor |
| **Locale del servidor** | Configuración obligatoria de locale válido para `locale.setlocale(locale.LC_ALL, '')`. Validar como criterio de entrada |
| **Navegadores de prueba** | Google Chrome 120+, Mozilla Firefox 122+, Microsoft Edge 120+ |
| **Resolución de pantalla** | Mínimo 1366×768 px |
| **Datos de prueba** | Maestros precargados: fornecedores, clientes, productos (con y sin `controlar_estoque`), ≥ 2 locales de estoque, condiciones de pago variadas; fixtures adicionales para volumen: 50 productos, 200 movimientos |
| **Usuarios de prueba** | (1) Administrador con todos los permisos; (2) Operativo sin `faturar_pedidocompra`; (3) Sin `consultar_estoque`; (4) Solo lectura sin escritura |
| **Herramientas de medición** | DevTools del navegador (pestaña Network) para tiempos de respuesta |
| **Aislamiento entre ciclos** | Restauración desde fixtures entre ciclos de prueba |

---

## 9. Criterios de entrada y salida

### 9.1 Criterios de entrada

- Plan de Pruebas Unitarias/Funcionales concluido: cobertura ≥ 85%, tasa de éxito ≥ 95%.
- Plan de Pruebas de Integración concluido: sin defectos críticos abiertos en los flujos PI-01 a PI-07.
- Sistema Django desplegado y estable en el entorno Docker de pruebas.
- Base de datos inicializada con datos maestros y fixtures requeridos (incluyendo fixtures de volumen).
- Locale del servidor validado como operativo.
- WeasyPrint operativo (generación de un PDF de prueba).
- Los cuatro perfiles de usuario de prueba creados con los permisos correspondientes.
- Navegadores Chrome, Firefox y Edge disponibles con versiones mínimas requeridas.
- Este plan aprobado por el responsable del proyecto.

### 9.2 Criterios de salida

- 100% de los casos de prioridad **Alta** ejecutados.
- Al menos 90% del total de casos ejecutados.
- 0 defectos críticos o bloqueantes abiertos, en particular:
  - Sin errores HTTP 500 no controlados expuestos al usuario.
  - Sin accesos no autorizados posibles a URLs protegidas.
  - Sin inconsistencias de stock observables en `consultaestoque`.
- Todos los umbrales de rendimiento (RNF-REN) dentro del rango, o con plan de mitigación documentado para los que los superen.
- Defectos de prioridad alta resueltos o con mitigación aceptada.
- Informe de cierre elaborado y aprobado.

---

## 10. Riesgos

| # | Riesgo | Probabilidad actualizada | Impacto | Mitigación | Notas de actualización |
| :- | :--- | :--- | :--- | :--- | :--- |
| 1 | ~~Señal `pre_delete` no revierte `TransferenciaEstoque` al eliminar~~ | **Baja** *(actualizado)* | Alto | PS-EST-04 eliminado por solapamiento | El Plan de Aceptación ejecutó EST01-CPA-006 "Eliminación de Transferencia y reversión" con resultado **Exitoso**, lo que indica que la señal sí maneja transferencias correctamente. Riesgo reducido de Media a Baja. |
| 2 | Señal de reversión falla con `estoque_atual = None` en productos sin control → posible HTTP 500 | **Media** | Medio | Ejecutar PS-EST-04 dirigido a este escenario | No existe caso equivalente en ningún plan anterior. Sigue siendo un riesgo activo. |
| 3 | Locale del servidor no configurado → fallo al importar los módulos | **Baja-Media** | Alto | Criterio de entrada obligatorio | Validar antes de iniciar el ciclo. Si falla, suspender hasta resolución. |
| 4 | Falta de validación para transferencia con mismo local origen/destino | **Media** | Medio | Ejecutar PS-EST-03 | No hay evidencia de validación cruzada en el formulario. Si no existe, reportar como defecto de prioridad media. |
| 5 | Herencia multi-tabla (`Compra.get_child()`) puede generar registros huérfanos ante operaciones de copia interrumpidas | **Baja** | Medio | Observar durante PS-COM-02, PS-VEN-02 | Verificar que los listados y detalles de documentos copiados no generen errores. |
| 6 | Eliminación de `CondicaoPagamento` desde Ventas pone en `NULL` datos de Compras sin notificar al usuario | **Baja** | Medio | Cubrir mediante PS-INT-05 | Documentar el comportamiento observado en la compra afectada. |
| 7 | El flujo "Eliminar pedido recibido + reversión" **falló** en el Plan de Aceptación (COM03-CPA-008 = Fallido) | **Alta** | Alto | Cubrir mediante PS-INT-01 y PS-INT-04 | COM03-CPA-008 registró fallo en UAT, lo que sugiere un defecto real en la eliminación de pedidos recibidos o en la reversión de su impacto en el inventario. Estos casos deben ejecutarse con prioridad. |
| 8 | Diferencias de configuración entre el entorno Docker de sistema y el entorno de desarrollo local pueden generar falsos positivos | **Media** | Medio | Documentar configuración exacta al inicio del ciclo | Verificar todos los criterios de entrada antes de la primera prueba. |

---

## Anexo A — Mapa de cobertura entre niveles de prueba

Esta tabla muestra exactamente qué aspecto de cada requisito es verificado en cada nivel, eliminando toda ambigüedad sobre dónde vive cada prueba.

| Requisito | Plan Unitario / Funcional | Plan Integración | Plan Aceptación | **Plan Sistema (este plan)** |
| :--- | :--- | :--- | :--- | :--- |
| RF-COM-01 | Fórmulas, validaciones de campo, CRUD básico, filtros de listado | — | COM01-CPA-001 al 010 (cancelar, copiar, vencimientos, descuento negativo) | Verificar que la opción de conversión desaparece en UI post-cancelación; herencia exhaustiva de campos al copiar; PDF de presupuesto (no pedido); persistencia del formset de pagamento |
| RF-COM-02 | — | Interfaces ORM/signals de conversión | COM02-CPA-001 al 008 (conversión, herencia, estados) ✅ **completamente cubierto** | — *(sin casos en este plan)* |
| RF-COM-03 | CRUD pedido, campos disabled, filtros | Flujo Compra→Inventario (ORM) | COM03-CPA-001 al 010 (recibir con/sin stock, PDF, cancelar, parcelas, atrasados) | Copiar pedido; flujo completo UI con reversión (PS-INT-01); cancelar pedido recibido (PS-INT-04); **+ volumen, rendimiento, seguridad** |
| RF-VEN-01 | Fórmulas ICMS/IPI/rateo, validaciones | — | VEN01-CPA-001 al 008 (cancelar, copiar, vencimientos, descuento) | Verificar bloqueo conversión en UI; herencia exhaustiva; PDF de presupuesto venta; generación de cuotas automáticas; ind_final; **+ volumen, usabilidad** |
| RF-VEN-02 | — | — | VEN02-CPA-001 al 008 (conversión, herencia, estados, cliente inactivo) ✅ **completamente cubierto** | — *(sin casos en este plan)* |
| RF-VEN-03 | CRUD pedido, campos disabled, filtros | Flujo Ventas→Inventario (ORM), AJAX | VEN03-CPA-001 al 010 (con/sin stock, PDF, cancelar, flete, parcelas) | Copiar pedido venta; flujo PS-INT-05 (CondicaoPagamento cruzado); **+ rendimiento, seguridad** |
| RF-EST-01 | Señal `pre_delete` (lógica de código) | Interfaces concurrentes, rollback, trazabilidad (PI-05, PI-06, PI-07) | EST01-CPA-001 al 010 (entradas/salidas/transferencias, reversiones, cantidad cero) | Asociación entrada→pedido compra visible en UI; asociación salida→pedido venta en UI; transferencia mismo local (riesgo); eliminar movimiento con producto sin control (riesgo); flujos combinados; **+ volumen** |
| RF-EST-02 | — | Integridad referencial a nivel BD | EST02-CPA-001 al 008 (CRUD locales, consultas filtradas, eliminar local en uso) ✅ **completamente cubierto** | Mensaje de error claro al usuario al eliminar local en uso (ángulo de usabilidad); **+ usabilidad** |


