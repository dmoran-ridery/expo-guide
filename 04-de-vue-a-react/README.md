# Capitulo 4: De Vue a React

## Objetivos

- Traducir tu experiencia previa en Vue a conceptos equivalentes en React.
- Entender donde hay similitudes y donde conviene desaprender.

## Documentacion oficial recomendada

- React docs: https://react.dev
- Managing state: https://react.dev/learn/managing-state
- Responding to events: https://react.dev/learn/responding-to-events
- Referencing values with refs: https://react.dev/learn/referencing-values-with-refs
- Synchronizing with Effects: https://react.dev/learn/synchronizing-with-effects
- Passing props to a component: https://react.dev/learn/passing-props-to-a-component
- Component Party React vs Vue: https://component-party.dev/?f=react-vue3

## Mapa del capitulo

Este capitulo ya contiene la explicacion principal. Para estudiarlo como material semi-libro, complementalo con:

- [01-modelo-mental-react-vs-vue.md](./01-modelo-mental-react-vs-vue.md)
- [02-reactividad-y-render.md](./02-reactividad-y-render.md)
- [03-composicion-y-formularios.md](./03-composicion-y-formularios.md)

## 0. Que es Vue, que es React y por que la comparacion importa

Vue y React sirven para construir interfaces basadas en componentes, pero llegan con filosofias distintas:

- Vue suele darte mas estructura desde el inicio.
- React te da un nucleo mas pequeno y deja mas elecciones al equipo.
- Vue separa mucho mejor visualmente template, script y style.
- React mezcla markup y logica dentro de JSX.

La comparacion importa porque, si vienes de Vue, casi todos tus errores iniciales en React nacen de intentar traducir patrones mentalmente en vez de entender la intencion original de React.

## 1. Reactividad

### Vue

```ts
const count = ref(0);
const doubled = computed(() => count.value * 2);
```

### React

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  const doubled = count * 2;

  return (
    <>
      <p>{count}</p>
      <p>{doubled}</p>
      <button onClick={() => setCount((current) => current + 1)}>+</button>
    </>
  );
}
```

Regla practica: en React, si algo puede derivarse durante el render, no lo guardes como estado aparte.

### Equivalente mental de `computed`

En Vue, `computed` es una herramienta de primera clase. En React, la primera pregunta no es “donde pongo mi computed”, sino:

“¿de verdad necesito guardar este valor?”

Muchas veces la respuesta es no.

```tsx
const completedCount = tasks.filter((task) => task.done).length;
```

Solo si el calculo es costoso o dependiente de referencias grandes tiene sentido considerar `useMemo`.

## 2. Minimal template

### Vue

```vue
<template>
  <h1>{{ title }}</h1>
</template>
```

### React

```tsx
export function Title() {
  const title = "Hello React";
  return <h1>{title}</h1>;
}
```

### Expo / React Native

```tsx
import { Text, View } from "react-native";

export function TitleCard() {
  const title = "Hello Expo";

  return (
    <View>
      <Text>{title}</Text>
    </View>
  );
}
```

Regla mental:

- Vue template -> HTML declarativo
- React web -> JSX con DOM
- Expo -> JSX con primitives como `View` y `Text`

## 3. Styling

### Vue con clases

```vue
<div class="card">Hello</div>
```

### React web

```tsx
export function Card() {
  return <div className="card">Hello</div>;
}
```

En React Native no existe `class`, sino estilos con objetos o utilidades como NativeWind.

### Clases condicionales: Vue vs React

Este punto merece atención especial porque en Vue suele sentirse muy natural y en React cambia un poco la ergonomía.

### Vue

```vue
<template>
  <button
    class="btn"
    :class="{
      'btn-active': isActive,
      'btn-disabled': isDisabled
    }"
  >
    Save
  </button>
</template>
```

Vue resuelve esto muy bien con objetos o arrays dentro de `:class`.

### React web con template strings

```tsx
type ButtonProps = {
  isActive: boolean;
  isDisabled: boolean;
};

