# Capitulo 10: Testing en Expo y React Native

## Objetivos

- Definir una estrategia de calidad para apps Expo.
- Separar con claridad unit testing, component testing, integration testing y E2E.
- Entender qué conviene testear en cada capa de la arquitectura.
- Diseñar una base pragmática para equipos reales.

## Documentacion oficial recomendada

- React Native Testing Library: https://callstack.github.io/react-native-testing-library/
- Jest docs: https://jestjs.io/docs/getting-started
- Expo unit testing guide: https://docs.expo.dev/develop/unit-testing/
- Detox docs: https://wix.github.io/Detox/docs/introduction/getting-started/
- Maestro docs: https://maestro.mobile.dev/

## 1. Unit testing

Prueba:

- funciones puras
- mappers
- validaciones
- casos de uso

### Filosofia correcta

El objetivo del unit test no es “subir coverage” como un KPI vacio. El objetivo es proteger comportamiento valioso con feedback rapido.

Buenos objetivos de unit test:

- reglas puras
- mappers
- parseo/validacion
- decisiones de negocio

Malos objetivos:

- testear detalles triviales de implementacion
- duplicar exactamente lo que ya cubre un test superior

```ts
import { describe, expect, it } from "vitest";

describe("mapPlaceDtoToDomain", () => {
  it("maps coordinates correctly", () => {
    const result = mapPlaceDtoToDomain({
      id: "1",
      title: "Madrid",
      latitude: 40.4,
      longitude: -3.7,
    });

    expect(result.coordinates.lat).toBe(40.4);
  });
});
```

## 2. Component testing

Prueba:

- render condicional
- eventos
- formularios
- estados vacios y de error

### Lo que deberias mirar en UI

- que se renderiza
- que cambia despues de una interaccion
- que mensaje ve el usuario cuando algo falla
- que callback o mutation se dispara

No hace falta testear todos los estilos. Testea comportamiento visible.

## 3. E2E testing

Valida flujos completos:

- login
- navegacion
- crear item
- logout

Herramientas comunes:

- Detox
- Maestro

### Criterio para elegir flujos E2E

Elige aquello que, si se rompe, rompe negocio:

- login
- compra o reserva
- onboarding
- restauracion de sesion

No gastes tus pocos E2E en microinteracciones de bajo impacto.

## 4. Piramide de testing recomendada

- muchos unit tests
- algunos component tests
- pocos E2E pero bien elegidos

### Estrategia pragmatica para Expo

- domain/application: muchos tests pequeños
- components/screens: tests de escenarios principales
- app completa: pocos flujos E2E con humo real

## 5. Ejemplo de test de componente

```tsx
import { fireEvent, render, screen } from "@testing-library/react-native";

it("calls onPress", () => {
  const onPress = vi.fn();

  render(<PrimaryButton onPress={onPress} label="Open" />);
  fireEvent.press(screen.getByText("Open"));

  expect(onPress).toHaveBeenCalledTimes(1);
});
```

### Ejemplo de test de caso de uso

```ts
import { describe, expect, it } from "vitest";

describe("GetPlaces", () => {
  it("returns validated places", async () => {
    const repository = {
      getAll: async () => [
        {
          id: "1",
          title: "Madrid",
          coordinates: { lat: 40.4, lng: -3.7 },
        },
      ],
    };

    const useCase = new GetPlaces(repository);
    const result = await useCase.execute();

    expect(result).toHaveLength(1);
    expect(result[0]?.title).toBe("Madrid");
  });
});
```

## 6. Integration testing

No todo lo que no es unit test debe saltar a E2E. Entre ambos existe una zona muy útil: integración.

Aquí suelen entrar:

- hooks que combinan query + mutation
- formularios con validación
- screens con mocks de repositorio o providers
- flujos donde varias piezas colaboran sin necesidad de levantar toda la app

### Ejemplo mental

Si quieres probar:

- que un formulario valida
- que llama al caso de uso
- que al resolver se invalida una query

eso puede seguir siendo integración, no necesariamente E2E.

## 7. Qué testear por capa

### `domain`

Testea:

- reglas puras
- value objects
- elegibilidad
- invariantes

Ejemplo:

- si una reserva puede cancelarse
- si una review es válida

### `application`

Testea:

- casos de uso
- orquestación
- decisiones entre repositorios o servicios
- manejo de errores del flujo

### `infrastructure`

Testea:

- parsing
- validación de DTOs
- mappers
- adapters

### `presentation`

Testea:

- render
- eventos
- loading, error y empty states
- formularios
- accesibilidad básica

## 8. Qué no merece test por defecto

- estilos triviales
- props pasadas sin comportamiento
- wrappers vacíos
- getters insignificantes
- cobertura artificial para subir porcentaje

La pregunta útil no es “¿puedo testear esto?”, sino “¿si esto se rompe, me importa?”.

## 9. Testing de formularios

En Expo real, muchos bugs viven en formularios:

- validación incorrecta
- submit doble
- estados de loading
- mensajes de error
- transformación mala a input del caso de uso

### Ejemplo con React Hook Form

```tsx
import { fireEvent, render, screen, waitFor } from "@testing-library/react-native";

it("shows validation error when comment is empty", async () => {
  render(<ReviewForm onSubmit={vi.fn()} />);

  fireEvent.press(screen.getByText("Send review"));

  await waitFor(() => {
    expect(screen.getByText("Comment is required")).toBeTruthy();
  });
});
```

## 10. Testing de hooks

Los hooks con lógica de UI o composición de datos pueden merecer tests cuando:

- hay branching real
- coordinan varios estados
- contienen lógica difícil de ver solo desde UI

Ejemplo:

