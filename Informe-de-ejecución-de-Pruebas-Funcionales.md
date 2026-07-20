# Informe de Ejecución de Pruebas Funcionales - DjangoSIGE

**Universidad Nacional de San Agustín de Arequipa** **Facultad de Ingeniería de Producción y Servicios** **Escuela Profesional de Ingeniería de Sistemas** **Asignatura:** Pruebas de Software  
**Docente:** Ing. Robert Edison Arisaca Mamani  
**Proyecto:** Informe de Ejecución de Casos de Pruebas Funcionales - Módulo Estoque  
**Sistema Evaluado:** DjangoSIGE ERP  
 

---

### Historial de versiones

| Versión | Autor(es) | Descripción | Fecha |
| :---: | :--- | :--- | :---: |
| 1.0 | Equipos QA | Versión inicial del documento | 10/06/2025 |  

---

## Índice
1. Introducción
   1.1. Propósito
   1.2. Alcance
   1.3. Referencias
2. Entorno de pruebas
   2.1. Configuración
   2.2. Limitaciones
3. Resultados de ejecución
   3.1. Módulo Compras
   3.2. Módulo Ventas
   3.3. Módulo Estoque
        3.3.1. Gestión de Movimientos de Estoque (RF-EST-01)
        3.3.2. Gestión de Locales y Consulta de Estoque (RF-EST-02)
4. Cobertura
5. Conclusiones

---

## 1. Introducción

### 1.1. Propósito
El presente informe tiene como objetivo documentar la ejecución de pruebas funcionales realizadas sobre el sistema DjangoSIGE. A través de este informe se registran los resultados obtenidos, los defectos identificados y el nivel de cumplimiento de los requisitos evaluados en los módulos seleccionados, con la finalidad de proporcionar evidencia sobre la calidad y funcionamiento del sistema.

### 1.2. Alcance
El de pruebas abarca los módulos de Compras, Ventas e Inventario del sistema DjangoSIGE, un sistema ERP de código abierto desarrollado con Django y orientado a la gestión empresarial. Las pruebas realizadas incluyen la validación de funcionalidades relacionadas con el registro y gestión de productos, control de existencias, generación de pedidos de compra y venta, actualización de inventario, navegación entre módulos y validación de entradas de datos. Asimismo, se consideran pruebas manuales orientadas a verificar el correcto funcionamiento de los principales procesos de negocio disponibles en los módulos evaluados.

### 1.3. Referencias
* ISO/IEC/IEEE 29119: Estándar internacional para pruebas de software.
* Documentación oficial de DjangoSIGE.
* Repositorio oficial de djangoSIGE: `https://github.com/thiagopena/djangoSIGE.git`

---

## 2. Entorno de pruebas

Con el propósito de garantizar la calidad y el correcto funcionamiento del sistema DjangoSIGE, se implementó un entorno de pruebas controlado ejecutado de manera local. Este entorno permitió evaluar de forma segura y eficiente las funcionalidades correspondientes a los módulos de Compras, Ventas e Inventario, simulando escenarios de uso reales sin comprometer la integridad de los datos ni afectar operaciones productivas. Asimismo, proporcionó las condiciones necesarias para identificar defectos, verificar el cumplimiento de los requisitos funcionales y validar el comportamiento esperado del sistema antes de su posible implementación en un entorno operativo real.

### 2.1. Configuración
* **Configuración del Entorno:** Las pruebas se realizaron sobre una instalación local de DjangoSIGE ejecutada en localhost. El proyecto fue clonado desde su repositorio oficial y desplegado mediante Docker, lo que permitió contar con un entorno controlado, aislado y reproducible para la ejecución de las pruebas. Esta configuración facilitó la gestión de dependencias, la ejecución repetitiva de los casos de prueba y la validación de los módulos de Compras, Ventas e Inventario en condiciones similares a un entorno real, sin depender de servicios externos ni afectar información productiva.
* **Navegadores Utilizados:** Para verificar la compatibilidad y el comportamiento de la aplicación web, se utilizaron los siguientes navegadores:
  * Google Chrome: navegador principal utilizado durante la ejecución de pruebas por su amplio uso y compatibilidad con aplicaciones web modernas.
  * Mozilla Firefox: empleado para validar la compatibilidad multiplataforma y detectar posibles diferencias de comportamiento en la interfaz.
  * Opera: utilizado para verificar la correcta visualización y funcionamiento de las funcionalidades principales en otro navegador basado en Chromium.
* **Sistemas Operativos Utilizados:** Las pruebas se ejecutaron en dos versiones comunes de sistemas operativos Windows, para garantizar una cobertura adecuada:
  * Windows 11 Pro: sistema operativo principal utilizado para la instalación, configuración y ejecución de las pruebas funcionales, debido a su amplia adopción en entornos académicos y empresariales, así como su compatibilidad con las herramientas empleadas durante el proceso de pruebas.
* **Herramientas de registro de pruebas manuales:**
  * Sistema DjangoSIGE.
  * Hojas de cálculo de Google.

### 2.2. Limitaciones
* Las pruebas se limitaron únicamente a los módulos de Compras, Ventas e Inventario.
* No se evaluaron los módulos Financiero, Fiscal ni funcionalidades relacionadas con la emisión de documentos electrónicos ante organismos gubernamentales.
* No se realizaron pruebas sobre la infraestructura de despliegue ni sobre configuraciones avanzadas de servidores.
* Las correcciones de defectos identificados no forman parte del alcance del equipo de pruebas.
* El acceso a servicios externos y configuraciones tributarias específicas de Brasil no fue considerado dentro del alcance de la evaluación.

---

## Estrategia de Métodos de Prueba Aplicados

Durante la ejecución de las pruebas funcionales del sistema DjangoSIGE se aplicaron diferentes técnicas de diseño de pruebas de caja negra con el objetivo de verificar el cumplimiento de las reglas de negocio asociadas a los módulos de Compras, Ventas e Inventario. Estas técnicas permitieron validar tanto el comportamiento esperado del sistema como su respuesta ante condiciones inválidas o excepcionales.

* **Partición de Equivalencia:** Se clasificaron los datos de entrada en categorías válidas e inválidas para reducir la cantidad de casos de prueba sin afectar la cobertura funcional. Esta técnica fue aplicada principalmente en formularios de registro y gestión de compras, ventas y productos, verificando el comportamiento del sistema ante datos completos, incompletos o incorrectos.
* **Análisis de Valores Límite:** Se evaluaron valores cercanos a los límites permitidos por el sistema, tales como cantidades mínimas y máximas de productos, fechas de vencimiento, campos obligatorios y valores monetarios. El objetivo fue comprobar que el sistema gestione correctamente las condiciones extremas y evite errores en el procesamiento de información.
* **Tablas de Decisión:** Se utilizaron tablas de decisión para validar reglas de negocio donde intervienen múltiples condiciones. Esta técnica permitió verificar distintos escenarios relacionados con la gestión de compras y ventas, asegurando que el sistema genere la respuesta adecuada según la combinación de datos ingresados y el estado de las operaciones.
* **Transición de Estados:** Se aplicó la técnica de transición de estados para validar el ciclo de vida de documentos y procesos dentro del sistema. Se verificaron cambios de estado en presupuestos y pedidos de compra, asegurando que las transiciones ocurran únicamente cuando se cumplen las condiciones establecidas por las reglas de negocio.
* **Pruebas de Casos de Uso:** Se ejecutaron los principales flujos funcionales de los módulos evaluados, incluyendo la creación de presupuestos de compra, generación de pedidos de compra, gestión de inventario y registro de operaciones comerciales. Estas pruebas permitieron comprobar que los procesos se ejecutan correctamente desde la perspectiva del usuario final.
* **Validación de Entradas:** Se ingresaron datos inválidos, incompletos o fuera de los formatos permitidos para verificar que el sistema detecte los errores y muestre mensajes adecuados al usuario, evitando el registro de información inconsistente en la aplicación.

---

## 3. Resultados de ejecución

### 3.1. Módulo Compras

