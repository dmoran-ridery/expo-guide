# Capitulo 5: React Native fundamentos

## Objetivos

- Aprender los componentes base de React Native.
- Entender estilos, flexbox y layout sin DOM.
- Saber como estructurar componentes moviles legibles.

## Documentación oficial recomendada

- React Native docs: https://reactnative.dev/docs/getting-started
- Core Components and APIs: https://reactnative.dev/docs/components-and-apis
- Flexbox: https://reactnative.dev/docs/flexbox
- StyleSheet: https://reactnative.dev/docs/stylesheet
- FlatList: https://reactnative.dev/docs/flatlist
- Pressable: https://reactnative.dev/docs/pressable
- Safe Area Context: https://docs.expo.dev/develop/user-interface/safe-areas/

## Mapa del capítulo

Este capítulo ya concentra la base técnica. Para estudiarlo con más profundidad, continúa con:

- [01-primitives-y-layout.md](./01-primitives-y-layout.md)
- [02-estilos-listas-y-rendimiento.md](./02-estilos-listas-y-rendimiento.md)
- [03-patrones-de-pantalla.md](./03-patrones-de-pantalla.md)
- [../16-estilos-manuales-en-expo/README.md](../16-estilos-manuales-en-expo/README.md)

## 1. Componentes base

Los más usados:

- `View`
- `Text`
- `Pressable`
- `Image`
- `ScrollView`
- `FlatList`
- `TextInput`
- `ActivityIndicator`
- `SafeAreaView` o contenedores equivalentes via `react-native-safe-area-context`

### Cómo pensar estos primitives

En web vienes de etiquetas HTML con semantica conocida. En React Native cambias de mentalidad:

- `View` es tu bloque base de layout
- `Text` encapsula texto renderizable
- `Pressable` modela interacción táctil
- `FlatList` no es solo una lista, es una estrategia de rendimiento

También conviene pensar en otra primitive implícita muy importante:

- safe area como borde real de la experiencia móvil

Eso significa que no debes preguntar “cual es el equivalente exacto a `div`”, sino “que primitive resuelve esta responsabilidad en mobile”.

## 2. Un componente minimo

```tsx
import { Text, View } from "react-native";

export function WelcomeCard() {
  return (
    <View>
      <Text>Welcome to React Native</Text>
    </View>
  );
}
```

### Versión un poco más realista

```tsx
import { StyleSheet, Text, View } from "react-native";

export function WelcomeCard() {
  return (
    <View style={styles.container}>
      <Text style={styles.eyebrow}>Welcome</Text>
      <Text style={styles.title}>Explore the city</Text>
      <Text style={styles.description}>
        Find places, save favorites and navigate your trip.
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 20,
    borderRadius: 16,
    backgroundColor: "#fff",
  },
  eyebrow: {
    fontSize: 12,
    textTransform: "uppercase",
    color: "#0f766e",
  },
  title: {
    marginTop: 8,
    fontSize: 24,
    fontWeight: "700",
    color: "#0f172a",
  },
  description: {
    marginTop: 8,
    fontSize: 15,
    lineHeight: 22,
    color: "#475569",
  },
});
```

## 3. Estilos

```tsx
import { StyleSheet, Text, View } from "react-native";

export function StyledCard() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Expo Guide</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 16,
    backgroundColor: "#ffffff",
    borderRadius: 12,
  },
  title: {
    fontSize: 18,
    fontWeight: "600",
  },
});
```

### Qué cambia respecto a CSS

- no hay cascada real como en CSS tradicional
- no hay selectores complejos
- muchas propiedades tienen nombres camelCase
- el layout depende de flexbox casi siempre
- algunas propiedades web no existen y otras cambian de comportamiento

### Un ejemplo más serio de estilos

