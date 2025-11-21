# Manual de Usuario
## Sistema de Gestión Documental

---

### 1. Introducción

Este manual describe cómo utilizar el sistema de **Gestión Documental** desarrollado en Django.  
Está pensado para usuarios finales que necesitan:

- Crear y administrar **tipos de documento**.
- Definir y consultar **flujos de aprobación**.
- Gestionar **etiquetas** para clasificar documentos.
- Revisar el **historial de cambios**.

---

### 2. Acceso al sistema

1. Asegúrate de que el servidor está en ejecución en Ubuntu con:

   ```bash
   python manage.py runserver
   ```

2. En tu navegador (Brave, Chrome, Edge, etc.), abre la URL:

   ```text
   http://127.0.0.1:8000/
   ```

3. Verás la pantalla de inicio del sistema:

![Pantalla de inicio del sistema](img/01-inicio.png)

En esta pantalla encontrarás accesos rápidos a:

- **Tipos de documento**
- **Flujos de aprobación**
- **Etiquetas**
- **Historial de cambios**

---

### 3. Módulo: Tipos de documento

Los tipos de documento permiten clasificar los documentos que maneja la institución
(por ejemplo: cédula, contrato, informe, certificado, etc.).

#### 3.1. Ver la lista de tipos de documento

1. Desde el menú superior, haz clic en **Tipos de documento**.
2. El sistema muestra la lista de tipos creados.

![Listado de tipos de documento](img/02-lista-tipos-documento.png)

En esta pantalla puedes:

- Visualizar el **nombre** de cada tipo de documento.
- Ver el **flujo de aprobación** asociado.
- Ver si tiene **etiquetas** configuradas.
- Usar las acciones **Editar** y **Eliminar** para cada registro.
- Crear nuevos tipos con el botón **+ Nuevo tipo**.

#### 3.2. Crear un nuevo tipo de documento

1. En la pantalla de tipos de documento, haz clic en **+ Nuevo tipo**.
2. Se mostrará el formulario de creación:

![Formulario para crear un nuevo tipo de documento](img/03-nuevo-tipo-documento.png)

3. Completa los campos:

- **Name:** escribe el nombre del tipo de documento.  
  Ejemplo: `Documento`.

- **Description:** describe brevemente el tipo de documento.  
  Ejemplo: `Documento oficial emitido por la Policía Nacional.`

4. Haz clic en **Guardar** para crear el nuevo tipo de documento.
5. Serás redirigido a la lista, donde aparecerá el nuevo registro:

![Lista de tipos de documento con dos registros](img/04-lista-tipos-documento-dos.png)

#### 3.3. Editar un tipo de documento

1. En la lista de tipos de documento, localiza el registro que deseas modificar.
2. Haz clic en el botón **Editar**.
3. Cambia los campos necesarios (nombre o descripción).
4. Haz clic en **Guardar**.

#### 3.4. Eliminar un tipo de documento

1. En la lista de tipos de documento, haz clic en **Eliminar**.
2. Confirma la eliminación cuando el sistema lo solicite.

> **Nota:** si un tipo de documento está siendo utilizado por flujos de aprobación,
es recomendable revisar primero el impacto antes de eliminarlo.

---

### 4. Módulo: Flujos de aprobación

Los flujos de aprobación indican el **estado** en el que se encuentra un tipo de documento
(por ejemplo: Pendiente, En revisión, Aprobado).

#### 4.1. Ver la lista de flujos de aprobación

1. Desde el menú superior, haz clic en **Flujos de aprobación**.
2. Verás el listado de flujos configurados:

![Listado de flujos de aprobación](img/05-lista-flujos.png)

En esta pantalla puedes:

- Ver el **tipo de documento** al que corresponde el flujo.
- Consultar el **estado** actual (Aprobado, En revisión, etc.).
- Ver las **etiquetas** asociadas (si las hubiera).
- Editar o eliminar cada flujo con los botones **Editar** y **Eliminar**.
- Crear nuevos flujos con el botón **+ Nuevo flujo**.

#### 4.2. Crear un nuevo flujo de aprobación

1. En la pantalla de flujos de aprobación, haz clic en **+ Nuevo flujo**.
2. Se abrirá el formulario de creación:

![Formulario de nuevo flujo de aprobación](img/06-nuevo-flujo.png)

3. Completa los campos:

- **Document type:** selecciona el tipo de documento al que aplica el flujo.  
  Ejemplo: `Documento`.

- **Tag:** (opcional) selecciona una etiqueta para clasificar el flujo.

- **Status:** elige el estado del documento.  
  Ejemplo: `En revisión`.

- **Comments:** escribe una observación o detalle del estado.  
  Ejemplo: `Pendiente verificar si el documento fue emitido por la Policía o por otra entidad.`

![Formulario de nuevo flujo con datos de ejemplo](img/07-nuevo-flujo-llenado.png)

4. Haz clic en **Guardar** para registrar el flujo.
5. Serás redirigido al listado, donde verás el nuevo flujo creado:

![Listado de flujos de aprobación con dos registros](img/08-lista-flujos-dos.png)

#### 4.3. Editar un flujo de aprobación

1. En la lista de flujos de aprobación, haz clic en **Editar** junto al flujo que quieras modificar.
2. Cambia el **estado**, la **etiqueta** o los **comentarios** según sea necesario.
3. Haz clic en **Guardar**.

#### 4.4. Eliminar un flujo de aprobación

1. Haz clic en **Eliminar** en la fila del flujo correspondiente.
2. Confirma la eliminación cuando se te solicite.

---

### 5. Módulo: Etiquetas

Las etiquetas permiten clasificar tipos de documento y flujos de aprobación
con palabras clave fáciles de reconocer (por ejemplo: Urgente, Confidencial, Académico).

#### 5.1. Ver y administrar etiquetas

1. Desde el menú superior, haz clic en **Etiquetas**.
2. Se mostrará la lista de etiquetas registradas.
3. Desde esta pantalla podrás:

   - Crear nuevas etiquetas.
   - Modificar el nombre, descripción y color de una etiqueta.
   - Eliminar etiquetas que ya no se utilicen.

> **Recomendación:** utiliza colores consistentes (por ejemplo, rojo para urgente,
verde para aprobado, amarillo para pendiente).

---

### 6. Módulo: Historial de cambios

El historial permite ver el registro de cambios realizados sobre documentos y flujos
(altas, modificaciones, cambios de estado, etc.).

#### 6.1. Consultar el historial

1. Desde el menú superior, haz clic en **Historial**.
2. La pantalla mostrará una tabla con los registros de cambios, incluyendo:
   - Identificador del registro.
   - Tipo de acción realizada.
   - Usuario (si está implementado).
   - Fecha y hora del cambio.
   - Comentarios asociados.

Utiliza esta pantalla para hacer seguimiento a la evolución de los documentos.

---

### 7. Buenas prácticas de uso

- Mantén nombres de tipos de documento **claros y específicos**.
- Utiliza etiquetas de forma **coherente** (no crear etiquetas casi duplicadas).
- Documenta en los comentarios de los flujos cualquier decisión importante.
- Revisa periódicamente el historial para detectar errores o usos indebidos.

---

### 8. Soporte

Si encuentras errores en el sistema o necesitas nuevas funcionalidades,
comunícate con el responsable técnico del proyecto y adjunta, si es posible:

- Capturas de pantalla del problema.
- Mensajes de error mostrados.
- Pasos que realizaste antes de que apareciera el error.
