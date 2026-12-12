---
titulo: "Clasificación: logística, k vecinos y Bayes ingenuo"
curso: "Aprendizaje automático"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Clasificación: logística, k vecinos y Bayes ingenuo

*Clasificar es decidir de qué lado de una frontera cae cada caso. Este capítulo presenta tres clasificadores clásicos, la regresión logística, k vecinos más cercanos y Bayes ingenuo, muestra la frontera que dibuja cada uno, cómo se pasa a más de dos clases y por qué, cuando pocos clientes cancelan, el modelo con más aciertos puede ser el que menos sirve.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html.

## Qué es una frontera de decisión

«Esto me dice quién consume mucho. ¿Pero quién se va a ir?». La pregunta de Fernando cambia el tipo de problema. Ya no se predice un número, sino una de dos clases: cancela o se queda. Es una **clasificación** (*classification*), y es el corazón del proyecto de Retención.

> **Imagínalo así.** En una fiesta, alguien te pide separar a los invitados en dos grupos: los que van a bailar y los que no. No conoces a nadie, pero miras su edad y qué tan cerca están de la pista. Podrías trazar una línea en el piso: «de aquí para allá, bailan». Podrías, en cambio, mirar a cada persona y preguntarte con quién está conversando. O podrías calcular, por cada rasgo, qué tan típico es de los bailarines. Son tres maneras de separar, y cada una traza una línea distinta en el piso.

Si cada cliente se dibuja como un punto en un plano, con una variable en cada eje, un clasificador divide el plano en dos zonas: la de los clientes que predice como «cancela» y la de los que predice como «se queda». La línea que separa las zonas es la **frontera de decisión** (*decision boundary*). Con dos variables es una línea en un plano; con quince, una superficie en un espacio de quince dimensiones que nadie puede dibujar, pero que funciona igual.

Cada familia de modelos tiene su manera de trazar fronteras, y esa manera es su sello. Algunos solo saben trazar rectas; otros siguen cualquier forma que tengan los datos, incluso la forma del ruido. Elegir un clasificador es, en buena parte, elegir qué formas de frontera le permites.

> **Laboratorio interactivo: Pon puntos en el plano con el ratón y mira cómo clasifica cada modelo**
>
> Los tres planos muestran los mismos puntos y la zona que cada modelo marca como «cancela». Agrega puntos con un clic (o tocando) y mira cómo se mueven las tres fronteras. Prueba los ejemplos «Una isla» y «Cuatro esquinas», y después baja k a 1.
>
> Haz clic (o toca) en cualquiera de los tres planos para agregar un punto; mantén pulsada la tecla Mayúsculas para agregar de la otra clase. Un clic sobre un punto lo borra.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-lab-2

Una advertencia antes de seguir: en el laboratorio, el porcentaje de aciertos se mide sobre los mismos puntos con que aprendió cada modelo. Con k = 1, k vecinos acierta siempre el 100 %, y ya sabes desde el capítulo 01 que eso no prueba nada. En el resto del capítulo, todas las cifras son en los 5.000 clientes de prueba.

## Regresión logística: probabilidades en lugar de números

Ximena empieza por lo que ya conoce. ¿Por qué no usar la regresión lineal del capítulo 02, con la etiqueta 1 para los que cancelan y 0 para los que no? Porque una suma ponderada puede dar cualquier número: −0,4, 1,7, 12. Una probabilidad tiene que quedar entre 0 y 1.

La **regresión logística** (*logistic regression*) resuelve eso en dos pasos. Primero calcula un **puntaje** (*score*) con una suma ponderada, igual que la regresión lineal:

$$
z = b_0 + b_1 x_1 + b_2 x_2 + \dots + b_p x_p
$$

Después pasa ese puntaje por la **función sigmoide** (*sigmoid*, también llamada función logística), que convierte cualquier número en uno entre 0 y 1:

$$
p = \frac{1}{1 + e^{-z}}
$$