export function SaveButton({ isActive, isDisabled }: ButtonProps) {
  return (
    <button
      className={`btn ${isActive ? "btn-active" : ""} ${isDisabled ? "btn-disabled" : ""}`}
      disabled={isDisabled}
    >
      Save
    </button>
  );
}
```

### React web con helper

Cuando hay varias clases condicionales, conviene no ensuciar demasiado JSX.

```tsx
type ButtonProps = {
  isActive: boolean;
  isDisabled: boolean;
};

function getButtonClassName(isActive: boolean, isDisabled: boolean) {
  return [
    "btn",
    isActive ? "btn-active" : null,
    isDisabled ? "btn-disabled" : null,
  ]
    .filter(Boolean)
    .join(" ");
}

export function SaveButton({ isActive, isDisabled }: ButtonProps) {
  return (
    <button className={getButtonClassName(isActive, isDisabled)} disabled={isDisabled}>
      Save
    </button>
  );
}
```

### React web con librería tipo `clsx`

En proyectos reales esto suele hacerse con librerías pequeñas como `clsx`.

```tsx
import clsx from "clsx";

type ButtonProps = {
  isActive: boolean;
  isDisabled: boolean;
};

export function SaveButton({ isActive, isDisabled }: ButtonProps) {
  return (
    <button
      className={clsx("btn", {
        "btn-active": isActive,
        "btn-disabled": isDisabled,
      })}
      disabled={isDisabled}
    >
      Save
    </button>
  );
}
```

### Cómo pensar esto al migrar

- En Vue, `:class` es una herramienta integrada y muy elegante.
- En React, `className` sigue siendo simple, pero la ergonomía depende más de cómo compongas strings o helpers.
- Si el componente tiene muchas variantes, conviene extraer la lógica de clases en vez de meter toda la condición dentro del JSX.

### Y en React Native

Con estilos manuales no hablas de clases, sino de composición de estilos:

```tsx
import { Pressable, StyleSheet, Text } from "react-native";

export function NativeButton({
  isActive,
  isDisabled,
}: {
  isActive: boolean;
  isDisabled: boolean;
}) {
  return (
    <Pressable
      disabled={isDisabled}
      style={[
        styles.button,
        isActive && styles.buttonActive,
        isDisabled && styles.buttonDisabled,
      ]}
    >
      <Text style={styles.label}>Save</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    padding: 12,
    borderRadius: 12,
    backgroundColor: "#334155",
  },
  buttonActive: {
    backgroundColor: "#0f766e",
  },
  buttonDisabled: {
    opacity: 0.5,
  },
  label: {
    color: "#fff",
    textAlign: "center",
  },
});
```

La idea es la misma: composición condicional. Lo que cambia es la herramienta concreta.

## 4. Loop

### Vue

```vue
<li v-for="item in items" :key="item.id">{{ item.name }}</li>
```

### React

```tsx
type Item = { id: string; name: string };

