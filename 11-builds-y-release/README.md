# Capitulo 11: Builds y release en Expo

## Objetivos

- Entender la diferencia entre desarrollo, build local, build en EAS y release de producción.
- Separar correctamente build binaria, OTA update y submit a stores.
- Aprender a generar Android e iOS desde local.
- Diseñar un flujo de release más serio para proyectos Expo.

## Documentación oficial recomendada

- EAS Build introduction: https://docs.expo.dev/build/introduction/
- Build your project for app stores: https://docs.expo.dev/deploy/build-project/
- Run EAS Build locally: https://docs.expo.dev/build-reference/local-builds/
- Create a release build locally: https://docs.expo.dev/guides/local-app-production/
- Expo prebuild / CNG: https://docs.expo.dev/workflow/prebuild/
- EAS Submit: https://docs.expo.dev/submit/introduction/
- Troubleshooting build errors: https://docs.expo.dev/build-reference/troubleshooting/

## 1. Mapa mental correcto

En Expo se confunden mucho estas piezas:

- correr la app en desarrollo
- compilar una app nativa localmente
- generar un binario para QA o tiendas
- publicar una OTA
- subir una build a Google Play o App Store Connect

No son lo mismo.

### Traducción rápida

- `npx expo start`: bundler de desarrollo
- `npx expo run:android` / `npx expo run:ios`: compilar localmente proyecto nativo
- `eas build`: compilar binario usando EAS
- `eas build --local`: correr el pipeline de EAS en tu máquina
- `eas update`: enviar cambios OTA
- `eas submit`: subir binarios a tiendas

## 2. Build vs OTA

Esta es la distinción que más errores de release evita.

### Build

Genera un binario instalable:

- Android: `.apk` o `.aab`
- iOS: `.ipa`

Hace falta nueva build cuando cambias:

- dependencias nativas
- plugins de Expo
- permisos
- configuración nativa
- código de `android/` o `ios/`

### OTA

Actualiza:

- JavaScript
- assets
- cambios compatibles con la build ya instalada

No sirve para:

- cambios nativos nuevos
- SDKs nativos nuevos
- permisos nuevos
- cambios de runtime incompatibles

## 3. Rutas reales para compilar en Expo

Tienes tres caminos principales:

1. desarrollo local con `expo run`
2. build remota con `eas build`
3. build local con `eas build --local`

Cada uno resuelve algo distinto.

## 4. Compilar localmente para desarrollo nativo

Cuando quieres verificar que la app compila y corre con toolchains nativos locales, usa:

```bash
npx expo run:android
npx expo run:ios
```

Según la documentación oficial de Expo, si no existen las carpetas nativas, estos comandos ejecutan `prebuild` automáticamente la primera vez.

### Cuándo usar esto

- validar integración nativa local
- probar un plugin
- reproducir un fallo de compilación
- trabajar con dev client
- depurar problemas antes de subir a EAS

## 5. Generar Android desde local

### Opción A: compilar y ejecutar localmente

```bash
npx expo run:android
```

Para probar en release mode de forma más fiel:

```bash
npx expo run:android --variant release
```

### Qué necesitas

- Android Studio o toolchain Android instalada
- JDK
- Android SDK
- emulador o dispositivo

### Cuándo conviene

- validar si la app realmente compila
- reproducir errores de Gradle
- verificar comportamiento de una release local

## 6. Generar iOS desde local

### Opción A: compilar y ejecutar localmente

```bash
npx expo run:ios
```

Para release mode:

```bash
npx expo run:ios --configuration Release
```

### Qué necesitas

- macOS
- Xcode
- CocoaPods
- simulador o dispositivo

### Regla importante

Para compilar iOS real localmente necesitas entorno Apple. Expo no elimina esa realidad. Lo que sí hace es simplificar cómo llegas al proyecto nativo.

## 7. Crear builds locales de producción de verdad

