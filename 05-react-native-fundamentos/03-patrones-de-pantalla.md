# Modulo 5.3: Patrones de pantalla

## 1. Una pantalla real no es solo contenido

Casi siempre una pantalla movil profesional incluye:

- safe area
- header o contexto
- contenido principal
- feedback de carga o error
- CTA visible

## 2. Patron: screen container

Conviene definir un contenedor comun para:

- padding horizontal
- fondo
- comportamiento de scroll
- consistencia general

## 3. Patron: empty, error y loading state

En demos esto se ignora. En producto real no.

Cada pantalla importante deberia responder:

- ¿que se ve mientras carga?
- ¿que se ve si falla?
- ¿que se ve si llega vacio?

## 4. Patron: formulario movil

Además del campo en sí, piensa en:

- teclado
- focus
- scroll al error
- CTA deshabilitado o no
- mensajes comprensibles

## 5. Ejercicio

Diseña una pantalla de busqueda con:

- encabezado
- campo de busqueda
- filtros
- loading
- lista
- empty state
