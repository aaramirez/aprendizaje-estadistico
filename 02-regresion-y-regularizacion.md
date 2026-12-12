---
titulo: "Regresión predictiva y regularización"
curso: "Aprendizaje automático"
posicion: "Capítulo 02 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Regresión predictiva y regularización

*La regresión lineal es el primer modelo que conviene probar cuando se predice un número, y el más fácil de entender. Este capítulo la usa para predecir el consumo de cada cliente, muestra cómo aprende con una función de pérdida y el descenso de gradiente, y cómo ridge y lasso la frenan cuando hay muchas variables para pocos datos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html.

## La regresión lineal como predictor

Fernando llegó con una sospecha. Varios clientes que cancelaron el mes pasado tenían el plan Básico, el de 100 Mbps, y en la llamada de salida dijeron lo mismo: «el internet ya no me alcanza». Ximena lo comprobó en los datos: de los 5.596 clientes con plan Básico, los 1.354 que consumen más de 320 GB al mes cancelan el 20,7 %; los demás, el 14,6 %. El plan les quedó chico. Fernando quiere ofrecerles un cambio de plan antes de que se cansen, y para eso necesita saber cuánto va a consumir cada cliente. La respuesta es un número: es un problema de regresión.

> **Imagínalo así.** Un taxista experimentado calcula la tarifa antes de llegar: un banderazo fijo, más tanto por kilómetro, más tanto por minuto de tráfico. No conoce la fórmula del taxímetro, pero de tanto ver viajes aprendió cuánto pesa cada cosa. La regresión lineal hace lo mismo con los datos: encuentra un punto de partida y cuánto suma cada variable.

La **regresión lineal** (*linear regression*) predice un número como una suma ponderada de las variables:

$$
\hat{y} = b_0 + b_1 x_1 + b_2 x_2 + \dots + b_p x_p
$$

$\hat{y}$ (se lee «y sombrero») es la predicción: los GB que consumirá el cliente. Cada $x$ es una variable (personas en el hogar, velocidad del plan, antigüedad…), cada $b$ es su **coeficiente** (*coefficient*), cuánto suma o resta esa variable, y $b_0$ es el **intercepto** (*intercept*), el punto de partida. Entrenar el modelo es encontrar los coeficientes que mejor reproducen los consumos conocidos.

En estadística, la regresión se usa también para otra cosa: para **inferir**, es decir, para decir si el efecto de una variable es real o puede ser casualidad, con intervalos de confianza y pruebas. Esa mirada, con sus supuestos y demostraciones, está en el curso de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html). Aquí importa la otra: la regresión como **predictor** (*predictor*), juzgada solo por cuánto acierta con clientes que no vio.

Para que los efectos de este capítulo se vean con claridad, Ximena entrena con una muestra pequeña, de 300 clientes, y mide con otros 5.000. Es la situación de cualquier proyecto que empieza con pocos datos. Usa 16 variables: 12 numéricas y 4 categóricas (tipo de cliente, región, contrato y método de pago), convertidas en columnas de ceros y unos. Para medir el error usa dos cifras que el capítulo 05 explica a fondo:

- El **error absoluto medio** o **MAE** (*Mean Absolute Error*): cuántos GB se equivoca el modelo, en promedio, con cada cliente.
- El **coeficiente de determinación** o **R²** (*R squared*): qué parte de la variación del consumo explica el modelo. 1 es perfecto; 0 es lo mismo que predecir el promedio para todos; puede ser negativo si el modelo es peor que eso.

Los resultados, en los 5.000 clientes de prueba:

| Modelo | MAE | R² |
|---|---|---|
| Línea base: predecir el promedio (276,7 GB) para todos | 105,1 GB | 0 |
| Regresión lineal con las 16 variables | 74,3 GB | 0,458 |

La regresión baja el error en casi un tercio. No es un modelo perfecto, y no puede serlo: dos hogares con el mismo plan y las mismas personas consumen distinto por razones que no están en los datos. Lo importante es que el R² en entrenamiento (0,492) se parece al de prueba (0,458): el modelo no memorizó.

## Función de pérdida y descenso de gradiente

