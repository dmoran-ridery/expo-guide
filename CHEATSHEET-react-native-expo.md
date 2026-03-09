# Cheatsheet: React Native + Expo

Guía rápida para consultar mientras construyes una app Expo.

## 1. Stack mental

```text
TypeScript -> tipos
React -> modelo de componentes y estado
React Native -> primitives móviles
Expo -> framework, tooling y APIs nativas
Expo Router -> navegación
TanStack Query -> estado servidor
Zustand -> estado cliente compartido
react-hook-form + zod -> formularios y validación
```

## 2. Primitives más usadas

```tsx
import {
  View,
  Text,
  Pressable,
  Image,
  FlatList,
  ScrollView,
  TextInput,
  ActivityIndicator,
  StyleSheet,
} from "react-native";
```

- `View`: contenedor base
- `Text`: texto renderizable
- `Pressable`: interacción táctil
- `Image`: imagen
- `FlatList`: listas medianas/grandes
- `ScrollView`: contenido pequeño o fijo
- `TextInput`: formularios

## 3. Componente mínimo

```tsx
import { Text, View } from "react-native";

export function Welcome() {
  return (
    <View>
      <Text>Hello Expo</Text>
    </View>
  );
}
```

## 4. Estado

```tsx
import { useState } from "react";
import { Pressable, Text, View } from "react-native";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <View>
      <Text>{count}</Text>
      <Pressable onPress={() => setCount((current) => current + 1)}>
        <Text>Increment</Text>
      </Pressable>
    </View>
  );
}
```

Regla:

- estado local de pantalla o componente -> `useState`
- estado compartido cliente -> Zustand
- estado remoto -> TanStack Query

## 5. Estilos

```tsx
const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
    backgroundColor: "#fff",
  },
  title: {
    fontSize: 24,
    fontWeight: "700",
  },
});
```

Notas:

- no hay CSS tradicional
- `flexDirection` por defecto es `"column"`
- usa spacing consistente
- usa `react-native-safe-area-context` para pantallas reales con notch y barras del sistema

## 6. Layout rapido

```tsx
const styles = StyleSheet.create({
  row: {
    flexDirection: "row",
    alignItems: "center",
    justifyContent: "space-between",
    gap: 12,
  },
});
```

## 7. Lista con `FlatList`

```tsx
import { FlatList, Text } from "react-native";

type Item = { id: string; title: string };

export function ItemsList({ items }: { items: Item[] }) {
  return (
    <FlatList
      data={items}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => <Text>{item.title}</Text>}
      ListEmptyComponent={<Text>No items</Text>}
    />
  );
}
```

Usa `FlatList` cuando:

- la lista puede crecer
- importa rendimiento
- necesitas refresh, empty state o separators

## 8. Boton base con `Pressable`

```tsx
import { Pressable, StyleSheet, Text } from "react-native";

export function PrimaryButton({
  label,
  onPress,
}: {
  label: string;
  onPress: () => void;
}) {
  return (
    <Pressable onPress={onPress} style={({ pressed }) => [styles.button, pressed && styles.pressed]}>
      <Text style={styles.label}>{label}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    paddingVertical: 14,
    paddingHorizontal: 16,
    borderRadius: 12,
    backgroundColor: "#111827",
  },
  pressed: {
    opacity: 0.85,
  },
  label: {
    color: "#fff",
    textAlign: "center",
    fontWeight: "600",
  },
});
```

## 9. Expo Router: estructura minima

```text
app/
  _layout.tsx
  index.tsx
  profile.tsx
```

`app/_layout.tsx`

```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return <Stack />;
}
```

Regla rápida:

- `app/` para rutas y layouts
- `features/` para dominio
- `shared/` para código transversal real

`app/index.tsx`

```tsx
import { Link } from "expo-router";
import { Text, View } from "react-native";

export default function HomeScreen() {
  return (
    <View>
      <Link href="/profile">
        <Text>Go to profile</Text>
      </Link>
    </View>
  );
}
```

## 10. Navegación programática

```tsx
import { router } from "expo-router";

router.push("/profile");
router.replace("/login");
router.back();
```

## 11. Ruta protegida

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

## 12. TanStack Query rapido

