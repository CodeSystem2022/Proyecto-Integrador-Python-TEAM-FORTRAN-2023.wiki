# Wiki de Registro Persona

¡Bienvenido a la Wiki de Registro Persona!

## Descripcion del Proyecto
El proyecto de registrar personas es una aplicación de escritorio en Python que permite almacenar y gestionar la información de trabajadores en una base de datos. El objetivo principal es crear un registro centralizado de manera confiable, para el control y gestión eficiente del personal en una empresa. 

## Métodos de manejo 
El código define varios métodos específicos que se ejecutan, como hacer clic en un botón. Estos realizan tareas como cambiar la sección visible de la interfaz, agregar un nuevo empleado, actualizar un empleado existente, buscar un empleado para actualizar o eliminar de la base de datos.

## Uso de la Aplicación
Al ejecutar la aplicación, se mostrará una ventana con una interfaz gráfica que permite realizar las siguientes acciones:

### Mostrar empleados 
Al hacer clic en el botón "Datos", se muestra una tabla con los empleados existentes en la base de datos.

### Registrar empleado
Al hacer clic en el botón "Registrar", se cambia a la sección de registro donde se pueden ingresar los datos de un nuevo empleado y agregarlo a la base de datos al hacer clic en el botón "Agregar".

### Actualizar empleado
Al hacer clic en el botón "Actualizar", se cambia a la sección de actualización donde se puede buscar un empleado por su DNI y actualizar sus datos. Al hacer clic en el botón "Actualizar Tabla", se actualiza la tabla con los nuevos datos del empleado.

### Eliminar empleado
Al hacer clic en el botón "Eliminar", se cambia a la sección de eliminación

# Estructura del proyecto
## Login
### main.py

La clase `WelcomeScreen` hereda de `QMainWindow` y `Ui_MainWindow`. Es la clase principal que representa la pantalla de bienvenida de la aplicación. En su constructor `__init__`, carga la interfaz de usuario desde el archivo `login.ui` utilizando el método `setupUi`.

La clase `Gui_access` también hereda de `QMainWindow` y `Ui_MainWindowMsj`. Representa la ventana de acceso después de que el usuario haya iniciado sesión correctamente. Al igual que `WelcomeScreen`, carga la interfaz de usuario desde el archivo `msjIngresoAlMenuGUI.ui`.

### loginGUI.py
La clase `Ui_MainWindow` es generada automáticamente por el generador de código PyQt5 UI cuando se lee el archivo `.ui`. Contiene el diseño de la interfaz de usuario para la ventana de inicio de sesión.

En ambas clases, se conectan los botones `pushButton` y `pushButton_2` a los métodos correspondientes. Por ejemplo, en `WelcomeScreen`, el botón de inicio de sesión está conectado al método `gui_login`, que valida los datos ingresados y muestra la ventana de acceso si los datos son correctos.

### login.ui
El archivo `login.ui` contiene la descripción de la interfaz de usuario en formato XML generado por el diseñador de PyQt5. Define los elementos visuales como etiquetas, botones y campos de texto, así como las propiedades de estilo y diseño.


## menuOpciones.py

El código muestra una aplicación de interfaz gráfica de usuario (GUI) utilizando PyQt6. Está compuesto por dos partes: la clase `Ui_iniciar` y la clase `Ui_Form`, que corresponde al archivo "menuOpciones.ui".

### Clase `Ui_iniciar`**
- La clase `Ui_iniciar` hereda de `QWidget` y representa la interfaz gráfica principal de la aplicación.
- En el método `__init__`, se inicializa la interfaz llamando al método `setupUi` de la clase `Ui_Form` para configurar los elementos de la interfaz definidos en el archivo "menuOpciones.ui".
- Se conectan los botones de la interfaz a sus respectivas funciones utilizando el método `connect`.
- Los métodos `abrir_registro`, `registrar`, `categoria`, `estadistica` y `salir` definen las acciones que se ejecutan al hacer clic en los botones correspondientes.
- Finalmente, se crea una instancia de `QApplication`, se crea una instancia de `Ui_iniciar` y se ejecuta la aplicación.
## menuOpcionesGUI.py
### Clase `Ui_Form`**
- La clase `Ui_Form` define la interfaz gráfica de usuario utilizando el código generado por el generador de código PyQt6 UI para el archivo "menuOpciones.ui".
- En el método `setupUi`, se configuran los elementos de la interfaz, como el tamaño del formulario, la imagen de fondo, los botones y las etiquetas.
- El método `retranslateUi` se utiliza para establecer los textos de los elementos de la interfaz en el idioma correcto.