export function ItemList({ items }: { items: Item[] }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

### Expo / React Native

```tsx
import { FlatList, Text } from "react-native";

type Item = { id: string; name: string };

export function ItemListNative({ items }: { items: Item[] }) {
  return (
    <FlatList
      data={items}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => <Text>{item.name}</Text>}
    />
  );
}
```

Equivalencia:

- Vue `v-for`
- React web `array.map`
- Expo listas pequeñas con `map`, listas reales con `FlatList`

## 5. Event click

### Vue

```vue
<button @click="increment">+</button>
```

### React

```tsx
<button onClick={increment}>+</button>
```

### Expo / React Native

```tsx
import { Pressable, Text } from "react-native";

<Pressable onPress={increment}>
  <Text>+</Text>
</Pressable>;
```

Regla:

- Vue `@click`
- React web `onClick`
- Expo `onPress`

## 6. DOM ref

```tsx
import { useEffect, useRef } from "react";

export function FocusInput() {
  const inputRef = useRef<HTMLInputElement | null>(null);

  useEffect(() => {
    inputRef.current?.focus();
  }, []);

  return <input ref={inputRef} />;
}
```

### Vue equivalente

```vue
<template>
  <input ref="inputRef" />
</template>

<script setup lang="ts">
import { onMounted, ref } from "vue";

const inputRef = ref<HTMLInputElement | null>(null);

onMounted(() => {
  inputRef.value?.focus();
});
</script>
```

### Expo / React Native equivalente

```tsx
import { useEffect, useRef } from "react";
import { TextInput } from "react-native";

export function FocusInputNative() {
  const inputRef = useRef<TextInput | null>(null);

  useEffect(() => {
    inputRef.current?.focus();
  }, []);

  return <TextInput ref={inputRef} placeholder="Type here" />;
}
```

En web la ref suele apuntar a un nodo DOM. En Expo apunta a un componente nativo como `TextInput`.

## 7. Conditional

### Vue

```vue
<p v-if="loading">Loading...</p>
<p v-else>Done</p>
```

### React

```tsx
export function Status({ loading }: { loading: boolean }) {
  return <p>{loading ? "Loading..." : "Done"}</p>;
}
```

### Expo / React Native

```tsx
import { Text } from "react-native";

export function NativeStatus({ loading }: { loading: boolean }) {
  return <Text>{loading ? "Loading..." : "Done"}</Text>;
}
```

Otra forma muy común en React y Expo:

```tsx
return loading ? <Text>Loading...</Text> : <Text>Done</Text>;
```

## 8. Lifecycle: mount y unmount

### Vue

`onMounted`, `onUnmounted`

### React

```tsx
import { useEffect } from "react";

export function ResizeLogger() {
  useEffect(() => {
    function onResize() {
      console.log(window.innerWidth);
    }

    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);

  return null;
}
```

### Vue equivalente

```ts
import { onMounted, onUnmounted } from "vue";

onMounted(() => {
  window.addEventListener("resize", onResize);
});

onUnmounted(() => {
  window.removeEventListener("resize", onResize);
});
```

### Expo / React Native equivalente

```tsx
import { useEffect } from "react";
import { AppState } from "react-native";

export function AppStateLogger() {
  useEffect(() => {
    const subscription = AppState.addEventListener("change", (nextState) => {
      console.log("App state:", nextState);
    });

    return () => {
      subscription.remove();
    };
  }, []);

  return null;
}
```

La traducción no es “hook de lifecycle por hook de lifecycle”, sino “sincronización con sistema externo”.

## 9. Composicion de componentes

### Props

#### Vue

```vue
<UserBadge name="Daniel" role="admin" />
```

#### React / Expo

```tsx
type UserBadgeProps = {
  name: string;
  role: string;
};

export function UserBadge({ name, role }: UserBadgeProps) {
  return <p>{name} - {role}</p>;
}
```

### Emits

En React se pasa una funcion callback.

#### Vue

```vue
<ConfirmDialog @confirm="handleConfirm" />
```

#### React / Expo

```tsx
type ConfirmDialogProps = {
  onConfirm: () => void;
};

export function ConfirmDialog({ onConfirm }: ConfirmDialogProps) {
  return <button onClick={onConfirm}>Confirm</button>;
}
```

#### Expo / React Native

```tsx
import { Pressable, Text } from "react-native";

export function ConfirmDialogNative({ onConfirm }: { onConfirm: () => void }) {
  return (
    <Pressable onPress={onConfirm}>
      <Text>Confirm</Text>
    </Pressable>
  );
}
```

### Emits: comparación más completa

Si vienes de Vue, esta es una de las traducciones más importantes de todo el capítulo.

#### Vue con `emit`

```vue
<template>
  <button @click="emit('confirm', itemId)">Confirm</button>
</template>

<script setup lang="ts">
const props = defineProps<{
  itemId: string
}>()

const emit = defineEmits<{
  confirm: [id: string]
}>()
</script>
```

Uso:

```vue
<ConfirmDialog :item-id="booking.id" @confirm="handleConfirm" />
```

#### React web con callback prop

```tsx
type ConfirmDialogProps = {
  itemId: string;
  onConfirm: (id: string) => void;
};

export function ConfirmDialog({ itemId, onConfirm }: ConfirmDialogProps) {
  return <button onClick={() => onConfirm(itemId)}>Confirm</button>;
}
```

Uso:

```tsx
<ConfirmDialog itemId={booking.id} onConfirm={handleConfirm} />
```

#### Expo / React Native con callback prop

```tsx
import { Pressable, Text } from "react-native";

type ConfirmDialogNativeProps = {
  itemId: string;
  onConfirm: (id: string) => void;
};

export function ConfirmDialogNative({
  itemId,
  onConfirm,
}: ConfirmDialogNativeProps) {
  return (
    <Pressable onPress={() => onConfirm(itemId)}>
      <Text>Confirm</Text>
    </Pressable>
  );
}
```

### Traducción mental correcta de `emit`

- Vue: el hijo emite un evento nominal
- React: el padre pasa una función y el hijo la invoca

Eso implica una diferencia de estilo:

- Vue nombra eventos como contrato semántico
- React modela la intención como API de props

### Regla de diseño para React

En React conviene que el nombre del callback exprese intención:

- `onConfirm`
- `onSelect`
- `onSubmit`
- `onClose`

No conviene modelarlo como un pseudo-event bus:

- `emitConfirm`
- `triggerEvent`
- `sendMessageToParent`

### Cuándo pasar datos en el callback

Si en Vue harías:

```vue
emit('select', item)
```

En React normalmente harías:

```tsx
onSelect(item)
```

o, si quieres acoplar menos:

```tsx
onSelect(item.id)
```

La segunda opción suele dar componentes más reutilizables y APIs más estables.

### Slots y fallback

El equivalente mas basico es `children`.

#### Vue

```vue
<Panel title="Profile">
  <p>Body content</p>
</Panel>
```

#### React / Expo

```tsx
import { ReactNode } from "react";

type PanelProps = {
  title: string;
  children?: ReactNode;
};

export function Panel({ title, children }: PanelProps) {
  return (
    <section>
      <h2>{title}</h2>
      <div>{children ?? <p>Empty panel</p>}</div>
    </section>
  );
}
```

#### Expo / React Native

```tsx
import { ReactNode } from "react";
import { Text, View } from "react-native";

export function PanelNative({
  title,
  children,
}: {
  title: string;
  children?: ReactNode;
}) {
  return (
    <View>
      <Text>{title}</Text>
      <View>{children ?? <Text>Empty panel</Text>}</View>
    </View>
  );
}
```

### Slot con nombre: aproximacion en React

React no tiene named slots nativos, pero puedes lograr algo parecido con props de render o subcomponentes.

```tsx
import { ReactNode } from "react";

type PageLayoutProps = {
  header?: ReactNode;
  sidebar?: ReactNode;
  children: ReactNode;
};

export function PageLayout({ header, sidebar, children }: PageLayoutProps) {
  return (
    <div>
      <header>{header ?? <p>Default header</p>}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}
```

### Cómo “pasar slots” en React

Si vienes de Vue, esta es la traducción mental más útil:

- slot por defecto -> `children`
- slot con nombre -> prop tipo `header`, `footer`, `sidebar`
- slot más dinámico -> render prop

#### Vue

```vue
<BaseCard>
  <template #header>
    <h2>Madrid</h2>
  </template>

  <p>Body content</p>

  <template #footer>
    <button>Book now</button>
  </template>
</BaseCard>
```

#### React web

```tsx
import { ReactNode } from "react";

type BaseCardProps = {
  header?: ReactNode;
  footer?: ReactNode;
  children: ReactNode;
};

export function BaseCard({ header, footer, children }: BaseCardProps) {
  return (
    <section>
      <header>{header}</header>
      <main>{children}</main>
      <footer>{footer}</footer>
    </section>
  );
}
```

Uso:

```tsx
<BaseCard
  header={<h2>Madrid</h2>}
  footer={<button>Book now</button>}
>
  <p>Body content</p>
</BaseCard>
```

#### Expo / React Native

```tsx
import { ReactNode } from "react";
import { Pressable, Text, View } from "react-native";

type BaseCardNativeProps = {
  header?: ReactNode;
  footer?: ReactNode;
  children: ReactNode;
};

export function BaseCardNative({
  header,
  footer,
  children,
}: BaseCardNativeProps) {
  return (
    <View>
      <View>{header}</View>
      <View>{children}</View>
      <View>{footer}</View>
    </View>
  );
}
```

Uso:

```tsx
<BaseCardNative
  header={<Text>Madrid</Text>}
  footer={
    <Pressable onPress={() => {}}>
      <Text>Book now</Text>
    </Pressable>
  }
>
  <Text>Body content</Text>
</BaseCardNative>
```

### Cuándo usar render props

Si el “slot” necesita recibir datos o funciones desde el componente padre, una render prop suele encajar mejor.

```tsx
import { ReactNode } from "react";

type DialogProps = {
  children: (close: () => void) => ReactNode;
};

export function Dialog({ children }: DialogProps) {
  function close() {
    console.log("close dialog");
  }

  return <div>{children(close)}</div>;
}
```

Uso:

```tsx
<Dialog>
  {(close) => <button onClick={close}>Close</button>}
</Dialog>
```

Esto no es un slot “literal”, pero conceptualmente resuelve un caso donde el contenido inyectado necesita contexto del contenedor.

### Context

```tsx
import { createContext, useContext } from "react";

type Theme = "light" | "dark";

const ThemeContext = createContext<Theme>("light");

export function ThemeLabel() {
  const theme = useContext(ThemeContext);
  return <span>{theme}</span>;
}
```

### Resumen rápido de composición

- Vue props -> React props
- Vue emits -> callback props
- Vue slots -> `children` o props como `header` / `footer`
- Vue provide/inject -> React context

## 10. Formularios

### Input

#### Vue

```vue
<template>
  <input v-model="name" />
</template>

<script setup lang="ts">
import { ref } from "vue";

const name = ref("");
</script>
```

#### React web

```tsx
import { useState } from "react";

export function NameField() {
  const [name, setName] = useState("");

  return <input value={name} onChange={(event) => setName(event.target.value)} />;
}
```

#### Expo / React Native

```tsx
import { useState } from "react";
import { TextInput } from "react-native";

export function NameFieldNative() {
  const [name, setName] = useState("");

  return <TextInput value={name} onChangeText={setName} placeholder="Name" />;
}
```

### Version profesional con `react-hook-form`

Cuando el formulario deja de ser trivial, conviene pasar de `useState` manual a una libreria especializada.

```tsx
import { useForm } from "react-hook-form";

type LoginValues = {
  email: string;
  password: string;
};

export function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<LoginValues>({
    defaultValues: {
      email: "",
      password: "",
    },
  });

  return (
    <form onSubmit={handleSubmit((values) => console.log(values))}>
      <input
        type="email"
        placeholder="Email"
        {...register("email", { required: "Email is required" })}
      />
      {errors.email ? <p>{errors.email.message}</p> : null}

      <input
        type="password"
        placeholder="Password"
        {...register("password", {
          required: "Password is required",
          minLength: { value: 6, message: "Minimum 6 characters" },
        })}
      />
      {errors.password ? <p>{errors.password.message}</p> : null}

      <button type="submit">Login</button>
    </form>
  );
}
```

### Checkbox

#### Vue

```vue
<input v-model="accepted" type="checkbox" />
```

#### React web

```tsx
const [accepted, setAccepted] = useState(false);

<input
  type="checkbox"
  checked={accepted}
  onChange={(event) => setAccepted(event.target.checked)}
/>;
```

#### Expo / React Native

En Expo no existe un checkbox HTML nativo equivalente en `react-native`. Normalmente usas:

- un componente de librería
- un switch
- un patrón visual propio

```tsx
import { Switch } from "react-native";

const [accepted, setAccepted] = useState(false);

<Switch value={accepted} onValueChange={setAccepted} />;
```

### Radio

#### Vue

```vue
<input v-model="role" type="radio" value="user" />
<input v-model="role" type="radio" value="admin" />
```

#### React web

```tsx
const [role, setRole] = useState("user");
```

#### Expo / React Native

En Expo normalmente modelas radios con:

- componentes de librería
- listas seleccionables
- botones segmentados

### Select

#### Vue

```vue
<select v-model="country">
  <option value="es">Spain</option>
  <option value="fr">France</option>
</select>
```

#### React web

```tsx
const [country, setCountry] = useState("es");
```

#### Expo / React Native

En Expo un `select` suele resolverse con:

- picker
- modal selector
- bottom sheet

La traducción no es literal porque la UI móvil no suele usar el mismo control que web.

### Que libreria suele usarse en React real

La mas comun es `react-hook-form`, porque:

- maneja bien formularios grandes
- evita mucho boilerplate
- se integra muy bien con `zod`
- funciona tanto en React web como en React Native

### Resumen rápido de formularios

- Vue `v-model` -> React `value` + `onChange`
- Vue `v-model` móvil mentalmente -> Expo `value` + `onChangeText`
- Formularios pequeños -> estado local
- Formularios reales -> `react-hook-form`

## 11. Fetch data

### Vue

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const items = ref([]);
const loading = ref(true);

onMounted(async () => {
  const response = await fetch("/api/articles");
  items.value = await response.json();
  loading.value = false;
});
</script>
```

### React web

```tsx
import { useEffect, useState } from "react";

type Article = {
  id: string;
  title: string;
};

export function ArticleList() {
  const [items, setItems] = useState<Article[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function load() {
      const response = await fetch("/api/articles");
      const data = (await response.json()) as Article[];
      setItems(data);
      setLoading(false);
    }

    void load();
  }, []);

  if (loading) return <p>Loading...</p>;

  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.title}</li>
      ))}
    </ul>
  );
}
```

### Expo / React Native

```tsx
import { useEffect, useState } from "react";
import { Text, View } from "react-native";

