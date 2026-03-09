# Modulo 5.2: Estilos, listas y rendimiento

## 1. Estilo no es solo estetica

En React Native, estilo tambien toca:

- legibilidad
- jerarquia visual
- ergonomia tactil
- rendimiento en listas

## 2. Listas

`FlatList` importa porque evita renderizar de golpe colecciones grandes. Eso cambia la forma en la que diseñas feeds, catálogos y resultados de busqueda.

## 3. Imagenes

Las imagenes son una de las fuentes mas comunes de mala UX:

- pesan demasiado
- llegan tarde
- no respetan ratio
- producen saltos visuales

## 4. Checklist rapido

- `keyExtractor` estable
- item visualmente simple
- tamaños de imagen razonables
- estados vacio/error/loading

## 5. Preguntas de estudio

1. ¿Que diferencia practica hay entre `ScrollView` y `FlatList`?
2. ¿Por que una lista tambien es un problema de rendimiento?
3. ¿Que decisiones visuales afectan usabilidad movil aunque “se vean bonitas”?
