# Capítulo 15: Expo vs React Native CLI vs KMP vs Kotlin vs Objective-C vs Flutter vs Java nativo

## Objetivos

- Entender qué resuelve cada stack.
- Comparar tradeoffs reales y no slogans.
- Saber en qué escenarios conviene Expo y cuándo conviene otra tecnología.

## Documentación oficial recomendada

- Expo: https://docs.expo.dev/
- React Native: https://reactnative.dev/
- Kotlin Multiplatform: https://kotlinlang.org/docs/multiplatform.html
- Android Developers Kotlin: https://developer.android.com/kotlin
- Apple Developer: https://developer.apple.com/
- Flutter: https://docs.flutter.dev/

## 1. El error más común al comparar stacks

Mucha gente compara estas tecnologías como si todas resolvieran exactamente el mismo problema. No es así.

Algunas resuelven:

- desarrollo cross-platform de UI

Otras resuelven:

- desarrollo nativo por plataforma

Otras resuelven:

- compartir lógica, no necesariamente UI

Antes de comparar, hay que separar bien el tipo de problema.

## 2. Qué es cada opción

### Expo

Framework sobre React Native enfocado en:

- DX
- tooling
- APIs nativas comunes
- build y updates
- rapidez de desarrollo

### React Native CLI

React Native con control más directo del proyecto nativo, sin la capa de framework y conveniencia que añade Expo.

### KMP

Kotlin Multiplatform comparte lógica entre plataformas, pero normalmente no comparte toda la UI al estilo Flutter o React Native.

### Kotlin

Lenguaje principal moderno de Android nativo.

### Objective-C

Lenguaje histórico del ecosistema Apple. Hoy sigue existiendo, pero Swift es el lenguaje moderno preferido para desarrollo iOS nativo. Aun así, Objective-C aparece en código legado y ciertas integraciones.

### Flutter

Framework cross-platform con su propio motor de renderizado y su propio toolkit de UI.

### Java nativo

En contexto moderno Android, suele referirse a desarrollo Android legado o código existente anterior a la adopción fuerte de Kotlin.

## 3. La pregunta correcta

La pregunta correcta no es:

- “¿Cuál es mejor?”

La pregunta correcta es:

- “¿Qué necesito optimizar?”

Por ejemplo:

- time-to-market
- acceso profundo a plataforma
- equipo disponible
- coste de mantenimiento
- sharing de lógica
- sharing de UI
- performance
- talento del equipo

## 4. Expo

### Fortalezas

- onboarding rápido
- mucha productividad
- buenas APIs comunes
- OTA updates
- EAS build y tooling modernos
- muy buena opción para equipos frontend

### Debilidades

- sigues dentro del mundo React Native y sus límites
- algunas integraciones nativas profundas pueden requerir más trabajo
- no es la mejor opción si necesitas control extremo de iOS/Android desde el día uno

### Cuándo conviene

- MVPs serios
- productos cross-platform
- apps de negocio
- equipos web entrando a mobile
- apps con mapas, auth, formularios, cámara, notificaciones, tiempo real

## 5. React Native CLI

### Fortalezas

- control más directo sobre Android/iOS
- más libertad en integraciones nativas
- sigues teniendo el modelo React Native

### Debilidades

- más carga operativa
- más fricción de configuración
- peor DX inicial que Expo en muchos equipos

### Cuándo conviene

- ya sabes que tendrás trabajo nativo importante
- el equipo ya domina bien Android/iOS
- necesitas una integración que encaja peor en Expo

## 6. Expo vs React Native CLI

### Expo gana cuando

- quieres mover rápido
- priorizas DX
- tu app encaja bien en capacidades comunes
- no necesitas control nativo extremo de entrada

### React Native CLI gana cuando

- el proyecto exige personalización nativa profunda
- la capa Expo no aporta suficiente
- ya sabes que tocarás mucho Android/iOS

### Regla práctica

Si no tienes una razón fuerte para no usar Expo, empieza por Expo.

## 7. Flutter

### Fortalezas

- UI muy consistente entre plataformas
- toolkit propio muy potente
- gran control visual
- buena experiencia para equipos que aceptan aprender su ecosistema

### Debilidades

- no reutilizas React
- ecosistema y mental model distintos
- el equipo debe aceptar Dart y otra forma de construir UI

### Cuándo conviene

- tu equipo ya domina Flutter
- quieres una UI muy controlada y homogénea
- el producto encaja bien con su enfoque

## 8. Expo/React Native vs Flutter

### React Native/Expo

- mejor si tu equipo viene de React
- mejor si quieres transferir talento web
- más natural para quien ya piensa en componentes React

### Flutter

- mejor si el equipo ya domina Flutter o decide apostar fuerte por ese ecosistema
- muy bueno para UI consistente bajo su propio motor

### No hay ganador universal

La mejor decisión depende más del equipo y del producto que de guerras de internet.

## 9. Kotlin nativo

### Fortalezas

- acceso total a Android
- APIs nativas sin capas intermedias
- mejor integración con el ecosistema Android moderno
- gran opción para apps Android-only

### Debilidades

- no compartes UI con iOS
- si luego quieres iOS, el coste se duplica

### Cuándo conviene

- producto solo Android
- Android es estratégico
- necesitas integración profunda con plataforma

## 10. Java nativo

### Contexto real

