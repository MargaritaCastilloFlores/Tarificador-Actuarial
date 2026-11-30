# Calculadora Actuarial de Seguros de Vida
Este es un **proyecto académico desarrollado en equipo**.

## Descripción del Proyecto
Este proyecto consiste en una calculadora actuarial desarrollada en Excel y automatizada con macros de VBA. El objetivo principal fue calcular la **Prima Neta Única (PNU)** de diversas modalidades de seguros de vida a partir de una tabla de mortalidad, implementando un sistema de **triple validación** para garantizar la exactitud de cada modelo.

También incorpora el cálculo del segundo momento, la varianza y la desviación estándar del valor del seguro, así como una tabla de primas para distintas edades del asegurado.

## Mi contribución
*   Desarrollo del modelo de cálculo del seguro vitalicio.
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

![Tabla de Mortalidad](tabla_mortalidad.png)

![Vista del Seguro Vitalicio](seguro_vitalicio.png)

![Cálculo por Edad](vitalicio_por_edad.png)
