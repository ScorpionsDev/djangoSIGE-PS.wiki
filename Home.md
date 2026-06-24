# Home - Wiki del Proyecto de Pruebas de Software

Bienvenido a la Wiki oficial del proyecto.  
Este espacio contiene toda la documentación relacionada con el proceso de análisis, planificación, ejecución y evaluación de pruebas realizadas sobre un proyecto obtenido desde GitHub.

---

# Proyecto de Testing y Validación de Software: DjangoSIGE

El proyecto consiste en realizar pruebas funcionales, técnicas y de calidad sobre **DjangoSIGE**, un Sistema Integrado de Gestión Empresarial (ERP) de código abierto desarrollado en Python 3 y basado en el framework Django. Evaluamos su comportamiento bajo diferentes escenarios de estrés, compatibilidad y flujos lógicos, verificando el correcto funcionamiento de todos sus componentes corporativos.

El objetivo principal es aplicar conceptos avanzados de pruebas de software en un entorno empresarial práctico, utilizando herramientas y metodologías reales de análisis, validación de workflows tributarios, automatización y generación de reportes.

---
# Enlaces del Proyecto

| Recurso | Enlace Directo | Descripción |
|---|---|---|
| **Código Fuente** | [Ver Repositorio en GitHub](https://github.com/thiagopena/djangoSIGE) | Repositorio original del sistema ERP bajo análisis. |
| **Documentación Base** | [README del Proyecto](https://github.com/thiagopena/djangoSIGE/blob/master/README.md) | Manual oficial de instalación, dependencias y configuración del sistema. |
| **Gestión del Proyecto** | [Scrum Board del Equipo](https://github.com/orgs/ScorpionsDev/projects/7) | Tablero de control (GitHub Projects / Jira / Trello) para la asignación de tareas de testing. |

---

# Herramientas y Tecnologías Bajo Análisis

| Área | Herramientas / Tecnologías del Proyecto |
|---|---|
| **Control de Versiones** | Git & GitHub |
| **Gestión de pruebas** | PyUnit / Django TestCase |
| **Documentación** | Markdown |
| **Lenguaje Base** | Python 3.12 (gestionado con `uv` o `pip`) |
| **Framework Web** | Django 5.2.x (LTS) |
| **Base de Datos** | PostgreSQL 18 (Despliegue vía Docker) |
| **Infraestructura / DevOps** | Docker & Docker Compose (Gunicorn + Nginx) |


# Arquitectura del Sistema
El siguiente diagrama ilustra la arquitectura de despliegue de DjangoSIGE, destacando la interacción entre el cliente, el servidor web (Nginx), el servidor de aplicaciones (Gunicorn) y los servicios de persistencia.
<p align="center">
  <img width="698" height="844" alt="diagrama_arqui" src="https://github.com/user-attachments/assets/8f233cd6-24bf-48ce-9a1d-e0de5b0f5f33" />
</p>

<p align="center">
  <em>Figura 1. Diagrama de Arquitectura del proyecto DjangoSIGE.</em>
</p>

* **Frontend/Nginx:** Proxy inverso que sirve contenido estático y gestiona las peticiones.
* **Backend/Django:** Lógica de negocio y procesamiento de peticiones.
* **Persistencia:** Base de datos PostgreSQL gestionada vía Docker.
---

# Diagrama Entidad–Relación (ER)

El siguiente diagrama presenta el modelo Entidad–Relación (ER) de la base de datos de **DjangoSIGE**, proporcionando una representación estructurada de las entidades que conforman el sistema y de las relaciones que permiten la integración de sus distintos procesos de negocio. Este modelo refleja la organización lógica de la información dentro del ERP, describiendo cómo se gestionan y vinculan los datos asociados a áreas fundamentales como Compras, Ventas, Estoque, Finanzas, Configuración y Administración del sistema. Asimismo, permite comprender la arquitectura de persistencia de datos, las dependencias existentes entre las distintas entidades y los mecanismos de integridad referencial que garantizan la consistencia y trazabilidad de la información a lo largo de las operaciones realizadas por la plataforma.

<p align="center">
  <img alt="diagramaER" src="https://github.com/user-attachments/assets/ad5de7d9-d97a-4936-b0a2-a2dcfda0d284" />
</p>

<p align="center">
  <em>Figura 2. Diagrama Entidad–Relación (ER) de la base de datos de DjangoSIGE.</em>
</p>


---
# Alcance: Módulos bajo Pruebas
Para garantizar la integridad del sistema, los siguientes módulos son objeto de evaluación:

### 1. Módulo de Compras (`apps/compras`)
* **Presupuestos de Compra (`OrcamentoCompra`):** Creación y flujo de aprobación de cotizaciones con proveedores.
* **Órdenes de Pedido (`PedidoCompra`):** Transición de presupuestos a órdenes firmes de adquisición de insumos/productos.

### 2. Módulo de Ventas (`apps/vendas`)
* **Presupuestos de Venta (`OrcamentoVenda`):** Cotizaciones detalladas orientadas a clientes potenciales.
* **Pedidos de Venta (`PedidoVenda`):** Validación de flujos de salida comercial, asignación de condiciones de pago y cálculo de totales de facturación.
* **Condiciones de Pago:** Gestión de plazos y cuotas de financiamiento comercial.

### 3. Módulo de Inventario (`apps/estoque`)
* **Movimientos de Stock (`MovimentoEstoque`):** Registro técnico de Entradas (vía compras), Salidas (vía ventas) y Transferencias entre múltiples almacenes/locales físicos.
* **Consultas y Alertas:** Control de saldos actuales por producto y validación de existencias mínimas.

---
<details>
  <summary><b>🛠️ Hacer clic aquí para ver los endpoints técnicos de integración</b></summary>

Los siguientes endpoints lógicos mapeados en `urls.py` devuelven respuestas de datos (JSON/AJAX) o gestionan operaciones de persistencia asíncronas, siendo prioritarios para las pruebas de integración automática:

### 1. Endpoints de Búsqueda Dinámica y AJAX (`/cadastro/`)
* `POST /cadastro/infoconvenioajax/` -> Recupera información y metadatos específicos de convenios fiscales para formularios dinámicos.
* `GET /cadastro/procurarprodutoajax/` -> Endpoint crítico de autocompletado para buscar productos en tiempo real desde los módulos de compras/ventas.

### 2. Endpoints de Transacciones y Cálculo de Impuestos (`/vendas/` y `/compras/`)
* `POST /vendas/editarpedidovenda/<id>/` -> Endpoint transaccional completo que procesa el envío de formularios y recalcula montos totales.
* `POST /compras/editarpedidocompra/<id>/` -> Actualización e inserción de ítems dentro de una orden de reabastecimiento de inventario.

### 3. Procesamiento Fiscal Asíncrono (`/fiscal/`)
* `POST /fiscal/gerarnfce/<id_venda>/` -> Procesa la lógica de negocio subyacente para construir la estructura del documento XML fiscal de la venta.
* `POST /fiscal/importarnotafiscal/` -> Endpoint de carga de archivos (Multipart/Form-Data) para parsear documentos tributarios XML externos.

### 4. Flujo Financiero y Cuentas (`/financeiro/`)
* `GET /financeiro/fluxodecaixa/` -> Consume rangos de fechas mediante parámetros query (`?data_inicio`, `?data_fim`) para validar respuestas lógicas consolidadas.

</details>

# Integrantes del Equipo

| Integrante | Rol |
|---|---|
| Eduardo Sebastian Stephan Portugal Portugal | Líder de Testing |
| Edysson Darwin Quispe Marca | Tester Funcional |
| Juan Victor Salas Aguilar | Tester |
| Jhoel Luis Vera Zapacayo | Tester Automatizado |
| Rodrigo Ferdinand Quispe Huaman | Documentación |
| Victor Narciso Mamani Anahua | Análisis y Reportes |

