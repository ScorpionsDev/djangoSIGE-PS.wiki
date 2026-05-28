# Sistema de Gestión Integrado - djangoSIGE

## 1. Introducción

El plan de pruebas unitarias tiene como objetivo verificar el correcto funcionamiento, la integridad transaccional y el comportamiento lógico de los componentes del sistema de gestión empresarial **djangoSIGE**, desarrollado en **Python** y **Django**. Bajo la filosofía destructiva/constructiva de **Glenford J. Myers** (*The Art of Software Testing*), las pruebas se diseñan con el propósito explícito de encontrar fallas y comportamientos anómalos en el aislamiento de la capa de datos antes de proceder a etapas de integración o despliegue.

---

## 2. Objetivos

* **Verificar el funcionamiento de métodos y funciones:**
  Garantizar que las operaciones del Ciclo de Vida del ORM (como la sobreescritura de métodos `.delete()`) ejecuten los reajustes numéricos correspondientes en la persistencia de datos.

* **Detectar errores lógicos tempranos:**
  Identificar de manera inmediata fallas aritméticas en el balance de existencias (subdesbordamientos o adiciones incorrectas).

* **Validar entradas y salidas esperadas:**
  Corroborar mediante aserciones automatizadas (`assertEqual`) que el estado final de la base de datos coincida exactamente con las reglas de negocio tras una acción.

* **Garantizar estabilidad del sistema:**
  Mitigar el riesgo de regresiones de software cada vez que se altere la capa de modelos o la base de datos relacional.

---

## 3. Alcance

El presente plan de pruebas unitarias abarca la validación de los componentes críticos relacionados con:

* Operaciones CRUD implementadas mediante el ORM de Django.
* Métodos personalizados sobreescritos en modelos.
* Integridad de datos durante operaciones transaccionales.
* Validación de movimientos de inventario y actualización de existencias.
* Verificación de persistencia y sincronización de datos en la base de datos.
* Comprobación del comportamiento esperado ante escenarios válidos e inválidos.

No se incluyen pruebas de integración, pruebas de interfaz gráfica ni pruebas de rendimiento.

---

## 4. Herramientas utilizadas

* **Lenguaje:** Python
* **Framework de Desarrollo:** Django Web Framework (ORM Integrado)
* **Framework de Pruebas:** Django `TestCase` (basado sobre la biblioteca estándar `unittest` de Python)
* **Motor de Base de Datos para Pruebas:** SQLite (base de datos transaccional en memoria de descarte rápido)

---

## 5. Estrategia de pruebas

* **Se probará cada método individualmente:**
  Se validará el comportamiento independiente de cada vista y función del módulo, verificando que retornen correctamente el contexto y las respuestas HTTP esperadas.

* **Se usarán datos válidos e inválidos:**
  Se crearán registros de prueba con distintos estados y fechas para comprobar el funcionamiento de filtros, conteos y condiciones del dashboard.

* **Se validarán excepciones y errores:**
  Se probará el comportamiento del sistema ante la ausencia de registros, especialmente en la consulta de `MovimentoCaixa`, verificando que las excepciones sean manejadas correctamente.

* **Las pruebas serán automatizadas:**
  Las pruebas serán ejecutadas mediante el framework de pruebas de Django utilizando el comando `python manage.py test`, garantizando resultados reproducibles y consistentes.

---

# Casos de prueba

## 1. Pruebas de Módulo Principal

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Partición de equivalencia | `test_home_page_resolves` | Verificar resolución de URL principal `/` | La URL resuelve correctamente hacia `IndexView` |
| CP-02 | Validación HTTP | `test_home_page_get_request` | Acceder a la página principal | Respuesta HTTP 200 |
| CP-03 | Verificación de templates | `test_404_page` | Acceder a la página `/404/` | Renderiza `404.html` |
| CP-04 | Validación HTTP | `test_404_page` | Acceder a `/404/` | Respuesta HTTP 404 |
| CP-05 | Manejo de excepciones | `test_500_page` | Acceder a `/500/` con `DEBUG=True` | Renderiza `500.html` y responde HTTP 500 |
| CP-06 | Partición de equivalencia | `test_500_page` | Acceder a `/500/` con `DEBUG=False` | Renderiza `404.html` y responde HTTP 404 |
| CP-07 | Verificación de contexto | `test_home_page_context` | Verificar variables de contexto del dashboard | El contexto contiene `quantidade_cadastro`, `agenda_hoje` y `alertas` |
| CP-08 | Verificación de contexto | `test_home_page_has_current_date` | Verificar fecha actual en el contexto | Existe la variable `data_atual` |
| CP-09 | Manejo de excepciones | `test_home_page_without_movimento_caixa` | Acceder sin registros de `MovimentoCaixa` | El contexto contiene `saldo` sin generar errores |

---

