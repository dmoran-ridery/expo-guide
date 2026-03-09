# Capitulo 6: Expo avanzado

## Objetivos

- Construir features reales sobre Expo moderno.
- Entender las librerias y patrones que mas se usan en apps productivas.

## Documentación oficial recomendada

- Expo Router: https://docs.expo.dev/router/introduction
- Expo Notifications: https://docs.expo.dev/versions/latest/sdk/notifications
- Expo Location: https://docs.expo.dev/versions/latest/sdk/location
- Expo Camera: https://docs.expo.dev/versions/latest/sdk/camera
- Expo ImagePicker: https://docs.expo.dev/versions/latest/sdk/imagepicker/
- Expo Application Services: https://docs.expo.dev/eas/
- EAS Build: https://docs.expo.dev/build/introduction/
- TanStack Query React docs: https://tanstack.com/query/latest/docs/framework/react
- Zustand docs: https://zustand.docs.pmnd.rs/
- NativeWind docs: https://www.nativewind.dev/docs
- React Native Paper getting started: https://callstack.github.io/react-native-paper/docs/guides/getting-started
- React Navigation getting started: https://reactnavigation.org/docs/getting-started
- React Hook Form docs: https://react-hook-form.com/
- Zod docs: https://zod.dev/
- Zod basic usage: https://zod.dev/basics

## Mapa del capítulo

Este capítulo es el núcleo profesional del curso. Para convertirlo en una lectura más modular, estudia también:

- [01-datos-estado-y-cache.md](./01-datos-estado-y-cache.md)
- [02-routing-auth-y-formularios.md](./02-routing-auth-y-formularios.md)
- [03-capacidades-nativas-y-tiempo-real.md](./03-capacidades-nativas-y-tiempo-real.md)
- [04-operacion-ui-y-escalado.md](./04-operacion-ui-y-escalado.md)
- [../12-axios-y-tanstack-query/README.md](../12-axios-y-tanstack-query/README.md)
- [../13-expo-con-sentry/README.md](../13-expo-con-sentry/README.md)
- [../14-publicaciones-ota-en-expo/README.md](../14-publicaciones-ota-en-expo/README.md)

## 0. Qué problema resuelve cada librería de este capítulo

- Axios: cliente HTTP con configuración e interceptores más cómodos.
- TanStack Query: estado servidor, cache, refetch e invalidation.
- Zustand: estado cliente compartido y ligero.
- NativeWind: velocidad y consistencia al estilizar.
- React Native Paper: componentes listos y consistentes.
- Zod: validación de datos de entrada y salida.

La razon de incluirlas en el curso no es porque siempre sean obligatorias, sino porque cubren un set de problemas extremadamente comunes en apps Expo reales.

### Advertencia metodológica

No construyas una app metiendo librerias por moda. Primero identifica el problema. Luego elige la herramienta.

## 1. Axios

```ts
import axios from "axios";

export const api = axios.create({
  baseURL: "https://api.example.com",
  timeout: 10000,
});
```

Centraliza configuracion, interceptores y auth headers.

### Cuándo sigue valiendo la pena

`fetch` nativo existe y sirve. Aun asi Axios sigue apareciendo mucho porque:

- hace cómoda la configuración global
- simplifica interceptores
- da una API estable y conocida en muchos equipos

No es obligatoria. Es una decision de ergonomia.

## 2. TanStack Query

```tsx
import { useQuery } from "@tanstack/react-query";

async function fetchPlaces() {
  const response = await api.get("/places");
  return response.data;
}

export function usePlacesQuery() {
  return useQuery({
    queryKey: ["places"],
    queryFn: fetchPlaces,
  });
}
```

Recomendación fuerte:

- usa `queryKey` estables y expresivas
- no mezcles datos remotos importantes dentro de stores cliente
- centraliza fetchers y validación en capas claras

### Por qué cambia tanto la calidad de una app

Antes de TanStack Query, muchos equipos mezclaban:

- loading
- error
- cache
- retry
- refetch on focus
- invalidation

todo dentro de componentes. Eso escala mal. TanStack Query toma esa responsabilidad y la vuelve sistematica.

### Qué debes guardar y qué no

