# Capitulo 2: Introduccion a React Web

## Objetivos

- Entender JSX, componentes, props, estado y efectos.
- Construir la base mental de React antes de pasar a Expo.

## Documentación oficial recomendada

- React docs: https://react.dev
- `useState`: https://react.dev/reference/react/useState
- `useEffect`: https://react.dev/reference/react/useEffect
- `useRef`: https://react.dev/reference/react/useRef
- `useContext`: https://react.dev/reference/react/useContext
- `useReducer`: https://react.dev/reference/react/useReducer
- `useMemo`: https://react.dev/reference/react/useMemo
- `useTransition`: https://react.dev/reference/react/useTransition
- `useDeferredValue`: https://react.dev/reference/react/useDeferredValue
- `useId`: https://react.dev/reference/react/useId
- `use`: https://react.dev/reference/react/use
- Conditional rendering: https://react.dev/learn/conditional-rendering
- Rendering lists: https://react.dev/learn/rendering-lists

## 0. Que es React y por que se adopto tanto

React se adopto masivamente porque resolvio muy bien un problema central: construir interfaces complejas con una abstraccion relativamente pequena.

Sus ideas clave:

- componentes reutilizables
- datos hacia abajo
- eventos hacia arriba
- render declarativo

En lugar de manipular el DOM manualmente, describes la UI para un estado dado y React recalcula que debe verse.

### La idea fuerte

React separa dos cosas:

- que estado tiene tu aplicacion
- como se representa ese estado en pantalla

Esa separacion parece simple, pero es una de las razones por las que React escalo tan bien en equipos grandes.

## 1. React piensa en UI como funcion del estado

En React, la interfaz se vuelve una representacion del estado actual.

```tsx
type GreetingProps = {
  name: string;
};

export function Greeting({ name }: GreetingProps) {
  return <h1>Hello, {name}</h1>;
}
```

## 2. Props

Las props son entradas del componente.

```tsx
type ProductCardProps = {
  title: string;
  price: number;
};

export function ProductCard({ title, price }: ProductCardProps) {
  return (
    <article>
      <h2>{title}</h2>
      <p>{price} EUR</p>
    </article>
  );
}
```

## 3. Estado

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount((current) => current + 1)}>Increment</button>
    </div>
  );
}
```

### Estado vs variables normales

Esto no dispara render:

```tsx
let count = 0;
count += 1;
```

Esto si:

```tsx
const [count, setCount] = useState(0);
setCount((current) => current + 1);
```

En React, solo cambia la UI cuando cambia estado o props.

## 4. Renderizado condicional y listas

```tsx
type Todo = {
  id: string;
  title: string;
  done: boolean;
};

export function TodoList({ items }: { items: Todo[] }) {
  if (items.length === 0) {
    return <p>No tasks yet</p>;
  }

  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>
          {item.title} {item.done ? "done" : "pending"}
        </li>
      ))}
    </ul>
  );
}
```

## 5. Efectos

`useEffect` no es un sustituto directo de todos los lifecycle hooks. Se usa para sincronizar el componente con sistemas externos.

```tsx
import { useEffect, useState } from "react";

export function Clock() {
  const [time, setTime] = useState(() => new Date().toLocaleTimeString());

  useEffect(() => {
    const intervalId = setInterval(() => {
      setTime(new Date().toLocaleTimeString());
    }, 1000);

    return () => clearInterval(intervalId);
  }, []);

  return <p>{time}</p>;
}
```

### Cuándo NO usar `useEffect`

No lo uses para cosas como:

- derivar un valor que ya puedes calcular en render
- responder a un click que puedes manejar en el evento
- copiar props a estado sin necesidad real

Ejemplo malo:

```tsx
const [fullName, setFullName] = useState("");

useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);
```

Ejemplo correcto:

```tsx
const fullName = `${firstName} ${lastName}`;
```

## 5.1 Otros hooks importantes de React

Cuando vienes de Vue, a veces parece que React solo gira alrededor de `useState` y `useEffect`. No es así. React tiene varios hooks útiles para problemas distintos.

### `useRef`

Sirve para:

- referenciar nodos o componentes
- guardar valores mutables que no deben disparar render

```tsx
import { useRef } from "react";

export function RenderCounter() {
  const renders = useRef(0);
  renders.current += 1;

  return <p>Rendered {renders.current} times</p>;
}
```

### `useContext`

Sirve para compartir datos en un árbol sin prop drilling excesivo.

```tsx
import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

