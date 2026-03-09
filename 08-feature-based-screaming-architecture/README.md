# Capitulo 8: Arquitectura por modules y por pantalla como mini app

## Objetivos

- Diseñar una arquitectura donde cada pantalla pueda evolucionar casi como una mini app.
- Encapsular cada llamada a la API con sus propios DTOs, mappers y flujo.
- Reducir colisiones entre developers trabajando en paralelo.
- Mantener una base compartida sin volver todo el proyecto un monolito de carpetas globales.

## 1. Idea central

La idea de este capítulo es esta:

- el root del proyecto contiene solo lo transversal real
- el negocio se organiza por `modules`
- dentro de cada modulo, cada pantalla importante puede vivir como una mini app
- cada caso remoto importante puede encapsular su propio request DTO, response DTO, mapper y handler

Esto no busca la arquitectura más académica. Busca una arquitectura que permita esto:

- un developer trabaja en `places/list`
- otro en `places/detail`
- otro en `places/create`
- casi no se pisan

Ese es el objetivo.

## 2. Estructura superior del proyecto

El nivel superior debe contener solo piezas globales de verdad:

```text
app/
assets/
components/
hooks/
styles/
lib/
services/
modules/
```

### Qué significa cada carpeta

- `app/`: Expo Router, layouts y wiring de navegación
- `assets/`: recursos globales
- `components/`: UI verdaderamente compartida
- `hooks/`: hooks transversales
- `styles/`: tokens, tema y helpers globales
- `lib/`: utilidades técnicas pequeñas
- `services/`: infraestructura base compartida, por ejemplo `BaseApi`
- `modules/`: dominio del negocio
## 3. Estructura por modulo

Cada modulo representa un dominio del negocio.

Ejemplo:

```text
modules/
  places/
    Place.ts
    assets/
    components/
    hooks/
    styles/
    screens/
```

Pero aquí viene la parte clave: las pantallas importantes pueden encapsularse aún más.

## 4. Cada pantalla como mini app

Dentro de un modulo, cada pantalla grande o flujo principal puede tener su propia carpeta.

Ejemplo:

```text
modules/
  places/
    Place.ts
    screens/
      places-list/
      place-detail/
      create-place/
```

Y cada pantalla puede tener su propia estructura:

```text
modules/
  places/
    screens/
      create-place/
        screen/
        components/
        hooks/
        styles/
        api/
```

Esto permite que cada pantalla tenga:

- su propia UI
- sus propios hooks
- sus propios estilos
- sus propias llamadas remotas

## 5. Estructura completa recomendada

Esta sería una estructura muy operativa para equipos:

```text
modules/
  places/
    Place.ts
    assets/
    components/
      PlaceCard.tsx
    hooks/
      usePlacesSharedFilters.ts
    styles/
      placeTheme.ts
    screens/
      places-list/
        screen/
          PlacesListScreen.tsx
        components/
          PlacesListHeader.tsx
          PlacesEmptyState.tsx
        hooks/
          usePlacesListQuery.ts
          usePlacesListFilters.ts
        styles/
          placesListStyles.ts
        api/
          get-places/
            request.dto.ts
            response.dto.ts
            response.mapper.ts
            getPlaces.api.ts
      place-detail/
        screen/
          PlaceDetailScreen.tsx
        components/
          PlaceHero.tsx
          PlaceMetadata.tsx
        hooks/
          usePlaceDetailQuery.ts
        styles/
          placeDetailStyles.ts
        api/
          get-place-detail/
            request.dto.ts
            response.dto.ts
            response.mapper.ts
            getPlaceDetail.api.ts
      create-place/
        screen/
          CreatePlaceScreen.tsx
        components/
          CreatePlaceForm.tsx
        hooks/
          useCreatePlace.ts
        styles/
          createPlaceStyles.ts
        api/
          create-place/
            request.dto.ts
            response.dto.ts
            request.mapper.ts
            response.mapper.ts
            createPlace.api.ts
```

## 6. Por qué esta estructura funciona bien

Porque separa el trabajo en zonas naturales.

### Developer 1

Trabaja en:

```text
modules/places/screens/places-list
```

### Developer 2

Trabaja en:

```text
modules/places/screens/place-detail
```

### Developer 3

Trabaja en:

```text
modules/places/screens/create-place
```

Cada uno tiene su mini espacio:

- componentes
- hooks
- estilos
- API de esa pantalla

Menos conflictos. Menos archivos gigantes. Menos imports cruzados innecesarios.

## 7. La entidad del dominio sigue viviendo arriba

Aunque cada pantalla sea una mini app, el modelo principal del negocio sigue viviendo en la raíz del modulo.

