A continuación, se describen cuatro funcionalidades destacadas implementadas en el proyecto, junto con la ubicación precisa de su código fuente.

# 1. Cambio de Idioma (Internacionalización)

La aplicación permite a los usuarios cambiar dinámicamente entre español e inglés en toda la interfaz.

**Implementación Principal:** 

La lógica para cambiar y persistir el idioma en la sesión del usuario se encuentra en el método switch del controlador de lenguaje.

**Archivo:** 

-> LanguageController.php

**Línea de Inicio:** 

La implementación comienza en la línea 11, dentro del método switch.

```php
public function switch(string $locale): RedirectResponse
{
  if (in_array($locale, ['en', 'es'])) {
    Session::put('locale', $locale);
  }

  return redirect()->back();
}
```

***

# 2. Generación y Descarga de Recibos en PDF

Después de un pago exitoso, el sistema puede generar un recibo detallado de la compra en formato PDF para que el usuario lo descargue.

**Implementación Principal:** 

Se utiliza la librería dompdf para renderizar una vista de Blade en un archivo PDF. La lógica se encuentra en el método receipt del controlador de pagos.

**Archivo:** 

-> PaymentController.php

**Línea de Inicio:** 

La implementación comienza en la línea 39, dentro del método receipt.

```php
public function receipt(Payment $payment)
{
    $payment->load('order.user');

    $pdf = Pdf::loadView('payment.receipt', compact('payment'));

    return $pdf->download('comprobante-pago-'.$payment->id.'.pdf');
}
```

***

# 3. Búsqueda de Productos por Nombre

Los usuarios pueden buscar productos específicos escribiendo su nombre en un campo de búsqueda, filtrando la lista de resultados en tiempo real.

**Implementación Principal: **

La lógica de filtrado se aplica en el método index del ProductController. Recibe el término de búsqueda desde la petición y modifica la consulta a la base de datos para que coincida con el nombre del producto.

**Archivo:**

-> ProductController.php
-> Product.php

**Línea de Inicio:** 

La implementación comienza en la línea 15, dentro del método index de ProductController.php, y línea 136, dentro del método search de Product.php.

```php
    public function index(): View
    {
        $query = request('search');
        $categoryId = request('category_id');

        $viewData = [];
        $viewData['title'] = __('product.title_index');
        $viewData['subtitle'] = __('product.subtitle_index');
        $viewData['products'] = Product::search($query, $categoryId);
        $viewData['categories'] = Category::orderBy('name')->get();
        $viewData['search'] = $query;
        $viewData['selectedCategory'] = $categoryId;

        return view('product.index')->with('viewData', $viewData);
    }
```

```php
    public static function search(?string $query, ?int $categoryId): Collection
    {
        return self::query()
            ->when($query, fn ($b) => $b->where('name', 'like', "%{$query}%")
                ->orWhere('description', 'like', "%{$query}%"))
            ->when($categoryId, fn ($b) => $b->where('category_id', $categoryId))
            ->get();
    }
```

***

# 4. Filtrado de Productos por Categoría

La aplicación permite a los usuarios filtrar el catálogo de productos para mostrar únicamente aquellos que pertenecen a una categoría específica.

**Implementación Principal:** 

Al igual que la búsqueda por nombre, esta lógica se encuentra en el método index del ProductController. Comprueba si se ha proporcionado un ID de categoría en la petición y lo añade como una condición a la consulta de la base de datos.

**Archivo:** 

-> ProductController.php

**Línea de Inicio:** 

La implementación comienza en la línea 16, dentro del método index.

```php
    public function index(): View
    {
        $query = request('search');
        $categoryId = request('category_id');

        $viewData = [];
        $viewData['title'] = __('product.title_index');
        $viewData['subtitle'] = __('product.subtitle_index');
        $viewData['products'] = Product::search($query, $categoryId);
        $viewData['categories'] = Category::orderBy('name')->get();
        $viewData['search'] = $query;
        $viewData['selectedCategory'] = $categoryId;

        return view('product.index')->with('viewData', $viewData);
    }
```