Hoy Java nativo casi nunca sería la primera recomendación para un proyecto Android nuevo si Kotlin está disponible.

### Dónde sigue apareciendo

- apps legacy
- módulos antiguos
- empresas con base histórica en Java

### Decisión práctica

Si empiezas Android nativo hoy, normalmente Kotlin gana sobre Java.

## 11. Objective-C

### Contexto real

Objective-C sigue importando en:

- código legado iOS
- ciertas librerías antiguas
- integración con proyectos históricos

### Pero para greenfield

Si vas a hacer iOS nativo moderno desde cero, hoy pensarías antes en Swift que en Objective-C.

Eso significa que Objective-C en esta comparación existe más como contexto de legado y compatibilidad que como recomendación principal de arranque.

## 12. Kotlin Multiplatform

### Qué resuelve de verdad

KMP no compite frontalmente con Expo o Flutter como stack de UI cross-platform en todos los casos.

Su fuerza está en compartir:

- domain
- networking
- reglas de negocio
- validaciones
- parte de data layer

### Fortalezas

- compartes lógica sin renunciar a UI nativa por plataforma
- muy fuerte si quieres Android/iOS nativos con core compartido

### Debilidades

- más complejidad arquitectónica
- no siempre reduce tanto trabajo de UI
- exige equipo cómodo con mobile nativo y Kotlin

### Cuándo conviene

- quieres UX nativa por plataforma
- quieres compartir lógica de negocio
- tienes equipo con nivel técnico alto en mobile

## 13. KMP vs Expo

### Expo

- comparte UI
- acelera muchísimo el desarrollo de producto cross-platform
- baja la barrera de entrada

### KMP

- comparte más lógica que UI
- conserva mejor la experiencia nativa por plataforma
- exige más disciplina y más expertise mobile

### Regla práctica

Si tu prioridad es sacar producto cross-platform con equipo web/mobile mixto, Expo suele ganar.

Si tu prioridad es compartir core de negocio manteniendo UI nativa fuerte, KMP puede ganar.

## 14. Tabla mental rápida

### Expo

- comparte UI: sí
- comparte lógica: sí
- DX: muy alta
- complejidad inicial: baja-media

### React Native CLI

- comparte UI: sí
- comparte lógica: sí
- DX: media
- control nativo: más alto

### Flutter

- comparte UI: sí
- comparte lógica: sí
- DX: alta si el equipo ya está dentro
- ecosistema distinto a React

### KMP

- comparte UI: no necesariamente
- comparte lógica: sí
- complejidad inicial: alta

### Kotlin nativo

- comparte UI: no
- comparte lógica con iOS: no, salvo arquitectura adicional
- control Android: máximo

### Java nativo

- comparte UI: no
- control Android: alto
- recomendación para greenfield: baja

### Objective-C

- comparte UI: no
- control iOS: alto
- recomendación para greenfield: muy baja frente a Swift

## 15. Casos de uso

### Caso 1: startup con equipo web React

Mejor candidata:

- Expo

### Caso 2: empresa con app Android-only muy integrada con el sistema

Mejor candidata:

- Kotlin nativo

### Caso 3: producto con UI nativa fuerte por plataforma y lógica compartida compleja

Mejor candidata:

- KMP

### Caso 4: equipo ya senior en Flutter

Mejor candidata:

- Flutter

### Caso 5: proyecto legacy iOS o Android

Mejor candidata:

- depende del legado existente
- Objective-C o Java pueden seguir importando aquí

## 16. Coste humano y coste técnico

La elección no es solo tecnológica. También depende de:

- hiring
- curva de aprendizaje
- mantenimiento
- rotación del equipo
- capacidad de debug
- tooling conocido

Muchas decisiones técnicamente razonables fallan porque el equipo real no puede sostenerlas.

## 17. Qué recomendaría este curso

Para la mayoría de lectores de esta guía, que vienen de Vue y quieren entrar a mobile productivo:

- Expo debería ser la apuesta inicial por defecto

No porque sea “la mejor tecnología del universo”, sino porque optimiza:

- velocidad
- aprendizaje
- productividad
- reutilización del mental model de React

## 18. Cuándo dejar Expo

Podrías salirte de Expo o elegir otra cosa si:

- tu app requiere control nativo muy profundo
- el producto depende de integraciones que empujan fuerte hacia nativo
- la estrategia de empresa exige UX nativa extrema por plataforma
- ya tienes equipo móvil especializado que gana más con otra opción

## 19. Errores comunes

- comparar stacks sin mirar el equipo real
- decidir por moda
- sobrevalorar benchmark aislado
- subestimar coste de mantenimiento
- pensar que compartir UI siempre es gratis
- pensar que nativo siempre es automáticamente mejor para todo

## 20. Preguntas de estudio

1. ¿Qué está optimizando tu producto: velocidad, control nativo o UX nativa por plataforma?
2. ¿Tu equipo realmente puede sostener KMP o nativo puro?
3. ¿Expo te cubre el 80-90% del producto sin sufrimiento?
4. ¿Qué parte de la decisión es técnica y qué parte es organizacional?

## Resumen

No existe una tecnología ganadora universal. Expo, React Native CLI, Flutter, KMP y nativo resuelven problemas cercanos, pero no idénticos. Para la mayoría de developers web que quieren llegar rápido a mobile productivo, Expo suele ser la mejor puerta de entrada. Para necesidades muy específicas, otras opciones ganan.