¿Cómo encuentra el modelo los coeficientes? Necesita dos cosas: una forma de medir qué tan mal lo hace con unos coeficientes dados, y una forma de mejorarlos.

Lo primero es la **función de pérdida** (*loss function*), un número que resume todos los errores. En regresión, la más usada es el **error cuadrático medio** o **MSE** (*Mean Squared Error*):

$$
\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}\left(y_i - \hat{y}_i\right)^2
$$

Para cada cliente $i$ se toma el error (consumo real $y_i$ menos predicción $\hat{y}_i$), se eleva al cuadrado para que los errores por arriba y por abajo no se cancelen, y se promedia. Elevar al cuadrado tiene otra consecuencia: un error de 100 GB pesa cuatro veces más que uno de 50. Entrenar es encontrar los coeficientes que hacen la pérdida lo más chica posible.

> **Imagínalo así.** Estás en una montaña, de noche, con niebla, y quieres bajar al valle. No ves el valle, pero sientes con los pies hacia dónde baja el terreno. Das un paso en esa dirección, vuelves a tantear, das otro. Donde la pendiente es fuerte, los pasos rinden mucho; cerca del fondo, casi nada. Si das pasos enormes, puedes saltar por encima del valle y terminar en la ladera de enfrente.

Para la regresión lineal existe una fórmula que da los coeficientes exactos de una vez, el método de **mínimos cuadrados** (*least squares*), y es lo que usa `LinearRegression` de scikit-learn. Pero casi todos los demás modelos, desde la regresión logística del capítulo 03 hasta las redes neuronales, no tienen fórmula. Aprenden con el **descenso de gradiente** (*gradient descent*), la montaña de la analogía:

1. Se empieza con coeficientes cualesquiera.
2. Se calcula la pérdida.
3. Se calcula el **gradiente** (*gradient*): hacia dónde y cuánto sube la pérdida si se mueve cada coeficiente un poquito. Es la pendiente bajo los pies.
4. Se mueve cada coeficiente un paso en sentido contrario, de tamaño **tasa de aprendizaje** (*learning rate*) por gradiente.
5. Se repite hasta que la pérdida casi no baje.

*Diagrama: **El descenso de gradiente.** A la izquierda, la pérdida (eje vertical) para cada valor de un coeficiente (eje horizontal): una curva en forma de U con el mínimo abajo. Los círculos numerados son los pasos del algoritmo: el primero está en una ladera empinada y da un salto largo; a medida que se acerca al fondo, la pendiente se suaviza y los pasos se acortan solos. A la derecha, las cuatro acciones que se repiten en cada vuelta: predecir, medir la pérdida, calcular el gradiente y dar un paso en sentido contrario. Con muchos coeficientes la curva es una superficie de muchas dimensiones, pero el método es el mismo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-diagrama-1))