Ejemplo:

```text
modules/
  places/
    Place.ts
```

```ts
export interface Place {
  id: string;
  title: string;
  lat: number;
  lng: number;
}
```

Eso mantiene un centro semántico del dominio.

## 7.1. Documentar las interfaces de dominio

Sí, conviene que cada interfaz de dominio tenga documentación.

No porque TypeScript no se entienda, sino porque en proyectos grandes el problema no suele ser “qué tipo tiene esto”, sino:

- qué representa realmente
- qué significa cada campo
- qué invariantes esperamos
- qué campos vienen del negocio y cuáles son detalles técnicos

### Recomendación práctica

Cada interfaz de dominio debería tener al menos:

- una descripción corta de qué representa
- comentarios en propiedades ambiguas
- notas sobre semántica de negocio cuando haga falta

### Ejemplo simple

```ts
/**
 * Representa un lugar que el usuario puede explorar, visualizar o reservar
 * dentro del módulo `places`.
 */
export interface Place {
  /** Identificador estable del lugar dentro del sistema. */
  id: string;

  /** Título visible para usuarios finales. */
  title: string;

  /** Latitud normalizada en coordenadas WGS84. */
  lat: number;

  /** Longitud normalizada en coordenadas WGS84. */
  lng: number;
}
```

## 7.2. Esquema ligero para documentar dominio sin cargar la interfaz

Si no quieres meter demasiados comentarios dentro de la interfaz, puedes desacoplar parte de la documentación.

Eso es útil cuando:

- la interfaz es corta pero el dominio tiene contexto importante
- quieres evitar bloques enormes de comentarios inline
- quieres una documentación más ligera de mantener

### Opción A: comentario corto encima + archivo de notas del módulo

```text
modules/
  places/
    Place.ts
    Place.docs.md
```

`Place.ts`

```ts
/**
 * Entidad principal del módulo `places`.
 */
export interface Place {
  id: string;
  title: string;
  lat: number;
  lng: number;
}
```

`Place.docs.md`

```md
# Place

## Significado

Representa un lugar visible dentro del catálogo del producto.

## Campos

- `id`: identificador estable
- `title`: texto principal mostrado en UI
- `lat` y `lng`: coordenadas normalizadas

## Notas

- no usa nombres remotos como `latitude` o `longitude`
- debe llegar ya adaptado desde API
```

### Opción B: comentario corto + objeto de metadata documental

Si quieres algo aún más ligero y mantenible junto al código:

```ts
/**
 * Entidad principal del módulo `places`.
 */
export interface Place {
  id: string;
  title: string;
  lat: number;
  lng: number;
}

export const placeDoc = {
  summary: "Lugar explorable dentro del producto.",
  notes: [
    "Debe estar desacoplado del contrato remoto.",
    "Las coordenadas ya deben venir normalizadas.",
  ],
} as const;
```

No sustituye una documentación real, pero sirve bien como recordatorio corto de semántica.

### Mi recomendación

Para Expo frontend grande, usaría esto:

- comentario JSDoc corto en cada interfaz de dominio
- comentarios inline solo en campos ambiguos
- archivo `*.docs.md` solo cuando el módulo tenga reglas o semántica relevantes

Eso mantiene el código ligero sin perder contexto.

## 8. BaseApi global y APIs base por modulo

En el nivel global, sí conviene tener infraestructura compartida.

### `services/api/BaseApi.ts`

La `BaseApi` global debe ser mínima.

Su trabajo en primera instancia debería ser solo:

- exponer verbos HTTP
- centralizar `baseURL`, headers, timeout e interceptors
- nada más

Ejemplo:

```ts
import axios, { AxiosInstance } from "axios";

export abstract class BaseApi {
  protected client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      baseURL: "https://api.example.com",
      timeout: 10000,
      headers: {
        "Content-Type": "application/json",
      },
    });
  }

  protected async get<TResponse>(url: string): Promise<TResponse> {
    const response = await this.client.get<TResponse>(url);
    return response.data;
  }

  protected async post<TRequest, TResponse>(
    url: string,
    body: TRequest
  ): Promise<TResponse> {
    const response = await this.client.post<TResponse>(url, body);
    return response.data;
  }

  protected async put<TRequest, TResponse>(
    url: string,
    body: TRequest
  ): Promise<TResponse> {
    const response = await this.client.put<TResponse>(url, body);
    return response.data;
  }

  protected async delete<TResponse>(url: string): Promise<TResponse> {
    const response = await this.client.delete<TResponse>(url);
    return response.data;
  }
}
```

### `services/api/BaseRequestDto.ts`

