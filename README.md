# Práctico — Codificación Asistida por IA

# Movie Tracker

Aplicación web desarrollada utilizando HTML, Bootstrap y JavaScript Vanilla.

El objetivo de este práctico es utilizar herramientas de IA generativa integradas al IDE para comprender, modificar y extender una aplicación existente.

---

# Estructura del proyecto

- `src/interface/index.html`: Contiene la estructura principal de la interfaz.
- `src/interface/styles.css`: Contiene estilos personalizados.
- `src/interface/ui.js`: Contiene funciones relacionadas al renderizado de la interfaz.
- `src/domain/Movie.js`: Contiene la clase `Movie`.
- `src/domain/movies.js`: Contiene las instancias iniciales de películas.
- `src/app.js`: Contiene la lógica principal de la aplicación.
- `assets/`: Contiene las imágenes locales de las películas.

---


# Parte 1 — Ask

## Objetivo

Utilizar Copilot Chat en modo Ask para comprender el proyecto.

---

## Actividades

Responder las siguientes preguntas utilizando Copilot:

1. ¿Qué hace la aplicación?
2. ¿Qué tecnologías utiliza?
3. ¿Qué archivo contiene la lógica principal?
4. ¿Dónde se almacenan las películas?
5. ¿Cómo se renderizan las cards de películas?
6. ¿Cómo funciona el formulario para agregar películas?
7. ¿Qué validaciones existen actualmente?
8. ¿Qué archivos habría que modificar para agregar nuevas funcionalidades?

---

# Parte 2 — Agent

## Objetivo

Utilizar Agent Mode para modificar automáticamente el proyecto.

---

## Actividades

### Actividad 1 — Eliminar películas

Agregar un botón para eliminar películas de la lista.

Requerimientos:
- Cada card debe tener un botón de eliminar.
- La película debe desaparecer automáticamente de la interfaz.
- No debe recargarse la página.

---

### Actividad 2 — Sistema de favoritos

Agregar un sistema de favoritos.

Requerimientos:
- El usuario debe poder marcar películas favoritas.
- Las favoritas deben tener una apariencia visual distinta.
- Debe existir un ícono o badge indicando favoritos.

---

### Actividad 3 — Contador

Agregar un contador con la cantidad total de películas.

Ejemplo:

`Total de películas: 8`

---

# Parte 3 — Plan

## Objetivo

Utilizar Plan Mode para implementar funcionalidades más grandes.

---

## Actividad 4 — Buscador dinámico

Implementar un buscador de películas.

Requerimientos:
- Debe existir un input de búsqueda.
- La búsqueda debe funcionar en tiempo real.
- Debe buscar por título.
- No debe distinguir mayúsculas/minúsculas.

Antes de implementar:
- Revisar el plan generado por Copilot.
- Analizar los pasos propuestos.
- Aprobar el plan únicamente si tiene sentido.

---

## Actividad 5 — Persistencia

Implementar persistencia utilizando `localStorage`.

Requerimientos:
- Las películas agregadas deben mantenerse luego de recargar la página.
- Los favoritos también deben persistirse.

---

# Parte 4 — Reflexión

Responder brevemente:

1. ¿Qué prompts funcionaron mejor?
2. ¿Qué errores cometió la IA?
3. ¿Qué cambios tuvieron que corregir manualmente?
4. ¿Qué funcionalidad fue más fácil implementar con IA?
5. ¿Qué limitaciones encontraron?
6. ¿La IA entendió correctamente el proyecto?

---

# Recomendaciones

- Revisar siempre el código generado.
- Verificar los archivos modificados.
- No aceptar cambios automáticamente.
- Realizar prompts específicos y claros.
- Refinar prompts si el resultado no es correcto.

---

# Importante

La IA es una herramienta de asistencia.

Todo el código generado debe ser:
- comprendido,
- revisado,
- y validado antes de considerarse correcto.