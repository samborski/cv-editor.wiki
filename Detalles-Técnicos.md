# Detalles Técnicos

Esta sección proporciona una visión general de las tecnologías utilizadas y la estructura del proyecto del Editor de CV Dinámico.

## Tecnologías Utilizadas

*   **HTML5:** Para la estructura semántica del contenido.
*   **CSS3:** Para los estilos base y personalizados.
    *   **Tailwind CSS (vía CDN):** Un framework CSS "utility-first" para construir rápidamente interfaces personalizadas. Se utiliza principalmente para el diseño y la responsividad.
    *   **Font Awesome (vía CDN):** Para la biblioteca de iconos.
*   **JavaScript (ES6+):** Para toda la lógica de la aplicación, interactividad y manipulación del DOM.
*   **Vue.js (v3, vía CDN Global):** Un framework progresivo de JavaScript para construir interfaces de usuario. Se utiliza para la reactividad de los datos, la componentización de la interfaz y la gestión del estado de la aplicación.

## Estructura del Proyecto

El proyecto está organizado de la siguiente manera para facilitar la mantenibilidad y la comprensión del código:

```
cv-editor/
├── index.html # Archivo HTML principal, punto de entrada de la aplicación
├── css/
│ ├── main.css # Estilos CSS personalizados y estilos de foco
│ └── print.css # Estilos específicos para la impresión del CV
└── js/
├── app.js # Script principal de Vue: instancia, datos globales, métodos globales, watchers
├── store.js # Lógica para la gestión de datos: carga/guardado en localStorage, datos por defecto
├── utils.js # Funciones de utilidad (validadores, generadores de ID/VCF, etc.)
└── components/ # Componentes reutilizables de Vue
├── CvControls.js # Componente para la barra de controles (editar, imprimir, tema, etc.)
├── CvHeader.js # Componente para el encabezado del CV (datos personales, foto)
├── CvProfessionalProfile.js # Componente para la sección de perfil profesional
├── CvSectionList.js # Componente genérico para secciones con listas (Educación, Experiencia, Habilidades)
└── CvSocialLinks.js # Componente para la sección de enlaces a redes sociales
```


## Componentes Principales de Vue y su Rol

La aplicación se construye utilizando un enfoque basado en componentes de Vue.js:

*   **`app.js` (Instancia Principal):**
    *   Orquesta la aplicación.
    *   Mantiene el estado global principal (`cvData`, `editMode`, `saveStatus`).
    *   Define métodos globales (cambiar modo edición, resetear datos, exportar/importar, cambiar tema).
    *   Observa (`watch`) cambios en `cvData` para el guardado automático en `localStorage` a través de `CVDataStore`.
    *   Registra y monta todos los demás componentes.

*   **`CVDataStore` (`store.js`):**
    *   No es un componente Vue, sino un módulo JavaScript.
    *   Encapsula toda la lógica relacionada con el almacenamiento de datos:
        *   Cargar datos desde `localStorage` al iniciar la aplicación.
        *   Guardar datos en `localStorage` cuando cambian.
        *   Proporcionar los datos por defecto del CV.
        *   Incluye funciones de utilidad para clonar y fusionar objetos de datos.

*   **`Utils` (`utils.js`):**
    *   Módulo JavaScript con funciones de utilidad reutilizables:
        *   Validación de email y URLs.
        *   Generación de IDs únicos para ítems de listas.
        *   Generación dinámica del contenido de archivos VCF.
        *   Codificación de URLs para compartir.

*   **`CvControls.js`:**
    *   Renderiza la barra de botones de control (editar, imprimir, tema, VCF, exportar/importar).
    *   Emite eventos al componente padre (`app.js`) para ejecutar las acciones correspondientes.
    *   Muestra el estado de guardado (`saveStatus`).

*   **`CvHeader.js`:**
    *   Muestra y permite la edición de los datos personales del encabezado: foto de perfil (URL o archivo local), nombre, email, teléfono, sitio web, dirección y fecha de nacimiento.
    *   Incluye validación para email y URL del sitio web.
    *   Implementa botones para limpiar campos individualmente.

*   **`CvProfessionalProfile.js`:**
    *   Muestra y permite la edición del campo de texto multilínea del perfil profesional.

*   **`CvSectionList.js`:**
    *   Componente genérico y reutilizable para renderizar secciones que contienen una lista de ítems (Educación, Experiencia Laboral, Habilidades Técnicas).
    *   Maneja la adición, edición y eliminación de ítems en estas listas.
    *   Adapta los campos de entrada según el `itemStructureType` (simple, educación, experiencia).
    *   Intenta enfocar automáticamente el primer campo de un nuevo ítem añadido.

*   **`CvSocialLinks.js`:**
    *   Muestra y permite la edición de los nombres de usuario para diferentes perfiles de redes sociales.
    *   Construye las URLs completas a partir de las URLs base y los nombres de usuario.
    *   Incluye validación básica para los nombres de usuario.

## Flujo de Datos

*   El estado principal (`cvData`, `editMode`) reside en `app.js`.
*   Estos datos se pasan como `props` a los componentes hijos.
*   Cuando un componente hijo necesita modificar los datos (ej. un input cambia), lo hace directamente sobre el objeto `cvData` (Vue 3 permite la mutación de props si son objetos/arrays, aunque para una gestión de estado más compleja se usarían eventos `$emit` para solicitar cambios al padre o una solución de gestión de estado como Pinia/Vuex).
*   El `watch` en `app.js` detecta cambios en `cvData` y los persiste en `localStorage` usando `CVDataStore`.

Este enfoque modular facilita el desarrollo, la depuración y la posible expansión futura de la aplicación.

**Siguiente:** [[Solución de Problemas (FAQ)]]
---