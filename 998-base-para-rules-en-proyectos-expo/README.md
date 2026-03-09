# Capitulo 998: Base para crear un `.rules` en proyectos modernos con Expo

## Objetivos

- Definir una base seria para escribir un archivo `.rules` o una guia de convenciones del proyecto.
- Traducir decisiones arquitectonicas del curso a reglas operativas.
- Evitar ambiguedad en equipos grandes.
- Convertir buenas practicas en criterios verificables.

## Documentacion oficial recomendada

- Expo docs: https://docs.expo.dev/
- Expo Router docs: https://docs.expo.dev/router/introduction/
- React docs: https://react.dev/
- React Native docs: https://reactnative.dev/docs/getting-started
- TanStack Query docs: https://tanstack.com/query/latest/docs/framework/react
- Zustand docs: https://zustand.docs.pmnd.rs/
- Zod docs: https://zod.dev/

## 1. Que es un `.rules`

En muchos equipos modernos, un archivo `.rules` funciona como una capa de gobierno tecnico ligera. No sustituye la arquitectura, pero la aterriza.

Un buen `.rules` no dice solo:

- “usa TypeScript”
- “haz componentes limpios”
- “separa responsabilidades”

Eso es demasiado vago.

Un buen `.rules` dice cosas concretas, por ejemplo:

- donde puede vivir una mutation
- cuando un tipo es DTO y cuando es dominio
- cuando usar Zustand y cuando no
- si una pantalla puede llamar Axios directamente
- donde se valida un contrato remoto

## 2. Que problema resuelve

Sin reglas escritas, un proyecto grande se degrada de forma silenciosa:

- cada developer organiza distinto
- aparecen varias arquitecturas dentro del mismo repo
- la UI empieza a importar cosas de infraestructura
- los stores crecen sin ownership
- se reutilizan DTOs como si fueran modelos de dominio

El resultado no es solo desorden. El resultado es friccion:

- code reviews mas lentas
- onboarding peor
- bugs por dependencias mal cortadas
- dificultad para refactorizar

## 3. Principios de un `.rules` bueno

### Debe ser concreto

Malo:

- “mantener el codigo limpio”

Bueno:

- “las pantallas no importan clientes HTTP”
- “los DTOs de request y response viven en `infrastructure`”

### Debe ser corto de leer pero profundo de aplicar

Un `.rules` no debe convertirse en tratado filosofico. Debe ser operativo.

### Debe reflejar el stack real del equipo

Si tu proyecto usa Expo Router, TanStack Query, Zustand y Zod, las reglas deben hablar de eso. No de arquitectura abstracta desconectada del repo.

### Debe cubrir ownership

La mayoria de errores de arquitectura no son por falta de carpetas. Son por falta de ownership.

## 4. Estructura minima recomendada de un `.rules`

```text
1. Filosofia general
2. Estructura del proyecto
3. Reglas por capa
4. Reglas de estado
5. Reglas de datos remotos
6. Reglas de formularios
7. Reglas de navegacion
8. Reglas de UI y estilos
9. Reglas de testing
10. Reglas de build, OTA y release
11. Anti-patrones
12. Checklist de PR
```

## 5. Filosofia general recomendada

Base sugerida para Expo moderno:

- organizar por features
- mantener screaming architecture en primer nivel
- usar clean architecture de forma pragmatica
- aislar contratos remotos con DTOs y mappers
- separar estado servidor de estado cliente
- minimizar estado global
- favorecer componentes pequeños con ownership claro

## 6. Reglas de estructura del proyecto

Ejemplo de reglas:

```md
- Las features viven en `features/`.
- Cada feature puede tener `presentation`, `application`, `domain` e `infrastructure`.
- `shared/` solo admite piezas realmente compartidas.
- `app/` contiene routing, layouts y wiring de navegación, no lógica de negocio.
```

### Ejemplo de arbol coherente

```text
app/
features/
  auth/
  bookings/
  places/
shared/
  ui/
  lib/
  config/
  theme/
```

## 7. Reglas por capa

### `presentation`

```md
- Puede usar React, React Native, Expo Router y hooks de UI.
- Puede usar TanStack Query para consumo desde UI.
- No puede importar Axios directo ni DTOs remotos.
- La lógica efímera de pantalla vive aquí.
```

### `application`

```md
- Contiene casos de uso y contratos.
- Expresa flujos del producto.
- No depende de componentes, pantallas ni navegación.
- No conoce detalles HTTP concretos.
```

### `domain`

```md
- Contiene entidades y reglas del negocio.
- Debe ser el nivel más estable.
- No depende de React, Expo, Axios o navegación.
```

### `infrastructure`

```md
- Contiene clientes HTTP, storage, sensores, sockets y SDKs externos.
- Aquí viven DTOs de request/response, schemas y mappers remotos.
- Implementa puertos definidos por `application`.
```

## 8. Reglas de ownership de tipos

Ejemplo fuerte:

```md
- Los tipos de formulario no son DTOs.
- Los tipos de dominio no usan nombres remotos de backend.
- Los request DTOs y response DTOs viven en `infrastructure/dto/`.
- Los inputs de casos de uso viven en `application/dto/`.
- Los view models de UI viven en `presentation/view-models/`.
```

### Tabla de ownership

| Tipo | Capa |
| --- | --- |
| `LoginFormValues` | `presentation` |
| `LoginInput` | `application` |
| `LoginRequestDto` | `infrastructure` |
| `SessionResponseDto` | `infrastructure` |
| `Session` | `domain` |

## 9. Reglas de estado

Base recomendada:

```md
- Estado efímero de pantalla: `useState`, `useReducer`, hooks locales.
- Estado servidor: TanStack Query.
- Estado cliente global: Zustand solo si varias zonas necesitan compartirlo.
- No usar Zustand como caché remota.
- No duplicar en stores datos que ya viven en TanStack Query salvo necesidad justificada.
```

### Anti-patrones de estado

- meter toda la sesión, perfil, listas y formularios en un store gigante
- usar `useEffect` para copiar datos de query a estado local sin motivo
- usar contexto global para todo

## 10. Reglas de datos remotos

Ejemplo base:

```md
- Toda respuesta remota debe validarse en frontera si es crítica o inestable.
- Los clientes HTTP se centralizan en `shared/lib/` o `infrastructure/api/`.
- Las pantallas no ejecutan `axios.get` directo.
- Los DTOs se transforman antes de llegar a la UI.
- Las mutaciones viven como casos de uso o hooks de presentación que delegan a casos de uso.
```

### Ejemplo correcto

```text
screen
-> hook de UI
-> use case
-> repository
-> api client
-> schema
-> mapper
-> domain
```

## 11. Reglas de formularios

Base recomendada:

```md
- Formularios reales usan `react-hook-form`.
- Validación estructural con `zod`.
- Validación visual inmediata puede vivir en `presentation`.
- Inputs de formulario no se mandan directo a la API.
- Formularios grandes se dividen en componentes de campo reutilizables.
```

### Regla útil

`FormValues` no es lo mismo que `Input` del caso de uso.

## 12. Reglas de navegación

```md
- Expo Router resuelve rutas y layouts.
- `app/` no contiene lógica de negocio.
- La protección de rutas se hace en layouts o guards, no dispersa en cualquier pantalla.
- Las pantallas pueden leer params de ruta, pero no deben acoplar su dominio a esa forma externa.
```

## 13. Reglas de UI y estilos

```md
- La UI compartida vive en `shared/ui/`.
- Los estilos pueden ser manuales o con NativeWind, pero el proyecto debe elegir un criterio dominante.
- Los componentes visuales no deben conocer DTOs ni clientes HTTP.
- Evitar componentes monstruo con UI, fetch, navegación y lógica de negocio en el mismo archivo.
```

## 14. Reglas de testing

```md
- `domain`: unit tests puros.
- `application`: tests de casos de uso.
- `infrastructure`: tests de mappers, parseo y adapters.
- `presentation`: tests de interacción y render.
- E2E para flujos críticos, no para cada microdetalle visual.
```

## 15. Reglas de build, OTA y release

```md
- Distinguir claramente build binaria de OTA.
- Cambios nativos requieren nueva build.
- Toda OTA debe tener monitoreo y rollback plan.
- El release checklist vive versionado en el repo.
```

## 16. Anti-patrones que un `.rules` debería prohibir

- pantallas haciendo `axios.get` o `axios.post`
- DTOs importados desde UI
- stores globales sin ownership claro
- lógica de navegación mezclada con lógica de dominio
- helpers genéricos que esconden reglas de negocio
- `shared/` convertido en basurero técnico
- reuse del mismo tipo para form, dominio y response remota

## 17. Ejemplo base de `.rules`

```md
# Expo Project Rules

## Arquitectura
- El proyecto se organiza por features.
- Cada feature puede contener `presentation`, `application`, `domain` e `infrastructure`.
- `app/` solo contiene rutas, layouts y wiring de navegación.

## Estado
- TanStack Query para estado servidor.
- Zustand solo para estado cliente compartido.
- Estado efímero en hooks locales.

## Datos remotos
- Las pantallas no importan clientes HTTP.
- Los DTOs viven en `infrastructure/dto`.
- Las respuestas remotas se validan con esquemas cuando el riesgo lo justifique.
- Los mappers transforman contratos remotos a modelos internos.

## Formularios
- Formularios reales usan `react-hook-form`.
- La validación estructural usa `zod`.

## Ownership
- `domain` no conoce DTOs.
- `presentation` no conoce DTOs.
- `application` no depende de componentes ni navegación.

## Testing
- Cada feature debe tener cobertura de reglas críticas.
- Los flujos críticos del negocio deben tener E2E o smoke real.
```

## 18. Checklist para revisar si tu `.rules` sirve de verdad

- ¿prohíbe anti-patrones concretos?
- ¿explica dónde vive cada tipo de lógica?
- ¿define ownership de tipos?
- ¿menciona las herramientas reales del stack?
- ¿sirve para revisar un PR con criterios objetivos?
- ¿evita discusiones repetidas en el equipo?

## 19. Ejercicios

1. Escribe un `.rules` mínimo de 20 líneas para una app Expo con auth, bookings y mapas.
2. Añade reglas específicas para DTOs, formularios y estado.
3. Decide qué reglas deberían ser obligatorias y cuáles recomendaciones.
4. Diseña una checklist de PR basada en el `.rules`.

## 20. Solución guía

Una buena base para `.rules` en Expo moderno debería dejar cerrados al menos estos puntos:

- estructura por features
- separación de capas
- estado servidor vs estado cliente
- ownership de tipos
- DTOs y mappers
- reglas de formularios
- testing mínimo
- build vs OTA

## 21. Preguntas de estudio

1. ¿Qué discusiones repetidas de tu equipo podrían resolverse con un `.rules` bien escrito?
2. ¿Qué anti-patrones aparecen hoy en tu proyecto por falta de reglas claras?
3. ¿Qué partes del `.rules` deberían ser verificables en code review?

## Resumen

Un `.rules` útil para Expo no es decoración. Es una traducción operativa de la arquitectura del proyecto. Si está bien escrito, acelera reviews, mejora onboarding, reduce ambigüedad y hace que la arquitectura sobreviva al crecimiento del equipo.