## 2. Pruebas de Módulo Registros

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Partición de equivalencia | `test_add_views_get_request` | Acceder a vistas de agregar registros | Respuesta HTTP 200 |
| CP-02 | Verificación de permisos | `test_add_views_get_request` | Verificar permisos de acceso | Usuario sin permiso no accede |
| CP-03 | Partición de equivalencia | `test_add_pessoa_post_request` | Registrar persona con datos válidos | Registro exitoso |
| CP-04 | Verificación de templates | `test_add_pessoa_post_request` | Registro exitoso de persona | Renderiza `cadastro/pessoa_list.html` |
| CP-05 | Validación de formularios | `test_add_pessoa_post_request` | Enviar nombre vacío | Error "Este campo é obrigatório." |
| CP-06 | Partición de equivalencia | `test_add_produto_post_request` | Registrar producto válido | Registro exitoso |
| CP-07 | Verificación de templates | `test_add_produto_post_request` | Registro exitoso de producto | Renderiza `cadastro/produto/produto_list.html` |
| CP-08 | Validación de formularios | `test_add_produto_post_request` | Enviar código vacío | Error de campo obligatorio |
| CP-09 | Partición de equivalencia | `test_add_categoria_post_request` | Registrar categoría válida | Registro exitoso |
| CP-10 | Validación de formularios | `test_add_categoria_post_request` | Enviar categoría vacía | Error de campo obligatorio |
| CP-11 | Partición de equivalencia | `test_add_marca_post_request` | Registrar marca válida | Registro exitoso |
| CP-12 | Validación de formularios | `test_add_marca_post_request` | Enviar marca vacía | Error de campo obligatorio |
| CP-13 | Partición de equivalencia | `test_add_unidade_post_request` | Registrar unidad válida | Registro exitoso |
| CP-14 | Validación de formularios | `test_add_unidade_post_request` | Enviar sigla vacía | Error de campo obligatorio |
| CP-15 | Partición de equivalencia | `test_list_views_deletar_objeto` | Eliminar objeto desde vista de listado | Objeto eliminado correctamente |
| CP-16 | Partición de equivalencia | `test_list_views_deletar_objeto` | Eliminar producto bajo stock | Eliminación exitosa |
| CP-17 | Partición de equivalencia | `test_edit_pessoa_get_post_request` | Acceder a formulario de edición | HTTP 200 |
| CP-18 | Partición de equivalencia | `test_edit_pessoa_get_post_request` | Editar persona con datos válidos | Edición exitosa |
| CP-19 | Validación de formularios | `test_edit_pessoa_get_post_request` | Editar persona con nombre vacío | Error de campo obligatorio |
| CP-20 | Partición de equivalencia | `test_edit_produto_get_post_request` | Editar producto válido | Edición exitosa |
| CP-21 | Verificación de templates | `test_edit_produto_get_post_request` | Editar producto correctamente | Renderiza `cadastro/produto/produto_list.html` |
| CP-22 | Partición de equivalencia | `test_edit_categoria_get_post_request` | Editar categoría válida | Edición exitosa |
| CP-23 | Validación de formularios | `test_edit_categoria_get_post_request` | Editar categoría vacía | Error de campo obligatorio |
| CP-24 | Partición de equivalencia | `test_edit_marca_get_post_request` | Editar marca válida | Edición exitosa |
| CP-25 | Partición de equivalencia | `test_edit_unidade_get_post_request` | Editar unidad válida | Edición exitosa |
| CP-26 | Validación JSON | `test_info_cliente_post_request` | Solicitar información AJAX de cliente | Respuesta JSON válida |
| CP-27 | Validation JSON | `test_info_transportadora_post_request` | Solicitar información AJAX de transportadora | Respuesta JSON válida |
| CP-28 | Validación JSON | `test_info_fornecedor_post_request` | Solicitar información AJAX de proveedor | Respuesta JSON válida |
| CP-29 | Validación JSON | `test_info_produto_post_request` | Solicitar información AJAX de producto | Respuesta JSON válida |

---

