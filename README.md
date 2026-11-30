# Taller-Modelacion-Y-Simulacion
**Taller Final De Modelación y Simulación – Ingeniería Agroforestal UDENAR - Wilson Córdoba**
# Taller Final De Modelación y Simulación

## Investigación seleccionada 'Enfoque 3: Modelado de flujos (MATLAB, ode45)'

**Enfoque:** Modelación de la descomposición de hojarasca mediante ecuaciones diferenciales en MATLAB (`ode45`).

**Lugar:** Granja Botana, Pasto, Nariño, Colombia.

### Pregunta de investigación

¿Cuánto tiempo tardaría en perder la mitad de su masa la hojarasca de aliso (*Alnus acuminata*) en un suelo húmedo y en uno seco de la granja Botana, Pasto, durante seis meses, utilizando constantes ilustrativas de descomposición en cada condición?

### Escenarios de comparación

- Suelo húmedo.
- Suelo seco.

Se mantendrán constantes la especie de hojarasca, la masa inicial y el periodo de estudio. La variable que cambiará será la constante de descomposición (k), de acuerdo con las condiciones de humedad del suelo.

### Herramienta

MATLAB, mediante la función `ode45`, para simular la pérdida de masa de hojarasca a través del tiempo.

### Modelo matemático

Para representar la descomposición de la hojarasca de aliso (*Alnus acuminata*), se utilizó un modelo exponencial de primer orden, basado en una ecuación diferencial que describe la disminución de la masa a través del tiempo:

**Ecuación diferencial del modelo**

![Ecuación diferencial](Ecuacion%20diferencial.png)

**Donde:** \(M\) representa la masa restante de hojarasca (g), \(t\) corresponde al tiempo (días) y \(k\) es la constante de descomposición (días⁻¹).

La solución matemática del modelo se expresa mediante:

**Solución matemática**

![Solución matemática](Solucion%20matematica.png)

**Donde:** \(M_0\) corresponde a la masa inicial de hojarasca. Para calcular el tiempo necesario para perder el 50 % de la masa inicial, se emplea:

**Cálculo del tiempo de vida media**

![Cálculo de tiempo de vida media](Calculo%20de%20tiempo%20de%20vida%20media.png)

**Donde:**

- $t_{1/2}$: tiempo de vida media de la hojarasca (días).
- $\ln(2)$: logaritmo natural de 2 (aproximadamente 0,693).
- $k$: constante de descomposición de la hojarasca (días$^{-1}$).

**Interpretación:** El tiempo de vida media representa el periodo necesario para que la masa inicial de hojarasca se reduzca al 50 % de su valor.

La simulación se realizó en MATLAB mediante la función `ode45`, utilizando una masa inicial de 100 g y dos constantes de descomposición diferentes para representar las condiciones de suelo húmedo y seco.

### Código de simulación en MATLAB
Se utilizó el siguiente código para resolver la ecuación diferencial, comparar los dos escenarios y calcular los resultados al finalizar los 180 días.


```matlab
% Masa inicial (g), igual en ambos escenarios
m0 = 100;

% Constantes de descomposición (d^-1)
k_h = 1.181/365;  % Suelo húmedo (ILUSTRATIVO)
k_s = 0.528/365;  % Suelo seco (ILUSTRATIVO)

% Periodo de simulación: 180 días
tspan = [0 180];

% Resolución de las ecuaciones diferenciales mediante ode45
[t1,m1] = ode45(@(t,m) -k_h*m, tspan, m0);
[t2,m2] = ode45(@(t,m) -k_s*m, tspan, m0);

% Gráfica comparativa
plot(t1,m1,'b',t2,m2,'r');
grid on
xlabel('Tiempo (días)');
ylabel('Masa restante (g)');
legend('Suelo húmedo','Suelo seco');
title('Descomposición de hojarasca de aliso, dos condiciones de humedad');

% Resultados de la simulación
fprintf('Masa a 180 d: húmedo %.1f g, seco %.1f g\n', m1(end), m2(end));
fprintf('Vida media: húmedo %.0f d, seco %.0f d\n', log(2)/k_h, log(2)/k_s);
```

Masa a 180 d: húmedo 55.9 g, seco 77.1 g
Vida media: húmedo 214 d, seco 479 d

**Resultados esperados:**

**Objetivo específico 1. Estimar las constantes de descomposición de la hojarasca en condiciones de suelo húmedo y seco.**
Se espera obtener una tabla con los registros de masa restante de la hojarasca en los dos escenarios, correspondientes a los días 30, 60, 90, 120 y 180. A partir de estos datos se estimarán las constantes de descomposición (k) para cada condición de humedad. También se espera obtener una comparación entre los valores observados y los estimados, que permita evaluar qué tan bien representa el modelo el proceso de descomposición.

**Objetivo específico 2. Simular la pérdida de masa de hojarasca mediante MATLAB.**
Se espera obtener una gráfica que represente la disminución de la masa de hojarasca durante los 180 días, comparando el escenario de suelo húmedo con el de suelo seco. Además, se calculará la masa restante al finalizar el periodo y el tiempo estimado para que la hojarasca pierda la mitad de su masa inicial. Estos resultados permitirán determinar cómo influye la humedad del suelo en la velocidad de descomposición.

