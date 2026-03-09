# Capitulo 7: Screaming Architecture

## Objetivos

- Entender el principio de que la arquitectura debe gritar el dominio.
- Pasar de carpetas tecnicas a carpetas centradas en negocio.

## Documentacion base recomendada

- Aunque este capitulo es mas conceptual que dependiente de una libreria, conviene apoyarse en la documentacion oficial de Expo Router para separar bien `app/` de `features`: https://docs.expo.dev/router/introduction

## 1. El problema

Muchos proyectos frontend empiezan asi:

```text
components/
hooks/
services/
screens/
utils/
```

Eso ordena por tipo tecnico, no por negocio. Cuando la app crece, cuesta encontrar el flujo real de una feature.

### Por que ese problema empeora con el tiempo

Al principio una estructura tecnica parece limpia porque hay pocos archivos. El problema aparece cuando ya tienes:

- varias pantallas
- varias llamadas remotas
- reglas de negocio repartidas
- varios developers tocando la misma app

Entonces empiezan preguntas toxicas para el mantenimiento:

- “donde vive realmente esta logica?”
- “por que este hook depende de dos services distintos?”
- “esta card es de places o de bookings?”
- “quien es owner de este flujo?”

## 2. La idea de screaming architecture

Cuando alguien entra al repo deberia entender en segundos que producto construyes.

```text
features/
  auth/
  places/
  bookings/
  profile/
shared/
```

Eso grita dominio.

### La intuicion importante

Una buena arquitectura no solo ordena archivos. Tambien comunica que considera importante el equipo.

Si lo primero que grita tu repo es:

- `utils`
- `helpers`
- `services`

entonces el repo esta gritando detalles tecnicos. Si lo primero que grita es:

- `auth`
- `bookings`
- `catalog`
- `payments`

entonces el repo esta gritando negocio.

## 3. Ejemplo comparado

### Estructura tecnica

```text
components/
  Card.tsx
services/
  auth.ts
  places.ts
hooks/
  useLogin.ts
  usePlaces.ts
```

### Estructura que grita negocio

```text
features/
  auth/
    components/
    hooks/
    api/
  places/
    components/
    hooks/
    api/
```

### Lectura comparada

En la estructura tecnica puedes encontrar “como” esta hecho algo. En la estructura por dominio puedes encontrar “para que” existe ese codigo. Esa diferencia es enorme para onboarding y mantenimiento.

## 4. Reglas practicas

- Primero dominio, luego tecnica.
- Evita carpetas globales genericas demasiado pronto.
- Extrae a `shared/` solo cuando algo esta realmente reutilizado.
- Nombra segun lenguaje del producto.

### Regla adicional: shared debe doler antes de existir

No subas algo a `shared/` en la primera repeticion. Espera a ver:

- repeticion real en varias features
- un concepto verdaderamente transversal
- un ownership claro

De lo contrario terminas creando un basurero elegante.

## 5. Ejemplo de feature

```text
features/
  places/
    components/
      PlaceCard.tsx
    queries/
      usePlacesQuery.ts
    api/
      fetchPlaces.ts
    types/
      Place.ts
```

### Mejor version del ejemplo

```text
features/
  places/
    components/
      PlaceCard.tsx
      PlaceFilters.tsx
    screens/
      PlacesScreen.tsx
      PlaceDetailsScreen.tsx
    hooks/
      usePlacesFilters.ts
    queries/
      usePlacesQuery.ts
      usePlaceDetailsQuery.ts
    api/
      fetchPlaces.ts
      fetchPlaceById.ts
    mappers/
      mapPlaceDto.ts
    types/
      Place.ts
      PlaceDto.ts
```

Esto sigue siendo screaming architecture aunque internamente haya capas tecnicas pequeñas. La clave es que todo sigue agrupado por dominio.

## 6. Ventajas

- onboarding mas rapido
- menos acoplamiento accidental
- ownership claro
- mejor escalado por feature

### Ventaja menos obvia: conversaciones mas sanas

Cuando la arquitectura grita dominio, las conversaciones de equipo mejoran:

- “hay que tocar `bookings`”
- “esto deberia vivir en `profile`”
- “este flujo sale de `auth` y termina en `checkout`”

Eso parece menor, pero reduce ambigüedad tecnica.

## 7. Limites

Screaming architecture sola no te da todas las reglas de capas. Solo te da una direccion muy sana: el dominio va primero.

### Lo que no resuelve por si sola

- donde validar DTOs
- donde viven los casos de uso
- como aislar infraestructura
- como testear cada capa

Por eso en los siguientes capitulos el curso la extiende hacia una arquitectura por feature y luego compara con hexagonal.

## 8. Ejemplo aplicado a Expo Router

```text
app/
  (public)/
    login.tsx
  (protected)/
    places/
      index.tsx
      [id].tsx
features/
  auth/
  places/
  bookings/
shared/
```

La carpeta `app/` organiza rutas. La carpeta `features/` organiza negocio. No mezcles ambas responsabilidades.

### Regla recomendada

- `app/` decide navegacion
- `features/` implementa producto
- `shared/` concentra piezas realmente transversales

Si una pantalla empieza a contener demasiada logica de negocio, la pantalla debe adelgazar y delegar hacia la feature.

## 9. Errores comunes

- Crear `components/` global con decenas de piezas sin contexto.
- Mover demasiado pronto cosas a `shared/`.
- Nombrar features por detalles tecnicos en lugar de casos de negocio.
- Creer que screaming architecture obliga a una sola profundidad de carpetas.
- Copiar una estructura “bonita” sin que el dominio real la justifique.

## 10. Caso de estudio: app de reservas

Imagina una app con:

- login
- buscar alojamientos
- reservar
- pagar
- ver historial

Una estructura pobre seria:

```text
components/
hooks/
services/
screens/
```

Una estructura mas expresiva seria:

```text
features/
  auth/
  search/
  bookings/
  payments/
  history/
shared/
```

En cuanto lees eso ya entiendes mejor el producto.

## 11. Ejercicio

Reorganiza mentalmente una app de ecommerce desde carpetas tecnicas a carpetas de dominio.

## 12. Solucion guia

```text
features/
  catalog/
  cart/
  checkout/
  orders/
  profile/
shared/
  ui/
  lib/
```

## 13. Preguntas de estudio

1. ¿Que esta gritando tu estructura actual: tecnologia o negocio?
2. ¿Que carpetas genericas tienes hoy que podrian reorganizarse por feature?
3. ¿Que cosas viven en `shared/` por comodidad y no por necesidad real?

## Resumen

Screaming architecture es un cambio de perspectiva. Dejas de preguntar “donde pongo este hook” y empiezas a preguntar “a que parte del negocio pertenece esto”.
