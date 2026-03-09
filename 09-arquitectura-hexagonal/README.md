# Capitulo 9: Arquitectura hexagonal

## Objetivos

- Entender puertos y adaptadores en un contexto frontend/Expo.
- Saber cuando la hexagonal aporta valor real y cuando introduce coste innecesario.

## Documentacion base recomendada

- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/index.html
- TanStack Query React docs: https://tanstack.com/query/latest/docs/framework/react
- Zustand docs: https://zustand.docs.pmnd.rs/
- Zod docs: https://zod.dev/

## 1. Idea central

La logica de negocio no deberia depender de detalles externos como HTTP, AsyncStorage o WebSocket. Esos detalles entran por adaptadores.

### Intuicion correcta

No se trata de “crear interfaces por deporte”. Se trata de aislar aquello que cambia por razones distintas:

- el dominio cambia por reglas de negocio
- la infraestructura cambia por APIs, SDKs o storage

Si mezclas ambas cosas, cada cambio tecnico contamina la logica de negocio.

## 2. Lenguaje base

- `core` o `domain`: reglas puras
- `ports`: contratos de entrada y salida
- `adapters`: implementaciones concretas

### Traduccion a frontend

En frontend muchas personas creen que hexagonal solo aplica al backend. Error. En Expo tambien tienes fronteras externas:

- HTTP
- AsyncStorage
- SecureStore
- WebSockets
- sensores del dispositivo
- notificaciones push

## 3. Ejemplo de puerto de salida

```ts
export interface PlacesRepository {
  getAll(): Promise<Place[]>;
}
```

## 4. Caso de uso

```ts
export class GetPlaces {
  constructor(private readonly repository: PlacesRepository) {}

  async execute() {
    return this.repository.getAll();
  }
}
```

### Que gana este caso de uso

Puede ejecutarse contra:

- un repositorio HTTP
- un repositorio local
- un fake para tests

sin cambiar el codigo del caso de uso.

## 5. Adapter HTTP

```ts
export class HttpPlacesRepository implements PlacesRepository {
  async getAll(): Promise<Place[]> {
    const response = await api.get("/places");
    const parsed = placeDtoSchema.array().parse(response.data);
    return parsed.map(mapPlaceDtoToDomain);
  }
}
```

### Y si mañana cambia la API

Idealmente cambias el adapter y, si hace falta, el mapper. El dominio y el caso de uso deberian moverse menos.

## 6. Adapter local

```ts
export class LocalPlacesRepository implements PlacesRepository {
  async getAll(): Promise<Place[]> {
    return [
      {
        id: "local-1",
        title: "Offline place",
        coordinates: { lat: 0, lng: 0 },
      },
    ];
  }
}
```

## 7. Uso desde UI

```ts
const repository = new HttpPlacesRepository();
const getPlaces = new GetPlaces(repository);
```

### Composicion de dependencias

En proyectos reales esta composicion no deberia quedar desperdigada por pantallas. Lo sano es centralizarla en:

- factories
- módulos de composition root
- providers de infraestructura

## 8. Ventajas reales

- facilita tests
- separa dominio de infraestructura
- permite cambiar adaptadores

### Ventaja adicional

Te obliga a nombrar explicitamente las dependencias importantes del sistema. Eso sube el nivel de diseño aunque no uses hexagonal “pura”.

## 9. Coste real

- mas archivos
- mas abstracciones
- riesgo de sobreingenieria si el equipo no lo necesita

### Coste pedagogico

Si el equipo aun no domina React, estado, routing y fetch, introducir hexagonal demasiado pronto puede ocultar el problema real: falta de fundamentos.

## 10. Hexagonal vs feature-based screaming

La comparacion practica del curso:

- feature-based screaming te organiza por negocio y capas de forma muy pragmatica
- hexagonal formaliza mas fuerte los contratos entre dominio e infraestructura

Una combinacion razonable es usar estructura por feature y aplicar ideas hexagonales solo en features criticas.

### Esa suele ser la mejor decision real

No necesitas volver toda la app una tesis de arquitectura. Puedes aplicar puertos y adaptadores donde el coste se justifica:

- pagos
- auth
- sincronizacion offline
- reservas complejas

## 11. Cuando usarla

Usala cuando:

- hay reglas de negocio importantes
- debes soportar multiples fuentes de datos
- quieres testear casos de uso aislados

## 12. Cuando no usarla

Evitala cuando:

- la app es mostly CRUD simple
- el equipo aun no domina React/Expo y necesita simplicidad primero

## 13. Ejemplo de puerto de entrada

Un caso de uso tambien puede verse como puerto de entrada al dominio.

```ts
export interface GetPlacesPort {
  execute(): Promise<Place[]>;
}
```

## 14. Testing en hexagonal

La ventaja fuerte es que puedes probar el caso de uso con un fake repository.

```ts
class FakePlacesRepository implements PlacesRepository {
  async getAll(): Promise<Place[]> {
    return [
      {
        id: "1",
        title: "Test place",
        coordinates: { lat: 1, lng: 2 },
      },
    ];
  }
}
```

### Test del caso de uso

```ts
import { describe, expect, it } from "vitest";

describe("GetPlaces", () => {
  it("returns places from repository", async () => {
    const repository = new FakePlacesRepository();
    const useCase = new GetPlaces(repository);

    const result = await useCase.execute();

    expect(result).toHaveLength(1);
    expect(result[0]?.title).toBe("Test place");
  });
});
```

## 15. Errores comunes

- Crear interfaces para todo aunque nunca vayan a cambiar.
- Separar tanto las capas que leer el flujo se vuelve dificil.
- Aplicar hexagonal completa a features triviales.
- Dejar que el dominio dependa de tipos HTTP o de librerias de UI.
- Llamar “hexagonal” a cualquier proyecto que tenga carpetas bonitas.

## 16. Ejercicios

1. Define un puerto `SessionRepository`.
2. Escribe un caso de uso `Logout`.
3. Diseña un adapter con AsyncStorage.

## 17. Solucion guia

```ts
export interface SessionRepository {
  clear(): Promise<void>;
}

export class Logout {
  constructor(private readonly sessionRepository: SessionRepository) {}

  async execute() {
    await this.sessionRepository.clear();
  }
}
```

## 18. Caso de estudio: autenticacion

Hexagonal brilla bastante en auth porque suele haber varias preocupaciones:

- login remoto
- persistencia local del token
- expiracion de sesion
- restauracion al abrir app

Un modelo posible:

```text
ports/
  SessionRepository.ts
  AuthProvider.ts
adapters/
  secureStoreSessionRepository.ts
  httpAuthProvider.ts
domain/
  Session.ts
application/
  login.ts
  logout.ts
  restoreSession.ts
```

## 19. Preguntas de estudio

1. ¿Que parte de tu app cambiaria si mañana cambias AsyncStorage por SecureStore?
2. ¿Que feature merece un puerto explicito y cual no?
3. ¿Donde estas acoplando reglas de negocio con detalles de red o almacenamiento?

## Resumen

Hexagonal no es una religion. Es una herramienta. Funciona muy bien cuando el dominio merece independencia real frente a HTTP, storage y SDKs externos.
