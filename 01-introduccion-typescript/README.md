# Capitulo 1: Introduccion a TypeScript

## Objetivos

- Entender por que TypeScript mejora la experiencia en React y Expo.
- Aprender tipos basicos, composicion de tipos y generics.
- Escribir funciones y componentes con tipos legibles.

## Documentacion oficial recomendada

- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/index.html
- TypeScript for JavaScript Programmers: https://www.typescriptlang.org/docs/handbook/typescript-from-scratch

## 1. Que problema resuelve TypeScript

JavaScript te deja mover rapido, pero tambien te deja equivocarte rapido. TypeScript agrega tipos estaticos para que muchos errores aparezcan antes de ejecutar la app.

```ts
function formatPrice(value: number, currency: string) {
  return `${currency} ${value.toFixed(2)}`;
}

formatPrice(12.5, "USD");
```

Si intentas pasar `"12.5"` como string, TypeScript avisa antes.

### Por que esto importa tanto en React y Expo

En una app de UI moderna los errores no aparecen solo en una funcion aislada. Aparecen en fronteras:

- una pantalla espera un objeto y recibe otro
- un componente cree que una prop siempre existe y no existe
- una respuesta de API cambia silenciosamente
- una ruta espera parametros concretos
- una store guarda un shape distinto del que consume la UI

TypeScript te obliga a hacer explicitos esos contratos.

## 1.1 De JavaScript flexible a TypeScript mantenible

Este codigo funciona en JavaScript hasta que explota:

```ts
function printUser(user: any) {
  return `${user.name} (${user.role.toUpperCase()})`;
}
```

El problema no es solo `any`. El problema es que no hay contrato.

```ts
type User = {
  name: string;
  role: "admin" | "editor" | "reader";
};

function printUser(user: User) {
  return `${user.name} (${user.role.toUpperCase()})`;
}
```

Ahora tu modelo comunica intencion, limita estados invalidos y mejora autocompletado.

## 2. Tipos basicos

```ts
const appName: string = "Expo Guide";
const version: number = 1;
const isReady: boolean = true;
const tags: string[] = ["expo", "react-native"];
```

No te obsesiones con tipar primitivas a mano cuando TypeScript ya puede inferirlas:

```ts
const courseName = "Expo Guide";
const lessons = 24;
const published = true;
```

Aqui TypeScript infiere `string`, `number` y `boolean`.

## 2.1 Arrays, tuplas y records

```ts
const coordinates: [number, number] = [40.4168, -3.7038];

const labelsByLocale: Record<string, string> = {
  es: "Inicio",
  en: "Home",
};
```

Las tuplas sirven cuando el orden importa. `Record` sirve cuando modelas diccionarios.

## 3. Objetos, interfaces y type aliases

Usa `interface` cuando modelas contratos de objetos. Usa `type` cuando necesitas unir tipos o construir composiciones mas flexibles.

```ts
interface User {
  id: string;
  name: string;
  isAdmin: boolean;
}

type LoadingState = "idle" | "loading" | "success" | "error";
```

### Regla practica

- `interface` para objetos extendibles y APIs de componentes
- `type` para unions, utilidades y composicion expresiva

```ts
interface BaseEntity {
  id: string;
}

interface Place extends BaseEntity {
  title: string;
}

type ThemeMode = "light" | "dark";
type Identifier = string | number;
```

## 4. Union types y narrowing

```ts
type ApiResult =
  | { status: "success"; data: string[] }
  | { status: "error"; message: string };

function renderResult(result: ApiResult) {
  if (result.status === "success") {
    return result.data.join(", ");
  }

  return result.message;
}
```

El chequeo de `result.status` hace narrowing automaticamente.

### Discriminated unions en UI real

Este patron es muy util para estados de pantalla:

```ts
type ScreenState<T> =
  | { kind: "idle" }
  | { kind: "loading" }
  | { kind: "success"; data: T }
  | { kind: "error"; message: string };

function renderPlacesState(state: ScreenState<string[]>) {
  switch (state.kind) {
    case "idle":
      return "Nothing loaded yet";
    case "loading":
      return "Loading...";
    case "success":
      return state.data.join(", ");
    case "error":
      return state.message;
  }
}
```

## 5. Generics

Los generics son clave para hooks, utilidades y repositorios.

```ts
function wrapInArray<T>(value: T): T[] {
  return [value];
}

const ids = wrapInArray("abc");
const numbers = wrapInArray(123);
```

### Generics en una funcion util de API

```ts
type ApiResponse<T> = {
  data: T;
  meta: {
    requestId: string;
  };
};

async function fetchJson<T>(url: string): Promise<ApiResponse<T>> {
  const response = await fetch(url);
  return (await response.json()) as ApiResponse<T>;
}
```

El generic `T` permite que la misma utilidad sirva para usuarios, reservas o lugares.