```ts
export interface BaseRequestDto {
  requestId?: string;
  locale?: string;
  deviceId?: string;
}
```

### `services/api/BaseResponseDto.ts`

```ts
export interface BaseResponseDto<T> {
  success: boolean;
  data: T;
  message?: string;
  timestamp?: string;
}
```

### Regla explícita del contrato de request

Si el backend es consistente y todos los requests comparten metadata base, dilo también de forma explícita.

La regla sería:

- todo request DTO hereda de `BaseRequestDto`
- la metadata transversal vive ahí
- el cuerpo específico del endpoint se suma encima

Ejemplo:

```ts
export interface BaseRequestDto {
  requestId?: string;
  locale?: string;
  deviceId?: string;
}
```

Entonces un request concreto no reemplaza esa base. La extiende.

Ejemplo correcto:

```ts
export interface CreatePlaceRequestDto extends BaseRequestDto {
  title: string;
  latitude: number;
  longitude: number;
}
```

### Regla mental

- `BaseRequestDto` es la base común del request
- `RequestDto` es el cuerpo específico del endpoint
- el request mapper produce un `RequestDto` que ya incluye la base si hace falta

## 9. BaseApi del modulo

Aquí es donde tu idea encaja mejor.

Primero:

- `services/api/BaseApi.ts` solo resuelve HTTP

Luego:

- cada módulo define su propia API base en la raíz del módulo

Y además asumimos esta regla del backend:

- todas las respuestas vienen envueltas en `BaseResponseDto<T>`

Ejemplo:

```text
modules/
  places/
    Place.ts
    PlacesBaseApi.ts
```

### ¿Qué hace la API base del módulo?

Agrega solo las reglas repetidas de ese dominio.

Puede encargarse de:

- unwrap de `BaseResponseDto<T>`
- normalización de errores del módulo
- validación opcional con `zod`
- helpers repetidos del backend de ese módulo

No debería encargarse de:

- request mappers concretos
- response mappers concretos
- semántica de una pantalla específica

### Ejemplo de `PlacesBaseApi.ts`

```ts
import { BaseApi } from "@/services/api/BaseApi";
import type { BaseResponseDto } from "@/services/api/BaseResponseDto";

export abstract class PlacesBaseApi extends BaseApi {
  protected async getData<TResponseDto>(url: string): Promise<TResponseDto> {
    const response = await this.get<BaseResponseDto<TResponseDto>>(url);
    return response.data;
  }

  protected async getListData<TResponseDto>(
    url: string
  ): Promise<TResponseDto[]> {
    const response = await this.get<BaseResponseDto<TResponseDto[]>>(url);
    return response.data;
  }

  protected async postData<TRequestDto, TResponseDto>(
    url: string,
    body: TRequestDto
  ): Promise<TResponseDto> {
    const response = await this.post<TRequestDto, BaseResponseDto<TResponseDto>>(
      url,
      body
    );

    return response.data;
  }
}
```

## 9.1. Refinamiento opcional: API base de modulo con `zod` y errores

Si tu equipo quiere una frontera más segura, ese refinamiento debería vivir mejor en la API base del módulo, no en la base global.

### Ejemplo de error común

```ts
export class ApiError extends Error {
  constructor(
    message: string,
    public readonly status?: number,
    public readonly code?: string
  ) {
    super(message);
    this.name = "ApiError";
  }
}
```

### Ejemplo de `PlacesBaseApi` con `zod`

```ts
import { AxiosError } from "axios";
import { z, type ZodType } from "zod";
import { BaseApi } from "@/services/api/BaseApi";
import type { BaseResponseDto } from "@/services/api/BaseResponseDto";

export class ApiError extends Error {
  constructor(
    message: string,
    public readonly status?: number,
    public readonly code?: string
  ) {
    super(message);
    this.name = "ApiError";
  }
}

export abstract class PlacesBaseApi extends BaseApi {
  protected normalizeError(error: unknown): ApiError {
    if (error instanceof ApiError) {
      return error;
    }

    if (error instanceof AxiosError) {
      const message =
        (error.response?.data as { message?: string } | undefined)?.message ??
        error.message ??
        "Unexpected API error";

      const code =
        (error.response?.data as { code?: string } | undefined)?.code;

      return new ApiError(message, error.response?.status, code);
    }

    if (error instanceof Error) {
      return new ApiError(error.message);
    }

    return new ApiError("Unknown API error");
  }

  protected async postData<TRequestDto, TResponseDto>(params: {
    url: string;
    body: TRequestDto;
    requestSchema?: ZodType<TRequestDto>;
    responseSchema?: ZodType<BaseResponseDto<TResponseDto>>;
  }): Promise<TResponseDto> {
    try {
      const validatedRequest = params.requestSchema
        ? params.requestSchema.parse(params.body)
        : params.body;

      const raw = await this.post<TRequestDto, BaseResponseDto<TResponseDto>>(
        params.url,
        validatedRequest
      );

      const parsed = params.responseSchema
        ? params.responseSchema.parse(raw)
        : raw;

      return parsed.data;
    } catch (error) {
      throw this.normalizeError(error);
    }
  }
}
```

