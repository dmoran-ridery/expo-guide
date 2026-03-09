# Capitulo 999: Anexos y recursos

## 1. Glosario Vue -> React

- `props` -> `props`
- `emit` -> callback prop
- `slot` -> `children` o render props
- `computed` -> valor derivado en render o `useMemo` cuando de verdad hace falta
- `watch` -> `useEffect` solo si sincronizas con algo externo
- `ref` Vue -> `useRef`
- `v-if` -> condicional en JSX
- `v-for` -> `array.map`

### Traducciones que suelen confundir

- `watch` no equivale a “usa `useEffect` para todo”
- `computed` no equivale automaticamente a `useMemo`
- `store global` no equivale a “todo va en Zustand”
- `ruta` no equivale a “pantalla con toda la lógica dentro”

## 2. Checklist mental de migracion

- no traduzcas Vue literalmente
- deriva más estado y guarda menos
- usa efectos solo cuando haga falta
- separa estado servidor de estado cliente
- diseña por features, no por carpetas técnicas

## 3. Checklist de arquitectura para Expo

- ¿routing separado de negocio?
- ¿DTOs validados en frontera?
- ¿estado remoto fuera de stores cliente?
- ¿estado cliente con ownership claro?
- ¿components shared realmente compartidos?
- ¿persistencia pensada desde el principio?

## 4. Errores comunes

- poner toda la app en Zustand
- usar TanStack Query para estado local
- validar DTOs demasiado tarde
- meter lógica de negocio en componentes
- crear arquitectura compleja antes de tener una feature clara

## 5. Ruta corta si ya sabes React

1. leer Expo
2. ir a React Native fundamentos
3. estudiar Expo avanzado
4. elegir arquitectura
5. cerrar con testing y luego builds y release

## 6. Ruta larga si quieres nivel profesional

1. panorama del ecosistema
2. TypeScript
3. React web
4. Expo
5. Vue -> React
6. React Native fundamentos
7. Expo avanzado
8. arquitectura
9. testing
10. builds y release
10. proyecto propio con iteraciones

## 7. Recursos oficiales recomendados

- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/index.html
- React docs: https://react.dev
- React Native docs: https://reactnative.dev/docs/getting-started
- Expo docs: https://docs.expo.dev
- Expo Router docs: https://docs.expo.dev/router/introduction
- Flutter docs: https://docs.flutter.dev/
- Kotlin Multiplatform docs: https://kotlinlang.org/docs/multiplatform.html
- TanStack Query docs: https://tanstack.com/query/latest/docs/framework/react
- Zustand docs: https://zustand.docs.pmnd.rs/
- NativeWind docs: https://www.nativewind.dev/docs
- React Native Paper docs: https://callstack.github.io/react-native-paper/docs/guides/getting-started
- Zod docs: https://zod.dev/

## 8. Proyecto sugerido para practicar

Crea una app llamada `City Explorer` con:

- login
- listado de lugares
- detalle
- favoritos
- mapa
- notificaciones
- modo offline básico

Esa app te obliga a tocar casi todos los temas importantes del curso.

### Entregables sugeridos del proyecto

- v1: login y listado
- v2: detalle y favoritos
- v3: mapa y permisos
- v4: formularios y validación
- v5: persistencia, notificaciones y testing

## 9. Plan de estudio de 8 semanas

### Semanas 1 y 2

- panorama del ecosistema
- TypeScript
- React web

### Semanas 3 y 4

- Expo
- Vue -> React
- React Native fundamentos

### Semanas 5 y 6

- Expo avanzado
- formularios
- estado y datos remotos

### Semanas 7 y 8

- arquitectura
- testing
- builds y release
- proyecto final

## 10. Preguntas finales de autoevaluacion

1. ¿Puedes explicar claramente la diferencia entre estado cliente y estado servidor?
2. ¿Puedes diseñar una feature Expo sin mezclar routing, fetch y UI en un solo archivo?
3. ¿Sabes cuando usar Zustand, TanStack Query o ambos?
4. ¿Puedes justificar una arquitectura simple frente a una compleja?
5. ¿Podrias publicar una app Expo con criterio tecnico?

## 11. Criterio de autoevaluacion

Si respondes “si” a casi todo pero no puedes implementarlo en una app pequeña, aun no esta consolidado. La señal real de aprendizaje es:

- puedes explicar
- puedes implementar
- puedes depurar
- puedes justificar tradeoffs

Si solo puedes repetir definiciones, todavía estás en fase teórica.

## Cierre

La mejor manera de aprender este stack es construir. Lee, compara con Vue, escribe ejemplos y luego implementa una app real con decisiones conscientes de estado, datos, routing y arquitectura.
