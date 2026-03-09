# Capítulo 16: Estilos manuales en Expo

## Objetivos

- Aprender a escribir estilos a mano en Expo sin depender de NativeWind.
- Entender cuándo conviene `StyleSheet`, cuándo estilos inline y cómo organizar un sistema visual propio.
- Construir una base reusable para pantallas reales.

## Documentación oficial recomendada

- React Native StyleSheet: https://reactnative.dev/docs/stylesheet
- React Native Flexbox: https://reactnative.dev/docs/flexbox
- Expo safe areas: https://docs.expo.dev/develop/user-interface/safe-areas/

## 1. Por qué aprender estilos manuales

Aunque uses NativeWind, Paper o cualquier design system, aprender estilos manuales sigue siendo valioso porque:

- entiendes mejor el layout real de React Native
- puedes depurar sin depender de abstracciones
- sabes construir componentes base desde cero
- reduces dependencia de una única capa de styling

## 2. Herramientas base

En Expo y React Native, lo normal es combinar:

- `style` en componentes
- `StyleSheet.create`
- objetos de estilos compartidos
- tokens visuales propios

## 3. Ejemplo mínimo

```tsx
import { StyleSheet, Text, View } from "react-native";

export function WelcomeCard() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Expo Guide</Text>
      <Text style={styles.description}>Manual styling in React Native.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: 16,
    borderRadius: 16,
    backgroundColor: "#ffffff",
  },
  title: {
    fontSize: 20,
    fontWeight: "700",
    color: "#0f172a",
  },
  description: {
    marginTop: 8,
    color: "#475569",
  },
});
```

## 4. `StyleSheet.create` vs inline styles

### `StyleSheet.create`

Conviene cuando:

- el estilo es estable
- quieres centralizar la definición
- el componente ya tiene varias piezas

### Inline styles

Convienen cuando:

- el estilo es pequeño y muy local
- depende de una condición puntual
- estás componiendo estilos dinámicos sencillos

Ejemplo combinado:

```tsx
<View style={[styles.card, isActive && styles.cardActive, { opacity: disabled ? 0.5 : 1 }]} />
```

## 5. Cómo pensar el layout

React Native trabaja casi siempre con flexbox.

Reglas importantes:

- el eje principal por defecto es vertical
- `flex: 1` reparte espacio disponible
- `alignItems` trabaja en eje cruzado
- `justifyContent` trabaja en eje principal

## 6. Un sistema de tokens manual

Buena práctica:

```ts
export const colors = {
  background: "#f8fafc",
  surface: "#ffffff",
  text: "#0f172a",
  muted: "#64748b",
  primary: "#0f766e",
  danger: "#dc2626",
};

export const spacing = {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32,
};

export const radius = {
  sm: 8,
  md: 12,
  lg: 20,
};
```

Esto evita que cada componente invente su propio universo visual.

## 7. Componente real con tokens

```tsx
import { StyleSheet, Text, View } from "react-native";

const colors = {
  surface: "#ffffff",
  text: "#0f172a",
  muted: "#64748b",
  primary: "#0f766e",
};

const spacing = {
  md: 16,
  lg: 24,
};

const radius = {
  lg: 20,
};

export function DestinationCard() {
  return (
    <View style={styles.card}>
      <Text style={styles.eyebrow}>Featured</Text>
      <Text style={styles.title}>Madrid</Text>
      <Text style={styles.description}>
        Museums, walkable neighborhoods and strong food culture.
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    padding: spacing.lg,
    borderRadius: radius.lg,
    backgroundColor: colors.surface,
  },
  eyebrow: {
    color: colors.primary,
    textTransform: "uppercase",
    fontSize: 12,
  },
  title: {
    marginTop: spacing.md,
    color: colors.text,
    fontSize: 24,
    fontWeight: "700",
  },
  description: {
    marginTop: spacing.md,
    color: colors.muted,
    lineHeight: 22,
  },
});
```

## 8. Variantes visuales

En lugar de duplicar componentes completos, muchas veces conviene variar estilos.