## 3. Pruebas de Módulo de Compras

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Validación HTTP | `test_add_orcamento_compra_view_get_request` | Acceder a vista de agregar presupuesto de compra | Respuesta HTTP 200 |
| CP-02 | Validación HTTP | `test_add_pedido_compra_view_get_request` | Acceder a vista de agregar pedido de compra | Respuesta HTTP 200 |
| CP-03 | Partición de equivalencia | `test_add_orcamento_compra_view_post_request` | Registrar presupuesto de compra válido | Registro exitoso |
| CP-04 | Verificación de templates | `test_add_orcamento_compra_view_post_request` | Registro exitoso de presupuesto | Renderiza `orcamento_compra_list.html` |
| CP-05 | Validación de formularios | `test_add_orcamento_compra_view_post_request` | Enviar proveedor vacío | Error de campo obligatorio |
| CP-06 | Partición de equivalencia | `test_add_pedido_compra_view_post_request` | Registrar pedido de compra válido | Registro exitoso |
| CP-07 | Verificación de templates | `test_add_pedido_compra_view_post_request` | Registro exitoso de pedido | Renderiza `pedido_compra_list.html` |
| CP-08 | Validación de formularios | `test_add_pedido_compra_view_post_request` | Enviar proveedor vacío | Error de campo obligatorio |
| CP-09 | Partición de equivalencia | `test_list_orcamento_compra_view_deletar_objeto` | Eliminar presupuesto de compra | Eliminación exitosa |
| CP-10 | Valores límite | `test_list_orcamento_compra_vencido_view_deletar_objeto` | Eliminar presupuesto vencido | Eliminación exitosa |
| CP-11 | Valores límite | `test_list_orcamento_compra_vence_hoje_view_deletar_objeto` | Eliminar presupuesto que vence hoy | Eliminación exitosa |
| CP-12 | Partición de equivalencia | `test_list_pedido_compra_view_deletar_objeto` | Eliminar pedido de compra | Eliminación exitosa |
| CP-13 | Valores límite | `test_list_pedido_compra_atrasado_view_deletar_objeto` | Eliminar pedido atrasado | Eliminación exitosa |
| CP-14 | Valores límite | `test_list_pedido_compra_entrega_hoje_view_deletar_objeto` | Eliminar pedido con entrega hoy | Eliminación exitosa |
| CP-15 | Partición de equivalencia | `test_edit_orcamento_compra_get_post_request` | Editar presupuesto válido | Edición exitosa |
| CP-16 | Verificación de templates | `test_edit_orcamento_compra_get_post_request` | Editar presupuesto correctamente | Renderiza `orcamento_compra_list.html` |
| CP-17 | Partición de equivalencia | `test_edit_pedido_compra_get_post_request` | Editar pedido válido | Edición exitosa |
| CP-18 | Verificación de templates | `test_edit_pedido_compra_get_post_request` | Editar pedido correctamente | Renderiza `pedido_compra_list.html` |
| CP-19 | Validación JSON | `test_info_compra_post_request` | Solicitar información AJAX de compra | Respuesta JSON válida |
| CP-20 | Validación de contenido | `test_gerar_pdf_orcamento_compra` | Generar PDF de presupuesto | Content-Type `application/pdf` |
| CP-21 | Validación de contenido | `test_gerar_pdf_pedido_compra` | Generar PDF de pedido | Content-Type `application/pdf` |
| CP-22 | Partición de equivalencia | `test_gerar_pedido_compra` | Generar pedido desde presupuesto | Pedido creado correctamente |
| CP-23 | Verificación de objetos | `test_gerar_pedido_compra` | Verificar relación presupuesto-pedido | Pedido asociado al presupuesto |
| CP-24 | Partición de equivalencia | `test_copiar_pedido_compra` | Copiar pedido existente | Nuevo pedido generado |
| CP-25 | Verificación de templates | `test_copiar_pedido_compra` | Copia correcta de pedido | Renderiza `pedido_compra_edit.html` |
| CP-26 | Partición de equivalencia | `test_copiar_orcamento_compra` | Copiar presupuesto existente | Nuevo presupuesto generado |
| CP-27 | Verificación de templates | `test_copiar_orcamento_compra` | Copia correcta de presupuesto | Renderiza `orcamento_compra_edit.html` |
| CP-28 | Partición de equivalencia | `test_cancelar_pedido_compra` | Cancelar pedido de compra | Estado cambia a "Cancelado" |
| CP-29 | Partición de equivalencia | `test_cancelar_orcamento_compra` | Cancelar presupuesto de compra | Estado cambia a "Cancelado" |
| CP-30 | Manejo de persistencia | `test_receber_pedido_compra` | Recibir pedido de compra | Estado cambia a "Recebido" |
| CP-31 | Validación de stock | `test_receber_pedido_compra` | Verificar actualización de inventario | Stock actualizado correctamente |
| CP-32 | Validación de movimientos | `test_receber_pedido_compra` | Verificar generación de entrada de stock | Movimiento de entrada generado |

---

## 4. Pruebas de Módulo STOCK

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Validación HTTP | `test_consulta_estoque_get_request` | Acceder a consulta de stock | Respuesta HTTP 200 |
| CP-02 | Partición de equivalencia | `test_consulta_estoque_get_request_local` | Consultar stock filtrando por local | Respuesta HTTP 200 |
| CP-03 | Partición de equivalencia | `test_consulta_estoque_get_request_produto` | Consultar stock filtrando por producto | Respuesta HTTP 200 |
| CP-04 | Validación HTTP | `test_add_local_estoque_view_get_request` | Acceder a vista agregar local | Respuesta HTTP 200 |
| CP-05 | Validación HTTP | `test_add_entrada_estoque_view_get_request` | Acceder a vista agregar entrada | Respuesta HTTP 200 |
| CP-06 | Validación HTTP | `test_add_saida_estoque_view_get_request` | Acceder a vista agregar salida | Respuesta HTTP 200 |
| CP-07 | Validación HTTP | `test_add_transferencia_estoque_view_get_request` | Acceder a vista agregar transferencia | Respuesta HTTP 200 |
| CP-08 | Partición de equivalencia | `test_add_local_estoque_view_post_request` | Registrar local de stock válido | Registro exitoso |
| CP-09 | Validación de formularios | `test_add_local_estoque_view_post_request` | Enviar descripción vacía | Error de campo obligatorio |
| CP-10 | Partición de equivalencia | `test_add_entrada_estoque_view_post_request` | Registrar entrada de stock válida | Registro exitoso |
| CP-11 | Verificación de templates | `test_add_entrada_estoque_view_post_request` | Registrar entrada correctamente | Renderiza `movimento_estoque_list.html` |
| CP-12 | Validación de formularios | `test_add_entrada_estoque_view_post_request` | Enviar tipo de movimiento vacío | Error de campo obligatorio |
| CP-13 | Partición de equivalencia | `test_add_saida_estoque_view_post_request` | Registrar salida de stock válida | Registro exitoso |
| CP-14 | Verificación de templates | `test_add_saida_estoque_view_post_request` | Registrar salida correctamente | Renderiza `movimento_estoque_list.html` |
| CP-15 | Validación de formularios | `test_add_saida_estoque_view_post_request` | Enviar tipo de movimiento vacío | Error de campo obligatorio |
| CP-16 | Manejo de excepciones | `test_add_saida_estoque_view_post_request` | Retirar productos de local sin stock | Sistema maneja correctamente la operación |
| CP-17 | Valores límite | `test_add_saida_estoque_view_post_request` | Retirar cantidad mayor al stock actual | Error de validación en formset |
| CP-18 | Partición de equivalencia | `test_add_transferencia_estoque_view_post_request` | Registrar transferencia válida | Transferencia exitosa |
| CP-19 | Verificación de templates | `test_add_transferencia_estoque_view_post_request` | Registrar transferencia correctamente | Renderiza `movimento_estoque_list.html` |
| CP-20 | Valores límite | `test_add_transferencia_estoque_view_post_request` | Transferir producto con stock insuficiente | Sistema controla correctamente la operación |
| CP-21 | Validación de formularios | `test_add_transferencia_estoque_view_post_request` | Enviar cantidad de ítems vacía | Error de campo obligatorio |
| CP-22 | Partición de equivalencia | `test_list_entrada_estoque_view_deletar_objeto` | Eliminar entrada de stock | Eliminación exitosa |
| CP-23 | Partición de equivalencia | `test_list_saida_estoque_view_deletar_objeto` | Eliminar salida de stock | Eliminación exitosa |
| CP-24 | Partición de equivalencia | `test_list_transferencia_estoque_view_deletar_objeto` | Eliminar transferencia de stock | Eliminación exitosa |
| CP-25 | Partición de equivalencia | `test_list_todas_movimentacoes_estoque_view_deletar_objetos` | Eliminar movimientos de stock | Eliminación exitosa |
| CP-26 | Partición de equivalencia | `test_list_local_estoque_view_deletar_objeto` | Eliminar local de stock | Eliminación exitosa |
| CP-27 | Validación HTTP | `test_detalhar_entrada_estoque_get_request` | Visualizar detalle de entrada | Respuesta HTTP 200 |
| CP-28 | Verificación de templates | `test_detalhar_entrada_estoque_get_request` | Mostrar detalle de entrada | Renderiza `movimento_estoque_detail.html` |
| CP-29 | Validación HTTP | `test_detalhar_saida_estoque_get_request` | Visualizar detalle de salida | Respuesta HTTP 200 |
| CP-30 | Verificación de templates | `test_detalhar_saida_estoque_get_request` | Mostrar detalle de salida | Renderiza `movimento_estoque_detail.html` |
| CP-31 | Validación HTTP | `test_detalhar_transferencia_estoque_get_request` | Visualizar detalle de transferencia | Respuesta HTTP 200 |
| CP-32 | Verificación de templates | `test_detalhar_transferencia_estoque_get_request` | Mostrar detalle de transferencia | Renderiza `movimento_estoque_detail.html` |
| CP-33 | Partición de equivalencia | `test_edit_local_estoque_get_post_request` | Editar local de stock válido | Edición exitosa |