Aquí tienes un ejemplo de cómo podría ser la estructura de la wiki para el código que proporcionaste:

# registroPersona.py

La aplicación de Registro de Personas permite mostrar, registrar, actualizar y eliminar empleados en una base de datos. La interfaz de usuario está diseñada utilizando PyQt6.

### Clase `Iniciar`

La clase `Iniciar` hereda de `QMainWindow` y se encarga de administrar la interfaz de usuario y las interacciones del usuario con los diferentes componentes.

### Atributos

- `ventana`: Almacena la instancia actual de la ventana principal.

### Métodos

- `__init__()`: Constructor de la clase `Iniciar` que configura la interfaz de usuario y establece las conexiones de los eventos de los botones.
- `seccionMostrarBaseDatos()`: Cambia la página actual de la interfaz a la sección de mostrar la base de datos.
- `seccionRegistrar()`: Cambia la página actual de la interfaz a la sección de registro.
- `seccionActualizar()`: Cambia la página actual de la interfaz a la sección de actualización.
- `seccionEliminar()`: Cambia la página actual de la interfaz a la sección de eliminación.
- `seccionMenu()`: Cierra la ventana actual y muestra el menú principal.
- `agregarEmpleado()`: Obtiene los datos ingresados por el usuario en la sección de registro y crea un objeto `Empleado` para agregarlo a la base de datos.
- `actualizarEmpleado()`: Obtiene los datos ingresados por el usuario en la sección de actualización y crea un objeto `Empleado` para actualizar los datos en la base de datos.
- `buscarActualizarEmpleado()`: Obtiene el DNI ingresado por el usuario en la sección de actualización, busca al empleado correspondiente en la base de datos y muestra sus datos en los campos correspondientes.
- `buscarEliminarEmpleado()`: Obtiene el DNI ingresado por el usuario en la sección de eliminación, busca al empleado correspondiente en la base de datos y muestra sus datos en una tabla.
- `botonEliminarEmpleado()`: Obtiene los datos del empleado seleccionado en la tabla de eliminación y crea un objeto `Empleado` para eliminarlo de la base de datos.

# Recibo.py
### Clase `ReciboSueldo`
Es una ventana de la aplicación que muestra un recibo de sueldo. Hereda de `QWidget` y se encarga de mostrar los datos relacionados con el recibo de sueldo en una interfaz gráfica.

### Atributos
En el constructor `__init__`, se configuran los atributos de la ventana, como el título, la geometría y el diseño del layout. Se crean instancias de etiquetas (`QLabel`) para mostrar los diferentes datos del recibo, y se agrega un botón (`QPushButton`) para obtener el recibo.

### Métodos
El método `obtener_recibo` es el encargado de generar el recibo de sueldo y mostrarlo en la ventana. En este método, se realizan los cálculos correspondientes para determinar los conceptos remunerativos y deducciones del recibo. Luego, se construyen las cadenas de texto con los datos del recibo y se actualizan las etiquetas correspondientes para mostrar los datos generados.

# formulario.py
La clase `Formulario` hereda de `QMainWindow` y utiliza la interfaz gráfica definida en el archivo `formulario.ui` a través de la clase generada `Ui_MainWindowfrom`. En el constructor `__init__`, se configura la interfaz y se conecta el botón `bt_buscar` con la función `search_data()`.

La función `search_data()` se ejecuta cuando se hace clic en el botón "Buscar". Obtiene el DNI ingresado en el campo de texto `in_dni` y utiliza el `EmpleadoDao` para buscar un empleado con ese DNI. Si se encuentra el empleado, se obtienen sus datos y se crea una instancia de `ReciboSueldo` con esos datos. Luego, se muestra la ventana del recibo de sueldo. Si no se encuentra el empleado, se muestra un mensaje de error utilizando `QMessageBox.warning()`.

# conexion.py

La clase `Conexion` es una implementación que permite establecer y administrar conexiones a una base de datos PostgreSQL utilizando la biblioteca `psycopg2`. Proporciona métodos para obtener conexiones, cursores y administrar un pool de conexiones.

## Atributos:

- `_DATABASE`: Nombre de la base de datos a la que se desea conectar.
- `_USERNAME`: Nombre de usuario para autenticarse en la base de datos.
- `_PASSWORD`: Contraseña del usuario para autenticarse en la base de datos.
- `_DB_PORT`: Puerto en el que se encuentra el servidor de la base de datos (por defecto, 5432 para PostgreSQL).
- `_MIN_CON`: Número mínimo de conexiones en el pool.
- `_MAX_CON`: Número máximo de conexiones en el pool.
- `_pool`: Pool de conexiones que se utilizará para obtener y liberar conexiones.

