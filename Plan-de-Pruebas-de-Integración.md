## DjangoSIGE - Plan de Pruebas de Integración

# 1. Introducción

Se describe la estrategia de pruebas para el sistema ERP DjangoSIGE-PS de los módulos de Compras, Inventario y Ventas. El objetivo es garantizar la calidad del software mediante la ejecución de pruebas unitarias durante el desarrollo y pruebas funcionales en un entorno controlado de aseguramiento de calidad.

## 1.1 Alcance

### Módulo Compras
- Registro de órdenes de compra.
- Recepción de productos.
- Actualización de existencias.

### Módulo Inventario
- Consulta de stock.
- Movimientos de entrada y salida.
- Actualización automática de existencias.

### Módulo Ventas
- Registro de ventas.
- Validación de disponibilidad de productos.
- Descuento automático de stock.

## 1.2 Referencias

- ISO/IEC/IEEE 29119
- IEEE 829 Standard for Software Test Documentation.
- ISTQB Foundation Level Syllabus.
- Documentación de DjangoSIGE.
- Repositorio GitHub DjangoSIGE-PS.

## 1.3 Glosario

| Término | Definición |
|----------|------------|
| DEV | Entorno de Desarrollo |
| QA | Quality Assurance |
| Integration Testing | Tipo de prueba enfocada en verificar el correcto ensamblaje y comunicación entre múltiples componentes o módulos de software |
| Caso de Prueba | Conjunto de condiciones para validar una funcionalidad |
| Cobertura | Porcentaje de código o funcionalidades evaluadas |
| Defecto | Error identificado durante las pruebas |
| Stock | Cantidad disponible de un producto |

---

# 2. Contexto y Arquitectura de Entornos

## 2.1 Entorno de Desarrollo (DEV)

Entornos para implementar nuevas funcionalidades y ejecutar pruebas unitarias.

### Características

- Python 3.x
- Django Framework
- PostgreSQL
- Git y GitHub
- Ejecución local

### Objetivo

Detectar defectos en componentes individuales antes de la integración.

## 2.2 Entorno de Pruebas (QA Controlado)

Entorno destinado a la ejecución de pruebas funcionales e integración.

### Características

- Base de datos independiente.
- Datos de prueba controlados.
- Configuración similar a producción.
- Acceso restringido para evaluadores.

### Objetivo

Validar el comportamiento del sistema desde la perspectiva del usuario final.

---

# 3. Requisitos del Entorno y Herramientas

## 3.1 Requisitos de Software (Stack Tecnológico)

| Componente | Tecnología |
|------------|------------|
| Backend | Django |
| Lenguaje | Python |
| Base de Datos | PostgreSQL |
| Control de Versiones | Git |
| Sistema Operativo | Windows / Linux |

## 3.2 Requisitos de Hardware y Navegadores

### Hardware

- Procesador Intel Core i5 o superior.
- 8 GB RAM mínimo.
- 20 GB de espacio disponible.

### Navegadores

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.

## 3.3 Herramientas de Testing

| Herramienta | Uso |
|------------|-----|
| unittest | Pruebas unitarias |
| Django Test Framework | Validación de modelos y vistas |
| Coverage.py | Medición de cobertura |
| PostgreSQL | Base de datos de pruebas |
| GitHub | Gestión de incidencias |

---

# 4. Estrategia de Pruebas Integrales (Fase DEV y QA)

## 4.1 Objetivo de las Pruebas Integrales

Verificar que los módulos de **Compras**, **Inventario** y **Ventas** interactúan correctamente entre sí, garantizando:

- Integridad de los datos.
- Consistencia del stock.
- Correcta propagación de cambios entre módulos.
- Trazabilidad de movimientos de inventario.
- Cumplimiento de los procesos de negocio del ERP.

## 4.2 Flujos de Negocio Evaluados

### Flujo 1: Compra → Inventario

```text
Proveedor
   ↓
Compra
   ↓
Inventario
```

**Validaciones:**

- Registro correcto de la compra.
- Actualización automática del stock.
- Registro del movimiento de entrada.
- Persistencia correcta de los datos.

---

### Flujo 2: Inventario → Venta

```text
Inventario
    ↓
Venta
```

**Validaciones:**

- Consulta correcta del stock disponible.
- Descuento automático de existencias.
- Registro del movimiento de salida.
- Actualización inmediata del inventario.

---

### Flujo 3: Compra → Inventario → Venta

```text
Compra
   ↓
Inventario
   ↓
Venta
```

**Validaciones:**

- Disponibilidad inmediata del producto comprado.
- Actualización correcta del stock.
- Consistencia del inventario después de la venta.
- Integridad de las transacciones realizadas.

## 4.3 Integraciones a Evaluar

| ID | Integración |
|----|-------------|
| INT-01 | Compras ↔ Inventario |
| INT-02 | Inventario ↔ Ventas |
| INT-03 | Compras ↔ Inventario ↔ Ventas |

## 4.4 Cobertura de Integración

Se considerará aceptable cuando:

- El 100% de las interfaces entre módulos hayan sido evaluadas.
- El 100% de los flujos críticos hayan sido ejecutados.
- No existan errores críticos de integración.
- La consistencia de inventario sea correcta en todos los escenarios evaluados.

---

# 5. Estrategia de Pruebas Integrales / Caja Negra (Fase QA)

## 5.1 Técnicas Utilizadas

### Casos de Uso

Validación de los procesos reales del negocio utilizando el sistema ERP.

### Flujo End-to-End

