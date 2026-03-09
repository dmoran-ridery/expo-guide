# Modulo 6.2: Routing, auth y formularios

## 1. Routing como frontera

Expo Router no solo organiza pantallas. Tambien te obliga a decidir:

- que es publico
- que es protegido
- que layout comparten ciertas rutas

## 2. Auth sana

No metas toda la autenticacion en una pantalla `login.tsx`.

Separacion recomendada:

- formulario
- caso de uso de login
- almacenamiento de sesion
- frontera de rutas protegidas

## 3. Formularios reales

Cuando un formulario tiene:

- varios campos
- validacion
- estados de submit
- estructura anidada

`react-hook-form` deja de ser lujo y empieza a ser herramienta base.

## 4. Preguntas de estudio

1. ¿Donde pones la frontera entre auth, UI y navegacion?
2. ¿Que validacion haces en input y cual en frontera de datos?
3. ¿Que formulario de tu app exige ya una libreria especializada?
