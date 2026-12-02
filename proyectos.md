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

[Ver documentación completa en PDF]({{ "/Proyecto Final Documentación.pdf" | relative_url }})

## Matemáticas Discretas

### Recetario inteligente

Aplicación web que administra los productos del refrigerador y la alacena, avisa qué está por caducar y sugiere recetas con lo que hay disponible. También arma un menú de varios días en el que cada receta usa ingredientes de la anterior para aprovechar lo que sobra.

Se utilizan conceptos como lógica y grafos bipartidos en toma de decisiones.

[Abrir el Recetario inteligente](https://recetario-ibero.netlify.app/)