Buenos casos:

- listados remotos
- detalle de entidad
- mutations con invalidacion
- cache temporal

Malos casos:

- si el usuario abrio o cerro un modal
- preferencia de tema
- filtros puramente locales sin dependencia remota

### Mutation realista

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

Buena práctica adicional:

- una mutation importante casi siempre debería invalidar o actualizar caché de forma explícita
- no dejes a la UI “adivinando” si los datos remotos ya cambiaron

Ventajas:

- cache
- retries
- invalidation
- loading/error state

## 3. Zustand

Ideal para estado cliente pequeno o mediano.

Qué es exactamente: una librería mínima de store global basada en hooks, con muy poca ceremonia.

Por qué se implementa tanto:

- curva de aprendizaje baja
- poco boilerplate
- fácil persistencia
- muy buena ergonomía para estado cliente

Cuándo no usarlo:

- cuando el estado vive bien dentro de un componente
- cuando realmente estas modelando cache servidor y deberias usar TanStack Query

```ts
import { create } from "zustand";

type SessionState = {
  token: string | null;
  setToken: (token: string | null) => void;
};

export const useSessionStore = create<SessionState>((set) => ({
  token: null,
  setToken: (token) => set({ token }),
}));
```

### Un ejemplo más realista con acciones de dominio

```ts
type SessionUser = {
  id: string;
  name: string;
};

type SessionStore = {
  token: string | null;
  user: SessionUser | null;
  signIn: (payload: { token: string; user: SessionUser }) => void;
  signOut: () => void;
};

export const useSessionStore = create<SessionStore>((set) => ({
  token: null,
  user: null,
  signIn: ({ token, user }) => set({ token, user }),
  signOut: () => set({ token: null, user: null }),
}));
```

Observa la diferencia entre guardar “valores sueltos” y modelar un pequeño lenguaje de acciones.

## 4. NativeWind

Qué es: una capa para usar clases utilitarias al estilo Tailwind en React Native.

Por qué se implementa:

- acelera UI
- evita hojas de estilo largas en componentes simples
- da consistencia al spacing y layout

```tsx
import { Text, View } from "react-native";

export function Badge() {
  return (
    <View className="rounded-full bg-blue-600 px-3 py-1">
      <Text className="text-white">New</Text>
    </View>
  );
}
```

## 5. React Native Paper

Buena opcion cuando quieres componentes accesibles y consistentes.

Qué es: una librería de componentes UI mantenida alrededor del ecosistema React Native.

Por qué se implementa:

- reduce tiempo de UI base
- da primitives mas maduras
- ayuda a equipos que aun no tienen design system propio

```tsx
import { Button, Card, Text } from "react-native-paper";

export function PlaceCard() {
  return (
    <Card>
      <Card.Content>
        <Text variant="titleMedium">City Center</Text>
      </Card.Content>
      <Card.Actions>
        <Button onPress={() => {}}>Open</Button>
      </Card.Actions>
    </Card>
  );
}
```

## 6. Expo Router y stacks

```tsx
import { Stack } from "expo-router";

export default function AppLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: "Home" }} />
      <Stack.Screen name="details/[id]" options={{ title: "Details" }} />
    </Stack>
  );
}
```

## 7. Proteccion de rutas y auth

```tsx
import { Redirect, Stack } from "expo-router";

export default function ProtectedLayout() {
  const token = useSessionStore((state) => state.token);

  if (!token) {
    return <Redirect href="/login" />;
  }

  return <Stack />;
}
```

### Arquitectura recomendada para auth

- token y usuario minimo en store cliente
- perfil remoto en TanStack Query si depende del backend
- layout protegido como frontera de navegacion
- forms de login separados de reglas de session

## 8. Formularios con validacion

En apps reales, hacer formularios manualmente con muchos `useState` escala mal. Por eso `react-hook-form` se implementa tanto: reduce rerenders, organiza validacion y simplifica formularios complejos.

### Formulario simple

```ts
import { z } from "zod";

export const loginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(6),
});
```

### Formulario simple con `react-hook-form`