### Regla práctica

- `BaseApi` global: solo HTTP
- `ModuleBaseApi`: reglas repetidas del módulo, partiendo de que todo responde como `BaseResponseDto<T>`
- API concreta: request mapper, response mapper y detalles del endpoint

## 9.2. Regla explícita del contrato de respuesta

Si el backend es consistente y todo el mundo hereda de un `BaseResponseDto`, dilo explícitamente en la arquitectura.

La regla sería:

- ningún endpoint devuelve entidades de dominio
- ningún endpoint devuelve arrays “pelados” a nivel de contrato final
- todo llega como `BaseResponseDto<T>`

Ejemplo:

```ts
export interface BaseResponseDto<T> {
  success: boolean;
  data: T;
  message?: string;
  timestamp?: string;
}
```

Entonces los response DTO concretos no reemplazan esa base. Van dentro de ella.

Ejemplo correcto:

```ts
export interface CreatePlaceResponseDto {
  id: string;
  title: string;
  latitude: number;
  longitude: number;
}
```

Y la respuesta real del endpoint sería:

```ts
BaseResponseDto<CreatePlaceResponseDto>
```

Para listados:

```ts
BaseResponseDto<GetPlacesItemResponseDto[]>
```

### Regla mental

- `BaseResponseDto<T>` es el sobre
- `ResponseDto` es el contenido
- el mapper siempre trabaja sobre `T`, no sobre el sobre entero

## 10. Cada llamada API encapsula sus propios archivos

Este es el punto más importante del capítulo.

No pongas todos los DTOs del modulo en un solo directorio plano si quieres maximo aislamiento. En vez de eso, cada llamada remota puede vivir en su propia carpeta.

Ejemplo:

```text
modules/
  places/
    screens/
      create-place/
        api/
          create-place/
            request.dto.ts
            response.dto.ts
            request.mapper.ts
            response.mapper.ts
            createPlace.api.ts
```

Eso significa:

- esa llamada tiene su request DTO
- tiene su response DTO
- tiene su mapper de request
- tiene su mapper de response
- tiene su implementacion API concreta

Y no contamina otras pantallas.

## 11. Orden correcto de una mutation

Cuando una pantalla escribe datos:

```text
form values
-> request mapper
-> BaseApi
-> request dto
-> BaseResponseDto<ResponseDto>
-> response mapper
-> entity
```

Regla práctica:

- el formulario produce `values`
- el mapper adapta esos `values` a contrato remoto
- el response vuelve como DTO
- el mapper lo traduce a entidad

## 12. Orden correcto de una query

Cuando una pantalla lee datos:

```text
screen hook
-> BaseApi
-> BaseResponseDto<ResponseDto[]>
-> response mapper
-> entity[]
```

No necesitas complicarlo más si el flujo es sencillo.

## 13. Ejemplo real: create-place

### `modules/places/screens/create-place/api/create-place/request.dto.ts`

```ts
import type { BaseRequestDto } from "@/services/api/BaseRequestDto";

export interface CreatePlaceRequestDto extends BaseRequestDto {
  title: string;
  latitude: number;
  longitude: number;
}
```

### `modules/places/screens/create-place/api/create-place/response.dto.ts`

```ts
export interface CreatePlaceResponseDto {
  id: string;
  title: string;
  latitude: number;
  longitude: number;
}
```

### `modules/places/screens/create-place/api/create-place/request.mapper.ts`

```ts
export interface CreatePlaceFormValues {
  title: string;
  lat: number;
  lng: number;
}

export function mapCreatePlaceFormValuesToRequestDto(
  values: CreatePlaceFormValues
) {
  return {
    requestId: crypto.randomUUID(),
    title: values.title.trim(),
    latitude: values.lat,
    longitude: values.lng,
  };
}
```

### `modules/places/screens/create-place/api/create-place/response.mapper.ts`

```ts
import type { Place } from "../../../Place";
import type { CreatePlaceResponseDto } from "./response.dto";

export function mapCreatePlaceResponseToPlace(
  dto: CreatePlaceResponseDto
): Place {
  return {
    id: dto.id,
    title: dto.title,
    lat: dto.latitude,
    lng: dto.longitude,
  };
}
```