Resultado general: Se espera identificar cuál de las dos condiciones de humedad favorece una descomposición más rápida de la hojarasca de aliso y establecer las diferencias en la masa restante y el tiempo de descomposición.


### **Resultados Obtenidos:**
**Descomposición de hojarasca de aliso**
Se presenta la simulación de la pérdida de masa de hojarasca de aliso durante un periodo de 180 días, comparando dos condiciones de humedad del suelo: húmedo y seco.

### Gráfica de resultados

![Gráfica de descomposición de hojarasca](<Gráfica de descomposición de hojarasca.png>)

**Figura 1.** Masa remanente de hojarasca simulada bajo dos condiciones de humedad del suelo. con `ode45` en MATLAB

*Nota. Se utilizaron constantes de descomposición ilustrativas de Yoon et al. (2014).*

**Interpretación de la prueba.** A los 180 días quedan aproximadamente 55,9 g de hojarasca en el escenario de suelo húmedo y 77,1 g en el escenario de suelo seco, lo que representa una diferencia de 21,2 g. El tiempo estimado para perder el 50 % de la masa inicial es de 214 días en suelo húmedo y 479 días en suelo seco. Por tanto, ninguno de los escenarios alcanza la pérdida de la mitad de la masa dentro de los seis meses simulados, aunque la descomposición es más rápida en el suelo húmedo.

**Ejercicio en Google Colab y GitHub**
Sombra de árboles. Antes de ejecutar el cuaderno se predijo que la sombra se acortaría al subir el Sol de 20° a 60°. La elevación solar es el ángulo entre el horizonte y la dirección del Sol; la relación es L = h / tan(α).
Elevación solar

**Tabla 1.** Longitud de la sombra según la altura del árbol y la elevación solar.

| Elevación solar | Árbol de 6 m | Árbol de 9 m |
|:---------------:|:------------:|:------------:|
| 20°             | 16,48 m      | 24,73 m      |
| 40°             | 7,15 m       | 10,73 m      |
| 60°             | 3,46 m       | 5,20 m       |


![Altura arbol 9m](<Altura arbol 9m.png>)

![Altura arbol 6m](<Altura arbol 6m.png>)
**Figura 2, 3.** Sombra proyectada por un árbol de altura 6 m  y de 9 m.

**Interpretación del grupo**

Para una elevación solar de 40°, la sombra del árbol de 6 m mide 7,15 m, mientras que la del de 9 m mide 10,73 m. La diferencia es de 3,58 m.

Se mantuvieron constantes la elevación solar, los ángulos evaluados, la inclinación del terreno (horizontal), la luz solar directa y la fórmula utilizada. Únicamente se modificó la altura del árbol, de 6 a 9 m.

El ancho de la copa es importante para determinar el área total de sombra sobre los cultivos, sobre todo con surcos cercanos o sombras superpuestas.


**Referencias bibliográficas**

Cortés, C., Bernal, J., Díaz, E., & Méndez, J. (2013). Uso del modelo AquaCrop para estimar rendimientos para el cultivo de papa en los departamentos de Cundinamarca y Boyacá. Organización de las Naciones Unidas para la Alimentación y la Agricultura. https://fao.org/4/i3428s/i3428s.pdf

Mantino, A., Pecchioni, G., Tozzini, C., Mele, M., & Ragaglini, G. (2023). Agronomic performance of soybean and sorghum in a short rotation poplar coppice alley-cropping system under Mediterranean conditions. Agroforestry Systems, 97(4), 1025–1039. https://doi.org/10.1007/s10457-023-00845-z

Moorhead, D., Lashermes, G., Recous, S., & Bertrand, I. (2014). Interacting microbe and litter quality controls on litter decomposition: A modeling analysis. PLoS ONE, 9(9), e108769. https://doi.org/10.1371/journal.pone.0108769
Olson, J. S. (1963). Energy storage and the balance of producers and decomposers in ecological systems. Ecology, 44(2), 322–331. https://doi.org/10.2307/1932179

UMEP. (s. f.). Daily shading [Tutorial]. UMEP Tutorials. https://umep-docs.readthedocs.io/projects/tutorial/en/latest/Tutorials/DailyShading.html

Yoon, T. K., Noh, N. J., Han, S., Lee, J., & Son, Y. (2014). Soil moisture effects on leaf litter decomposition and soil carbon dioxide efflux in wetland and upland forests. Soil Science Society of America Journal, 78(5), 1804–1816. https://qspace.qu.edu.qa/handle/10576/4623


---

**Universidad de Nariño** | Facultad de Ciencias Agrícolas  
Programa de Ingeniería Agroforestal | Modelación y Simulación

**Estudiante:** Wilson Córdoba – 219108080  
**Docente:** Jerson Rosero

Pasto, Nariño – Noviembre de 2026
