# Modulo 4.3: Composicion y formularios

## 1. Composicion explicita

React premia mucho la composicion simple:

- props pequeñas
- callbacks claras
- `children`
- context cuando la jerarquia lo pide

## 2. Slots: como pensarlos en React

No busques copiar slots uno a uno. Piensa en estas alternativas:

- `children` para contenido principal
- props de render para personalizacion avanzada
- componentes compuestos cuando hay subpartes estables

## 3. Formularios: de manual a profesional

Transicion normal:

1. formulario con `useState`
2. validacion simple
3. `react-hook-form`
4. `zod` para esquema serio

## 4. Ejemplo de evolucion

Empiezas con:

```tsx
const [email, setEmail] = useState("");
```

Terminas en algo como:

```tsx
const form = useForm<LoginValues>({
  resolver: zodResolver(loginSchema),
});
```

Eso no es complejidad innecesaria. Es control cuando el formulario deja de ser trivial.

## 5. Preguntas de estudio

1. ¿Cuando basta `children` y cuando convienen render props?
2. ¿En que momento deja de compensar un formulario manual?
3. ¿Que partes de Vue Composition API extrañas y como las resuelves mejor en React?