---

## 5. Pruebas Modelos de Movimiento de Stock

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Partición de equivalencia | `test_saida_estoque_delete` | Eliminar una salida de stock registrada | Stock global y local reajustados correctamente |
| CP-02 | Validación de persistencia | `test_saida_estoque_delete` | Verificar actualización de `estoque_atual` tras eliminar salida | Stock del producto incrementado correctamente |
| CP-03 | Validación de persistencia | `test_saida_estoque_delete` | Verificar actualización de cantidad en `ProdutoEstocado` | Cantidad local incrementada correctamente |
| CP-04 | Partición de equivalencia | `test_entrada_estoque_delete` | Eliminar una entrada de stock registrada | Stock global y local reajustados correctamente |
| CP-05 | Validación de persistencia | `test_entrada_estoque_delete` | Verificar actualización de `estoque_atual` tras eliminar entrada | Stock del producto decrementado correctamente |
| CP-06 | Validación de persistencia | `test_entrada_estoque_delete` | Verificar actualización de cantidad en `ProdutoEstocado` | Cantidad local decrementada correctamente |

---

## 6. Pruebas de Módulo de Finanzas

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Partición de equivalencia | `test_fluxo_caixa_get_request` | Acceder a la vista de flujo de caja sin filtros | Respuesta HTTP 200 y contexto 'movimentos' presente |
| CP-02 | Validación de permisos | `test_fluxo_caixa_get_request` | Usuario sin permiso `acesso_fluxodecaixa` accede a la vista | Redirección o denegación de acceso |
| CP-03 | Partición de equivalencia | `test_fluxo_caixa_get_request_data_inicial` | Filtrar flujo de caja con fecha inicial válida | Movimientos desde fecha inicial hasta esa misma fecha |
| CP-04 | Partición de equivalencia | `test_fluxo_caixa_get_request_data_final` | Filtrar flujo de caja con fecha final válida | Movimientos desde fecha final hasta esa misma fecha |
| CP-05 | Partición de equivalencia | `test_fluxo_caixa_get_request_datas_inicial_final` | Filtrar con rango de fechas válido (hoy + 30 días) | Movimientos dentro del rango esperado |
| CP-06 | Validación de errores | `test_fluxo_caixa_get_request_data_formato_errado` | Enviar fecha en formato incorrecto (DD-MM-AAAA) | Mensaje de error "Formato de data incorreto" |
| CP-07 | Validación de persistencia | `test_add_conta_pagar_view_post_request` | Crear una cuenta a pagar con `movimentar_caixa=True` | Movimiento de caja creado con salidas >= 100 |
| CP-08 | Validación de errores | `test_add_conta_pagar_view_post_request` | Enviar formulario sin descripción | Error de campo obligatorio en 'descricao' |
| CP-09 | Validación de persistencia | `test_add_conta_receber_view_post_request` | Crear una cuenta a recibir con `movimentar_caixa=True` | Movimiento de caja creado con entradas >= 100 |
| CP-10 | Validación de errores | `test_add_conta_receber_view_post_request` | Enviar formulario sin descripción | Error de campo obligatorio en 'descricao' |
| CP-11 | Validación de persistencia | `test_add_recebimento_view_post_request` | Crear un recibo con `movimentar_caixa=True` | Movimiento de caja creado con entradas >= 100 |
| CP-12 | Validación de persistencia | `test_add_pagamento_view_post_request` | Crear un pago con `movimentar_caixa=True` | Movimiento de caja creado con salidas >= 100 |
| CP-13 | Validación de eliminación | `test_deletar_grupo_plano_contas` | Eliminar un grupo de plan de cuentas | Objeto eliminado correctamente de la base de datos |
| CP-14 | Validación de eliminación | `test_deletar_subgrupo_plano_contas` | Eliminar un subgrupo de plan de cuentas | Subgrupo eliminado correctamente |
| CP-15 | Validación de eliminación | `test_list_todos_lancamentos_view_deletar_objetos` | Eliminar una entrada o salida desde lista de lancamentos | Objeto eliminado correctamente |
| CP-16 | Validación de eliminación | `test_list_conta_pagar_view_deletar_objeto` | Eliminar una cuenta a pagar desde su lista específica | Objeto Saida eliminado correctamente |
| CP-17 | Validación de eliminación | `test_list_conta_pagar_atrasada_view_deletar_objeto` | Eliminar cuenta a pagar atrasada | Objeto eliminado correctamente |
| CP-18 | Validación de eliminación | `test_list_recebimento_view_deletar_objeto` | Eliminar un recibo asociado a movimiento de caja | Movimiento de caja también eliminado |
| CP-19 | Validación de eliminación | `test_list_pagamento_view_deletar_objeto` | Eliminar un pago asociado a movimiento de caja | Movimiento de caja también eliminado |
| CP-20 | Validación de edición | `test_edit_grupo_get_post_request` | Editar la descripción de un grupo válido | Grupo actualizado correctamente |
| CP-21 | Validación de edición | `test_edit_conta_pagar_get_post_request` | Editar descripción de cuenta a pagar | Objeto actualizado correctamente |
| CP-22 | Validación de errores | `test_edit_conta_pagar_get_post_request` | Guardar edición con descripción vacía | Error de campo obligatorio |
| CP-23 | Validación de consistencia | `test_edit_recebimento_com_data_pagamento_igual` | Editar recibo aumentando valor, misma fecha de pago | Saldo final del movimiento de caja actualizado correctamente |
| CP-24 | Validación de persistencia | `test_edit_recebimento_com_data_pagamento_diferente_e_movimento_criado` | Cambiar fecha de pago a una sin movimiento previo | Nuevo movimiento de caja creado con entradas correctas |
| CP-25 | Validación de persistencia | `test_edit_recebimento_com_data_pagamento_diferente_e_movimento_existe` | Cambiar fecha de pago a una con movimiento existente | Movimiento existente actualizado con nuevas entradas |
| CP-26 | Validación de eliminación | `test_edit_recebimento_sem_data_pagamento_vencimento` | Eliminar fecha de pago y vencimiento en recibo | Movimiento de caja desvinculado del lancamento |
| CP-27 | Validación de desvinculación | `test_edit_recebimento_movimentar_caixa_false` | Desmarcar `movimentar_caixa` en recibo | Movimiento de caja removido del lancamento |
| CP-28 | Validación de persistencia | `test_edit_recebimento_movimentar_caixa_true` | Marcar `movimentar_caixa=True` en recibo sin movimiento | Movimiento de caja creado correctamente |
| CP-29 | Validación de consistencia | `test_edit_pagamento_com_data_pagamento_igual` | Editar pago aumentando valor, misma fecha | Saldo final del movimiento de caja actualizado correctamente |
| CP-30 | Validación de persistencia | `test_edit_pagamento_com_data_pagamento_diferente_e_movimento_criado` | Cambiar fecha de pago a una sin movimiento previo | Nuevo movimiento de caja creado con salidas correctas |
| CP-31 | Validación de persistencia | `test_edit_pagamento_com_data_pagamento_diferente_e_movimento_existe` | Cambiar fecha de pago a una con movimiento existente | Movimiento existente actualizado con nuevas salidas |
| CP-32 | Validación de desvinculación | `test_edit_pagamento_movimentar_caixa_false` | Desmarcar `movimentar_caixa` en pago | Movimiento de caja removido del lancamento |
| CP-33 | Validación de persistencia | `test_gerar_recebimento_a_partir_de_conta_receber_muda_data_pagamento` | Generar recibo desde cuenta a recibir con nueva fecha | Movimiento de caja creado con entradas correctas |
| CP-34 | Validación de persistencia | `test_gerar_pagamento_a_partir_de_conta_pagar_muda_data_pagamento` | Generar pago desde cuenta a pagar con nueva fecha | Movimiento de caja creado con salidas correctas |
| CP-35 | Validación de integración | `test_faturar_pedido_venda` | Facturar pedido de venta con stock suficiente | Salida de stock creada correctamente |
| CP-36 | Validación de errores | `test_faturar_pedido_venda_com_produto_estoque_baixo` | Facturar pedido con producto sin stock suficiente | Mensaje de advertencia y facturación no realizada |
| CP-37 | Validación de errores | `test_faturar_pedido_venda_com_produto_estoque_padrao_baixo` | Facturar pedido con stock insuficiente en ubicación por defecto | Mensaje de advertencia y facturación no realizada |
| CP-38 | Validación de integración | `test_faturar_pedido_compra` | Facturar pedido de compra correctamente | Mensaje de éxito en la respuesta |

