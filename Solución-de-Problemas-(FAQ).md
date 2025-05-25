# Solución de Problemas (FAQ)

Aquí encontrarás respuestas a algunas preguntas frecuentes y soluciones a problemas comunes que podrías encontrar al usar el Editor de CV Dinámico.

## Generales

**P: ¿Mis datos están seguros? ¿Se envían a algún servidor?**
R: No. Todos los datos que ingresas en el currículum se guardan **únicamente en el almacenamiento local (`localStorage`) de tu navegador web**. No se envían a ningún servidor externo. Esto significa que tus datos permanecen en tu computadora, en el navegador que estás utilizando.

**P: ¿Puedo usar mi CV en otro navegador o computadora?**
R: Dado que los datos se guardan localmente en un navegador específico:
    *   Si abres el CV en un **navegador diferente** en la misma computadora, no verá los datos guardados por el primer navegador.
    *   Si abres el CV en **otra computadora**, tampoco verá tus datos.
    *   **Solución:** Utiliza las funciones de **"Exportar Datos (JSON)"** para guardar una copia de tu CV en un archivo. Luego, puedes usar **"Importar Datos (JSON)"** en cualquier otro navegador o computadora para cargar tu trabajo.

**P: Hice cambios, cerré la pestaña y al volver a abrirla, ¡mis cambios no están!**
R: Esto es inusual, ya que el guardado es automático. Posibles causas:
    1.  **`localStorage` Deshabilitado o Lleno:** Asegúrate de que el almacenamiento local no esté deshabilitado en la configuración de tu navegador o que no hayas alcanzado el límite de almacenamiento (usualmente 5-10MB). Esto es raro para datos de texto, pero podría ocurrir si intentas guardar una imagen de perfil muy grande como Data URL.
    2.  **Modo Incógnito/Privado:** Si estás usando el navegador en modo incógnito o privado, muchos navegadores borran el `localStorage` al cerrar todas las pestañas de ese modo.
    3.  **Extensiones del Navegador:** Alguna extensión del navegador podría estar interfiriendo con `localStorage`. Intenta deshabilitar extensiones temporalmente para probar.
    4.  **Error de JavaScript:** Un error inesperado podría haber impedido el guardado. Revisa la consola del desarrollador (usualmente F12) por mensajes de error.
    *   **Recomendación:** Usa la función "Exportar Datos (JSON)" regularmente como copia de seguridad.

## Edición y Visualización

**P: La imagen de perfil no se muestra, solo un ícono roto o nada.**
R:
    1.  **Si usas una URL:**
        *   Verifica que la URL sea correcta y accesible públicamente. Pégala en una nueva pestaña del navegador para confirmarlo.
        *   Asegúrate de que la URL apunte directamente a la imagen (ej. que termine en `.jpg`, `.png`, `.gif`) y no a una página web que contenga la imagen.
        *   Algunos sitios web pueden bloquear la carga directa de imágenes (hotlinking).
    2.  **Si seleccionaste un archivo local:** Este problema no debería ocurrir, ya que la imagen se convierte en una Data URL. Si sucede, podría ser un error en el proceso de carga. Intenta seleccionarla de nuevo.

**P: Al hacer clic en mi email o sitio web en Modo Edición, se abre mi cliente de correo o una nueva pestaña.**
R: Este comportamiento fue corregido. Si aún te sucede, asegúrate de tener la última versión del código. La solución implicó separar los elementos de enlace (`<a>`) de los campos de entrada (`<input>`) cuando se está en Modo Edición.

**P: El Modo Oscuro no se ve bien o el indicador de foco es difícil de ver.**
R: Hemos realizado mejoras para el contraste en el modo oscuro y los indicadores de foco. Si sigues teniendo problemas:
    1.  Asegúrate de haber limpiado la caché de tu navegador después de las últimas actualizaciones del código (Ctrl+Shift+R o Cmd+Shift+R).
    2.  Si el problema persiste, podría ser específico de tu navegador o configuración. Por favor, considera [[Contribuir|reportar un bug]] con detalles de tu sistema operativo y navegador.

**P: No puedo usar el teclado para activar algunos botones o iconos.**
R: Se ha trabajado para que todos los elementos interactivos, incluidos los iconos de "limpiar campo" y "eliminar ítem", sean accesibles y operables con el teclado. Si encuentras algún elemento que no responde al teclado (usando Tab para enfocar y Enter/Espacio para activar), por favor, [[Contribuir|reporta un bug]].

## Importar / Exportar

**P: Al importar un archivo JSON, recibo un error o no carga mis datos.**
R:
    1.  **Formato del Archivo:** Asegúrate de que el archivo que intentas importar sea un archivo `.json` válido.
    2.  **Estructura de Datos:** El archivo JSON debe tener una estructura compatible con la que espera la aplicación. Idealmente, debería ser un archivo previamente exportado por esta misma herramienta. Si estás creando el JSON manualmente, la estructura debe coincidir con el objeto `cvData` interno.
    3.  **Archivo Corrupto:** El archivo podría estar dañado.

Si tienes otros problemas o preguntas, no dudes en revisar la sección de [[Contribuir]].

**Siguiente:** [[Contribuir]]
---