#### 3.1.1. Gestión de presupuestos de compra (RF-COM-01)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-001** | Verificar creación de presupuesto con datos válidos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto creado y listado correctamente.
* **Resultado obtenido:** Presupuesto creado y listado correctamente.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/0340d2d4-4d3f-4dec-b071-60492a0a75b4" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/ea161788-0afe-45ea-aa0f-6f48d9bdec3d" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/5b512ea7-e8a4-4cef-bd3e-5f708471b1c0" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/5597aafc-ffb7-4402-87e9-bf2b6a0c3ca9" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/69de6669-c929-4001-9356-a429b875b359" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que la creación del presupuesto es exitosa y queda registrada en el sistema, a la espera de ser utilizada.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-002** | Verificar que el campo proveedor no admita valores vacíos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Error: campo de proveedor obligatorio.
* **Resultado obtenido:** Error: campo de proveedor obligatorio.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/4134f37d-110b-4c96-8cca-7d13c2837bff" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/2579a458-9d1f-4d79-bf28-a48abcff5cd2" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/86bcd175-2d46-4229-8f5a-32ac2824c177" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/141eb10a-156b-40a5-aa81-af2634fe29be" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que la creación del presupuesto es rechazada porque el proveedor es obligatorio y el sistema informa que debe seleccionarse un proveedor de la lista.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-003** | Verificar que se requiera al menos un ítem de compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Error: formulario inválido sin ítems.
* **Resultado obtenido:** El sistema resalta en rojo la sección de productos.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/9a85c0b9-3fbb-419c-b5db-5cc57aeccb77" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/a6a4e5fb-3633-4368-a561-0d2e01aa0f47" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/aad89721-4c91-443b-b157-a3a0c69c5c34" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/9e8c5a4b-5959-47c5-bc40-36cc6eb9ade7" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/0adbd4b4-a1a5-44aa-a051-cf9799a59862" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que el sistema no permite la creación del presupuesto de compra porque no se ha añadido ningún producto y resalta la tabla correspondiente indicando que falta agregar al menos un ítem de compra.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-004** | Verificar que se pueda editar un presupuesto existente. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto editado y cambios persistentes.
* **Resultado obtenido:** Presupuesto de compra 1 editado con éxito.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/a2e2777c-b604-4a9f-b14e-aef1f4b0ed63" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/82332e1a-3c8e-421e-92a5-7fec5f69ac80" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/7de3dc31-fc5d-434f-bd86-e126f8f09b56" alt="Captura">
</p>
</p>

**Descripción:** Se muestra cómo se modifica la información de un presupuesto existente y cómo el sistema registra correctamente los cambios realizados.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-005** | Verificar que la opción copiar genere un duplicado editable del presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto copiado genera duplicado editable.
* **Resultado obtenido:** Al copiar, se crea un nuevo presupuesto con el siguiente ID disponible y es editable.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/b6a606ff-fd31-45ab-9327-98fade24c434" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/c0be0bb2-0999-410a-85ea-f11edc4cf294" alt="Captura">
</p>
</p>

**Descripción:** El sistema no muestra un mensaje de confirmación, pero se observa que la copia se realiza correctamente y se genera un nuevo presupuesto duplicado que puede ser editado.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-006** | Verificar cancelación de presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Estado cambia a Cancelado.
* **Resultado obtenido:** Estado cambia a Cancelado.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/335a6f23-5849-4f6e-9403-5e3a49ce25fd" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/bffd5207-2217-4416-99e1-2043aa14dab7" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que al cancelar el presupuesto, el estado cambia a "Cancelado" y las opciones para generar pedido o cancelar desaparecen, indicando que ya no puede ser modificado ni utilizado para generar pedidos.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-007** | Verificar que presupuesto vencido aparezca en lista "Vencidos". | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto aparece en lista Vencidos.
* **Resultado obtenido:** Presupuesto aparece en lista Vencidos.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/f72eec4c-c34a-42d7-93b4-c2b389699455" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/8800519e-4e06-4946-953b-201fa666e5b8" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que el presupuesto cuya fecha de vencimiento ya expiró aparece correctamente dentro de la lista de presupuestos vencidos del sistema.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-008** | Verificar que presupuesto con vencimiento hoy aparezca en lista "Vence Hoy". | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto aparece en lista de Vence Hoy.
* **Resultado obtenido:** Presupuesto aparece en lista de Vence Hoy.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/2ec16895-e7ce-41cd-a55c-2cb06e0e30ec" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/f11bdff4-6132-4c56-a761-41087f0c7404" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/884faa17-c70d-489c-9164-32e6fc346c9f" alt="Captura">
</p>
</p>

**Descripción:** Se evidencia que el sistema cuenta con una sección para los presupuestos que vencen en la fecha actual y que el presupuesto evaluado aparece correctamente en dicha lista.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM01-CP-009** | Verificar eliminación de presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto eliminado desaparece de la lista.
* **Resultado obtenido:** Presupuesto eliminado desaparece de la lista.

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/28201983-faf7-4d92-be56-7c3061775a97" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/3efd5207-19e5-44be-9ceb-a8ca95652866" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/6bb9e79e-5a19-4673-bcbc-84e33b20a0ca" alt="Captura">
</p>
</p>

**Descripción:** Se evidencia que el presupuesto fue eliminado correctamente y que deja de mostrarse en el listado de presupuestos disponibles del sistema.

---

### Casos Cubiertos – Gestión de presupuestos de compra (RF-COM-01)

| Total de casos | Ejecutados | Exitosos | No exitosos |
| :---: | :---: | :---: | :---: |
| 9 | 9 | 9 | 0 |

---

#### 3.1.2. Conversión de Presupuesto a Pedido (RF-COM-02)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CP-001** | Verificar que al generar pedido desde presupuesto se cree con la referencia correcta. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Pedido generado con referencia al ID del presupuesto origen”
* **Resultado obtenido:** “Pedido generado con referencia al ID del presupuesto origen”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/b0645c30-63fa-44f7-96ed-32074be73bc5" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/81e5a411-66c9-473e-af77-9622b4e4c658" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que al momento de darle al botón de generar pedido en el presupuesto de compra el pedido generado contiene la referencia correcta al ID del presupuesto origen.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CP-002** | Verificar que el formulario de pedido se precargue con los datos del presupuesto. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Formulario precargado con proveedor, ítems y valor del presupuesto origen”
* **Resultado obtenido:** “Pedido generado con referencia al ID del presupuesto origen”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/c1be3152-ed8a-4f89-a929-1265bff37ab5" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/de4062c8-0f10-405b-9737-ec0817a1ce69" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/3bccb3e5-6099-4850-b74d-8a05c94cfc30" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/2e50f586-1089-4438-9d7d-9b067c8507b8" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/18001054-5b0f-4dfd-bbb2-b26c055728fe" alt="Captura">
</p>
</p>

**Descripción:** Se evidencia que todos los datos del presupuesto original aparecen precargados en el formulario del pedido generado.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CP-003** | Verificar que el objeto creado sea un Pedido de Compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Objeto creado es instancia de PedidoCompra”
* **Resultado obtenido:** “Objeto creado es instancia de PedidoCompra”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/cd591bf1-351a-4272-923b-5aff53e19167" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/c4370d68-2264-49e1-bf03-0ff3757affd3" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que, al generar el pedido a partir del presupuesto número 11, el nuevo pedido aparece correctamente en la lista de pedidos de compra con el número 14.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM02-CP-004** | Verificar error al usar ID de presupuesto inexistente. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Error: 404 recurso no encontrado”
* **Resultado obtenido:** “Error: 404 Esta página no existe”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/4cfd8adc-64f8-436a-9cba-b69314f09dae" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que al momento de entrar a un presupuesto con un ID inexistente sale error 404 el cual menciona que esta página no existe y nos muestra un botón para volver a la página principal.

---

### Casos cubiertos – Conversión de Presupuesto a Pedido (RF-COM-02)

| Total de casos | Ejecutados | Exitosos | No exitosos |
| :---: | :---: | :---: | :---: |
| 4 | 4 | 4 | 0 |

---

