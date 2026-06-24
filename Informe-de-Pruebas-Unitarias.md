
# Informe de Pruebas Unitarias — djangoSIGE

# Índice

- [Resumen General](#resumen-general)

- [Módulo: compras](#módulo-compras)
  - [Archivo: test_forms.py](#archivo-test_formspy)
  - [Archivo: test_models.py](#archivo-test_modelspy)

- [Módulo: estoque](#módulo-estoque)
  - [Archivo: test_forms.py](#archivo-test_formspy-1)
  - [Archivo: test_models.py](#archivo-test_modelspy-1)

- [Módulo: vendas](#módulo-vendas)
  - [Archivo: test_forms.py](#archivo-test_formspy-2)
  - [Archivo: test_models.py](#archivo-test_modelspy-2)

- [Resumen Final por Módulo](#resumen-final-por-módulo)

- [Resultados de Cobertura de Pruebas Unitarias](#resultados-de-cobertura-de-pruebas-unitarias)
  - [Resumen de Cobertura Alcanzada](#resumen-de-cobertura-alcanzada)
  - [Análisis de los Resultados](#análisis-de-los-resultados)
  - [Conclusión](#conclusión)

- [Notas Técnicas](#notas-técnicas)
## Resumen General

| Módulo | Archivo de Prueba | Clases de Prueba | Total Pruebas | Resultado |
|--------|-------------------|------------------|---------------|-----------|
| compras | test_forms.py | 4 | 12 | PASSED |
| compras | test_models.py | 8 | 54 | PASSED |
| estoque | test_forms.py | 7 | 27 | PASSED |
| estoque | test_models.py | 12 | 22 | PASSED |
| vendas | test_forms.py | 7 | 39 | PASSED |
| vendas | test_models.py | 24 | 91 | PASSED |

**Total de pruebas ejecutadas: 245**  
**Errores: 0**  
**Fallos: 0**

---

## Módulo: compras

### Archivo: test_forms.py

| Codigo | Clase de Prueba | Metodo de Prueba | Descripcion | Resultado |
|--------|----------------|------------------|-------------|------------|
| CP-F-01 | CompraFormInicializacionTestCase | test_orcamento_compra_form_valores_iniciales | Verifica que los campos numericos de OrcamentoCompraForm se inicialicen en '0.00' y status en '0' | PASSED |
| CP-F-02 | CompraFormInicializacionTestCase | test_pedido_compra_form_valores_iniciales | Verifica que status y valor_total de PedidoCompraForm tengan valores iniciales correctos | PASSED |
| CP-F-03 | CompraFormInicializacionTestCase | test_orcamento_compra_form_widget_fornecedor | Comprueba que el widget del campo fornecedor tenga la clase CSS 'form-control' | PASSED |
| CP-F-04 | CompraFormInicializacionTestCase | test_orcamento_compra_form_campo_requerido_fornecedor | Valida que el formulario sea invalido cuando falta el campo fornecedor | PASSED |
| CP-F-05 | ItensCompraFormTestCase | test_campos_localizados | Verifica que los campos quantidade, valor_unit, desconto y subtotal esten localizados | PASSED |
| CP-F-06 | ItensCompraFormTestCase | test_campos_extra_no_requeridos | Comprueba que los campos total_sem_desconto, total_impostos y total_com_impostos no sean requeridos | PASSED |
| CP-F-07 | ItensCompraFormTestCase | test_widget_produto_tiene_clase_select_produto | Verifica que el widget de produto tenga la clase 'select-produto' | PASSED |
| CP-F-08 | ItensCompraFormIsValidTestCase | test_is_valid_sin_producto_limpia_cleaned_data | Comprueba que cleaned_data quede vacio cuando no hay produto | PASSED |
| CP-F-09 | PagamentoFormTestCase | test_valor_parcela_localizado | Verifica que el campo valor_parcela este localizado | PASSED |
| CP-F-10 | PagamentoFormTestCase | test_indice_parcela_readonly | Comprueba que el campo indice_parcela sea de solo lectura | PASSED |
| CP-F-11 | PagamentoFormTestCase | test_form_invalido_sin_vencimiento | Valida que el formulario sea invalido sin fecha de vencimiento | PASSED |
| CP-F-12 | PagamentoFormTestCase | test_form_invalido_sin_valor | Valida que el formulario sea invalido sin valor de parcela | PASSED |

**Total pruebas forms compras: 12**

---

### Archivo: test_models.py

| Codigo | Clase de Prueba | Metodo de Prueba | Descripcion | Resultado |
|--------|----------------|------------------|-------------|------------|
| CP-M-01 | ItensCompraCalculosTestCase | test_vprod_es_cantidad_por_valor_unitario | Verifica que vprod = quantidade * valor_unit | PASSED |
| CP-M-02 | ItensCompraCalculosTestCase | test_vprod_redondea_a_dos_decimales | Comprueba el redondeo a dos decimales de vprod | PASSED |
| CP-M-03 | ItensCompraCalculosTestCase | test_total_sem_desconto_tipo_valor_fijo | Calcula total sin descuento para tipo valor fijo | PASSED |
| CP-M-04 | ItensCompraCalculosTestCase | test_total_sem_desconto_tipo_porcentaje | Calcula total sin descuento para tipo porcentaje | PASSED |
| CP-M-05 | ItensCompraCalculosTestCase | test_valor_desconto_tipo_valor_fijo | Calcula valor de descuento para tipo valor fijo | PASSED |
| CP-M-06 | ItensCompraCalculosTestCase | test_valor_desconto_tipo_porcentaje | Calcula valor de descuento para tipo porcentaje | PASSED |
| CP-M-07 | ItensCompraCalculosTestCase | test_total_impostos_con_ambos_impuestos | Suma correcta de ICMS e IPI | PASSED |
| CP-M-08 | ItensCompraCalculosTestCase | test_total_impostos_sin_ninguno | Retorna 0 cuando no hay impuestos | PASSED |
| CP-M-09 | ItensCompraCalculosTestCase | test_total_impostos_solo_icms | Suma correcta solo con ICMS | PASSED |
| CP-M-10 | ItensCompraCalculosTestCase | test_total_com_impostos | Calcula subtotal + impuestos | PASSED |
| CP-M-11 | CompraCalculosTestCase | test_impostos_suma_icms_e_ipi | Propiedad impostos suma total_icms + total_ipi | PASSED |
| CP-M-12 | CompraCalculosTestCase | test_get_total_sem_imposto | Resta impuestos del valor total | PASSED |
| CP-M-13 | CompraCalculosTestCase | test_get_total_sem_imposto_sin_impuestos | Retorna valor_total cuando no hay impuestos | PASSED |
| CP-M-14 | CompraCalculosTestCase | test_get_forma_pagamento_sin_condicion | Retorna cadena vacia sin condicion de pago | PASSED |
| CP-M-15 | CompraCalculosTestCase | test_get_local_dest_id_sin_local | Retorna cadena vacia sin local de destino | PASSED |
| CP-M-16 | CompraCalculosTestCase | test_str_representacion | Representacion string incluye el ID | PASSED |
| CP-M-17 | CompraCalculosTestCase | test_format_desconto_tipo_valor_fijo | Formatea descuento tipo valor fijo | PASSED |
| CP-M-18 | CompraCalculosTestCase | test_format_valor_total | Formatea valor total | PASSED |
| CP-M-19 | PagamentoModelTestCase | test_format_valor_parcela_contiene_valor | Formatea valor de parcela | PASSED |
| CP-M-20 | PagamentoModelTestCase | test_format_vencimento_formato_br | Formatea fecha vencimiento a dd/mm/aaaa | PASSED |
| CP-M-21 | CompraFormatMethodsTestCase | test_format_frete | Formatea valor del flete | PASSED |
| CP-M-22 | CompraFormatMethodsTestCase | test_format_seguro | Formatea valor del seguro | PASSED |
| CP-M-23 | CompraFormatMethodsTestCase | test_format_despesas | Formatea valor de gastos | PASSED |
| CP-M-24 | CompraFormatMethodsTestCase | test_format_impostos | Formatea suma de impuestos | PASSED |
| CP-M-25 | CompraFormatMethodsTestCase | test_format_vicms | Formatea valor ICMS | PASSED |
| CP-M-26 | CompraFormatMethodsTestCase | test_format_vipi | Formatea valor IPI | PASSED |
| CP-M-27 | CompraFormatMethodsTestCase | test_format_total_sem_imposto | Formatea total sin impuestos | PASSED |
| CP-M-28 | CompraFormatMethodsTestCase | test_format_total_sem_desconto_tipo_fijo | Formatea total sin descuento tipo fijo | PASSED |
| CP-M-29 | CompraFormatMethodsTestCase | test_format_desconto_tipo_porcentaje | Formatea descuento tipo porcentaje con calculo | PASSED |
| CP-M-30 | CompraFormatMethodsTestCase | test_get_total_produtos_con_items_mockeados | Suma vprod de todos los items | PASSED |
| CP-M-31 | CompraFormatMethodsTestCase | test_format_total_produtos | Formatea total de productos | PASSED |
| CP-M-32 | CompraFormatMethodsTestCase | test_get_total_produtos_estoque_solo_controla_estoque | Suma solo productos que controlan stock | PASSED |
| CP-M-33 | CompraFormatMethodsTestCase | test_get_forma_pagamento_con_condicion | Retorna forma de pago cuando existe condicion | PASSED |
| CP-M-34 | CompraFormatMethodsTestCase | test_get_local_dest_id_con_local | Retorna ID del local de destino | PASSED |
| CP-M-35 | OrcamentoCompraTestCase | test_tipo_compra_es_orcamento | Propiedad tipo_compra retorna 'Orcamento' | PASSED |
| CP-M-36 | OrcamentoCompraTestCase | test_str_contiene_id | Representacion string incluye ID | PASSED |
| CP-M-37 | OrcamentoCompraTestCase | test_format_data_vencimento | Formatea fecha vencimiento | PASSED |
| CP-M-38 | OrcamentoCompraTestCase | test_edit_url_contiene_pk | URL de edicion contiene la clave primaria | PASSED |
| CP-M-39 | PedidoCompraTestCase | test_tipo_compra_es_pedido | Propiedad tipo_compra retorna 'Pedido' | PASSED |
| CP-M-40 | PedidoCompraTestCase | test_str_contiene_id_y_status | String contiene ID y status 'Aberto' | PASSED |
| CP-M-41 | PedidoCompraTestCase | test_str_status_cancelado | String contiene status 'Cancelado' | PASSED |
| CP-M-42 | PedidoCompraTestCase | test_str_status_recebido | String contiene status 'Recebido' | PASSED |
| CP-M-43 | PedidoCompraTestCase | test_format_data_entrega | Formatea fecha de entrega | PASSED |
| CP-M-44 | PedidoCompraTestCase | test_edit_url_contiene_pk | URL de edicion contiene clave primaria | PASSED |
| CP-M-45 | ItensCompraFormatMethodsTestCase | test_format_quantidade | Formatea cantidad | PASSED |
| CP-M-46 | ItensCompraFormatMethodsTestCase | test_format_valor_unit | Formatea valor unitario | PASSED |
| CP-M-47 | ItensCompraFormatMethodsTestCase | test_format_total | Formatea subtotal | PASSED |
| CP-M-48 | ItensCompraFormatMethodsTestCase | test_format_vprod | Formatea vprod | PASSED |
| CP-M-49 | ItensCompraFormatMethodsTestCase | test_format_desconto_tipo_fijo | Formatea descuento tipo fijo | PASSED |
| CP-M-50 | ItensCompraFormatMethodsTestCase | test_format_desconto_tipo_porcentaje | Formatea descuento tipo porcentaje | PASSED |
| CP-M-51 | ItensCompraFormatMethodsTestCase | test_format_total_impostos | Formatea suma de impuestos | PASSED |
| CP-M-52 | ItensCompraFormatMethodsTestCase | test_format_total_com_imposto | Formatea total con impuestos | PASSED |
| CP-M-53 | ItensCompraFormatMethodsTestCase | test_format_valor_attr_existente | Formatea atributo existente | PASSED |
| CP-M-54 | ItensCompraFormatMethodsTestCase | test_format_valor_attr_none_retorna_none | Retorna None para atributo nulo | PASSED |

**Total pruebas models compras: 54**  
**Total pruebas modulo compras: 66**

---

## Modulo: estoque

### Archivo: test_forms.py

| Codigo | Clase de Prueba | Metodo de Prueba | Descripcion | Resultado |
|--------|----------------|------------------|-------------|------------|
| EST-F-01 | LocalEstoqueFormTestCase | test_campo_descricao_tiene_clase_form_control | Widget descricao tiene clase 'form-control' | PASSED |
| EST-F-02 | LocalEstoqueFormTestCase | test_form_invalido_sin_descricao | Formulario invalido sin descripcion | PASSED |
| EST-F-03 | LocalEstoqueFormTestCase | test_form_valido_con_descricao | Formulario valido con descripcion | PASSED |
| EST-F-04 | LocalEstoqueFormTestCase | test_form_invalido_descricao_vacia | Formulario invalido con descripcion vacia | PASSED |
| EST-F-05 | MovimentoFormInicializacionTestCase | test_quantidade_itens_localizado | Campo quantidade_itens localizado | PASSED |
| EST-F-06 | MovimentoFormInicializacionTestCase | test_valor_total_localizado | Campo valor_total localizado | PASSED |
| EST-F-07 | MovimentoFormInicializacionTestCase | test_data_movimento_widget_tiene_datepicker | Widget data_movimento tiene clase 'datepicker' | PASSED |
| EST-F-08 | MovimentoFormInicializacionTestCase | test_observacoes_widget_es_textarea | Widget observacoes es Textarea | PASSED |
| EST-F-09 | EntradaEstoqueFormTestCase | test_campo_tipo_movimento_tiene_clase_form_control | Widget tipo_movimento tiene clase 'form-control' | PASSED |
| EST-F-10 | EntradaEstoqueFormTestCase | test_campo_local_dest_tiene_clase_form_control | Widget local_dest tiene clase 'form-control' | PASSED |
| EST-F-11 | EntradaEstoqueFormTestCase | test_campo_fornecedor_tiene_clase_form_control | Widget fornecedor tiene clase 'form-control' | PASSED |
| EST-F-12 | EntradaEstoqueFormTestCase | test_campos_en_meta_fields | Campos especificos presentes en formulario | PASSED |
| EST-F-13 | SaidaEstoqueFormTestCase | test_campo_tipo_movimento_tiene_clase_form_control | Widget tipo_movimento tiene clase 'form-control' | PASSED |
| EST-F-14 | SaidaEstoqueFormTestCase | test_campo_local_orig_tiene_clase_form_control | Widget local_orig tiene clase 'form-control' | PASSED |
| EST-F-15 | SaidaEstoqueFormTestCase | test_campo_pedido_venda_en_fields | Campo pedido_venda presente en formulario | PASSED |
| EST-F-16 | SaidaEstoqueFormTestCase | test_campos_en_meta_fields | Campos especificos presentes en formulario | PASSED |
| EST-F-17 | TransferenciaEstoqueFormTestCase | test_campo_local_orig_tiene_clase_form_control | Widget local_estoque_orig tiene clase 'form-control' | PASSED |
| EST-F-18 | TransferenciaEstoqueFormTestCase | test_campo_local_dest_tiene_clase_form_control | Widget local_estoque_dest tiene clase 'form-control' | PASSED |
| EST-F-19 | TransferenciaEstoqueFormTestCase | test_ambos_locales_en_fields | Campos origen y destino presentes | PASSED |
| EST-F-20 | TransferenciaEstoqueFormTestCase | test_hereda_campos_de_movimentoform | Hereda campos de MovimentoForm | PASSED |
| EST-F-21 | ItensMovimentoFormTestCase | test_campos_localizados | Campos quantidade, valor_unit, subtotal localizados | PASSED |
| EST-F-22 | ItensMovimentoFormTestCase | test_campo_estoque_atual_no_requerido | Campo estoque_atual no requerido | PASSED |
| EST-F-23 | ItensMovimentoFormTestCase | test_campo_estoque_atual_es_readonly | Campo estoque_atual readonly | PASSED |
| EST-F-24 | ItensMovimentoFormTestCase | test_campo_produto_tiene_clase_select_produto | Widget produto tiene clase 'select-produto' | PASSED |
| EST-F-25 | ItensMovimentoFormTestCase | test_campo_subtotal_es_readonly | Campo subtotal readonly | PASSED |
| EST-F-26 | ItensMovimentoFormTestCase | test_orden_de_campos | Orden de campos: produto, quantidade, estoque_atual | PASSED |
| EST-F-27 | ItensMovimentoFormIsValidTestCase | test_is_valid_sin_producto_limpia_cleaned_data | cleaned_data vacio sin produto | PASSED |

**Total pruebas forms estoque: 27**

---

### Archivo: test_models.py

| Codigo | Clase de Prueba | Metodo de Prueba | Descripcion | Resultado |
|--------|----------------|------------------|-------------|------------|
| EST-M-01 | MovimentoEstoqueSignalIntegracaoTestCase | test_saida_estoque_delete_suma_estoque | Al eliminar SaidaEstoque, stock incrementa (100->150) | PASSED |
| EST-M-02 | MovimentoEstoqueSignalIntegracaoTestCase | test_entrada_estoque_delete_resta_estoque | Al eliminar EntradaEstoque, stock decrementa (100->50) | PASSED |
| EST-M-03 | LocalEstoqueStrTestCase | test_str_retorna_descricao | __str__ retorna descripcion | PASSED |
| EST-M-04 | LocalEstoqueStrTestCase | test_unicode_retorna_descricao | __unicode__ retorna descripcion | PASSED |
| EST-M-05 | LocalEstoqueStrTestCase | test_str_con_descricao_vacia | __str__ maneja descripcion vacia | PASSED |
| EST-M-06 | DEFAULT_LOCAL_ID_TestCase | test_default_local_id_es_1 | Constante DEFAULT_LOCAL_ID vale 1 | PASSED |
| EST-M-07 | ItensMovimentoGetEstoqueAtualTestCase | test_retorna_estoque_atual_quando_controlado | Retorna estoque_atual si controlar_estoque=True | PASSED |
| EST-M-08 | ItensMovimentoGetEstoqueAtualTestCase | test_retorna_nao_controlado_quando_nao_controla_estoque | Retorna 'Nao controlado' si no controla stock | PASSED |
| EST-M-09 | ItensMovimentoGetEstoqueAtualTestCase | test_retorna_nao_controlado_quando_estoque_atual_none | Retorna 'Nao controlado' si estoque_atual=None | PASSED |
| EST-M-10 | ItensMovimentoGetEstoqueAtualTestCase | test_retorna_none_quando_produto_none | Retorna None si produto=None | PASSED |
| EST-M-11 | ItensMovimentoFormatEstoqueAtualTestCase | test_format_retorna_string_decimal_cuando_controlado | Formatea Decimal correctamente | PASSED |
| EST-M-12 | ItensMovimentoFormatEstoqueAtualTestCase | test_format_retorna_nao_controlado_string | Retorna 'Nao controlado' como string | PASSED |
| EST-M-13 | MovimentoEstoqueFormatTestCase | test_format_quantidade_itens_retorna_string | Formatea quantidade_itens | PASSED |
| EST-M-14 | MovimentoEstoqueFormatTestCase | test_format_valor_total_retorna_string | Formatea valor_total | PASSED |
| EST-M-15 | MovimentoEstoqueFormatTestCase | test_format_data_movimento | Formatea fecha a dd/mm/aaaa | PASSED |
| EST-M-16 | MovimentoEstoqueFormatTestCase | test_format_valor_total_cero | Formatea valor cero correctamente | PASSED |
| EST-M-17 | EntradaEstoqueGetTipoTestCase | test_get_tipo_retorna_entrada | get_tipo() retorna 'Entrada' | PASSED |
| EST-M-18 | EntradaEstoqueGetTipoTestCase | test_get_edit_url_contiene_ruta_correcta | URL contiene 'editarentrada' y pk | PASSED |
| EST-M-19 | SaidaEstoqueGetTipoTestCase | test_get_tipo_retorna_saida | get_tipo() retorna 'Saida' | PASSED |
| EST-M-20 | SaidaEstoqueGetTipoTestCase | test_get_edit_url_contiene_ruta_correcta | URL contiene 'editarsaida' y pk | PASSED |
| EST-M-21 | TransferenciaEstoqueGetTipoTestCase | test_get_tipo_retorna_transferencia | get_tipo() retorna 'Transferencia' | PASSED |
| EST-M-22 | TransferenciaEstoqueGetTipoTestCase | test_get_edit_url_contiene_ruta_correcta | URL contiene 'editartransferencia' y pk | PASSED |

**Total pruebas models estoque: 22**  
**Total pruebas modulo estoque: 49**

---

## Modulo: vendas

### Archivo: test_forms.py

| Codigo | Clase de Prueba | Metodo de Prueba | Descripcion | Resultado |
|--------|----------------|------------------|-------------|------------|
| VEN-F-01 | VendaFormInicializacionTestCase | test_orcamento_venda_form_valores_iniciales | Campos numericos inicializados en '0.00' | PASSED |
| VEN-F-02 | VendaFormInicializacionTestCase | test_pedido_venda_form_valores_iniciales | Status y valor_total iniciales correctos | PASSED |
| VEN-F-03 | VendaFormInicializacionTestCase | test_orcamento_venda_form_campo_localize_valor_total | Campo valor_total localizado | PASSED |
| VEN-F-04 | VendaFormInicializacionTestCase | test_orcamento_venda_form_campo_localize_desconto | Campo desconto localizado | PASSED |
| VEN-F-05 | VendaFormInicializacionTestCase | test_orcamento_venda_form_campo_localize_frete | Campo frete localizado | PASSED |
| VEN-F-06 | VendaFormInicializacionTestCase | test_orcamento_venda_form_campo_localize_impostos | Campo impostos localizado | PASSED |
| VEN-F-07 | VendaFormInicializacionTestCase | test_orcamento_venda_form_campo_localize_total_sem_imposto | Campo total_sem_imposto localizado | PASSED |
| VEN-F-08 | VendaFormWidgetsTestCase | test_widget_cliente_tiene_form_control | Widget cliente tiene clase 'form-control' | PASSED |
| VEN-F-09 | VendaFormWidgetsTestCase | test_widget_valor_total_readonly | Campo valor_total readonly | PASSED |
| VEN-F-10 | VendaFormWidgetsTestCase | test_widget_impostos_readonly | Campo impostos readonly | PASSED |
| VEN-F-11 | VendaFormWidgetsTestCase | test_widget_total_sem_imposto_readonly | Campo total_sem_imposto readonly | PASSED |
| VEN-F-12 | VendaFormWidgetsTestCase | test_widget_mod_frete_tiene_form_control | Widget mod_frete tiene clase 'form-control' | PASSED |
| VEN-F-13 | VendaFormWidgetsTestCase | test_widget_status_disabled | Campo status deshabilitado | PASSED |
| VEN-F-14 | VendaFormWidgetsTestCase | test_widget_orcamento_disabled_en_pedido | Campo orcamento deshabilitado en PedidoVendaForm | PASSED |
| VEN-F-15 | OrcamentoVendaFormValidacionTestCase | test_form_invalido_sin_cliente | Formulario invalido sin cliente | PASSED |
| VEN-F-16 | OrcamentoVendaFormValidacionTestCase | test_form_tiene_campo_data_vencimento | Campo data_vencimento presente | PASSED |
| VEN-F-17 | OrcamentoVendaFormValidacionTestCase | test_pedido_form_tiene_campo_data_entrega | Campo data_entrega presente en PedidoVendaForm | PASSED |
| VEN-F-18 | OrcamentoVendaFormValidacionTestCase | test_pedido_form_tiene_campo_orcamento | Campo orcamento presente en PedidoVendaForm | PASSED |
| VEN-F-19 | ItensVendaFormTestCase | test_campos_localizados | Campos quantidade, valor_unit, desconto, subtotal localizados | PASSED |
| VEN-F-20 | ItensVendaFormTestCase | test_campos_rateio_localizados | Campos rateio localizados | PASSED |
| VEN-F-21 | ItensVendaFormTestCase | test_campos_impostos_localizados | Campos impuestos localizados | PASSED |
| VEN-F-22 | ItensVendaFormTestCase | test_campos_extra_no_requeridos | Campos calculados no requeridos | PASSED |
| VEN-F-23 | ItensVendaFormTestCase | test_campos_modal_no_requeridos | Campos modal no requeridos | PASSED |
| VEN-F-24 | ItensVendaFormTestCase | test_widget_produto_clase_select_produto | Widget produto tiene clase 'select-produto' | PASSED |
| VEN-F-25 | ItensVendaFormTestCase | test_widget_subtotal_readonly | Campo subtotal readonly | PASSED |
| VEN-F-26 | ItensVendaFormTestCase | test_campos_vbc_localizados | Campos de base de calculo localizados | PASSED |
| VEN-F-27 | ItensVendaFormTestCase | test_campos_icms_uf_localizados | Campos ICMS por UF localizados | PASSED |
| VEN-F-28 | ItensVendaFormIsValidTestCase | test_is_valid_sin_producto_limpia_cleaned_data | cleaned_data vacio sin produto | PASSED |
| VEN-F-29 | PagamentoVendaFormTestCase | test_valor_parcela_localizado | Campo valor_parcela localizado | PASSED |
| VEN-F-30 | PagamentoVendaFormTestCase | test_indice_parcela_readonly | Campo indice_parcela readonly | PASSED |
| VEN-F-31 | PagamentoVendaFormTestCase | test_form_invalido_sin_vencimiento | Formulario invalido sin vencimiento | PASSED |
| VEN-F-32 | PagamentoVendaFormTestCase | test_form_invalido_sin_valor | Formulario invalido sin valor_parcela | PASSED |
| VEN-F-33 | PagamentoVendaFormTestCase | test_widget_vencimento_tiene_datepicker | Widget vencimiento tiene clase 'datepicker' | PASSED |
| VEN-F-34 | CondicaoPagamentoFormTestCase | test_form_instancia_correctamente | Formulario instancia con campos correctos | PASSED |
| VEN-F-35 | CondicaoPagamentoFormTestCase | test_widget_descricao_tiene_form_control | Widget descricao tiene clase 'form-control' | PASSED |
| VEN-F-36 | CondicaoPagamentoFormTestCase | test_widget_forma_tiene_form_control | Widget forma tiene clase 'form-control' | PASSED |
| VEN-F-37 | CondicaoPagamentoFormTestCase | test_form_invalido_sin_descricao | Formulario invalido sin descricao | PASSED |
| VEN-F-38 | CondicaoPagamentoFormTestCase | test_form_invalido_sin_n_parcelas | Formulario invalido sin n_parcelas | PASSED |
| VEN-F-39 | CondicaoPagamentoFormTestCase | test_widget_n_parcelas_tiene_form_control | Widget n_parcelas tiene clase 'form-control' | PASSED |

**Total pruebas forms vendas: 39**

---

### Archivo: test_models.py

| Codigo | Clase de Prueba | Metodo de Prueba | Descripcion | Resultado |
|--------|----------------|------------------|-------------|------------|
| VEN-M-01 | ChoicesVendasTestCase | test_status_orcamento_escolhas | Verifica codigos de STATUS_ORCAMENTO_ESCOLHAS | PASSED |
| VEN-M-02 | ChoicesVendasTestCase | test_status_pedido_venda_escolhas | Verifica codigos de STATUS_PEDIDO_VENDA_ESCOLHAS | PASSED |
| VEN-M-03 | ChoicesVendasTestCase | test_tipos_desconto_escolhas | Verifica codigos de TIPOS_DESCONTO_ESCOLHAS | PASSED |
| VEN-M-04 | ChoicesVendasTestCase | test_mod_frete_escolhas | Verifica codigos de MOD_FRETE_ESCOLHAS | PASSED |
| VEN-M-05 | ChoicesVendasTestCase | test_formas_pag_escolhas | Verifica codigos de FORMAS_PAG_ESCOLHAS | PASSED |
| VEN-M-06 | ItensVendaVprodTestCase | test_vprod_calculo_basico | vprod = quantidade * valor_unit | PASSED |
| VEN-M-07 | ItensVendaVprodTestCase | test_vprod_calculo_decimales | Calculo con decimales | PASSED |
| VEN-M-08 | ItensVendaVprodTestCase | test_vprod_cantidad_uno | Calculo con cantidad 1 | PASSED |
| VEN-M-09 | ItensVendaDescontoTestCase | test_desconto_tipo_valor | Descuento tipo valor fijo | PASSED |
| VEN-M-10 | ItensVendaDescontoTestCase | test_desconto_tipo_percentual | Descuento tipo porcentaje | PASSED |
| VEN-M-11 | ItensVendaDescontoTestCase | test_total_sem_desconto_tipo_valor | Total sin descuento tipo valor | PASSED |
| VEN-M-12 | ItensVendaDescontoTestCase | test_total_sem_desconto_tipo_percentual | Total sin descuento tipo porcentaje | PASSED |
| VEN-M-13 | ItensVendaImpostosTestCase | test_total_impostos_todos_nulos | Retorna 0 sin impuestos | PASSED |
| VEN-M-14 | ItensVendaImpostosTestCase | test_total_impostos_solo_vicms | Suma solo ICMS | PASSED |
| VEN-M-15 | ItensVendaImpostosTestCase | test_total_impostos_multiples | Suma ICMS, IPI, FCP | PASSED |
| VEN-M-16 | ItensVendaImpostosTestCase | test_total_com_impostos | Calcula total con impuestos | PASSED |
| VEN-M-17 | ItensVendaImpostosTestCase | test_total_com_impostos_sin_impuestos | Retorna subtotal sin impuestos | PASSED |
| VEN-M-18 | ItensVendaFormatTestCase | test_format_quantidade | Formatea cantidad | PASSED |
| VEN-M-19 | ItensVendaFormatTestCase | test_format_valor_unit | Formatea valor unitario | PASSED |
| VEN-M-20 | ItensVendaFormatTestCase | test_format_total | Formatea subtotal | PASSED |
| VEN-M-21 | ItensVendaFormatTestCase | test_format_vprod | Formatea vprod | PASSED |
| VEN-M-22 | ItensVendaFormatTestCase | test_format_total_impostos | Formatea suma de impuestos | PASSED |
| VEN-M-23 | ItensVendaFormatTestCase | test_format_total_com_imposto | Formatea total con impuestos | PASSED |
| VEN-M-24 | ItensVendaFormatTestCase | test_format_desconto | Formatea descuento | PASSED |
| VEN-M-25 | ItensVendaFormatTestCase | test_format_valor_attr_existente | Formatea atributo existente | PASSED |
| VEN-M-26 | ItensVendaFormatTestCase | test_format_valor_attr_nulo | Retorna None para atributo nulo | PASSED |
| VEN-M-27 | ItensVendaVbcUfDestTestCase | test_vbc_uf_dest | Calcula vbc_uf_dest = subtotal + vipi | PASSED |
| VEN-M-28 | VendaMetodosTestCase | test_get_total_sem_imposto | Calcula total sin impuestos | PASSED |
| VEN-M-29 | VendaMetodosTestCase | test_get_total_sem_imposto_sin_impuestos | Retorna valor_total sin impuestos | PASSED |
| VEN-M-30 | VendaMetodosTestCase | test_format_valor_total | Formatea valor_total | PASSED |
| VEN-M-31 | VendaMetodosTestCase | test_format_frete | Formatea frete | PASSED |
| VEN-M-32 | VendaMetodosTestCase | test_format_impostos | Formatea impostos | PASSED |
| VEN-M-33 | VendaMetodosTestCase | test_format_total_sem_imposto | Formatea total sin impuestos | PASSED |
| VEN-M-34 | VendaMetodosTestCase | test_format_seguro | Formatea seguro | PASSED |
| VEN-M-35 | VendaMetodosTestCase | test_format_despesas | Formatea despesas | PASSED |
| VEN-M-36 | VendaMetodosTestCase | test_format_desconto_tipo_valor | Formatea descuento tipo valor | PASSED |
| VEN-M-37 | VendaMetodosTestCase | test_get_forma_pagamento_sin_cond | Retorna cadena vacia sin condicion | PASSED |
| VEN-M-38 | VendaMetodosTestCase | test_get_local_orig_id_sin_local | Retorna cadena vacia sin local | PASSED |
| VEN-M-39 | VendaMetodosTestCase | test_get_valor_desconto_total_tipo_valor | Calcula descuento total tipo valor | PASSED |
| VEN-M-40 | VendaMetodosTestCase | test_str | Representacion string incluye ID | PASSED |
| VEN-M-41 | VendaMetodosTestCase | test_unicode | Representacion unicode incluye ID | PASSED |
| VEN-M-42 | VendaGetValorTotalAttrTestCase | test_get_valor_total_attr_suma_correctamente | Suma atributo de todos los items | PASSED |
| VEN-M-43 | VendaGetValorTotalAttrTestCase | test_get_valor_total_attr_valor_nulo | Retorna 0 para valores nulos | PASSED |
| VEN-M-44 | OrcamentoVendaTestCase | test_status_default | Status por defecto '0' | PASSED |
| VEN-M-45 | OrcamentoVendaTestCase | test_tipo_venda | tipo_venda retorna 'Orcamento' | PASSED |
| VEN-M-46 | OrcamentoVendaTestCase | test_str | String contiene ID | PASSED |
| VEN-M-47 | OrcamentoVendaTestCase | test_unicode | Unicode contiene ID | PASSED |
| VEN-M-48 | OrcamentoVendaTestCase | test_edit_url | URL contiene ID | PASSED |
| VEN-M-49 | PedidoVendaTestCase | test_status_default | Status por defecto '0' | PASSED |
| VEN-M-50 | PedidoVendaTestCase | test_tipo_venda | tipo_venda retorna 'Pedido' | PASSED |
| VEN-M-51 | PedidoVendaTestCase | test_str | String contiene ID | PASSED |
| VEN-M-52 | PedidoVendaTestCase | test_unicode | Unicode contiene ID | PASSED |
| VEN-M-53 | PedidoVendaTestCase | test_edit_url | URL contiene ID | PASSED |
| VEN-M-54 | PagamentoVendaModelTestCase | test_format_valor_parcela | Formatea valor_parcela | PASSED |
| VEN-M-55 | PagamentoVendaModelTestCase | test_format_vencimento | Formatea vencimiento a dd/mm/aaaa | PASSED |
| VEN-M-56 | CondicaoPagamentoTestCase | test_str | __str__ retorna descricao | PASSED |
| VEN-M-57 | CondicaoPagamentoTestCase | test_unicode | __unicode__ retorna descricao | PASSED |
| VEN-M-58 | ItensVendaVicmsCredSnTestCase | test_vicms_cred_sn_con_p_cred_sn | Calcula credito SN con p_cred_sn | PASSED |
| VEN-M-59 | ItensVendaVicmsCredSnTestCase | test_vicms_cred_sn_sin_p_cred_sn | Retorna '' sin p_cred_sn | PASSED |
| VEN-M-60 | ItensVendaVicmsCredSnTestCase | test_vicms_cred_sn_excepcion | Retorna '' en excepcion | PASSED |
| VEN-M-61 | ItensVendaMotDesonTestCase | test_get_mot_deson_icms_con_valor | Retorna motivo desoneracao | PASSED |
| VEN-M-62 | ItensVendaMotDesonTestCase | test_get_mot_deson_icms_sin_valor | Retorna '' sin motivo | PASSED |
| VEN-M-63 | ItensVendaMotDesonTestCase | test_get_mot_deson_icms_excepcion | Retorna '' en excepcion | PASSED |
| VEN-M-64 | ItensVendaAliquotaPisTestCase | test_get_aliquota_pis_valiq_format_true | Retorna aliquota PIS valiq con formato | PASSED |
| VEN-M-65 | ItensVendaAliquotaPisTestCase | test_get_aliquota_pis_valiq_format_false | Retorna aliquota PIS valiq sin formato | PASSED |
| VEN-M-66 | ItensVendaAliquotaPisTestCase | test_get_aliquota_pis_p_pis_format_true | Retorna aliquota PIS p_pis con formato | PASSED |
| VEN-M-67 | ItensVendaAliquotaPisTestCase | test_get_aliquota_pis_p_pis_format_false | Retorna aliquota PIS p_pis sin formato | PASSED |
| VEN-M-68 | ItensVendaAliquotaPisTestCase | test_get_aliquota_pis_does_not_exist | Retorna None si PIS no existe | PASSED |
| VEN-M-69 | ItensVendaAliquotaCofinsTestCase | test_get_aliquota_cofins_valiq_format_true | Retorna aliquota COFINS valiq con formato | PASSED |
| VEN-M-70 | ItensVendaAliquotaCofinsTestCase | test_get_aliquota_cofins_valiq_format_false | Retorna aliquota COFINS valiq sin formato | PASSED |
| VEN-M-71 | ItensVendaAliquotaCofinsTestCase | test_get_aliquota_cofins_p_cofins_format_true | Retorna aliquota COFINS p_cofins con formato | PASSED |
| VEN-M-72 | ItensVendaAliquotaCofinsTestCase | test_get_aliquota_cofins_p_cofins_format_false | Retorna aliquota COFINS p_cofins sin formato | PASSED |
| VEN-M-73 | ItensVendaAliquotaCofinsTestCase | test_get_aliquota_cofins_does_not_exist | Retorna None si COFINS no existe | PASSED |
| VEN-M-74 | ItensVendaCalcularPisCofinsTestCase | test_calcular_pis_cofins_con_valiq | Calcula PIS/COFINS con aliquota valor | PASSED |
| VEN-M-75 | ItensVendaCalcularPisCofinsTestCase | test_calcular_pis_cofins_con_percentual | Calcula PIS/COFINS con porcentaje | PASSED |
| VEN-M-76 | ItensVendaCalcularPisCofinsTestCase | test_calcular_pis_cofins_con_despesas_y_desconto | Calcula con gastos y descuento | PASSED |
| VEN-M-77 | ItensVendaCalcularPisCofinsTestCase | test_calcular_pis_cofins_does_not_exist | No calcula si PIS/COFINS no existe | PASSED |
| VEN-M-78 | ItensVendaCalcularPisCofinsTestCase | test_calcular_pis_cofins_sin_grupo_fiscal | No calcula sin grupo fiscal | PASSED |
| VEN-M-79 | VendaGetTotalProdutosTestCase | test_get_total_produtos | Suma vprod de todos los items | PASSED |
| VEN-M-80 | VendaGetTotalProdutosTestCase | test_format_total_produtos | Formatea total de productos | PASSED |
| VEN-M-81 | VendaGetTotalProdutosEstoqueTestCase | test_get_total_produtos_estoque_solo_controlados | Suma solo productos que controlan stock | PASSED |
| VEN-M-82 | VendaFormatDataEmissaoTestCase | test_format_data_emissao | Formatea fecha emision | PASSED |
| VEN-M-83 | VendaGetValorDescontoTotalPercentualTestCase | test_get_valor_desconto_total_tipo_percentual | Calcula descuento total porcentual | PASSED |
| VEN-M-84 | VendaFormatDescontoPercentualTestCase | test_format_desconto_tipo_percentual | Formatea descuento porcentual | PASSED |
| VEN-M-85 | VendaFormatTotalSemDescontoTestCase | test_format_total_sem_desconto | Formatea total sin descuento | PASSED |
| VEN-M-86 | VendaGetFormaPagamentoComCondTestCase | test_get_forma_pagamento_con_cond | Retorna forma de pago con condicion | PASSED |
| VEN-M-87 | VendaGetLocalOrigIdComLocalTestCase | test_get_local_orig_id_con_local | Retorna ID del local de origen | PASSED |
| VEN-M-88 | VendaGetChildTestCase | test_get_child_retorna_pedido | get_child retorna PedidoVenda | PASSED |
| VEN-M-89 | VendaGetChildTestCase | test_get_child_retorna_orcamento | get_child retorna OrcamentoVenda | PASSED |
| VEN-M-90 | OrcamentoVendaFormatDataVencimentoTestCase | test_format_data_vencimento | Formatea fecha vencimiento | PASSED |
| VEN-M-91 | PedidoVendaFormatDataEntregaTestCase | test_format_data_entrega | Formatea fecha entrega | PASSED |

**Total pruebas models vendas: 91**  
**Total pruebas modulo vendas: 130**

---

## Resumen Final por Modulo

| Modulo | Pruebas Forms | Pruebas Models | Total |
|--------|---------------|----------------|-------|
| compras | 12 | 54 | 66 |
| estoque | 27 | 22 | 49 |
| vendas | 39 | 91 | 130 |

**GRAN TOTAL: 245 pruebas**

---

## Resultados de Cobertura de Pruebas Unitarias

Una vez ejecutadas las pruebas unitarias sobre los módulos de Compras, Ventas e Inventario, se procedió a medir el porcentaje de cobertura de código utilizando la herramienta `coverage.py`. Los resultados obtenidos superan ampliamente el umbral mínimo establecido en el presente plan (85%), demostrando un alto nivel de madurez y calidad en el desarrollo de los componentes backend.

### Resumen de Cobertura Alcanzada

La cobertura general del sistema sobre los módulos evaluados alcanzó un **98.73%**, lo que evidencia una excelente ejecución de casos de prueba unitarios y una baja incidencia de líneas de código no ejercitadas durante las pruebas. A continuación, se presenta el detalle por módulo y componente:

<img width="1317" height="510" alt="cobertura_de_pruebas_unitarias" src="https://github.com/user-attachments/assets/22a76d80-73ae-4f40-9058-5a7daa7c988c" />

*Figura 1: Reporte de cobertura de código emitido por la herramienta `coverage`.*

### Análisis de los Resultados

| Componente | Cobertura Alcanzada | Estado frente al umbral (85%) |
|------------|---------------------|-------------------------------|
| **Módulo de Compras** (Modelos + Formularios) | 96.42% (promedio) | Excede el umbral |
| **Módulo de Ventas** (Modelos + Formularios) | 100% | Excede el umbral |
| **Módulo de Inventario (Estoque)** | 99.49% | Excede el umbral |
| **Cobertura Total Ponderada** | **98.73%** | Excede el umbral |

### Conclusión

Con un **98.73% de cobertura** (muy por encima del 85% exigido), se da por cumplido el objetivo de calidad en la fase de pruebas unitarias.

---

## Notas Tecnicas

1.  **Aislamiento de ForeignKey en modelos:** Las pruebas unitarias que requieren evitar la base de datos inicializan `_state = ModelState()` y escriben directamente en `_state.fields_cache` para inyectar mocks sin pasar por el descriptor del ORM, que exige instancias reales de modelo.

2.  **Estrategia mixta en estoque:** `test_models.py` combina `django.test.TestCase` (con BD real, para la senal `pre_delete`) y `unittest.TestCase` (en memoria, para metodos de formato y propiedades), coexistiendo sin conflicto en el mismo archivo.

3.  **Cobertura de metodos de formato:** Se han probado exhaustivamente los metodos `format_*` que utilizan `locale.format_string` para asegurar la correcta visualizacion de valores numericos.

4.  **Calculos fiscales:** Las pruebas de PIS/COFINS, ICMS e IPI validan los calculos con diferentes configuraciones de aliquota (valor fijo o porcentaje) y manejo de excepciones cuando no existen configuraciones fiscales.
