# Documento de Diseño de Casos de Pruebas - DjangoSIGE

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
| RF-VEN-01 | Ventas |   | Alta |
| RF-VEN-02 | Ventas |  | Media |
| RF-VEN-03 | Ventas |  | Media |
| RF-EST-01 | Estoque |  | Alta |
| RF-EST-02 | Estoque |  | Alta |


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

- **Partición de equivalencia (COM03-PE):**
  - **Orçamento origen:** Clase Válida: orçamento existente en estado "Aberto". Clase No Válida: ID inexistente, orçamento ya cancelado.

- **Transición de Estados (COM03-TS):**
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

- **Valores Límite (COM04-VL):**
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



## 5. Matriz de Trazabilidad

Esta matriz relaciona de manera directa los Requisitos Funcionales con los Casos de Prueba (CP) y clases de equivalencia encargados de su verificación:

| Requisito Funcional | Casos de Prueba que lo verifican |
| :--- | :--- |


## 6. Conclusiones

