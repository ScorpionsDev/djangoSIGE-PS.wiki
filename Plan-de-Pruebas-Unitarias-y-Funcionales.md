
## Índice

1. [Introducción](#1-introducción)  
   1.1 [Alcance](#11-alcance)  
   1.2 [Referencias](#12-referencias)  
   1.3 [Glosario](#13-glosario)  

2. [Contexto y Arquitectura de Entornos](#2-contexto-y-arquitectura-de-entornos)  
   2.1 [Entorno de Desarrollo (DEV)](#21-entorno-de-desarrollo-dev)  
   2.2 [Entorno de Pruebas (QA Controlado)](#22-entorno-de-pruebas-qa-controlado)  

3. [Requisitos del Entorno y Herramientas](#3-requisitos-del-entorno-y-herramientas)  
   3.1 [Requisitos de Software (Stack Tecnológico)](#31-requisitos-de-software-stack-tecnológico)  
   3.2 [Requisitos de Hardware y Navegadores](#32-requisitos-de-hardware-y-navegadores)  
   3.3 [Herramientas de Testing](#33-herramientas-de-testing)  

4. [Estrategia de Pruebas Unitarias (Fase DEV)](#4-estrategia-de-pruebas-unitarias-fase-dev)  
   4.1 [Cobertura de Código Mínima](#41-cobertura-de-código-mínima)  
   4.2 [Elementos a Evaluar a Nivel de Código](#42-elementos-a-evaluar-a-nivel-de-código)  
   4.3 [Configuración del Framework de Pruebas Unitarias](#43-configuración-del-framework-de-pruebas-unitarias)  
   4.4 [Configuración de la Herramienta de Cobertura](#44-configuración-de-la-herramienta-de-cobertura)  

5. [Estrategia de Pruebas Funcionales / Caja Negra (Fase QA)](#5-estrategia-de-pruebas-funcionales--caja-negra-fase-qa)  
   5.1 [Técnicas de Diseño de Caja Negra](#51-técnicas-de-diseño-de-caja-negra)  
   5.2 [Escenarios Funcionales por Módulo Evaluado](#52-escenarios-funcionales-por-módulo-evaluado)  

6. [Métricas de Calidad y Cobertura](#6-métricas-de-calidad-y-cobertura)  

7. [Gestión de Defectos y Criterios de Suspensión](#7-gestión-de-defectos-y-criterios-de-suspensión)  
   7.1 [Criterios de Suspensión de Pruebas en QA](#71-criterios-de-suspensión-de-pruebas-en-qa)  
   7.2 [Criterios de Reanudación](#72-criterios-de-reanudación)  

8. [Registro de Riesgos](#8-registro-de-riesgos)  

9. [Resultados de Cobertura de Pruebas Unitarias](#9-resultados-de-cobertura-de-pruebas-unitarias)  
   9.1 [Resumen de Cobertura Alcanzada](#91-resumen-de-cobertura-alcanzada)  
   9.2 [Análisis de los Resultados](#92-análisis-de-los-resultados)  
   9.3 [Conclusión](#93-conclusión)

---

## 1. Introducción

### 1.1 Alcance

Este plan define exclusivamente la estrategia, el diseño y la ejecución de las **Pruebas Unitarias** (Fase de Desarrollo) y las **Pruebas Funcionales de Caja Negra** (Fase de Aseguramiento) para el sistema ERP **djangoSIGE**. El esfuerzo de validación se concentra estrictamente en tres módulos clave del negocio:

| Módulo | Descripción |
|--------|-------------|
| **Compras** | Gestión de proveedores, órdenes de compra y recepción de insumos. |
| **Ventas** | Gestión de clientes, presupuestos, pedidos de venta y generación de comprobantes en PDF. |
| **Inventario (Estoque)** | Control de stock, entradas, salidas, transferencias entre locales y actualización automática de existencias. |

### 1.2 Referencias

- Norma ISO/IEC/IEEE 29119 (Estándar Internacional para Pruebas de Software).
- Documentación oficial de Django 5.2 (Django Test Framework).
- Documentación de `coverage.py` (herramienta de cobertura de código).
- Repositorio fuente del proyecto djangoSIGE en GitHub.

### 1.3 Glosario

| Término | Definición |
|---------|-------------|
| **Prueba Unitaria (PU)** | Validación aislada de funciones, métodos, modelos o formularios, sin dependencias externas (sin base de datos real, sin peticiones HTTP). |
| **Prueba Funcional / Caja Negra** | Validación de requisitos desde la interfaz de usuario, sin acceso al código interno. |
| **Cobertura de Código** | Porcentaje de líneas de código ejecutadas por las pruebas unitarias. |
| **Mock / MagicMock** | Objeto simulado que reemplaza dependencias (ForeignKeys, servicios externos) para aislar la prueba. |
| **Estoque** | Término original del sistema para referirse al módulo de inventario y almacenamiento. |

---

## 2. Contexto y Arquitectura de Entornos

Para mitigar riesgos y asegurar la repetibilidad de las pruebas, el equipo operará bajo dos entornos con fronteras técnicas bien definidas:

### 2.1 Entorno de Desarrollo (DEV)

- **Objetivo:** Creación, ejecución y depuración de las Pruebas Unitarias.
- **Dinámica:** Cada desarrollador ejecuta de manera local las pruebas automatizadas sobre sus propios módulos utilizando bases de datos en memoria o instancias locales de desarrollo. El código no puede ser promovido a QA si no cumple con el umbral de cobertura automatizada.

### 2.2 Entorno de Pruebas (QA Controlado)

- **Objetivo:** Ejecución de pruebas funcionales de caja negra sobre el sistema integrado y desplegado.
- **Estructura:** Entorno unificado y exclusivo para todo el equipo de pruebas, desplegado mediante **Docker Compose**. Los evaluadores interactúan con el sistema únicamente a través de la interfaz web corporativa, simulando el comportamiento real del usuario final.

---

## 3. Requisitos del Entorno y Herramientas

### 3.1 Requisitos de Software (Stack Tecnológico)

Para que el sistema se ejecute bajo condiciones idénticas de QA, el entorno unificado debe contar con las siguientes versiones de software:

| Componente | Versión |
|------------|---------|
| Motor de Base de Datos | PostgreSQL 18 |
| Lenguaje de Programación | Python 3.12 |
| Framework Web | Django 5.2 |
| Orquestador de Contenedores | Docker 25.0+ y Docker Compose v2.0+ |

### 3.2 Requisitos de Hardware y Navegadores

| Recurso | Especificación |
|---------|----------------|
| Navegadores Soportados | Google Chrome (versión 120+), Mozilla Firefox (versión 122+), Microsoft Edge (versión 120+) |
| Resolución de Pantalla | Mínimo 1366 x 768 píxeles |

### 3.3 Herramientas de Testing

| Herramienta | Propósito |
|-------------|-----------|
| `unittest` / `django.test.TestCase` | Framework base de pruebas unitarias |
| `coverage.py` | Medición de cobertura de código |
| `unittest.mock` / `MagicMock` | Aislamiento de dependencias |
| `selenium` (opcional) | Automatización de pruebas funcionales de caja negra |

---

## 4. Estrategia de Pruebas Unitarias (Fase DEV)

### 4.1 Cobertura de Código Mínima

Se establece de manera obligatoria que los componentes backend de los módulos de Compras, Ventas e Inventario alcancen un **mínimo del 85% de cobertura** de líneas de código (*Code Coverage*).

### 4.2 Elementos a Evaluar a Nivel de Código

| Elemento | Descripción |
|----------|-------------|
| **Modelos (Models)** | Restricciones de unicidad, tipos de datos, llaves foráneas cruzadas, integridad referencial al eliminar registros. |
| **Lógica de Negocio (Forms/Models)** | Funciones de cálculo automático de impuestos, balance de cuentas, actualización de existencias. |
| **Simulaciones (Mocks)** | Sustitución de llamadas externas (servicios de facturación electrónica) para evitar fallos por intermitencias de red. |

### 4.3 Configuración del Framework de Pruebas Unitarias

Se empleará el framework de pruebas unitarias incorporado en Django, basado en `unittest` y `django.test.TestCase`. La estructura de pruebas se organizará dentro del directorio `djangosige/tests/`, manteniendo la siguiente organización:

- Los casos de prueba se agruparán por módulo (compras, ventas, estoque).
- Se diferenciarán claramente las pruebas unitarias (modelos y formularios) de las pruebas de integración (vistas).
- Los datos de prueba se cargarán desde archivos fixture ubicados en `djangosige/tests/fixtures/`.
- La ejecución de las pruebas se activará mediante el comando estándar de Django:

```bash
python manage.py test
```

### 4.4 Configuración de la Herramienta de Cobertura

Se definirá el uso de la herramienta `coverage.py` para medir el porcentaje de cobertura de código durante la ejecución de las pruebas unitarias. La configuración establecerá lo siguiente:

- **Fuentes a medir:** exclusivamente los directorios de los módulos Compras, Ventas e Inventario (`djangosige/apps/compras`, `djangosige/apps/vendas`, `djangosige/apps/estoque`).
- **Exclusiones:** se omitirán del análisis los directorios de migraciones, pruebas, archivos de caché, así como los archivos `admin.py` y `apps.py`.
- **Umbral mínimo de cobertura:** se fijará en **85%** como condición obligatoria para considerar exitosa la ejecución de pruebas.
- **Reportes:** se generarán reportes en consola y en formato HTML para facilitar el análisis de líneas no cubiertas.

La ejecución de las pruebas con cobertura se realizará mediante comandos que integren `coverage` con el gestor de pruebas de Django.

---

## 5. Estrategia de Pruebas Funcionales / Caja Negra (Fase QA)

Las pruebas de caja negra validarán los requisitos operacionales de los tres módulos seleccionados sin inspeccionar el código.

### 5.1 Técnicas de Diseño de Caja Negra

| Técnica | Aplicación |
|---------|-------------|
| **Partición de Equivalencia** | División de datos de entrada en rangos válidos e inválidos (ejemplo: cantidades de stock negativas versus permitidas). |
| **Análisis de Valores Límite** | Pruebas en fronteras de datos (ejemplo: venta con total igual a cero, última unidad disponible). |
| **Tablas de Decisión** | Combinación de condiciones complejas (cliente de estado X, producto con impuesto Y → descuento Z). |
| **Transición de Estados** | Pruebas secuenciales: Presupuesto → Pedido → Despacho de Estoque. |

### 5.2 Escenarios Funcionales por Módulo Evaluado

**Módulo de Compras**

| Escenario |
|-----------|
| Registro de proveedores con datos fiscales correctos e incorrectos (Partición de Equivalencia). |
| Flujo completo: Orden de Compra → estado "Recibido". |
| Verificación de actualización del costo promedio tras recepción de productos. |

**Módulo de Ventas**

| Escenario |
|-----------|
| Creación de pedidos evaluando límite de crédito del cliente. |
| Validación de exportación y formato visual de presupuestos y facturas en PDF. |
| Restricción de acceso a pantallas de facturación según rol del usuario. |

**Módulo de Inventario (Estoque)**

| Escenario |
|-----------|
| Decremento automático de existencias tras confirmación de venta. |
| Ingreso manual de mercancía por ajuste de inventario o devolución. |
| Disparo de alertas cuando el stock se sitúa por debajo del nivel mínimo (Análisis de Valores Límite). |

---

## 6. Métricas de Calidad y Cobertura

Para dar por concluido el ciclo de pruebas y certificar la entrega, se recopilarán las siguientes métricas:

| Métrica | Fórmula | Umbral |
|---------|---------|--------|
| **Cobertura de Código (CC)** | (Líneas ejecutadas / Total de líneas) × 100 | ≥ 85% |
| **Tasa de Éxito de Pruebas Funcionales (TEP)** | (Casos exitosos / Total de casos ejecutados) × 100 | ≥ 95% |
| **Densidad de Defectos (DD)** | Defectos detectados / Requisitos funcionales probados | Registro continuo |

---

## 7. Gestión de Defectos y Criterios de Suspensión

### 7.1 Criterios de Suspensión de Pruebas en QA

Las actividades del equipo de pruebas funcionales se detendrán inmediatamente si se presenta alguna de las siguientes condiciones:

- El contenedor de PostgreSQL 18 no inicializa o rechaza conexiones de la aplicación Django.
- La pantalla de inicio de sesión arroja error HTTP 500 que impide el acceso a la plataforma.
- Falta de datos base iniciales (catálogo de productos e inventario) que imposibilite ejecutar los flujos de compras o ventas.
- La cobertura de código cae por debajo del 70% en algún módulo crítico.
- Se detecta un error bloqueante en la lógica de actualización de stock.

### 7.2 Criterios de Reanudación

Las pruebas funcionales se reanudarán una vez que se cumplan las siguientes condiciones:

- El equipo de desarrollo despliegue una corrección estable en el entorno de QA.
- Se verifique la conectividad del stack Docker.
- El Líder de Pruebas valide la viabilidad de los flujos principales.
- El entorno de pruebas haya sido restaurado y validado.
- Los errores bloqueantes hayan sido corregidos y verificados mediante re-testing.

---

## 8. Registro de Riesgos

| Número | Riesgo | Prob. | Imp. | Sev. | Plan de Mitigación |
|--------|--------|-------|------|------|--------------------|
| 1 | Falsos positivos por mal uso de mocks | 3 | 4 | 12 | Revisión de código por el Arquitecto de Pruebas |
| 2 | Baja cobertura inicial en algún módulo | 2 | 5 | 10 | Priorizar creación de pruebas unitarias |
| 3 | Dependencias entre módulos (Compras e Inventario) | 3 | 3 | 9 | Usar `patch` para aislar dependencias |
| 4 | Error en señal de actualización de stock | 2 | 4 | 8 | Prueba específica con base de datos real |
| 5 | Configuración incorrecta de cobertura | 2 | 3 | 6 | Validar configuración antes de cada ejecución |
| 6 | Dependencias externas no disponibles | 2 | 5 | 10 | Estrategia de pruebas offline con mocks |
| 7 | Diferencias entre ambiente local y producción | 4 | 4 | 16 | Documentar limitaciones del ambiente local |

---

## 9. Resultados de Cobertura de Pruebas Unitarias

Una vez ejecutadas las pruebas unitarias sobre los módulos de Compras, Ventas e Inventario, se procedió a medir el porcentaje de cobertura de código utilizando la herramienta `coverage.py`. Los resultados obtenidos superan ampliamente el umbral mínimo establecido en el presente plan (85%), demostrando un alto nivel de madurez y calidad en el desarrollo de los componentes backend.

### 9.1 Resumen de Cobertura Alcanzada

La cobertura general del sistema sobre los módulos evaluados alcanzó un **98.73%**, lo que evidencia una excelente ejecución de casos de prueba unitarios y una baja incidencia de líneas de código no ejercitadas durante las pruebas. A continuación, se presenta el detalle por módulo y componente:

<img width="1317" height="510" alt="cobertura_de_pruebas_unitarias" src="https://github.com/user-attachments/assets/22a76d80-73ae-4f40-9058-5a7daa7c988c" />

*Figura 1: Reporte de cobertura de código emitido por la herramienta `coverage`.*

### 9.2 Análisis de los Resultados

| Componente | Cobertura Alcanzada | Estado frente al umbral (85%) |
|------------|---------------------|-------------------------------|
| **Módulo de Compras** (Modelos + Formularios) | 96.42% (promedio) | Excede el umbral |
| **Módulo de Ventas** (Modelos + Formularios) | 100% | Excede el umbral |
| **Módulo de Inventario (Estoque)** | 99.49% | Excede el umbral |
| **Cobertura Total Ponderada** | **98.73%** | Excede el umbral |

### 9.3 Conclusión

Con un **98.73% de cobertura** (muy por encima del 85% exigido), se da por cumplido el objetivo de calidad en la fase de pruebas unitarias.