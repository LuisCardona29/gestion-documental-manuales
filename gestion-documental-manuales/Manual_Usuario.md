# 📘 Manual de Usuario  
## Sistema de Gestión Documental

---

## 1. Introducción

El **Sistema de Gestión Documental** es una aplicación web desarrollada con **Django** y base de datos **PostgreSQL**.  
Permite administrar de forma centralizada los tipos de documento, los flujos de aprobación, las etiquetas (tags) y el historial de cambios asociado.

Este manual está orientado al **usuario final** y explica, paso a paso, cómo utilizar cada módulo del sistema.  
Incluye capturas de pantalla de la plantilla base y del funcionamiento de cada CRUD (crear, consultar, editar y eliminar).

---

## 2. Requisitos para utilizar el sistema

- Navegador web actualizado (Google Chrome, Firefox, Edge u otro compatible).
- Acceso al equipo/servidor donde se ejecuta la aplicación.
- Conexión a la red local o a Internet donde esté publicado el sistema.
- El servidor Django debe estar en ejecución.

---

## 3. Inicio del sistema

1. En el servidor, abrir una terminal en la carpeta del proyecto:

   ```bash
   cd ~/django2025-main/sitedocument
   ```

2. Activar el entorno virtual de Python:

   ```bash
   source .venv/bin/activate
   ```

3. Iniciar el servidor de desarrollo de Django:

   ```bash
   python manage.py runserver
   ```

4. Abrir el navegador e ingresar la siguiente URL:

   ```text
   http://127.0.0.1:8000/
   ```

5. Se mostrará la **pantalla de inicio** con la plantilla base del sistema.

   ![Vista general del sistema](img/home.png)

   En esta vista se observa:
   - Barra de navegación superior.
   - Enlaces a cada módulo: *Tipos de documento*, *Flujos de aprobación*, *Etiquetas* e *Historial*.
   - Contenido principal con el mensaje de bienvenida.

---

## 4. Navegación general

La barra de navegación está disponible en todas las pantallas del sistema e incluye los siguientes enlaces:

- **Tipos de documento** → administra las categorías o clases de documentos.
- **Flujos de aprobación** → define los flujos de revisión/aprobación de documentos.
- **Etiquetas (Tags)** → permite clasificar los documentos con palabras clave.
- **Historial** → registra cambios o versiones de la información.

Para acceder a cada módulo basta con hacer clic en la opción correspondiente en el menú.

---

## 5. Módulo: Tipos de documento

Este módulo gestiona los tipos de documento disponibles en el sistema.

### 5.1. Listado de tipos de documento

1. En el menú superior, hacer clic en **“Tipos de documento”**.
2. Se mostrará el listado de todos los registros almacenados en la base de datos.

   ![Listado Tipos de Documento](img/document_types_list.png)

   En esta pantalla se observa:
   - Tabla con columnas **ID**, **Nombre**, **Descripción**.
   - Botón **“Nuevo tipo de documento”**.
   - Botones **Editar** y **Eliminar** en cada fila.

### 5.2. Crear un tipo de documento

1. Desde el listado, hacer clic en el botón **“Nuevo tipo de documento”**.
2. Se abrirá el formulario de creación.

   ![Formulario crear tipo de documento](img/document_types_create.png)

3. Completar los campos:
   - **Nombre**: nombre del tipo de documento (por ejemplo, *Informe*, *Oficio*, *Circular*).
   - **Descripción**: detalle adicional del tipo de documento.

4. Presionar el botón **Guardar** para registrar el nuevo tipo.
5. El sistema retorna al listado, donde ya se observa el nuevo registro.

### 5.3. Editar un tipo de documento

1. En el listado de tipos de documento, ubicar el registro a modificar.
2. Hacer clic en el botón **Editar** de la fila correspondiente.

   ![Editar tipo de documento](img/document_types_edit.png)

3. Modificar los campos deseados.
4. Presionar **Guardar** para aplicar los cambios.

### 5.4. Eliminar un tipo de documento

1. En el listado, hacer clic en el botón **Eliminar** del registro a borrar.
2. Se mostrará una pantalla de confirmación.

   ![Eliminar tipo de documento](img/document_types_delete.png)

3. Presionar **Sí, eliminar** para confirmar.
4. El registro desaparecerá del listado.