#### 3.1.3. Gestión de pedidos de compra (RF-COM-03)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-001** | Verificar creación de pedido de compra con datos válidos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Pedido creado y listado correctamente”
* **Resultado obtenido:** “Orden de compra añadida correctamente.”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/db3c1c57-df5e-469c-9122-b8e412e2fbc8" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/3933cd8d-4c89-47b7-b00a-d578cc6ff737" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/b3bf0aba-93fe-46ab-9afe-c67dcb00fbbe" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/c5dc149b-61e2-4712-a05b-3c5533f6856e" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/49cf3df1-64e8-4cf0-bf9d-95495e111be5" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/748efbd2-a669-49ad-acf6-d8a9c964af77" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que al crear un pedido de compra directamente, todos los campos del formulario se llenan correctamente y el pedido se registra exitosamente en la lista.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-002** | Verificar que el campo proveedor no admita valores vacíos. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Error: campo proveedor obligatorio”
* **Resultado obtenido:** “Seleccione un elemento de la lista”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/799e2b1e-f589-4309-a0a6-2ff250b849d5" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/173729d7-d1b0-4688-8f4f-5bc1f399ae92" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/e78c0d03-a28d-4bad-9763-d3dfdffc34f9" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/359471a3-ef91-4da1-846c-f2d05c283283" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que al momento de darle al botón de salvar sale un mensaje en el cual nos indica que debemos seleccionar un elemento de la lista y no permite crear un pedido de compra.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-003** | Verificar que se requiera al menos un ítem de compra al crear un pedido. | Manual | fallido | se crea el pedido de compra sin añadir un producto.|

* **Resultado esperado:** “Error: formulario inválido sin ítems”
* **Resultado obtenido:** “El sistema crea el pedido de compra de manera exitosa”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/8ec39845-678a-4efd-b20e-c5d690d63d93" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/016db934-586f-456c-bf8f-71e744810cca" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/f7e6a5ec-35a1-4fca-a374-1921dfb1fdf2" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/e5ea6b52-10db-4f8b-bd3d-e361518a0d1f" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que el sistema **sí permitió** crear un pedido sin haber seleccionado ningún producto. En la lista de pedidos de compra se visualiza la creación de este pedido, lo que representa un fallo en la validación del requisito.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-004** | Verificar edición de pedido existente. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Pedido editado y cambios persistidos”
* **Resultado obtenido:** “Pedido de compra editado exitosamente”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/af69de72-6739-49d6-aa2e-f332ae6ca0b2" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/373f2787-9e53-4e0d-9d3b-24a9efea8361" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/e53c8465-07f3-4391-8c06-72f9c75c3bf0" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/69975c08-79b7-4324-b601-6e5161e95eda" alt="Captura">
</p>
</p>

**Descripción:** Se muestra cómo editamos el pedido de compra 15 y, al momento de guardar los cambios, el sistema lo registra exitosamente.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-005** | Verificar que la copia de un pedido de compra sea editable. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Pedido copiado genera duplicado editable”
* **Resultado obtenido:** “Pedido generado con referencia al ID del presupuesto origen”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/ba9b136d-4c20-424f-9c19-9c54a2afa0fc" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/d7aaf285-b7d6-4061-a6f8-d09131f64293" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que al generar una copia de un pedido existente, se crea otro pedido en el cual se pueden editar los datos.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-006** | Verificar que al momento de cancelar el pedido cambie de estado a “cancelado”. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Estado cambia a Cancelado”
* **Resultado obtenido:** “Estado cambia a Cancelado”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/94bd0809-960b-4366-a333-95506f7054f6" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/8e3e0d44-e58f-4556-a4e5-340322b399f9" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que al momento de cancelar un pedido de compra, el estado del mismo cambia de 'Abierto' a 'Cancelado'.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-007** | Verificar que el pedido con fecha de entrega vencida aparezca en lista "Atrasados". | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Pedido aparece en lista Atrasados”
* **Resultado obtenido:** “Pedido aparece en lista Atrasados”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/c9dd7054-f37d-44e9-9934-a9c0131ff15b" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/6473b248-a842-43d8-b9bd-77e938dcb7d4" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/e563ed06-0e41-4ccc-b637-b43804fc742c" alt="Captura">
</p>
</p>

**Descripción:** Se muestra que el pedido atrasado aparece en la lista de 'Pedidos de compra atrasados' y se visualiza correctamente allí.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-008** | Verificar que pedido con fecha de entrega hoy aparezca en lista "Entrega Hoy". | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “El pedido aparece en lista de pedidos de Entrega Hoy”
* **Resultado obtenido:** “Pedido aparece en lista de pedidos de Entrega Hoy”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/93fa410e-ace3-4c98-8620-0bed487c7a58" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/52b444e0-7a79-42cd-ad8b-44eab05d2dcd" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/6257677a-a4bc-4b01-88d2-abadc3a20a59" alt="Captura">
</p>
</p>

**Descripción:** Se visualiza que un pedido de compra con fecha de vencimiento del día de hoy aparece en la lista que tiene la fecha del mismo día.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-009** | Verificar la eliminación de un pedido de compra. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Pedido eliminado desaparece de la lista”
* **Resultado obtenido:** “Pedido eliminado desaparece de la lista”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/1ef4e03c-0ef1-45af-a1e8-24e9d64ae943" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/8727036d-3d53-4359-a831-90395b060406" alt="Captura">
</p>
</p>

**Descripción:** Se visualiza cómo el pedido, al momento de darle a eliminar, desaparece de la lista de pedidos de compra.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **COM03-CP-010** | Verificar que al recibir un pedido sin mover stock, no se genere movimiento de inventario. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** “Recepción del pedido no genera movimiento de stock”
* **Resultado obtenido:** “Recepción del pedido no genera movimiento de stock”

##### Evidencia

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/91199671-57d7-43dd-b6c1-c5419b7af813" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/783cb105-ce75-4e13-b67c-108be132db58" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/8c810325-11c5-4c72-9093-56bb114ecbcc" alt="Captura">
</p>
</p>

<p align="center">
<p align="center">
<img src="https://github.com/user-attachments/assets/99c7de63-a2b7-4f58-8303-98ef5b2b0ccd" alt="Captura">
</p>
</p>

**Descripción:** Se creó un pedido de compra solicitando una unidad del producto 'A simplicidade de mudar com confiança'. Una vez confirmada y recibida la compra, se consultó el stock del producto y se verificó que la cantidad actual sigue siendo 0,00 unidades. Esto confirma que, al tener la opción 'Movimentar estoque?' desactivada, el sistema no modifica el inventario al recibir el pedido.

---

### Casos cubiertos – Gestión de pedidos de compra (RF-COM-03)

| Total de casos | Ejecutados | Exitosos | No exitosos |
| :---: | :---: | :---: | :---: |
| 10 | 10 | 9 | 1 |

### 3.2. Módulo Ventas

#### 3.2.1. Gestión de Presupuestos de Venta (RF-VEN-01)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-001** | Crear y listar correctamente un presupuesto de venta | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto de venta creado y listado correctamente
* **Resultado obtenido:** Presupuesto de venta creado y listado correctamente

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/691f2e2b-6842-411f-b67d-4dc05468ed89" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9fc8857e-4054-4b82-8200-d0eaf38e0599" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/031a6da6-738f-447c-ad18-730a2187813d" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/dc2d0728-b1aa-455e-95a1-269d64b48f23" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/4d5761d7-fbfa-41a8-80d1-0b58f86d3f9e" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/46e127eb-0644-48b6-9589-7f3f1d4ba5f0" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/f90be4bd-77bd-4e4b-a4cb-7186a49a6b6a" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ea758192-7a74-412c-b94c-be54317695aa" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/bbd8b6d7-ca9f-4b68-9503-22687b058145" alt="Captura">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/41bbb487-279a-4d31-988a-a5bd4e4652e9" alt="Captura">
</p>
Se muestra el formulario completado y el mensaje “Presupuesto de venta 1 añadido correctamente”, confirmando la creación y listado en la interfaz.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-002** | Validar error al no seleccionar cliente en presupuesto de venta | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Error: campo cliente obligatorio
* **Resultado obtenido:** Error: campo cliente obligatorio

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/dcf46c2b-0cf0-4d4b-9b9c-36e699b831ac" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/72c4a391-010f-4676-af88-c4dfa15c65e7" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/18d7ac03-6c17-4b2b-9966-eb0f8dd2c3be" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/7401ddd4-9a4c-4b2a-9558-04d6c9df5900" alt="Captura">
</p>