```tsx
import { Image, StyleSheet, Text, View } from "react-native";

export function DestinationHero() {
  return (
    <View style={styles.card}>
      <Image
        source={{ uri: "https://images.example.com/madrid.jpg" }}
        style={styles.image}
      />
      <View style={styles.content}>
        <Text style={styles.category}>Featured destination</Text>
        <Text style={styles.title}>Madrid</Text>
        <Text style={styles.description}>
          Walkable neighborhoods, museums, food markets and late nights.
        </Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    overflow: "hidden",
    borderRadius: 20,
    backgroundColor: "#fff",
    shadowColor: "#000",
    shadowOpacity: 0.08,
    shadowRadius: 12,
    shadowOffset: { width: 0, height: 6 },
    elevation: 4,
  },
  image: {
    width: "100%",
    height: 180,
  },
  content: {
    padding: 16,
  },
  category: {
    fontSize: 12,
    textTransform: "uppercase",
    color: "#0f766e",
  },
  title: {
    marginTop: 6,
    fontSize: 22,
    fontWeight: "700",
    color: "#111827",
  },
  description: {
    marginTop: 8,
    fontSize: 15,
    lineHeight: 22,
    color: "#4b5563",
  },
});
```

### Reglas prácticas de estilo

- define spacing consistente
- evita valores magicos en cada componente
- no mezcles demasiadas responsabilidades visuales en una sola hoja de estilos
- crea primitives compartidas cuando veas repeticion real
- si usas NativeWind, manten el mismo criterio de diseño

Matiz de precisión:

- `StyleSheet.create` no es obligatorio, pero sí ayuda a centralizar y normalizar estilos
- `gap` hoy es útil en React Native moderno, pero si trabajas con bases más antiguas conviene conocer fallbacks con margin

## 4. Flexbox

React Native usa flexbox por defecto con `flexDirection: "column"`.

```tsx
const styles = StyleSheet.create({
  row: {
    flexDirection: "row",
    alignItems: "center",
    justifyContent: "space-between",
    gap: 12,
  },
});
```

### Ejemplo completo de layout

```tsx
import { StyleSheet, Text, View } from "react-native";

export function StatsRow() {
  return (
    <View style={styles.container}>
      <View style={styles.card}>
        <Text style={styles.label}>Places</Text>
        <Text style={styles.value}>48</Text>
      </View>
      <View style={styles.card}>
        <Text style={styles.label}>Favorites</Text>
        <Text style={styles.value}>12</Text>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flexDirection: "row",
    gap: 12,
  },
  card: {
    flex: 1,
    padding: 16,
    borderRadius: 16,
    backgroundColor: "#f8fafc",
  },
  label: {
    color: "#64748b",
  },
  value: {
    marginTop: 8,
    fontSize: 24,
    fontWeight: "700",
  },
});
```

`flex: 1` aqui hace que las dos cards compartan el ancho disponible.

## 5. Listas

`FlatList` es la opcion correcta para listas medianas o grandes.

```tsx
import { FlatList, Text } from "react-native";

type City = {
  id: string;
  name: string;
};

export function CityList({ items }: { items: City[] }) {
  return (
    <FlatList
      data={items}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => <Text>{item.name}</Text>}
    />
  );
}
```

### Una lista más cercana a producción

```tsx
import { FlatList, Image, Pressable, StyleSheet, Text, View } from "react-native";

type Place = {
  id: string;
  title: string;
  subtitle: string;
  imageUrl: string;
};

export function PlacesList({
  items,
  onSelect,
}: {
  items: Place[];
  onSelect: (id: string) => void;
}) {
  return (
    <FlatList
      contentContainerStyle={styles.listContent}
      data={items}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Pressable style={styles.row} onPress={() => onSelect(item.id)}>
          <Image source={{ uri: item.imageUrl }} style={styles.thumbnail} />
          <View style={styles.texts}>
            <Text style={styles.title}>{item.title}</Text>
            <Text style={styles.subtitle}>{item.subtitle}</Text>
          </View>
        </Pressable>
      )}
      ItemSeparatorComponent={() => <View style={styles.separator} />}
      ListEmptyComponent={<Text>No places found.</Text>}
    />
  );
}

const styles = StyleSheet.create({
  listContent: {
    padding: 16,
  },
  row: {
    flexDirection: "row",
    alignItems: "center",
  },
  thumbnail: {
    width: 72,
    height: 72,
    borderRadius: 16,
  },
  texts: {
    flex: 1,
    marginLeft: 12,
  },
  title: {
    fontSize: 16,
    fontWeight: "600",
  },
  subtitle: {
    marginTop: 4,
    color: "#64748b",
  },
  separator: {
    height: 12,
  },
});
```

