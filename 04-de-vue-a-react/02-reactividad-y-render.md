# Modulo 4.2: Reactividad y render

## 1. React no “observa” como Vue

Vue hace visible la reactividad como sistema. React te muestra sobre todo el resultado: estado cambia, componente renderiza otra vez.

Eso lleva a una regla potente:

- menos watchers
- mas valores derivados
- menos magia

## 2. Estado minimo

Buen criterio:

- guarda solo lo que no puedas derivar
- deriva el resto en render

Ejemplo malo:

```tsx
const [items, setItems] = useState(data);
const [completedCount, setCompletedCount] = useState(0);
```

Ejemplo mejor:

```tsx
const [items, setItems] = useState(data);
const completedCount = items.filter((item) => item.done).length;
```

## 3. Re-render no significa bug

Muchos developers que migran desde Vue o desde optimizaciones prematuras sienten miedo del render. En React el re-render es parte normal del modelo.

La pregunta no es “como evito todos los renders”, sino:

- ¿el render produce UI correcta?
- ¿hay un cuello de botella real?
- ¿el costo justifica optimizacion?

## 4. Cuando pensar en memoizacion

Antes de usar `useMemo`, pregunta:

- ¿el calculo es costoso?
- ¿el valor participa en una prop estable importante?
- ¿ya medi un problema real?

## 5. Ejercicio guiado

Toma una pantalla con:

- lista
- filtro
- contador de seleccionados

Modelala guardando solo:

- query
- items
- selectedIds

Deriva el resto durante render.