Se muestra el formulario con el campo cliente vacío y el mensaje “Selecciona un elemento de la lista”, confirmando la validación del sistema.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-003** | Validar error al no agregar ítems en presupuesto de venta | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Error: formulario inválido sin ítems
* **Resultado obtenido:** Error: formulario inválido sin ítems

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/3a50c9ee-7bb9-4113-a6d0-ea78c79d187b" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/be476d09-4dc6-48b1-b67a-1cfccc1403bd" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/9a044e1b-b300-4e91-9836-8d3a309bc3f6" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/31c96f9e-60f8-4da8-9e4e-7d0587c1a7ea" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/07668f06-faad-4dac-9ebe-23c111694a4b" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/a17425cc-2e4e-4012-b7fe-81827883ed83" alt="Captura">
</p>

Se muestra el formulario del presupuesto sin ítems agregados y el campo de producto resaltado en rojo, confirmando que al menos un ítem es obligatorio para guardar el presupuesto.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-004** | Editar un presupuesto de venta y modificar observaciones | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto editado y cambios persistidos
* **Resultado obtenido:** Presupuesto editado y cambios persistidos

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/e59cd009-1072-4f2a-8260-2e1743dc1f67" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ea2f4817-5ceb-4dad-a9b2-2db3e50bcdde" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/0d6a9f9a-c93c-4c0f-8694-13af16eb5d55" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/c4ebf521-e669-45a4-a1bc-d4ec3fc41200" alt="Captura">
</p>

Se muestra el presupuesto seleccionado, se modificó el campo de observaciones y se confirma que los cambios se reflejan correctamente en la lista de presupuestos.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-005** | Copiar un presupuesto de venta y generar duplicado editable | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto copiado genera duplicado editable en estado Aberto
* **Resultado obtenido:** Presupuesto copiado genera duplicado editable en estado Aberto

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/1ffa4118-b44c-46dc-a2a2-c1ddaacf8d02" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/f3626241-3b9c-4ff0-862c-4777dfafd348" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/c0331190-2ddf-4107-ae39-70fa89c7675b" alt="Captura">
</p>

Se muestra el presupuesto seleccionado, se ejecuta la opción de copiar y se verifica que el duplicado aparece en la lista en estado Aberto, listo para editar.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-006** | Cancelar un presupuesto de venta en estado Aberto | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Estado cambia a Cancelado
* **Resultado obtenido:** Estado cambia a Cancelado

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/3a8912e8-4e8e-4afa-b0a0-025bd51bc10e" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/8fcbcc70-4eb1-4eb7-a6d1-c1e00b270ca1" alt="Captura">
</p>

Se muestra el presupuesto seleccionado en estado Aberto y la acción de cancelar activada; al confirmar, el estado se actualiza a Cancelado en la lista.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-007** | Verificar que un presupuesto vencido aparezca en la lista de vencidos | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El presupuesto aparece en la lista de vencidos
* **Resultado obtenido:** El presupuesto aparece en la lista de vencidos

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/66c1ff51-6427-4bfa-ad23-b45dd349ac44" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/a750b304-bff7-4f34-9873-3e17c89f34d8" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2f1db55b-0965-4196-a00a-86674f09e553" alt="Captura">
</p>

Se muestra el presupuesto con fecha de vencimiento pasada y la lista de presupuestos vencidos, confirmando que el sistema identifica correctamente los presupuestos vencidos.

---


| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-008** | Verificar que un presupuesto con vencimiento hoy aparezca en lista Vence Hoy | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El presupuesto aparece en la lista “Vence Hoy”
* **Resultado obtenido:** El presupuesto aparece en la lista “Vence Hoy”

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/ea24bc1b-d63c-46c1-8647-173e12f13f51" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/eb2b60da-bfad-4c8f-8df4-87576a66ce9e" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/0fd3a4f5-6f40-44d6-974e-65d800c1c56a" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/93a1aec9-34cf-4ddd-861e-ed71726cc15f" alt="Captura">
</p>

Se muestra el presupuesto con fecha de vencimiento de hoy y la lista “Vence Hoy”, confirmando que el sistema identifica correctamente los presupuestos con vencimiento actual.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-009** | Eliminar un presupuesto de venta de la lista | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Presupuesto eliminado desaparece de la lista
* **Resultado obtenido:** Presupuesto eliminado desaparece de la lista

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/803838b4-a074-4fac-87d9-12b9e9d359f2" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/5ba4f507-ed9f-487b-95d6-14ec6bc5fc34" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/686db4cd-aab2-46b5-9da2-ab752d8d0e45" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/8c8fd41a-efa9-4cbb-900c-85170566ac37" alt="Captura">
</p>

Se muestra el presupuesto seleccionado y la acción de eliminación realizada, confirmando que desaparece correctamente de la lista de presupuestos.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN01-CP-010** | Generar PDF de un presupuesto de venta seleccionado | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Retorna el PDF generado con la información correspondiente
* **Resultado obtenido:** Retorna el PDF generado con la información correspondiente

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/53508373-ee90-4f87-abc8-4136df060e96" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/f0e4788b-70da-44db-95a9-8f585996ca0d" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/43516318-5b93-4594-b774-b4f32ed2639c" alt="Captura">
</p>

Se muestra el presupuesto seleccionado y la generación del PDF, confirmando que el archivo contiene correctamente toda la información ingresada en la interfaz.

---
### Casos Cubiertos – Gestión de presupuestos de ventas (RF-VEN-01)

| Total de casos | Ejecutados | Exitosos | No exitosos |
| :---: | :---: | :---: | :---: |
| 10 | 10 | 10 | 0 |

---



#### 3.2.2. Conversión de Presupuesto a Pedido de Venta (RF-VEN-02)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CP-001** | Generar un pedido de venta desde un presupuesto en estado Aberto | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Pedido generado con referencia `orcamento_id` correcto
* **Resultado obtenido:** Pedido generado con referencia `orcamento_id` correcto

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/e04480b4-0886-425c-8de5-f73b5a66ba3a" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/89088f22-06d6-4eda-ab06-1ed16f3467a9" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2fba0414-cc0d-46fb-aeb8-a4b4ab715fa6" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ede1c95b-24b3-4d15-a0a7-93e7bdc92845" alt="Captura">
</p>

Se muestra el presupuesto en estado Aberto seleccionado y la generación del pedido de venta, confirmando que el pedido mantiene la referencia correcta al presupuesto original.

---
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CP-002** | Verificar pre-completado del formulario al generar pedido desde presupuesto | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Formulario pre-completado con cliente, ítems, descuento, frete y cuotas del presupuesto original
* **Resultado obtenido:** Formulario pre-completado con cliente, ítems, descuento, frete y cuotas del presupuesto original

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/aca8e638-2ad3-4172-b5e4-a911682c8b1a" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/f5f42f62-f5fb-4900-9dd1-16511f55dc20" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/b3dfd871-097f-4322-9bfd-3ed56e7f4c29" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/85021166-eadb-4e49-9559-d50ef2c4f0ab" alt="Captura">
</p>

Se muestra el presupuesto en estado Aberto seleccionado y el formulario del pedido de venta pre-completado, confirmando que todos los datos del presupuesto original se transfieren correctamente.

---
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CP-003** | Verificar cambio de estado a “Baixado” al generar pedido desde presupuesto | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Estado del presupuesto de origen cambia a Baixado (no editable en estado original)
* **Resultado obtenido:** Estado del presupuesto de origen cambia a Baixado (no editable en estado original)

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/07cdea23-449c-4903-a5e9-824513a9d338" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/1af3063d-194b-4174-9c94-6cb2fe6e43f8" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/4aff6540-64e8-4ff1-a8c0-e7aa1a4bd8e1" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/979032dd-54aa-44be-95a7-6dd915e498aa" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/71eb5aa5-024b-4268-808a-86bb1f101541" alt="Captura">
</p>