Un puntaje muy negativo da una probabilidad cercana a 0; un puntaje 0 da exactamente 0,5; uno muy positivo, cercana a 1. A pesar del nombre, la regresión logística es un clasificador: predice la probabilidad de una clase.

> **Imagínalo así.** La sigmoide funciona como un regulador de luz con tope. Puedes girar la perilla todo lo que quieras hacia un lado o hacia el otro, pero la luz nunca baja de apagada ni sube de su máximo. En el medio, cada vuelta cambia mucho la luz; en los extremos, casi nada.

*Diagrama: **De las variables a la decisión en la regresión logística.** Se lee de izquierda a derecha. Las variables de un cliente (naranja) entran a una suma ponderada que da un puntaje (azul), que puede ser cualquier número. La sigmoide convierte el puntaje en una probabilidad: en el gráfico, un puntaje de +0,9 se vuelve 0,71. Por último, el umbral (rojo) convierte la probabilidad en una decisión: si es mayor o igual, Marisol llama. Lo que se aprende de los datos son los coeficientes del paso 2; la sigmoide es siempre la misma, y el umbral lo elige el negocio.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-diagrama-1))

La frontera de decisión de la logística es el lugar donde la probabilidad vale exactamente el umbral. Con el umbral de 0,5, es donde el puntaje vale 0, y como el puntaje es una suma ponderada, esa frontera es una **recta** (con más variables, un plano). Esa es su fuerza y su límite: es estable, rápida y fácil de explicar, pero no puede dibujar una isla.

Para entrenar, la logística no usa el error cuadrático, sino la **pérdida logarítmica** o **entropía cruzada** (*log loss*, *cross-entropy*): castiga muy fuerte decir «probabilidad 0,02» a un cliente que sí canceló. No hay fórmula para los coeficientes, así que se buscan con métodos como el descenso de gradiente del capítulo 02.

Los coeficientes se leen de una forma particular. La logística trabaja con **chances** (*odds*): la probabilidad de cancelar dividida por la de quedarse. Si la probabilidad es 0,2, las chances son 0,2/0,8 = 0,25, «una a cuatro». El puntaje $z$ es el logaritmo de las chances, y cada coeficiente dice cuánto cambia ese logaritmo. En el modelo de Ximena, pasar de contrato mensual a anual resta 1,05 al puntaje; como $e^{-1{,}05} \approx 0{,}35$, las chances de cancelar de un cliente anual son cerca de un tercio de las de uno mensual con todo lo demás igual. Los coeficientes más grandes, con las variables numéricas escaladas:

| Variable | Coeficiente | Lectura |
|---|---|---|
| `contrato` anual | −1,02 | El contrato anual protege mucho |
| `antiguedad_meses` | −0,60 | Los clientes nuevos se van más |
| `tipo_cliente` negocio | −0,57 | Los negocios se van menos que los hogares |
| `metodo_pago` débito | −0,56 | El débito automático retiene |
| `region` Sur | +0,41 | En el Sur se va más gente (las otras regiones, cerca de −0,47) |
| `uso_app_30d` | −0,38 | Quien usa la app está más comprometido |
| `reclamos_90d` | +0,34 | La intuición de Fernando, confirmada |

Para medir qué tan bien ordena a los clientes, sin depender del umbral, Ximena usa el **AUC** (*Area Under the ROC Curve*, área bajo la curva ROC): la probabilidad de que el modelo le dé más puntaje a un cliente que cancela que a uno que se queda, tomados al azar. 0,5 es tirar una moneda y 1 es perfecto. La logística llega a **0,798**. El capítulo 05 explica de dónde sale el nombre y cómo se dibuja la curva.

## k vecinos más cercanos: decidir por parecido

El segundo clasificador no aprende ninguna fórmula. **k vecinos más cercanos** (*k-nearest neighbors*, k-NN) guarda a todos los clientes de entrenamiento y, cuando llega uno nuevo, busca los k más parecidos y deja que voten. Si 4 de sus 15 vecinos cancelaron, la probabilidad es 4/15 = 0,27.