La tasa de aprendizaje es el primer **hiperparámetro** (*hyperparameter*) del curso: un valor que no se aprende de los datos, sino que se elige antes de entrenar. Muy chica, el modelo tarda una eternidad en llegar al fondo; muy grande, salta de un lado al otro y nunca baja. En scikit-learn, `SGDRegressor` entrena una regresión lineal con descenso de gradiente y deja elegir esa tasa. El cálculo del gradiente usa derivadas; si quieres ver de dónde salen, están en [Mate para ML](https://aaramirez.github.io/mate/).

## Variables polinómicas e interacciones

«Lineal» no quiere decir que el modelo solo dibuje rectas. Quiere decir que es lineal en los coeficientes: cada coeficiente multiplica algo y los resultados se suman. Ese «algo» puede ser una variable transformada.

El consumo crece rápido los primeros meses de un cliente, mientras se acostumbra al servicio, y después se estabiliza. Una recta no puede dibujar esa curva: dice que cada mes de antigüedad suma lo mismo, el primero y el cuadragésimo. Pero si se agregan como variables nuevas la antigüedad al cuadrado y al cubo, la suma ponderada puede doblarse:

$$
\hat{y} = b_0 + b_1\,\text{antigüedad} + b_2\,\text{antigüedad}^2 + b_3\,\text{antigüedad}^3
$$

A esto se le llama **variables polinómicas** (*polynomial features*), y el exponente más alto es el **grado** (*degree*) del polinomio. Hay un segundo truco del mismo tipo: la **interacción** (*interaction*), el producto de dos variables. Un negocio con plan de 1.000 Mbps no consume como «un negocio» más «un plan de 1.000 Mbps»: la velocidad pesa más en los negocios que en los hogares. La variable `negocio × velocidad` le permite al modelo aprender ese efecto combinado.

En scikit-learn, `PolynomialFeatures(2)` crea de una vez todos los cuadrados y todos los productos de a pares. Cuidado con lo que eso significa: con las 21 columnas de Ximena, el grado 2 produce 252.

> **Laboratorio interactivo: Ajusta un polinomio de grado creciente y mira el error de entrenamiento y de prueba**
>
> Los puntos azules son 15 hogares de 3 personas con plan Estándar; los grises, otros mil para probar. Sube el grado y mira cómo la curva se dobla: primero sigue la subida de los primeros meses, después persigue cada punto azul. Compara las dos curvas de error y cambia a 60 clientes para entrenar.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-lab-2

Con 15 hogares, el polinomio de grado 5 es el mejor en prueba (59 GB de error medio frente a 77 del grado 0). Desde el grado 8 el error de prueba se dispara, aunque el de entrenamiento sigue bajando. Con 60 hogares, los grados altos se portan mucho mejor: con más ejemplos, la curva tiene menos libertad para perseguir el ruido. Es el sobreajuste del capítulo 01, ahora con un número que lo controla.

## Demasiadas variables: por qué el modelo se descontrola

Ximena hizo la prueba con sus 300 clientes: todas las variables, sus cuadrados y sus productos, 252 columnas. El resultado parece un error de cálculo:

| Modelo | Variables | R² entrenamiento | R² prueba | MAE prueba |
|---|---|---|---|---|
| Lineal | 21 | 0,492 | 0,458 | 74,3 GB |
| Polinomio de grado 2 | 252 | 0,894 | **−2,162** | 176,7 GB |

En entrenamiento, el polinomio explica casi el 90 % de la variación. En prueba, el R² es negativo: predice mucho peor que dar el promedio a todos. Con 252 coeficientes para 300 clientes, el modelo tiene casi un botón para cada cliente y los usa para pasar cerca de cada uno, ruido incluido.

> **Imagínalo así.** Con dos puntos se traza una recta exacta; con tres, una parábola exacta. Con tantos coeficientes como datos, siempre hay una curva que pasa por todos. Que pase por todos no dice nada sobre la curva verdadera: dice que tenías demasiados botones para tan pocos puntos.

Hay un segundo problema, más silencioso, y aparece incluso en la regresión lineal simple. Mira dos de sus coeficientes:

| Variable | Coeficiente en la regresión lineal |
|---|---|
| `velocidad_mbps` | +190,9 GB |
| `precio_plan` | −154,7 GB |

¿Un plan más caro hace consumir 155 GB menos? No. Las dos variables salen del plan: el de 100 Mbps cuesta US$ 20, el de 1.000 Mbps cuesta US$ 60. Dicen casi lo mismo, y cuando dos variables están tan relacionadas, el modelo puede darle mucho a una y quitarle casi lo mismo a la otra sin que la pérdida cambie. A eso se le llama **colinealidad** (*collinearity*). Con otros 300 clientes, los dos coeficientes podrían salir con otros valores, incluso con los signos al revés.

Los dos problemas tienen el mismo nombre técnico: **varianza** (*variance*). Un modelo tiene varianza alta cuando su resultado cambia mucho si se entrena con otra muestra de los mismos datos. Su contrario es el **sesgo** (*bias*): el error que comete un modelo por ser demasiado simple, incluso con datos infinitos. La recta que no puede doblarse para seguir los primeros meses tiene sesgo; el polinomio de 252 variables, varianza.

*Diagrama: **Sesgo y varianza en tres dianas.** Imagina que entrenas el mismo modelo cien veces, cada vez con otra muestra de 300 clientes, y que cada cruz es la predicción que da para un mismo cliente; el centro verde es su consumo real. A la izquierda, el modelo sin freno: en promedio apunta al centro, pero cada cruz cae lejos (poco sesgo, mucha varianza). Al centro, el modelo regularizado: las cruces quedan un poco corridas del centro, pero muy juntas (un poco de sesgo, poca varianza): en conjunto, se equivoca menos. A la derecha, un modelo demasiado frenado: todas las cruces juntas y lejos (subajuste). El capítulo 06 mide este dilema con curvas.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-diagrama-3))