Se muestra el presupuesto en estado Aberto seleccionado, se genera el pedido de venta, y el presupuesto original aparece en la lista con estado Baixado, confirmando que no se puede editar.

---


| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN02-CP-004** | Validar error al usar ID inexistente para generar pedido | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Error 404 — recurso no encontrado
* **Resultado obtenido:** Error 404 — recurso no encontrado

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/3760f52f-1d7e-4be1-adf6-4acf8f0ddde1" alt="Captura">
</p>

Se muestra la URL `http://127.0.0.1:8000/vendas/orcamentovenda/editar/99999/` en la interfaz, confirmando que el sistema retorna un error 404 para un ID inexistente.

---

### Casos Cubiertos – Conversión de Presupuesto a Pedido de Venta (RF-VEN-02)

| Total de casos | Ejecutados | Exitosos | No exitosos |
| :---: | :---: | :---: | :---: |
| 4 | 4 | 4 | 0 |

---


#### 3.2.3. Gestión de Pedidos de Venta (RF-VEN-03)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-001** | Crear y listar un pedido de venta completo | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Pedido creado y listado correctamente
* **Resultado obtenido:** Pedido creado y listado correctamente

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/af524cf6-eed1-4192-8cc0-d43d061c97b3" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/0a1aee4b-a762-4b2e-8715-c06a108a79bc" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2c207985-88a9-491e-8fb3-6f05b64d9ce9" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/0867bd51-2e4b-464a-bbdd-a0583d7f6313" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/e77d5b64-d880-4343-9c42-0f08549558bf" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/e10edee2-9c81-43f5-8645-5a5cc4004be7" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/6907bbd8-23ed-4685-ab51-006c098c8562" alt="Captura">
</p>

Se muestra el formulario del pedido de venta completado con cliente, ítems, fechas y totales, confirmando que el pedido se creó y aparece listado correctamente en la interfaz.

---


| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-002** | Validar error al no seleccionar cliente en pedido de venta | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Error: campo cliente obligatorio
* **Resultado obtenido:** Error: campo cliente obligatorio

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/2e3292f4-c4de-4c87-b38f-82a3a7be95d3" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/428823c9-a225-4849-b05b-775a3d30a570" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/c1bba733-aafc-4621-ac15-6fdfd7272f22" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/fa76059f-8525-43b1-bf8c-ba83e5b1432a" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/692673ed-5a30-48cb-b2b6-e328d0eb25c8" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/eb4827cf-7e57-4585-8907-89299ea0f9ac" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/c8ed6d5f-6035-4fb5-89e4-d300bc576635" alt="Captura">
</p>

Se muestra el formulario del pedido con el campo cliente vacío y el mensaje de advertencia, confirmando que el sistema valida la obligatoriedad del cliente.

---
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-003** | Validar error al no agregar ítems en pedido de venta | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Error: formulario inválido sin ítems
* **Resultado obtenido:** Error: formulario inválido sin ítems

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/3da0a27d-77db-4f90-804c-bb85b6c46089" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/70df9184-4553-4bc1-93fd-4add6f61b6bf" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/6de26aee-5834-48e2-b8a8-7a9b27bcdaed" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2deed3b5-7772-4460-a838-c634cedaaa9b" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/68bceb88-ba95-4588-85e7-60b9db0f06f4" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/34cc7586-8935-470b-9cbf-4193dd64aff1" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/335d81d5-65a9-4343-91e6-4520342b1c52" alt="Captura">
</p>

Se muestra el formulario del pedido sin ítems agregados y el campo de producto resaltado en rojo, confirmando que al menos un ítem es obligatorio para guardar el pedido.

---


| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-004** | Editar un pedido de venta y modificar observaciones | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Pedido editado y cambios persistidos
* **Resultado obtenido:** Pedido editado y cambios persistidos

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/65d5bd8a-4a48-4683-9107-7d1fecedf271" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/78a08579-1dd0-45c4-b576-e1bc2c34f8d8" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/3c0f54df-0416-4563-a5cc-16b8e9c028b9" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/3c564bf6-b004-4996-a47b-7e7eba5a04bb" alt="Captura">
</p>

Se muestra el pedido seleccionado, se modificó el campo de observaciones y se confirma que los cambios se reflejan correctamente en la lista de pedidos.

---



| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-005** | Copiar un pedido de venta y generar duplicado editable | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Pedido copiado genera duplicado editable en estado Aberto
* **Resultado obtenido:** Pedido copiado genera duplicado editable en estado Aberto

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/0cf55fd2-0a6a-44f7-8d95-c90f7e66ef85" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/336df1d2-6b3e-40ed-900d-350bc4569473" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/17299b49-696e-499b-b631-59c9a45fd9b5" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/28cd77af-9174-42e5-851e-70adb01368b6" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/ffa40981-0d13-4f73-ab2d-934f3df1efe0" alt="Captura">
</p>

Se muestra el pedido seleccionado, se ejecuta la opción de copiar y se verifica que el duplicado aparece en la lista en estado Aberto, listo para editar.

---
| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-006** | Cancelar un pedido de venta en estado Aberto | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Estado cambia a Cancelado
* **Resultado obtenido:** Estado cambia a Cancelado

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/a4e8e0fe-5475-4674-ae82-590a4ed7a10d" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/02a3e04b-5acf-4064-aa13-72995bb813ea" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/3f32aa9d-eb3c-4f8d-a951-b5dc6151709f" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/dbea1b68-08df-4e6d-a274-b1c0abca3242" alt="Captura">
</p>

Se muestra el pedido seleccionado en estado Aberto y la acción de cancelar activada; al confirmar, el estado se actualiza a Cancelado en la lista de pedidos.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-007** | Verificar que un pedido vencido aparezca en la lista de atrasados | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Pedido aparece en lista Atrasados
* **Resultado obtenido:** Pedido aparece en lista Atrasados

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/35f10e0c-d110-4205-b30e-39476d204c6b" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/0a0ba1a9-c626-4a9e-8649-856e5d00a590" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/48776149-f0ef-4595-bbd0-3356a40d4664" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/1bd45c5f-6751-4bf6-9071-6923b9a8d161" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/742d4926-ba1a-42cc-ba88-a0f53fe14f10" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/77a34a91-46d9-4cc3-99a1-b0989f5f1cf0" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/821af7c0-51ea-42bd-b6ca-23d65328ce4b" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/8b94386a-ed24-4116-bd8c-4485491122c8" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2cf4ad07-b802-4a7a-a48d-c2e0c51c2159" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/d1c48693-b5a4-4fb2-b10e-dade94e71b21" alt="Captura">
</p>

Se muestra el pedido con fecha de entrega pasada y la lista de pedidos atrasados, confirmando que el sistema identifica correctamente los pedidos vencidos.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-008** | Verificar que un pedido con entrega hoy aparezca en lista Entrega Hoy | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Pedido aparece en lista Entrega Hoy
* **Resultado obtenido:** Pedido aparece en lista Entrega Hoy

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/8fd83a73-b2db-46cb-ab4c-1f3521932e11" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/4b962ce9-36be-4a01-8b55-61b097b026c1" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/05d926de-83d7-46d5-8bd5-59c7b0ad4b21" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/21e2fc2d-a0fe-4f6b-aae7-21d5330b916d" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/f8b672cf-b621-4cfe-95ab-ff18a38684ef" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/c6ab38f9-76bd-45d5-a552-46f4290e01bd" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/4c165cf5-c7a5-447f-87c5-0e471e68573d" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/30937526-7cb0-449e-8757-911225b61062" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/d0962d17-6534-440f-8e8a-17f1f931846f" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/504fdf3f-97d7-4c3d-8ebc-ad71a74791db" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/38e17bcc-45d8-4ac3-a982-fd5c5f3da380" alt="Captura">
</p>

Se muestra el pedido con fecha de entrega de hoy y la lista “Entrega Hoy”, confirmando que el sistema identifica correctamente los pedidos con entrega en la fecha actual.