### `ScrollView` vs `FlatList`

- `ScrollView` renderiza todo de golpe
- `FlatList` virtualiza y escala mejor
- si la lista puede crecer, empieza pensando en `FlatList`

## 6. Pressable

```tsx
import { Pressable, Text } from "react-native";

export function PrimaryButton() {
  return (
    <Pressable onPress={() => console.log("pressed")}>
      <Text>Open</Text>
    </Pressable>
  );
}
```

### Boton con estados tactiles

```tsx
import { Pressable, StyleSheet, Text } from "react-native";

export function PrimaryButton({
  label,
  disabled,
  onPress,
}: {
  label: string;
  disabled?: boolean;
  onPress: () => void;
}) {
  return (
    <Pressable
      disabled={disabled}
      onPress={onPress}
      style={({ pressed }) => [
        styles.button,
        pressed && styles.buttonPressed,
        disabled && styles.buttonDisabled,
      ]}
    >
      <Text style={styles.label}>{label}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  button: {
    borderRadius: 14,
    paddingVertical: 14,
    paddingHorizontal: 18,
    backgroundColor: "#111827",
  },
  buttonPressed: {
    opacity: 0.85,
    transform: [{ scale: 0.98 }],
  },
  buttonDisabled: {
    backgroundColor: "#94a3b8",
  },
  label: {
    textAlign: "center",
    color: "#fff",
    fontWeight: "600",
  },
});
```

## 7. Estructura de componente

Una estructura sana:

1. imports
2. tipos
3. componente
4. helpers pequenos
5. estilos

```tsx
import { Pressable, StyleSheet, Text, View } from "react-native";

type PlaceListItemProps = {
  title: string;
  subtitle: string;
  onPress: () => void;
};

export function PlaceListItem({ title, subtitle, onPress }: PlaceListItemProps) {
  return (
    <Pressable onPress={onPress} style={styles.container}>
      <View>
        <Text style={styles.title}>{title}</Text>
        <Text style={styles.subtitle}>{subtitle}</Text>
      </View>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  container: {
    padding: 16,
    borderBottomWidth: 1,
    borderBottomColor: "#ececec",
  },
  title: {
    fontSize: 16,
    fontWeight: "600",
  },
  subtitle: {
    marginTop: 4,
    color: "#666",
  },
});
```

### Estructura todavía más mantenible

Cuando el componente crece, separa:

- presentacion visual
- hooks de datos o interaccion
- tipos
- estilos o clases

No metas fetch, navegación compleja, analytics y UI en el mismo archivo solo porque “todavía funciona”.

## 8. Inputs y formularios en React Native

```tsx
import { StyleSheet, TextInput, View } from "react-native";

export function SearchInput() {
  return (
    <View style={styles.wrapper}>
      <TextInput
        placeholder="Search places"
        placeholderTextColor="#94a3b8"
        style={styles.input}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  wrapper: {
    borderRadius: 14,
    backgroundColor: "#f1f5f9",
  },
  input: {
    paddingHorizontal: 16,
    paddingVertical: 14,
    color: "#0f172a",
  },
});
```

En mobile importan mucho:

- teclado correcto
- area tactil suficiente
- estados de error visibles
- foco y scroll cuando el teclado aparece

## 8.3 Formulario con varios tipos de input

En web estás acostumbrado a tener:

- `input`
- `checkbox`
- `radio`
- `select`
- `textarea`

En Expo / React Native la traducción no siempre es literal. Muchas veces cambian tanto la primitive como el patrón de UI.

```tsx
import { useState } from "react";
import {
  Pressable,
  ScrollView,
  StyleSheet,
  Switch,
  Text,
  TextInput,
  View,
} from "react-native";

type Role = "traveler" | "host";
type Country = "es" | "fr" | "it";

export function ProfileFormExample() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [bio, setBio] = useState("");
  const [newsletter, setNewsletter] = useState(false);
  const [role, setRole] = useState<Role>("traveler");
  const [country, setCountry] = useState<Country>("es");

  function handleSubmit() {
    console.log({
      name,
      email,
      bio,
      newsletter,
      role,
      country,
    });
  }

  return (
    <ScrollView contentContainerStyle={styles.form}>
      <View style={styles.field}>
        <Text style={styles.label}>Name</Text>
        <TextInput
          value={name}
          onChangeText={setName}
          placeholder="Your name"
          style={styles.input}
        />
      </View>

      <View style={styles.field}>
        <Text style={styles.label}>Email</Text>
        <TextInput
          value={email}
          onChangeText={setEmail}
          placeholder="you@example.com"
          keyboardType="email-address"
          autoCapitalize="none"
          style={styles.input}
        />
      </View>

      <View style={styles.field}>
        <Text style={styles.label}>Bio</Text>
        <TextInput
          value={bio}
          onChangeText={setBio}
          placeholder="Tell us about yourself"
          multiline
          numberOfLines={4}
          style={[styles.input, styles.textarea]}
        />
      </View>

      <View style={[styles.field, styles.inlineField]}>
        <Text style={styles.label}>Newsletter</Text>
        <Switch value={newsletter} onValueChange={setNewsletter} />
      </View>

      <View style={styles.field}>
        <Text style={styles.label}>Role</Text>
        <View style={styles.row}>
          <Pressable
            onPress={() => setRole("traveler")}
            style={[styles.choice, role === "traveler" && styles.choiceActive]}
          >
            <Text style={styles.choiceLabel}>Traveler</Text>
          </Pressable>

          <Pressable
            onPress={() => setRole("host")}
            style={[styles.choice, role === "host" && styles.choiceActive]}
          >
            <Text style={styles.choiceLabel}>Host</Text>
          </Pressable>
        </View>
      </View>

      <View style={styles.field}>
        <Text style={styles.label}>Country</Text>
        <View style={styles.column}>
          {([
            { label: "Spain", value: "es" },
            { label: "France", value: "fr" },
            { label: "Italy", value: "it" },
          ] as const).map((option) => (
            <Pressable
              key={option.value}
              onPress={() => setCountry(option.value)}
              style={[
                styles.selectOption,
                country === option.value && styles.selectOptionActive,
              ]}
            >
              <Text>{option.label}</Text>
            </Pressable>
          ))}
        </View>
      </View>

      <Pressable onPress={handleSubmit} style={styles.submitButton}>
        <Text style={styles.submitLabel}>Save profile</Text>
      </Pressable>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  form: {
    padding: 16,
    gap: 16,
  },
  field: {
    gap: 8,
  },
  inlineField: {
    flexDirection: "row",
    alignItems: "center",
    justifyContent: "space-between",
  },
  label: {
    fontSize: 14,
    fontWeight: "600",
    color: "#0f172a",
  },
  input: {
    borderWidth: 1,
    borderColor: "#cbd5e1",
    borderRadius: 12,
    paddingHorizontal: 12,
    paddingVertical: 12,
    backgroundColor: "#ffffff",
  },
  textarea: {
    minHeight: 110,
    textAlignVertical: "top",
  },
  row: {
    flexDirection: "row",
    gap: 12,
  },
  column: {
    gap: 10,
  },
  choice: {
    flex: 1,
    paddingVertical: 12,
    borderRadius: 12,
    backgroundColor: "#e2e8f0",
  },
  choiceActive: {
    backgroundColor: "#0f766e",
  },
  choiceLabel: {
    textAlign: "center",
    color: "#0f172a",
    fontWeight: "600",
  },
  selectOption: {
    padding: 12,
    borderRadius: 12,
    borderWidth: 1,
    borderColor: "#cbd5e1",
    backgroundColor: "#ffffff",
  },
  selectOptionActive: {
    borderColor: "#0f766e",
    backgroundColor: "#ccfbf1",
  },
  submitButton: {
    paddingVertical: 14,
    borderRadius: 14,
    backgroundColor: "#111827",
  },
  submitLabel: {
    textAlign: "center",
    color: "#ffffff",
    fontWeight: "700",
  },
});
```

