# Tarificador de Seguros de Vida: Cálculo de Primas Netas Únicas
Este es un **proyecto académico desarrollado en equipo**.

## Descripción del Proyecto
Este proyecto consiste en un **tarificador actuarial** desarrollado en Excel y automatizada con macros de VBA. El objetivo principal fue calcular la **Prima Neta Única (PNU)** de diversas modalidades de seguros de vida a partir de una tabla de mortalidad, implementando un sistema de **triple validación** para garantizar la exactitud de cada modelo.

También incorpora el cálculo del segundo momento, la varianza y la desviación estándar del valor del seguro, así como una tabla de primas para distintas edades del asegurado.
 
## Mi contribución al Proyecto
*   Desarrollo del modelo de cálculo del seguro dotal puro.
*   Revisión y validación de los resultados de las seis modalidades de seguros, verificando la consistencia entre los tres métodos de cálculo.
*   Coordinación del equipo, organización y distribución de actividades, propuesta de mejoras y seguimiento del desarrollo del proyecto.

## Modalidades de seguros
* Seguro vitalicio.
* Seguro temporal.
* Seguro diferido vitalicio.
* Seguro diferido temporal.
* Seguro dotal puro.
* Seguro dotal mixto.

## Metodologías de Cálculo Implementadas
Para cada uno de los seguros, se implementaron tres enfoques distintos para calcular la Prima Neta Única (PNU):

1.  **Flujos de Efectivo (Manual):** Construcción de tablas de flujos año por año. Se utilizaron funciones como `BUSCARV`, `SI` y `SI.ERROR` para extraer las probabilidades de supervivencia y muerte de la tabla de mortalidad, respetando el límite máximo de edad de 100 años.
2.  **Valores Conmutados:** Cálculo simplificado mediante fórmulas actuariales utilizando los valores conmutados (ej. \(D_x\), \(M_x\), \(R_x\)) y `BUSCARV`.
3.  **Automatización con VBA:** Creación de macros en VBA para calcular las primas (ej. `=Seguro_Vitalicio(edad, SA)`).
<h2>Capturas del proyecto</h2>

<h3>Seguro vitalicio</h3>
<img src="seguro_vitalicio.png" alt="Hoja de cálculo del seguro vitalicio" width="700">

<br><br>

<h3>Tabla de primas por edades</h3>
<em>Segundo momento, varianza y desviación estándar</em>
<br>
<img src="tabla_edades.png" alt="Tabla de primas netas únicas por edades" width="700">

<br><br>

<h3>Tabla de mortalidad</h3>
<img src="tabla_mortalidad.png" alt="Tabla de mortalidad utilizada en el proyecto" width="700">

<br><br>

## Objetivos de aprendizaje
Aplicar conceptos de matemáticas actuariales al cálculo de seguros de vida, utilizando Excel y VBA para implementar, automatizar y validar distintos procedimientos de cálculo de primas.

<br>

<img width="104" height="176" alt="image" src="https://github.com/user-attachments/assets/f5d728be-fd67-45f8-beac-ac3d5f80d30e" />

<br><br>

**Autores:**

* Margarita Castillo
* Luis López
* Alexander Marcos
* Sofía Sanjuanero
* Abigail Zavaleta