---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-009** | Eliminar un pedido de venta de la lista | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Pedido eliminado desaparece de la lista
* **Resultado obtenido:** Pedido eliminado desaparece de la lista

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/80518daf-3d65-4d0d-905a-17330b9b909c" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/703700dd-84d1-4aaa-8381-ad4b2174e495" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2c174abf-a2e3-47af-a2cb-34e69db4ac26" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/f386dc86-ff33-45e1-89f8-e3eabb66971d" alt="Captura">
</p>

Se muestra el pedido seleccionado y la acción de eliminación realizada, confirmando que desaparece correctamente de la lista de pedidos.

---



| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-010** | Verificar descuento de stock al faturar un pedido con control de inventario | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Al faturar el pedido, disminuye el stock físico del local de origen
* **Resultado obtenido:** Al faturar el pedido, disminuye el stock físico del local de origen

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/2831e794-4d4c-48ef-86bf-886f82bc5133" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/6d0339f7-9e3d-4f98-a316-0269dcad7d76" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/f7b47838-dcec-44c2-803e-a9216a4938e1" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/4219def6-c79c-426b-afc3-eb968cc37abb" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/6fd715f4-4eaa-4632-971b-11a3c7b1dd72" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/e65715c9-d3a9-496c-bc6a-71249434a3af" alt="Captura">
</p>

Se muestra el pedido seleccionado y el proceso de faturación realizado, confirmando que el stock físico del producto controlado se descontó correctamente en el local de origen.

---







| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **VEN03-CP-011** | Generar PDF de un pedido de venta seleccionado | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Retorna el PDF generado con la información del pedido
* **Resultado obtenido:** Retorna el PDF generado con la información del pedido

##### Evidencia

<p align="center">
  <img src="https://github.com/user-attachments/assets/d449d42d-6aa0-418b-bbcd-f9a1ec22b014" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/77ab9019-f2e5-47d9-8e84-8bda019d2dea" alt="Captura">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/3c7c66c6-5855-41f3-93bb-f41c3a9bfa3e" alt="Captura">
</p>

Se muestra el pedido seleccionado y la generación del PDF, confirmando que el archivo contiene correctamente toda la información del pedido.

---

### Casos Cubiertos – Gestión de Pedidos de Venta (RF-VEN-03)

| Total de casos | Ejecutados | Exitosos | No exitosos |
| :---: | :---: | :---: | :---: |
| 11 | 11 | 11 | 0 |

---




### 3.3. Módulo Estoque

#### 3.3.1. Gestión de Movimientos de Estoque (RF-EST-01)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CP-001** | Verificar que el sistema permita registrar una entrada manual de stock seleccionando un almacén de destino, un producto y cantidades válidas, incrementando correctamente las existencias globales y locales. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Entrada registrada exitosamente. El stock consolidado global del producto y el stock específico dentro del almacén seleccionado en Local de destino aumentan en exactamente 10.00 unidades. Redirección automática al listado de movimientos de entrada bajo el título ENTRADAS EM ESTOQUE con un mensaje emergente de éxito.
* **Resultado obtenido:** El formulario se guardó correctamente. La tabla del historial de movimientos añadió el registro y las existencias físicas del almacén destino se incrementaron de inmediato.

##### Evidencia

* **Paso 1:** Iniciar sesión y navegar en el menú lateral izquierdo al apartado Estoque hacia Movimentos. Hacer clic en el botón verde/desplegable Adicionar y seleccionar la opción Entrada em estoque.
  
<p align="center">
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/48651092-57ab-415c-a1e6-304cc9a0e66b" alt="Captura">
</p>

</p>

<p align="center">
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/40226385-0b4e-44f3-9662-b75177b61cef" alt="Captura">
</p>

</p>

* **Paso 2:** En la pestaña activa DADOS GERAIS, completar la fecha en Data da entrada, seleccionar el tipo de movimiento en Tipo como "Ajuste" y seleccionar el almacén receptor en el selector del Local de destino.

<p align="center">
  
<p align="center">
  <img src="https://github.com/user-attachments/assets/85a3dcb5-ab62-4358-a970-51efb2c26d47" alt="Captura">
</p>

</p>

* **Paso 3:** Hacer clic en la pestaña ITENS. En la sección de la tabla "Itens movimentados", seleccionar el artículo de la lista en Produto, ingresar la cantidad en Quantidade como "10,00". Validar que el Subtotal se calcule automáticamente con el valor adecuado.
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/5db30c70-4a86-4585-a3d0-9c9cffa4fa04" alt="Captura">
</p>



* **Paso 4:** Hacer clic en el botón verde SALVAR al pie del formulario. Confirmar que el sistema redirige al listado ENTRADAS EM ESTOQUE y la fila recién creada.


<p align="center">
  <img src="https://github.com/user-attachments/assets/7b9129bc-5c3c-4b72-8b52-9d994206129a" alt="Captura">
</p>


* **Paso 5:** Navegar en el menú lateral a Estoque hacia Consulta de estoque para verificar que el producto seleccionado registra un incremento de 10.00 unidades en la columna Qtd. Atual para el almacén de destino.
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/9b57a633-1df3-461c-aab1-8df185af782a" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CP-002** | Verificar que el sistema permite registrar una Salida manual de stock seleccionando un almacén de origen, un producto y una cantidad menor o igual al stock disponible actual en ese local, disminuyendo correctamente las existencias. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Salida registrada de forma correcta. Las existencias del producto disminuyen en 5.00 unidades tanto en el inventario global como en las físicas de ese almacén de origen. Redirección al listado SAÍDAS EM ESTOQUE con mensaje de confirmación de éxito.
* **Resultado obtenido:** El movimiento se procesó correctamente, descontando las existencias de forma inmediata en el inventario global y en el almacén especificado.

##### Evidencia

* **Paso 1:** Ir a Estoque hacia Movimentos, hacer clic en el desplegable de Adicionar y seleccionar la opción Saída de estoque.


<p align="center">
  <img src="https://github.com/user-attachments/assets/7f396935-4a4a-4546-bd7e-ab5efee04706" alt="Captura">
</p>


* **Paso 2:** En la pestaña DADOS GERAIS, rellenar el campo Data da saída, establecer el Tipo en "Ajuste" y elegir el depósito de origen en Local de origem.


<p align="center">
  <img src="https://github.com/user-attachments/assets/6f93014e-479b-4711-a693-5a2546bf6de8" alt="Captura">
</p>


* **Paso 3:** Abrir la pestaña ITENS, seleccionar el artículo en Produto e introducir una cantidad de "5,00" en el campo Quantidade.
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/cdb12a56-1713-4472-9e68-46b443a04ded" alt="Captura">
</p>


* **Paso 4:** Pulsar el botón verde SALVAR. Validar la redirección al listado SAÍDAS EM ESTOQUE y el mensaje de confirmación de éxito en pantalla.


<p align="center">
  <img src="https://github.com/user-attachments/assets/f63387c5-f10f-475b-ac50-86fc82f473e5" alt="Captura">
</p>


* **Paso 5:** Ingresar a la consulta de inventario para validar que las cantidades físicas y consolidadas del producto se redujeron en exactamente 5.00 unidades.


<p align="center">
  <img src="https://github.com/user-attachments/assets/f7a61a51-5ee1-430b-a07c-8f7d7f6df0e1" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CP-003** | Verificar el comportamiento del sistema al intentar registrar una salida por una cantidad mayor a la disponible en el almacén de origen. El sistema debe limitar automáticamente la cantidad de la salida al stock fisico real del almacén, dejando su saldo en 0.00 y evitando saldos negativos. | Manual | Exitoso | Un defecto es el valor total mostrado en las salidas respecto al producto que seleccionamos. |

* **Resultado esperado:** El sistema detecta que la cantidad a retirar supera las existencias del almacén (5.00 unidades). Limita y ajusta la salida a ese saldo disponible actual, procesando la transacción bajo este tope y provocando que el stock final de ese producto en el almacén de origen sea exactamente de 0.00, impidiendo valores negativos.
* **Resultado obtenido:** El sistema controló la sobredemanda impidiendo saldos negativos locales y recalculó de manera interna la salida para dejar el inventario del almacén origen en 0.00.