### `modules/places/screens/create-place/api/create-place/createPlace.api.ts`

```ts
import { BaseApi } from "@/services/api/BaseApi";
import { mapCreatePlaceFormValuesToRequestDto } from "./request.mapper";
import { mapCreatePlaceResponseToPlace } from "./response.mapper";
import type { CreatePlaceFormValues } from "./request.mapper";

export class CreatePlaceApi extends BaseApi {
  execute(input: CreatePlaceFormValues) {
    return this.postMapped(
      "/places",
      input,
      mapCreatePlaceFormValuesToRequestDto,
      mapCreatePlaceResponseToPlace
    );
  }
}
```

### `modules/places/screens/create-place/hooks/useCreatePlace.ts`

```ts
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { CreatePlaceApi } from "../api/create-place/createPlace.api";
import type { CreatePlaceFormValues } from "../api/create-place/request.mapper";

const api = new CreatePlaceApi();

export function useCreatePlace() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (values: CreatePlaceFormValues) => api.execute(values),
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: ["places-list"] });
    },
  });
}
```

## 14. Ejemplo real: get-places

### `modules/places/screens/places-list/api/get-places/response.dto.ts`

```ts
export interface GetPlacesItemResponseDto {
  id: string;
  title: string;
  latitude: number;
  longitude: number;
}
```

### `modules/places/screens/places-list/api/get-places/response.mapper.ts`

```ts
import type { Place } from "../../../Place";
import type { GetPlacesItemResponseDto } from "./response.dto";

export function mapGetPlacesItemToPlace(
  dto: GetPlacesItemResponseDto
): Place {
  return {
    id: dto.id,
    title: dto.title,
    lat: dto.latitude,
    lng: dto.longitude,
  };
}
```

### `modules/places/screens/places-list/api/get-places/getPlaces.api.ts`

```ts
import { BaseApi } from "@/services/api/BaseApi";
import type { GetPlacesItemResponseDto } from "./response.dto";
import { mapGetPlacesItemToPlace } from "./response.mapper";

export class GetPlacesApi extends BaseApi {
  execute() {
    return this.getListMapped<GetPlacesItemResponseDto, Place>(
      "/places",
      mapGetPlacesItemToPlace
    );
  }
}
```

### `modules/places/screens/places-list/hooks/usePlacesListQuery.ts`

```ts
import { useQuery } from "@tanstack/react-query";
import { GetPlacesApi } from "../api/get-places/getPlaces.api";

const api = new GetPlacesApi();

export function usePlacesListQuery() {
  return useQuery({
    queryKey: ["places-list"],
    queryFn: () => api.execute(),
  });
}
```

## 15. Flujo resumido con BaseApi manejando mappers

### Query

```text
UI / Screen
-> hook de pantalla
-> api.execute()
-> BaseApi.getListMapped()
-> BaseResponseDto<ResponseDto[]>
-> response mapper
-> Entity[]
-> UI
```

### Mutation

```text
Form values
-> api.execute(values)
-> BaseApi.postMapped()
-> request mapper
-> RequestDto
-> BaseResponseDto<ResponseDto>
-> response mapper
-> Entity
-> UI
```

### Regla practica

Si el patrón de:

- mapear request
- llamar HTTP
- extraer `data`
- mapear response

se repite casi siempre, centralizarlo en `BaseApi` es una decisión razonable.

Si una llamada tiene lógica rara o muy específica, puedes romper esa regla y resolverla manualmente.

## 16. Cuándo subir algo al modulo y cuándo dejarlo en la pantalla

### Súbelo al nivel de `module`

Cuando:

- varias pantallas usan la misma entidad
- varias pantallas comparten componentes
- varios flujos usan estilos del mismo dominio
- el asset representa al dominio completo

### Déjalo en la pantalla

Cuando:

- el hook solo sirve para esa pantalla
- el endpoint solo se usa en esa pantalla
- el mapper solo le importa a esa llamada
- el componente no tiene sentido fuera de ese flujo

## 17. Qué gana el equipo con esto

- menos conflictos de merge
- menos archivos multiuso gigantes
- ownership más claro
- reviews más simples
- cada pantalla se puede leer de punta a punta en su propia carpeta

## 18. Riesgos de este modelo

También tiene riesgos. No es magia.

- puedes duplicar demasiado si no revisas
- puedes terminar con varios componentes parecidos
- si todo queda enterrado por pantalla, cuesta descubrir lo compartido

La solución no es volver todo global. La solución es promover a `module/` o `root/` solo lo que de verdad demuestra reutilización.

## 19. Regla de promoción

Empieza abajo y sube solo cuando haya señal clara.