La salida natural sería usar menos variables, pero ¿cuáles? Probar todas las combinaciones de 252 variables es imposible. La **regularización** (*regularization*) resuelve el problema de otra forma: deja todas las variables, pero le cobra al modelo por usar coeficientes grandes.

## Ridge: encoger los coeficientes

**Ridge** (también llamada regresión de cresta o regularización L2) cambia lo que el modelo minimiza. Ya no busca solo la pérdida más chica, sino la pérdida más una penalización por el tamaño de los coeficientes:

$$
\text{pérdida} + \lambda \sum_{j=1}^{p} b_j^2
$$

La letra $\lambda$ (lambda) es la fuerza de la penalización, otro hiperparámetro. Con $\lambda = 0$ es la regresión de siempre. Con $\lambda$ grande, cualquier coeficiente grande cuesta caro, y el modelo prefiere repartir el efecto entre varias variables y mantener todos los coeficientes chicos. Con $\lambda$ enorme, todos los coeficientes se acercan a cero y el modelo predice el promedio para todos.

> **Imagínalo así.** Piensa en cada coeficiente atado a cero con un elástico. Sin elástico ($\lambda = 0$), cada uno se va adonde mejor ajusta los datos, aunque sea lejísimos. Con un elástico firme, solo se aleja de cero un coeficiente que de verdad lo vale, y dos variables gemelas, como la velocidad y el precio, terminan tirando juntas en vez de pelearse.

Dos detalles prácticos:

- **Escalar antes.** La penalización suma los coeficientes al cuadrado, y el tamaño de un coeficiente depende de las unidades de su variable: el coeficiente de la velocidad en Mbps es mil veces más chico que en Gbps. Por eso las variables se **estandarizan** (*standardize*) antes, llevándolas a media 0 y desviación 1 con `StandardScaler`. Así la penalización trata a todas por igual. El capítulo 10 explica cómo hacerlo sin filtrar información de la prueba.
- **Elegir λ con validación cruzada.** No se elige mirando la prueba. `RidgeCV` prueba una lista de valores con **validación cruzada** (*cross-validation*) sobre los datos de entrenamiento y se queda con el mejor. La validación cruzada es el tema del capítulo 04; por ahora basta saber que reparte el entrenamiento en partes y usa cada una, por turnos, como prueba interna.

En scikit-learn el parámetro se llama `alpha`, no `lambda`, porque `lambda` es una palabra reservada de Python.

> **Laboratorio interactivo: La penalización que encoge coeficientes: mueve lambda y mira cómo cada coeficiente va a cero**
>
> Son 300 clientes y 11 variables estandarizadas: en azul las que explican el consumo, en rojo el precio (que repite a la velocidad) y en gris las que no influyen. Con ridge, sube λ y mira cómo se encogen todos a la vez. Después cambia a lasso y mira cuáles caen a cero primero. Fíjate en el error con clientes nuevos.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-lab-1

Con el polinomio de 252 variables, `RidgeCV` eligió una penalización fuerte (`alpha` = 412) y el R² en prueba pasó de −2,162 a 0,311. Es un rescate enorme, pero todavía queda por debajo de la regresión lineal simple (0,458): ridge achica los 252 coeficientes, pero no se libra de ninguno, y la mayoría eran ruido.

## Lasso: apagar variables, y la red elástica

**Lasso** (*Least Absolute Shrinkage and Selection Operator*, operador de selección y contracción por mínimo absoluto, o regularización L1) cambia el cuadrado por el valor absoluto:

$$
\text{pérdida} + \lambda \sum_{j=1}^{p} |b_j|
$$

El cambio parece menor y tiene una consecuencia grande: lasso lleva muchos coeficientes a **cero exacto**. Un coeficiente en cero es una variable que el modelo dejó de usar. Lasso, entonces, regulariza y además **selecciona variables** (*feature selection*).

