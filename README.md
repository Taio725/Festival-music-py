# 🎵 Sitio Web Oficial - Festival de Música Electrónica

Este es un sitio web interactivo y dinámico diseñado para un festival de música electrónica. Cuenta con una interfaz moderna, animaciones fluidas, 
una galería de fotos autogenerada y efectos visuales avanzados en el frontend.

## ✨ Características Principales (Features)

- **Galería Dinámica:** Visualización de fotos del evento que se cargan mediante un bucle interactivo.
- **Ventanas Modales (Popups):** Apertura de imágenes en alta resolución con animaciones de cierre (`fade-out`).
- **Navegación Fija (Sticky Nav):** El menú principal se fija automáticamente en la parte superior al hacer scroll.
- **Diseño Responsivo:** Adaptado completamente para dispositivos móviles, tablets y computadoras.

## 🛠️ Tecnologías y Herramientas Utilizadas

- **Frontend:** HTML5, SCSS, JavaScript Vanilla.
- **Automatización y Flujo de Trabajo:** NPM, Gulp, Dart-Sass.

### 1. Automatización del Entorno de Desarrollo y Optimización de Estilos
*   **Problema:** Compilar manualmente archivos SASS a CSS estándar cada vez que se realiza un cambio ralentiza drásticamente el flujo de trabajo. 
		  Además, el CSS en desarrollo suele ser pesado y contener código repetido o desordenado que afecta la velocidad de carga de la web.

*   **Solución:** Configuré un entorno de automatización utilizando **Gulp** y **NPM**. Diseñé una tarea de monitoreo en tiempo real (`watch`) 
		  que detecta cualquier cambio en los archivos fuente de SASS y JavaScript para compilar de forma inmediata. 
		  Para la producción, integré un flujo de procesamiento (`pipe`) que utiliza `gulp-sass` para minificar y comprimir el CSS final (`outputStyle: 'compressed'`), 
		  reduciendo el tamaño del archivo al mínimo y generando mapas de origen (*sourcemaps*) para facilitar la depuración del código.


### 2. Lógica Dinámica del DOM y Gestión de Ventanas Modales
*   **Problema:** Crear manualmente archivos HTML individuales para las 16 imágenes de la galería o para las pantallas flotantes (popups)
		  satura el proyecto de archivos innecesarios y dificulta el mantenimiento del sitio.
*   **Solución:** Programé una función en JavaScript (`crearGaleria`) que genera e inyecta dinámicamente las imágenes en el DOM mediante un bucle,
		  asociando un manejador de eventos (`onclick`) a cada recurso. Al interactuar con una foto, el script genera en tiempo real un contenedor modal (`mostrarImagen`), 
		  inyecta dinámicamente la imagen seleccionada y un botón de cierre, manipulando además las clases del elemento `body` (`overflow-hidden`)
		  para bloquear el desplazamiento de la página de fondo mientras la ventana está abierta.


### 3. Arquitectura de Estilos Escalable y Modularización
*   **Problema:** Escribir miles de líneas de CSS en un solo archivo plano hace que el código sea difícil de leer,
		  propenso a errores de herencia y complejo de mantener en proyectos grandes como un festival de música.

*   **Solución:** Implementé una **Estructura Modular utilizando SCSS**, fragmentando los estilos del sitio en múltiples archivos 
		              independientes según su propósito (globales, variables, layout y componentes). Utilicé la directiva moderna `@use`
                  para importar y encapsular de forma segura las variables globales de diseño (como la paleta de colores con `v.$negro` y fuentes con `v.$fuente_principal`),
	                permitiendo que Gulp compile todos estos módulos individuales de manera automatizada en una única hoja de estilos optimizada.