---

## 7. Pruebas de Módulo Fiscal

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Validación HTTP | `test_add_natureza_operacao_view_get_request` | Acceder vía GET al formulario de agregar naturaleza de operación | Respuesta HTTP 200 de éxito |
| CP-02 | Validación HTTP | `test_add_grupo_fiscal_view_get_request` | Acceder vía GET al formulario de agregar grupo fiscal | Respuesta HTTP 200 de éxito |
| CP-03 | Validación HTTP | `test_add_nota_fiscal_saida_view_get_request` | Acceder vía GET al formulario de agregar Nota Fiscal de salida | Respuesta HTTP 200 de éxito |
| CP-04 | Partición de equivalencia | `test_add_natureza_operacao_view_post_request` | Registrar una naturaleza de operación válida con código CFOP | Registro exitoso y redirección al template `fiscal/natureza_operacao/natureza_operacao_list.html` |
| CP-05 | Validación de formularios | `test_add_natureza_operacao_view_post_request` | Enviar formulario de naturaleza de operación omitiendo el CFOP | Detiene la operación con un `FormError` en el campo `cfop`: "Este campo é obrigatório." |
| CP-06 | Partición de equivalencia | `test_add_grupo_fiscal_view_post_request` | Registrar un grupo fiscal con parámetros tributarios válidos (ICMS, IPI, PIS, COFINS) | Registro exitoso y redirección al template `fiscal/grupo_fiscal/grupo_fiscal_list.html` |
| CP-07 | Validación de formularios | `test_add_grupo_fiscal_view_post_request` | Enviar formulario de grupo fiscal con el campo de descripción vacío | Detiene la operación con un `FormError` en el campo `descricao`: "Este campo é obrigatório." |
| CP-08 | Partición de equivalencia | `test_add_nota_fiscal_saida_view_post_request` | Registrar una Nota Fiscal de salida con datos base de emisión estructurados | Registro exitoso y redirección al template `fiscal/nota_fiscal/nota_fiscal_list.html` |
| CP-09 | Validación de formularios | `test_add_nota_fiscal_saida_view_post_request` | Enviar formulario de Nota Fiscal de salida omitiendo el campo de versión | Detiene la operación con un `FormError` en el campo `versao`: "Este campo é obrigatório." |
| CP-10 | Partición de equivalencia | `test_gerar_nota_fiscal_saida_por_pedido_venda` | Generar y pre-cargar automáticamente una Nota Fiscal de salida desde un pedido de venta | Crea correctamente una instancia del objeto modelo `NotaFiscalSaida` |
| CP-11 | Partición de equivalencia | `test_list_natureza_operacao_view_deletar_objeto` | Eliminar una naturaleza de operación desde la vista de listado | Eliminación física del objeto de la base de datos de forma correcta |
| CP-12 | Partición de equivalencia | `test_list_grupo_fiscal_view_deletar_objeto` | Eliminar un grupo fiscal registrado desde la vista de listado | Eliminación física del objeto de la base de datos de forma correcta |
| CP-13 | Partición de equivalencia | `test_list_nota_fiscal_saida_view_deletar_objeto` | Eliminar una Nota Fiscal de salida desde la vista de listado | Eliminación física del objeto de la base de datos de forma correcta |
| CP-14 | Partición de equivalencia | `test_list_nota_fiscal_entrada_view_deletar_objeto` | Eliminar una Nota Fiscal de entrada desde la vista de listado | Eliminación física del objeto de la base de datos de forma correcta |
| CP-15 | Partición de equivalencia | `test_edit_natureza_operacao_get_post_request` | Modificar la descripción de una naturaleza de operación existente | Actualización exitosa en la base de datos y redirección a la lista de naturalezas de operación |
| CP-16 | Partición de equivalencia | `test_edit_grupo_fiscal_get_post_request` | Modificar la descripción y datos impositivos de un grupo fiscal existente | Actualización exitosa en la base de datos y redirección a la lista de grupos fiscales |
| CP-17 | Partición de equivalencia | `test_edit_nota_fiscal_saida_get_post_request` | Modificar la naturaleza de operación de una Nota Fiscal de salida existente | Actualización exitosa en la base de datos y redirección a la lista de Notas Fiscales |
| CP-18 | Validación de formularios | `test_edit_nota_fiscal_saida_get_post_request` | Guardar la edición de una Nota Fiscal de salida omitiendo la naturaleza de operación | Detiene la operación con un `FormError` en el campo `natop`: "Este campo é obrigatório." |
| CP-19 | Partición de equivalencia | `test_edit_nota_fiscal_entrada_get_post_request` | Modificar la naturaleza de operación de una Nota Fiscal de entrada existente | Actualización exitosa en la base de datos y redirección a la lista de Notas Fiscales |
| CP-20 | Validación de formularios | `test_edit_nota_fiscal_entrada_get_post_request` | Guardar la edición de una Nota Fiscal de entrada omitiendo la naturaleza de operación | Detiene la operación con un `FormError` en el campo `natop`: "Este campo é obrigatório." |
| CP-21 | Validación HTTP | `test_configuracao_nfe_get_request` | Acceder vía GET a la interfaz de configuración general de la NF-e | Respuesta HTTP 200 de éxito |
| CP-22 | Verificación de permisos | `test_configuracao_nfe_get_request` | Validar restricción de acceso a la vista de configuración para usuarios sin el permiso adecuado | El sistema controla la operación verificando el código de permiso `configurar_nfe` |