> **Imagínalo así.** Te mudas a un barrio nuevo y no sabes si conviene comprar paraguas. Miras qué hacen tus vecinos. Si miras solo al de al lado, puede que justo sea un excéntrico. Si miras a los quince más cercanos, te haces una idea más confiable. Si miras a toda la ciudad, ya no estás mirando tu barrio.

*Diagrama: **Cómo decide k vecinos.** La estrella verde es un cliente nuevo; los triángulos rojos son clientes que cancelaron y los círculos grises, clientes que se quedaron. Los tres círculos verdes marcan a sus vecinos para k = 1, 5 y 15. A la derecha, el voto de cada grupo: con k = 1, su único vecino canceló y la predicción es «cancela»; con k = 5 cancelan 2 de 5, y con k = 15, 4 de 15: los dos dicen «se queda». El mismo cliente, tres respuestas: k es la decisión más importante de este modelo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-diagrama-2))

Tres cosas hay que saber de k vecinos:

- **k controla la complejidad.** Con k = 1, el modelo copia la respuesta del cliente más parecido: memoriza. En los datos de Ximena acierta el 100 % en entrenamiento y en prueba ordena casi al azar (AUC 0,583). Con k = 51, el AUC sube a 0,776, y con k = 101, a 0,781. Un k más grande suaviza la frontera: menos varianza, más sesgo. Es el mismo dilema del capítulo 02 con otro botón.
- **La distancia depende de las unidades.** «Parecido» se mide con una distancia, normalmente la **distancia euclidiana** (*Euclidean distance*), la de la regla. Si la antigüedad va de 1 a 96 y la velocidad entregada de 55 a 100, una diferencia de 20 meses pesa más que una de 20 puntos de velocidad solo por las unidades. Por eso, con k vecinos, escalar las variables no es opcional.
- **Es perezoso.** No hay entrenamiento: todo el trabajo ocurre al predecir, comparando con los 15.000 clientes guardados. Se le llama **aprendizaje perezoso** (*lazy learning*). Con 150.000 clientes y muchas variables, predecir puede ser lento.

## Bayes ingenuo: probabilidades que se multiplican

El tercer clasificador viene de la teoría de la probabilidad. **Bayes ingenuo** (*naive Bayes*) se pregunta, para cada rasgo del cliente, qué tan común es entre los que cancelan comparado con los que se quedan, y combina esas comparaciones multiplicándolas.

> **Imagínalo así.** Un médico sabe que cierta enfermedad es rara: la tiene una persona de cada cien. Un paciente llega con fiebre, que es tres veces más común entre los enfermos que entre los sanos, y con dolor de cabeza, dos veces más común. El médico no descarta la enfermedad por rara ni la confirma por los síntomas: parte de lo raro que es y ajusta con cada síntoma, uno por uno. Eso es razonar con el teorema de Bayes.

El punto de partida es la proporción de base: de los 20.000 clientes, 2.747 cancelan y 17.253 se quedan, una chance de 1 a 6,3. Después, cada rasgo multiplica esa chance por su **razón de verosimilitud** (*likelihood ratio*): cuánto más frecuente es el rasgo entre los que cancelan que entre los que se quedan.

*Diagrama: **Bayes ingenuo, paso a paso, para un cliente.** El cliente tiene contrato mensual, dos o más reclamos y una promoción que vence en los próximos 60 días. Se parte de la chance de base (0,159). El contrato mensual aparece en el 80,1 % de los que cancelan y en el 55,5 % de los que se quedan: multiplica por 1,44. Los reclamos, por 2,15; la promoción que vence, por 3,41. La chance final es 1,68 a 1, una probabilidad de 63 %. Abajo, lo «ingenuo»: el cálculo supone que los rasgos son independientes entre sí. En los datos hay 104 clientes con los tres rasgos y canceló el 68,3 %: esta vez, la suposición casi no se nota.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-diagrama-3))

