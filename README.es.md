# Imagen a prompt: convierte referencias en instrucciones de IA reutilizables

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · Español

**Imagen a prompt** no intenta adivinar un supuesto texto original. Reconstruye, a partir de evidencia visible, un brief editable con sujeto, composición, cámara, iluminación, materiales, color, estilo y restricciones.

[Usar Image to Prompt gratis en Image3](https://image3.org/image-to-prompt?utm_source=github&utm_medium=repo&utm_campaign=github_image_to_prompt&utm_content=readme_es)

![Análisis de imagen a prompt dividido por sujeto, material, luz y color](assets/image-to-prompt-workflow.webp)

## Método en seis capas

1. Sujeto: forma, postura, acción, material y detalles distintivos.
2. Composición: recorte, posición, escala, profundidad y espacio negativo.
3. Cámara: punto de vista, distancia, lente, perspectiva y enfoque.
4. Luz: dirección, dureza, contraste, reflejos y sombras.
5. Estilo: realismo, medio, época, paleta, textura y tono.
6. Restricciones: proporción, geometría, política de texto y exclusiones.

```text
[Tipo de imagen] con [sujeto y detalles].
COMPOSICIÓN: [recorte, posición, capas, espacio, proporción].
CÁMARA: [ángulo, distancia, lente y profundidad].
LUZ: [dirección, suavidad, reflejos y contraste].
MATERIALES Y COLOR: [superficie, textura, paleta y acentos].
CONSERVAR: [identidad o geometría esencial].
EVITAR: [deformaciones, duplicados, texto erróneo, logos y marcas de agua].
```

## Verificación

Separa hechos visibles de interpretaciones; deduce la luz solo cuando sombras y reflejos lo demuestren; verifica el texto carácter por carácter o pide que no aparezca. Con referencias protegidas, estudia técnicas generales y crea un resultado original.

### ¿Puede recuperar el prompt original exacto?

No. Imágenes similares pueden proceder de instrucciones, semillas, referencias y ediciones distintas. El resultado es una reconstrucción útil que debe probarse.

Explora ejemplos comprobables en la [biblioteca GPT Image 2 de Image3](https://image3.org/prompts/gpt-image-2?utm_source=github&utm_medium=repo&utm_campaign=github_image_to_prompt&utm_content=library_es). Última revisión: **16 de julio de 2026**.