> **Imagínalo así.** Ridge es un impuesto proporcional al cuadrado de lo que ganas: todos pagan, nadie queda en cero, y los que ganan mucho pagan muchísimo. Lasso es una cuota fija por cada peso: a los que ganan poco no les conviene seguir en el negocio y cierran. Las variables que aportan poco, cierran.

La razón geométrica se ve mejor en un dibujo con solo dos coeficientes.

*Diagrama: **Por qué lasso deja coeficientes en cero y ridge no.** En cada plano, el eje horizontal es el coeficiente de la velocidad y el vertical, el del precio. El punto rojo de la derecha es la solución sin freno, y las elipses a su alrededor son combinaciones de coeficientes con la misma pérdida: cuanto más lejos del punto, más pérdida. La regularización obliga a quedarse dentro de la figura azul. Ridge la convierte en un círculo, y la primera elipse que lo toca lo hace en un punto cualquiera del borde, con los dos coeficientes distintos de cero. Lasso la convierte en un rombo con esquinas sobre los ejes, y la elipse casi siempre toca primero una esquina: allí el coeficiente del precio vale exactamente cero.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-diagrama-2))

Los resultados de Ximena con lasso:

| Modelo | R² prueba | MAE prueba | Coeficientes en cero |
|---|---|---|---|
| Polinomio de grado 2 + lasso (`alpha` = 5,6) | 0,433 | 75,9 GB | 205 de 252 |
| Lineal + lasso (`alpha` = 2,9) | 0,451 | 74,5 GB | 13 de 21 |

Con el polinomio, lasso se quedó con 47 de las 252 variables y llevó el R² de −2,162 a 0,433. Con las variables lineales, apagó 13 de 21: `precio_plan` (repetía a la velocidad), la región, el contrato, el método de pago, las caídas, las llamadas, el uso de la app y las facturas tarde. Se quedaron las personas del hogar, el tipo de cliente, la velocidad, la antigüedad y cuatro más con coeficientes chicos. Es casi exactamente la receta que esconde el generador: el consumo depende de quién vive en la casa, del plan y de cuánto tiempo lleva el cliente, no de cómo paga. El error es prácticamente el de la regresión lineal completa con la mitad de las variables, y un modelo con menos variables es más fácil de explicar y de mantener.

Lasso tiene un defecto: entre dos variables muy parecidas, se queda con una casi al azar y apaga la otra. La **red elástica** (*elastic net*) combina las dos penalizaciones, con un parámetro que dice cuánto de cada una (`l1_ratio` en scikit-learn: 1 es lasso puro, 0 es ridge puro). Con variables gemelas, tiende a conservarlas juntas y a la vez apaga las inútiles. Es una buena opción por omisión cuando hay muchas variables y no se sabe cuáles importan.

> **Un caso real.** En genómica es común medir la actividad de 20.000 genes en unos pocos cientos de pacientes: muchas más variables que casos. Una regresión común no tiene solución única en esas condiciones, y fue justamente ese tipo de problemas el que hizo popular a lasso después de que Robert Tibshirani la publicara en 1996. Además de predecir, la lista de genes con coeficiente distinto de cero les dice a los investigadores dónde mirar. La advertencia que se repite en ese campo vale también para Retención: que lasso elija una variable no prueba que cause el resultado, y con otra muestra podría elegir otra parecida.

### Práctica (en la terminal): Regulariza el modelo de consumo en tu computadora

Vas a entrenar los cinco modelos del capítulo con los mismos 300 clientes y compararlos en 5.000. Necesitas el entorno y los datos del capítulo 01.

1. Entra a la carpeta del curso y activa el entorno:

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

2. Guarda este programa como `regularizar.py`:

```
"""Predecir el consumo con 300 clientes: regresión lineal, polinomio, ridge y lasso."""
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LassoCV, LinearRegression, RidgeCV
from sklearn.metrics import mean_absolute_error, r2_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, PolynomialFeatures, StandardScaler

df = pd.read_csv("datos/clientes.csv")
NUM = ["antiguedad_meses", "personas_hogar", "velocidad_mbps", "precio_plan", "servicios_extra",
       "velocidad_pct", "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "dia_facturacion"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
ent, pru = train_test_split(df, train_size=300, test_size=5000, random_state=42)

def prep():
    return ColumnTransformer([("num", StandardScaler(), NUM),
                              ("cat", OneHotEncoder(drop="first", sparse_output=False), CAT)])

def poli():
    return [PolynomialFeatures(2, include_bias=False), StandardScaler()]

modelos = {
    "Lineal": make_pipeline(prep(), LinearRegression()),
    "Polinomio sin freno": make_pipeline(prep(), *poli(), LinearRegression()),
    "Polinomio + ridge": make_pipeline(prep(), *poli(), RidgeCV(alphas=np.logspace(-2, 4, 40))),
    "Polinomio + lasso": make_pipeline(prep(), *poli(), LassoCV(cv=5, random_state=42, max_iter=50000)),
    "Lineal + lasso": make_pipeline(prep(), LassoCV(cv=5, random_state=42)),
}
media = ent.consumo_gb.mean()
print(f"{'Predecir la media':<22} MAE prueba {mean_absolute_error(pru.consumo_gb, [media] * len(pru)):6.1f} GB")
for nombre, m in modelos.items():
    m.fit(ent, ent.consumo_gb)
    coef = m[-1].coef_
    extra = f" | alfa {m[-1].alpha_:.1f}" if hasattr(m[-1], "alpha_") else ""
    print(f"{nombre:<22} MAE prueba {mean_absolute_error(pru.consumo_gb, m.predict(pru)):6.1f} GB"
          f" | R2 entrenamiento {r2_score(ent.consumo_gb, m.predict(ent)):6.3f}"
          f" | R2 prueba {r2_score(pru.consumo_gb, m.predict(pru)):6.3f}"
          f" | coeficientes en cero {(coef == 0).sum()} de {coef.size}{extra}")

nombres = modelos["Lineal"][0].get_feature_names_out()
tabla = pd.DataFrame({"lineal": modelos["Lineal"][-1].coef_,
                      "lasso": modelos["Lineal + lasso"][-1].coef_}, index=nombres).round(1)
print(tabla.loc[["num__velocidad_mbps", "num__precio_plan", "num__personas_hogar",
                 "cat__tipo_cliente_negocio", "num__dia_facturacion", "cat__region_Sur"]])
```

3. Córrelo:

```
# Windows
python regularizar.py

# macOS y Linux
python3 regularizar.py
```

4. Cambia `PolynomialFeatures(2, ...)` por `PolynomialFeatures(3, ...)` en la función `poli` y vuelve a correrlo. Después cambia `train_size=300` por `train_size=3000`.

**Qué observar:** con 300 clientes, la regresión lineal da un R² de 0,458 en prueba; el polinomio sin freno, 0,894 en entrenamiento y −2,162 en prueba; ridge lo rescata a 0,311 y lasso a 0,433 con 205 coeficientes en cero. La tabla final muestra la colinealidad: en la lineal, la velocidad suma 190,9 GB y el precio resta 154,7; lasso deja el precio en cero y le da a la velocidad un valor razonable. Con grado 3 hay 2.023 variables para 300 clientes: el polinomio sin freno da un R² de 1,000 en entrenamiento (pasa por todos los puntos) y sigue siendo peor que el promedio en prueba, y lasso apaga 1.929 de las 2.023. Con 3.000 clientes para entrenar y grado 2, el polinomio sin freno ya no se descontrola (R² 0,535 en prueba, mejor que la lineal) y lasso llega a 0,563: más datos y más regularización son dos remedios para la misma enfermedad. Los decimales pueden variar un poco con otras versiones de scikit-learn.

> **Laboratorio interactivo: Ridge y lasso con scikit-learn en tu navegador**
>
> Elige un ejemplo y lee primero el resultado guardado. Después pulsa «Cargar Python con scikit-learn»: se descargan unos 40 MB, se generan los 20.000 clientes con la semilla del curso y puedes editar y ejecutar el código. Prueba otros valores de `alphas`, quita variables de la lista o cambia el grado del polinomio.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-lab-3

