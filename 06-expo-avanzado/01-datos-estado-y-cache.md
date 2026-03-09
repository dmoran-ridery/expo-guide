# Modulo 6.1: Datos, estado y cache

## 1. La pregunta central

Cuando construyes una app Expo seria, una de las primeras decisiones es:

“¿Este dato vive en el servidor, en el cliente o solo en esta pantalla?”

Si respondes mal, la app se complica enseguida.

## 2. Regla operativa

- servidor: TanStack Query
- cliente compartido: Zustand
- local de pantalla: estado React

## 3. Cache no es lo mismo que store global

Guardar resultados remotos en una store global suele parecer facil al principio y doloroso despues:

- invalidacion manual
- duplicacion de loading/error
- reintentos improvisados

## 4. Mutation y sincronizacion

Una mutation no termina al hacer `POST`. Termina cuando el resto de la app refleja el nuevo estado correctamente.

## 5. Preguntas de estudio

1. ¿Que datos de tu proyecto son claramente servidor?
2. ¿Que estado hoy estas guardando mal en una store?
3. ¿Que invalidaciones te costaria modelar a mano?
