# Home - Wiki del Proyecto de Pruebas de Software

Bienvenido a la Wiki oficial del proyecto.  
Este espacio contiene toda la documentación relacionada con el proceso de análisis, planificación, ejecución y evaluación de pruebas realizadas sobre un proyecto obtenido desde GitHub.

---

# Proyecto de Testing y Validación de Software: DjangoSIGE

El proyecto consiste en realizar pruebas funcionales, técnicas y de calidad sobre **DjangoSIGE**, un Sistema Integrado de Gestión Empresarial (ERP) de código abierto desarrollado en Python 3 y basado en el framework Django. Evaluamos su comportamiento bajo diferentes escenarios de estrés, compatibilidad y flujos lógicos, verificando el correcto funcionamiento de todos sus componentes corporativos.

El objetivo principal es aplicar conceptos avanzados de pruebas de software en un entorno empresarial práctico, utilizando herramientas y metodologías reales de análisis, validación de workflows tributarios, automatización y generación de reportes.

---
# 🔗 Enlaces del Proyecto

| Recurso | Enlace Directo | Descripción |
|---|---|---|
| **Código Fuente** | [Ver Repositorio en GitHub](https://github.com/thiagopena/djangoSIGE) | Repositorio original del sistema ERP bajo análisis. |
| **Documentación Base** | [README del Proyecto](https://github.com/thiagopena/djangoSIGE/blob/master/README.md) | Manual oficial de instalación, dependencias y configuración del sistema. |
| **Pruebas Unitarias** | [Directorio de Tests en GitHub](https://github.com/thiagopena/djangoSIGE/tree/master/djangosige/tests) | Suite de pruebas unitarias y de integración nativas del proyecto (`tests/`). |
| **Gestión del Proyecto** | [Scrum Board del Equipo](URL_DE_TU_SCRUM_BOARD_AQUI) | Tablero de control (GitHub Projects / Jira / Trello) para la asignación de tareas de testing. |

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
| **Generación de Reportes**| WeasyPrint (HTML a PDF) |
| **Infraestructura / DevOps** | Docker & Docker Compose (Gunicorn + Nginx) |
| **Módulos Fiscales** | PySIGNFe (Generación de NF-e/NFC-e y comunicación SEFAZ) |

---

# Alcance de la Suite de Pruebas (Módulos del Sistema)

El proceso de testing se estructurará evaluando las siguientes implementaciones core del sistema DjangoSIGE:

* **Módulo de Registros Base (`cadastro`)**: Validación de formularios independientes, restricciones de unicidad y generación automática de datos realistas (CPF/CNPJ utilizando librerías Faker) para Clientes, Proveedores, Empresas, Transportistas y Productos.
* **Módulo de Autenticación y Seguridad (`login`)**: Gestión de perfiles 1:1 por usuario y matriz de control de accesos/permisos basados en roles dentro de la plataforma empresarial.
* **Módulos Operacionales de Vendas y Compras**: Ciclos de vida completos de presupuestos y pedidos, flujos lógicos de conversión y verificación del renderizado dinámico de PDFs.
* **Módulo Financiero y Control de Stock (`estoque`)**: Comportamiento de transacciones concurrentes en el Plan de Cuentas, Flujos de Caja, lanzamientos contables y consistencia del inventario ante movimientos físicos.
* **Módulo Fiscal y de Integración**: Pruebas de integración simuladas para la validación de estructuras XML de facturación electrónica, descarga, consulta y flujos lógicos de comunicación externa con la pasarela SEFAZ.

---

# 👥 Integrantes del Equipo

| Integrante | Rol |
|---|---|
| Eduardo Sebastian Stephan Portugal Portugal | Líder de Testing |
| Edysson Darwin Quispe Marca | Tester Funcional |
| Juan Victor Salas Aguilar | Tester |
| Jhoel Luis | Tester Automatizado |
| Rodrigo Ferdinand Quispe Huaman | Documentación |
| Victor Narciso Mamani Anahua | Análisis y Reportes |

---

# 🎯 Objetivo General

Aplicar metodologías estructuradas de aseguramiento de la calidad y técnicas avanzadas de pruebas de software sobre el proyecto real **DjangoSIGE** obtenido desde GitHub, con el fin de evaluar críticamente su mantenibilidad, identificar vulnerabilidades o defectos de lógica comercial, y validar el correcto funcionamiento integral de su flujo ERP.