> **En la práctica.** **La lista de cambio de plan.** Ximena entregó el modelo lineal con lasso: ocho variables, un error medio de 74,5 GB y una tabla que Fernando entendió sin explicación, porque cada coeficiente se lee como «tantos GB más por cada persona en el hogar». Con él calculó el consumo esperado de cada cliente del plan Básico y marcó a los que pasarían de 320 GB el próximo mes. Marisol propuso no llamarlos con un descuento, sino con una oferta de cambio de plan, que cuesta menos. Fernando hizo la pregunta que lleva al capítulo siguiente: «Esto me dice quién consume mucho. ¿Pero quién se va a ir?».

## La idea clave

La regresión lineal predice un número como una suma ponderada de variables, y aprende sus coeficientes minimizando una función de pérdida, con una fórmula o con descenso de gradiente. Con variables polinómicas e interacciones puede dibujar curvas, pero cada variable agregada es un botón más para memorizar el ruido: con muchas variables para pocos datos, o con variables gemelas, los coeficientes se descontrolan (varianza alta). La regularización le cobra al modelo por usar coeficientes grandes: ridge los encoge a todos y lasso apaga los que no sirven. Se cambia un poco de sesgo por mucha menos varianza, y la fuerza de la penalización se elige con validación cruzada, nunca mirando la prueba.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre usar la regresión para inferir y para predecir?**
  Respuesta: Para inferir importa si el efecto de cada variable es real (intervalos, pruebas, supuestos); para predecir importa cuánto acierta con datos que el modelo no vio.
- **¿Por qué el error cuadrático medio eleva los errores al cuadrado?**
  Respuesta: Para que los errores por arriba y por abajo no se cancelen al sumarlos, y para castigar más los errores grandes.
- **¿Qué pasa en el descenso de gradiente si la tasa de aprendizaje es demasiado grande?**
  Respuesta: Los pasos saltan por encima del mínimo, de una ladera a la otra, y la pérdida no baja o crece.
- **Un modelo tiene R² de 0,89 en entrenamiento y −2,16 en prueba. ¿Qué le pasa y qué harías?**
  Respuesta: Sobreajuste por varianza alta: demasiadas variables para pocos datos. Regularizar (ridge o lasso con validación cruzada), quitar variables o conseguir más datos.
- **¿Por qué hay que estandarizar las variables antes de ridge o lasso?**
  Respuesta: Porque la penalización depende del tamaño de los coeficientes, y ese tamaño depende de las unidades de cada variable. Estandarizadas, la penalización las trata a todas por igual.
- **¿Qué ventaja tiene lasso sobre ridge, y qué ventaja tiene la red elástica sobre lasso?**
  Respuesta: Lasso lleva coeficientes a cero exacto y selecciona variables; la red elástica, además, tiende a conservar juntas las variables muy parecidas en vez de elegir una al azar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el descenso de gradiente estocástico y por qué se usa con muchos datos?
   Pista: busca «stochastic gradient descent mini-batch».
2. ¿Qué es el factor de inflación de la varianza (VIF) y cómo se usa para detectar colinealidad?
3. ¿Qué es la regresión de cuantiles y cuándo conviene predecir la mediana en vez del promedio?
   Pista: busca «quantile regression scikit-learn».
4. ¿Por qué la regularización L2 se puede ver como poner una distribución «a priori» sobre los coeficientes?
   Pista: busca «ridge regression Bayesian prior».
5. ¿Qué es la regresión de Huber y por qué es menos sensible a los valores atípicos?
   Pista: busca «HuberRegressor».

## Para saber más

### Para saber más

- [Linear Models en scikit-learn](https://scikit-learn.org/stable/modules/linear_model.html) · la guía oficial de mínimos cuadrados, ridge, lasso y red elástica, en inglés
- [Plot Ridge coefficients as a function of the regularization](https://scikit-learn.org/stable/auto_examples/linear_model/plot_ridge_path.html) · el camino de los coeficientes de ridge en scikit-learn, como en el laboratorio, en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · su capítulo 6 trata la regularización con ejemplos en Python, en inglés
- [Gradient descent, how neural networks learn](https://www.3blue1brown.com/lessons/gradient-descent) · la explicación visual de 3Blue1Brown, en inglés