##### Evidencia

* **Paso 1:** Ir a Estoque hacia Consulta de estoque y verificar el stock disponible (Quantidade) de un producto en un almacén específico (por ejemplo, "Estoque Padrão" con 5.00 unidades).


<p align="center">
  <img src="https://github.com/user-attachments/assets/50c3c955-29df-4867-91d3-977d46f7d15e" alt="Captura">
</p>


* **Paso 2:** Ir a Estoque hacia Movimentos, presionar el botón de añadir y seleccionar Saída de estoque. En la pestaña DADOS GERAIS, configurar el almacén de origen y fecha. En la pestaña ITENS, elegir el producto e ingresar intencionalmente la cantidad "100,00" superando el límite local.


<p align="center">
  <img src="https://github.com/user-attachments/assets/80c80796-fb54-4be2-b99c-3b0463482c6d" alt="Captura">
</p>


* **Paso 3:** Pulsar el botón verde SALVAR. La transacción se procesará y el sistema ajustará la cantidad real del movimiento al saldo disponible en el almacén de origen (5.00 unidades).


<p align="center">
  <img src="https://github.com/user-attachments/assets/7ba60133-19be-48a1-a556-297cef00eb72" alt="Captura">
</p>



* **Paso 4:** Volver a la consulta de inventario para confirmar que las existencias del producto en ese almacén origen quedaron exactamente en 0.00, sin saldos negativos anómalos.


<p align="center">
  <img src="https://github.com/user-attachments/assets/462c4b90-812a-4d90-8903-127bab48a8b2" alt="Captura">
</p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/0029de69-4f7d-45f7-b9ab-057508bd396d" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CP-004** | Validar el flujo completo de una Transferencia de inventario, asegurando que se resten las existencias en el almacén de origen y se incrementen simultáneamente en el de destino, manteniendo estable el consolidado global. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Registro unificado de la transferencia exitoso. El stock del almacén de origen disminuye en 3.00 unidades y el del almacén de destino aumenta en exactamente 3.00 unidades. El stock global de la empresa no sufre variaciones.
* **Resultado obtenido:** El movimiento unificado actualizó las tablas de existencias cruzadas de manera correcta y simultánea en el sistema.

##### Evidencia

* **Paso 1:** Creamos una entrada de un producto después hay que navegar al apartado de movimientos y seleccionar la opción para registrar una transferencia de inventario (El boton Adicionar y seleccionamos "Transferência de estoque").


<p align="center">
  <img src="https://github.com/user-attachments/assets/f7e37614-a661-4adb-8c9b-65cce71591e6" alt="Captura">
</p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/aaeac4d0-0850-439a-a410-1ab2248b72f0" alt="Captura">
</p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/36016210-b7a4-483d-9bee-e98c80ca1d7f" alt="Captura">
</p>


* **Paso 2:** En la pestaña DADOS GERAIS, establecer la fecha, elegir el almacén de partida en Local de origem y el almacén receptor en Local de destino.
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/66f23d90-863b-4f04-9956-24ead08aec7b" alt="Captura">
</p>


* **Paso 3:** Abrir la pestaña ITENS, seleccionar el producto a transferir e ingresar la cantidad a mover (por ejemplo, "3,00" unidades).
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/0387e9d5-630a-4afd-b850-287c7515c655" alt="Captura">
</p>



* **Paso 4:** Pulsar el botón verde SALVAR. Confirmar que redirige al listado TRANSFERÊNCIAS EM ESTOQUE con la alerta verde superior de éxito y el registro de la transferencia en la lista.
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/28e74d56-ef69-4c5c-b3e0-f4d811ade49a" alt="Captura">
</p>


* **Paso 5:** Ir a la consulta de inventario para verificar que el stock en el almacén de origen disminuyó en 3.00 unidades y en el almacén de destino aumentó en 3.00 unidades.
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/41291a37-2151-4f57-967f-262afc860b4a" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CP-005** | Comprobar que al eliminar un movimiento histórico de entrada, el sistema actúe automáticamente deshaciendo la operación y restando el stock físico añadido previamente al inventario global y del almacén. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El movimiento de entrada se elimina permanentemente del historial. El sistema ejecuta una reversión en segundo plano que resta del stock físico del producto las unidades asociadas al movimiento eliminado.
* **Resultado obtenido:** El movimiento de entrada se elimina permanentemente del historial. El sistema ejecuta una reversión en segundo plano que resta del stock físico del producto las unidades asociadas al movimiento eliminado.

##### Evidencia

* **Paso 1:** Ir a la consulta de inventario y comprobar el stock actual del producto en el almacén de destino antes de la eliminación, también creamos una entrada para el producto seleccionado con tal que se pruebe este caso de prueba.
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/cdd28609-5e5f-4655-bf5f-7fb13d58e0ba" alt="Captura">
</p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/02c1333f-39b6-4921-840c-eee1c9dfe547" alt="Captura">
</p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/e68a0dc3-3c37-457a-a23b-40d577a9397e" alt="Captura">
</p>


* **Paso 2:** Ir al listado de movimientos de entrada en Estoque. Localizar la fila correspondiente y marcar la casilla en la columna Remover.
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/46b648f4-da57-4a10-8a77-d39bb2bcfa2c" alt="Captura">
</p>


* **Paso 3:** Hacer clic en el botón rojo de eliminación (icono de papelera) situado en el encabezado del listado y confirmar la eliminación definitiva en el cuadro emergente del sistema.


<p align="center">
  <img src="https://github.com/user-attachments/assets/89eda36f-dce8-4bd8-bff4-fdf939fd7a13" alt="Captura">
</p>


* **Paso 4:** Abrir la consulta de inventario y verificar que el stock global y del almacén de destino del producto se redujeron de inmediato en la misma cantidad que contenía la entrada eliminada.


<p align="center">
  <img src="https://github.com/user-attachments/assets/4406bc4e-2bca-419a-a2f3-a49e3d221601" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST01-CP-006** | Comprobar que al eliminar un movimiento histórico de salida de mercancía, el sistema actúe de forma automática restituyendo el inventario y sumando de vuelta los productos al stock del almacén de origen. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El movimiento se elimina de la lista histórica. El sistema ejecuta una reversión en segundo plano que suma de vuelta las unidades al stock disponible global y del almacén de origen del producto.
* **Resultado obtenido:** La salida histórica se eliminó de manera correcta y el inventario fue restablecido al alza automáticamente.

##### Evidencia

* **Paso 1:** Adicionamos una salida con tal que se pueda probar el caso de prueba para el producto seleccionado, después hacemos la consulta en inventario del stock actual del producto en el almacén de origen antes de realizar la reversión.


<p align="center">
  <img src="https://github.com/user-attachments/assets/5fbd2648-e87b-4fca-93c5-1c7de9472ae7" alt="Captura">
</p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/594449f0-2dd1-461a-9d2c-de42b0fdf73b" alt="Captura">
</p>


* **Paso 2:** Ir al listado de movimientos de salida en Estoque dentro de Movimentos, localizar el registro y activar la casilla de verificación en la columna Remover.


<p align="center">
  <img src="https://github.com/user-attachments/assets/7fb8f710-8a4e-4c8e-97b0-ce9400671f3d" alt="Captura">
</p>


* **Paso 3:** Presionar el botón rojo de eliminación (icono de papelera) en el encabezado y confirmar el borrado definitivo en la alerta del sistema.


<p align="center">
  <img src="https://github.com/user-attachments/assets/ae01945a-8ef1-4e5a-8134-cf7655340a87" alt="Captura">
</p>


* **Paso 4:** Ingresar a la consulta de inventario para corroborar que el stock global y en el almacén de origen del producto aumentaron en la misma magnitud del movimiento eliminado.


<p align="center">
  <img src="https://github.com/user-attachments/assets/c2fe3094-6846-43f8-b12d-6e11c572a6e2" alt="Captura">
</p>


---

### Casos Cubiertos – Gestión de Movimientos de Estoque (RF-EST-01)

| Total de casos | Ejecutados | Exitosos | No exitosos |
| :---: | :---: | :---: | :---: |
| 6 | 6 | 6 | 0 |

