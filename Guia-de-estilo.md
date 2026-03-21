# Herramienta Laravel Pint

Para garantizar que el código de Huellitas Petshop sea limpio, profesional y fácil de leer para todos los integrantes, hemos decidido utilizar Laravel Pint como nuestro fijador de estilo oficial. Esta herramienta nos permite automatizar la corrección de formato, asegurando que todos sigamos los mismos estándares de la industria sin tener que preocuparnos por debates manuales sobre espacios o llaves.

## 1. Estándar Adoptado
Utilizaremos el estándar PSR-12, que es el más utilizado en la comunidad de PHP moderno. Esto garantiza que el proyecto tenga una estructura visual uniforme, facilitando las revisiones de código y el mantenimiento a largo plazo.

## 2. Flujo de Trabajo para el Equipo
Como el proyecto utiliza Laravel 12.x, el arquitecto ya ha dejado la herramienta preconfigurada en el repositorio. Es responsabilidad de cada integrante seguir las indicaciones de configuración del entorno de trabajo propuesto en el README.txt la primera vez que trabaja con el proyecto y luego estos pasos:

- Ejecución Obligatoria: Antes de realizar cualquier `git commit` o `push` al repositorio de GitHub, cada programador debe ejecutar el siguiente comando en su terminal:
`./vendor/bin/pint`

- Corrección Automática: Al ejecutarlo, Pint revisará todos los archivos modificados y aplicará automáticamente las reglas de estilo (espaciado, saltos de línea, orden de importaciones, etc.).

- Verificación del Arquitecto: El arquitecto del equipo revisará que los commits cumplan con este formato antes de aprobar la integración de nuevas funcionalidades.