### Qué representa cada input aquí

- `TextInput` simple -> input de texto
- `TextInput` con `keyboardType` -> input email
- `TextInput multiline` -> textarea
- `Switch` -> checkbox mental en mobile
- grupo de `Pressable` -> radio group o segmented control
- lista de opciones seleccionables -> select/picker simplificado

### Regla importante

En React Native casi nunca buscas la traducción literal del control web. Buscas el patrón de interacción móvil equivalente.

## 8.4 Tabla rápida: inputs web vs Expo

| Web mental model | React Native / Expo | Nota |
|---|---|---|
| `input type="text"` | `TextInput` | Equivalente directo |
| `input type="email"` | `TextInput` + `keyboardType="email-address"` | Cambia el teclado |
| `textarea` | `TextInput multiline` | El control es el mismo, cambia la configuración |
| `checkbox` | `Switch` o componente de librería | En mobile suele verse distinto |
| `radio` | grupo de `Pressable`, segmented control o librería | Suele cambiar más el patrón visual |
| `select` | picker, modal, bottom sheet o lista seleccionable | No suele existir una traducción exacta universal |
| `submit` | `Pressable` o botón de librería | No existe `<form>` nativo |

## 8.1 Safe areas y ergonomia

En mobile no dibujas sobre una pantalla abstracta perfecta. Tienes:

- notch
- barras del sistema
- gestos del sistema
- diferentes densidades y tamaños

Por eso muchas pantallas reales terminan envueltas en contenedores que respetan safe areas.

Ejemplo mínimo:

```tsx
import { SafeAreaView } from "react-native-safe-area-context";
import { Text } from "react-native";

export function HomeScreen() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <Text>Safe content</Text>
    </SafeAreaView>
  );
}
```

## 8.2 Scroll, teclado y composición de pantalla

Una pantalla de formulario real suele necesitar:

- contenedor principal
- encabezado o titulo
- scroll
- manejo del teclado
- CTA fijo o visible

Ese tipo de detalle diferencia un demo de una app usable.

## 9. Diferencias clave frente a web

- No hay DOM.
- No usas `div`, `span`, `button`.
- No existe CSS tradicional.
- El layout depende de flexbox.
- El rendimiento de listas importa antes.
- El teclado y el area segura importan mucho mas.
- Hay diferencias reales entre Android e iOS.
- El simulador ayuda, pero no sustituye probar interacciones reales en dispositivo.

## Ejercicios

1. Crea una card con imagen, titulo y descripcion.
2. Renderiza una lista de items con `FlatList`.
3. Haz un boton con estados visuales en `Pressable`.
4. Diseña una pantalla con hero, buscador y lista.

## Preguntas de estudio

1. ¿Por que `FlatList` es una decision de rendimiento y no solo de estilo?
2. ¿Que primitives base usas para construir casi cualquier pantalla?
3. ¿Que cambia cuando diseñas para tacto y no para mouse?

## Resumen

React Native se siente familiar si ya conoces React, pero el entorno cambia. Piensa en primitives moviles, layout con flex y componentes pequenos con responsabilidades claras.