type Article = {
  id: string;
  title: string;
};

export function ArticleListNative() {
  const [items, setItems] = useState<Article[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function load() {
      const response = await fetch("https://example.com/api/articles");
      const data = (await response.json()) as Article[];
      setItems(data);
      setLoading(false);
    }

    void load();
  }, []);

  if (loading) return <Text>Loading...</Text>;

  return (
    <View>
      {items.map((item) => (
        <Text key={item.id}>{item.title}</Text>
      ))}
    </View>
  );
}
```

Regla de producción:

- este patrón sirve para aprender
- en apps reales, luego conviene pasar a TanStack Query

## 12. Otros cambios mentales importantes

- Vue es mas opinionado en plantillas; React te da JSX y composicion mas directa.
- En React, re-render no significa problema por defecto.
- En React, el flujo normal es top-down con props y callbacks.
- Muchos problemas de Vue con watchers se resuelven en React derivando datos durante el render.

## Errores comunes al migrar

- Intentar recrear `computed`, `watch` y `emit` de forma literal.
- Meter demasiado estado en `useState`.
- Pensar que `useEffect` es “donde va toda la logica”.

## Caso de estudio: migrando un filtro de listado

En Vue podrias tener:

- `ref` para query
- `computed` para lista filtrada
- `watch` para side effects

En React, una version sana seria:

```tsx
const [query, setQuery] = useState("");
const filteredItems = items.filter((item) =>
  item.title.toLowerCase().includes(query.toLowerCase())
);
```

Si ademas necesitas sincronizar la query con la URL o con analytics, entonces aparece el side effect. Pero no antes.

## Ejercicios

1. Convierte un componente Vue con props y emit a React.
2. Convierte un `v-for` con `v-if` a JSX.
3. Implementa un formulario de login simple.

## Preguntas de estudio

1. ¿Que patrones de Vue tiendes a sobretraducir cuando empiezas con React?
2. ¿Cuando un valor derivado debe quedarse en render y cuando considerar `useMemo`?
3. ¿Como modelas en React algo parecido a slots con nombre?

## Resumen

No aprendas React traduciendo Vue palabra por palabra. Aprende el modelo mental de React y luego aprovecha todo lo que ya sabes de UI, componentes y arquitectura.

## Tabla resumen: Vue vs React web vs Expo / React Native

| Concepto | Vue | React web | Expo / React Native |
|---|---|---|---|
| Template mínimo | `<template>{{ value }}</template>` | JSX con HTML | JSX con `View` y `Text` |
| Reactividad | `ref`, `reactive`, `computed` | `useState`, valores derivados, a veces `useMemo` | igual que React, pero con primitives nativas |
| Loop | `v-for` | `array.map(...)` | `map(...)` o `FlatList` |
| Condicional | `v-if`, `v-else` | ternarios, `&&`, returns condicionales | igual que React web |
| Evento click | `@click` | `onClick` | `onPress` |
| Ref | `ref="x"` + `onMounted` | `useRef` | `useRef` a componentes nativos |
| Lifecycle | `onMounted`, `onUnmounted` | `useEffect` cuando sincronizas con algo externo | `useEffect` igual, pero contra APIs móviles |
| Props | `defineProps` | props | props |
| Emits | `defineEmits` / `$emit` | callback props | callback props |
| Slot principal | `<slot />` | `children` | `children` |
| Named slots | `#header`, `#footer` | props como `header`, `footer` | props como `header`, `footer` |
| Provide / inject | `provide`, `inject` | context | context |
| `v-model` | `v-model` | `value` + `onChange` | `value` + `onChangeText` |
| Estilos | `class`, `:class`, `:style` | `className`, composición de clases | `style={[...]}` y objetos de estilo |
| Fetch de datos | `onMounted` + refs | `useEffect` o TanStack Query | `useEffect` o TanStack Query |