export function ThemeLabel() {
  const theme = useContext(ThemeContext);
  return <p>{theme}</p>;
}
```

### `useMemo`

No existe para “optimizar por reflejo”. Existe para memoizar cálculos costosos o, en casos concretos, evitar recalcular trabajo innecesario cuando eso realmente importa.

```tsx
import { useMemo } from "react";

export function FilteredList({ items, query }: { items: string[]; query: string }) {
  const filteredItems = useMemo(() => {
    return items.filter((item) => item.toLowerCase().includes(query.toLowerCase()));
  }, [items, query]);

  return <p>{filteredItems.join(", ")}</p>;
}
```

Regla sana:

- primero escribe el código más simple
- solo introduce `useMemo` si hay coste real o una razón clara de estabilidad derivada
- no lo uses como sustituto mental de `computed`

### `useReducer`

Conviene cuando el estado deja de ser simple y empiezas a tener varias transiciones relacionadas.

```tsx
import { useReducer } from "react";

type CounterAction = { type: "increment" } | { type: "decrement" } | { type: "reset" };

function counterReducer(state: number, action: CounterAction) {
  switch (action.type) {
    case "increment":
      return state + 1;
    case "decrement":
      return state - 1;
    case "reset":
      return 0;
  }
}

export function CounterReducer() {
  const [count, dispatch] = useReducer(counterReducer, 0);

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </div>
  );
}
```

### `useTransition`

Sirve para marcar updates no urgentes y mantener la interfaz más fluida.

```tsx
import { useState, useTransition } from "react";

export function SearchBox({ items }: { items: string[] }) {
  const [query, setQuery] = useState("");
  const [filtered, setFiltered] = useState(items);
  const [isPending, startTransition] = useTransition();

  function handleChange(nextQuery: string) {
    setQuery(nextQuery);

    startTransition(() => {
      setFiltered(items.filter((item) => item.includes(nextQuery)));
    });
  }

  return (
    <div>
      <input value={query} onChange={(event) => handleChange(event.target.value)} />
      {isPending ? <p>Updating...</p> : null}
      <p>{filtered.length} results</p>
    </div>
  );
}
```

### `useDeferredValue`

Es útil cuando quieres que un valor derivado “vaya detrás” de la interacción principal.

```tsx
import { useDeferredValue, useMemo, useState } from "react";

export function DeferredSearch({ items }: { items: string[] }) {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);

  const filtered = useMemo(() => {
    return items.filter((item) => item.includes(deferredQuery));
  }, [items, deferredQuery]);

  return (
    <div>
      <input value={query} onChange={(event) => setQuery(event.target.value)} />
      <p>{filtered.length} results</p>
    </div>
  );
}
```

### `use`

`use` es uno de los hooks modernos más interesantes porque permite leer recursos como promesas o contextos directamente durante render, especialmente en arquitecturas más nuevas con Suspense.

Ejemplo conceptual con promesa:

```tsx
import { Suspense, use } from "react";

const postsPromise = fetch("/api/posts").then((response) => response.json());

function PostsList() {
  const posts = use(postsPromise) as { id: number; title: string }[];

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}

export function PostsPage() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <PostsList />
    </Suspense>
  );
}
```

Qué debes entender:

- `use` no reemplaza todo fetch de cliente clásico
- encaja mejor en flujos modernos con Suspense
- no es el primer hook que vas a usar cada día, pero sí conviene conocerlo

Matiz importante:

- `use` es especialmente natural en arquitecturas modernas compatibles con Suspense
- si tu app cliente ya está bien resuelta con TanStack Query y loading/error explícito, no tienes que forzarlo

### `useId`

Útil para generar ids estables en componentes, sobre todo en web para accesibilidad.

```tsx
import { useId } from "react";

export function EmailField() {
  const id = useId();

  return (
    <div>
      <label htmlFor={id}>Email</label>
      <input id={id} type="email" />
    </div>
  );
}
```

## 5.2 Regla práctica para no perderte con hooks

- `useState`: estado simple local
- `useEffect`: sincronización con sistemas externos
- `useRef`: valor mutable o referencia
- `useContext`: datos compartidos en árbol
- `useReducer`: transiciones más complejas
- `useMemo`: cálculo costoso o valor memoizado
- `useTransition`: updates no urgentes
- `useDeferredValue`: diferir trabajo derivado
- `use`: lectura moderna de recursos en flujos compatibles con Suspense
- `useId`: ids estables

## 5.3 Ejemplos de Suspense

`Suspense` permite declarar una frontera visual mientras React espera algo, normalmente en flujos modernos con `use` o librerías compatibles.

### Ejemplo simple con `use`

```tsx
import { Suspense, use } from "react";

