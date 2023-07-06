# Wiki de Registro Persona

¡Bienvenido a la Wiki de Registro Persona!

## Descripcion del Proyecto
El proyecto de registrar personas es una aplicación de escritorio en Python que permite almacenar y gestionar la información de trabajadores en una base de datos. El objetivo principal es crear un registro centralizado de manera confiable, para el control y gestión eficiente del personal en una empresa. 

## Métodos de manejo 
El código define varios métodos específicos que se ejecutan, como hacer clic en un botón. Estos realizan tareas como cambiar la sección visible de la interfaz, agregar un nuevo empleado, actualizar un empleado existente, buscar un empleado para actualizar o eliminar de la base de datos.

## Estructura del proyecto
El proyecto está estructurado en diferentes paquetes y clases. A continuación se muestra:

### Clase Empleado
La clase `Empleado` tiene los siguientes métodos y atributos:

```python
class Empleado:
    def __init__(self, nombre, apellido, dni, cuit, categoria, sueldo):
        # Constructor de la clase Empleado que recibe los atributos del empleado
        self._nombre = nombre
        self._apellido = apellido
        self._dni = dni
        self._cuit = cuit
        self._categoria = categoria
        self._sueldo = sueldo
```
- Atributos:
   - `_nombre`: Almacena el nombre del empleado.
   - `_apellido`: Almacena el apellido del empleado.
   - `_ dni`: Almacena el número de DNI del empleado.
   - `_ cuit`: Almacena el número de CUIT del empleado.
   - `_ categoria`: Almacena la categoría del empleado.
   - `_ sueldo`: Almacena el sueldo del empleado.

- Metodos:
   - `__init__(nombre, apellido, dni, cuit, categoria, sueldo)`: Constructor de la clase Empleado que recibe los atributos del empleado y los asigna a los respectivos atributos de la clase.
   - `__str__()`: Retorna una representación en forma de cadena del objeto Empleado, mostrando los atributos del empleado.
   - nombre: Propiedad (getter y setter) para acceder al nombre del empleado.
   - `validar_nombre(nombre)`: Método estático que valida que el nombre sea una cadena de texto.
   - apellido: Propiedad (getter y setter) para acceder al apellido del empleado.
   - `validar_apellido(apellido)`: Método estático que valida que el apellido sea una cadena de texto.
   - dni: Propiedad (getter y setter) para acceder al número de DNI del empleado.
   - ` validar_dni(dni)`: Método estático que valida que el DNI sea un número entero.
   - cuit: Propiedad (getter y setter) para acceder al número de CUIT del empleado.
   - categoria: Propiedad (getter y setter) para acceder a la categoría del empleado.
   - sueldo: Propiedad (getter y setter) para acceder al sueldo del empleado.
   - `validar_sueldo(sueldo)`: Método estático que valida que el sueldo sea un número.

### Clase Conexion 
La clase `Conexion` se utiliza para administrar la conexión a la base de datos utilizando un pool de conexiones.

```python
class Conexion:
    _DATABASE = 'root'  # Nombre de la base de datos
    _USERNAME = 'root'  # Nombre de usuario de la base de datos
    _PASSWORD = 'root'  # Contraseña de la base de datos
    _DB_PORT = '5432'  # Puerto de la base de datos
    _HOST = '127.0.0.1'  # Host de la base de datos
    _MIN_CON = 1
    _MAX_CON = 5
    _pool = None
```
- Atributos:
  - `_DATABASE`: Nombre de la base de datos.
  - `_USERNAME`: Nombre de usuario de la base de datos.
  - `_PASSWORD`: Contraseña de la base de datos.
  - `_DB_PORT`: Puerto de la base de datos.
  - `_HOST`: Host de la base de datos.
  - `_MIN_CON`: Número mínimo de conexiones en el pool.
  - `_MAX_CON`: Número máximo de conexiones en el pool.
  - `_pool`: Pool de conexiones.

- Metodos:
  - `_obtenerConexion()`: Método de clase que devuelve una conexión del pool de conexiones.
  - `_obtenerCursor()`: La implementación de este método está pendiente en el código proporcionado.
  - `_obtenerPool()`: Método de clase que devuelve el pool de conexiones existente o crea uno nuevo si no existe.
  - `_liberarConexion(conexion)`: Método de clase que libera una conexión y la devuelve al pool.
  - `_cerrarConexion()`: Método de clase que cierra todas las conexiones en el pool.