```tsx
import { Controller, useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { Pressable, Text, TextInput, View } from "react-native";
import { z } from "zod";

const loginSchema = z.object({
  email: z.string().email("Invalid email"),
  password: z.string().min(6, "Minimum 6 characters"),
});

type LoginFormValues = z.infer<typeof loginSchema>;

export function LoginForm() {
  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormValues>({
    resolver: zodResolver(loginSchema),
    defaultValues: {
      email: "",
      password: "",
    },
  });

  async function onSubmit(values: LoginFormValues) {
    console.log("submit", values);
  }

  return (
    <View style={{ gap: 12 }}>
      <Controller
        control={control}
        name="email"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            autoCapitalize="none"
            keyboardType="email-address"
            onBlur={onBlur}
            onChangeText={onChange}
            placeholder="Email"
            value={value}
            style={{ borderWidth: 1, borderColor: "#ccc", padding: 12, borderRadius: 8 }}
          />
        )}
      />
      {errors.email ? <Text>{errors.email.message}</Text> : null}

      <Controller
        control={control}
        name="password"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            secureTextEntry
            onBlur={onBlur}
            onChangeText={onChange}
            placeholder="Password"
            value={value}
            style={{ borderWidth: 1, borderColor: "#ccc", padding: 12, borderRadius: 8 }}
          />
        )}
      />
      {errors.password ? <Text>{errors.password.message}</Text> : null}

      <Pressable
        disabled={isSubmitting}
        onPress={handleSubmit(onSubmit)}
        style={{ backgroundColor: "#111", padding: 14, borderRadius: 8 }}
      >
        <Text style={{ color: "#fff", textAlign: "center" }}>
          {isSubmitting ? "Submitting..." : "Login"}
        </Text>
      </Pressable>
    </View>
  );
}
```

### Formulario anidado

```ts
export const profileSchema = z.object({
  name: z.string().min(2),
  address: z.object({
    city: z.string(),
    country: z.string(),
  }),
});
```

### Formulario anidado con `react-hook-form`

```tsx
import { Controller, useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { Text, TextInput, View } from "react-native";
import { z } from "zod";

const profileSchema = z.object({
  name: z.string().min(2, "Name too short"),
  address: z.object({
    city: z.string().min(2, "City required"),
    country: z.string().min(2, "Country required"),
  }),
});

type ProfileFormValues = z.infer<typeof profileSchema>;

export function ProfileForm() {
  const {
    control,
    handleSubmit,
    formState: { errors },
  } = useForm<ProfileFormValues>({
    resolver: zodResolver(profileSchema),
    defaultValues: {
      name: "",
      address: {
        city: "",
        country: "",
      },
    },
  });

  return (
    <View style={{ gap: 12 }}>
      <Controller
        control={control}
        name="name"
        render={({ field: { onChange, value } }) => (
          <TextInput value={value} onChangeText={onChange} placeholder="Name" />
        )}
      />
      {errors.name ? <Text>{errors.name.message}</Text> : null}

      <Controller
        control={control}
        name="address.city"
        render={({ field: { onChange, value } }) => (
          <TextInput value={value} onChangeText={onChange} placeholder="City" />
        )}
      />
      {errors.address?.city ? <Text>{errors.address.city.message}</Text> : null}

      <Controller
        control={control}
        name="address.country"
        render={({ field: { onChange, value } }) => (
          <TextInput value={value} onChangeText={onChange} placeholder="Country" />
        )}
      />
      {errors.address?.country ? <Text>{errors.address.country.message}</Text> : null}

      <Text onPress={handleSubmit((values) => console.log(values))}>Save profile</Text>
    </View>
  );
}
```

### Que hace `Controller`

En React Native muchos inputs no usan exactamente la API nativa de formularios web. `Controller` sirve para adaptar componentes controlados al sistema de `react-hook-form`.

### Formulario dinamico

```ts
export const tripSchema = z.object({
  title: z.string(),
  stops: z.array(
    z.object({
      name: z.string(),
      date: z.string(),
    })
  ),
});
```

### Formulario dinamico con `useFieldArray`