Orden recomendado:

```text
screen local
-> module shared
-> global shared
```

Eso suele ser más sano que empezar global desde el primer día.

## 20. Resumen

Si quieres que cada pantalla sea una mini app, la arquitectura puede verse así:

- `root` para lo global real
- `modules/` por dominio
- dentro de cada modulo, carpetas por pantalla importante
- dentro de cada pantalla, `components`, `hooks`, `styles` y `api`
- cada llamada API con sus propios DTOs y mappers
- la entidad principal del negocio en la raíz del modulo

Es una arquitectura muy útil para equipos grandes de frontend porque reduce pisadas entre developers y deja el contexto más cerca de donde se usa.

## 21. Diagrama resumen

```text
ROOT
├── app/                -> routing, layouts, navigation wiring
├── assets/             -> assets globales
├── components/         -> componentes globales reales
├── hooks/              -> hooks globales reales
├── styles/             -> theme, tokens, estilos globales
├── lib/                -> utils tecnicas pequeñas
├── services/
│   └── api/
│       ├── BaseApi.ts
│       ├── BaseRequestDto.ts
│       └── BaseResponseDto.ts
└── modules/
    └── places/
        ├── Place.ts    -> entidad principal del dominio
        ├── assets/
        ├── components/ -> componentes compartidos del modulo
        ├── hooks/      -> hooks compartidos del modulo
        ├── styles/     -> estilos compartidos del modulo
        └── screens/
            ├── places-list/
            │   ├── screen/
            │   │   └── PlacesListScreen.tsx
            │   ├── components/
            │   ├── hooks/
            │   │   └── usePlacesListQuery.ts
            │   ├── styles/
            │   └── api/
            │       └── get-places/
            │           ├── response.dto.ts
            │           ├── response.mapper.ts
            │           └── getPlaces.api.ts
            ├── place-detail/
            │   ├── screen/
            │   ├── components/
            │   ├── hooks/
            │   ├── styles/
            │   └── api/
            │       └── get-place-detail/
            │           ├── request.dto.ts
            │           ├── response.dto.ts
            │           ├── response.mapper.ts
            │           └── getPlaceDetail.api.ts
            └── create-place/
                ├── screen/
                │   └── CreatePlaceScreen.tsx
                ├── components/
                │   └── CreatePlaceForm.tsx
                ├── hooks/
                │   └── useCreatePlace.ts
                ├── styles/
                └── api/
                    └── create-place/
                        ├── request.dto.ts
                        ├── response.dto.ts
                        ├── request.mapper.ts
                        ├── response.mapper.ts
                        └── createPlace.api.ts
```

### Lectura rapida del diagrama

```text
Global
-> solo lo transversal real

Module
-> dominio del negocio

Screen
-> mini app autonoma

Api call
-> request dto + response dto + mappers + api propia
```

### Flujo de datos para lectura

```text
UI / Screen
-> Hook de pantalla
-> API call encapsulada
-> BaseApi
-> BaseResponseDto<ResponseDto>
-> Response mapper
-> Entity
-> UI
```

### Flujo de datos para mutation

```text
Form values
-> API call encapsulada
-> BaseApi
-> Request mapper
-> RequestDto
-> BaseResponseDto<ResponseDto>
-> Response mapper
-> Entity
```

## 22. Integración con TanStack Query

Esta arquitectura encaja muy bien con TanStack Query si mantienes una regla simple:

- TanStack Query vive cerca de la pantalla o del módulo
- las APIs concretas siguen encapsuladas
- la query no conoce DTOs
- la query trabaja con entidades ya adaptadas

## 22.1. Dónde viven los hooks de TanStack Query

En este modelo, lo normal es que vivan dentro de la pantalla o dentro del módulo.

### Opción A: hook por pantalla

Cuando la query solo le importa a una pantalla:

```text
modules/
  places/
    screens/
      places-list/
        hooks/
          usePlacesListQuery.ts
```

### Opción B: hook compartido del módulo

Cuando varias pantallas usan la misma consulta:

```text
modules/
  places/
    hooks/
      usePlacesQuery.ts
```

### Regla práctica

- si la query es local a una pantalla, déjala en esa pantalla
- si varias pantallas la reutilizan, súbela al módulo
- no la subas a `root/hooks` si sigue siendo del dominio `places`

## 22.2. Qué hace realmente el hook

El hook de TanStack Query no debería:

- mapear DTOs manualmente si la API del módulo ya devuelve entidades
- conocer detalles de `BaseResponseDto`
- conocer nombres remotos como `latitude`

El hook debería:

- llamar a la API concreta
- exponer loading, error y data
- invalidar queries relacionadas cuando haga falta

