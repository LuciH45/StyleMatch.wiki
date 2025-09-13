# Guia de estilo de programación - StyleMatch Team

## (i) Guía de estilo de codificación manual (inventada para el proyecto)

### 1. Convenciones de nombres
- Clases: usar UpperCamelCase.
👉 Ejemplo: Usuario, AsistenteDeEstiloIA.

- Funciones y métodos: usar lower_snake_case.
👉 Ejemplo: agregar_prenda(), procesar_pago().

- Variables: usar lower_snake_case, nombres descriptivos.
👉 Ejemplo: total_carrito, color_piel_usuario.

- Constantes: usar MAYÚSCULAS_CON_GUIONES.
👉 Ejemplo: MAX_PRENDAS_CARRITO.

### 2. Estilo de código
- **Líneas:** máximo 100 caracteres.
- **Bloques:** dejar una línea en blanco entre funciones y clases.
- **Comentarios:** En español. Usar docstrings en funciones y clases.

### 3. Organización de archivos
- apps/ → cada módulo del proyecto (usuarios, carrito, pagos, outfits).
- templates/ → HTML organizados por app.
- static/ → CSS, JS e imágenes.
- tests/ → pruebas unitarias de cada módulo.

### 4. Buenas prácticas
- Código modular y reutilizable (no repetir lógica en varias funciones).
- Validar entradas del usuario antes de procesarlas.
- Manejar excepciones con mensajes claros.


## (ii) Uso de la guía en los proyectos

### 1. Estandarización del equipo:
- Todos los miembros del equipo deben seguir estas reglas.
- Antes de hacer merge al repositorio, verificar que el código cumpla con la guía.

### 2. Revisión de código (code review):
- Usar la guía como checklist para aprobar o rechazar un pull request.
- Corregir nombres, comentarios o indentación según la norma.

