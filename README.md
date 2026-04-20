# mvc-productos

Aplicación Java Web desarrollada con el patrón MVC para gestionar productos en memoria. El servlet actúa como controlador, el servicio encapsula la lógica de negocio, el DAO mantiene el listado de productos, y las vistas JSP usan EL/JSTL sin scriptlets.

## Descripción del proyecto

La aplicación permite listar, crear, editar y eliminar productos desde una interfaz web. Los datos se almacenan en memoria mediante un DAO singleton, por lo que no se necesita base de datos.

## Prerrequisitos

- Java 17 o superior para ejecutar Tomcat 11.
- Maven 3.8 o superior.
- Apache Tomcat 11.x.

## Estructura principal

- `src/main/java/com/universidad/mvc/model/Producto.java`: entidad del dominio.
- `src/main/java/com/universidad/mvc/model/ProductoDAO.java`: persistencia en memoria.
- `src/main/java/com/universidad/mvc/service/ProductoService.java`: reglas de negocio y validación.
- `src/main/java/com/universidad/mvc/controller/ProductoServlet.java`: controlador MVC.
- `src/main/webapp/WEB-INF/views/lista.jsp`: listado de productos.
- `src/main/webapp/WEB-INF/views/formulario.jsp`: formulario de alta y edición.
- `src/main/webapp/WEB-INF/web.xml`: configuración base de la aplicación.
- `capturas/`: evidencias de los checkpoints del laboratorio.

## Instrucciones de ejecución

1. Compilar el proyecto desde la raíz del repositorio:

   ```bash
   mvn clean package
   ```

2. Copiar el WAR generado a la carpeta `webapps` de Tomcat 11.

3. Iniciar Tomcat 11.

4. Abrir la aplicación en el navegador en la siguiente URL:

   ```text
   http://localhost:8080/mvc-productos/productos
   ```

## Funcionalidades implementadas

- Listado inicial con 3 productos precargados.
- Registro de nuevos productos con redirección POST-GET.
- Edición de productos existentes con precarga del formulario.
- Eliminación con confirmación del navegador.
- Mensajes de éxito después de guardar, actualizar y eliminar.
- Manejo de vista JSP con EL y JSTL.

## Capturas de pantalla

### 1. Lista inicial con productos precargados

![Lista inicial](capturas/01-lista-inicial.png)

### 2. Nuevo producto y redirección POST-GET

![Nuevo producto y redirect](capturas/02-nuevo-producto-redirect.png)

### 3. Edición guardada con persistencia del cambio

![Edición guardada](capturas/03-edicion-guardada.png)

### 4. Confirmación de eliminación

![Confirmación de eliminar](capturas/04-confirmacion-eliminar.png)

### 5. Producto eliminado de la lista

![Producto eliminado](capturas/05-producto-eliminado.png)

## Comprobación de progreso por commits

El repositorio incluye más de 3 commits descriptivos que reflejan el avance del desarrollo:

1. `0530486` - Agregar archivos iniciales del proyecto MVC para gestión de productos
2. `2ff512d` - Implement product model, DAO, and service layers
3. `b274f6d` - Add product servlet and JSP views
4. `94e246e` - Commit pending workspace changes

## Notas técnicas

- El proyecto está configurado con Jakarta EE para Tomcat 11.
- `ProductoServlet` delega al servicio y no contiene lógica de negocio.
- Las JSP no usan scriptlets.
- El almacenamiento es en memoria, por lo que los cambios se reinician al reiniciar el servidor.