Una cosa es correr la app localmente en modo release. Otra es generar el artefacto de producción para tienda.

La documentación oficial de Expo recomienda, para builds locales de producción:

- generar `android/` e `ios/` si usas CNG
- seguir pasos nativos estándar de Android e iOS
- para Android, generar `.aab`
- para iOS, generar `.ipa`

## 8. Android release local completo

### Paso 1: generar proyecto nativo si hace falta

```bash
npx expo prebuild
```

### Paso 2: crear o recuperar keystore

Si ya construiste con EAS antes, puedes reutilizar credenciales descargadas. Si no, necesitas crear una upload key para Android.

### Paso 3: generar bundle release

Desde `android/`:

```bash
./gradlew app:bundleRelease
```

Eso genera el `.aab` para Google Play.

### Salida típica

Suele terminar en una ruta del estilo:

```text
android/app/build/outputs/bundle/release/app-release.aab
```

### Cuándo usar este camino

- políticas de empresa que prohíben cloud build
- debugging avanzado de release
- pipelines locales o CI propios

## 9. iOS release local completo

Para iOS local de producción necesitas:

- macOS
- Xcode
- certificado de distribución
- provisioning profile
- proyecto `ios/` generado

Luego generas el archive y exportas el `.ipa` con herramientas nativas de Apple.

Expo en su documentación te dirige a los pasos nativos correspondientes porque, a partir de ahí, la distribución iOS sigue siendo un proceso nativo real.

### Qué significa en la práctica

Expo simplifica la configuración del proyecto y el pipeline, pero iOS sigue requiriendo:

- firma correcta
- perfiles
- tooling Apple

## 10. `eas build` en la nube

Este es el camino más cómodo para la mayoría de equipos:

```bash
eas build --platform android
eas build --platform ios
```

### Ventajas

- menos fricción local
- no necesitas macOS para disparar build iOS remota
- mejor para equipo y CI
- manejo de credenciales más cómodo

### Cuándo conviene

- equipo pequeño o mediano
- pipelines simples
- release recurrente
- no quieres pelearte con toolchains locales cada vez

## 11. `eas build --local`

Expo también permite correr el proceso de EAS Build en tu propia máquina:

```bash
eas build --platform android --local
eas build --platform ios --local
```

### Para qué sirve realmente

- depurar fallos de build que ves en EAS
- cumplir políticas de infraestructura
- acercarte al pipeline de EAS sin usar la nube

### Limitaciones importantes

Según la documentación oficial:

- no soporta todas las opciones del cloud build
- tú instalas y mantienes toolchains
- las variables “secret” de EAS no funcionan igual localmente
- debes compilar por plataforma, no `all`

## 12. `prebuild` y CNG

Expo moderno usa Continuous Native Generation.

Idea práctica:

- si no tienes `android/` y `ios/`, Expo puede generarlos
- `expo run:*` y `eas build` suelen disparar `prebuild` si hace falta
- si ya gestionas esas carpetas directamente, debes tratarlas como proyectos nativos reales

### Cuándo ejecutar `prebuild --clean`

Conviene cuando:

- tocaste config plugins
- tocaste `app.json` o `app.config`
- el proyecto nativo quedó desalineado
- quieres regenerar código nativo limpio

```bash
npx expo prebuild --clean
```

## 13. Verificar localmente antes de culpar a EAS

Expo recomienda comprobar que la app compila localmente si un build remoto falla.

Buena secuencia:

```bash
npx expo run:android --variant release
npx expo run:ios --configuration Release
```

Si ni siquiera compila localmente con tooling equivalente, culpar a EAS suele ser perder tiempo.

## 14. Perfiles de build

Conviene declarar perfiles claros:

- `development`
- `preview`
- `production`

Ejemplo conceptual de `eas.json`:

```json
{
  "build": {
    "development": {
      "developmentClient": true
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {
      "autoIncrement": true
    }
  }
}
```

