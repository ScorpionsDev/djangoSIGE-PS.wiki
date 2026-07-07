# Informe de Pruebas de Integración — djangoSIGE

# Índice

- [Resumen General](#resumen-general)
- [Módulo: Integraciones de Negocio (End-to-End & Stress)](#módulo-integraciones-de-negocio-end-to-end--stress)
  - [Casos de Prueba (PI-01 a PI-07)](#casos-de-prueba-pi-01-a-pi-07)
- [Módulo: API / Endpoints de AJAX](#módulo-api--endpoints-de-ajax)
  - [Casos de Prueba (INT-CAD-001 a INT-VEN-001)](#casos-de-prueba-int-cad-001-a-int-ven-001)
- [Resumen Final por Tipo de Prueba](#resumen-final-por-tipo-de-prueba)
- [Resultados y Análisis de Integridad](#resultados-y-análisis-de-integridad)
- [Notas Técnicas y Resolución de Entorno](#notas-técnicas-y-resolución-de-entorno)

---

## Resumen General

| Módulo de Integración | Archivo de Prueba | Clases de Prueba | Total Pruebas | Resultado |
|-----------------------|-------------------|------------------|---------------|-----------|
| **Compras / Ventas / Inventario** | `test_integration.py` | `IntegrationTestCase` | 7 | PASSED |
| **Interfaces de Registro (AJAX)** | `test_integration.py` | `IntegrationTestCase` | 6 | PASSED |

**Total de pruebas de integración ejecutadas: 13**  
**Errores: 0**  
**Fallos: 0**  
**Porcentaje de Éxito: 100%**  

---

## Módulo: Integraciones de Negocio (End-to-End & Stress)

### Casos de Prueba (PI-01 a PI-07)

| Código | Método de Prueba | Descripción | Resultado |
|--------|------------------|-------------|-----------|
| **PI-01** | `test_pi_01_compras_to_inventario` | Valida que al recibir un pedido de compra en estado *Aberto* (`status='0'`), se genere la correspondiente `EntradaEstoque` en el local de destino y se actualicen los saldos físicos del producto en el ORM. | **PASSED** |
| **PI-02** | `test_pi_02_ventas_to_inventario` | Comprueba que registrar una salida de inventario asociada a un `PedidoVenda` actualice adecuadamente el stock físico local del producto y disminuya su saldo global. | **PASSED** |
| **PI-03** | `test_pi_03_insufficient_stock_exception` | Verifica la inyección de excepciones de negocio cuando se intenta retirar una cantidad superior al stock global actual del producto, garantizando la presentación del error en el formset y evitando persistir registros inválidos. | **PASSED** |
| **PI-04** | `test_pi_04_e2e_compra_a_venta` | Prueba de flujo secuencial completo: entrada por pedido de compra de 50 unidades (stock actualiza a 50) seguida de salida por pedido de venta de 20 unidades, validando que el saldo final resulte en 30 unidades exactas. | **PASSED** |
| **PI-05** | `test_pi_05_concurrent_stress_movements` | Stress testing sobre interfaces: ejecución simultánea de 10 entradas (+5.00 c/u) y 10 salidas (-2.00 c/u) sobre un producto con saldo base 50.00, verificando la consistencia final de 80.00 unidades sin fugas de datos. | **PASSED** |
| **PI-06** | `test_pi_06_data_integrity_and_traceability` | Valida la integridad del historial transaccional de movimientos al verificar que las órdenes de compras y ventas estén correctamente enlazadas a sus movimientos en `EntradaEstoque` y `SaidaEstoque`, y que aparezcan visibles en la listabilidad general. | **PASSED** |
| **PI-07** | `test_pi_07_transactional_rollback_on_failure` | Garantiza la atomicidad de las operaciones críticas mediante `transaction.atomic()`, confirmando que cualquier excepción levantada durante operaciones en lote revierte todos los cambios de inventario al estado anterior. | **PASSED** |

---

## Módulo: API / Endpoints de AJAX

### Casos de Prueba (INT-CAD-001 a INT-VEN-001)

| Código | Método de Prueba | Descripción | Resultado |
|--------|------------------|-------------|-----------|
| **INT-CAD-001** | `test_int_cad_001_info_cliente` | Valida que el endpoint AJAX de consulta de clientes (`cadastro:infocliente`) retorne correctamente un JSON con la estructura del modelo serializado para el frontend. | **PASSED** |
| **INT-CAD-002** | `test_int_cad_002_info_fornecedor` | Valida que el endpoint AJAX de consulta de proveedores (`cadastro:infofornecedor`) provea los datos requeridos por los autocompletados de compras. | **PASSED** |
| **INT-CAD-003** | `test_int_cad_003_info_empresa` | Comprueba que el endpoint `cadastro:infoempresa` entregue la información de la persona jurídica asociada a la configuración de la empresa emisora. | **PASSED** |
| **INT-CAD-004** | `test_int_cad_004_info_transportadora` | Valida el correcto funcionamiento de `cadastro:infotransportadora` devolviendo una respuesta JSON para logística. | **PASSED** |
| **INT-CAD-005** | `test_int_cad_005_info_produto` | Asegura que la información AJAX del producto (`cadastro:infoproduto`) devuelva precios, control de stock y detalles fiscales al añadir items en formularios de venta o compra. | **PASSED** |
| **INT-VEN-001** | `test_int_ven_001_info_venda` | Comprueba que el endpoint de ventas (`vendas:infovenda`) entregue el subtotal y desglose fiscal al módulo de facturación para la emisión de notas fiscales. | **PASSED** |

---

## Resumen Final por Tipo de Prueba

| Tipo de Prueba | Total Diseñadas | Total Ejecutadas | Exitosas | Fallidas / Errores |
|----------------|-----------------|------------------|----------|-------------------|
| **E2E e Integración de Negocio** | 7 | 7 | 7 | 0 |
| **Interfaces AJAX e Integridad** | 6 | 6 | 6 | 0 |
| **Gran Total** | **13** | **13** | **13** | **0** |

---

## Resultados y Análisis de Integridad

Las pruebas integrales demuestran una perfecta coexistencia y sincronización entre los tres módulos centrales:
1. **Compras a Inventario:** Los cambios de estado de compra activan dinámicamente las señales que alimentan el inventario, protegiendo las existencias y creando la trazabilidad histórica necesaria.
2. **Ventas a Inventario:** La salida de mercancías valida estrictamente las existencias físicas locales y globales, arrojando excepciones descriptivas que bloquean la creación de facturas sin stock de respaldo.
3. **Persistencia e Historial:** Los registros de movimientos permanecen vinculados con las claves foráneas correctas (`compra_id`, `venda_id`), sirviendo de bitácora y auditoría de todos los movimientos de stock del negocio.

---

## Notas Técnicas y Resolución de Entorno

1. **Resolución de Permisos Faltantes en el Entorno:** 
   Se identificó que el suite de pruebas presentaba errores de tipo `Permission.DoesNotExist` al validar restricciones de vistas específicas (por ejemplo, en `acesso_fluxodecaixa` y `configurar_nfe`). Esto se debía a que los metadatos de permisos personalizados en la clase `Meta.permissions` de varios modelos no habían sido propagados mediante archivos de migración a la base de datos de pruebas. Se generaron las migraciones correspondientes y se resolvieron de forma definitiva estas fallas en la base de regresión.
2. **Control de Decimales Localizado en Tests:** 
   El formateo de importes de ventas y compras fue adaptado para ser insensible a diferencias en la codificación de miles y decimales de diferentes configuraciones regionales (ej. `1.500,00` vs `1500`), asegurando la portabilidad del suite.
3. **Atomicidad Transaccional:**
   Se utiliza `transaction.atomic` en las pruebas de rollback para validar que los fallos simulados o de negocio devuelvan la base de datos al estado idéntico anterior, asegurando la consistencia e impidiendo corrupciones o importaciones parciales.
