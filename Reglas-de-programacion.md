# 1. Reglas Generales

- ### **Seguir el Estándar PSR-12:** 

Todo el código PHP debe cumplir con el estándar de codificación [PSR-12 (Extended Coding Style). Esto asegura un estilo de código uniforme en todo el proyecto.

- ### **Idioma Inglés para el Código:** 

Nombres de variables, métodos, clases, comentarios y nombres de columnas en la base de datos deben estar en inglés para mantener un estándar internacional y facilitar la colaboración.

- ### **Configuración a través del .env:** 

Toda configuración sensible o específica del entorno (credenciales de base de datos, claves de API, URLs de servicios) debe gestionarse exclusivamente a través del archivo .env. Nunca se deben "hardcodear" estos valores en el código.

- ### **Inyección de Dependencias:** 

Se debe favorecer la inyección de dependencias en los constructores o métodos de los controladores para resolver clases y servicios, en lugar de instanciarlos manualmente. Esto promueve un código desacoplado y fácil de probar.

***

# 2. Reglas para Rutas 

- ### **Toda Ruta debe usar un Controlador:** 

Las rutas definidas en web.php deben invocar un método de un controlador.

- **Convención del Proyecto:**

Se utiliza la sintaxis de cadena de texto para referenciar al controlador y su método.
Ejemplo: Route::get('/products', '\App\Http\Controllers\ProductController@index');

<br>

- ### **Nombrar Todas las Rutas:** 

Cada ruta debe tener un nombre único y descriptivo utilizando el método name(). Esto es crucial para generar URLs de forma segura en vistas y redirecciones.

- **Convención del Proyecto:** Los nombres siguen el patrón recurso.accion (ej. product.index) o prefijo.recurso.accion para las rutas de administración (ej. admin.product.create).

- ### **Organización de las Rutas en Grupos:**

Para mantener el código ordenado y seguro, organizamos las rutas en dos grupos principales:

_Grupo de Autenticación (auth):_ Contiene todas las páginas que solo un usuario que ha iniciado sesión puede ver, como su carrito de compras o su historial de pedidos.

_Grupo de Administración (admin):_ Contiene todas las páginas y funciones exclusivas para los administradores. Este grupo especial asegura que solo los administradores puedan acceder a ellas y, además, hace que todas sus URLs comiencen con /admin/.

***

# 3. Reglas para Controladores

- ### **Controladores "Delgados" (Thin Controllers):** 

La responsabilidad del controlador es recibir la petición (Request) y devolver una respuesta (Response). La lógica de negocio compleja (cálculos, procesamiento de datos, etc.) debe delegarse a los Modelos.

- ### **Prohibido echo, print o dd() en Producción:**

 Nunca se debe imprimir salida directamente desde un controlador. La comunicación con el cliente se realiza exclusivamente retornando una Vista, una respuesta JSON o una Redirección.


- ### **Validación en Form Requests:** 

Toda la validación de los datos de entrada debe realizarse en clases FormRequest dedicadas, no directamente en el método del controlador. Esto mantiene los controladores limpios y la lógica de validación reutilizable.
Ejemplo: public function store(StoreProductRequest $request)

- ### **Estilo de Nombramiento:**

Todos los archivos de controladores, Middleware y Request deben usar PascalCase.

***

# 4. Reglas para Modelos

- ### **Lógica de Negocio en el Modelo:**

Los modelos son el lugar para la lógica de negocio y la interacción con la base de datos. Esto incluye la definición de relaciones (Eloquent Relationships), y scopes de consulta (Query Scopes).

- ### **Asignación Masiva Segura (Mass Assignment):** 

Se debe definir explícitamente la propiedad $fillable en cada modelo para protegerse contra vulnerabilidades de asignación masiva.

- ### **Nombres en Singular:** 

El nombre de la clase del modelo debe ser en singular (ej. Product), y la tabla de la base de datos asociada debe ser el plural en minúsculas y con guiones bajos (ej. products).

***

# 5. Reglas para Vistas

- ### **Toda Vista debe ser Blade:**

Todas las plantillas de la interfaz de usuario deben utilizar el motor de plantillas Blade (.blade.php) para aprovechar sus directivas, herencia y componentes.

- ### **Toda Vista debe Extender un Layout:** 

Cada página debe extender de una plantilla de layout principal (como layouts.app) para garantizar una estructura y apariencia consistentes (DRY - Don't Repeat Yourself).
Ejemplo: @extends('layouts.app')

- ### **Prohibido Código PHP Crudo:** 

No se deben usar las etiquetas <?php ... ?> dentro de las vistas Blade. Toda la lógica debe manejarse a través de las directivas de Blade (@if, @foreach, {{ $variable }}, etc.).

- ### **Escapar Salida por Defecto:** 

Siempre se debe usar la sintaxis de doble llave {{ $variable }} para imprimir datos. Esto escapa automáticamente la salida y previene ataques XSS (Cross-Site Scripting).

- ### **Nombramiento de Archivos:**

Todos los archivos de vistas deben estar escritos en minúscula.

***

# 6. Reglas para la Base de Datos

- ### **La Estructura de la Base de Datos se Define en las Migraciones:** 

Toda la estructura de la base de datos (tablas, columnas, tipos de datos) está definida en los archivos de migración iniciales que se encuentran en la carpeta migrations. Estos archivos son la "única fuente de verdad" para el esquema de la base de datos.

- ### **Modificaciones de Esquema con migrate:fresh:** 

Durante la fase de desarrollo, si se necesita añadir, modificar o eliminar una columna, la práctica del proyecto es:

a. Editar directamente el archivo de migración original correspondiente a la tabla.
b. Ejecutar el comando php artisan migrate:fresh.
c. Este comando borra toda la base de datos y la reconstruye desde cero según las migraciones actualizadas.

Importante: Esta estrategia es eficiente mientras no haya datos de producción que preservar. Permite mantener los archivos de migración limpios y actualizados.

- ### **Consultas Seguras con Eloquent o Query Builder:** 

Todas las interacciones con la base de datos (leer, insertar, actualizar, borrar datos) deben realizarse exclusivamente a través del ORM Eloquent o del Query Builder de Laravel.

Justificación: Esto nos protege automáticamente contra ataques de inyección SQL, ya que Laravel se encarga de sanitizar los datos. Se prohíbe el uso de consultas SQL crudas (como DB::raw()).