Ejecución completa de operaciones desde el registro de compras hasta la venta final.

### Pruebas Basadas en Riesgo

Priorización de escenarios que afectan directamente al control de inventario y a la continuidad del negocio.

### Partición de Equivalencia

Validación de entradas válidas e inválidas en los procesos de compra y venta.

### Análisis de Valores Límite

Pruebas sobre cantidades mínimas, máximas y valores cercanos a los límites permitidos.

---

## 5.2 Escenarios Integrales Evaluados

### PI-01 Compra actualiza Inventario

**Módulos involucrados**

- Compras
- Inventario

**Precondiciones**

- Producto registrado.
- Proveedor registrado.
- Stock inicial conocido.

**Pasos**

1. Registrar una compra de 20 unidades.
2. Confirmar la compra.
3. Consultar el inventario.

**Resultado esperado**

- La compra se registra correctamente.
- Se genera un movimiento de entrada.
- El stock incrementa en 20 unidades.

---

### PI-02 Venta descuenta Inventario

**Módulos involucrados**

- Ventas
- Inventario

**Precondiciones**

- Producto con stock suficiente.

**Pasos**

1. Registrar una venta de 10 unidades.
2. Confirmar la operación.
3. Consultar el inventario.

**Resultado esperado**

- La venta se registra correctamente.
- Se genera un movimiento de salida.
- El stock disminuye en 10 unidades.

---

### PI-03 Venta con Stock Insuficiente

**Módulos involucrados**

- Ventas
- Inventario

**Precondiciones**

- Stock disponible menor a la cantidad solicitada.

**Pasos**

1. Intentar vender una cantidad superior al stock disponible.

**Resultado esperado**

- La operación es rechazada.
- Se muestra un mensaje de error.
- El inventario permanece sin cambios.

---

### PI-04 Flujo Completo Compra → Venta

**Módulos involucrados**

- Compras
- Inventario
- Ventas

**Precondiciones**

- Producto con stock inicial de 0 unidades.

**Pasos**

1. Registrar compra de 100 unidades.
2. Verificar actualización del inventario.
3. Registrar venta de 30 unidades.
4. Consultar stock final.

**Resultado esperado**

- Entrada registrada correctamente.
- Salida registrada correctamente.
- Stock final igual a 70 unidades.

---

### PI-05 Múltiples Compras y Ventas

**Módulos involucrados**

- Compras
- Inventario
- Ventas

**Pasos**

1. Comprar 50 unidades.
2. Comprar 30 unidades.
3. Vender 20 unidades.
4. Vender 10 unidades.
5. Consultar inventario.

**Resultado esperado**

- Todos los movimientos son registrados.
- El stock final coincide con los movimientos realizados.

**Fórmula de validación**

```text
Stock Final = Stock Inicial + Entradas - Salidas
```

---

### PI-06 Consistencia de Movimientos

**Módulos involucrados**

- Compras
- Inventario
- Ventas

**Pasos**

1. Registrar varias compras.
2. Registrar varias ventas.
3. Consultar historial de movimientos.

**Resultado esperado**

- Cada compra genera una entrada.
- Cada venta genera una salida.
- No existen movimientos duplicados.
- El saldo coincide con el stock actual.

---

### PI-07 Recuperación ante Error

**Módulos involucrados**

- Compras
- Inventario

**Escenario**

Interrupción del proceso durante el registro de una compra.

**Pasos**

1. Iniciar una compra.
2. Simular fallo antes de finalizar la transacción.
3. Consultar la base de datos.

**Resultado esperado**

- No existen registros incompletos.
- La transacción es revertida.
- El inventario permanece consistente.

---

# 6. Métricas de Calidad y Cobertura

| Métrica | Objetivo |
|----------|----------|
| Flujos integrales ejecutados | 100% |
| Integraciones cubiertas | 100% |
| Casos ejecutados | 100% |
| Casos aprobados | ≥ 95% |
| Defectos críticos abiertos | 0 |
| Consistencia de inventario | 100% |
| Tasa de éxito de integración | ≥ 95% |

---

# 7. Gestión de Defectos y Criterios de Suspensión

## 7.1 Criterios de Suspensión de Pruebas en QA

Las pruebas serán suspendidas cuando:

- El sistema no permita registrar compras.
- El sistema no permita registrar ventas.
- Existan errores críticos en la base de datos.
- Se detecte pérdida de información.
- El entorno QA no esté disponible.

## 7.2 Criterios de Reanudación

Las pruebas se reanudarán cuando:

- Los defectos críticos hayan sido corregidos.
- La base de datos sea restaurada.
- El entorno QA esté operativo.
- Se valide nuevamente la estabilidad del sistema.

---

# 8. Registro de Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|----------|-------------|----------|------------|
| Actualización incorrecta de stock | Media | Alta | Validar movimientos |
| Duplicidad de compras | Baja | Alta | Restricciones de negocio |
| Ventas sin stock | Media | Alta | Validaciones automáticas |
| Pérdida de datos | Baja | Muy Alta | Copias de seguridad |
| Errores de integración | Media | Alta | Pruebas continuas |
| Inconsistencia de inventario | Media | Alta | Auditoría de movimientos |

---

# Aprobación del Plan

Este plan será considerado aprobado cuando:

- Todos los escenarios definidos hayan sido ejecutados.
- Los criterios de calidad establecidos hayan sido cumplidos.
- No existan defectos críticos pendientes de resolución.
- El porcentaje mínimo de aprobación sea igual o superior al 95%.