# PLAN DE PRUEBAS INTEGRALES
## DjangoSIGE - Plan de Pruebas Integrales

# 1. Introducción

ESe describe la estrategia de pruebas para el sistema ERP DjangoSIGE-PS, enfocándose en los módulos de Compras, Inventario y Ventas. El objetivo es garantizar la calidad del software mediante la ejecución de pruebas unitarias durante el desarrollo y pruebas funcionales en un entorno controlado de aseguramiento de calidad.

## 1.1 Alcance

Las pruebas contempladas en este plan abarcan los siguientes módulos:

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
| Caso de Prueba | Conjunto de condiciones para validar una funcionalidad |
| Cobertura | Porcentaje de código o funcionalidades evaluadas |
| Defecto | Error identificado durante las pruebas |
| Stock | Cantidad disponible de un producto |

---

# 2. Contexto y Arquitectura de Entornos

## 2.1 Entorno de Desarrollo (DEV)

Entorno utilizado por los desarrolladores para implementar nuevas funcionalidades y ejecutar pruebas unitarias.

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

# 4. Estrategia de Pruebas Unitarias (Fase DEV)

## 4.1 Cobertura de Código Mínima

Se establece una cobertura mínima del **80%** para:

- Modelos.
- Vistas.
- Funciones de negocio.
- Validaciones.

## 4.2 Elementos a Evaluar a Nivel de Código

### Compras

- Creación de compras.
- Validación de cantidades.
- Registro de movimientos de entrada.

### Inventario

- Actualización de stock.
- Consultas de existencias.
- Movimientos de inventario.

### Ventas

- Registro de ventas.
- Descuento de stock.
- Validación de disponibilidad.

## 4.3 Configuración del Framework de Pruebas Unitarias

Framework utilizado:

- unittest
- django.test.TestCase

### Ejecución

```bash
python manage.py test
```

## 4.4 Configuración de la Herramienta de Cobertura

Herramienta utilizada:

**Coverage.py**

### Comandos

```bash
coverage run manage.py test
coverage report
coverage html
```

---

# 5. Estrategia de Pruebas Funcionales / Caja Negra (Fase QA)

## 5.1 Técnicas de Diseño de Caja Negra

Las pruebas se diseñarán utilizando:

- Partición de equivalencia.
- Análisis de valores límite.
- Tablas de decisión.
- Casos de uso del negocio.

## 5.2 Escenarios Funcionales por Módulo Evaluado

### Compras

#### CP-01 Registro correcto de compra

**Resultado esperado:**
La compra se almacena correctamente.

#### CP-02 Compra con cantidad inválida

**Resultado esperado:**
El sistema rechaza la operación.

---

### Inventario

#### CP-03 Actualización automática de stock

**Resultado esperado:**
El stock incrementa al registrar una compra.

#### CP-04 Consulta de existencias

**Resultado esperado:**
La cantidad mostrada coincide con la base de datos.

---

### Ventas

#### CP-05 Venta con stock disponible

**Resultado esperado:**
La venta se registra exitosamente.

#### CP-06 Venta con stock insuficiente

**Resultado esperado:**
La operación es rechazada.

---

### Integración

#### CP-07 Flujo Compra → Inventario

**Resultado esperado:**
Se genera entrada de inventario.

#### CP-08 Flujo Inventario → Venta

**Resultado esperado:**
Se descuenta el stock correspondiente.

#### CP-09 Flujo Completo Compra → Inventario → Venta

**Resultado esperado:**
El stock final coincide con las operaciones realizadas.

---

# 6. Métricas de Calidad y Cobertura

| Métrica | Objetivo |
|----------|----------|
| Cobertura de código | ≥ 80% |
| Casos ejecutados | 100% |
| Casos aprobados | ≥ 95% |
| Defectos críticos | 0 |
| Defectos mayores | ≤ 2 |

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