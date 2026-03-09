# Capítulo 13: Expo con Sentry

## Objetivos

- Entender qué resuelve Sentry en una app Expo.
- Aprender a integrar Sentry de forma razonable.
- Identificar casos de uso reales para errores, performance y trazabilidad.

## Documentación oficial recomendada

- Sentry for React Native: https://docs.sentry.io/platforms/react-native/
- Expo docs: https://docs.expo.dev/
- Expo + Sentry guide: https://docs.expo.dev/guides/using-sentry/

## 1. Qué es Sentry

Sentry es una plataforma de observabilidad enfocada en:

- errores
- crashes
- performance
- trazas
- contexto de usuario y dispositivo

En una app Expo real no basta con “ver errores en consola”. Necesitas saber:

- qué falló
- a quién le falló
- en qué pantalla
- con qué contexto
- si el problema es aislado o masivo

## 2. Por qué usar Sentry en Expo

Expo simplifica desarrollo y release, pero una vez la app está en producción, la dificultad cambia:

- usuarios reales
- dispositivos reales
- redes inestables
- permisos denegados
- fallos intermitentes

Sentry ayuda a cerrar esa brecha entre “funciona en desarrollo” y “entiendo qué pasa en producción”.

## 3. Qué tipos de problemas detecta

### Errores JavaScript

Ejemplos:

- acceso a una propiedad `undefined`
- parseos rotos
- errores de render
- fallos en hooks o lógica de UI

### Errores de runtime

Ejemplos:

- promesas rechazadas
- errores no capturados
- flujos asincrónicos rotos

### Performance issues

Ejemplos:

- pantallas lentas
- operaciones largas
- transiciones costosas

## 4. Casos de uso reales

### Caso 1: login falla solo a ciertos usuarios

Con Sentry puedes ver:

- versión de la app
- dispositivo
- usuario
- breadcrumbs previos
- error exacto

### Caso 2: una pantalla crashea después de un OTA

Con Sentry puedes correlacionar:

- release
- entorno
- frecuencia del error
- ruta afectada

### Caso 3: un formulario rompe con datos concretos

Puedes capturar:

- contexto del formulario
- payload sanitizado
- breadcrumbs de navegación

### Caso 4: problema solo en Android

Sentry deja filtrar por:

- plataforma
- versión del sistema
- release

## 5. Integración base en Expo

Ejemplo conceptual:

```ts
import * as Sentry from "@sentry/react-native";

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
  enableNativeFramesTracking: true,
  tracesSampleRate: 1.0,
});
```

Lo sano es inicializar Sentry lo más arriba posible en la app.

## 6. Dónde inicializarlo

En una app Expo con Expo Router, normalmente en el layout raíz o entrypoint principal.

Ejemplo:

```tsx
import * as Sentry from "@sentry/react-native";
import { Stack } from "expo-router";

Sentry.init({
  dsn: process.env.EXPO_PUBLIC_SENTRY_DSN,
});

export default function RootLayout() {
  return <Stack />;
}
```

## 7. Captura manual de errores

No todo error debe depender del autocapture.

```ts
import * as Sentry from "@sentry/react-native";

try {
  await submitBooking(values);
} catch (error) {
  Sentry.captureException(error, {
    tags: {
      feature: "bookings",
    },
  });
}
```

Esto es útil cuando:

- quieres añadir contexto
- el flujo es importante para negocio
- necesitas agrupar errores por feature

## 8. Capturar mensajes

```ts
Sentry.captureMessage("User reached booking limit", "warning");
```

Úsalo cuando:

- no hay una excepción real
- quieres registrar una condición relevante
- necesitas trazabilidad de un evento raro

## 9. Contexto de usuario

```ts
Sentry.setUser({
  id: "user-123",
  email: "user@example.com",
});
```

Esto ayuda muchísimo para debugging real, pero exige criterio:

- no expongas datos sensibles innecesarios
- respeta privacidad y compliance
- limpia usuario al logout

