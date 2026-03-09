# Capítulo 12: Axios y TanStack Query en Expo

## Objetivos

- Entender qué resuelve Axios y qué resuelve TanStack Query.
- Saber cuándo usar uno, cuándo usar el otro y cuándo combinarlos.
- Implementar una base sana de networking en una app Expo.

## Documentación oficial recomendada

- Axios: https://axios-http.com/
- TanStack Query React: https://tanstack.com/query/latest/docs/framework/react
- Expo docs: https://docs.expo.dev/

## 1. La confusión más común

Muchos developers comparan `Axios` y `TanStack Query` como si fueran alternativas directas. No lo son.

- `Axios` es un cliente HTTP.
- `TanStack Query` es una librería para gestionar estado servidor.

Eso significa que compiten solo en la cabeza de quien todavía no separó:

- transporte de datos
- gestión de datos remotos

## 2. Qué es Axios

Axios es una librería para hacer peticiones HTTP con una API cómoda.

Te da cosas como:

- `baseURL`
- interceptors
- timeout
- headers centralizados
- parsing consistente de respuestas

Ejemplo:

```ts
import axios from "axios";

export const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 10000,
});
```

## 3. Qué es TanStack Query

TanStack Query no sustituye a Axios. Se apoya en una función que obtiene datos y luego resuelve:

- caché
- loading
- error
- retries
- refetch
- invalidation
- sincronización remota

Ejemplo:

```ts
import { useQuery } from "@tanstack/react-query";

function fetchPlaces() {
  return api.get("/places").then((response) => response.data);
}

export function usePlacesQuery() {
  return useQuery({
    queryKey: ["places"],
    queryFn: fetchPlaces,
  });
}
```

## 4. TanStack Query vs Axios

### Axios resuelve

- cómo llamar a una API
- cómo configurar headers
- cómo centralizar auth headers
- cómo manejar interceptores

### TanStack Query resuelve

- cómo cachear datos remotos
- cómo saber si algo está cargando
- cómo invalidar después de una mutation
- cómo refetchar al volver a foco
- cómo evitar lógica repetida en componentes

### Lo importante para no confundirte

Axios vive cerca del transporte.

TanStack Query vive cerca del ciclo de vida del dato remoto.

## 5. Regla práctica

La comparación correcta no es:

- `Axios vs TanStack Query`

La comparación correcta suele ser:

- `fetch vs Axios`
- `estado remoto manual vs TanStack Query`

## 6. Cuándo usar solo Axios

Usa solo Axios cuando:

- estás en una prueba pequeña
- haces una llamada aislada
- todavía no necesitas caché ni invalidation
- quieres entender primero el flujo básico de networking

Ejemplo:

```ts
export async function login(email: string, password: string) {
  const response = await api.post("/login", { email, password });
  return response.data;
}
```

## 7. Cuándo usar Axios + TanStack Query

Esta es la opción más común en una app Expo real.

Usa ambos cuando:

- hay listados remotos
- hay detalle remoto
- hay mutations
- necesitas retries
- quieres invalidation limpia
- quieres separar bien fetch y estado servidor

## 8. Cuándo ni siquiera necesitas Axios

Si tu app es pequeña o prefieres menos dependencias, puedes usar `fetch` con TanStack Query.

```ts
async function fetchPlaces() {
  const response = await fetch("https://api.example.com/places");

  if (!response.ok) {
    throw new Error("Could not fetch places");
  }

  return response.json();
}
```

Aquí TanStack Query sigue aportando valor aunque no uses Axios.

## 9. Arquitectura recomendada en Expo

Una forma sana de organizarlo:

```text
shared/
  lib/
    api.ts
features/
  places/
    infrastructure/
      fetchPlaces.ts
    application/
      getPlaces.ts
    presentation/
      hooks/
        usePlaces.ts
```

### Responsabilidad de cada pieza

- `api.ts`: instancia Axios común
- `fetchPlaces.ts`: llamada HTTP concreta
- `getPlaces.ts`: caso de uso, validación y mapping
- `usePlaces.ts`: integración con TanStack Query

## 10. Axios en Expo: base profesional

### Instancia compartida

```ts
import axios from "axios";

export const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 10000,
  headers: {
    "Content-Type": "application/json",
  },
});
```

### Interceptor de token

```ts
import { useSessionStore } from "@/shared/stores/sessionStore";

api.interceptors.request.use((config) => {
  const token = useSessionStore.getState().token;

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});
```

### Manejo de errores centralizado

```ts
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      useSessionStore.getState().signOut();
    }

    return Promise.reject(error);
  }
);
```

## 11. Ejemplo completo con Axios + TanStack Query

### Cliente HTTP

```ts
import axios from "axios";

export const api = axios.create({
  baseURL: "https://api.example.com",
});
```

### Fetcher

```ts
export async function fetchPlacesDto() {
  const response = await api.get("/places");
  return response.data;
}
```

### Query hook

```ts
import { useQuery } from "@tanstack/react-query";

export function usePlaces() {
  return useQuery({
    queryKey: ["places"],
    queryFn: fetchPlacesDto,
  });
}
```

Si el backend cambia shape o naming:

- no dejes esa responsabilidad en el componente
- valida y transforma antes de llegar a presentation

### Screen

```tsx
import { FlatList, Text, View } from "react-native";

export function PlacesScreen() {
  const { data = [], isLoading, isError, refetch } = usePlaces();

  if (isLoading) {
    return <Text>Loading...</Text>;
  }

  if (isError) {
    return (
      <View>
        <Text>Something went wrong</Text>
        <Text onPress={() => void refetch()}>Retry</Text>
      </View>
    );
  }

  return (
    <FlatList
      data={data}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => <Text>{item.title}</Text>}
    />
  );
}
```

## 12. Mutation con invalidation

```ts
import { useMutation, useQueryClient } from "@tanstack/react-query";

async function createBooking(payload: { placeId: string; date: string }) {
  const response = await api.post("/bookings", payload);
  return response.data;
}

export function useCreateBooking() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createBooking,
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: ["bookings"] });
    },
  });
}
```

Aquí Axios hace el `POST`, pero TanStack Query mantiene coherente el estado remoto del resto de la app.

## 13. Errores comunes

- meter toda la lógica remota en Zustand
- usar Axios solo para luego duplicar loading/error/retry manualmente
- usar TanStack Query para estado local puro
- no centralizar headers o token
- no invalidar queries después de mutations

## 14. Caso de estudio

Supón una app Expo de reservas:

- login
- listado de lugares
- detalle
- crear reserva
- cancelar reserva

Una distribución sana sería:

- Axios para transporte HTTP
- TanStack Query para places, bookings y detail queries
- Zustand para sesión
- `react-hook-form` para formularios

## 15. Preguntas de estudio

1. ¿Qué problema resuelve Axios que TanStack Query no resuelve?
2. ¿Qué problema resuelve TanStack Query que Axios no resuelve?
3. ¿Cuándo basta `fetch` y cuándo prefieres Axios?
4. ¿Qué parte de tu app actual está modelando mal estado remoto?

## Resumen

`Axios` y `TanStack Query` no son enemigos. En Expo, lo más común es combinarlos: Axios para hablar con la red y TanStack Query para gobernar el estado remoto de forma consistente.