```tsx
import { Controller, useFieldArray, useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { Pressable, Text, TextInput, View } from "react-native";
import { z } from "zod";

const tripSchema = z.object({
  title: z.string().min(3, "Title too short"),
  stops: z
    .array(
      z.object({
        name: z.string().min(2, "Stop name required"),
        date: z.string().min(4, "Date required"),
      })
    )
    .min(1, "At least one stop is required"),
});

type TripFormValues = z.infer<typeof tripSchema>;

export function TripForm() {
  const {
    control,
    handleSubmit,
    formState: { errors },
  } = useForm<TripFormValues>({
    resolver: zodResolver(tripSchema),
    defaultValues: {
      title: "",
      stops: [{ name: "", date: "" }],
    },
  });

  const { fields, append, remove } = useFieldArray({
    control,
    name: "stops",
  });

  return (
    <View style={{ gap: 12 }}>
      <Controller
        control={control}
        name="title"
        render={({ field: { onChange, value } }) => (
          <TextInput value={value} onChangeText={onChange} placeholder="Trip title" />
        )}
      />
      {errors.title ? <Text>{errors.title.message}</Text> : null}

      {fields.map((field, index) => (
        <View key={field.id} style={{ gap: 8, padding: 12, borderWidth: 1, borderColor: "#ddd" }}>
          <Controller
            control={control}
            name={`stops.${index}.name`}
            render={({ field: { onChange, value } }) => (
              <TextInput value={value} onChangeText={onChange} placeholder="Stop name" />
            )}
          />
          <Controller
            control={control}
            name={`stops.${index}.date`}
            render={({ field: { onChange, value } }) => (
              <TextInput value={value} onChangeText={onChange} placeholder="Date" />
            )}
          />

          <Pressable onPress={() => remove(index)}>
            <Text>Remove stop</Text>
          </Pressable>
        </View>
      ))}

      <Pressable onPress={() => append({ name: "", date: "" })}>
        <Text>Add stop</Text>
      </Pressable>

      {errors.stops?.root ? <Text>{errors.stops.root.message}</Text> : null}

      <Pressable onPress={handleSubmit((values) => console.log(values))}>
        <Text>Save trip</Text>
      </Pressable>
    </View>
  );
}
```

### Donde suele romperse este tipo de formulario

- indices mal usados como key
- validacion solo parcial
- defaults incompletos
- remover items sin pensar en errores y foco

### Regla practica para elegir estrategia

- Formulario pequeno y aislado: puedes usar estado local.
- Formulario mediano con validacion: `react-hook-form` casi siempre gana.
- Formulario complejo, dinamico o anidado: `react-hook-form` + `zod` es una combinacion muy solida.

## 9. Loading states y suspense

No todo loading requiere suspense. Usa suspense cuando el flujo y tooling lo hagan realmente legible. Para la mayoria de pantallas, skeletons y estados controlados siguen siendo la opcion mas clara.

### Estrategia practica

- primera version: loading/error/empty explicitos
- suspense: solo cuando realmente simplifica composicion
- skeletons: cuando importa mucho la continuidad visual

### Ejemplo de Suspense en React Native / Expo

```tsx
import { Suspense, use } from "react";
import { FlatList, Text, View } from "react-native";

type Place = {
  id: string;
  title: string;
};

const placesPromise: Promise<Place[]> = fetch("https://example.com/api/places").then((response) => {
  if (!response.ok) {
    throw new Error("Failed to fetch places");
  }

  return response.json();
});

function PlacesList() {
  const places = use(placesPromise);

  return (
    <FlatList
      data={places}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => <Text>{item.title}</Text>}
    />
  );
}

export function PlacesScreenWithSuspense() {
  return (
    <Suspense
      fallback={
        <View style={{ padding: 16 }}>
          <Text>Loading places...</Text>
        </View>
      }
    >
      <PlacesList />
    </Suspense>
  );
}
```

### Ejemplo con TanStack Query y Suspense