```tsx
import { Pressable, StyleSheet, Text } from "react-native";

type ButtonVariant = "primary" | "secondary" | "danger";

export function AppButton({
  label,
  variant = "primary",
  onPress,
}: {
  label: string;
  variant?: ButtonVariant;
  onPress: () => void;
}) {
  return (
    <Pressable onPress={onPress} style={[styles.base, styles[variant]]}>
      <Text style={styles.label}>{label}</Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  base: {
    paddingVertical: 14,
    paddingHorizontal: 16,
    borderRadius: 14,
  },
  primary: {
    backgroundColor: "#0f766e",
  },
  secondary: {
    backgroundColor: "#334155",
  },
  danger: {
    backgroundColor: "#dc2626",
  },
  label: {
    textAlign: "center",
    color: "#ffffff",
    fontWeight: "600",
  },
});
```

## 9. Estados visuales

No pienses solo en “cómo se ve”. Piensa también en:

- pressed
- disabled
- error
- loading
- empty

Ejemplo:

```tsx
style={({ pressed }) => [
  styles.button,
  pressed && styles.buttonPressed,
  disabled && styles.buttonDisabled,
]}
```

## 10. Pantallas reales

Una pantalla real suele necesitar:

- safe area
- fondo
- padding consistente
- scroll
- estados de carga/error/vacío

Ejemplo:

```tsx
import { SafeAreaView } from "react-native-safe-area-context";
import { ScrollView, StyleSheet, Text, View } from "react-native";

export function ExploreScreen() {
  return (
    <SafeAreaView style={styles.safeArea}>
      <ScrollView contentContainerStyle={styles.content}>
        <Text style={styles.title}>Explore</Text>
        <View style={styles.card}>
          <Text style={styles.cardTitle}>Top destinations</Text>
        </View>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  safeArea: {
    flex: 1,
    backgroundColor: "#f8fafc",
  },
  content: {
    padding: 16,
  },
  title: {
    fontSize: 28,
    fontWeight: "700",
    color: "#0f172a",
  },
  card: {
    marginTop: 16,
    padding: 16,
    borderRadius: 16,
    backgroundColor: "#ffffff",
  },
  cardTitle: {
    fontSize: 18,
    fontWeight: "600",
  },
});
```

## 11. Organización recomendada

Una forma razonable de escalar estilos manuales:

```text
shared/
  theme/
    colors.ts
    spacing.ts
    radius.ts
  ui/
    AppButton.tsx
    Screen.tsx
    AppText.tsx
features/
  places/
  bookings/
```

## 12. Cuándo conviene estilo manual

Conviene mucho cuando:

- quieres aprender el layout real
- necesitas control fino
- tu design system es propio
- no quieres depender demasiado de utilidades de clases

## 13. Cuándo combinarlo con otras herramientas

Puedes combinar estilo manual con:

- NativeWind para piezas simples
- React Native Paper para UI base
- tokens propios para coherencia global

La clave es mantener criterio, no mezclar paradigmas sin reglas.

## 14. Errores comunes

- meter valores mágicos por todos lados
- repetir colores y spacing sin tokens
- crear componentes visuales enormes
- mezclar layout, theme y lógica de negocio en un mismo archivo
- olvidar safe areas y estados reales de pantalla

## 15. Caso de uso

Supón que construyes una app de viajes:

- feed de lugares
- detalle
- favoritos
- reserva

Una estrategia sana sería:

- tokens manuales en `shared/theme`
- componentes base manuales en `shared/ui`
- estilos específicos dentro de cada feature

## 16. Preguntas de estudio

1. ¿Qué parte de tu app merece estilos manuales y qué parte puede usar librería?
2. ¿Tus componentes repiten colores y spacing sin sistema?
3. ¿Tu pantalla principal resuelve safe area, scroll y estados visuales reales?

## Resumen

Aprender estilos manuales en Expo te da control y criterio. Incluso si luego usas NativeWind o una librería de componentes, entender `StyleSheet`, flexbox, tokens y composición visual sigue siendo una habilidad base para construir buenas apps React Native.