### Regla final de migración

No busques una traducción 1:1 exacta para todo. Busca la intención:

- “quiero derivar un valor” -> render o `useMemo`
- “quiero reaccionar a un sistema externo” -> `useEffect`
- “quiero pasar contenido al componente” -> `children` o props de composición
- “quiero compartir datos en árbol” -> context

## Tabla resumen: formularios Vue vs React web vs Expo / React Native

| Caso | Vue | React web | Expo / React Native | Nota |
|---|---|---|---|---|
| Input de texto | `v-model` | `value` + `onChange` | `value` + `onChangeText` | En Expo no hay evento DOM `target.value` |
| Checkbox | `v-model` + `type="checkbox"` | `checked` + `onChange` | `Switch` o componente de librería | La UI móvil no suele traducirse 1:1 |
| Radio | `v-model` + `type="radio"` | `checked`/`value` + `onChange` | segmented control, lista seleccionable o librería | En mobile cambia mucho el patrón visual |
| Select | `<select v-model>` | `<select value onChange>` | picker, modal selector o bottom sheet | El control nativo móvil rara vez es igual a web |
| Validación simple | reglas locales o librería | lógica manual o `react-hook-form` | lógica manual o `react-hook-form` | En apps reales, `react-hook-form` suele ganar |
| Formulario anidado | muy natural con reactividad | posible, pero conviene librería | conviene `react-hook-form` + esquema | Aquí React agradece tooling |
| Formulario dinámico | arrays reactivos | `useFieldArray` o lógica manual | `useFieldArray` o librería equivalente | Mucho más mantenible con librería |
| Submit | `@submit.prevent` | `onSubmit` | `handleSubmit` manual con botón/presión | En Expo no existe `<form>` nativo |
| Estado de error | refs/reactividad | estado local o librería | estado local o librería | En Expo importa mucho también el estado visual |

