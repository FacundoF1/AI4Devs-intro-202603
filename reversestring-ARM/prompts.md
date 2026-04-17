# Prompts utilizados

## Chatbot utilizado

**Claude Sonnet 4.6** (claude.ai)

---

## Prompt estructurado

### Rol

Eres un desarrollador senior frontend con amplia experiencia en JavaScript puro (Vanilla JS) y diseño de interfaces de usuario modernas y limpias. Tienes criterio estético refinado y escribes código semántico, accesible y bien comentado.

### Contexto

Estoy desarrollando una serie de ejercicios de práctica para un bootcamp de programación llamado AI4Devs. El ejercicio consiste en crear una página web funcional que demuestre una operación básica de manipulación de strings en JavaScript. La audiencia son desarrolladores junior que están aprendiendo. Se dispone de una semilla HTML+JS como base.

### Instrucción

Crea una página web completa (HTML + CSS inline o en `<style>` + JavaScript) que:

1. Muestre un campo de texto (`input` o `textarea`) donde el usuario escriba una cadena de texto.
2. Tenga un botón "Invertir" que al clickearse llame a una función JavaScript que invierta el orden de los caracteres de la cadena ingresada.
3. Muestre el resultado de la inversión de forma clara en la misma página, sin recargarla.
4. Incluya al menos un ejemplo de string pre-cargado para que el usuario vea el resultado inmediatamente.
5. El código JavaScript debe ser limpio, con comentarios explicativos de cada función.
6. La lógica de inversión NO debe usar `.split('').reverse().join('')` directamente como única solución; también debe incluir una implementación alternativa con un bucle `for` para fines didácticos.

### Tono / Estilo

- Visual: moderno, minimalista, con buen uso del espacio en blanco. Paleta de colores oscura (dark mode). Tipografía monospace para el código/resultado.
- Código: limpio, bien comentado, siguiendo buenas prácticas. Variables con nombres descriptivos en inglés. Comentarios explicativos en español.

### Salida esperada

Un único archivo `index.html` que contenga:

- Estructura HTML semántica
- Estilos CSS dentro de una etiqueta `<style>`
- Lógica JavaScript dentro de una etiqueta `<script>`
- Dos implementaciones de la inversión: una con métodos de array y otra con bucle `for`
- Un selector o botón que permita cambiar entre ambas implementaciones para fines didácticos
