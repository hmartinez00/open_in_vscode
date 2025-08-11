# Visual Studio Code: Acceso Rápido desde el Menú Contextual de Windows

Este script de registro de Windows (`.reg`) es una solución simple para mejorar la integración de Visual Studio Code con el Explorador de archivos de Windows. Al ejecutarlo, se añaden opciones personalizadas al menú contextual que te permiten abrir archivos y carpetas rápidamente con VS Code, incluso usando atajos de teclado.

---

### Características

El script añade tres opciones clave al menú contextual:

1.  **Editar en Visual Studio Code**: Disponible al hacer clic derecho en **cualquier archivo**.
2.  **Abrir carpeta como proyecto de Visual Studio Code**: Aparece al hacer clic derecho en una **carpeta**.
3.  **Abrir como proyecto de Visual Studio Code**: Se muestra al hacer clic derecho en el **fondo (espacio en blanco)** de una carpeta abierta, lo que te permite abrir la carpeta actual de manera rápida.

Además, esta versión del script incluye un atajo de teclado. Después de hacer clic derecho para abrir el menú, puedes presionar la tecla **`C`** para ejecutar la acción correspondiente.

---

### Cómo Usar el Script

1.  Copia el contenido del script de registro (`vscode-context-menu-shortcut.reg`) en un nuevo archivo de texto.
2.  Guarda el archivo con la extensión `.reg`. El nombre no importa, pero algo como `vscode-context-menu.reg` es recomendable.
3.  Haz doble clic en el archivo `.reg` y acepta la solicitud de permisos para fusionar los cambios con el registro de Windows.

¡Eso es todo! Las nuevas opciones estarán disponibles de inmediato.

---

### Contenido del Script (`vscode-context-menu-shortcut.reg`)