---

## 8. Pruebas de Módulo de Login

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Redirección de flujo | `test_user_logged_in_redirect` | Acceder a la URL de login teniendo una sesión activa | Redirecciona automáticamente hacia la raíz del sitio (`/`) |
| CP-02 | Validación HTTP | `test_user_logged_in_redirect` | Acceder a la URL de login sin una sesión activa | Permite el ingreso, responde HTTP 200 y utiliza el template `login/login.html` |
| CP-03 | Partición de equivalencia | `test_user_login` | Enviar formulario de inicio de sesión con credenciales válidas | Autenticación correcta, responde HTTP 200 y renderiza el dashboard principal `base/index.html` |
| CP-04 | Validación HTTP | `test_registration_view_get_request` | Administrador accede vía GET al formulario de registro de usuario | Permite el ingreso, responde HTTP 200 y utiliza el template `login/registrar.html` |
| CP-05 | Partición de equivalencia | `test_user_registration` | Registrar un nuevo usuario enviando parámetros de formulario válidos | El registro es exitoso y el objeto `User` se persiste correctamente en la base de datos |
| CP-06 | Validación de formularios | `test_user_registration` | Enviar formulario de registro con contraseñas que no coinciden | Detiene la operación generando un `FormError` en el campo `password` con el mensaje "Senhas diferentes." |
| CP-07 | Verificación de permisos | `test_superuser_required` | Un usuario sin rol de administrador (`is_superuser=False`) intenta registrar un usuario | El sistema bloquea el acceso y lo redirecciona automáticamente hacia la página principal (`/`) |
| CP-08 | Redirección de flujo | `test_user_logout_redirect` | Invocar la vista de cierre de sesión activa del sistema | Destruye la sesión en el servidor y redirecciona de inmediato hacia la pantalla de `/login/` |
| CP-09 | Redirección de flujo | `test_forgot_view_get_request` | Acceder a la vista de recuperación de contraseña con sesión activa | Redirecciona automáticamente hacia la raíz del sitio (`/`) |
| CP-10 | Validación HTTP | `test_forgot_view_get_request` | Acceder a la vista de recuperación de contraseña sin sesión activa | Responde HTTP 200 y renderiza de manera correcta el template `login/esqueceu_senha.html` |
| CP-11 | Validación HTTP | `test_perfil_get_request` | Acceder a la vista del perfil del usuario autenticado | Responde un código de estado HTTP 200 de forma exitosa |
| CP-12 | Validación HTTP | `test_editar_perfil_view` | Acceder a la pantalla de edición de perfil sin una `MinhaEmpresa` previa | Carga el formulario de edición de manera limpia respondiendo HTTP 200 |
| CP-13 | Validación de persistencia | `test_editar_perfil_view` | Guardar cambios en el perfil asociando una empresa mediante POST | Actualización exitosa, renderiza `login/perfil.html` y asocia la llave primaria de la empresa al `Usuario` |
| CP-14 | Validación HTTP / UI | `test_selecionar_empresa_view` | Cargar la pantalla de selección de empresa para un usuario nuevo | Responde HTTP 200 y renderiza el template específico `login/selecionar_minha_empresa.html` |
| CP-15 | Validación transaccional | `test_selecionar_empresa_view` | Guardar la empresa seleccionada cuando el usuario no tenía una previa | Persiste el registro y valida que la PK de la relación coincida con la empresa enviada |
| CP-16 | Validación de consistencia | `test_selecionar_empresa_view` | Cambiar la empresa seleccionada cuando el usuario ya poseía una asignada | Modifica el registro actualizando el ID de la empresa por la nueva variante de forma exitosa |
| CP-17 | Verificación de contexto | `test_deletar_usuario` | Cargar vía GET la interfaz de visualización de la lista de usuarios | Responde HTTP 200, usa `login/lista_users.html` y el objeto creado se incluye en `object_list` |
| CP-18 | Partición de equivalencia | `test_deletar_usuario` | Eliminar de forma masiva un usuario enviando su ID en un POST a la lista | El objeto se remueve de la base de datos y ya no figura dentro del contexto `object_list` |
| CP-19 | Validación HTTP | `test_usuario_detail_get_request` | Consultar la ficha detallada de un usuario específico en el sistema | Responde con código de estado HTTP 200 y renderiza el template `login/detalhe_users.html` |
| CP-20 | Partición de equivalencia | `test_deletar_usuario_view` | Enviar una petición POST directa a la vista de borrado de una cuenta | Ejecuta la eliminación física del registro y retorna la lista de usuarios sin el objeto en su contexto |

