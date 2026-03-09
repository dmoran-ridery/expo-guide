# Expo Guide

Curso en Markdown para developers que vienen de Vue 2/3 y Vuetify y quieren aprender TypeScript, React, React Native y Expo con un enfoque práctico.

## Cómo leer esta guía

- Lee los capitulos en orden si vienes de Vue y no conoces React.
- Salta a los capitulos avanzados si ya manejas React y solo necesitas aterrizar Expo.
- Todos los ejemplos usan TypeScript.
- La navegación principal del curso asume Expo Router.

## Perfil del lector

Esta guía está pensada para alguien que:

- viene de Vue 2 o Vue 3
- ya entiende componentes, props y estado a nivel general
- quiere pasar a React Native y Expo sin quedarse en ejemplos de juguete
- necesita criterio para elegir librerias y arquitectura

No está escrita como cheatsheet. Está escrita como material de estudio progresivo.

## Ruta recomendada

1. [00-panorama-del-ecosistema](./00-panorama-del-ecosistema/README.md)
2. [01-introduccion-typescript](./01-introduccion-typescript/README.md)
3. [02-introduccion-react-web](./02-introduccion-react-web/README.md)
4. [03-introduccion-expo](./03-introduccion-expo/README.md)
5. [04-de-vue-a-react](./04-de-vue-a-react/README.md)
6. [05-react-native-fundamentos](./05-react-native-fundamentos/README.md)
7. [06-expo-avanzado](./06-expo-avanzado/README.md)
8. [07-screaming-architecture](./07-screaming-architecture/README.md)
9. [08-feature-based-screaming-architecture](./08-feature-based-screaming-architecture/README.md) - feature-based + screaming + clean architecture
10. [09-arquitectura-hexagonal](./09-arquitectura-hexagonal/README.md)
11. [10-testing](./10-testing/README.md)
12. [11-builds-y-release](./11-builds-y-release/README.md)
13. [12-axios-y-tanstack-query](./12-axios-y-tanstack-query/README.md)
14. [13-expo-con-sentry](./13-expo-con-sentry/README.md)
15. [14-publicaciones-ota-en-expo](./14-publicaciones-ota-en-expo/README.md)
16. [15-expo-vs-react-native-cli-vs-kmp-vs-kotlin-vs-objective-c-vs-flutter-vs-java-nativo](./15-expo-vs-react-native-cli-vs-kmp-vs-kotlin-vs-objective-c-vs-flutter-vs-java-nativo/README.md)
17. [16-estilos-manuales-en-expo](./16-estilos-manuales-en-expo/README.md)
18. [998-base-para-rules-en-proyectos-expo](./998-base-para-rules-en-proyectos-expo/README.md)
19. [999-anexos-y-recursos](./999-anexos-y-recursos/README.md)
20. [CHEATSHEET-react-native-expo](./CHEATSHEET-react-native-expo.md)

## Ruta por bloques

Si prefieres pensar el curso por módulos de estudio y no solo por orden lineal:

### Bloque 1: fundamentos

- [00-panorama-del-ecosistema](./00-panorama-del-ecosistema/README.md)
- [01-introduccion-typescript](./01-introduccion-typescript/README.md)
- [02-introduccion-react-web](./02-introduccion-react-web/README.md)

### Bloque 2: entrada a Expo y React Native

- [03-introduccion-expo](./03-introduccion-expo/README.md)
- [04-de-vue-a-react](./04-de-vue-a-react/README.md)
- [05-react-native-fundamentos](./05-react-native-fundamentos/README.md)
- [16-estilos-manuales-en-expo](./16-estilos-manuales-en-expo/README.md)

### Bloque 3: Expo productivo

- [06-expo-avanzado](./06-expo-avanzado/README.md)
- [12-axios-y-tanstack-query](./12-axios-y-tanstack-query/README.md)
- [13-expo-con-sentry](./13-expo-con-sentry/README.md)
- [14-publicaciones-ota-en-expo](./14-publicaciones-ota-en-expo/README.md)

### Bloque 4: arquitectura y criterio

- [07-screaming-architecture](./07-screaming-architecture/README.md)
- [08-feature-based-screaming-architecture](./08-feature-based-screaming-architecture/README.md) - hibrido recomendado para proyectos grandes
- [09-arquitectura-hexagonal](./09-arquitectura-hexagonal/README.md)
- [15-expo-vs-react-native-cli-vs-kmp-vs-kotlin-vs-objective-c-vs-flutter-vs-java-nativo](./15-expo-vs-react-native-cli-vs-kmp-vs-kotlin-vs-objective-c-vs-flutter-vs-java-nativo/README.md)

### Bloque 5: calidad y cierre

- [10-testing](./10-testing/README.md)
- [11-builds-y-release](./11-builds-y-release/README.md)
- [998-base-para-rules-en-proyectos-expo](./998-base-para-rules-en-proyectos-expo/README.md)
- [999-anexos-y-recursos](./999-anexos-y-recursos/README.md)
- [CHEATSHEET-react-native-expo](./CHEATSHEET-react-native-expo.md)

## Método de estudio recomendado

Para sacarle valor real al curso:

1. Lee el capítulo completo una vez sin copiar código.
2. En la segunda pasada, reescribe los ejemplos a mano.
3. Haz al menos un ejercicio por capítulo.
4. Resume con tus palabras qué problema resuelve cada herramienta.
5. Lleva los conceptos a una app propia aunque sea pequeña.

Si solo lees, recordarás poco. Si implementas y comparas decisiones, el aprendizaje cambia por completo.

## Convenciones

- `PascalCase` para componentes.
- `camelCase` para funciones y variables.
- Hooks con prefijo `use`.
- Ejemplos cortos primero, versiones realistas después.
- Cuando un concepto cambia mucho entre Vue y React, se muestra la comparación explícita.

## Stack recomendado del curso

- React 19 mental model
- TypeScript
- React Native con Expo
- Expo Router
- TanStack Query
- Zustand
- NativeWind
- React Native Paper
- Validación con esquemas

## Qué no intenta hacer esta guía

- No intenta cubrir todas las librerias del ecosistema.
- No intenta vender una sola arquitectura como dogma universal.
- No intenta sustituir la documentacion oficial.

El objetivo es darte fundamentos, criterio y ejemplos suficientes para que luego puedas leer documentación oficial y tomar mejores decisiones.

## Criterio editorial

La guía intenta mantener tres niveles al mismo tiempo:

- explicación conceptual para entender el porqué
- ejemplos mínimos para fijar la sintaxis
- ejemplos más realistas para aproximarse a una app Expo de verdad

Cuando un tema tenga varias estrategias válidas, la guía intenta marcar:

- la opción pedagógicamente más clara
- la opción más común en producción
- los casos donde no conviene forzar una herramienta

## Resultado esperado

Al terminar deberías poder:

- Explicar con claridad qué es React, qué es Vue, qué es React Native y qué es Expo.
- Pensar en React sin intentar traducir Vue de forma literal.
- Construir una app Expo con routing, estado, formularios, validación y persistencia.
- Elegir una arquitectura razonable para una app real.
- Preparar testing, build y release a producción.

## Proyecto final sugerido

El curso gana mucho más valor si lo recorres construyendo una app propia. La recomendación del repositorio es una app tipo `City Explorer` o `Bookings`, donde puedas practicar:

- auth
- listados y detalle
- formularios
- favoritos
- mapas
- persistencia
- notificaciones
- release mental model