```ts
import { renderHook, act } from "@testing-library/react-native";

it("opens and closes the sheet", () => {
  const { result } = renderHook(() => useCitySelectorUi());

  act(() => {
    result.current.openSheet();
  });

  expect(result.current.isSheetOpen).toBe(true);

  act(() => {
    result.current.closeSheet();
  });

  expect(result.current.isSheetOpen).toBe(false);
});
```

## 11. E2E testing

Valida flujos completos:

- login
- navegacion
- crear item
- logout

Herramientas comunes:

- Detox
- Maestro

### Criterio para elegir flujos E2E

Elige aquello que, si se rompe, rompe negocio:

- login
- compra o reserva
- onboarding
- restauracion de sesion

No gastes tus pocos E2E en microinteracciones de bajo impacto.

## 12. Detox vs Maestro

### Detox

Conviene cuando:

- quieres integración profunda con el runtime nativo
- tu equipo tolera una configuración más técnica
- necesitas más control programático

### Maestro

Conviene cuando:

- quieres empezar rápido
- necesitas flujos legibles tipo YAML
- valoras menor fricción inicial

### Regla pragmática

Si el equipo nunca ha hecho E2E móvil, Maestro suele ser una entrada más fácil. Si el producto crece y necesitas más control, Detox puede tener más sentido.

## 13. Piramide de testing recomendada

- muchos unit tests
- algunos component tests
- algunos integration tests
- pocos E2E pero bien elegidos

### Estrategia pragmatica para Expo

- domain/application: muchos tests pequeños
- infrastructure: tests de parsing y adapters
- components/screens: tests de escenarios principales
- app completa: pocos flujos E2E con humo real

## 14. Ejemplo de test de componente

```tsx
import { fireEvent, render, screen } from "@testing-library/react-native";

it("calls onPress", () => {
  const onPress = vi.fn();

  render(<PrimaryButton onPress={onPress} label="Open" />);
  fireEvent.press(screen.getByText("Open"));

  expect(onPress).toHaveBeenCalledTimes(1);
});
```

### Ejemplo de test de caso de uso

```ts
import { describe, expect, it } from "vitest";

describe("GetPlaces", () => {
  it("returns validated places", async () => {
    const repository = {
      getAll: async () => [
        {
          id: "1",
          title: "Madrid",
          coordinates: { lat: 40.4, lng: -3.7 },
        },
      ],
    };

    const useCase = new GetPlaces(repository);
    const result = await useCase.execute();

    expect(result).toHaveLength(1);
    expect(result[0]?.title).toBe("Madrid");
  });
});
```

## 15. Ejemplo de screen con loading y error

```tsx
import { render, screen } from "@testing-library/react-native";

it("renders error state", () => {
  render(<PlacesScreenState status="error" onRetry={vi.fn()} />);

  expect(screen.getByText("Could not load places.")).toBeTruthy();
  expect(screen.getByText("Try again")).toBeTruthy();
});
```

## 16. Qué sí conviene mockear

- repositorios
- adapters remotos
- analytics
- notificaciones
- location
- storage

## 17. Qué conviene no mockear demasiado

- reglas puras
- mappers
- validación
- casos de uso simples

Si mockeas todo, acabas testeando tus mocks y no el comportamiento.

## 18. Testing y arquitectura

Una arquitectura sana facilita testear:

- `domain` se testea fácil porque es puro
- `application` se testea con doubles pequeños
- `infrastructure` se testea con fixtures de DTOs
- `presentation` se testea por comportamiento visible

Si te cuesta muchísimo testear algo, a veces el problema no es “falta de tests”. A veces el problema es acoplamiento.

## 19. Matriz mínima recomendada para una app Expo real

Para una app con auth, listados, formularios y reservas:

- unit: reglas de reserva, validaciones, mappers
- component: botones, estados de pantalla, formularios
- integration: login, create booking, retry flow
- E2E: onboarding, login, booking, logout

## 20. Errores comunes

- querer cubrir todo con E2E
- no testear dominio ni casos de uso
- duplicar la misma cobertura en tres capas
- confundir snapshot con testing real
- mockear tanto que ya no sabes qué prueba valida algo
- medir éxito solo con coverage

## 21. Ejercicios

1. Elige tres flujos E2E críticos para una app con login y reservas.
2. Escribe un test unitario para un mapper.
3. Diseña una matriz de testing por capas para una feature `bookings`.
4. Explica qué iría en unit, integración y E2E para un formulario complejo.

## 22. Soluciones guía

- Flujos E2E críticos: login, crear reserva, cancelar reserva.
- Unit test de mapper: validar transformación y datos inválidos.
- La matriz por capas debe separar reglas, flujos, adapters y render.
- Un formulario complejo suele requerir unit de validación, integration del submit y un E2E de humo.

## 23. Preguntas de estudio

1. ¿Qué comportamiento de tu app merece tests unitarios y cuál E2E?
2. ¿Qué piezas de tu arquitectura son hoy difíciles de testear y por qué?
3. ¿Estás usando mocks para aislar dependencias o para esconder diseño débil?

## 24. Rubrica de madurez

Una app Expo empieza a verse profesional cuando:

- sus reglas importantes tienen tests pequeños
- sus flujos críticos tienen una cobertura de humo real
- el equipo distingue bien unit, integración y E2E
- el testing no depende de heroísmo manual
- existe una matriz explícita de qué se protege y cómo

## Resumen

El testing en Expo no mejora por cantidad, sino por criterio. La combinación sana suele ser: reglas puras bien testeadas, componentes y formularios cubiertos por comportamiento, y pocos E2E elegidos por impacto de negocio.

Testing y release no son el final del proyecto. Son parte del diseño desde el principio. Si tu arquitectura es clara, testear y publicar se vuelve mucho mas simple.
