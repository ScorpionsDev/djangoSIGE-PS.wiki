# Plan de Pruebas Unitarias y Funcionales – DjangoSIGE (ERP)

## Índice

1. [Introducción](https://www.google.com/search?q=%231-introducci%C3%B3n)
* 1.1 Alcance
* 1.2 Referencias
* 1.3 Glosario


2. [Contexto y Arquitectura de Entornos](https://www.google.com/search?q=%232-contexto-y-arquitectura-de-entornos)
* 2.1 Entorno de Desarrollo (DEV)
* 2.2 Entorno de Pruebas (QA Controlado)


3. [Requisitos del Entorno y Herramientas](https://www.google.com/search?q=%233-requisitos-del-entorno-y-herramientas)
* 3.1 Requisitos de Software (Stack Tecnológico)
* 3.2 Requisitos de Hardware y Navegadores
* 3.3 Herramientas de Testing


4. [Estrategia de Pruebas Unitarias (Fase DEV)](https://www.google.com/search?q=%234-estrategia-de-pruebas-unitarias-fase-dev)
* 4.1 Cobertura de Código Mínima
* 4.2 Elementos a Evaluar a Nivel de Código


5. [Estrategia de Pruebas Funcionales / Caja Negra (Fase QA)](https://www.google.com/search?q=%235-estrategia-de-pruebas-funcionales--caja-negra-fase-qa)
* 5.1 Técnicas de Diseño de Caja Negra
* 5.2 Escenarios Funcionales por Módulo Evaluado


6. [Métricas de Calidad y Cobertura](https://www.google.com/search?q=%236-m%C3%A9tricas-de-calidad-y-cobertura)
7. [Gestión de Defectos y Criterios de Suspensión](https://www.google.com/search?q=%237-gesti%C3%B3n-de-defectos-y-criterios-de-suspensi%C3%B3n)
8. [Personal y Matriz de Responsabilidades (RACI)](https://www.google.com/search?q=%238-personal-y-matriz-de-responsabilidades-raci)

---

## 1. Introducción

### 1.1 Alcance

Este plan define exclusivamente la estrategia, el diseño y la ejecución de las **Pruebas Unitarias** (Fase DEV) y las **Pruebas Funcionales de Caja Negra** (Fase QA) para el ERP DjangoSIGE. El esfuerzo de validación se concentrará estrictamente en tres módulos clave del negocio:

* **Compras:** Gestión de proveedores, órdenes de compra y recepción de insumos.
* **Ventas:** Gestión de clientes, presupuestos, pedidos de venta y generación de comprobantes en PDF.
* **Estoque (Inventario):** Control de existencias, movimientos de almacén, entradas/salidas y alertas de stock mínimo.

### 1.2 Referencias

* Norma ISO/IEC/IEEE 29119 (Estándar Internacional para Pruebas de Software).
* Documentación oficial de Django 5.2 (Django Test Framework).
* Repositorio fuente del proyecto DjangoSIGE en GitHub.

### 1.3 Glosario

* **PU (Prueba Unitaria):** Validación aislada de funciones, métodos o modelos a nivel de código fuente.
* **Caja Negra:** Estrategia de testing basada en la especificación de requisitos, sin acceso ni conocimiento de la estructura interna del código.
* **Estoque:** Término utilizado en el sistema original para referirse a la gestión de inventario y almacenamiento.

---

## 2. Contexto y Arquitectura de Entornos

Para mitigar riesgos y asegurar la repetibilidad de las pruebas, el equipo operará bajo dos entornos con fronteras técnicas bien definidas:

### 2.1 Entorno de Desarrollo (DEV)

* **Objetivo:** Creación, ejecución y depuración de las Pruebas Unitarias.
* **Dinámica:** Cada desarrollador ejecuta de manera local las pruebas automatizadas sobre sus propios módulos utilizando bases de datos en memoria o instancias locales de desarrollo. El código no puede ser promovido a QA si no cumple con el umbral de cobertura automatizada.

### 2.2 Entorno de Pruebas (QA Controlado)

* **Objetivo:** Ejecución de pruebas funcionales de caja negra sobre el sistema integrado y desplegado.
* **Estructura:** Entorno unificado y exclusivo para todo el equipo de testing, desplegado mediante **Docker Compose**. Los probadores interactúan con el sistema únicamente a través de la interfaz web corporativa, simulando el comportamiento real del usuario final.

---

## 3. Requisitos del Entorno y Herramientas

### 3.1 Requisitos de Software (Stack Tecnológico)

Para que el sistema se ejecute bajo condiciones idénticas de QA, el entorno unificado debe contar con las siguientes versiones de software:

* **Motor de Base de Datos:** PostgreSQL 18.
* **Lenguaje de Programación:** Python 3.12.
* **Framework Web:** Django 5.2.
* **Orquestador de Contenedores:** Docker 25.0+ y Docker Compose v2.0+.

### 3.2 Requisitos de Hardware y Navegadores

* **Navegadores Soportados:** Google Chrome (v120+), Mozilla Firefox (v122+) y Microsoft Edge (v120+).
* **Resolución de Pantalla Óptima:** Mínimo 1366 × 768 píxeles para asegurar la correcta disposición de las tablas financieras y de inventario.

### 3.3 Herramientas de Testing

* **Para Pruebas Unitarias:** Django Test Framework (`django.test.TestCase`), `unittest` de Python y la biblioteca `coverage.py` para auditoría de líneas de código.
* **Para Pruebas Funcionales:** Selenium WebDriver (para la automatización de flujos críticos de caja negra) y Postman/Insomnia (en caso de requerir validaciones directas sobre endpoints expuestos).

---

## 4. Estrategia de Pruebas Unitarias (Fase DEV)

### 4.1 Cobertura de Código Mínima

Se establece de manera obligatoria que los componentes backend de los módulos de Compras, Ventas y Estoque alcancen un **mínimo del 85% de cobertura** de líneas de código (*Code Coverage*).

### 4.2 Elementos a Evaluar a Nivel de Código

* **Modelos (Models):** Restricciones de unicidad, tipos de datos, llaves foráneas cruzadas e integridad referencial al eliminar registros (ej. qué sucede con el stock si se elimina un producto).
* **Lógica de Negocio (Services/Forms):** Funciones de cálculo automático de impuestos por venta, balance de cuentas en compras y la subrutina matemática que deduce existencias del inventario.
* **Simulaciones (Mocks):** Uso de dobles de prueba para aislar las llamadas externas a los servicios de facturación fiscal electrónica (homologaciones SEFAZ), garantizando que las pruebas no fallen por intermitencias de red ajenas al software.

---

## 5. Estrategia de Pruebas Funcionales / Caja Negra (Fase QA)

Las pruebas de caja negra validarán los requisitos operacionales de los tres módulos seleccionados sin inspeccionar el código.

### 5.1 Técnicas de Diseño de Caja Negra

* **Partición de Equivalencia (PE):** División de datos de entrada en rangos válidos e inválidos (ej. ingresar cantidades de stock negativas vs. cantidades permitidas).
* **Análisis de Valores Límite (AVL):** Pruebas rigurosas en las fronteras de los datos (ej. procesar una venta con $0.00$ en el total, o despachar exactamente la última unidad disponible en el inventario).
* **Tablas de Decisión:** Combinación de condiciones de negocio complejas (ej. si el cliente es del estado X, el producto tiene el impuesto Y y la venta es al por mayor $\rightarrow$ aplicar descuento Z).
* **Transición de Estados:** Pruebas secuenciales del flujo lógico del ERP:

```
[ Presupuesto de Venta ] ──> [ Pedido Confirmado ] ──> [ Despacho de Estoque ]

```

### 5.2 Escenarios Funcionales por Módulo Evaluado

#### Módulo de Compras

* Registro y validación de nuevos proveedores con datos fiscales correctos e incorrectos (PE).
* Flujo completo de emisión de una Orden de Compra y su posterior transición al estado "Recibido".
* Verificación de que el costo unitario de los productos comprados actualice correctamente el costo promedio en el sistema.

#### Módulo de Ventas

* Creación de pedidos de venta evaluando el comportamiento del sistema cuando el cliente excede su límite de crédito configurado.
* Validación de la correcta exportación y formato visual de los presupuestos y facturas en formato **PDF**.
* Restricción de acceso a las pantallas de facturación para usuarios que solo poseen rol de visualizadores de catálogos.

#### Módulo de Estoque (Inventario)

* Verificación del decremento automático de existencias físicas tras la confirmación de una venta.
* Prueba de ingreso manual de mercancía por concepto de ajuste de inventario o devoluciones.
* Disparo automático de notificaciones o banderas visuales en la interfaz cuando el nivel de stock de un producto se sitúa por debajo del "Stock Mínimo" estipulado (AVL).

---

## 6. Métricas de Calidad y Cobertura

Para dar por concluido el ciclo de pruebas y certificar la entrega, se recopilarán las siguientes métricas al cierre de las fases:

* **Porcentaje de Cobertura de Código ($CC$):** Medido mediante `coverage.py` durante la fase DEV.

$$CC = \left( \frac{\text{Líneas de código ejecutadas por las PU}}{\text{Total de líneas de código del módulo}} \right) \times 100\% \ge 85\%$$


* **Tasa de Éxito de Pruebas Funcionales ($TEP$):** Cantidad de escenarios funcionales pasados sobre el total diseñado para QA.

$$TEP = \left( \frac{\text{Casos de prueba exitosos}}{\text{Total de casos de prueba ejecutados}} \right) \times 100\%$$


* **Densidad de Defectos ($DD$):** Relación de errores descubiertos en QA en comparación con el alcance de los requisitos.

$$DD = \frac{\text{Cantidad de defectos detectados}}{\text{Total de requisitos funcionales probados}}$$



---

## 7. Gestión de Defectos y Criterios de Suspensión

### 7.1 Criterios de Suspensión de Pruebas en QA

Las actividades del equipo de pruebas funcionales se detendrán inmediatamente si se presenta alguna de las siguientes condiciones bloqueantes:

* El contenedor de la base de datos PostgreSQL 18 no inicializa o rechaza las conexiones de la aplicación Django de forma sistemática.
* La pantalla de inicio de sesión (*Login*) arroja un error general del servidor (*HTTP 500*) que impida el acceso a la plataforma.
* Falta de datos base iniciales cargados en el sistema (ausencia de catálogo de productos e inventario inicial) que imposibilite ejecutar los flujos de compras o ventas.

### 7.2 Criterios de Reanudación

Las pruebas funcionales se reanudarán una vez que el equipo de desarrollo despliegue una corrección estable en el entorno único de QA, verifique la conectividad del stack Docker y el Líder de Pruebas valide la viabilidad de los flujos principales.
