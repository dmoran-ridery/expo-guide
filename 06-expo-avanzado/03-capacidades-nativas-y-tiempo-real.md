# Modulo 6.3: Capacidades nativas y tiempo real

## 1. Expo brilla aqui

Este es el terreno donde Expo demuestra mas valor practico:

- camara
- galeria
- ubicacion
- notificaciones
- permisos

## 2. Tiempo real

Una app con websocket o push no tiene solo “mas tecnologia”. Tiene mas estados del mundo:

- conectado
- reconectando
- desincronizado
- evento duplicado

## 3. Regla de diseño

Cuando dos canales pueden informar lo mismo, crea una capa de deduplicacion y no actualices UI directamente desde ambos.

## 4. Preguntas de estudio

1. ¿Que permisos necesita realmente tu app?
2. ¿Que flujo puede llegar por push y websocket al mismo tiempo?
3. ¿Que parte de esto exige infraestructura y cual dominio?