La palabra **ingenuo** (*naive*) se refiere a esa suposición: que, dentro de cada clase, los rasgos no tienen nada que ver entre sí. Casi nunca es cierto: los reclamos y las llamadas a soporte van juntos, y el modelo cuenta dos veces la misma evidencia. Sorprende lo bien que funciona igual, y es rapidísimo: entrenar es contar.

Para las variables numéricas, como la antigüedad, Bayes ingenuo **gaussiano** (*Gaussian naive Bayes*) supone que en cada clase siguen una campana de Gauss y compara qué tan alta está cada campana en el valor del cliente. La teoría de esas campanas y del teorema de Bayes está en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html).

Con las 15 variables, `GaussianNB` llega a un AUC de **0,770**, algo por debajo de la logística. Su rasgo más visible está en las probabilidades: como multiplica evidencia repetida, son demasiado extremas. Con el umbral de 0,5 marca a 919 clientes de 5.000, y a 456 les da más de 0,9. Ordena razonablemente, pero sus porcentajes no se toman al pie de la letra; el capítulo 05 muestra cómo **calibrarlos** (*calibration*).

> **Laboratorio interactivo: Fronteras de decisión que se mueven: cambia el modelo y k, y mira la frontera sobre los puntos**
>
> Son 400 clientes reales de contrato mensual con dos variables: antigüedad y velocidad entregada. Cambia de modelo, mueve k y activa «Pesar más a los que cancelan». Las tarjetas miden cada frontera en otros 2.000 clientes. Después apaga «Escalar las variables» con k vecinos y mira qué le pasa a la frontera.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-lab-1

Con estas dos variables y el umbral de 0,5, los tres modelos casi no marcan a nadie: en ninguna zona del plano la mayoría cancela. No es un error del laboratorio; es el problema de la última sección de este capítulo.

## Más de dos clases: uno contra todos y *softmax*

Marisol anota en cada llamada de baja el motivo que da el cliente: precio, calidad del servicio, una oferta de la competencia o una mudanza. Si Retención quisiera predecir el motivo, para preparar la oferta correcta antes de llamar, el problema tendría cuatro clases. Es una **clasificación multiclase** (*multiclass classification*).

k vecinos y Bayes ingenuo la resuelven sin cambios: los vecinos votan entre cuatro opciones, y Bayes calcula una chance por clase. La logística necesita una de dos adaptaciones:

- **Uno contra todos** (*one-vs-rest*, OvR): se entrenan cuatro modelos binarios, «precio o no», «calidad o no», «competencia o no», «mudanza o no», y gana el que da la probabilidad más alta. Funciona con cualquier clasificador binario; en scikit-learn, `OneVsRestClassifier`.
- **Softmax** (o regresión logística **multinomial**, *multinomial logistic regression*): un solo modelo calcula un puntaje para cada clase y la función *softmax* los convierte en probabilidades que suman 1:

$$
p_k = \frac{e^{z_k}}{\sum_j e^{z_j}}
$$

Si los puntajes de un cliente son 2,0 para precio, 1,0 para competencia, 0,5 para calidad y −1,0 para mudanza, las probabilidades quedan en 61 %, 22 %, 14 % y 3 %. La exponencial agranda las diferencias, y la división hace que todo sume 100 %. En scikit-learn, `LogisticRegression` usa softmax por omisión cuando la etiqueta tiene más de dos clases. La misma función es la última capa de casi todas las redes neuronales que clasifican, como verás en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html).

## Clases desbalanceadas: pocos clientes cancelan

Ximena junta los resultados de los tres modelos en los 5.000 clientes de prueba, con el umbral de 0,5:

