---
layout: default
title: Proyectos
nav_order: 3
---

# Proyectos

## Programación

### Ecoahorro

Programa en C para la materia Fundamentos de Programación y Lab. El usuario captura sus hábitos de la semana (km en auto, minutos de regadera y días que come carne) y el programa calcula su huella de carbono semanal en kg de CO2. Muestra una barra de huella, el estado de ánimo de "Don Platón" (una planta con cara en ASCII que cambia según la huella y dice frases aleatorias), seis retos semanales con puntos y el nivel de la planta, de Semilla a Guardián del bosque.

**Características:**

- Menú con cuatro opciones y validación de entradas (rechaza letras y decimales).
- Uso de estructuras (`struct`), funciones, arreglos y números aleatorios.
- Solo usa las librerías `stdio.h`, `stdlib.h` y `time.h`.

**Fragmento del código:**

```c
float calcularHuella(struct Habitos h){
    float huella = 0;
    huella = huella + h.km * AUTO;
    huella = huella + h.regadera * 7 * REGADERA;
    huella = huella + h.carne * CARNE;
    return huella;
}
```

[Ver documentación completa en PDF]({{ "/Proyecto Final Ecoahorro.docx.pdf" | relative_url }})

## Matemáticas Discretas

### Sistema Recomendador de Recetas Mexicanas con Gestión de Caducidad

Proyecto final en equipo con Ángel Núñez Zamudio y Nayib Alexis Toriz Alva. Es un sistema que reduce el desperdicio de alimentos en casa: el usuario registra lo que tiene en el refrigerador y la alacena con sus fechas de compra, y la aplicación recomienda recetas mexicanas que se pueden preparar, dando prioridad a los ingredientes que están por caducar. También arma menús de varios días en los que cada receta aprovecha ingredientes de la anterior.

**Conceptos de matemáticas discretas aplicados:**

- **Teoría de grafos:** las recetas y los ingredientes se modelan como un grafo bipartito de 579 nodos y 2,569 aristas (51 ingredientes y 528 recetas), verificado como bipartito y conexo.
- **Lógica proposicional:** una receta es factible solo si todos sus ingredientes están disponibles. Los ingredientes de la despensa básica (sal, aceite, agua, etc.) se asumen siempre verdaderos.
- **Conjuntos y distancia de Jaccard:** mide qué tan parecidas son dos recetas según los ingredientes que comparten.
- **Algoritmo de Kruskal (Union-Find):** obtiene el árbol de expansión mínima y agrupa las recetas en 39 grupos culinarios.
- **Algoritmo de Dijkstra:** encuentra la cadena óptima de recetas para planear menús de varios días.
- **Árbol de decisión (Machine Learning):** clasifica las recetas por tipo de platillo, con una exactitud de 0.684 en el conjunto de prueba.

**Tecnologías:** Python (pandas, NetworkX, scikit-learn) para el análisis, y HTML, CSS, Bootstrap y JavaScript para la aplicación web, desplegada en Netlify.

**Fragmento de la lógica (urgencia de caducidad):**

```text
Función calcularUrgencia(fecha_compra, vida_util, ajuste_dias, hoy)
    fecha_caducidad = fecha_compra + (vida_util + ajuste_dias) días
    d = (fecha_caducidad - hoy) en días
    Si d < 0 → estado = "caducado", w = 0
    Si d <= 2 → estado = "urgente"
    Si d <= 7 → estado = "pronto"
    Si no → estado = "en buen estado"
    w = 1 / (1 + d)
```

[Abrir el Recetario inteligente](https://recetario-ibero.netlify.app/)

[Ver documentación completa en PDF]({{ "/Proyecto Final Logica Documentacion Final.docx.pdf" | relative_url }})
