# Capitulo 0: Panorama del ecosistema

## Objetivos

- Entender que es Vue, que es React, que es React Native y que es Expo.
- Tener un mapa mental claro antes de entrar en codigo.
- Saber por que existen herramientas como TypeScript, Zustand o TanStack Query.

## Documentacion oficial recomendada

- Vue docs: https://vuejs.org/
- React docs: https://react.dev/
- React Native docs: https://reactnative.dev/docs/getting-started
- Expo docs: https://docs.expo.dev/
- TypeScript docs: https://www.typescriptlang.org/docs/

## 1. Que es Vue

Vue es un framework progresivo para construir interfaces. Su gran ventaja historica ha sido ofrecer una experiencia muy amable para equipos que quieren:

- plantillas declarativas
- reactividad intuitiva
- una forma bastante opinionada de organizar componentes
- muy buena ergonomia para equipos frontend

Si vienes de Vue 2 o Vue 3, ya traes bases muy valiosas:

- pensar en componentes
- trabajar con props
- separar UI en piezas reutilizables
- modelar estado y datos remotos

## 2. Que es React

React es una libreria para construir interfaces basada en componentes y renderizado declarativo. No intenta darte toda la solucion cerrada. Su propuesta principal es:

- UI como funcion del estado
- composicion de componentes
- un ecosistema enorme
- posibilidad de usar el mismo modelo mental en web y mobile

React no es “mejor Vue” ni Vue es “mejor React”. Son herramientas con filosofias distintas. Vue suele guiar mas. React suele dejar mas decisiones al equipo.

### Por que React domino tantos equipos

Porque resolvio una combinacion muy valiosa:

- abstraccion relativamente pequeña
- composicion muy flexible
- ecosistema enorme
- capacidad de compartir mental model entre web y mobile

Eso hizo que muchas empresas aceptaran el coste de “decidir mas cosas” a cambio de escalar mejor su plataforma.

## 3. Que es React Native

React Native toma el modelo de React y lo lleva a apps moviles. En lugar de renderizar HTML, renderiza primitives nativas como:

- `View`
- `Text`
- `Image`
- `Pressable`

Eso permite reutilizar la forma de pensar de React, pero en un entorno movil real.

### Lo importante aqui

No estas haciendo una web dentro de una app. Estas escribiendo UI movil con primitives nativas desde JavaScript y React.

## 4. Que es Expo

Expo es un framework y conjunto de herramientas sobre React Native. Existe porque desarrollar mobile real implica mas que dibujar pantallas:

- permisos
- build iOS y Android
- notificaciones
- camara
- ubicacion
- assets
- updates

Expo simplifica mucho de eso y te deja trabajar con una DX mucho mas amable.

### Por que eso cambio el mercado

Durante años, mucha gente queria hacer mobile pero no queria arrancar asumiendo toda la carga nativa desde el dia uno. Expo hizo React Native mucho mas accesible para equipos frontend.

## 5. Como se relaciona todo

```text
TypeScript -> tipado
React -> modelo de UI
React Native -> runtime/UI movil
Expo -> framework y tooling sobre React Native
```

## 6. Por que TypeScript

TypeScript se implementa en casi todos los stacks React serios porque reduce errores en:

- props
- estado
- respuestas de API
- navegacion
- contratos entre capas

No reemplaza buen diseño. Lo refuerza.

## 7. Que es Zustand

Zustand es una libreria ligera para estado cliente. Existe porque no todo estado pertenece al servidor ni a un componente aislado.

Buenos casos de uso:

- sesion local
- preferencias
- favoritos
- filtros compartidos

Malos casos de uso:

- cache remota compleja
- listas remotas que ya deberia manejar TanStack Query

Ejemplo mental:

- favorito seleccionado en varias pantallas: buen caso
- respuesta paginada de `/places?page=4`: mal caso

## 8. Que es TanStack Query

TanStack Query es una libreria para manejar estado servidor:

- fetch
- cache
- refetch
- invalidation
- sincronizacion remota

No compite con Zustand. Resuelve otro problema.

Si una pantalla muestra datos remotos, intenta pensar primero en TanStack Query y no en una store global manual.

## 9. Que es NativeWind

NativeWind lleva una experiencia parecida a Tailwind al mundo React Native. Existe porque muchas personas quieren:

- velocidad de prototipado
- consistencia visual
- clases utilitarias

No es obligatoria. Es una decision de ergonomia y estilo de equipo.

## 10. Que es React Native Paper

Es una libreria de componentes UI lista para producir interfaces consistentes y accesibles mas rapido. Conviene cuando no quieres crear todo tu design system desde cero.

## 11. Mapa de decisiones

Una app Expo profesional suele repartir responsabilidades asi:

- UI local: React Native
- routing: Expo Router
- estado servidor: TanStack Query
- estado cliente: Zustand
- validacion: Zod
- componentes listos: Paper
- estilos utilitarios: NativeWind

### Traduccion a preguntas reales

- “¿Esto viene del backend?” -> probablemente TanStack Query
- “¿Esto es preferencia local o sesion?” -> probablemente Zustand
- “¿Esto define forma de datos?” -> TypeScript + Zod
- “¿Esto es navegacion?” -> Expo Router
- “¿Esto es UI base compartida?” -> Paper o design system propio

## 12. Error mental muy comun

Muchos developers que vienen de Vue intentan entender Expo como “Vue pero con otra sintaxis”. Ese enfoque limita mucho. Lo correcto es entender el stack por capas y aprender que problema resuelve cada herramienta.

## 13. Caso de estudio: una app de ciudad

Supongamos que quieres construir `City Explorer`, una app con:

- autenticacion
- lugares recomendados
- mapa
- favoritos
- notificaciones

La distribucion sana de responsabilidades seria:

- React Native para UI movil
- Expo para tooling, APIs nativas y build
- Expo Router para navegacion
- TanStack Query para lugares y detalle remoto
- Zustand para sesion y preferencias
- Zod para validar respuestas

Ese pequeño ejercicio mental ya te obliga a pensar como arquitecto del stack, no solo como alguien que escribe componentes.

## Ejercicios

1. Explica con tus palabras la diferencia entre React Native y Expo.
2. Enumera tres tipos de estado y donde vivirian.
3. Explica por que Zustand y TanStack Query no resuelven exactamente lo mismo.

## Preguntas de estudio

1. ¿Que parte del stack resuelve interfaz y cual resuelve operacion?
2. ¿Que herramientas son opinionadas y cuales son mas libres?
3. ¿Que ganarias y que perderias si no usaras Expo?

## Resumen

Antes de aprender APIs concretas, necesitas un mapa. Si entiendes que problema resuelve cada pieza del stack, luego las decisiones tecnicas empiezan a tener sentido.