| Modelo | AUC | Exactitud | Exhaustividad | Clientes marcados |
|---|---|---|---|---|
| Línea base: nadie cancela | 0,500 | 86,3 % | 0 % | 0 |
| Regresión logística | 0,798 | **87,1 %** | 16,2 % | 180 |
| k vecinos (k = 51) | 0,776 | 86,6 % | 5,1 % | 55 |
| Bayes ingenuo | 0,770 | 81,6 % | **49,8 %** | 919 |

La **exactitud** (*accuracy*) es la proporción de aciertos. La **exhaustividad** (*recall*, también sensibilidad) es la proporción de los que cancelan que el modelo encuentra: de los 687 que cancelan en la prueba, ¿a cuántos marca? Mira las dos columnas a la vez. El modelo con más exactitud, la logística, encuentra a uno de cada seis que se van. El de menos exactitud, Bayes ingenuo, encuentra a la mitad. Y la línea base, que no sirve para nada, tiene casi la misma exactitud que el mejor.

> **Imagínalo así.** Un detector de incendios que nunca suena acierta 364 días al año: solo se equivoca el día del incendio. Si lo juzgas por su porcentaje de aciertos, es excelente. Si lo juzgas por lo que tiene que hacer, es inútil. Con eventos raros, acertar en lo común es fácil; lo difícil es lo raro.

Esto pasa cuando las clases están **desbalanceadas** (*imbalanced classes*): una es mucho más frecuente que la otra. Solo el 13,7 % cancela, así que decir «se queda» casi siempre es acertar, y un modelo entrenado para acertar lo más posible aprende a decirlo casi siempre. Con el umbral de 0,5, solo marca a quien tiene más chances de irse que de quedarse, y con estos datos son muy pocos.

Hay tres remedios, y no son excluyentes:

- **Mover el umbral.** El modelo ya ordena a los clientes (eso es lo que mide el AUC); el umbral decide a partir de dónde se llama. Con el umbral en 0,243, la logística encuentra al 51,1 % de los que se van, marcando a 882 clientes. ¿Por qué 0,243? Porque con los costos de Retención es el que da más ganancia; el capítulo 05 hace la cuenta.
- **Pesar las clases.** Se le dice al modelo que equivocarse con un cliente que cancela cuesta más que con uno que se queda. En scikit-learn, `class_weight="balanced"` pesa cada clase en proporción inversa a su frecuencia. La logística con pesos encuentra al 73,7 % de los que se van, a cambio de marcar a 1.698 clientes y bajar la exactitud a 72,5 %.
- **Remuestrear** (*resampling*): entrenar con más copias de los que cancelan o con menos de los que se quedan. Tiene un efecto parecido a pesar, con el riesgo de que las copias se cuelen en la validación si se hace antes de partir los datos.

Ninguno de los tres cambia el AUC de la logística (0,798 en los tres casos): el orden de los clientes es el mismo. Lo que cambia es dónde se corta la lista, y con eso, el reparto entre los dos errores posibles: llamar a quien se iba a quedar, o no llamar a quien se va.

> **Un caso real.** Un conjunto de datos público muy usado para practicar es el de transacciones con tarjeta de crédito de un banco europeo durante dos días de septiembre de 2013, publicado por un grupo de investigación de la Universidad Libre de Bruselas: 284.807 transacciones, de las cuales 492 son fraudes, el 0,17 %. Un modelo que declara todo legítimo tiene una exactitud del 99,83 %. Por eso, en detección de fraude, nadie reporta la exactitud: se habla de cuántos fraudes se detectan y de cuántas alarmas falsas se generan por cada uno, que es lo que de verdad le cuesta a un banco.

### Práctica (en la terminal): Compara los tres clasificadores en tu computadora

Vas a entrenar los tres modelos del capítulo y la logística con pesos, y a medirlos en los 5.000 clientes de prueba. Necesitas el entorno y los datos del capítulo 01.

1. Entra a la carpeta del curso y activa el entorno:

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

2. Guarda este programa como `clasificar.py`:

```
"""Tres clasificadores frente a la línea base, con exactitud y exhaustividad."""
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.dummy import DummyClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, recall_score, roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import KNeighborsClassifier
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

df = pd.read_csv("datos/clientes.csv")
NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)

def prep():
    return ColumnTransformer([("num", StandardScaler(), NUM),
                              ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), CAT)])

modelos = {
    "Línea base (nadie cancela)": DummyClassifier(strategy="most_frequent"),
    "Regresión logística": LogisticRegression(max_iter=1000),
    "k vecinos (k = 51)": KNeighborsClassifier(n_neighbors=51),
    "Bayes ingenuo": GaussianNB(),
    "Logística con pesos": LogisticRegression(max_iter=1000, class_weight="balanced"),
}
print(f"Prueba: {len(pru)} clientes, {pru.cancela.sum()} cancelan\n")
for nombre, clf in modelos.items():
    modelo = make_pipeline(prep(), clf).fit(ent, ent.cancela)
    prob = modelo.predict_proba(pru)[:, 1]
    pred = (prob >= 0.5).astype(int)
    print(f"{nombre:<28} AUC {roc_auc_score(pru.cancela, prob):.3f} | exactitud {accuracy_score(pru.cancela, pred):6.1%}"
          f" | exhaustividad {recall_score(pru.cancela, pred):6.1%} | marca a {pred.sum():>4}")

logistica = make_pipeline(prep(), LogisticRegression(max_iter=1000)).fit(ent, ent.cancela)
coef = pd.Series(logistica[-1].coef_[0], index=logistica[0].get_feature_names_out())
print("\nLos 6 coeficientes más grandes de la logística:")
print(coef.round(2).sort_values(key=abs, ascending=False).head(6).to_string())
```

3. Córrelo:

```
# Windows
python clasificar.py

# macOS y Linux
python3 clasificar.py
```

4. Cambia `n_neighbors=51` por 1 y después por 151, y vuelve a correrlo. Después quita `StandardScaler()` de la función `prep` (cámbialo por `"passthrough"`) y compara k vecinos.

**Qué observar:** la línea base tiene 86,3 % de exactitud y no encuentra a nadie. La logística tiene la mejor exactitud (87,1 %) y el mejor AUC (0,798), pero solo encuentra al 16,2 % de los que se van; con pesos encuentra al 73,7 % y la exactitud baja a 72,5 %, con el mismo AUC. Con k = 1 el AUC de k vecinos cae a 0,583: memoriza. Sin escalar, el AUC de k vecinos baja de 0,776 a 0,694 (la etiqueta de la fila sigue diciendo k = 51 aunque cambies el valor), porque `consumo_gb`, que llega a más de 1.000, domina todas las distancias. Los coeficientes de la logística confirman lo que intuía Fernando y agregan lo que no veía: el contrato y la antigüedad pesan más que los reclamos. Los decimales pueden variar un poco con otras versiones de scikit-learn.

> **Laboratorio interactivo: Entrena los tres clasificadores con scikit-learn en tu navegador**
>
> Lee el resultado guardado de cada ejemplo y, si quieres ejecutarlo, pulsa «Cargar Python con scikit-learn» (unos 40 MB): se generan los 20.000 clientes con la semilla del curso. Prueba otros valores de k, cambia el umbral en el último ejemplo o agrega `class_weight="balanced"` a Bayes ingenuo y mira qué pasa.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-lab-3

> **En la práctica.** **La reunión de los dos errores.** Ximena llevó la tabla a Fernando y a Marisol. Fernando quería el modelo con 87,1 % de aciertos; Marisol hizo la cuenta al revés: con esa lista llamaría a 180 de cada 5.000 clientes y dejaría ir a cinco de cada seis. La logística con pesos le gustó más, hasta que Ximena tradujo los 1.698 marcados a la empresa entera: más de 50.000 llamadas al mes para doce agentes. Acordaron que el umbral no lo iba a elegir ni el modelo ni la costumbre del 0,5, sino el costo de cada error y la capacidad del equipo. Antes de eso, Joaquín tenía que responder una pregunta incómoda: si `gestion_retencion` y `dias_sin_pago` podían usarse. Esa conversación abre el capítulo 04.

