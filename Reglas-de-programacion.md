# Reglas de Programación — Huellitas
 
**Huellitas** sigue una arquitectura clara y consistente. Estas son las reglas **OBLIGATORIAS** que nadie puede saltarse.
 
---
 
## Índice
 
1. [Reglas Generales](#1-reglas-generales)
2. [Reglas para Controladores](#2-reglas-para-controladores)
3. [Reglas para Modelos](#3-reglas-para-modelos)
4. [Reglas para Vistas](#4-reglas-para-vistas)
5. [Reglas para Rutas](#5-reglas-para-rutas)
6. [Form Requests (Validaciones)](#6-form-requests-validaciones)
7. [Migrations (Base de Datos)](#7-migrations-base-de-datos)
8. [Convenciones Generales](#8-convenciones-generales)
9. [Checklist Antes de Commit](#-checklist-antes-de-commit)
10. [Violaciones Automáticas](#-violaciones-automáticas-rechazo-inmediato)
---
 
## Principios Fundamentales
 
| # | Regla |
|---|---|
| 1 | **Los controladores coordinan, no piensan** — Solo reciben la request, piden datos, preparan `$viewData` y retornan la vista |
| 2 | **Los modelos hablan con getters/setters** — Nunca acceso directo: `$pet->getName()`, jamás `$pet->name` |
| 3 | **La validación vive en Form Requests** — Nunca en controladores |
| 4 | **Todas las vistas reciben `$viewData`** — Un array limpio con todo lo que la vista necesita |
| 5 | **Tipado en todo** — Variables, retornos, parámetros, sin excepción |
| 6 | **Ejecuta `./vendor/bin/pint` antes de cada commit** — PR sin esto = rechazo automático |
 
---
 
---
 
## 1. Reglas Generales
 
---
 
### 1.1 Seguir el estándar PSR-12
 
Todo el código PHP debe cumplir con el estándar de codificación [PSR-12 (Extended Coding Style)](https://www.php-fig.org/psr/psr-12/). Esto asegura un estilo de código uniforme en todo el proyecto.
 
> 💡 Ejecutar `./vendor/bin/pint` desde la raíz del proyecto aplica PSR-12 automáticamente.
 
---
 
### 1.2 Idioma inglés para el código
 
Nombres de variables, métodos, clases, comentarios y nombres de columnas en la base de datos deben estar en **inglés**, para mantener un estándar internacional y facilitar la colaboración.
 
❌ **Incorrecto:**
```php
$mascota = Pet::find($id);
public function obtenerNombre(): string { }
```
 
✅ **Correcto:**
```php
$pet = Pet::find($id);
public function getName(): string { }
```
 
---
 
### 1.3 Configuración a través del `.env`
 
Toda configuración sensible o específica del entorno (credenciales de base de datos, claves de API, URLs de servicios) debe gestionarse **exclusivamente** a través del archivo `.env`. Nunca se deben "hardcodear" estos valores en el código.
 
❌ **Prohibido:**
```php
$db = new Connection('mysql', 'root', 'password123', 'huellitas_db');
$apiKey = 'sk-abc123xyz';
```
 
✅ **Correcto:**
```php
$apiKey = env('PAYMENT_API_KEY');
// O mejor aún, a través de config():
$apiKey = config('services.payment.key');
```
 
---
 
### 1.4 Inyección de dependencias
 
Se debe favorecer la **inyección de dependencias** en los constructores o métodos de los controladores para resolver clases y servicios, en lugar de instanciarlos manualmente. Esto promueve un código desacoplado y fácil de probar.
 
❌ **Incorrecto:**
```php
public function save(Request $request): RedirectResponse
{
    $mailer = new MailService(); // Instanciación manual
    $mailer->send($request->input('email'));
}
```
 
✅ **Correcto:**
```php
public function __construct(private readonly MailService $mailer) {}
 
public function save(SavePetRequest $request): RedirectResponse
{
    $this->mailer->send($request->validated()['email']);
}
```
 
---
 
## 2. Reglas para Controladores
 
Los controladores son **simples**. Su único trabajo es coordinar: reciben la petición, consultan lo necesario, preparan los datos y devuelven la vista. La lógica de negocio no les pertenece.
 
---
 
### 1.1 Usa `$viewData`
 
Todo lo que la vista necesita va dentro de un array `$viewData`. Ni más, ni menos.
 
❌ **Incorrecto:**
```php
public function index(): View
{
    $pets = Pet::all();
    return view('pet.index', ['pets' => $pets]);
}
```
 
✅ **Correcto:**
```php
public function index(): View
{
    $viewData = [];
    $viewData['title'] = 'Mascotas en adopción';
    $viewData['pets'] = Pet::all();
 
    return view('pet.index')->with('viewData', $viewData);
}
```
 
> 💡 **¿Por qué?** Porque la vista sabe que todo llega en `$viewData`. No hay sorpresas, no hay variables sueltas.
 
---
 
### 1.2 La validación va en Form Requests, no aquí
 
El controlador no valida. Punto.
 
❌ **Prohibido:**
```php
public function save(Request $request): RedirectResponse
{
    $validated = $request->validate([
        'name' => 'required',
        'species' => 'required',
    ]);
}
```
 
✅ **Correcto:**
```php
public function save(SavePetRequest $request): RedirectResponse
{
    $validatedData = $request->validated();
    // Los datos ya llegaron validados, úsalos directamente
}
```
 
---
 
### 1.3 Accede a modelos solo con getters
 
Nunca accedas directamente a una propiedad. Siempre usa el getter correspondiente.
 
❌ **Incorrecto:**
```php
$viewData['title'] = $pet->name; // Acceso directo — prohibido
```
 
✅ **Correcto:**
```php
$viewData['title'] = $pet->getName(); // A través del getter
```
 
---
 
### 1.4 Tipado en todo — siempre
 
Parámetros, retornos, variables. No hay excusas.
 
✅ **Correcto:**
```php
public function index(): View { }
public function show(int $id): View { }
public function save(SavePetRequest $request): RedirectResponse { }
public function update(UpdatePetRequest $request, int $id): RedirectResponse { }
```
 
❌ **Prohibido:**
```php
public function index() { }       // Sin tipo de retorno
public function show($id) { }     // Sin tipo en parámetro
```
 
---
 
### 1.5 Usa `findOrFail()` para buscar por ID
 
Si el registro no existe, Laravel retorna automáticamente un 404.
 
```php
public function show(int $id): View
{
    $pet = Pet::findOrFail($id); // Si no existe → 404 automático
 
    $viewData = [];
    $viewData['title'] = $pet->getName();
    $viewData['pet'] = $pet;
 
    return view('pet.show')->with('viewData', $viewData);
}
```
 
---
 
## 3. Reglas para Modelos
 
Los modelos representan las tablas de la base de datos. Todo acceso a sus atributos debe hacerse a través de getters y setters.
 
---
 
### 2.1 Getters y setters siempre — nunca acceso directo
 
❌ **Prohibido:**
```php
$pet->name = "Firulais";
$name = $pet->name;
```
 
✅ **Correcto:**
```php
// Getter
$name = $pet->getName();
 
// Setter
$pet->setName("Firulais");
```
 
> 📐 **El orden en que se declaran los getters y setters dentro del modelo debe seguir exactamente el orden definido en el diagrama de clases del proyecto.**
 
> ⚠️ **Excepción — `setId`:** Los modelos deben definir `getId()` pero **nunca `setId()`**. El identificador es autoincrementado por la base de datos y no debe modificarse manualmente.
 
**Estructura estándar:**
```php
// ✅ getId() SÍ se define
public function getId(): int
{
    return $this->attributes['id'];
}
 
// ❌ setId() NUNCA se define — el ID lo maneja la base de datos
 
public function getName(): string
{
    return $this->attributes['name'];
}
 
public function setName(string $name): void
{
    $this->attributes['name'] = $name;
}
```
 
---
 
### 2.2 Define `$fillable` siempre
 
Especifica explícitamente qué campos se pueden asignar en masa.
 
```php
class Pet extends Model
{
    protected $fillable = [
        'name',
        'species',
        'breed',
        'age',
        'description',
        'image',
        'status',
    ];
}
```
 
> 💡 **¿Por qué?** Sin `$fillable`, cualquier campo del formulario podría sobrescribir datos sensibles en la base de datos.
 
---
 
### 2.3 Documenta los atributos con PHPDoc
 
Ayuda a tus compañeros a entender qué contiene el modelo sin tener que revisar la migración.
 
> 📐 **El orden de los atributos en el PHPDoc debe seguir exactamente el orden en que fueron definidos en el diagrama de clases del proyecto.** Esto aplica también para los getters y setters (ver regla 2.1).
 
```php
/**
 * ATTRIBUTES - Pet
 * (orden según diagrama de clases)
 *
 * $this->attributes['name']        → Nombre de la mascota
 * $this->attributes['species']     → Especie (perro, gato, conejo...)
 * $this->attributes['breed']       → Raza
 * $this->attributes['age']         → Edad en años
 * $this->attributes['description'] → Descripción para adopción
 * $this->attributes['image']       → Ruta de la imagen
 * $this->attributes['status']      → Estado (disponible, adoptado, en proceso)
 */
class Pet extends Model
{
    // ...
}
```
 
---
 
### 2.4 Define relaciones como métodos públicos tipados
 
```php
public function shelter(): BelongsTo
{
    return $this->belongsTo(Shelter::class);
}
 
public function adoptionRequests(): HasMany
{
    return $this->hasMany(AdoptionRequest::class);
}
```
 
---
 
### 2.5 Usa `$casts` para conversión de tipos
 
```php
class Pet extends Model
{
    protected $casts = [
        'age'        => 'integer',
        'vaccinated' => 'boolean',
        'created_at' => 'datetime',
    ];
}
```
 
---
 
## 4. Reglas para Vistas
 
Las vistas muestran información al usuario. Todo llega a través de `$viewData`. No procesan datos, solo los presentan.
 
---
 
### 3.1 Toda vista extiende `layouts.app`
 
❌ **Incorrecto:**
```blade
<h1>Mascotas</h1>
<p>Lista de mascotas disponibles</p>
```
 
✅ **Correcto:**
```blade
@extends('layouts.app')
 
@section('title', $viewData['title'])
 
@section('content')
    <h1>Mascotas en adopción</h1>
    <p>Encuentra a tu compañero ideal</p>
@endsection
```
 
---
 
### 3.2 Todos los archivos son `.blade.php`
 
❌ **Incorrecto:**
- `pets.html`
- `pets.php`
✅ **Correcto:**
- `pets.blade.php`
---
 
### 3.3 Los datos llegan por `$viewData`
 
**Controlador:**
```php
$viewData = [];
$viewData['title'] = 'Mascotas en adopción';
$viewData['pets'] = Pet::all();
 
return view('pet.index')->with('viewData', $viewData);
```
 
**Vista:**
```blade
@extends('layouts.app')
 
@section('title', $viewData['title'])
 
@section('content')
    @foreach($viewData['pets'] as $pet)
        <p>{{ $pet->getName() }} — {{ $pet->getSpecies() }}</p>
    @endforeach
@endsection
```
 
---
 
### 3.4 Nunca abras/cierres PHP
 
❌ **Prohibido:**
```blade
<?php echo $pet->getName(); ?>
<?php $species = 'Perro'; ?>
<?php foreach ($pets as $p) { } ?>
```
 
✅ **Usa Blade:**
```blade
{{ $pet->getName() }}
 
@php $species = 'Perro'; @endphp
 
@foreach($viewData['pets'] as $pet)
    ...
@endforeach
```
 
---
 
### 3.5 Directivas Blade — referencia rápida
 
| Necesitas | Directiva |
|---|---|
| Mostrar variable | `{{ $variable }}` |
| Condicional | `@if` / `@else` / `@endif` |
| Bucle | `@foreach` / `@endforeach` |
| Bucle con estado vacío | `@forelse` / `@empty` / `@endforelse` |
| Incluir otra vista | `@include('nombre.vista')` |
| HTML sin escapar | `{!! $variable !!}` *(solo cuando sea necesario)* |
 
---
 
### 3.6 Nada de lógica en vistas
 
El controlador prepara todo. La vista solo muestra.
 
❌ **Incorrecto:**
```blade
@php
    $isAdult = $pet->getAge() >= 2;
    $label = $isAdult ? 'Adulto' : 'Cachorro';
@endphp
```
 
✅ **El controlador lo prepara:**
```php
$viewData['ageLabel'] = $pet->getAge() >= 2 ? 'Adulto' : 'Cachorro';
```
 
**En la vista:**
```blade
<span>{{ $viewData['ageLabel'] }}</span>
```
 
---
 
### 3.7 Accede a modelos con getters también en vistas
 
✅ **Correcto:**
```blade
<p>{{ $viewData['pet']->getName() }}</p>
<p>{{ $viewData['pet']->getBreed() }}</p>
```
 
❌ **Incorrecto:**
```blade
<p>{{ $viewData['pet']->name }}</p>         {{-- Acceso directo --}}
<p>{{ $viewData['pet']['name'] }}</p>       {{-- Acceso como array --}}
```
 
---
 
## 5. Reglas para Rutas
 
Las rutas mapean URLs a métodos de controladores. Nada más.
 
---
 
### 4.1 Toda ruta apunta a un controlador
 
❌ **Prohibido:**
```php
Route::get('/pets', function () {
    return view('pet.index');
});
```
 
✅ **Correcto:**
```php
Route::get('/pets', 'App\Http\Controllers\PetController@index')->name('pet.index');
```
 
---
 
### 4.2 Siempre nombra las rutas con `->name()`
 
```php
Route::get('/pets', 'App\Http\Controllers\PetController@index')->name('pet.index');
Route::get('/pets/create', 'App\Http\Controllers\PetController@create')->name('pet.create');
Route::post('/pets/save', 'App\Http\Controllers\PetController@save')->name('pet.save');
Route::get('/pets/{id}', 'App\Http\Controllers\PetController@show')->name('pet.show');
Route::get('/pets/{id}/edit', 'App\Http\Controllers\PetController@edit')->name('pet.edit');
Route::put('/pets/{id}', 'App\Http\Controllers\PetController@update')->name('pet.update');
Route::delete('/pets/{id}', 'App\Http\Controllers\PetController@delete')->name('pet.delete');
```
 
**En vistas, usa el nombre de la ruta:**
```blade
<a href="{{ route('pet.show', $pet->getId()) }}">Ver mascota</a>
```
 
---
 
### 4.3 Protege rutas con middleware
 
```php
Route::middleware('auth')->group(function () {
    // Rutas de administración de mascotas
    Route::get('/pets/create', 'App\Http\Controllers\PetController@create')->name('pet.create');
    Route::post('/pets/save', 'App\Http\Controllers\PetController@save')->name('pet.save');
    Route::get('/pets/{id}/edit', 'App\Http\Controllers\PetController@edit')->name('pet.edit');
    Route::put('/pets/{id}', 'App\Http\Controllers\PetController@update')->name('pet.update');
    Route::delete('/pets/{id}', 'App\Http\Controllers\PetController@delete')->name('pet.delete');
});
```
 
---
 
### 4.4 Organiza en `web.php`
 
- **`web.php`** → Rutas que devuelven vistas
---
 
## 6. Form Requests (Validaciones)
 
La validación es responsabilidad de los **Form Requests**, no de los controladores.
 
---
 
### 5.1 Un Form Request por operación
 
```php
// app/Http/Requests/SavePetRequest.php
 
class SavePetRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }
 
    public function rules(): array
    {
        return [
            'name'        => 'required|string|max:100',
            'species'     => 'required|string|in:perro,gato,conejo,ave,otro',
            'breed'       => 'required|string|max:100',
            'age'         => 'required|integer|min:0|max:30',
            'description' => 'required|string|max:1000',
            'image'       => 'required|string|max:10000',
            'status'      => 'required|string|in:disponible,adoptado,en proceso',
        ];
    }
}
```
 
**En el controlador:**
```php
public function save(SavePetRequest $request): RedirectResponse
{
    $validatedData = $request->validated();
    // Los datos ya están validados, procesa aquí
}
```
 
---
 
## 7. Migrations (Base de Datos)
 
Las migraciones definen la estructura de la base de datos.
 
---
 
### 6.1 Nombra las migraciones de forma descriptiva
 
```
2026_03_10_000000_create_pets_table.php
2026_03_12_000000_create_adoption_requests_table.php
2026_03_15_000000_add_vaccinated_to_pets_table.php
```
 
---
 
### 6.2 Incluye siempre `timestamps()`
 
```php
Schema::create('pets', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('species');
    $table->string('breed');
    $table->integer('age');
    $table->text('description');
    $table->string('image');
    $table->string('status')->default('disponible');
    $table->timestamps(); // created_at y updated_at — siempre
});
```
 
---
 
## 8. Convenciones Generales
 
---
 
### 8.1 Namespaces correctos
 
```php
namespace App\Http\Controllers;
namespace App\Models;
namespace App\Http\Requests;
namespace App\Services;
```
 
---
 
### 8.2 Importa las clases que usas
 
```php
use App\Models\Pet;
use App\Http\Requests\SavePetRequest;
use Illuminate\View\View;
use Illuminate\Http\RedirectResponse;
```
 
---
 
### 8.3 Nombres de variables claros y descriptivos
 
❌ **Incorrecto:**
```php
$p = Pet::all();
$r = AdoptionRequest::find($id);
$s = $request->input('status');
```
 
✅ **Correcto:**
```php
$pets = Pet::all();
$adoptionRequest = AdoptionRequest::find($id);
$status = $request->input('status');
```
 
---
 
### 8.4 Comenta el código que no sea obvio
 
```php
// Traer solo mascotas disponibles para adopción, ordenadas por fecha de ingreso
$availablePets = Pet::where('status', 'disponible')
    ->orderBy('created_at', 'asc')
    ->get();
```
 
---
 
### 8.5 Ejecuta Pint antes de cada commit
 
El comando debe correrse **desde la raíz del proyecto** (donde está el archivo `composer.json`).
 
```bash
# Ubicarse en la raíz del proyecto, luego:
./vendor/bin/pint
git add .
git commit -m "feat: descripción del cambio"
git push
```
 
> ⚠️ Un PR sin Pint es un PR rechazado.
 
---
 
## ✅ Checklist Antes de Commit
 
Antes de abrir un PR, confirma que cumples todo esto:
 
- [ ] Usé `$viewData` en el controlador
- [ ] No hay validación en el controlador (está en Form Request)
- [ ] Accedí a los modelos **solo** con getters
- [ ] Los métodos del controlador se llaman: `index`, `create`, `save`, `show`, `edit`, `update`, `delete`
- [ ] Type hints en parámetros y retornos de todos los métodos
- [ ] Las vistas extienden `layouts.app`
- [ ] Todos los archivos de vista son `.blade.php`
- [ ] Las vistas no abren/cierran PHP (`<?php ?>`)
- [ ] Las vistas acceden a modelos con getters
- [ ] Los modelos tienen getters y setters en el **orden del diagrama de clases**
- [ ] Los modelos tienen `getId()` pero **no `setId()`**
- [ ] Los modelos tienen `$fillable`
- [ ] Los modelos tienen PHPDoc de atributos en el **orden del diagrama de clases**
- [ ] Las rutas apuntan a controladores (sin closures)
- [ ] Las rutas tienen nombre (`->name()`)
- [ ] Ejecuté `./vendor/bin/pint` **desde la raíz del proyecto**
---
 
## 🚨 Violaciones Automáticas (Rechazo Inmediato)
 
Si encuentras cualquiera de estas situaciones en un PR, recházalo sin dudarlo:
 
| # | Violación |
|---|---|
| 1 | Validación dentro del controlador |
| 2 | Acceso directo `$pet->name` en lugar de `$pet->getName()` |
| 3 | Vista sin `@extends('layouts.app')` |
| 4 | Archivo de vista que no sea `.blade.php` |
| 5 | PHP abierto/cerrado en vistas (`<?php ?>`) |
| 6 | Ruta con closure en lugar de controlador |
| 7 | Ruta sin nombre (`->name()`) |
| 8 | Modelo sin `$fillable` |
| 9 | Métodos o funciones sin type hints |
| 10 | `echo` directo en controladores |