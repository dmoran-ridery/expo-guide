# Modulo 4.1: Modelo mental React vs Vue

## Para que sirve este modulo

Este modulo no busca enseñarte APIs nuevas. Busca corregir la traduccion mental que suele sabotear a quienes vienen de Vue.

## 1. Diferencia de filosofia

Vue te acompaña mas desde el principio:

- template separado
- herramientas de reactividad muy visibles
- una experiencia bastante guiada

React te da un nucleo mas pequeño:

- JSX como mezcla de estructura y logica
- mas composicion explicita
- menos “sitios oficiales” para ciertas decisiones

El problema del developer que migra no suele ser falta de capacidad. Suele ser exceso de analogias incorrectas.

## 2. La trampa de buscar equivalentes exactos

Errores tipicos:

- buscar el equivalente literal de `computed`
- buscar el equivalente literal de `watch`
- buscar el equivalente literal de slots nombrados

La pregunta correcta casi nunca es “que API reemplaza esto”, sino “que problema resolvia esto en Vue y como se modela mejor en React”.

## 3. Plantilla vs render

En Vue la plantilla se siente como un lenguaje especializado para UI. En React, JSX sigue siendo JavaScript expresivo con sintaxis de markup.

Eso cambia dos cosas:

- la composicion se vuelve mas directa
- la lectura inicial puede sentirse menos “limpia” si vienes de SFCs

## 4. Flujo de datos

React insiste mucho en una idea:

- datos bajan por props
- eventos suben por callbacks

Eso hace que muchos patrones sean menos magicos y mas explicitos.

## 5. Ejemplo comparado de pensamiento

### Vue

```ts
const search = ref("");
const filtered = computed(() =>
  items.value.filter((item) => item.title.includes(search.value))
);
```

### React

```tsx
const [search, setSearch] = useState("");
const filtered = items.filter((item) => item.title.includes(search));
```

En React no hace falta envolver todo en una abstraccion reactiva especializada. El render ya vuelve a calcular lo necesario.

## 6. Preguntas de estudio

1. ¿Que patrones de Vue estas intentando traducir demasiado literalmente?
2. ¿Que ventajas y costes te da JSX frente a templates separadas?
3. ¿Que parte de React te parece menos guiada y como compensarlo con buenas convenciones?
