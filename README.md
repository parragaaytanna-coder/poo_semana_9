# Sistema de Gestión de Restaurante

**Estudiante:** Aytanna Scarleth Párraga Lobato
**Materia:** Programación Orientada a Objetos  

---

## Descripción del Sistema

El **Sistema de Gestión de Restaurante** es una aplicación de consola desarrollada en Python que permite administrar los productos de la carta, los usuarios registrados y las categorías de un restaurante. El sistema implementa principios de la Programación Orientada a Objetos (POO), encapsulamiento mediante propiedades (`@property`) y validación estricta de tipos de datos.

---

## Estructura del Proyecto

```text
restaurante_app/
├── modelos/
│   ├── __init__.py
│   ├── producto.py
│   └── usuario.py
├── servicios/
│   ├── __init__.py
│   └── restaurante.py
├── main.py
└── README.md


Responsabilidad de los Componentes
modelos/producto.py (Producto): Clase que representa un producto del menú. Define las propiedades encapsuladas (codigo, nombre, categoria, precio) con sus respectivos setters de validación.

modelos/usuario.py (Usuario): Clase que representa un cliente o usuario del restaurante. Almacena y valida las propiedades encapsuladas (identificacion, nombre, correo).

servicios/restaurante.py (Restaurante): Clase encargada de la lógica de negocio. Mantiene las colecciones de datos e implementa operaciones CRUD (Crear, Buscar, Actualizar, Eliminar, Listar) para productos y usuarios.

main.py: Punto de entrada de la aplicación. Maneja la interfaz del menú interactivo en consola, la lectura de entradas del usuario y la captura de excepciones (ValueError).



Uso de Estructuras de Datos (list, tuple, dict, set)
En la aplicación se utilizaron las estructuras de datos nativas de Python según la necesidad del problema:

list (Listas): Se emplearon para almacenar las colecciones principales de productos (self._productos = []) y usuarios (self._usuarios = []) en la clase Restaurante. Se eligieron porque permiten mantener un orden dinámico e iterar fácilmente sobre los elementos.

tuple (Tuplas): Se utilizó para definir las opciones inmutables del menú interactivo en main.py (OPCIONES_MENU). Al ser inmutable, garantiza que la estructura básica del menú no se modifique por accidente durante la ejecución.

dict (Diccionarios): Se utilizó dentro de main.py para mapear las entradas del usuario (como "1", "2", etc.) con sus respectivas funciones asociadas (opciones = {"1": registrar_producto, ...}). Esto permite seleccionar y ejecutar la acción del menú de forma limpia y directa.

set (Conjuntos): Se empleó en el método obtener_categorias_unicas() mediante una comprensión de conjuntos ({p.categoria for p.producto in self._productos}). Se utilizó porque elimina automáticamente elementos duplicados, garantizando la obtención de categorías únicas.


Instrucciones para Ejecutar el Programa
Abre la terminal o consola de comandos en tu equipo.
Navega hasta la carpeta raíz del proyecto donde se encuentra main.py:
cd c:\Users\Admin\Downloads\poo_semana_9
Ejecuta el programa con el siguiente comando:
python main.py



Reflexión: Importancia de Seleccionar una Estructura de Datos Adecuada
Seleccionar la estructura de datos correcta es fundamental para el rendimiento, legibilidad y mantenibilidad de un software. Usar una lista cuando necesitamos mantener un orden secuencial, un conjunto (set) cuando requerimos valores únicos sin duplicados, o un diccionario (dict) para acceso rápido por clave reduce la complejidad del código y evita procesamientos innecesarios. Un diseño adecuado de las estructuras optimiza la memoria y el tiempo de ejecución, facilitando además la escalabilidad del sistema ante requerimientos futuros.