## Tabla resumen: emits Vue vs React / Expo

| Idea | Vue | React web | Expo / React Native | Regla práctica |
|---|---|---|---|---|
| Notificar al padre | `emit('close')` | `onClose()` | `onClose()` | En React se pasa función, no se emite evento nominal |
| Pasar dato al padre | `emit('select', item)` | `onSelect(item)` | `onSelect(item)` | Si puedes, pasa ids o payloads estables |
| API del hijo | `defineEmits` | callback props tipadas | callback props tipadas | La API del componente vive en props |
| Semántica | eventos nombrados | funciones intencionales | funciones intencionales | Piensa en intención, no en “emular emit” |
| Nombres recomendados | `confirm`, `close` | `onConfirm`, `onClose` | `onConfirm`, `onClose` | Prefiere nombres predecibles y consistentes |

## Mega tabla de migración: Vue vs React web vs Expo / React Native

| Tema | Vue | React web | Expo / React Native | Idea clave |
|---|---|---|---|---|
| Componente base | SFC con template/script/style | función con JSX | función con JSX y primitives nativas | React mezcla estructura y lógica en JSX |
| Template | `<template>` | JSX | JSX | En Expo no renderizas HTML |
| Reactividad | `ref`, `reactive` | `useState` | `useState` | React re-renderiza; no “observa” igual que Vue |
| Computed | `computed(...)` | valor derivado o `useMemo` si hace falta | igual | No conviertas todo `computed` a `useMemo` |
| Watch | `watch(...)` | `useEffect` si hay sistema externo | `useEffect` | No traduzcas `watch` a `useEffect` por reflejo |
| Loop | `v-for` | `array.map()` | `map()` o `FlatList` | En mobile las listas grandes suelen ir con `FlatList` |
| Condicional | `v-if`, `v-else` | ternario, `&&`, returns | igual | React usa JavaScript normal |
| Evento | `@click` | `onClick` | `onPress` | Cambia el evento según plataforma |
| Ref | `ref="x"` | `useRef` | `useRef` | En Expo apuntas a componentes nativos |
| Lifecycle | `onMounted`, `onUnmounted` | `useEffect` | `useEffect` | Piensa en sincronización, no en lifecycle literal |
| Props | `defineProps` | props | props | Muy parecido conceptualmente |
| Emits | `defineEmits` / `emit` | callback props | callback props | El padre pasa función, el hijo la ejecuta |
| Slot default | `<slot />` | `children` | `children` | Equivalencia principal |
| Named slots | `#header`, `#footer` | props tipo `header`, `footer` | props tipo `header`, `footer` | React no tiene named slots nativos |
| Provide/inject | `provide`, `inject` | context | context | Mismo problema, distinta API |
| Input | `v-model` | `value` + `onChange` | `value` + `onChangeText` | En Expo no hay DOM event `target.value` |
| Checkbox | `v-model` checkbox | `checked` + `onChange` | `Switch` o librería | Cambia también el patrón visual |
| Select | `<select v-model>` | `<select value onChange>` | picker, modal o lista seleccionable | No suele haber control 1:1 |
| Form submit | `@submit.prevent` | `onSubmit` | botón + handler | En Expo no existe `<form>` nativo |
| Estilos base | `class`, `:class`, `:style` | `className`, helpers | `style`, arrays de estilos, `StyleSheet` | En Expo no hay clases CSS nativas |
| Clases condicionales | `:class="{ active: isActive }"` | `className`, `clsx` | `style={[base, condition && variant]}` | La intención es la misma, cambia la herramienta |
| Fetch básico | `onMounted` + refs | `useEffect` | `useEffect` | En producción conviene capa de estado servidor |
| Datos remotos serios | composables o librerías | TanStack Query | TanStack Query | No metas todo en estado local |
| Estado compartido | store Vue | context o store | context o store | En Expo suele aparecer Zustand |

### Cómo usar esta tabla

- Si buscas una equivalencia directa, mira la columna central.
- Si trabajas en mobile, mira siempre la columna de Expo antes de asumir que web y native son iguales.
- Si una equivalencia no es literal, prioriza la intención del patrón y no la sintaxis.
