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



---

# Diagrama Entidad–Relación (ER)

El siguiente diagrama presenta el modelo Entidad–Relación (ER) de la base de datos de **DjangoSIGE**, proporcionando una representación estructurada de las entidades que conforman el sistema y de las relaciones que permiten la integración de sus distintos procesos de negocio. Este modelo refleja la organización lógica de la información dentro del ERP, describiendo cómo se gestionan y vinculan los datos asociados a áreas fundamentales como Compras, Ventas, Estoque, Finanzas, Configuración y Administración del sistema. Asimismo, permite comprender la arquitectura de persistencia de datos, las dependencias existentes entre las distintas entidades y los mecanismos de integridad referencial que garantizan la consistencia y trazabilidad de la información a lo largo de las operaciones realizadas por la plataforma.

<p align="center">
  <img alt="diagramaER" src="https://github.com/user-attachments/assets/ad5de7d9-d97a-4936-b0a2-a2dcfda0d284" />
</p>

<p align="center">
  <em>Figura 1. Diagrama Entidad–Relación (ER) de la base de datos de DjangoSIGE.</em>
</p>


---

# Integrantes del Equipo

| Integrante | Rol |
|---|---|
| Eduardo Sebastian Stephan Portugal Portugal | Líder de Testing |
| Edysson Darwin Quispe Marca | Tester Funcional |
| Juan Victor Salas Aguilar | Tester |
| Jhoel Luis Vera Zapacayo | Tester Automatizado |
| Rodrigo Ferdinand Quispe Huaman | Documentación |
| Victor Narciso Mamani Anahua | Análisis y Reportes |

