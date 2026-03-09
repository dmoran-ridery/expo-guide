# Capítulo 14: Publicaciones OTA en Expo

## Objetivos

- Entender qué son las OTA updates en Expo.
- Saber cuándo convienen y cuándo no.
- Aprender un flujo mental seguro para publicar actualizaciones OTA.

## Documentación oficial recomendada

- Expo Updates overview: https://docs.expo.dev/eas-update/introduction/
- Send updates: https://docs.expo.dev/eas-update/send-updates/
- Runtime versions: https://docs.expo.dev/eas-update/runtime-versions/
- What to know before adopting EAS Update: https://docs.expo.dev/eas-update/getting-started/

## 1. Qué es una OTA en Expo

OTA significa `Over-The-Air update`.

En Expo, una OTA permite publicar cambios de:

- JavaScript
- TypeScript compilado a JS
- assets

sin obligar al usuario a descargar una nueva app desde App Store o Play Store.

## 2. Qué problema resuelve

Las OTA resuelven un problema operativo muy concreto:

- corregir bugs rápidos
- ajustar textos
- mejorar UI
- corregir lógica de negocio en JS
- publicar cambios menores sin pasar otra vez por review de store

Eso reduce muchísimo el tiempo entre detectar un problema y corregirlo.

## 3. Qué NO resuelve

Una OTA no sustituye una build nueva cuando cambias:

- código nativo
- permisos nativos
- configuración binaria
- librerías nativas incompatibles con el binario actual
- capacidades que requieren nueva compilación

Regla simple:

- cambio JS/assets compatible -> OTA posible
- cambio nativo -> build nueva

## 4. Build vs OTA

### Build

Genera un binario instalable:

- `.apk`
- `.aab`
- `.ipa`

### OTA

Actualiza el contenido JS/assets que corre sobre una build ya instalada.

La build pone el “motor”. La OTA cambia parte del “contenido” que ese motor ya sabe ejecutar.

## 5. Concepto clave: runtime version

La `runtime version` existe para evitar que una OTA incompatible llegue a una build que no puede ejecutarla.

Esto importa porque no todas las builds soportan los mismos cambios.

Piensa así:

- mismo runtime compatible -> puede recibir OTA
- runtime distinto -> necesita otra build

## 6. Casos de uso buenos para OTA

### Bugfix de UI

Ejemplos:

- un botón no dispara una acción
- una pantalla no muestra bien un empty state
- un texto está mal

### Corrección de lógica JS

Ejemplos:

- condición mal escrita
- validación de formulario incorrecta
- deduplicación de eventos push/socket con bug

### Ajustes de contenido

Ejemplos:

- textos
- labels
- assets compatibles

## 7. Casos donde NO debes usar OTA

### Cambio de permisos

Si agregas un permiso nuevo de cámara o ubicación, normalmente necesitas build nueva.

### SDK nativo nuevo

Si metes una librería nativa nueva, no basta OTA.

### Cambios que rompen persistencia sin migración clara

Aunque sea JS, publicar una OTA sin pensar migraciones puede romper usuarios reales.

### Cambios demasiado grandes y riesgosos

Si el impacto operacional es alto, a veces conviene build nueva, más QA o rollout más controlado.

## 8. Flujo mental de publicación OTA

Antes de publicar, responde:

1. ¿El cambio es solo JS/assets?
2. ¿Es compatible con la build actual?
3. ¿Qué usuarios lo recibirán?
4. ¿Cómo detectaremos si algo sale mal?
5. ¿Tenemos plan de rollback?

Si no puedes responder esto, todavía no deberías publicar.

## 9. Casos de uso reales

### Caso 1: bug en formulario de login

Problema:

- validación equivocada
- botón mal deshabilitado

Buen candidato para OTA: sí.

### Caso 2: problema en deduplicación entre push y websocket

Problema:

- evento duplicado
- reserva mostrada dos veces

Buen candidato para OTA: sí, si el arreglo es JS puro y compatible.

### Caso 3: agregaste un SDK nativo de pagos

Buen candidato para OTA: no.

Necesitas build nueva.

### Caso 4: cambiaste la estructura de datos persistidos

Buen candidato para OTA: depende.

Solo si la migración está pensada y probada.

## 10. Riesgos reales de OTA

Las OTA son poderosas, pero también peligrosas si se usan sin disciplina.

Riesgos:

- romper usuarios en producción
- generar comportamientos distintos entre usuarios
- perder trazabilidad
- mezclar versiones mentalmente
- lanzar cambios no probados con falsa sensación de seguridad

## 11. Estrategia sana de adopción

Una estrategia razonable suele incluir:

- branches claras
- build estable en producción
- OTA para fixes y mejoras compatibles
- monitoreo post-release
- rollback definido
- relación clara entre release, update y runtime

## 12. OTA y observabilidad

Si usas OTA sin observabilidad, vas medio ciego.

Deberías poder correlacionar:

- versión de app
- runtime version
- update publicada
- entorno
- errores posteriores

Por eso Sentry o una herramienta equivalente es muy útil.

## 13. OTA y Sentry

Buena combinación:

- publicas OTA
- monitorizas errores
- detectas regresiones rápido
- haces rollback si hace falta

En producción real, estas dos capas suelen ir de la mano:

- distribución rápida
- visibilidad rápida

## 14. OTA y testing

Aunque OTA acelera, no elimina necesidad de prueba.

Checklist mínimo antes de publicar:

- probar flujo principal afectado
- revisar login/sesión si el cambio toca auth
- revisar persistencia si el cambio toca storage
- revisar navegación si el cambio toca rutas
- revisar errores visibles y loading states

## 15. Ejemplo conceptual de decisión

Supón este cambio:

- actualizas texto de checkout
- corriges validación de formulario
- cambias color de botón

Todo eso puede ir por OTA.

Ahora añade esto:

- integras nueva librería nativa para escaneo

Ese cambio ya te obliga a build nueva.

## 16. Buenas prácticas

- usa OTA para cambios compatibles y acotados
- evita mezclar muchas cosas en una sola update
- documenta qué cambió
- monitorea después de publicar
- ten estrategia de rollback
- no uses OTA como excusa para bajar QA

## 17. Errores comunes

- creer que “si compila en JS, entonces OTA sirve”
- olvidar runtime version
- no pensar en persistencia y migraciones
- no monitorear después del publish
- meter cambios muy grandes en una sola OTA
- usar OTA para compensar mala gestión de release

## 18. Arquitectura mental recomendada

Piensa en tres capas operativas:

- build
- update OTA
- observabilidad

Una app Expo profesional entiende claramente cómo interactúan esas tres.

## 19. Caso de estudio

Tienes una app Expo con:

- auth
- mapa
- favoritos
- reservas

Descubres un bug en producción:

- una reserva duplicada aparece al recibir push y websocket

Si el fix vive solo en lógica JS:

- puedes publicar OTA
- monitorizar con Sentry
- revisar si los errores caen

Si además decides agregar un SDK nativo nuevo para tracking:

- ese cambio ya no entra por OTA

## 20. Preguntas de estudio

1. ¿Qué diferencia conceptual hay entre build y OTA?
2. ¿Qué cambios de tu app actual serían buenos candidatos para OTA?
3. ¿Qué riesgos introduces si publicas OTA sin observabilidad?
4. ¿Cómo decidirías si un cambio requiere runtime nuevo?

## Resumen

Las OTA en Expo son una ventaja operativa enorme cuando se usan con criterio. Sirven para mover rápido cambios compatibles de JS y assets, pero no reemplazan builds nuevas ni eliminan la necesidad de testing, observabilidad y disciplina de release.