## 15. Android: `.apk` vs `.aab`

### `.apk`

Conviene para:

- instalación manual
- QA rápida
- pruebas internas simples

### `.aab`

Conviene para:

- publicación en Google Play
- distribución de producción

Regla práctica:

- QA rápida: a veces `apk`
- tienda: normalmente `aab`

## 16. iOS: simulador vs dispositivo vs TestFlight

No es lo mismo:

- simulador local
- dispositivo real
- build subida a TestFlight

Muchos problemas reales solo aparecen en dispositivo:

- notificaciones
- permisos
- cámara
- ubicación
- performance
- firma y distribución

## 17. Submit a tiendas

Después del build, llega la subida.

Con EAS:

```bash
eas submit --platform android
eas submit --platform ios
```

Si el binario es local:

```bash
eas submit --platform android --path ./app-release.aab
eas submit --platform ios --path ./app.ipa
```

## 18. Checklist serio de release

- versión y build number correctos
- variables de entorno correctas
- permisos revisados
- íconos y splash correctos
- deeplinks verificados
- auth desde instalación limpia
- persistencia verificada
- Sentry/monitoring activo
- OTA strategy clara
- changelog y notas internas

## 19. Caso de estudio: app con mapas y notificaciones

Si tu app usa:

- login
- mapas
- ubicación
- favoritos persistidos
- push notifications

antes de release deberías probar al menos:

- permisos denegados
- restauración de sesión
- apertura limpia tras instalar
- retorno de background a foreground
- recepción de push real
- comportamiento offline parcial

## 20. Cuándo usar cada ruta

### `expo run:android` / `expo run:ios`

Cuando:

- desarrollas localmente
- depuras integración nativa
- verificas release local

### `eas build`

Cuando:

- quieres pipeline simple
- necesitas iOS sin macOS local
- tu equipo trabaja con builds compartidas

### `eas build --local`

Cuando:

- depuras build failures
- necesitas control de infraestructura
- quieres acercarte al pipeline EAS en local

### build nativa manual local

Cuando:

- necesitas `.aab` o `.ipa` generados localmente
- tu empresa exige compilación local o CI propio

## 21. Errores comunes

- confundir `expo start` con una build real
- creer que OTA reemplaza una nueva build
- no probar release mode localmente
- no distinguir QA build de production build
- romper native config y descubrirlo al final
- no controlar credenciales ni firma

## 22. Ejercicios

1. Explica cuándo un cambio requiere nueva build y cuándo podría ir por OTA.
2. Diseña un flujo de release Android usando EAS.
3. Diseña un flujo de release Android local sin EAS cloud.
4. Explica qué pasos adicionales exige iOS local respecto a Android.

## 23. Soluciones guía

- Nueva build: cambios nativos, permisos, plugins, runtime incompatible.
- OTA: cambios JS y assets compatibles.
- Android local: `prebuild`, keystore, `./gradlew app:bundleRelease`, validación y submit.
- iOS local: macOS, Xcode, firma, archive y export de `.ipa`.

## 24. Preguntas de estudio

1. ¿Sabes distinguir build de desarrollo, build preview y release build?
2. ¿Podrías generar Android desde local sin depender de EAS cloud?
3. ¿Entiendes por qué iOS local exige tooling Apple?
4. ¿Tu equipo tiene claro cuándo usar OTA y cuándo no?

## 25. Rubrica de madurez

Una app Expo se vuelve operativamente seria cuando:

- compila localmente en release mode
- tiene perfiles de build claros
- distingue EAS Build, build local y OTA
- puede generar artefactos reproducibles
- no depende de memoria tribal para publicar

## Resumen

Builds y release en Expo no son solo “correr un comando”. Son una disciplina operativa. Si distingues bien desarrollo, compilación local, EAS Build, OTA y submit, reduces muchísimo los errores de publicación y ganas control real del ciclo de entrega.