## 10. Tags y contexto

```ts
Sentry.setTag("feature", "payments");
Sentry.setContext("checkout", {
  cartSize: 3,
  currency: "EUR",
});
```

Esto permite investigar errores con mucho más contexto de negocio.

## 11. Breadcrumbs

Los breadcrumbs ayudan a reconstruir qué hizo el usuario antes del error.

```ts
Sentry.addBreadcrumb({
  category: "navigation",
  message: "User opened booking details",
  level: "info",
});
```

Muy útil para:

- navegación
- auth
- formularios
- requests importantes

## 12. Casos de uso donde Sentry aporta mucho

### Auth

- login roto
- restauración de sesión fallando
- expiración inesperada de token

### Payments o bookings

- errores con impacto directo en negocio
- fallos difíciles de reproducir localmente

### Maps y location

- permisos denegados
- providers nativos con comportamientos raros
- timeouts o errores regionales

### Notificaciones y tiempo real

- push recibido pero no procesado
- websocket con secuencias anómalas
- eventos duplicados o fuera de orden

## 13. Qué NO mandar a Sentry

No mandes sin criterio:

- passwords
- tokens
- información financiera sensible
- payloads completos sin sanitizar
- datos personales innecesarios

Observabilidad buena no significa observabilidad irresponsable.

## 14. Sentry y releases

Sentry gana mucho valor cuando alineas:

- release de app
- entorno
- sourcemaps
- OTA/update

Eso permite responder:

- qué release rompió algo
- si el fallo apareció tras una actualización
- qué versión corregía el problema

## 15. Sentry y OTA

En Expo esto importa mucho. Si haces OTA updates, necesitas poder distinguir:

- binario instalado
- update aplicada
- entorno

Si no, el debugging se vuelve confuso muy rápido.

## 16. Sentry y performance

No lo pienses solo como logger de errores. También puede ayudar a entender:

- pantallas lentas
- operaciones lentas
- cuellos de botella en flujos importantes

Casos útiles:

- checkout lento
- login que tarda demasiado
- pantalla de feed pesada

## 17. Arquitectura recomendada para usarlo bien

Una estrategia sana:

- inicialización global en root
- helpers de observabilidad compartidos
- tags por feature
- captura manual en flujos críticos
- sanitización en fronteras

Ejemplo estructural:

```text
shared/
  lib/
    sentry.ts
features/
  auth/
  bookings/
  payments/
```

## 18. Helper simple de observabilidad

```ts
import * as Sentry from "@sentry/react-native";

export function captureFeatureError(feature: string, error: unknown) {
  Sentry.captureException(error, {
    tags: {
      feature,
    },
  });
}
```

Luego desde una feature:

```ts
try {
  await createBooking(values);
} catch (error) {
  captureFeatureError("bookings", error);
}
```

## 19. Errores comunes

- instalar Sentry pero no usar contexto
- mandar demasiada información irrelevante
- no alinear releases y entorno
- no limpiar usuario al logout
- pensar que Sentry reemplaza logs y métricas internas
- depender solo de autocapture sin instrumentación manual

## 20. Caso de estudio

Supón una app Expo con:

- login
- reservas
- mapa
- notificaciones push

Una instrumentación razonable sería:

- `setUser` al iniciar sesión
- breadcrumbs en navegación crítica
- tags por feature (`auth`, `bookings`, `maps`)
- captura manual en submit de formularios críticos
- trazabilidad de release y OTA

## 21. Preguntas de estudio

1. ¿Qué errores de tu app merecen captura manual con contexto extra?
2. ¿Qué datos jamás deberías enviar a Sentry?
3. ¿Qué relación hay entre Sentry, release y OTA en Expo?
4. ¿Qué features de tu producto necesitan más observabilidad?

## Resumen

Sentry en Expo no es “poner una librería para ver errores”. Es una capa de observabilidad que te ayuda a entender producción con contexto real. Bien usado, reduce muchísimo el tiempo entre detectar un problema y corregirlo.
