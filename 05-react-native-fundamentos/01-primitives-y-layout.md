# Modulo 5.1: Primitives y layout

## 1. Primitives antes que equivalentes HTML

La mejor forma de aprender React Native es dejar de preguntar por el “equivalente de `div`”. Piensa en bloques de responsabilidad:

- contenedor
- texto
- imagen
- interaccion
- lista

## 2. Layout vertical por defecto

React Native usa `flexDirection: "column"` por defecto. Eso cambia mucho la intuicion si vienes de web.

## 3. Espaciado consistente

Una app movil se vuelve amateur muy rapido cuando:

- cada pantalla usa paddings distintos
- los textos no siguen ritmo vertical
- los botones cambian de altura sin regla

Por eso conviene pensar en escala de spacing desde temprano.

## 4. Ejercicio

Diseña una pantalla home con:

- hero
- seccion de accesos rapidos
- lista de recomendaciones

Usa solo `View`, `Text`, `Image`, `Pressable` y `FlatList`.