```tsx
import { Suspense } from "react";
import { Text } from "react-native";
import { useSuspenseQuery } from "@tanstack/react-query";

async function fetchPlacesSuspense() {
  const response = await fetch("https://example.com/api/places");

  if (!response.ok) {
    throw new Error("Failed to fetch places");
  }

  return response.json() as Promise<{ id: string; title: string }[]>;
}

function PlacesSuspenseList() {
  const { data } = useSuspenseQuery({
    queryKey: ["places"],
    queryFn: fetchPlacesSuspense,
  });

  return (
    <>
      {data.map((place) => (
        <Text key={place.id}>{place.title}</Text>
      ))}
    </>
  );
}

export function PlacesSuspensePage() {
  return (
    <Suspense fallback={<Text>Loading places...</Text>}>
      <PlacesSuspenseList />
    </Suspense>
  );
}
```

### Regla práctica

- `Suspense` puede quedar muy limpio en árboles acotados
- no reemplaza automáticamente todos los `isLoading` e `isError`
- en Expo vale la pena cuando mejora composición, no por moda

### Advertencia útil para documentación

Si enseñas `Suspense` a un equipo junior sin matices, a veces se interpreta como “nuevo estándar para todo fetch”. Esa lectura suele empeorar claridad. Úsalo cuando la composición realmente mejora.

## 10. Maps y coordenadas

```tsx
import MapView, { Marker } from "react-native-maps";

export function PlaceMap() {
  return (
    <MapView style={{ flex: 1 }}>
      <Marker coordinate={{ latitude: 40.4168, longitude: -3.7038 }} />
    </MapView>
  );
}
```

## 11. Emision de coordenadas

```ts
import * as Location from "expo-location";

export async function watchUserLocation(onChange: (lat: number, lng: number) => void) {
  const subscription = await Location.watchPositionAsync(
    {
      accuracy: Location.Accuracy.High,
      timeInterval: 5000,
      distanceInterval: 10,
    },
    (location) => {
      onChange(location.coords.latitude, location.coords.longitude);
    }
  );

  return subscription;
}
```

## 12. Push notifications

```ts
import * as Notifications from "expo-notifications";

export async function requestPushPermissions() {
  const result = await Notifications.requestPermissionsAsync();
  return result.granted;
}
```

## 13. WebSockets

```ts
export function connectFeed(onMessage: (data: string) => void) {
  const socket = new WebSocket("wss://example.com/feed");

  socket.onmessage = (event) => {
    onMessage(event.data);
  };

  return socket;
}
```

## 14. Evitar condiciones de carrera entre push y websocket

La idea correcta no es “escuchar ambos y ya”. Necesitas una capa de deduplicacion por `eventId`.

```ts
const processedEventIds = new Set<string>();

export function handleIncomingEvent(eventId: string, apply: () => void) {
  if (processedEventIds.has(eventId)) {
    return;
  }

  processedEventIds.add(eventId);
  apply();
}
```

Tanto el push como el websocket deben pasar por la misma funcion antes de actualizar estado o cache.

## 15. Persistencia de estado

### Al cerrar la app

```ts
import { createJSONStorage, persist } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";
```

### Entre navegacion

Si el provider del estado vive por encima del router, el estado se mantiene mientras la app siga viva. No confundas persistencia en memoria con persistencia durable.

### Regla simple

- memoria: vive mientras la app sigue abierta
- persistencia: sobrevive al cierre de app

## 16. React.memo, lazy loading y code splitting

- `React.memo` ayuda cuando un componente puro recibe props estables y su rerender cuesta.
- Lazy loading aplica mejor a modulos pesados o rutas separables.
- Code splitting existe sobre todo en web; en native el impacto y la estrategia son distintos. Explicalo siempre con ese matiz.

### Matiz importante de React.memo

`React.memo` no arregla por sí mismo:

- props inestables
- cierres recreados sin criterio
- árboles mal diseñados

Si el problema real es arquitectura de render o estado mal ubicado, `React.memo` solo maquilla síntomas.

## 17. APIs nativas y codigo nativo

Casos frecuentes:

- camara
- galeria
- ubicacion
- notificaciones
- biometria

Incorpora codigo nativo propio cuando:

- una libreria Expo no cubre tu necesidad
- necesitas SDK de tercero sin soporte suficiente
- hay requisitos de plataforma muy especificos

### Regla pragmatica

Primero intenta resolverlo con Expo y librerias compatibles. Baja a codigo nativo cuando el requisito lo fuerce, no antes.