---

## 6. Módulo: Flujos de aprobación

El módulo de flujos de aprobación define cómo se revisan o aprueban los documentos.

### 6.1. Listado de flujos de aprobación

1. En el menú superior, hacer clic en **“Flujos de aprobación”**.
2. Se presentará el listado con todos los flujos registrados.

   ![Listado Flujos de Aprobación](img/approval_flows_list.png)

   La tabla incluye:
   - **ID**
   - **Nombre del flujo**
   - **Versión**
   - Botones **Editar** y **Eliminar**

### 6.2. Crear un nuevo flujo de aprobación

1. Desde el listado, hacer clic en **“Nuevo flujo de aprobación”**.

   ![Crear Flujo de Aprobación](img/approval_flows_create.png)

2. Completar la información:
   - **Nombre**: nombre del flujo (por ejemplo, *Aprobación General*, *Revisión Legal*).
   - **Descripción**: detalle del proceso de aprobación.
   - **Versión**: número de versión del flujo.

3. Hacer clic en **Guardar** para crear el flujo.

### 6.3. Editar un flujo de aprobación

1. En el listado, seleccionar el flujo y presionar **Editar**.

   ![Editar Flujo](img/approval_flows_edit.png)

2. Actualizar los campos necesarios.
3. Guardar los cambios.

### 6.4. Eliminar un flujo de aprobación

1. Hacer clic en el botón **Eliminar** en la fila del flujo deseado.
2. Confirmar la operación en la pantalla que se muestra.

   ![Eliminar Flujo](img/approval_flows_delete.png)

---

## 7. Módulo: Etiquetas (Tags)

Las etiquetas permiten clasificar documentos con palabras clave.

### 7.1. Listado de etiquetas

1. Desde el menú, seleccionar **“Etiquetas”**.
2. El sistema mostrará la tabla con todas las etiquetas registradas.

   ![Listado Etiquetas](img/tags_list.png)

### 7.2. Crear una etiqueta

1. En el listado de etiquetas, hacer clic en **“Nueva etiqueta”**.

   ![Crear Etiqueta](img/tags_create.png)

2. Ingresar:
   - **Nombre**: texto de la etiqueta.
   - **Descripción**: detalle opcional.
   - **Color**: código o nombre de color para identificarla.

3. Presionar **Guardar**.

### 7.3. Editar una etiqueta

1. En el listado, hacer clic en **Editar** sobre la etiqueta deseada.

   ![Editar Etiqueta](img/tags_edit.png)

2. Modificar los campos necesarios y guardar.

### 7.4. Eliminar una etiqueta

1. En la tabla, usar el botón **Eliminar**.
2. Confirmar en la pantalla de aviso.

   ![Eliminar Etiqueta](img/tags_delete.png)

---

## 8. Módulo: Historial de cambios

El historial registra los cambios o eventos relacionados con versiones o acciones dentro del sistema.

### 8.1. Ver historial

1. En el menú, hacer clic en **“Historial”**.
2. Se mostrará la lista de registros existentes.

   ![Listado Historial](img/histories_list.png)

### 8.2. Crear un registro de historial

1. Hacer clic en **“Nuevo registro de historial”**.

   ![Crear Historial](img/histories_create.png)

2. Completar los campos:
   - **ID Versión**: identificador de la versión afectada.
   - **Detalle de cambio (change_log)**: descripción del cambio realizado.

3. Presionar **Guardar**.

### 8.3. Editar un registro de historial

1. En el listado, hacer clic en **Editar** para el registro deseado.

   ![Editar Historial](img/histories_edit.png)

2. Realizar las correcciones requeridas y guardar.

### 8.4. Eliminar un registro de historial

1. Usar el botón **Eliminar** en la fila del registro.
2. Confirmar la eliminación.

   ![Eliminar Historial](img/histories_delete.png)

---

## 9. Cierre

El **Sistema de Gestión Documental** permite controlar de forma sencilla y estructurada los elementos clave del ciclo de vida de los documentos.  
A través de la interfaz web el usuario puede crear, consultar, editar y eliminar registros sin necesidad de manejar directamente la base de datos.

Para cualquier duda adicional, contactar al área de soporte técnico o al responsable del proyecto.
