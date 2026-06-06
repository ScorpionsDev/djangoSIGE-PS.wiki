
## Índice

1. [Introducción](#1-introducción)  
   1.1 [Alcance](#11-alcance)  
   1.2 [Referencias](#12-referencias)  
   1.3 [Glosario](#13-glosario)  

2. [Contexto de las Pruebas](#2-contexto-de-las-pruebas)  
   2.1 [Proyecto y Subprocesos de Prueba](#21-proyecto-y-subprocesos-de-prueba)  
   2.2 [Elementos de Prueba](#22-elementos-de-prueba)  
   2.3 [Alcance de la Prueba](#23-alcance-de-la-prueba)  
   2.4 [Suposiciones y Restricciones](#24-suposiciones-y-restricciones)  
   2.5 [Partes Interesadas](#25-partes-interesadas)  

3. [Comunicación de las Pruebas](#3-comunicación-de-las-pruebas)  

4. [Registro de Riesgos](#4-registro-de-riesgos)  

5. [Estrategia de Prueba](#5-estrategia-de-prueba)  
   5.1 [Subprocesos de prueba](#51-subprocesos-de-prueba)  
   5.2 [Entregables de Prueba](#52-entregables-de-prueba)  
   5.3 [Técnicas de diseño de Prueba](#53-técnicas-de-diseño-de-prueba)  
   5.4 [Criterio de Finalización y Prueba](#54-criterio-de-finalización-y-prueba)  
   5.5 [Métricas](#55-métricas)  
   5.6 [Requisitos del entorno de Pruebas](#56-requisitos-del-entorno-de-pruebas)  
   5.7 [Re-testing y regresión de las Pruebas](#57-re-testing-y-regresión-de-las-pruebas)  
   5.8 [Criterios de Suspensión y Reanudación](#58-criterios-de-suspensión-y-reanudación)  

6. [Actividades y Estimados de Prueba](#6-actividades-y-estimados-de-prueba)  

---

## 1. Introducción

### 1.1 Alcance

Este plan define la estrategia, diseño y ejecución de las **pruebas unitarias (backend)** y las **pruebas funcionales de caja negra** para el sistema ERP **djangoSIGE**. El esfuerzo de validación se concentra estrictamente en tres módulos críticos del negocio:

| Módulo | Descripción |
|--------|-------------|
| **Compras** | Gestión de proveedores, presupuestos de compra, pedidos de compra y recepción de insumos. |
| **Ventas** | Gestión de clientes, presupuestos de venta, pedidos de venta, condiciones de pago y generación de PDF. |
| **Inventario (Estoque)** | Control de stock, entradas, salidas, transferencias entre locales y actualización automática de existencias. |

### 1.2 Referencias

- ISO/IEC/IEEE 29119 – Estándar Internacional para Pruebas de Software.
- Documentación oficial de Django 5.2 (Django Test Framework).
- Documentación de `coverage.py` (herramienta de cobertura de código).
- Repositorio fuente del proyecto: [djangoSIGE en GitHub](https://github.com/thiagopena/djangoSIGE).

### 1.3 Glosario

| Término | Definición |
|---------|-------------|
| **Prueba Unitaria (PU)** | Validación aislada de funciones, métodos, modelos o formularios, sin dependencias externas (sin base de datos real, sin peticiones HTTP). |
| **Prueba Funcional / Caja Negra** | Validación de requisitos desde la interfaz de usuario, sin acceso al código interno. |
| **Cobertura de Código** | Porcentaje de líneas de código ejecutadas por las pruebas unitarias. |
| **Mock / MagicMock** | Objeto simulado que reemplaza dependencias (ForeignKeys, servicios externos) para aislar la prueba. |
| **Estoque** | Término original del sistema para referirse al módulo de inventario y almacenamiento. |

---

## 2. Contexto de las Pruebas

### 2.1 Proyecto y Subprocesos de Prueba

El proyecto se divide en dos fases de prueba:

| Fase | Tipo de prueba | Responsable | Entorno |
|------|----------------|-------------|---------|
| **Fase de Desarrollo** | Pruebas Unitarias | Desarrolladores / Diseñadores de Pruebas | Local (máquina del desarrollador) |
| **Fase de Aseguramiento** | Pruebas Funcionales (Caja Negra) | Analistas de Pruebas | Entorno controlado con Docker |

**Subprocesos por módulo:**

- **Compras:** Modelos, formularios, vistas de integración.
- **Ventas:** Modelos, formularios, vistas de integración.
- **Inventario:** Modelos (con señal `pre_delete`), formularios, vistas de integración.

### 2.2 Elementos de Prueba

| Tipo | Elementos evaluados |
|------|----------------------|
| **Pruebas Unitarias** | Modelos (`models.py`), formularios (`forms.py`), métodos de cálculo, propiedades, validaciones personalizadas. |
| **Pruebas Funcionales** | Flujos completos: crear presupuesto, generar pedido, facturar, actualizar stock. |

### 2.3 Alcance de la Prueba

**Incluido:**

- Pruebas unitarias de modelos y formularios (aisladas, sin base de datos real).
- Pruebas de integración limitadas (vistas con base de datos de prueba).
- Medición de cobertura de código con `coverage.py` (mínimo 85% por módulo).
- Validación de la señal `pre_delete` en inventario (reajuste de stock).

**Excluido:**

- Pruebas de rendimiento o carga.
- Pruebas de seguridad avanzadas (penetration testing).
- Pruebas de infraestructura (Docker, PostgreSQL).
- Pruebas de aceptación del usuario (UAT).

### 2.4 Suposiciones y Restricciones

**Suposiciones:**

- El entorno de pruebas replicará fielmente el entorno de desarrollo (Python 3.12, Django 5.2, PostgreSQL 18 bajo Docker).
- Los datos de prueba se generan con `Faker` y se aíslan en transacciones temporales.

**Restricciones:**

- Las pruebas unitarias no pueden depender de la base de datos real; se usan `MagicMock` para simular ForeignKeys.
- La corrección de defectos depende de la disponibilidad del equipo de desarrollo.
- La ejecución completa de las pruebas unitarias (245 pruebas) toma aproximadamente 0.25 segundos; las de integración (66 pruebas) toman aproximadamente 18 segundos.

### 2.5 Partes Interesadas

| Rol | Responsabilidad |
|-----|------------------|
| **Docente** | Aprobación de criterios de aceptación y plan de pruebas. |
| **Líder de Pruebas** | Coordinación, supervisión, gestión de riesgos. |
| **Analista de Pruebas** | Diseño y ejecución de casos de prueba funcionales. |
| **Arquitecto de Pruebas** | Definición de estrategia y herramientas (coverage.py, unittest.mock). |
| **Diseñador de Pruebas** | Implementación de pruebas unitarias en código. |

---

## 3. Comunicación de las Pruebas

| Punto de Comunicación | Propósito | Frecuencia | Medios | Responsable |
|-----------------------|-----------|------------|--------|--------------|
| Reunión de inicio | Establecer objetivos y plan | Una vez | Google Meet | Líder de Pruebas |
| Reuniones de revisión | Verificar avances y defectos | 3 veces por semana | Google Meet + Drive | Líder de Pruebas |
| Reportes de estado | Estado general de pruebas | Diario (reunión breve) | ClickUp, Drive | Analista de Pruebas |
| Reporte de cobertura | Medición de cobertura de código | Por sprint | `coverage report` | Arquitecto de Pruebas |

---

## 4. Registro de Riesgos

| Número | Riesgo | Probabilidad | Impacto | Severidad | Plan de Mitigación |
|--------|--------|--------------|---------|-----------|---------------------|
| 1 | Falsos positivos por mal uso de mocks | 3 | 4 | 12 | Revisión de código de pruebas por el Arquitecto de Pruebas. |
| 2 | Baja cobertura en módulo Ventas (inicial 47%) | 2 | 5 | 10 | Priorizar creación de pruebas unitarias para `vendas/models.py`. |
| 3 | Dependencias entre módulos (Compras e Inventario) | 3 | 3 | 9 | Usar `patch` para aislar dependencias. |
| 4 | Error en señal `pre_delete` de inventario | 2 | 4 | 8 | Prueba específica con base de datos real (DjangoTestCase). |
| 5 | Configuración incorrecta de cobertura | 2 | 3 | 6 | Validar `.coveragerc` antes de cada ejecución. |

---

## 5. Estrategia de Prueba

### 5.1 Subprocesos de prueba

| Subproceso | Descripción |
|------------|-------------|
| **Unitarias – Compras** | Validación de `ItensCompra`, `Compra`, `OrcamentoCompra`, `PedidoCompra` y sus formularios. |
| **Unitarias – Ventas** | Validación de `ItensVenda`, `Venda`, `OrcamentoVenda`, `PedidoVenda`, `CondicaoPagamento`. |
| **Unitarias – Inventario** | Validación de `LocalEstoque`, `ProdutoEstocado`, `MovimentoEstoque`, `EntradaEstoque`, `SaidaEstoque`, `TransferenciaEstoque` y sus formularios. |
| **Funcionales (integración)** | Flujos completos: presupuesto de venta, pedido, facturación, actualización de stock. |

### 5.2 Entregables de Prueba

- Plan de pruebas (este documento).
- Casos de prueba unitarios (archivos `test_models.py` y `test_forms.py` por módulo).
- Configuración de cobertura (`.coveragerc`).
- Reportes de cobertura (consola y HTML).
- Registro de defectos (GitHub Issues).
- Informe final de pruebas.

### 5.3 Técnicas de diseño de Prueba

| Técnica | Aplicación |
|---------|-------------|
| **Partición de equivalencia** | Datos válidos versus inválidos en formularios (ejemplo: cantidad negativa en stock). |
| **Análisis de valores límite** | Stock mínimo igual a cero, cantidad máxima permitida. |
| **Pruebas de transición de estados** | Presupuesto, Pedido, Facturado, Cancelado, Recibido. |
| **Aislamiento con mocks** | Sustitución de ForeignKeys con `MagicMock` en pruebas unitarias. |
| **Pruebas de señal** | Validación de `pre_delete` para reajuste de stock. |

### 5.4 Criterio de Finalización y Prueba

Se consideran finalizadas las pruebas cuando se cumplen las siguientes condiciones:

- Se ejecutaron el 100% de las pruebas unitarias diseñadas (245 pruebas).
- La cobertura de código en los tres módulos supera el 85% (se alcanzó 98.73% en unitarias).
- Todos los defectos críticos y de alta prioridad fueron corregidos y verificados.
- El Líder de Pruebas ha aprobado el informe final de pruebas.

### 5.5 Métricas

| Métrica | Fórmula | Umbral |
|---------|---------|--------|
| Cobertura de código (unitarias) | (líneas ejecutadas / total líneas) × 100 | Mayor o igual a 85% |
| Tasa de éxito de pruebas | (casos exitosos / total casos) × 100 | Mayor o igual a 95% |
| Tiempo de ejecución de pruebas | Tiempo total de la suite | Menor a 1 minuto (unitarias) |

**Resultados alcanzados:**

| Módulo | Cobertura unitaria |
|--------|-------------------|
| Compras | 94 – 100% |
| Ventas | 100% |
| Inventario | 98 – 100% |
| **Promedio** | **98.73%** |

### 5.6 Requisitos del entorno de Pruebas

#### 5.6.1 Ambiente de pruebas

| Componente | Versión / Configuración |
|------------|--------------------------|
| Sistema operativo | Ubuntu 22.04 / Windows 11 |
| Navegadores | Chrome, Firefox, Edge (últimas versiones) |
| Contenedores | Docker Compose con PostgreSQL 18, Gunicorn, Nginx |

#### 5.6.2 Herramientas de Pruebas

| Herramienta | Propósito |
|-------------|-----------|
| `unittest` / `django.test.TestCase` | Framework base de pruebas unitarias. |
| `coverage.py` | Medición de cobertura de código. |
| `unittest.mock` / `MagicMock` | Aislamiento de dependencias. |
| `selenium` (opcional) | Pruebas funcionales automatizadas. |

### 5.7 Re-testing y regresión de las Pruebas

- **Re-testing:** Se ejecuta inmediatamente después de corregir un defecto, usando el mismo caso de prueba que falló originalmente.
- **Regresión:** Se ejecuta la suite completa de pruebas unitarias (245 pruebas) antes de cada commit y en cada solicitud de integración mediante GitHub Actions.

### 5.8 Criterios de Suspensión y Reanudación

#### 5.8.1 Criterios de suspensión

Las pruebas se suspenden si:

- El contenedor de PostgreSQL no responde a las conexiones.
- La cobertura de código cae por debajo del 70% en algún módulo crítico.
- Se detecta un error bloqueante en la lógica de actualización de stock.

#### 5.8.2 Criterio de reanudación

Las pruebas se reanudan cuando:

- El entorno de pruebas ha sido restaurado y validado.
- Los errores bloqueantes han sido corregidos y verificados mediante re-testing.

---

## 6. Actividades y Estimados de Prueba

| Actividad | Duración estimada | Responsable |
|-----------|-------------------|--------------|
| Definición de estrategia de pruebas unitarias | 1 día | Arquitecto de Pruebas |
| Configuración de `coverage.py` y `.coveragerc` | 0.5 día | Arquitecto de Pruebas |
| Implementación de pruebas unitarias – Compras | 2 días | Diseñador de Pruebas |
| Implementación de pruebas unitarias – Ventas | 2 días | Diseñador de Pruebas |
| Implementación de pruebas unitarias – Inventario | 1.5 días | Diseñador de Pruebas |
| Ejecución y ajuste de cobertura | 1 día | Analista de Pruebas |
| Documentación de resultados | 1 día | Líder de Pruebas |