type Post = {
  id: number;
  title: string;
};

const postsPromise: Promise<Post[]> = fetch("/api/posts").then((response) => {
  if (!response.ok) {
    throw new Error("Failed to fetch posts");
  }

  return response.json();
});

function PostsList() {
  const posts = use(postsPromise);

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}

export function PostsPage() {
  return (
    <Suspense fallback={<p>Loading posts...</p>}>
      <PostsList />
    </Suspense>
  );
}
```

### Ejemplo con `ErrorBoundary`

```tsx
import { Component, ReactNode, Suspense, use } from "react";

type Post = {
  id: number;
  title: string;
};

const postsPromise: Promise<Post[]> = fetch("/api/posts").then((response) => {
  if (!response.ok) {
    throw new Error("Failed to fetch posts");
  }

  return response.json();
});

class ErrorBoundary extends Component<
  { children: ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <p>Something went wrong loading posts.</p>;
    }

    return this.props.children;
  }
}

function PostsListWithBoundary() {
  const posts = use(postsPromise);

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}

export function PostsPageWithBoundary() {
  return (
    <ErrorBoundary>
      <Suspense fallback={<p>Loading posts...</p>}>
        <PostsListWithBoundary />
      </Suspense>
    </ErrorBoundary>
  );
}
```

Importante:

- `Suspense` maneja espera
- `ErrorBoundary` maneja errores renderizados en ese subárbol
- no son la misma herramienta

### Suspense anidado

```tsx
import { Suspense, use } from "react";

const userPromise = fetch("/api/me").then((r) => r.json());
const notificationsPromise = fetch("/api/notifications").then((r) => r.json());

function UserProfile() {
  const user = use(userPromise) as { name: string };
  return <h1>Welcome, {user.name}</h1>;
}

function Notifications() {
  const notifications = use(notificationsPromise) as { id: string; title: string }[];

  return (
    <ul>
      {notifications.map((item) => (
        <li key={item.id}>{item.title}</li>
      ))}
    </ul>
  );
}

export function DashboardPage() {
  return (
    <>
      <Suspense fallback={<p>Loading profile...</p>}>
        <UserProfile />
      </Suspense>

      <Suspense fallback={<p>Loading notifications...</p>}>
        <Notifications />
      </Suspense>
    </>
  );
}
```

### Cuándo tiene sentido usarlo

- cuando quieres delegar loading al boundary
- cuando usas flujos modernos compatibles con `use`
- cuando un árbol concreto se beneficia de fallback declarativo

### Cuándo quizá no

- cuando el loading/error de la pantalla necesita ser muy explícito
- cuando el equipo todavía está consolidando fundamentos de React sin Suspense

### Regla editorial del curso

En esta guía, `Suspense` se enseña como herramienta moderna importante, pero no como reemplazo universal de todos los patrones de carga.

## 6. Fetch de datos

```tsx
import { useEffect, useState } from "react";

type Post = {
  id: number;
  title: string;
};

export function Posts() {
  const [items, setItems] = useState<Post[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    async function load() {
      try {
        const response = await fetch("/api/posts");
        const data = (await response.json()) as Post[];
        setItems(data);
      } catch {
        setError("Could not load posts");
      } finally {
        setLoading(false);
      }
    }

    void load();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return (
    <ul>
      {items.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

### Qué limita este enfoque

Este ejemplo es util para aprender, pero en una app real pronto aparecen problemas:

- cache
- retries
- refetch por foco
- invalidación
- duplicacion de loading/error logic

Por eso en el capítulo avanzado entra TanStack Query.

### Recomendación de documentación

Para aprendizaje inicial:

- primero entiende fetch manual

Para app real:

- casi siempre te conviene una capa de estado servidor como TanStack Query

## Errores comunes

- Intentar mutar estado directamente.
- Usar `useEffect` para lógica que podría vivir en el render.
- Derivar estado duplicado innecesario.

## Ejercicios

1. Crea un componente `SearchBox` con estado local.
2. Renderiza una lista de usuarios con `key`.
3. Muestra un loading y luego una lista simulada.

## Preguntas de estudio

1. ¿Que diferencia hay entre una variable normal y estado React?
2. ¿Que casos justifican `useEffect` y cuales no?
3. ¿Por que React piensa mejor en “render” que en “plantilla”?

## Resumen

React web te da el modelo mental base: props entran, estado cambia, React re-renderiza. Esa misma idea viaja despues a React Native y Expo.
