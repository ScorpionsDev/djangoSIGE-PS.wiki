# Documento de Diseño de Casos de Pruebas - DjangoSIGE

# Índice

- [1. Introducción](#1-introducción)
    - [1.1. Propósito](#11-propósito)
    - [1.2. Alcance](#12-alcance)
    - [1.3. Referencias](#13-referencias)

- [2. Requisitos Funcionales a cubrir](#2-requisitos-funcionales-a-cubrir)

- [3. Metodología de diseño](#3-metodología-de-diseño)
    - [3.1. Técnicas de Caja Negra utilizadas](#31-técnicas-de-caja-negra-utilizadas)

- [4. Casos de Prueba](#4-casos-de-prueba)
    - [4.1. Estructura de Casos de Prueba](#41-estructura-de-casos-de-prueba)
    - [4.2. Desarrollo de los Casos de Prueba](#42-desarrollo-de-los-casos-de-prueba)
        - [4.2.1. Gestión de Orçamentos de Compra](#421-gestión-de-orçamentos-de-compra)
        - [4.2.2. Conversión de Orçamento a Pedido](#422-conversión-de-orçamento-a-pedido)
        - [4.2.3. Gestión de Pedidos de Compra](#423-gestión-de-pedidos-de-compra)
        - [4.2.4. Gestión de Orçamentos de Venda](#424-gestión-de-orçamentos-de-venda)
        - [4.2.5. Conversión de Orçamento a Pedido de Venda](#425-conversión-de-orçamento-a-pedido-de-venda)
        - [4.2.6. Gestión de Pedidos de Venda](#426-gestión-de-pedidos-de-venda)
        - [4.2.7. Gestión de Movimientos de Estoque](#427-gestión-de-movimientos-de-estoque)
        - [4.2.8. Gestión de Locales y Consulta de Estoque](#428-gestión-de-locales-y-consulta-de-estoque)

- [5. Matriz de Trazabilidad](#5-matriz-de-trazabilidad)

- [6. Conclusiones](#6-conclusiones)

## 1. Introducción

### 1.1. Propósito

El propósito de este documento es definir, estructurar y detallar el diseño de los casos de prueba de caja negra para los procesos comerciales y de inventario del ERP DjangoSIGE. Se busca asegurar que las reglas de negocio críticas se ejecuten correctamente en el entorno unificado de QA antes de cualquier liberación.

### 1.2. Alcance

Este documento abarca exclusivamente el diseño de pruebas funcionales de caja negra aplicadas a los módulos de Compras, Ventas y Estoque. No se validan aquí aspectos de arquitectura interna de código, consultas crudas a la base de datos ni el rendimiento del entorno de despliegue Docker.

### 1.3. Referencias

- Documento de Plan de Pruebas Unitarias y Funcionales - DjangoSIGE.  
- Especificación de Requisitos de Usuario para el sistema ERP.
- Estándar ISO/IEC/IEEE 29119 para documentación de pruebas de software.  

## 2. Requisitos Funcionales a cubrir

A continuación, se detallan los requisitos funcionales cubiertos por el conjunto de pruebas elaborado:

| Código | Módulo | Nombre del Requisito / Proceso | Prioridad |
| :--- | :--- | :--- | :--- |
| RF-COM-01 | Compras | Gestión de Presupuesto de Compra| Alta |
| RF-COM-02 | Compras | Conversión de Presupuesto a Pedido | Alta |
| RF-COM-03 | Compras | Gestión de Pedidos de Compra | Alta |
| RF-VEN-01 | Ventas | Gestión de Presupuesto de Venta | Alta |
| RF-VEN-02 | Ventas | Conversión de Presupuesto a Pedido de Venta | Alta |
| RF-VEN-03 | Ventas | Gestión de Pedidos de Venta | Alta |
| RF-EST-01 | Estoque | Gestión de Movimientos de Estoque (Entrada, Salida, Transferencia) | Alta |
| RF-EST-02 | Estoque | Gestión de Locales y Consulta de Estoque | Media |


## 3. Metodología de diseño

### 3.1. Técnicas de Caja Negra utilizadas

- Partición de Equivalencia (PE): Aplicada en formularios de registro (proveedores, productos) para segregar datos de entrada en clases procesables válidas y rechazos obligatorios por formato.  
- Análisis de Valores Límite (AVL): Enfocada en las restricciones numéricas del sistema, tales como cantidades de stock cero, precios unitarios negativos o caracteres límite en los campos de texto del ERP.  
- Tabla de Decisión (TD): Utilizada en las reglas del módulo de Ventas y Compras donde la combinación de múltiples factores (tipo de cliente, origen fiscal y tipo de producto) determina el cálculo finalizado del impuesto o estado del pedido.  
- Transición de Estados (TE): Implementada para validar el ciclo de vida dinámico de los documentos comerciales y de inventario, asegurando que un pedido no salte estados sin cumplir las precondiciones del negocio

## 4. Casos de Prueba

### 4.1. Estructura de Casos de Prueba

Cada caso de prueba será descrito siguiendo una estructura estandarizada:

- **ID:** Código identificador único del caso de prueba (ej., `CP-001`).
- **Funcionalidad:** Breve título que indique el propósito de la prueba.
- **Descripción:** Explicación clara y concisa del objetivo del caso de prueba.
- **Requisito Asociado:** Código o referencia del requerimiento funcional asociado.
- **Precondiciones:** Condiciones que deben cumplirse antes de ejecutar la prueba.
- **Datos de Entrada:** Información o parámetros requeridos para ejecutar la prueba.
- **Pasos de Ejecución:** Secuencia detallada de acciones que debe seguir el evaluador.
- **Técnicas de Pruebas:** Técnica de caja negra utilizada para diseñar el caso.
- **Prioridad:** Nivel de importancia del caso (Alta, Media, Baja).

---

### 4.2. Desarrollo de los Casos de Prueba

#### 4.2.1. Gestión de Orçamentos de Compra

| Campo | Especificación |
| :--- | :--- |
| **ID** | `CPF-COM-01` |
| **Funcionalidad** | Gestión de Orçamentos de Compra |
| **Descripción** | Verificar que el sistema permite crear, editar, copiar, cancelar y listar orçamentos de compra, incluyendo el control de vencimientos. |
| **Requisito Asociado** | `RF-COM-01` |
| **Precondiciones** | Usuario autenticado. Existen proveedores y productos registrados en el sistema. Existe al menos un local de estoque configurado. |
| **Datos de Entrada** | `fornecedor`, `data_emissao`, `data_vencimento`, `status`, `tipo_desconto`, `desconto`, `frete`, `seguro`, `despesas`, `valor_total`, `local_dest`, ítems de compra (producto, cantidad, valor unitario, subtotal), parcelas de pago. |
| **Pasos de Ejecución** | 1. Autenticarse en el sistema.<br>2. Navegar al módulo Compras → Orçamentos.<br>3. Hacer clic en "Novo Orçamento".<br>4. Completar el formulario con los datos de entrada.<br>5. Agregar al menos un ítem de compra.<br>6. Enviar el formulario.<br>7. Verificar redirección a la lista de orçamentos.<br>8. Seleccionar el orçamento creado y editarlo.<br>9. Copiar el orçamento y verificar la creación del duplicado.<br>10. Cancelar el orçamento y verificar el cambio de estado.<br>11. Verificar que orçamentos vencidos aparecen en la lista correspondiente. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores Límite, Tablas de Decisión, Transición de Estados |
| **Prioridad** | Alta |

- **Partición de equivalencia (COM01-PE):**
  - **Fornecedor:** Clase Válida: proveedor existente seleccionado. Clase No Válida: campo vacío.
  - **Data de Emissão:** Clase Válida: fecha con formato dd/mm/yyyy. Clase No Válida: vacío, formato inválido.
  - **Data de Vencimento:** Clase Válida: fecha futura o igual a hoy. Clase No Válida: vacío (orçamento sin vencimiento definido).
  - **Ítems:** Clase Válida: al menos un ítem con cantidad > 0 y valor unitario > 0. Clase No Válida: sin ítems, cantidad = 0.
  - **Desconto:** Clase Válida: valor >= 0. Clase No Válida: valor negativo.

- **Valores Límite (COM01-VL):**
  - **Cantidad de ítems:** L. Inf. Válido: 1 ítem | L. Inf. No Válido: 0 ítems.
  - **Desconto (valor fijo):** L. Inf. Válido: 0,00 | L. Sup. Válido: igual al valor total.
  - **Data de Vencimento:** L. Válido: fecha = hoy (vence hoy) | L. No Válido: fecha = ayer (vencido).

- **Tablas de Decisión (COM01-TD):**
  - `COM01-TD-001`: Fornecedor válido + ítems válidos + fecha válida → Orçamento creado exitosamente.
  - `COM01-TD-002`: Fornecedor vacío + resto válido → Error: campo fornecedor obligatorio.
  - `COM01-TD-003`: Sin ítems + resto válido → Error: al menos un ítem requerido.
  - `COM01-TD-004`: Fornecedor válido + ítems válidos + vencimento = ayer → Orçamento creado y aparece en lista "Vencidos".
  - `COM01-TD-005`: Fornecedor válido + ítems válidos + vencimento = hoy → Orçamento aparece en lista "Vence Hoje".

- **Transición de Estados (COM01-TS):**
  - `Aberto` → (cancelar) → `Cancelado`
  - `Aberto` → (vencimento < hoy) → aparece en lista Vencidos (estado lógico, no de BD)
  - `Aberto` → (convertir) → genera `PedidoCompra` (ver RF-COM-03)

**Catálogo de Pruebas:**

| ID | Datos de Entrada | Resultado Esperado | Obs. |
| :--- | :--- | :--- | :--- |
| COM01-CP-001 | fornecedor=1, data_emissao=16/07/2024, data_vencimento=31/07/2024, produto=1, quantidade=2, valor_unit=100,00, subtotal=180,00, desconto=20,00, valor_total=460,00 | Orçamento creado y listado correctamente | f+ |
| COM01-CP-002 | fornecedor=vacío, data_emissao=16/07/2024, produto=1, quantidade=2, valor_unit=100,00 | Error: campo fornecedor obligatorio | f- |
| COM01-CP-003 | fornecedor=1, data_emissao=16/07/2024, sin ítems (TOTAL_FORMS=0) | Error: formulario inválido sin ítems | f- |
| COM01-CP-004 | Orçamento seleccionado de la lista, observacoes='Orçamento editado.', resto sin cambios | Orçamento editado y cambios persistidos | f+ |
| COM01-CP-005 | Orçamento seleccionado de la lista | Orçamento copiado genera duplicado editable | f+ |
| COM01-CP-006 | Orçamento seleccionado de la lista en estado Aberto | Status cambia a Cancelado | f+ |
| COM01-CP-007 | fornecedor=1, data_vencimento=05/06/2026 (fecha de ayer) | Orçamento aparece en lista Vencidos | f+ |
| COM01-CP-008 | fornecedor=1, data_vencimento=06/06/2026 (fecha de hoy) | Orçamento aparece en lista Vence Hoje | f+ |
| COM01-CP-009 | Orçamento seleccionado de la lista | Orçamento eliminado desaparece de la lista | f+ |
---

#### 4.2.2. Conversión de Orçamento a Pedido

| Campo | Especificación |
| :--- | :--- |
| **ID** | `CPF-COM-02` |
| **Funcionalidad** | Conversión de Orçamento a Pedido de Compra |
| **Descripción** | Verificar que el sistema genera correctamente un Pedido de Compra a partir de un Orçamento existente, manteniendo la referencia y los datos originales. |
| **Requisito Asociado** | `RF-COM-02` |
| **Precondiciones** | Usuario autenticado. Existe al menos un Orçamento de Compra en estado "Aberto". |
| **Dados de Entrada** | `pk` del orçamento origen (seleccionado de la lista). |
| **Pasos de Ejecución** | 1. Autenticarse en el sistema.<br>2. Navegar a la lista de Orçamentos.<br>3. Seleccionar un orçamento en estado "Aberto".<br>4. Hacer clic en "Gerar Pedido de Compra".<br>5. Verificar que se abre el formulario de pedido pre-completado.<br>6. Verificar que el pedido generado referencia al orçamento origen.<br>7. Confirmar que el objeto creado es de tipo PedidoCompra. |
| **Técnicas de Pruebas** | Partición de equivalencia, Transición de Estados |
| **Prioridad** | Alta |

- **Partición de equivalencia (COM02-PE):**
  - **Orçamento origen:** Clase Válida: orçamento existente en estado "Aberto". Clase No Válida: ID inexistente, orçamento ya cancelado.

- **Transición de Estados (COM02-TS):**
  - `OrcamentoCompra (Aberto)` → (gerar pedido) → `PedidoCompra (Aberto)` con referencia `orcamento_id`.

**Catálogo de Pruebas:**

| ID | Datos de Entrada | Resultado Esperado | Obs. |
| :--- | :--- | :--- | :--- |
| COM02-CP-001 | Orçamento en estado Aberto seleccionado de la lista | Pedido generado con referencia orcamento_id correcto | f+ |
| COM02-CP-002 | Orçamento en estado Aberto seleccionado de la lista | Formulario pre-completado con fornecedor, ítems y valor del orçamento origen | f+ |
| COM02-CP-003 | Orçamento en estado Aberto seleccionado de la lista | Objeto creado es instancia de PedidoCompra | f+ |
| COM02-CP-004 | pk=99999 (ID inexistente en el sistema) | Error 404 — recurso no encontrado | f- |
---

#### 4.2.3. Gestión de Pedidos de Compra

| Campo | Especificación |
| :--- | :--- |
| **ID** | `CPF-COM-03` |
| **Funcionalidad** | Gestión de Pedidos de Compra |
| **Descripción** | Verificar que el sistema permite crear, editar, copiar, cancelar y listar pedidos de compra, incluyendo el control de fechas de entrega. |
| **Requisito Asociado** | `RF-COM-03` |
| **Precondiciones** | Usuario autenticado. Existen proveedores y productos registrados. Existe al menos un local de estoque configurado. |
| **Dados de Entrada** | `fornecedor`, `data_emissao`, `data_entrega`, `status`, `tipo_desconto`, `desconto`, `frete`, `seguro`, `despesas`, `valor_total`, `local_dest`, `movimentar_estoque`, ítems de compra, parcelas de pago. |
| **Pasos de Ejecución** | 1. Autenticarse en el sistema.<br>2. Navegar al módulo Compras → Pedidos.<br>3. Hacer clic en "Novo Pedido de Compra".<br>4. Completar el formulario con los datos de entrada.<br>5. Agregar al menos un ítem de compra.<br>6. Enviar el formulario.<br>7. Verificar redirección a la lista de pedidos.<br>8. Seleccionar el pedido creado y editarlo.<br>9. Copiar el pedido y verificar la creación del duplicado.<br>10. Cancelar el pedido y verificar el cambio de estado.<br>11. Verificar que pedidos con entrega vencida aparecen en lista "Atrasados".<br>12. Verificar que pedidos con entrega hoy aparecen en lista "Entrega Hoje". |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores Límite, Tablas de Decisión, Transición de Estados |
| **Prioridad** | Alta |

- **Partición de equivalencia (COM03-PE):**
  - **Fornecedor:** Clase Válida: proveedor existente. Clase No Válida: vacío.
  - **Data de Entrega:** Clase Válida: fecha futura o igual a hoy. Clase No Válida: vacío (sin fecha definida).
  - **Ítems:** Clase Válida: al menos un ítem con cantidad > 0. Clase No Válida: sin ítems, cantidad = 0.
  - **movimentar_estoque:** Clase Válida: True o False (ambos aceptados).

- **Valores Límite (COM03-VL):**
  - **Cantidad de ítems:** L. Inf. Válido: 1 ítem | L. Inf. No Válido: 0 ítems.
  - **Data de Entrega:** L. Válido: fecha = hoy (entrega hoy) | L. No Válido: fecha = ayer (atrasado).

- **Tablas de Decisión (COM03-TD):**
  - `COM03-TD-001`: Fornecedor válido + ítems válidos + fecha válida → Pedido creado exitosamente.
  - `COM03-TD-002`: Fornecedor vacío + resto válido → Error: campo fornecedor obligatorio.
  - `COM03-TD-003`: Sin ítems + resto válido → Error: al menos un ítem requerido.
  - `COM03-TD-004`: Fecha entrega = ayer → Pedido creado y aparece en lista "Atrasados".
  - `COM03-TD-005`: Fecha entrega = hoy → Pedido aparece en lista "Entrega Hoje".
  - `COM03-TD-006`: `movimentar_estoque=False` → Pedido creado sin afectar stock al recibir.

- **Transición de Estados (COM03-TS):**
  - `Aberto` → (cancelar) → `Cancelado`
  - `Aberto` → (receber) → `Recebido` 
  - `Aberto` → (data_entrega < hoy) → aparece en lista Atrasados

**Catálogo de Pruebas:**

| ID | Datos de Entrada | Resultado Esperado | Obs. |
| :--- | :--- | :--- | :--- |
| COM03-CP-001 | fornecedor=1, data_emissao=16/07/2024, data_entrega=31/07/2024, produto=1, quantidade=2, valor_unit=100,00, subtotal=180,00, desconto=20,00, valor_total=460,00, movimentar_estoque=True | Pedido creado y listado correctamente | f+ |
| COM03-CP-002 | fornecedor=vacío, data_emissao=16/07/2024, data_entrega=31/07/2024, produto=1, quantidade=2, valor_unit=100,00 | Error: campo fornecedor obligatorio | f- |
| COM03-CP-003 | fornecedor=1, data_emissao=16/07/2024, data_entrega=31/07/2024, sin ítems (TOTAL_FORMS=0) | Error: formulario inválido sin ítems | f- |
| COM03-CP-004 | Pedido seleccionado de la lista, observacoes='Pedido editado.', resto sin cambios | Pedido editado y cambios persistidos | f+ |
| COM03-CP-005 | Pedido seleccionado de la lista | Pedido copiado genera duplicado editable | f+ |
| COM03-CP-006 | Pedido seleccionado de la lista en estado Aberto | Status cambia a Cancelado | f+ |
| COM03-CP-007 | fornecedor=1, data_entrega=05/06/2026 (fecha de ayer), movimentar_estoque=True | Pedido aparece en lista Atrasados | f+ |
| COM03-CP-008 | fornecedor=1, data_entrega=06/06/2026 (fecha de hoy), movimentar_estoque=True | Pedido aparece en lista Entrega Hoje | f+ |
| COM03-CP-009 | Pedido seleccionado de la lista | Pedido eliminado desaparece de la lista | f+ |
| COM03-CP-010 | Pedido seleccionado de la lista, movimentar_estoque=False, produto con controlar_estoque=True | Recepción del pedido no genera movimiento de stock | f+ |

#### 4.2.4. Gestión de Orçamentos de Venda

| Campo | Especificación |
| :--- | :--- |
| **ID** | `CPF-VEN-01` |
| **Funcionalidad** | Gestión de Orçamentos de Venda |
| **Descripción** | Verificar que el sistema permite crear, editar, copiar, cancelar, generar PDF y listar orçamentos de venta, incluyendo el control de vencimientos. |
| **Requisito Asociado** | `RF-VEN-01` |
| **Precondiciones** | Usuario autenticado. Existen clientes y productos registrados en el sistema. Existe al menos un local de estoque configurado. |
| **Datos de Entrada** | `cliente`, `data_emissao`, `data_vencimento`, `status`, `tipo_desconto`, `desconto`, `frete`, `seguro`, `despesas`, `valor_total`, `local_orig`, `movimentar_estoque`, ítems de venta (producto, cantidad, valor unitario, subtotal), parcelas de pago. |
| **Pasos de Ejecución** | 1. Autenticarse en el sistema.<br>2. Navegar al módulo Ventas → Orçamentos.<br>3. Hacer clic en "Novo Orçamento".<br>4. Completar el formulario con los datos de entrada.<br>5. Agregar al menos un ítem de venta.<br>6. Enviar el formulario.<br>7. Verificar redirección a la lista de orçamentos.<br>8. Seleccionar el orçamento creado y editarlo.<br>9. Copiar el orçamento y verificar la creación del duplicado.<br>10. Cancelar el orçamento y verificar el cambio de estado.<br>11. Verificar que orçamentos vencidos aparecen en la lista correspondiente.<br>12. Generar el PDF del orçamento y verificar la descarga. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores Límite, Tablas de Decisión, Transición de Estados |
| **Prioridad** | Alta |

- **Partición de equivalencia (VEN01-PE):**
  - **Cliente:** Clase Válida: cliente existente seleccionado. Clase No Válida: campo vacío.
  - **Data de Emissão:** Clase Válida: fecha con formato dd/mm/yyyy. Clase No Válida: vacío, formato inválido.
  - **Data de Vencimento:** Clase Válida: fecha futura o igual a hoy. Clase No Válida: fecha pasada (vencida), vacío.
  - **Ítems:** Clase Válida: al menos un ítem con cantidad > 0 y valor unitario > 0. Clase No Válida: sin ítems, cantidad = 0.
  - **Desconto:** Clase Válida: valor >= 0. Clase No Válida: valor negativo.

- **Valores Límite (VEN01-VL):**
  - **Cantidad de ítems:** L. Inf. Válido: 1 ítem | L. Inf. No Válido: 0 ítems.
  - **Desconto (valor fijo):** L. Inf. Válido: 0,00 | L. Sup. Válido: igual al valor total.
  - **Data de Vencimento:** L. Válido: fecha = hoy (vence hoy) | L. No Válido: fecha = ayer (vencido).

- **Tablas de Decisión (VEN01-TD):**
  - `VEN01-TD-001`: Cliente válido + ítems válidos + fecha válida → Orçamento creado exitosamente.
  - `VEN01-TD-002`: Cliente vacío + resto válido → Error: campo cliente obligatorio.
  - `VEN01-TD-003`: Sin ítems + resto válido → Error: al menos un ítem requerido.
  - `VEN01-TD-004`: Cliente válido + ítems válidos + vencimento = ayer → Orçamento creado y aparece en lista "Vencidos".
  - `VEN01-TD-005`: Cliente válido + ítems válidos + vencimento = hoy → Orçamento aparece en lista "Vence Hoje".

- **Transición de Estados (VEN01-TS):**
  - `Aberto` → (cancelar) → `Cancelado`
  - `Aberto` → (gerar pedido) → `Baixado` (y genera un `PedidoVenda` referenciado)

**Catálogo de Pruebas:**

| ID | Datos de Entrada | Resultado Esperado | Obs. |
| :--- | :--- | :--- | :--- |
| VEN01-CP-001 | cliente=1, data_emissao=16/07/2024, data_vencimento=31/07/2024, produto=1, quantidade=2, valor_unit=100,00, subtotal=200,00, desconto=20,00, valor_total=180,00 | Orçamento de venta creado y listado correctamente | f+ |
| VEN01-CP-002 | cliente=vacío, data_emissao=16/07/2024, produto=1, quantidade=2 | Error: campo cliente obligatorio | f- |
| VEN01-CP-003 | cliente=1, data_emissao=16/07/2024, sin ítems (TOTAL_FORMS=0) | Error: formulario inválido sin ítems | f- |
| VEN01-CP-004 | Orçamento seleccionado, observacoes='Orçamento editado.', resto sin cambios | Orçamento editado y cambios persistidos | f+ |
| VEN01-CP-005 | Orçamento seleccionado de la lista | Orçamento copiado genera duplicado editable en estado Aberto | f+ |
| VEN01-CP-006 | Orçamento en estado Aberto seleccionado | Status cambia a Cancelado | f+ |
| VEN01-CP-007 | cliente=1, data_vencimento=05/06/2026 (fecha de ayer) | Orçamento aparece en lista Vencidos | f+ |
| VEN01-CP-008 | cliente=1, data_vencimento=06/06/2026 (fecha de hoy) | Orçamento aparece en lista Vence Hoje | f+ |
| VEN01-CP-009 | Orçamento seleccionado de la lista | Orçamento eliminado desaparece de la lista | f+ |
| VEN01-CP-010 | Orçamento seleccionado de la lista | Retorna el PDF generado con weasyprint con la información correspondiente | f+ |
---

#### 4.2.5. Conversión de Orçamento a Pedido de Venda

| Campo | Especificación |
| :--- | :--- |
| **ID** | `CPF-VEN-02` |
| **Funcionalidad** | Conversión de Orçamento a Pedido de Venda |
| **Descripción** | Verificar que el sistema genera correctamente un Pedido de Venda a partir de un Orçamento existente, cambiando su estado a "Baixado", manteniendo la referencia y los datos originales. |
| **Requisito Asociado** | `RF-VEN-02` |
| **Precondiciones** | Usuario autenticado. Existe al menos un Orçamento de Venda en estado "Aberto". |
| **Dados de Entrada** | `pk` del orçamento origen (seleccionado de la lista). |
| **Pasos de Ejecución** | 1. Autenticarse en el sistema.<br>2. Navegar a la lista de Orçamentos.<br>3. Seleccionar un orçamento en estado "Aberto".<br>4. Hacer clic en "Gerar Pedido de Venda".<br>5. Verificar que se abre el formulario de pedido pre-completado.<br>6. Verificar que el pedido generado tiene la referencia `orcamento_id`.<br>7. Confirmar que el estado del orçamento de origen cambió a "Baixado" (1). |
| **Técnicas de Pruebas** | Partición de equivalencia, Transición de Estados |
| **Prioridad** | Alta |

- **Partición de equivalencia (VEN02-PE):**
  - **Orçamento origen:** Clase Válida: orçamento existente en estado "Aberto". Clase No Válida: ID inexistente, orçamento ya cancelado o baixado.

- **Transición de Estados (VEN02-TS):**
  - `OrcamentoVenda (Aberto)` → (gerar pedido) → `OrcamentoVenda (Baixado)` & `PedidoVenda (Aberto)` con referencia al orçamento original.

**Catálogo de Pruebas:**

| ID | Datos de Entrada | Resultado Esperado | Obs. |
| :--- | :--- | :--- | :--- |
| VEN02-CP-001 | Orçamento en estado Aberto seleccionado | Pedido generado con referencia `orcamento_id` correcto | f+ |
| VEN02-CP-002 | Orçamento en estado Aberto seleccionado | Formulario pre-completado con cliente, ítems, descuento, frete y parcelas de pago del orçamento origen | f+ |
| VEN02-CP-003 | Orçamento en estado Aberto seleccionado | Estado del orçamento de origen cambia a Baixado (no editable en estado original) | f+ |
| VEN02-CP-004 | pk=99999 (ID inexistente en el sistema) | Error 404 — recurso no encontrado | f- |
---

#### 4.2.6. Gestión de Pedidos de Venda

| Campo | Especificación |
| :--- | :--- |
| **ID** | `CPF-VEN-03` |
| **Funcionalidad** | Gestión de Pedidos de Venda |
| **Descripción** | Verificar que el sistema permite crear, editar, copiar, cancelar, faturar, generar PDF y listar pedidos de venta, incluyendo el control de entregas y el impacto en stock. |
| **Requisito Asociado** | `RF-VEN-03` |
| **Precondiciones** | Usuario autenticado. Existen clientes y productos registrados. Existe al menos un local de estoque configurado. |
| **Dados de Entrada** | `cliente`, `data_emissao`, `data_entrega`, `status`, `tipo_desconto`, `desconto`, `frete`, `seguro`, `despesas`, `valor_total`, `local_orig`, `movimentar_estoque`, ítems de venta, parcelas de pago. |
| **Pasos de Ejecución** | 1. Autenticarse en el sistema.<br>2. Navegar al módulo Ventas → Pedidos.<br>3. Hacer clic en "Novo Pedido de Venda".<br>4. Completar el formulario con los datos de entrada.<br>5. Agregar al menos un ítem de venta.<br>6. Enviar el formulario.<br>7. Verificar redirección a la lista de pedidos.<br>8. Seleccionar el pedido creado y editarlo.<br>9. Copiar el pedido y verificar la creación del duplicado.<br>10. Cancelar el pedido y verificar el cambio de estado.<br>11. Verificar que pedidos con entrega vencida aparecen en la lista "Atrasados".<br>12. Verificar que pedidos con entrega hoy aparecen en la lista "Entrega Hoje".<br>13. Faturar el pedido y comprobar el descuento físico del stock en el almacén de origen si `movimentar_estoque=True`. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores Límite, Tablas de Decisión, Transición de Estados |
| **Prioridad** | Alta |

- **Partición de equivalencia (VEN03-PE):**
  - **Cliente:** Clase Válida: cliente existente. Clase No Válida: vacío.
  - **Data de Entrega:** Clase Válida: fecha futura o igual a hoy. Clase No Válida: vacío (sin fecha definida).
  - **Ítems:** Clase Válida: al menos un ítem con cantidad > 0. Clase No Válida: sin ítems, cantidad = 0.
  - **movimentar_estoque:** Clase Válida: True o False.

- **Valores Límite (VEN03-VL):**
  - **Cantidad de ítems:** L. Inf. Válido: 1 ítem | L. Inf. No Válido: 0 ítems.
  - **Data de Entrega:** L. Válido: fecha = hoy (entrega hoy) | L. No Válido: fecha = ayer (atrasado).

- **Tablas de Decisión (VEN03-TD):**
  - `VEN03-TD-001`: Cliente válido + ítems válidos + fecha entrega válida → Pedido creado exitosamente.
  - `VEN03-TD-002`: Cliente vacío + resto válido → Error: campo cliente obligatorio.
  - `VEN03-TD-003`: Sin ítems + resto válido → Error: al menos un ítem requerido.
  - `VEN03-TD-004`: Fecha entrega = ayer → Pedido creado y aparece en lista "Atrasados".
  - `VEN03-TD-005`: Fecha entrega = hoy → Pedido aparece en lista "Entrega Hoje".
  - `VEN03-TD-006`: `movimentar_estoque=True` + Faturar → Descuenta stock físico de los productos controlados del `local_orig`.
  - `VEN03-TD-007`: `movimentar_estoque=False` + Faturar → Cambia el estado a faturado sin alterar el stock.

- **Transición de Estados (VEN03-TS):**
  - `Aberto` → (cancelar) → `Cancelado`
  - `Aberto` → (faturar) → `Faturado`

**Catálogo de Pruebas:**

| ID | Datos de Entrada | Resultado Esperado | Obs. |
| :--- | :--- | :--- | :--- |
| VEN03-CP-001 | cliente=1, data_emissao=16/07/2024, data_entrega=31/07/2024, produto=1, quantidade=2, valor_unit=100,00, subtotal=200,00, descuento=20,00, valor_total=180,00, movimentar_estoque=True | Pedido creado y listado correctamente | f+ |
| VEN03-CP-002 | cliente=vacío, data_emissao=16/07/2024, data_entrega=31/07/2024, produto=1, quantidade=2 | Error: campo cliente obligatorio | f- |
| VEN03-CP-003 | cliente=1, data_emissao=16/07/2024, data_entrega=31/07/2024, sin ítems (TOTAL_FORMS=0) | Error: formulario inválido sin ítems | f- |
| VEN03-CP-004 | Pedido seleccionado, observacoes='Pedido editado.', resto sin cambios | Pedido editado y cambios persistidos | f+ |
| VEN03-CP-005 | Pedido seleccionado de la lista | Pedido copiado genera duplicado editable en estado Aberto | f+ |
| VEN03-CP-006 | Pedido seleccionado de la lista en estado Aberto | Status cambia a Cancelado | f+ |
| VEN03-CP-007 | cliente=1, data_entrega=05/06/2026 (fecha de ayer), movimentar_estoque=True | Pedido aparece en lista Atrasados | f+ |
| VEN03-CP-008 | cliente=1, data_entrega=06/06/2026 (fecha de hoy), movimentar_estoque=True | Pedido aparece en lista Entrega Hoje | f+ |
| VEN03-CP-009 | Pedido seleccionado de la lista | Pedido eliminado desaparece de la lista | f+ |
| VEN03-CP-010 | Pedido seleccionado de la lista, movimentar_estoque=True, produto con controlar_estoque=True | Al faturar el pedido, disminuye el stock físico del local de origen | f+ |
| VEN03-CP-011 | Pedido seleccionado de la lista | Retorna el PDF generado con weasyprint con la información del pedido | f+ |
---

#### 4.2.7. Gestión de Movimientos de Estoque

| Campo | Especificación |
| :--- | :--- |
| **ID** | `CPF-EST-01` |
| **Funcionalidad** | Gestión de Movimientos de Estoque (Entradas, Saídas, Transferencias) |
| **Descripción** | Verificar que el sistema permite registrar, listar y eliminar movimientos de Entrada, Saída y Transferencia de stock, asegurando que las existencias de los productos se actualicen correctamente de forma física y por local. |
| **Requisito Asociado** | `RF-EST-01` |
| **Precondiciones** | Usuario autenticado con permisos correspondientes. Existen locales de estoque y productos configurados con `controlar_estoque=True`. |
| **Dados de Entrada** | `data_movimento`, `tipo_movimento` (Ajuste, Entrada por compra, Saída por venta, etc.), `pedido_compra`, `pedido_venda`, `fornecedor`, `local_dest` (Entrada), `local_orig` (Saída), `local_estoque_orig` y `local_estoque_dest` (Transferencia), ítems de movimiento (producto, cantidad, valor unitario, subtotal). |
| **Pasos de Ejecución** | 1. Autenticarse en el sistema.<br>2. Navegar a Estoque → Movimentos.<br>3. Registrar una Entrada de estoque seleccionando `local_dest` y un producto.<br>4. Verificar el incremento en el stock del producto tanto a nivel global como específico para ese local.<br>5. Registrar una Saída de estoque seleccionando `local_orig` y un producto.<br>6. Validar que la salida reste existencias. Si la cantidad retirada es mayor que el stock local, el sistema debe limitar la cantidad retirada al stock disponible localmente.<br>7. Registrar una Transferencia de estoque de un local a otro.<br>8. Verificar que resta del origen y suma al destino.<br>9. Eliminar un movimiento y verificar la reversión del stock por signals. |
| **Técnicas de Pruebas** | Partición de equivalencia, Valores Límite, Tablas de Decisión, Transición de Estados |
| **Prioridad** | Alta |

- **Partición de equivalencia (EST01-PE):**
  - **Tipo de Movimiento:** Clase Válida: Entrada, Saída, Transferencia.
  - **Local de Destino/Origen:** Clase Válida: local existente. Clase No Válida: vacío.
  - **Quantidade:** Clase Válida: cantidad > 0. Clase No Válida: cantidad <= 0, no numérica.

- **Valores Límite (EST01-VL):**
  - **Quantidade de saída:** L. Inf. Válido: igual al stock disponible en el local | L. Sup. No Válido: stock disponible + 0.01.

- **Tablas de Decisión (EST01-TD):**
  - `EST01-TD-001`: Entrada registrada → aumenta `estoque_atual` global del producto y la cantidad en `ProdutoEstocado` para el local destino.
  - `EST01-TD-002`: Saída con cantidad menor o igual al stock local → disminuye `estoque_atual` global y local del producto.
  - `EST01-TD-003`: Saída con cantidad mayor al stock local → la cantidad a retirar se ajusta al stock del local y la cantidad local queda en 0.00.
  - `EST01-TD-004`: Transferencia con cantidad menor o igual al origen → disminuye en origen, aumenta en destino.
  - `EST01-TD-005`: Eliminar movimiento de Entrada → signal `reajusta_estoque_produtos` ejecuta resta del stock físico.
  - `EST01-TD-006`: Eliminar movimiento de Saída → signal ejecuta suma, devolviendo el producto al stock.

**Catálogo de Pruebas:**

| ID | Datos de Entrada | Resultado Esperado | Obs. |
| :--- | :--- | :--- | :--- |
| EST01-CP-001 | data_movimento=06/06/2026, local_dest=1, produto=1, quantidade=10.00, valor_unit=5.00 | Entrada registrada. El stock global y del local 1 aumenta en 10 unidades | f+ |
| EST01-CP-002 | data_movimento=06/06/2026, local_orig=1, produto=1, quantidade=5.00 | Saída registrada. El stock global y del local 1 disminuye en 5 unidades | f+ |
| EST01-CP-003 | data_movimento=06/06/2026, local_orig=1, produto=1, quantidade=100.00 (con stock de 5) | La cantidad retirada se ajusta a 5.00 y el stock local 1 queda en 0.00 | f+ |
| EST01-CP-004 | local_estoque_orig=1, local_estoque_dest=2, produto=1, quantidade=3.00 | Transferencia registrada. El stock del local 1 disminuye 3 y el del local 2 aumenta 3 | f+ |
| EST01-CP-005 | Eliminar movimiento de Entrada (ID key) de la lista | El movimiento se elimina y el stock del producto disminuye por signal | f+ |
| EST01-CP-006 | Eliminar movimiento de Saída (ID key) de la lista | El movimiento se elimina y el stock del producto aumenta por signal | f+ |
---

#### 4.2.8. Gestión de Locales y Consulta de Estoque

| Campo | Especificación |
| :--- | :--- |
| **ID** | `CPF-EST-02` |
| **Funcionalidad** | Gestión de Locales y Consulta de Estoque |
| **Descripción** | Verificar que el sistema permite crear, editar y listar locales de estoque, y realizar búsquedas de existencias filtradas por producto o por local. |
| **Requisito Asociado** | `RF-EST-02` |
| **Precondiciones** | Usuario autenticado. Permiso de consulta de stock y gestión de locales de estoque. |
| **Dados de Entrada** | `descricao` (Local), `produto` (filtro por ID), `local` (filtro por ID). |
| **Pasos de Ejecución** | 1. Autenticarse en el sistema.<br>2. Navegar a Estoque → Locais de estoque.<br>3. Crear un nuevo local de estoque ingresando la descripción.<br>4. Listar y editar el local de estoque creado.<br>5. Navegar a Estoque → Consulta de estoque.<br>6. Consultar sin filtros (debe listar todos los productos controlados con stock > 0).<br>7. Consultar filtrando por un producto específico.<br>8. Consultar filtrando por un local específico. |
| **Técnicas de Pruebas** | Partición de equivalencia |
| **Prioridad** | Media |

- **Partición de equivalencia (EST02-PE):**
  - **Descrição (Local):** Clase Válida: texto descriptivo. Clase No Válida: vacío.
  - **Filtro Produto:** Clase Válida: producto con controlar_estoque=True seleccionado. Clase No Válida: ID no registrado.
  - **Filtro Local:** Clase Válida: local existente seleccionado. Clase No Válida: ID no registrado.

**Catálogo de Pruebas:**

| ID | Datos de Entrada | Resultado Esperado | Obs. |
| :--- | :--- | :--- | :--- |
| EST02-CP-001 | descricao="Almacén de Repuestos" | Local de estoque creado y listado correctamente | f+ |
| EST02-CP-002 | descricao="" | Error: campo descrição es obligatorio | f- |
| EST02-CP-003 | Consulta sin parámetros | Muestra todos los productos controlados con stock actual superior a 0 | f+ |
| EST02-CP-004 | Consulta con produto=1 | Retorna únicamente el stock del producto con ID 1 | f+ |
| EST02-CP-005 | Consulta con local=1 | Retorna la lista de productos estocados en el local con ID 1 con stock superior a 0 | f+ |


## 5. Matriz de Trazabilidad

Esta matriz relaciona de manera directa los Requisitos Funcionales con los Casos de Prueba (CP) y clases de equivalencia encargados de su verificación:

| Requisito Funcional | Casos de Prueba que lo verifican |
| :--- | :--- |
| **RF-COM-01** (Gestión de Presupuesto de Compra) | `COM01-CP-001` al `COM01-CP-009` |
| **RF-COM-02** (Conversión de Presupuesto a Pedido de Compra) | `COM02-CP-001` al `COM02-CP-004` |
| **RF-COM-03** (Gestión de Pedidos de Compra) | `COM03-CP-001` al `COM03-CP-010` |
| **RF-VEN-01** (Gestión de Presupuesto de Venta) | `VEN01-CP-001` al `VEN01-CP-010` |
| **RF-VEN-02** (Conversión de Presupuesto a Pedido de Venta) | `VEN02-CP-001` al `VEN02-CP-004` |
| **RF-VEN-03** (Gestión de Pedidos de Venta) | `VEN03-CP-001` al `VEN03-CP-011` |
| **RF-EST-01** (Gestión de Movimientos de Estoque) | `EST01-CP-001` al `EST01-CP-006` |
| **RF-EST-02** (Gestión de Locales y Consulta de Estoque) | `EST02-CP-001` al `EST02-CP-005` |


## 6. Conclusiones

El presente diseño de casos de prueba de caja negra asegura una cobertura funcional completa de las operaciones comerciales fundamentales del ERP DjangoSIGE para los módulos de Compras, Ventas e Inventario (Estoque). A través de las técnicas de Partición de Equivalencia, Análisis de Valores Límite, Tablas de Decisión y Transición de Estados, se estructuró un conjunto de pruebas exhaustivo que garantiza que los flujos críticos de negocio funcionen de manera robusta y controlen adecuadamente los datos de entrada inválidos y los límites numéricos antes del paso a producción.