---

## 9. Pruebas de Módulo de Ventas

| ID | Estrategia | Método probado | Caso de prueba | Resultado esperado |
|---|---|---|---|---|
| CP-01 | Validación HTTP | `test_add_orcamento_venda_view_get_request` | Acceder vía GET al formulario de agregar presupuesto de venta | Respuesta HTTP 200 de éxito |
| CP-02 | Validación HTTP | `test_add_pedido_venda_view_get_request` | Acceder vía GET al formulario de agregar pedido de venta | Respuesta HTTP 200 de éxito |
| CP-03 | Validación HTTP | `test_add_condicao_pagamento_view_get_request` | Acceder vía GET al formulario de agregar condición de pago | Respuesta HTTP 200 de éxito |
| CP-04 | Partición de equivalencia | `test_add_orcamento_venda_view_post_request` | Registrar un presupuesto de venta válido con datos y formsets de productos | Registro exitoso y redirección al template `vendas/orcamento_venda/orcamento_venda_list.html` |
| CP-05 | Validación de formularios | `test_add_orcamento_venda_view_post_request` | Enviar formulario de presupuesto de venta con el campo de cliente vacío | Detiene la operación con un `FormError` en el campo `cliente`: "Este campo é obrigatório." |
| CP-06 | Partición de equivalencia | `test_add_pedido_venda_view_post_request` | Registrar un pedido de venta válido con datos y formsets de productos | Registro exitoso y redirección al template `vendas/pedido_venda/pedido_venda_list.html` |
| CP-07 | Validación de formularios | `test_add_pedido_venda_view_post_request` | Enviar formulario de pedido de venta con el campo de cliente vacío | Detiene la operación con un `FormError` en el campo `cliente`: "Este campo é obrigatório." |
| CP-08 | Partición de equivalencia | `test_add_condicao_pagamento_view_post_request` | Registrar una nueva condición de pago con plazos válidos | Registro exitoso y redirección al template `vendas/pagamento/condicao_pagamento_list.html` |
| CP-09 | Validación de formularios | `test_add_condicao_pagamento_view_post_request` | Enviar condición de pago con el campo de descripción vacío | Detiene la operación con un `FormError` en el campo `descricao`: "Este campo é obrigatório." |
| CP-10 | Partición de equivalencia | `test_list_orcamento_venda_view_deletar_objeto` | Eliminar un presupuesto de venta desde la lista general | Eliminación física del objeto de la base de datos de forma correcta |
| CP-11 | Valores límite | `test_list_orcamento_venda_vencido_view_deletar_objeto` | Eliminar un presupuesto de venta que ya se encuentra vencido | Eliminación controlada y exitosa del registro |
| CP-12 | Valores límite | `test_list_orcamento_venda_vence_hoje_view_deletar_objeto` | Eliminar un presupuesto de venta cuya fecha de vencimiento es el día de hoy | Eliminación controlada y exitosa del registro |
| CP-13 | Partición de equivalencia | `test_list_pedido_venda_view_deletar_objeto` | Eliminar un pedido de venta desde su lista general | Eliminación física del objeto de la base de datos de forma correcta |
| CP-14 | Valores límite | `test_list_pedido_venda_atrasado_view_deletar_objeto` | Eliminar un pedido de venta cuya fecha de entrega se encuentra atrasada | Eliminación controlada y exitosa del registro |
| CP-15 | Valores límite | `test_list_pedido_venda_entrega_hoje_view_deletar_objeto` | Eliminar un pedido de venta con fecha de entrega estipulada para el día de hoy | Eliminación controlada y exitosa del registro |
| CP-16 | Partición de equivalencia | `test_list_condicao_pagamento_view_deletar_objeto` | Eliminar una condición de pago desde la vista de listado | Eliminación física del objeto de la base de datos de forma correcta |
| CP-17 | Partición de equivalencia | `test_edit_orcamento_venda_get_post_request` | Modificar las observaciones y datos de un presupuesto de venta existente | Actualización exitosa en la base de datos y redirección a la lista de presupuestos |
| CP-18 | Partición de equivalencia | `test_edit_pedido_venda_get_post_request` | Modificar las observaciones y datos de un pedido de venta existente | Actualización exitosa en la base de datos y redirección a la lista de pedidos |
| CP-19 | Partición de equivalencia | `test_edit_condicao_pagamento_get_post_request` | Editar la descripción de una condición de pago registrada | Respuesta HTTP 200 de éxito y actualización del registro |
| CP-20 | Validación JSON | `test_info_condicao_pagamento_post_request` | Solicitar información detallada de una condición de pago vía AJAX | Respuesta JSON válida que contiene el modelo `vendas.condicaopagamento` |
| CP-21 | Validación JSON | `test_info_venda_post_request` | Solicitar información detallada de un pedido de venta vía AJAX | Respuesta JSON válida que contiene el modelo `vendas.pedidovenda` |
| CP-22 | Validación de contenido | `test_gerar_pdf_orcamento_venda` | Generar el documento de impresión de un presupuesto de venta | Respuesta HTTP 200 exitosa devolviendo un archivo con Content-Type `application/pdf` |
| CP-23 | Validación de contenido | `test_gerar_pdf_pedido_venda` | Generar el documento de impresión de un pedido de venta | Respuesta HTTP 200 exitosa devolviendo un archivo con Content-Type `application/pdf` |
| CP-24 | Partición de equivalencia | `test_gerar_pedido_venda` | Generar y transformar automáticamente un presupuesto en un Pedido de Venta | Crea un objeto `PedidoVenda` válido y lo asocia correctamente al ID del presupuesto origen |
| CP-25 | Partición de equivalencia | `test_copiar_pedido_venda` | Duplicar o copiar un pedido de venta existente en el sistema | Genera un nuevo pedido de venta en la interfaz de edición heredando los parámetros base |
| CP-26 | Partición de equivalencia | `test_copiar_orcamento_venda` | Duplicar o copiar un presupuesto de venta existente en el sistema | Genera un nuevo presupuesto en la interfaz de edición heredando los parámetros base |
| CP-27 | Partición de equivalencia | `test_cancelar_pedido_venda` | Ejecutar la acción de cancelación sobre un pedido de venta | Cambia el estado del objeto de forma exitosa para mostrarse como "Cancelado" |
| CP-28 | Partición de equivalencia | `test_cancelar_orcamento_venda` | Ejecutar la acción de cancelación sobre un presupuesto de venta | Cambia el estado del objeto de forma exitosa para mostrarse como "Cancelado" |

