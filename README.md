# taller-modelacion-simulacion
Taller final de Modelación y Simulación – Ingeniería Agroforestal UDENAR
# Taller final de Modelación y Simulación

## Investigación seleccionada

**Enfoque:** Modelado de flujos mediante ecuaciones diferenciales en MATLAB (`ode45`).

**Lugar:** Granja Botana, Pasto, Nariño, Colombia.

### Pregunta de investigación

¿Cuánto tiempo tardaría en perder la mitad de su masa la hojarasca de aliso (*Alnus acuminata*) en un suelo húmedo y en uno seco de la granja Botana, Pasto, durante seis meses, utilizando constantes de descomposición medidas en cada condición?

### Escenarios de comparación

- Suelo húmedo.
- Suelo seco.

Se mantendrán constantes la especie de hojarasca, la masa inicial y el periodo de estudio. La variable que cambiará será la constante de descomposición (k), de acuerdo con las condiciones de humedad del suelo.

### Herramienta

MATLAB, mediante la función `ode45`, para simular la pérdida de masa de hojarasca a través del tiempo.

**Resultados esperados:**

Objetivo específico 1. Estimar las constantes de descomposición de la hojarasca en condiciones de suelo húmedo y seco.

Se espera obtener una tabla con los registros de masa restante de la hojarasca en los dos escenarios, correspondientes a los días 30, 60, 90, 120 y 180. A partir de estos datos se estimarán las constantes de descomposición (k) para cada condición de humedad. También se espera obtener una comparación entre los valores observados y los estimados, que permita evaluar qué tan bien representa el modelo el proceso de descomposición.

Objetivo específico 2. Simular la pérdida de masa de hojarasca mediante MATLAB.

Se espera obtener una gráfica que represente la disminución de la masa de hojarasca durante los 180 días, comparando el escenario de suelo húmedo con el de suelo seco. Además, se calculará la masa restante al finalizar el periodo y el tiempo estimado para que la hojarasca pierda la mitad de su masa inicial. Estos resultados permitirán determinar cómo influye la humedad del suelo en la velocidad de descomposición.

Resultado general: Se espera identificar cuál de las dos condiciones de humedad favorece una descomposición más rápida de la hojarasca de aliso y establecer las diferencias en la masa restante y el tiempo de descomposición.

## Descomposición de hojarasca de aliso

Se presenta la simulación de la pérdida de masa de hojarasca de aliso durante un periodo de 180 días, comparando dos condiciones de humedad del suelo: húmedo y seco.

### Gráfica de resultados

![Gráfica de descomposición de hojarasca](<Gráfica de descomposición de hojarasca.png>)

**Figura 1.** Masa remanente de hojarasca simulada bajo dos condiciones de humedad del suelo. con `ode45` en MATLAB

*Nota. Se utilizaron constantes de descomposición ilustrativas de Yoon et al. (2014).*

**Interpretación de la prueba preliminar.** A los 180 días quedan aproximadamente 55,9 g de hojarasca en el escenario de suelo húmedo y 77,1 g en el escenario de suelo seco, lo que representa una diferencia de 21,2 g. El tiempo estimado para perder el 50 % de la masa inicial es de 214 días en suelo húmedo y 479 días en suelo seco. Por tanto, ninguno de los escenarios alcanza la pérdida de la mitad de la masa dentro de los seis meses simulados, aunque la descomposición es más rápida en el suelo húmedo.