## 22.3. Ejemplo de query

```ts
import { useQuery } from "@tanstack/react-query";
import { GetPlacesApi } from "../api/get-places/getPlaces.api";

const api = new GetPlacesApi();

export function usePlacesListQuery() {
  return useQuery({
    queryKey: ["places", "list"],
    queryFn: () => api.execute(),
  });
}
```

En este ejemplo:

- `api.execute()` ya devuelve `Place[]`
- el hook no sabe nada de DTOs
- el hook solo resuelve integración con TanStack Query

## 22.4. Ejemplo de mutation

```ts
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { CreatePlaceApi } from "../api/create-place/createPlace.api";
import type { CreatePlaceFormValues } from "../api/create-place/request.mapper";

const api = new CreatePlaceApi();

export function useCreatePlace() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (values: CreatePlaceFormValues) => api.execute(values),
    onSuccess: async (createdPlace) => {
      await queryClient.invalidateQueries({ queryKey: ["places", "list"] });

      queryClient.setQueryData<unknown>(
        ["places", "detail", createdPlace.id],
        createdPlace
      );
    },
  });
}
```

La idea es:

- la mutation recibe datos del formulario
- la API concreta hace mapper de request, llamada remota y mapper de response
- TanStack Query solo se ocupa de cache e invalidation

## 22.5. Convención sugerida para `queryKey`

Usa claves estables y predecibles.

Ejemplos:

```ts
["places", "list"]
["places", "detail", placeId]
["places", "search", searchText]
["bookings", "list"]
["bookings", "detail", bookingId]
```

Regla:

- empieza por el dominio o módulo
- luego tipo de recurso
- luego parámetros relevantes

Eso hace más clara la invalidación.

## 22.6. Dónde hacer `invalidateQueries`

Normalmente en el hook de mutation.

Porque ese hook es el punto donde:

- se ejecuta la acción
- se conoce qué query queda obsoleta

Ejemplo:

```ts
await queryClient.invalidateQueries({ queryKey: ["places", "list"] });
await queryClient.invalidateQueries({ queryKey: ["places", "detail", placeId] });
```

## 22.7. Query vs API: separación correcta

Piensa así:

- `api/*.api.ts`: sabe llamar al backend
- `request.mapper.ts`: sabe traducir a request DTO
- `response.mapper.ts`: sabe traducir a entity
- `useQuery` / `useMutation`: sabe hablar con el cache

Si mezclas todo eso en el hook, el hook deja de ser legible.

## 22.8. Qué gana esta integración

- hooks más limpios
- APIs encapsuladas por pantalla
- DTOs escondidos
- cache consistente
- invalidación clara

## 22.9. Regla final para TanStack Query

En esta arquitectura, TanStack Query no reemplaza la organización del módulo. Solo la conecta con cache, loading y refetch.

La secuencia mental correcta sería:

```text
Screen
-> useQuery / useMutation
-> API concreta del módulo o de la pantalla
-> ModuleBaseApi
-> BaseApi
-> backend
```

## 23. Integración con Zustand

En esta arquitectura, Zustand no compite con TanStack Query. Resuelve otra cosa.

Regla principal:

- TanStack Query = estado servidor
- Zustand = estado cliente compartido
- `useState` = estado efímero local

## 23.1. Dónde vive el store

Si el estado pertenece al dominio `places`, el store debe vivir dentro del módulo.

Ejemplo:

```text
modules/
  places/
    store/
      usePlacesFiltersStore.ts
```

No lo subas a `root/` si solo le sirve a `places`.

## 23.2. Ejemplo de store con Zustand

```ts
import { create } from "zustand";

type PlacesFiltersState = {
  search: string;
  onlyFavorites: boolean;
  radiusKm: number;
  setSearch: (value: string) => void;
  setOnlyFavorites: (value: boolean) => void;
  setRadiusKm: (value: number) => void;
  reset: () => void;
};

const initialState = {
  search: "",
  onlyFavorites: false,
  radiusKm: 10,
};

export const usePlacesFiltersStore = create<PlacesFiltersState>((set) => ({
  ...initialState,

  setSearch: (value) => set({ search: value }),
  setOnlyFavorites: (value) => set({ onlyFavorites: value }),
  setRadiusKm: (value) => set({ radiusKm: value }),

  reset: () => set(initialState),
}));
```

## 23.3. Uso en una pantalla

