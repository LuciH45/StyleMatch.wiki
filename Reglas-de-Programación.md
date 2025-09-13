# Reglas de Programación – StyleMatch

Estas reglas son obligatorias para todos los miembros del equipo durante el desarrollo del proyecto. Si un compañero envía un push que no siga estas normas, debe ser remitido a esta documentación para corregirlo.

## 1. Reglas para Rutas (urls.py)

- 1. Toda ruta debe estar asociada a un View válido.

- 2. Las rutas deben seguir un patrón semántico y en minúsculas.
👉 Ejemplo: /usuarios/login/, /carrito/agregar/.

- 3. No se permiten rutas “huérfanas” (definidas pero sin vista asociada).

- 4. Cada app debe tener su propio archivo urls.py, importado en el urls.py principal.

## 2. Reglas para Controladores (Views)

- 1. Todas las views deben extender de base.html (herencia de templates).
- 2. Cada view debe: Validar datos de entrada. Manejar excepciones de forma clara. Retornar un template HTML válido