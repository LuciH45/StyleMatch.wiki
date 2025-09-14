# Reglas de Programación – StyleMatch

Estas reglas son obligatorias para todos los miembros del equipo durante el desarrollo del proyecto. Si un compañero envía un push que no siga estas normas, debe ser remitido a esta documentación para corregirlo.

## 1. Reglas para Rutas (urls.py)

- Toda ruta debe estar asociada a un View válido.

- Las rutas deben seguir un patrón semántico y en minúsculas.
👉 Ejemplo: /usuarios/login/, /carrito/agregar/.

- No se permiten rutas “huérfanas” (definidas pero sin vista asociada).

- Cada app debe tener su propio archivo urls.py, importado en el urls.py principal.

## 2. Reglas para Controladores (Views)

- Todas las views deben extender de base.html (herencia de templates).
- Cada view debe: Validar datos de entrada. Manejar excepciones de forma clara. Retornar un template HTML válido

## 3. Reglas para Modelos (models.py)
- Cada entidad del dominio debe tener un modelo asociado (ejemplo: Usuario, Carrito, PrendaSeleccionada).

## 4. Reglas para Templates (HTML)

- Todos los templates deben estar en formato HTML válido.
- No se debe poner lógica compleja en los templates (máx. bucles y condicionales simples).

## 5. Reglas Generales del Proyecto

- Todo código debe seguir la Guía de Estilo de Programación definida anteriormente.

- Los nombres de funciones, clases y variables deben ser descriptivos y consistentes.

- Ningún código sin propósito claro será aceptado.