```tsx
import { Switch, Text, TextInput, View } from "react-native";
import { usePlacesFiltersStore } from "../../store/usePlacesFiltersStore";

export function PlacesFiltersPanel() {
  const search = usePlacesFiltersStore((state) => state.search);
  const onlyFavorites = usePlacesFiltersStore((state) => state.onlyFavorites);
  const radiusKm = usePlacesFiltersStore((state) => state.radiusKm);

  const setSearch = usePlacesFiltersStore((state) => state.setSearch);
  const setOnlyFavorites = usePlacesFiltersStore((state) => state.setOnlyFavorites);

  return (
    <View style={{ gap: 12 }}>
      <TextInput
        value={search}
        onChangeText={setSearch}
        placeholder="Search places"
        style={{
          borderWidth: 1,
          borderColor: "#cbd5e1",
          borderRadius: 12,
          padding: 12,
          backgroundColor: "#fff",
        }}
      />

      <View style={{ flexDirection: "row", justifyContent: "space-between" }}>
        <Text>Only favorites</Text>
        <Switch value={onlyFavorites} onValueChange={setOnlyFavorites} />
      </View>

      <Text>Radius: {radiusKm} km</Text>
    </View>
  );
}
```

## 23.4. Integración con TanStack Query

Aquí está la integración sana:

- Zustand guarda filtros compartidos
- TanStack Query usa esos filtros para construir la `queryKey`
- la API sigue trayendo entidades

```ts
import { useQuery } from "@tanstack/react-query";
import { GetPlacesApi } from "../screens/places-list/api/get-places/getPlaces.api";
import { usePlacesFiltersStore } from "../store/usePlacesFiltersStore";

const api = new GetPlacesApi();

export function usePlacesListQuery() {
  const search = usePlacesFiltersStore((state) => state.search);
  const onlyFavorites = usePlacesFiltersStore((state) => state.onlyFavorites);
  const radiusKm = usePlacesFiltersStore((state) => state.radiusKm);

  return useQuery({
    queryKey: ["places", "list", { search, onlyFavorites, radiusKm }],
    queryFn: () => api.execute(),
  });
}
```

## 23.5. Cuándo sí usar Zustand

- filtros compartidos entre varias pantallas del módulo
- preferencias locales
- wizard multi-step
- estado cliente compartido no remoto
- UI cross-screen

## 23.6. Cuándo no usar Zustand

No lo uses para:

- guardar respuestas remotas que ya maneja TanStack Query
- reemplazar formularios complejos porque sí
- copiar `query.data` a un store sin una razón clara

## 23.7. Regla final para Zustand

Piensa así:

```text
Zustand
-> estado cliente compartido

TanStack Query
-> estado servidor

useState / useReducer
-> estado efimero local
```

Si mantienes esa separación, la arquitectura se vuelve mucho más predecible.

## 24. Diagrama de flujo rápido

### Query flow

```text
[Screen / UI]
      |
      v
[useQuery hook]
      |
      v
[API concreta del screen o del modulo]
      |
      v
[ModuleBaseApi]
      |
      v
[BaseApi global]
      |
      v
[HTTP request]
      |
      v
[Backend]
      |
      v
[BaseResponseDto<ResponseDto[]>]
      |
      v
[ModuleBaseApi hace unwrap de .data]
      |
      v
[API concreta aplica response mapper]
      |
      v
[Entity[]]
      |
      v
[useQuery cachea]
      |
      v
[Screen / UI renderiza]
```

### Mutation flow

```text
[Form / UI values]
      |
      v
[useMutation hook]
      |
      v
[API concreta del screen o del modulo]
      |
      v
[request mapper]
      |
      v
[RequestDto extends BaseRequestDto]
      |
      v
[ModuleBaseApi]
      |
      v
[BaseApi global]
      |
      v
[HTTP request]
      |
      v
[Backend]
      |
      v
[BaseResponseDto<ResponseDto>]
      |
      v
[ModuleBaseApi hace unwrap de .data]
      |
      v
[API concreta aplica response mapper]
      |
      v
[Entity]
      |
      v
[useMutation invalida / actualiza cache]
      |
      v
[Screen / UI renderiza]
```

### Arquitectura en capas

```text
ROOT
├── BaseApi global
│   -> solo verbos HTTP
│
├── ModuleBaseApi
│   -> reglas repetidas del modulo
│   -> unwrap de BaseResponseDto
│   -> errores / zod opcional
│
├── API concreta
│   -> request mapper
│   -> response mapper
│   -> detalle del endpoint
│
├── Hook
│   -> TanStack Query
│   -> loading / error / cache / invalidation
│
└── UI
    -> render
    -> interaccion
```

### Regla memorizable

```text
BaseApi
-> transporta

ModuleBaseApi
-> estandariza

API concreta
-> adapta

Hook
-> cachea y coordina

UI
-> pinta
```