## 18. Modo oscuro y claro con NativeWind

```tsx
import { Text, View } from "react-native";

export function ThemeCard() {
  return (
    <View className="rounded-2xl bg-white p-4 dark:bg-neutral-900">
      <Text className="text-neutral-900 dark:text-neutral-100">Adaptive theme</Text>
    </View>
  );
}
```

## 19. Animaciones

Casos utiles:

- transiciones entre pantallas
- entrada de cards
- listas reordenables
- feedback de carga

Herramientas comunes:

- Reanimated
- Moti
- transiciones nativas del stack

### Cuatro casos donde si valen mucho

- feedback tactil
- entrada de contenido clave
- transiciones de navegacion
- listas con cambios de estado visibles

## 20. Iconos

Buenas opciones:

- `@expo/vector-icons`
- Lucide
- Phosphor

## 21. Persistencia durable con Zustand

```ts
import AsyncStorage from "@react-native-async-storage/async-storage";
import { create } from "zustand";
import { createJSONStorage, persist } from "zustand/middleware";

type FavoritesState = {
  ids: string[];
  toggle: (id: string) => void;
};

export const useFavoritesStore = create<FavoritesState>()(
  persist(
    (set, get) => ({
      ids: [],
      toggle: (id) => {
        const current = get().ids;
        const exists = current.includes(id);

        set({
          ids: exists ? current.filter((item) => item !== id) : [...current, id],
        });
      },
    }),
    {
      name: "favorites-storage",
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

## 22. Lazy loading de modulos pesados

```tsx
import { Suspense, lazy } from "react";
import { Text } from "react-native";

const HeavyChart = lazy(() => import("./HeavyChart"));

export function AnalyticsSection() {
  return (
    <Suspense fallback={<Text>Loading chart...</Text>}>
      <HeavyChart />
    </Suspense>
  );
}
```

## 23. Errores comunes

- Guardar en Zustand datos que deberian vivir en TanStack Query.
- Hacer validacion solo en el submit y no al transformar DTOs.
- Mezclar auth, routing y fetch en una sola pantalla.
- Usar `React.memo` por reflejo sin medir si ayuda.
- Tratar notificaciones push y websocket como dos sistemas independientes cuando representan el mismo evento de negocio.

## 24. Ejercicios

1. Diseña una ruta protegida con Expo Router para `/account`.
2. Modela un formulario dinamico de paradas de viaje con `zod`.
3. Define un flujo donde un push y un websocket actualizan la misma reserva sin duplicarla.
4. Implementa una store persistida de favoritos.

## 25. Soluciones guia

```tsx
import { Redirect, Slot } from "expo-router";

export function ProtectedArea() {
  const token = useSessionStore((state) => state.token);

  if (!token) {
    return <Redirect href="/login" />;
  }

  return <Slot />;
}
```

```ts
import { z } from "zod";

export const bookingSchema = z.object({
  traveler: z.string().min(2),
  segments: z.array(
    z.object({
      from: z.string().min(2),
      to: z.string().min(2),
    })
  ),
});
```

## 26. Caso de estudio: app de reservas con tiempo real

Imagina una app donde:

- el usuario entra autenticado
- consulta lugares
- reserva una franja horaria
- recibe confirmacion push
- ve actualizaciones por websocket

Una distribucion razonable seria:

- auth y preferencias en Zustand
- listados y detalle remoto en TanStack Query
- formularios en `react-hook-form` + `zod`
- eventos duplicados controlados por deduplicacion en capa de dominio/aplicacion
- navegacion protegida por layouts de Expo Router

Eso resume el objetivo real del capitulo: combinar herramientas sin mezclar responsabilidades.

## 27. Preguntas de estudio

1. ¿Que deberia vivir en TanStack Query y que en Zustand en tu proyecto?
2. ¿Que formularios de tu app exigen `react-hook-form` y cuales no?
3. ¿Que evento remoto podria llegarte por dos canales distintos y como lo deduplicarias?

## Resumen

Expo avanzado no consiste en memorizar librerias. Consiste en saber donde vive cada responsabilidad: datos remotos, estado local, routing, UI, validacion, persistencia y capacidades nativas.
