# Capitulo 3: Introduccion a Expo

## Objetivos

- Entender que es Expo y por que acelera el desarrollo en React Native.
- Conocer la estructura mental de una app moderna con Expo Router.

## Documentación oficial recomendada

- Expo docs: https://docs.expo.dev
- Expo Router introduction: https://docs.expo.dev/router/introduction
- Expo Location: https://docs.expo.dev/versions/latest/sdk/location
- Expo Notifications: https://docs.expo.dev/versions/latest/sdk/notifications
- Expo Camera: https://docs.expo.dev/versions/latest/sdk/camera
- Expo ImagePicker: https://docs.expo.dev/versions/latest/sdk/imagepicker/

## 0. Que es Expo y por que existe

Expo existe porque React Native puro resuelve el render de UI móvil, pero una app real necesita también:

- tooling
- integración con capacidades nativas
- builds
- configuración por plataforma
- updates

Expo implementa una capa de framework para resolver justo ese tramo operativo y permitir que equipos frontend sean productivos antes.

### La intuición correcta

No pienses Expo como un plugin. Piénsalo como la forma moderna y opinionada de trabajar con React Native cuando quieres:

- productividad alta
- integración nativa común
- tooling homogéneo
- menos fricción de plataforma

## 1. Que es Expo

Expo es un framework sobre React Native que resuelve muchas necesidades comunes:

- tooling consistente
- APIs nativas integradas
- build y deploy mas simples
- actualizaciones OTA

No reemplaza React Native. Lo organiza y lo hace mas productivo.

## 2. Estructura mínima mental

```text
app/
  _layout.tsx
  index.tsx
assets/
components/
features/
lib/
```

### Qué hace cada carpeta

- `app/`: define rutas y layouts de navegación
- `assets/`: imágenes, fuentes y recursos estáticos
- `components/`: piezas compartidas pequeñas
- `features/`: dominio y funcionalidades del producto
- `lib/`: utilidades, clientes HTTP, helpers de infraestructura

## 2.1 Estructura más realista

```text
app/
  _layout.tsx
  (public)/
    login.tsx
  (protected)/
    _layout.tsx
    index.tsx
    places/
      [id].tsx
features/
  auth/
  places/
shared/
  ui/
  lib/
assets/
```

Esta estructura ya separa routing, dominio y código compartido.

### Nota de precisión

`app/` no reemplaza tus features. En Expo Router, `app/` define segmentos, layouts y pantallas enroutables. La lógica de negocio, datos y UI reutilizable no debería quedar atrapada ahí.

## 3. Tu primera pantalla

```tsx
import { Text, View } from "react-native";

export default function HomeScreen() {
  return (
    <View style={{ flex: 1, alignItems: "center", justifyContent: "center" }}>
      <Text>Hello Expo</Text>
    </View>
  );
}
```

### Qué está pasando aquí

- `View` es el contenedor base
- `Text` es obligatorio para pintar texto
- el estilo es JavaScript, no CSS
- `flex: 1` hace que la vista ocupe todo el alto disponible

## 4. Layout raiz con Expo Router

```tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return <Stack screenOptions={{ headerShown: true }} />;
}
```

El layout raíz es una de las piezas más importantes del proyecto porque:

- monta providers globales
- define navegación
- centraliza theme, sesión y configuración común

Una versión más realista:

```tsx
import { Stack } from "expo-router";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

export default function RootLayout() {
  return (
    <QueryClientProvider client={queryClient}>
      <Stack screenOptions={{ headerShown: true }} />
    </QueryClientProvider>
  );
}
```

## 5. Navegacion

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

### Navegación declarativa vs imperativa

- `Link` es declarativo y muy limpio en UI
- `router.push()` es útil cuando la navegación depende de lógica

Regla sana:

- `Link` cuando la navegación es parte visible del render
- `router.push()` cuando la navegación depende de una decisión de evento o flujo

```tsx
import { router } from "expo-router";
import { Pressable, Text } from "react-native";

export function OpenDetailsButton({ id }: { id: string }) {
  return (
    <Pressable onPress={() => router.push(`/places/${id}`)}>
      <Text>Open details</Text>
    </Pressable>
  );
}
```

## 6. Diferencia entre Expo y React Native bare

Expo conviene cuando:

- quieres ir rapido
- necesitas APIs nativas comunes
- valoras builds gestionadas y DX

Bare conviene cuando:

- necesitas integraciones nativas muy especificas
- tu app requiere control profundo de Android/iOS

Hoy en dia Expo cubre muchisimos casos reales, asi que empieza con Expo salvo que tengas una razon fuerte para no hacerlo.

### Regla pragmatica

Si estas empezando una app nueva y no tienes una restriccion nativa muy clara, empezar en Expo casi siempre es la decision correcta.

## 6.1 Que sigue siendo tu responsabilidad

Expo te resuelve mucho, pero no te resuelve:

- mal diseño de estado
- mala arquitectura
- fetch mal modelado
- formularios caoticos
- mala experiencia offline
- accesibilidad deficiente

## 7. Ejemplo de uso de API nativa

```tsx
import * as Location from "expo-location";

export async function requestCurrentPosition() {
  const permission = await Location.requestForegroundPermissionsAsync();

  if (!permission.granted) {
    throw new Error("Location permission denied");
  }

  const position = await Location.getCurrentPositionAsync({});
  return position.coords;
}
```

Matiz importante:

- pedir permiso no garantiza servicio disponible
- en mobile real también importan denegación, revocación posterior y estados del sistema

### Otro ejemplo util: seleccionar imagen

```tsx
import * as ImagePicker from "expo-image-picker";
import { MediaType } from "expo-image-picker";

export async function pickImage() {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: [MediaType.Images],
    quality: 0.8,
    allowsEditing: true,
  });

  if (result.canceled) {
    return null;
  }

  return result.assets[0];
}
```

Este tipo de API ilustra muy bien por que Expo ahorra tiempo: el wrapper ya esta resuelto y documentado.

## 8. Errores comunes

- Confundir rutas de Expo Router con componentes de navegacion manuales.
- Pensar que todo en React web se traduce a React Native.
- No separar features aunque la app sea pequena.
- Montar toda la logica de datos dentro de `app/`.
- Creer que Expo elimina la necesidad de entender iOS y Android.
- Suponer que todas las APIs nativas tienen el mismo comportamiento en iOS, Android y simuladores.

## Ejercicios

1. Imagina una app con tabs y stack. Dibuja la estructura de carpetas.
2. Escribe un `RootLayout` con dos pantallas.
3. Crea una pantalla home que enlace a `/settings`.
4. Explica por que una app con camara y notificaciones encaja bien en Expo.

## Preguntas de estudio

1. ¿Que responsabilidades viven en `app/` y cuales en `features/`?
2. ¿Que te da Expo que no te da React Native “pelado” directamente?
3. ¿Cuando tendria sentido salir de Expo managed y bajar a algo mas nativo?

## Resumen

Expo es la forma pragmatica de entrar en React Native moderno. Te deja enfocarte en producto, UI y arquitectura sin cargar de inicio con toda la complejidad nativa.