## Métodos:

### `obtenerConexion()`

Este método estático se utiliza para obtener una conexión del pool. Devuelve una conexión activa que se puede utilizar para interactuar con la base de datos. El método utiliza el pool de conexiones interno y obtiene una conexión disponible.

### `obtenerCursor()`

Este método estático se utiliza para obtener un cursor a partir de una conexión. Un cursor se utiliza para ejecutar consultas y recuperar resultados de la base de datos. Este método aún no está implementado en el código proporcionado y podría ser necesario agregar su implementación.

### `obtenerPool()`

Este método estático se utiliza para obtener el pool de conexiones. Si el pool no existe, crea uno nuevo utilizando los parámetros de conexión configurados en la clase. Utiliza la biblioteca `psycopg2` para crear el pool de conexiones mediante la clase `SimpleConnectionPool`. El método retorna el pool de conexiones creado o existente.

### `liberarConexion(conexion)`

Este método estático se utiliza para liberar una conexión devolviéndola al pool. Recibe como parámetro la conexión que se desea liberar y la devuelve al pool para que pueda ser reutilizada por otras partes del código.

### `cerrarConexion()`

Este método estático se utiliza para cerrar todas las conexiones en el pool y liberar los recursos asociados. Se recomienda llamar a este método al finalizar el programa o cuando ya no se necesite utilizar más conexiones.

# cursor_del_pool.py
La clase `CursorDelPool` es una implementación que permite utilizar un cursor dentro de un contexto `with` utilizando una conexión obtenida del pool de conexiones de la clase `Conexion`. Proporciona un manejo adecuado de la transacción y la liberación de recursos.

## Atributos

- `_conexion`: Almacena la conexión obtenida del pool.
- `_cursor`: Almacena el cursor asociado a la conexión.

## Métodos 

### `__enter__()`

Este método es invocado al comienzo del bloque `with` y se encarga de establecer la conexión y el cursor. Dentro de este método, se obtiene una conexión del pool utilizando la clase `Conexion.obtenerConexion()`. Luego, se crea un cursor asociado a esa conexión y se devuelve el cursor para ser utilizado en el bloque `with`.

### `__exit__(tipo_excepcion, valor_excepcion, detalle_excepcion)`

Este método es invocado al finalizar el bloque `with` y se encarga de manejar la finalización de la transacción y la liberación de recursos. Recibe tres parámetros que contienen información sobre alguna excepción que pudo ocurrir dentro del bloque `with`: `tipo_excepcion`, `valor_excepcion` y `detalle_excepcion`.

Dentro de este método, se realiza lo siguiente:

- Si hay una excepción (`valor_excepcion` no es `None`), se realiza un rollback en la conexión para deshacer los cambios realizados en la transacción.
- Si no hay excepción, se realiza un commit en la conexión para confirmar los cambios realizados en la transacción.
- Se cierra el cursor.
- Se libera la conexión devolviéndola al pool utilizando `Conexion.liberarConexion()`.


# database
## La clase `Empleado` 
Representa un objeto que contiene información y funcionalidades relacionadas con un empleado. Tiene atributos como nombre, apellido, DNI, CUIT, categoría y sueldo. Además, proporciona métodos para validar y manipular estos atributos.

## Atributos

- `_nombre`: Nombre del empleado.
- `_apellido`: Apellido del empleado.
- `_dni`: Documento Nacional de Identidad (DNI) del empleado.
- `_cuit`: Clave Única de Identificación Tributaria (CUIT) del empleado.
- `_categoria`: Categoría o posición del empleado.
- `_sueldo`: Sueldo del empleado.

## Métodos 

### `__init__(nombre, apellido, dni, cuit, categoria, sueldo)`

El método `__init__` es el constructor de la clase `Empleado`. Recibe los atributos del empleado y los asigna a los correspondientes atributos de la instancia.

### `__str__()`

Este método retorna una representación en forma de cadena del objeto `Empleado`. Devuelve una cadena con el nombre, apellido, DNI, CUIT, categoría y sueldo del empleado.

### Métodos Getter y Setter

La clase `Empleado` implementa métodos getter y setter para cada atributo. Estos métodos permiten acceder y modificar los valores de los atributos de manera controlada.

### Métodos de validación

La clase `Empleado` también proporciona métodos estáticos de validación para cada atributo. Estos métodos verifican si el valor pasado como argumento cumple con ciertas condiciones. Si no se cumple alguna de estas condiciones, se lanza una excepción `ValueError` con un mensaje descriptivo.