#### 3.3.2. Gestión de Locales y Consulta de Estoque (RF-EST-02)

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CP-001** | Verificar que la interfaz del sistema permita registrar nuevos almacenes o locales de inventario introduciendo descripciones válidas. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** Almacén registrado y persistido correctamente. Se redirige al listado maestro de almacenes mostrando una alerta de éxito y el nuevo local queda disponible en los selectores de movimientos de inventario.
* **Resultado obtenido:** El almacén se guardó correctamente y quedó habilitado de inmediato para su uso en movimientos.

##### Evidencia

* **Paso 1:** Acceder en el menú lateral a Estoque hacia Locais de estoque y hacer clic en el botón verde ADICIONAR.


<p align="center">
  <img src="https://github.com/user-attachments/assets/f4044acb-287c-42bc-9c15-a20bafea3376" alt="Captura">
</p>


* **Paso 2:** Ingresar en el campo de entrada Descrição el nombre descriptivo (por ejemplo, "Almacén de Repuestos").
  

<p align="center">
  <img src="https://github.com/user-attachments/assets/330ff98d-36f7-4215-9c91-76f8785718c6" alt="Captura">
</p>


* **Paso 3:** Pulsar el botón verde SALVAR. Validar la redirección a la tabla general de almacenes.


<p align="center">
  <img src="https://github.com/user-attachments/assets/7b8357e2-6024-48ef-9c86-5ce738f6bcd8" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CP-002** | Validar que el sistema impida registrar un almacén de stock si el campo obligatorio de descripción queda en blanco, mostrando un mensaje de error y evitando el envío del formulario. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El formulario bloquea el envío de la información. La interfaz emite un mensaje que el campo está vacío y muestra un mensaje indicando que es "Completa este campo".
* **Resultado obtenido:** El sistema rechazó el envío de datos nulos y resaltó el campo en la interfaz de usuario.

##### Evidencia

* **Paso 1:** Abrir el formulario para agregar un nuevo almacén desde Estoque hacia Locais de estoque y después ADICIONAR.


<p align="center">
  <img src="https://github.com/user-attachments/assets/8fc14124-554f-4b1d-943e-c9be15050d3c" alt="Captura">
</p>


* **Paso 2:** Dejar el campo Descrição vacío y hacer clic directamente en el botón SALVAR.


<p align="center">
  <img src="https://github.com/user-attachments/assets/99f7d082-1b0f-49c3-95d2-c233b26c4f98" alt="Captura">
</p>


* **Paso 3:** Comprobar que el formulario está retenido en pantalla y la interfaz renderiza el mensaje de advertencia indicando que el campo es obligatorio.


<p align="center">
  <img src="https://github.com/user-attachments/assets/6236b759-7497-487d-b070-c97c6edebc0f" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CP-003** | Validar que la interfaz de consulta de stock muestre por defecto todos los productos con inventario controlado y existencias activas mayores a cero cuando no se seleccionan filtros. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La consulta devuelve de forma consolidada todos los productos de inventario activo cuyas existencias actuales sean superiores a cero.
* **Resultado obtenido:** La tabla consolidadora renderizó correctamente todos los productos estocados activos en el sistema sin restricciones de búsqueda.

##### Evidencia

* **Paso 1:** Acceder al menú lateral y hacer clic en Estoque después a Consulta de estoque.
* **Paso 2:** Confirmar que los selectores de búsqueda para Produto y Local de estoque muestren la opción "Todos", y presionar el botón azul BUSCAR.
* **Paso 3:** Comprobar que la cuadrícula muestre el consolidado completo de todos los productos y sus existencias en cada uno de los almacenes del ERP (mostrando columnas como Código, Produto, Categoria, Qtd. Atual, Qtd. Mínima y Vl. Unitário, con subfilas que detallan Local y Quantidade).


<p align="center">
  <img src="https://github.com/user-attachments/assets/eb0f2af7-b8a7-4077-9c8f-72f0ca198fcd" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CP-004** | Validar que al aplicar el filtro de un producto específico en la pantalla de consulta de inventario, los resultados se limiten únicamente al artículo buscado. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** El sistema filtra los datos y reduce la tabla para exponer única y exclusivamente los registros de stock asociados al producto seleccionado, distribuidos por almacén.
* **Resultado obtenido:** Los resultados se acotaron con éxito a las existencias asociadas al producto seleccionado.

##### Evidencia

* **Paso 1:** Abrir la pantalla de consulta de stock en Estoque después a Consulta de estoque.
* **Paso 2:** Desplegar el selector de Produto y elegir el artículo de interés, dejando el selector de Local de estoque en la opción "Todos", y presionar BUSCAR.
* **Paso 3:** Verificar que en los resultados de la tabla solo figuran las líneas del stock pertenecientes al producto filtrado.


<p align="center">
  <img src="https://github.com/user-attachments/assets/65865630-71f7-4527-9abc-6bfb36847c22" alt="Captura">
</p>


---

| ID | Descripción | Tipo | Estado | Defectos |
| :--- | :--- | :--- | :--- | :--- |
| **EST02-CP-005** | Validar que al aplicar el filtro de un almacén en la pantalla de consulta de inventario, el sistema devuelva exclusivamente la lista de productos y sus cantidades correspondientes a ese depósito. | Manual | Exitoso | No se encontraron defectos |

* **Resultado esperado:** La grilla se actualiza para mostrar exclusivamente los productos que poseen stock disponible superior a cero en el almacén seleccionado, descartando el resto de depósitos.
* **Resultado obtenido:** El filtrado se completó satisfactoriamente, limitando los registros a las existencias físicas del almacén consultado.

##### Evidencia

* **Paso 1:** Cargar la pantalla de consulta de stock y limpiar cualquier filtro anterior.
* **Paso 2:** Mantener el selector Produto en la opción "Todos", desplegar el selector de Local de estoque para elegir el almacén de interés y presionar BUSCAR.
* **Paso 3:** Comprobar que la tabla final muestre únicamente las existencias físicas asociadas a ese almacén.


<p align="center">
  <img src="https://github.com/user-attachments/assets/12c5efcc-465d-41aa-a63f-e80f3108fb31" alt="Captura">
</p>


---

### Casos Cubiertos – Gestión de Locales y Consulta de Estoque (RF-EST-02)

| Total de casos | Ejecutados | Exitosos | No exitosos |
| :---: | :---: | :---: | :---: |
| 5 | 5 | 5 | 0 |

---

## 4. Conclusiones

Durante la ejecución de las pruebas, basadas en el catálogo de casos previamente diseñado, se evaluaron las funcionalidades más importantes del sistema **DjangoSIGE**, abarcando exclusivamente el frontend de los módulos de **Compras, Ventas e Inventario**, así como aspectos de integración entre estos módulos y la correcta persistencia de los datos visualizados en la interfaz.

Se ejecutaron **manualmente** un total de **60 casos de prueba**, distribuidos entre los tres módulos funcionales del sistema. Los resultados muestran que **59 casos fueron exitosos (98.33%)** y **1 caso resultó fallido (1.67%)**, lo que refleja una alta estabilidad general de la aplicación desde el punto de vista funcional, aunque con una oportunidad de mejora identificada en uno de los flujos evaluados.

El caso fallido fue debidamente reportado y registrado para su posterior análisis y corrección por parte del equipo de desarrollo, asegurando que el incidente quede trazable dentro del ciclo de calidad del proyecto.

No se identificaron problemas relacionados con el entorno de despliegue, gracias a que el sistema fue probado sobre una instalación local gestionada mediante **Docker**, lo que garantizó un entorno controlado, aislado y reproducible desde el inicio. Esto permitió ejecutar todas las pruebas de forma fluida, sin retrasos ni necesidad de reintentos.

En general, el proceso permitió verificar el correcto comportamiento de los principales procesos de negocio (compras, ventas y control de inventario), validar la cobertura funcional de los módulos analizados, identificar puntos de mejora y reforzar la comunicación entre los roles de QA y desarrollo, contribuyendo así a la mejora continua de la calidad del sistema DjangoSIGE.