## 6. Tipando props en React

```tsx
type ButtonProps = {
  label: string;
  disabled?: boolean;
  onPress: () => void;
};

export function Button({ label, disabled = false, onPress }: ButtonProps) {
  return (
    <button disabled={disabled} onClick={onPress}>
      {label}
    </button>
  );
}
```

### Props mas realistas

```tsx
type PlaceCardProps = {
  title: string;
  description?: string;
  tags: string[];
  onPress: (id: string) => void;
  placeId: string;
};

export function PlaceCard({
  title,
  description,
  tags,
  onPress,
  placeId,
}: PlaceCardProps) {
  return (
    <button onClick={() => onPress(placeId)}>
      <strong>{title}</strong>
      {description ? <p>{description}</p> : null}
      <small>{tags.join(" · ")}</small>
    </button>
  );
}
```

## 7. Utilidades comunes

```ts
interface Profile {
  id: string;
  name: string;
  bio: string;
}

type ProfilePreview = Pick<Profile, "id" | "name">;
type EditableProfile = Partial<Profile>;
type RequiredProfile = Required<Profile>;
```

### Otras utilidades frecuentes

```ts
type PublicProfile = Omit<Profile, "bio">;

type MaybeProfile = Profile | null;

type UpdateProfilePayload = Partial<Pick<Profile, "name" | "bio">>;
```

## 7.1 `unknown` vs `any`

Si recibes algo no confiable, `unknown` suele ser mejor que `any`.

```ts
function parseValue(value: unknown) {
  if (typeof value === "string") {
    return value.trim();
  }

  return "";
}
```

`unknown` te obliga a validar antes de usar.

## 7.2 Tipando funciones async

```ts
type Session = {
  token: string;
  userId: string;
};

async function login(email: string, password: string): Promise<Session> {
  return {
    token: "token-123",
    userId: "user-1",
  };
}
```

## 8. Errores comunes

- Tipar todo de forma manual aunque TypeScript ya puede inferirlo.
- Abusar de `any`.
- Usar `as` para silenciar errores en vez de corregir el modelo.
- Mezclar DTOs de API con modelos de UI sin transformacion.
- Tipar mal `null` y `undefined` en datos asincronos.
- Hacer tipos tan abstractos que nadie entiende el dominio.

## 9. Ejemplo realista para Expo

```ts
type Coordinates = {
  latitude: number;
  longitude: number;
};

type PlaceDto = {
  id: string;
  title: string;
  coords: Coordinates;
};

type PlaceCardProps = {
  place: PlaceDto;
  onSelect: (id: string) => void;
};

function PlaceCard({ place, onSelect }: PlaceCardProps) {
  return {
    title: place.title,
    open: () => onSelect(place.id),
  };
}
```

### Version mejor modelada para una app real

```ts
type PlaceDto = {
  id: string;
  title: string;
  latitude: number;
  longitude: number;
  image_url?: string;
};

type Place = {
  id: string;
  title: string;
  coordinates: {
    lat: number;
    lng: number;
  };
  imageUrl: string | null;
};

function mapPlaceDtoToDomain(dto: PlaceDto): Place {
  return {
    id: dto.id,
    title: dto.title,
    coordinates: {
      lat: dto.latitude,
      lng: dto.longitude,
    },
    imageUrl: dto.image_url ?? null,
  };
}
```

Ese mapper parece simple, pero evita que toda tu UI dependa del shape remoto.

## Ejercicios

1. Crea un tipo `ThemeMode` con `"light"` y `"dark"`.
2. Modela una respuesta de login con union types.
3. Escribe una funcion generica `firstItem<T>`.
4. Modela un DTO de reserva y un modelo de dominio transformado.

## Soluciones guia

```ts
type ThemeMode = "light" | "dark";

type LoginResult =
  | { ok: true; token: string }
  | { ok: false; error: string };

function firstItem<T>(items: T[]): T | undefined {
  return items[0];
}
```

```ts
type BookingDto = {
  id: string;
  booked_at: string;
  total_price: number;
};

type Booking = {
  id: string;
  bookedAt: string;
  totalPrice: number;
};

function mapBookingDto(dto: BookingDto): Booking {
  return {
    id: dto.id,
    bookedAt: dto.booked_at,
    totalPrice: dto.total_price,
  };
}
```

## Resumen

TypeScript no es un adorno. En React y Expo te ayuda a modelar props, respuestas de API, estado y contratos entre capas. La regla practica es simple: tipa fuerte en fronteras importantes y deja que la inferencia haga el resto.

## Preguntas de estudio

1. ¿Donde te conviene tipar fuerte aunque TypeScript ya infiera cosas?
2. ¿Por que `unknown` suele ser mejor que `any` en fronteras no confiables?
3. ¿Que ventaja aporta mapear DTOs a modelos de dominio?
