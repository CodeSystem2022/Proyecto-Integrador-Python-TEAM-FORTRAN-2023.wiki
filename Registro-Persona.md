# Wiki de Registro Persona

¡Bienvenido a la Wiki de Registro Persona!

## Descripcion del Proyecto
El proyecto de registrar personas es una aplicación de escritorio en Python que permite almacenar y gestionar la información de trabajadores en una base de datos. El objetivo principal es crear un registro centralizado de manera confiable, para el control y gestión eficiente del personal en una empresa. 

## Métodos de manejo 
El código define varios métodos específicos que se ejecutan, como hacer clic en un botón. Estos realizan tareas como cambiar la sección visible de la interfaz, agregar un nuevo empleado, actualizar un empleado existente, buscar un empleado para actualizar o eliminar de la base de datos.

## Estructura del proyecto
### menuOpciones.py

El código muestra una aplicación de interfaz gráfica de usuario (GUI) utilizando PyQt6. Está compuesto por dos partes: la clase `Ui_iniciar` y la clase `Ui_Form`, que corresponde al archivo "menuOpciones.ui".

**Clase `Ui_iniciar`**
- La clase `Ui_iniciar` hereda de `QWidget` y representa la interfaz gráfica principal de la aplicación.
- En el método `__init__`, se inicializa la interfaz llamando al método `setupUi` de la clase `Ui_Form` para configurar los elementos de la interfaz definidos en el archivo "menuOpciones.ui".
- Se conectan los botones de la interfaz a sus respectivas funciones utilizando el método `connect`.
- Los métodos `abrir_registro`, `registrar`, `categoria`, `estadistica` y `salir` definen las acciones que se ejecutan al hacer clic en los botones correspondientes.
- Finalmente, se crea una instancia de `QApplication`, se crea una instancia de `Ui_iniciar` y se ejecuta la aplicación.
### menuOpcionesGUI.py
**Clase `Ui_Form`**
- La clase `Ui_Form` define la interfaz gráfica de usuario utilizando el código generado por el generador de código PyQt6 UI para el archivo "menuOpciones.ui".
- En el método `setupUi`, se configuran los elementos de la interfaz, como el tamaño del formulario, la imagen de fondo, los botones y las etiquetas.
- El método `retranslateUi` se utiliza para establecer los textos de los elementos de la interfaz en el idioma correcto.

En resumen, el código muestra una interfaz gráfica de usuario con varios botones y etiquetas que permiten al usuario realizar diferentes acciones, como registrar personal, ver estadísticas y salir de la aplicación.