## La idea clave

Un clasificador divide el espacio de las variables en zonas, y la línea entre ellas es su frontera de decisión. La regresión logística convierte una suma ponderada en una probabilidad con la sigmoide y traza fronteras rectas; k vecinos decide por el voto de los casos más parecidos y traza fronteras que siguen a los datos, más suaves cuanto más grande es k; Bayes ingenuo multiplica la evidencia de cada rasgo como si fueran independientes y traza curvas. Con más de dos clases se usa uno contra todos o softmax. Cuando una clase es rara, la exactitud engaña: hay que mirar cuántos de la clase rara encuentra el modelo y mover el umbral o pesar las clases según lo que cuesta cada error.

## Pruébate

### Pruébate

- **¿Por qué no sirve la regresión lineal para predecir una probabilidad?**
  Respuesta: Porque una suma ponderada puede dar cualquier número, incluso negativos o mayores que 1. La logística pasa esa suma por la sigmoide, que la deja entre 0 y 1.
- **¿Qué forma tiene la frontera de decisión de la regresión logística y por qué?**
  Respuesta: Una recta (o un plano con más variables), porque la frontera está donde el puntaje, que es una suma ponderada, vale un valor fijo.
- **En k vecinos, ¿qué pasa con k = 1 y con un k enorme?**
  Respuesta: Con k = 1 memoriza (sobreajuste: acierta todo en entrenamiento y generaliza mal); con un k enorme vota casi toda la base y predice lo mismo para todos (subajuste).
- **¿Por qué hay que escalar las variables antes de usar k vecinos?**
  Respuesta: Porque la distancia suma diferencias en las unidades de cada variable, y la de mayor rango dominaría la decisión solo por sus unidades.
- **¿Qué tiene de «ingenuo» Bayes ingenuo y qué consecuencia tiene?**
  Respuesta: Supone que los rasgos son independientes dentro de cada clase; cuando no lo son, cuenta la misma evidencia varias veces y sus probabilidades se vuelven demasiado extremas.
- **Un modelo de cancelación tiene 87 % de exactitud. ¿Por qué no basta para saber si sirve?**
  Respuesta: Porque si cancela el 13,7 %, decir que nadie cancela ya da 86,3 %. Hay que mirar cuántos de los que cancelan encuentra (exhaustividad) y a cuántos marca de más.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «maldición de la dimensionalidad» y por qué afecta tanto a k vecinos?
   Pista: busca «curse of dimensionality nearest neighbors».
2. ¿Qué es SMOTE y en qué se diferencia de copiar al azar los casos de la clase rara?
   Pista: busca «SMOTE imbalanced-learn».
3. ¿Por qué Bayes ingenuo se hizo famoso como filtro de correo basura a fines de los años noventa?
   Pista: busca «A Plan for Spam» de Paul Graham.
4. ¿Qué otras distancias se usan en k vecinos, como la de Manhattan o la del coseno, y cuándo conviene cada una?
5. ¿Qué es el análisis discriminante lineal (LDA) y en qué se parece a la regresión logística?
   Pista: busca «LinearDiscriminantAnalysis scikit-learn».

## Para saber más

### Para saber más

- [Classifier comparison](https://scikit-learn.org/stable/auto_examples/classification/plot_classifier_comparison.html) · las fronteras de diez clasificadores de scikit-learn sobre los mismos datos, en inglés
- [Logistic regression en scikit-learn](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression) · la guía oficial, con regularización y multiclase, en inglés
- [Naive Bayes en scikit-learn](https://scikit-learn.org/stable/modules/naive_bayes.html) · las variantes gaussiana, multinomial y de Bernoulli, en inglés
- [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) · el conjunto de datos público del caso real, en inglés