```tsx
import { useQuery } from "@tanstack/react-query";

function usePlaces() {
  return useQuery({
    queryKey: ["places"],
    queryFn: fetchPlaces,
  });
}
```

Usa TanStack Query para:

- fetch remoto
- cache
- invalidation
- retries

No lo uses para:

- abrir/cerrar modales
- tema local
- formularios temporales

## 13. Zustand rapido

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

Usa Zustand para:

- sesión
- preferencias
- favoritos

No lo uses para cache remota si TanStack Query ya resuelve eso.

Regla rápida:

- servidor -> TanStack Query
- cliente compartido -> Zustand
- local de componente -> hooks React

## 14. Formulario rapido con React Hook Form

```tsx
import { Controller, useForm } from "react-hook-form";
import { Pressable, Text, TextInput, View } from "react-native";

type LoginValues = {
  email: string;
  password: string;
};

export function LoginForm() {
  const { control, handleSubmit } = useForm<LoginValues>({
    defaultValues: {
      email: "",
      password: "",
    },
  });

  return (
    <View>
      <Controller
        control={control}
        name="email"
        render={({ field: { onChange, value } }) => (
          <TextInput value={value} onChangeText={onChange} placeholder="Email" />
        )}
      />

      <Controller
        control={control}
        name="password"
        render={({ field: { onChange, value } }) => (
          <TextInput value={value} onChangeText={onChange} placeholder="Password" secureTextEntry />
        )}
      />

      <Pressable onPress={handleSubmit((values) => console.log(values))}>
        <Text>Submit</Text>
      </Pressable>
    </View>
  );
}
```

## 15. Validacion con `zod`

```ts
import { z } from "zod";

export const loginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(6),
});
```

## 16. API nativa: ubicación

```ts
import * as Location from "expo-location";

export async function getCurrentCoords() {
  const permission = await Location.requestForegroundPermissionsAsync();

  if (!permission.granted) {
    throw new Error("Location denied");
  }

  const position = await Location.getCurrentPositionAsync({});
  return position.coords;
}
```

## 17. API nativa: galeria

```ts
import * as ImagePicker from "expo-image-picker";
import { MediaType } from "expo-image-picker";

export async function pickImage() {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: [MediaType.Images],
    allowsEditing: true,
    quality: 0.8,
  });

  if (result.canceled) {
    return null;
  }

  return result.assets[0];
}
```

## 18. Loading, error y empty state

Cada pantalla importante deberia responder:

- ¿que se ve mientras carga?
- ¿que se ve si falla?
- ¿que se ve si llega vacia?

## 18.1 Suspense, sí pero con criterio

`Suspense` puede ser muy útil, pero no reemplaza automáticamente todos los `isLoading` y `isError`.

Úsalo mejor cuando:

- el árbol está bien acotado
- el fallback mejora composición
- el equipo entiende el modelo

## 19. Arquitectura corta recomendada

```text
app/
features/
  auth/
  places/
shared/
```

Dentro de cada feature grande:

```text
presentation/
application/
domain/
infrastructure/
```

## 19.1 Estilos manuales

Si no quieres depender de NativeWind o de una librería de UI:

- usa `StyleSheet.create`
- define tokens de color, spacing y radius
- crea primitives compartidas como `Screen`, `AppText`, `AppButton`

## 20. Reglas rapidas

- deriva mas estado y guarda menos
- DTOs remotos no van directo a UI
- no metas todo en Zustand
- no uses `useEffect` para todo
- no mezcles routing con negocio
- no hagas arquitectura grande para una app pequeña

## 21. Checklist antes de producir

- rutas protegidas funcionando
- formularios validados
- loading/error/empty state
- persistencia revisada
- permisos claros
- testing minimo
- build vs OTA entendido

## 22. Links oficiales utiles

- Expo: https://docs.expo.dev/
- Expo Router: https://docs.expo.dev/router/introduction
- React Native: https://reactnative.dev/docs/getting-started
- React: https://react.dev/
- TanStack Query: https://tanstack.com/query/latest/docs/framework/react
- Zustand: https://zustand.docs.pmnd.rs/
- React Hook Form: https://react-hook-form.com/
- Zod: https://zod.dev/
