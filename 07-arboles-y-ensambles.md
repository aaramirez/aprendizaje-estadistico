---
titulo: "Árboles y ensambles: bosques y boosting"
curso: "Aprendizaje automático"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Árboles y ensambles: bosques y boosting

*Un árbol de decisión responde con preguntas de sí o no, y por eso cualquiera lo entiende; solo, sobreajusta con facilidad. Este capítulo arma con él dos ensambles: el bosque aleatorio, que hace votar a cientos de árboles distintos, y el boosting, que suma árboles chicos que corrigen los errores de los anteriores. Con los clientes que cancelan, el boosting es el mejor modelo del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html.

## Árboles de decisión: preguntas que parten los datos

Marisol Cárdenas no sabe qué es una regresión logística, pero sabe a quién hay que llamar. Cuando Ximena Robles le mostró los coeficientes del capítulo 03, Marisol los miró un rato y preguntó: «¿No se puede escribir como lo pienso yo? Si es nuevo y la señal le llega mal, lo llamo. Si es antiguo y no reclama, no». Ximena tenía la respuesta a mano: eso es un árbol de decisión.

> **Imagínalo así.** En el juego de las veinte preguntas, alguien piensa en un animal y tú adivinas preguntando cosas de sí o no. Un buen jugador no pregunta «¿es un ornitorrinco?» al comienzo: pregunta «¿vive en el agua?», porque la respuesta parte las posibilidades por la mitad. Un árbol de decisión juega así con los clientes: busca la pregunta que mejor separa a los que cancelan de los que se quedan, y después repite el juego dentro de cada mitad.

Un **árbol de decisión** (*decision tree*) es un modelo que predice con una cadena de preguntas sobre las variables. Cada pregunta es un **nodo** (*node*) y compara una sola variable con un valor: «¿la antigüedad es de 13,5 meses o menos?». Según la respuesta, el cliente baja por la rama del sí o la del no hasta llegar a una **hoja** (*leaf*), donde ya no hay más preguntas. La primera pregunta se llama la **raíz** (*root*), y el número de preguntas que hay entre la raíz y la hoja más lejana, la **profundidad** (*depth*).

En clasificación, cada hoja guarda la proporción de clientes de entrenamiento que cancelaron entre los que cayeron en ella. Esa proporción es la probabilidad que entrega el árbol: un cliente nuevo que termina en una hoja donde canceló el 47,7 % recibe un riesgo de 0,477. En regresión, la hoja guarda el promedio de la variable que se predice.

Ximena entrenó un árbol de profundidad 2 con los 15.000 clientes de entrenamiento. Nadie le dijo qué preguntar: el algoritmo encontró solo los dos efectos más fuertes que tienen las variables numéricas de este problema.

*Diagrama: **Un árbol de profundidad 2 y el plano que dibuja.** A la izquierda, el árbol: la raíz pregunta por la antigüedad y cada rama pregunta después por la velocidad entregada. En cada caja, cuántos clientes llegan, qué porcentaje cancela y su Gini. Las hojas más rojas cancelan más: la hoja A, clientes nuevos con mala velocidad, cancela el 47,7 %. A la derecha, las mismas cuatro hojas como rectángulos del plano de antigüedad y velocidad. Léelo en paralelo: cada pregunta es una línea recta, paralela a un eje.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-diagrama-1))

El dibujo de la derecha muestra la forma de pensar de un árbol. Cada pregunta corta el espacio con una línea paralela a un eje, así que la frontera que dibuja siempre es una escalera de rectángulos. Eso tiene dos consecuencias. La buena: no hace falta escalar las variables, porque «¿consumo ≤ 300 GB?» funciona igual en GB que en MB; tampoco importa que la relación sea curva o tenga escalones, como el salto de la cancelación cuando la velocidad cae por debajo de 80 %. La mala: para seguir una frontera diagonal, el árbol necesita muchísimos escalones, y cada escalón se apoya en menos clientes.

> **Laboratorio interactivo: Un árbol que crece: mueve la profundidad y mira las particiones del plano**
>
> Cuatrocientos clientes de contrato mensual con dos variables: antigüedad y velocidad entregada. Sube la profundidad de 1 a 10 y mira cómo el plano se llena de rectángulos y cómo se separan las dos curvas de AUC. Después deja la profundidad en 10 y sube el mínimo de clientes por hoja. Pulsa «Ver los datos de prueba» para ver con qué clientes se mide.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-lab-1

## Impureza, ganancia y poda

¿Cómo elige el árbol la pregunta? Prueba todas: cada variable y cada valor de corte posible. Para cada candidata mira cuán mezcladas quedan las dos cajas que resultan y se queda con la que las deja más ordenadas. A esa mezcla se le llama **impureza** (*impurity*).

> **Imagínalo así.** Imagina dos cajones de calcetines revueltos, negros y blancos. Un cajón con todos negros está «puro»: sacas uno y sabes qué color te va a salir. Uno mitad y mitad es el peor: no puedes adivinar. Una buena pregunta para ordenar es la que, al separar los calcetines en dos cajones, deja a cada uno lo más cerca posible de un solo color.

La medida que usa scikit-learn por omisión es el **índice de Gini** (*Gini impurity*). Si en una caja una proporción $p$ de los clientes cancela, el Gini vale $2p(1-p)$: es 0 cuando todos hacen lo mismo y llega a su máximo, 0,5, cuando hay mitad y mitad. Con más de dos clases se escribe $1 - \sum_k p_k^2$. Se lee como la probabilidad de equivocarse si a un cliente de la caja se le asigna una clase al azar, en la proporción de la caja.

En la raíz, con 13,7 % de cancelación, el Gini es $2 \times 0{,}137 \times 0{,}863 = 0{,}237$. La pregunta por la antigüedad deja una caja de 5.607 clientes con Gini 0,348 y otra de 9.393 con Gini 0,156. La **ganancia** (*gain*) de la pregunta es cuánto baja la impureza, pesando cada caja por su tamaño:

$$
0{,}237 - \left(\tfrac{5.607}{15.000} \times 0{,}348 + \tfrac{9.393}{15.000} \times 0{,}156\right) = 0{,}237 - 0{,}228 = 0{,}009
$$

Parece poco, pero ninguna otra pregunta sobre ninguna variable baja más. La alternativa más conocida es la **entropía** (*entropy*), $-\sum_k p_k \log_2 p_k$, que viene de la teoría de la información y mide cuántas preguntas de sí o no harían falta para adivinar la clase. Con la entropía, la ganancia se llama **ganancia de información** (*information gain*). En la práctica, Gini y entropía eligen casi siempre las mismas preguntas: con profundidad 6, el árbol con entropía da AUC 0,760 en prueba, igual que con Gini.

El algoritmo que construye así los árboles, pregunta a pregunta y sin volver atrás, se llama **CART** (*Classification and Regression Trees*, árboles de clasificación y regresión), y lo publicaron Breiman, Friedman, Olshen y Stone en 1984. Es **voraz** (*greedy*): en cada paso elige la mejor pregunta para ese paso, sin mirar si otra peor ahora abriría mejores preguntas después.

Si nadie lo detiene, el árbol sigue preguntando hasta que cada hoja es pura, aunque tenga un solo cliente. Con los 15.000 clientes, el árbol sin límite tiene 2.091 hojas y acierta a todos en entrenamiento (AUC 1,000); en prueba cae a 0,585, peor que con dos preguntas. Es el sobreajuste del capítulo 06 llevado al extremo: un árbol profundo tiene sesgo bajo y varianza altísima. Para evitarlo se lo **poda** (*pruning*), de dos maneras:

- **Poda previa** (*pre-pruning*): ponerle límites mientras crece. Los hiperparámetros más usados en scikit-learn son `max_depth` (profundidad máxima), `min_samples_leaf` (mínimo de clientes por hoja) y `max_leaf_nodes` (máximo de hojas). Con `min_samples_leaf=100`, el árbol llega a 0,767 en prueba.
- **Poda posterior** (*post-pruning*): dejarlo crecer entero y después cortar las ramas que aportan menos de lo que cuestan. scikit-learn lo hace con la **poda por costo y complejidad** (*cost-complexity pruning*), el parámetro `ccp_alpha`: cada hoja extra tiene que bajar la impureza al menos en `ccp_alpha` para quedarse. Con `ccp_alpha=0,0005`, el árbol queda con 18 hojas y AUC 0,759.

| Árbol (15.000 clientes) | Hojas | AUC entrenamiento | AUC prueba |
|---|---|---|---|
| profundidad 2 | 4 | 0,678 | 0,668 |
| profundidad 3 | 8 | 0,722 | 0,717 |
| profundidad 6 | 63 | 0,793 | 0,760 |
| profundidad 10 | 455 | 0,886 | 0,707 |
| sin límite | 2.091 | 1,000 | 0,585 |
| logística (para comparar) | — | 0,803 | 0,798 |

Ningún árbol solo le gana a la logística. La mejor profundidad lo deja en 0,76, y cualquier árbol cambia bastante si se cambian unos pocos clientes del entrenamiento: es un modelo inestable. Esas dos debilidades son las que arreglan los ensambles.

## *Bagging* y bosques aleatorios

Un **ensamble** (*ensemble*) es un modelo hecho de muchos modelos, cuyas predicciones se combinan. La idea más antigua es el ***bagging***, abreviatura de *bootstrap aggregating* (agregación por remuestreo), que propuso Leo Breiman en 1996.

> **Imagínalo así.** En una feria de pueblo hay un concurso: adivinar cuánto pesa un buey. Cada persona se equivoca, unas por arriba y otras por abajo, pero el promedio de todas las apuestas cae sorprendentemente cerca del peso real. Funciona porque los errores son distintos y se cancelan. Si todos hubieran copiado la apuesta del carnicero, el promedio sería tan bueno o tan malo como el carnicero.

El *bagging* fabrica esa diversidad a partir de un solo conjunto de datos:

1. Saca una **muestra con reemplazo** (*bootstrap sample*) del entrenamiento, del mismo tamaño: 15.000 sorteos de entre los 15.000 clientes, donde un cliente puede salir dos o tres veces y otros ninguna. En promedio, cada muestra deja fuera a un 36,8 % de los clientes.
2. Entrena un árbol profundo con esa muestra.
3. Repite cientos de veces.
4. Para predecir, promedia las probabilidades de todos los árboles (o cuenta sus votos).

Cada árbol sobreajusta a su manera, porque vio otra muestra. Al promediar, el ruido de cada uno se diluye y queda lo que tienen en común. El *bagging* baja la varianza sin subir el sesgo. Con 300 árboles sin límite de profundidad, el AUC de prueba sube de 0,585 a 0,786.

Queda un problema: si hay una variable muy fuerte, casi todos los árboles la usan en la raíz y se parecen demasiado entre sí, como los que copian al carnicero. El **bosque aleatorio** (*random forest*), que Breiman publicó en 2001, agrega un segundo sorteo: en cada pregunta, el árbol solo puede elegir entre un subconjunto al azar de las variables. En scikit-learn ese tamaño es `max_features`, que en clasificación vale por omisión la raíz cuadrada del número de variables. Con 24 columnas, cada pregunta elige entre 4. Los árboles salen peores uno por uno y mucho más distintos entre sí, y el promedio mejora.

*Diagrama: **Bagging y boosting, en paralelo y en serie.** A la izquierda, el bagging y el bosque: muestras con reemplazo de los datos, un árbol profundo por muestra, todos a la vez, y un voto o promedio al final. A la derecha, el boosting: un árbol chico, los residuos que deja, otro árbol que aprende de esos residuos, y así cientos de veces; la predicción es la suma ponderada por la tasa de aprendizaje. Abajo de cada lado, qué error baja cada uno: el bagging baja la varianza; el boosting, el sesgo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-diagrama-2))

El bosque tiene un regalo extra. Como cada árbol dejó fuera a un tercio de los clientes, se puede medir cada árbol con los clientes que no vio y promediar: es la **evaluación fuera de la bolsa** (*out-of-bag*, OOB), una validación que sale gratis, sin apartar datos. En scikit-learn se pide con `oob_score=True`.

Con los clientes de Retención, el bosque de 300 árboles con `min_samples_leaf=20` llega a AUC 0,805 en prueba, por primera vez por encima de la logística. Más árboles nunca lo empeoran: con 1 árbol da 0,725, con 10 ya 0,798, con 100 y con 300, 0,805. A partir de cierto número solo cuesta más tiempo. El número de árboles no es un hiperparámetro que sobreajuste; la profundidad y el tamaño de las hojas sí lo son.

> **Laboratorio interactivo: Un bosque que vota: mira la predicción de cada árbol y el voto final**
>
> Veinticinco árboles, cada uno entrenado con una muestra con reemplazo de los mismos 400 clientes y con una variable sorteada en cada pregunta. Elige un cliente en el plano y mira los votos. Compara los seis árboles de la derecha con el mapa del bosque y el AUC de un árbol solo con el del bosque. Prueba un bosque de 1 árbol y uno de 60.
>
> Los mismos 400 clientes de contrato mensual del laboratorio anterior: a lo ancho, la antigüedad (0 a 96 meses); a lo alto, la velocidad entregada (55 % a 100 %). Toca o haz clic en el plano grande para elegir un cliente y ver cómo vota cada árbol (con el teclado, las flechas lo mueven).
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-lab-2

Los bosques también ordenan las variables: cuánto bajó la impureza cada variable, sumado en todas las preguntas de todos los árboles. En el bosque de Ximena, las más usadas son la antigüedad (0,161), la velocidad entregada (0,146) y el fin de la promoción (0,091). Esa **importancia por impureza** (*impurity-based importance*), el atributo `feature_importances_`, es rápida pero engañosa: se calcula en entrenamiento y favorece a las variables con muchos valores distintos. El capítulo 11 la reemplaza por la importancia por permutación.

## *Boosting*: AdaBoost y *gradient boosting*

El *bagging* combina expertos independientes que trabajan a la vez. El ***boosting*** (*impulso*) hace lo contrario: entrena los modelos uno tras otro, y cada uno se concentra en lo que los anteriores hicieron mal.

> **Imagínalo así.** Un estudiante prepara un examen con una pila de ejercicios. Resuelve todos, revisa y separa los que le salieron mal. Al día siguiente practica sobre todo esos. Al otro, sobre los que todavía falla. Ninguna sesión lo convierte en experto, pero cada una corrige algo, y la suma de todas sí.

La primera versión exitosa fue **AdaBoost** (*Adaptive Boosting*, impulso adaptativo), de Freund y Schapire, en 1995. Usa árboles de una sola pregunta, los **tocones** (*stumps*), que solos son apenas mejores que adivinar. Después de cada tocón, sube el peso de los clientes que clasificó mal, y el siguiente tocón se entrena con esos pesos. Al final, todos votan, y cada voto pesa según qué tan bueno fue su tocón. Con 300 tocones, AdaBoost llega a 0,801 en prueba: trescientas preguntas sueltas que juntas valen más que un árbol de profundidad 10.

El ***gradient boosting*** (impulso por gradiente), que Jerome Friedman formuló en 1999, generaliza la idea y es el que domina hoy:

1. Empieza con una predicción constante para todos: la tasa promedio de cancelación.
2. Calcula los **residuos** (*residuals*): lo que le falta a la predicción actual para llegar a la etiqueta. En clasificación, para cada cliente, la etiqueta (0 o 1) menos la probabilidad que el modelo le da.
3. Entrena un árbol chico, de pocas hojas, para predecir esos residuos.
4. Suma ese árbol al modelo, multiplicado por la **tasa de aprendizaje** (*learning rate*), un número entre 0 y 1 que hace que cada árbol corrija solo una parte.
5. Repite desde el paso 2.

El nombre viene de que los residuos son, en términos matemáticos, la dirección en que hay que mover la predicción de cada cliente para bajar la pérdida: el **gradiente** (*gradient*) del capítulo 02, aplicado a las predicciones en vez de a los coeficientes. Cada árbol es un paso de descenso de gradiente.

> **Laboratorio interactivo: *Boosting* paso a paso: cada árbol nuevo corrige los residuos del anterior**
>
> Los clientes de contrato mensual, agrupados por mes de antigüedad: los puntos rojos son la proporción que cancela en cada mes. Suma árboles de uno en uno y mira cómo la curva morada se acerca a los puntos y qué corrige cada árbol en el panel de abajo. Busca el momento en que aparece el pico de los meses 11 a 13. Después prueba tasa 1 y profundidad 4, y lleva los árboles a 150.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-lab-3

En el laboratorio se ve lo que el boosting hace bien: con árboles de una sola pregunta y unas decenas de pasos, la curva descubre que el riesgo es alto los primeros meses, que vuelve a subir en el primer aniversario y que baja con los años. Nadie programó la forma. También se ve su riesgo: con tasa alta y árboles profundos, la pérdida de prueba empieza a subir después de pocos árboles. A diferencia del bosque, en el boosting **sí** pueden sobrar árboles. Por eso se usa la **parada temprana** (*early stopping*): apartar una parte del entrenamiento y detenerse cuando varios árboles seguidos no mejoran la pérdida en esa parte.

Los tres hiperparámetros que más importan se compensan entre sí: la tasa de aprendizaje, el número de árboles y el tamaño de cada árbol. Una tasa baja necesita más árboles y suele generalizar mejor. Con scikit-learn, `GradientBoostingClassifier` con sus valores por omisión ya da 0,812 en prueba, el mejor resultado del curso, igualado por la versión rápida que se ve en la próxima sección.

## XGBoost, LightGBM y CatBoost

El *gradient boosting* de libro tiene un costo: para cada pregunta de cada árbol, prueba todos los valores de corte de todas las variables. Con millones de filas y cientos de árboles, eso es lento. Entre 2014 y 2017 aparecieron tres bibliotecas de código abierto que lo hicieron mucho más rápido y lo llevaron a todas partes.

> **Imagínalo así.** Para repartir cajas en una bodega no hace falta medir cada caja al milímetro: basta con clasificarlas en estantes de «chicas», «medianas» y «grandes». Se pierde un poco de precisión y se gana muchísimo tiempo. Los histogramas del boosting moderno hacen eso con los valores de cada variable.

La idea compartida es el **histograma** (*histogram*): antes de entrenar, cada variable numérica se agrupa en un número fijo de intervalos (por omisión, 255), y los cortes candidatos son solo los bordes de esos intervalos. En vez de 15.000 cortes posibles para el consumo hay 255, y contar los residuos por intervalo es rapidísimo. Lo que cambia entre las bibliotecas es cómo crece cada árbol y qué agregan:

*Diagrama: **Tres formas de hacer crecer un árbol de boosting.** XGBoost crece por niveles: completa cada nivel antes de bajar al siguiente. LightGBM crece por hojas: siempre parte la hoja que más baja el error, y el árbol queda desbalanceado. CatBoost usa árboles simétricos: la misma pregunta para todo un nivel. Los números en los nodos dicen en qué orden se agregó cada pregunta. Debajo de cada uno, lo que esa biblioteca aporta además del histograma.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-diagrama-3))

- **XGBoost** (*eXtreme Gradient Boosting*), de Tianqi Chen y Carlos Guestrin, publicado en 2016: agrega a la pérdida un castigo por la complejidad de cada árbol (regularización, como en el capítulo 02), aprende hacia qué rama mandar los valores faltantes y entrena en paralelo y en tarjetas gráficas.
- **LightGBM** (*Light Gradient Boosting Machine*), de Microsoft, de 2017: crece por hojas, lo que llega más rápido a un buen error con menos hojas, pero sobreajusta si no se limita `num_leaves`. Acepta categorías sin convertirlas en *one-hot*.
- **CatBoost** (*Categorical Boosting*), de Yandex, de 2017: árboles simétricos, muy rápidos al predecir, y una forma de convertir las categorías en números con la etiqueta sin filtrar información del propio cliente.

scikit-learn tiene su propia versión con histogramas, `HistGradientBoostingClassifier`, inspirada en LightGBM: crece por hojas, acepta faltantes y categorías, y trae parada temprana por omisión cuando hay más de 10.000 filas. Para la mayoría de los proyectos es suficiente, y no agrega dependencias.

### Práctica (en la terminal): Árboles, bosque y boosting sobre los clientes de Retención

Vas a comparar tres árboles, un bosque y dos versiones de boosting, con su AUC en entrenamiento y en prueba y el tiempo que tarda cada uno. Entra a `datos-churn`, activa el entorno e instala LightGBM, que es opcional y pesa unos pocos MB (XGBoost también funciona, pero su instalación pesa más de 100 MB).

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate
pip install lightgbm

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
pip install lightgbm
```

1. Guarda este programa como `arboles.py` dentro de `datos-churn`:

```
"""Árboles y ensambles sobre los clientes que cancelan (capítulo 07)."""
import time

import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import HistGradientBoostingClassifier, RandomForestClassifier
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder
from sklearn.tree import DecisionTreeClassifier

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)

def prep():
    # Los árboles no necesitan escalar: las numéricas pasan tal cual
    return ColumnTransformer([("num", "passthrough", NUM),
                              ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), CAT)],
                             verbose_feature_names_out=False)

modelos = {
    "árbol, profundidad 3": DecisionTreeClassifier(max_depth=3, random_state=42),
    "árbol, profundidad 6": DecisionTreeClassifier(max_depth=6, random_state=42),
    "árbol sin límite": DecisionTreeClassifier(random_state=42),
    "bosque, 300 árboles": RandomForestClassifier(300, min_samples_leaf=20, random_state=42, n_jobs=-1),
    "boosting (HistGradientBoosting)": HistGradientBoostingClassifier(
        learning_rate=0.05, max_leaf_nodes=8, min_samples_leaf=100, max_iter=180, random_state=42),
}
try:
    from lightgbm import LGBMClassifier
    modelos["LightGBM"] = LGBMClassifier(learning_rate=0.05, n_estimators=300, num_leaves=8,
                                         min_child_samples=100, random_state=42, verbose=-1)
except ImportError:
    print("(LightGBM no está instalado: se omite)")

filas = []
for nombre, modelo in modelos.items():
    t = time.time()
    m = make_pipeline(prep(), modelo).fit(ent, ent.cancela)
    filas.append({"modelo": nombre,
                  "AUC entrenamiento": roc_auc_score(ent.cancela, m.predict_proba(ent)[:, 1]),
                  "AUC prueba": roc_auc_score(pru.cancela, m.predict_proba(pru)[:, 1]),
                  "segundos": time.time() - t})
print(pd.DataFrame(filas).round(3).to_string(index=False))

bosque = make_pipeline(prep(), modelos["bosque, 300 árboles"]).fit(ent, ent.cancela)
imp = pd.Series(bosque[-1].feature_importances_, index=bosque[0].get_feature_names_out())
print("\nLas cinco variables que más usa el bosque:")
print(imp.sort_values(ascending=False).head(5).round(3).to_string())
```

2. Córrelo (tarda unos segundos):

```
# Windows
python arboles.py

# macOS y Linux
python3 arboles.py
```

3. Cambia `learning_rate=0.05` del boosting por `0.5` y `max_iter=180` por `500`, y vuelve a correrlo.

**Qué observar:** los árboles dan 0,717, 0,760 y 0,585 en prueba; el sin límite tiene 1,000 en entrenamiento. El bosque llega a 0,805 y el boosting a 0,812, con LightGBM muy cerca (0,810): las dos implementaciones del mismo método dan casi lo mismo. Las variables más usadas por el bosque son la antigüedad y la velocidad, las mismas de las dos primeras preguntas del árbol. Con tasa 0,5 y 500 árboles, el boosting llega casi a 1 en entrenamiento y baja a alrededor de 0,74 en prueba: sin freno, también memoriza. Los tiempos dependen de tu computadora, y con otras versiones las cifras pueden variar en el tercer decimal.

> **Laboratorio interactivo: Árboles, bosques y boosting con scikit-learn, en la página**
>
> El código de este capítulo corriendo en tu navegador sobre los 20.000 clientes. Elige un ejemplo: las preguntas de un árbol, la profundidad contra el sobreajuste, el bosque con su evaluación fuera de la bolsa, el boosting con parada temprana o la comparación de todos contra la línea base. Antes de cargar Python ves el resultado guardado; después puedes cambiar los hiperparámetros y volver a entrenar.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-lab-4

## Por qué los ensambles de árboles ganan en datos tabulares

Ximena llevó a Fernando Aguilar una tabla con todos los modelos del curso hasta aquí. El boosting quedó primero con 0,812, seguido por el bosque (0,805) y la logística (0,798). La diferencia no es enorme, porque la logística ya es una línea base fuerte. Pero el boosting gana sin que nadie le haya dicho nada del aniversario, del escalón de la velocidad, ni de que el fin de la promoción pesa mucho más en los contratos mensuales: encuentra solo los escalones y las **interacciones** (*interactions*), los efectos de una variable que dependen del valor de otra. Para que la logística las viera, alguien tendría que crear esas variables a mano.

> **En la práctica.** **Lo que la tabla no decía.** Fernando preguntó si valía la pena cambiar de modelo por catorce milésimas de AUC. Ximena hizo la cuenta que importa: entre los 500 clientes con más riesgo de cada modelo en la prueba, la lista del boosting tenía 246 que de verdad cancelaron, y la de la logística, 237. Nueve clientes más por cada 500 llamadas, con el mismo equipo. Marisol, mirando la lista, notó otra cosa: el 15,6 % estaba entre los meses 11 y 13 de antigüedad, más del doble que en el total de clientes (7 %). «Eso lo sabemos desde siempre», dijo, «el aniversario es cuando comparan precios». El modelo lo había aprendido de los datos. Fernando aprobó el boosting con una condición: que Ximena pudiera explicar por qué cada cliente estaba en la lista. Eso queda para el capítulo 11.

No es un caso aislado. En datos como estos, una tabla con columnas de distinto tipo y significado, los ensambles de árboles son el método que gana más seguido. Las razones son las que se vieron en el capítulo:

- **Las columnas de una tabla no se parecen entre sí.** La antigüedad, el método de pago y los reclamos no comparten unidad ni escala. Los árboles preguntan por una variable a la vez y no necesitan que sean comparables; los modelos que suman o miden distancias, sí.
- **Los efectos tienen escalones.** Umbrales de velocidad, aniversarios, fines de promoción. Un árbol los toma con una sola pregunta; una recta o una red neuronal necesitan muchos datos para aproximar un salto brusco.
- **Hay variables que no sirven.** Un árbol simplemente no pregunta por ellas.
- **Funcionan bien sin mucho ajuste**, toleran faltantes y atípicos, y entrenan en segundos.

> **Un caso real.** En el artículo que presentó XGBoost, en 2016, sus autores contaron que de las 29 soluciones ganadoras de competencias de Kaggle publicadas en el blog de esa plataforma durante 2015, 17 usaban XGBoost. En 2022, un estudio de Léo Grinsztajn, Edouard Oyallon y Gaël Varoquaux comparó modelos basados en árboles con redes neuronales profundas en 45 conjuntos de datos tabulares de tamaño mediano, con el mismo presupuesto de ajuste para todos: los árboles ganaron en la mayoría, y explicaron por qué con argumentos parecidos a los de esta sección. Las redes neuronales dominan en imágenes, audio y texto, donde los datos sí tienen una estructura que se repite.

Las redes neuronales tienen su curso, [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html). El capítulo 12 combina el boosting con otros modelos en un *stacking*, y el curso [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html) muestra cómo se pone un modelo así a trabajar todos los meses.

## La idea clave

Un árbol de decisión predice con preguntas de sí o no, elegidas una a una para dejar las cajas lo más puras posible. Se entiende con facilidad, no necesita escalar las variables y toma escalones e interacciones, pero solo sobreajusta y es inestable: hay que podarlo. Los ensambles convierten esa debilidad en fuerza. El bosque aleatorio entrena cientos de árboles profundos y distintos, con muestras y variables sorteadas, y promedia: baja la varianza. El boosting suma árboles chicos, cada uno entrenado con los residuos de los anteriores y frenado por la tasa de aprendizaje: baja el sesgo, y necesita parada temprana. XGBoost, LightGBM, CatBoost y el `HistGradientBoosting` de scikit-learn hacen eso mismo con histogramas, rápido. Con datos tabulares, combinar muchos modelos débiles en uno fuerte suele ser lo mejor que hay.

## Pruébate

### Pruébate

- **¿Por qué un árbol de decisión no necesita que las variables estén escaladas?**
  Respuesta: Porque cada pregunta compara una sola variable con un valor de corte. Cambiar la unidad (GB por MB) mueve el valor de corte, pero no el orden de los clientes ni la pregunta elegida.
- **Una caja tiene 100 clientes y 20 cancelan. ¿Cuánto vale su Gini?**
  Respuesta: $2 \times 0{,}2 \times 0{,}8 = 0{,}32$.
- **¿Por qué el bosque aleatorio sortea las variables en cada pregunta, si eso hace peor a cada árbol?**
  Respuesta: Para que los árboles sean distintos entre sí. Si todos usaran las mismas variables fuertes, se equivocarían igual y el promedio no ganaría nada; con árboles distintos, los errores se cancelan al promediar.
- **¿En qué se diferencian el bagging y el boosting en cómo se entrenan los árboles y en qué error bajan?**
  Respuesta: El bagging entrena árboles profundos e independientes, a la vez, y baja la varianza. El boosting entrena árboles chicos uno tras otro, cada uno sobre los residuos de los anteriores, y baja el sesgo.
- **En un bosque, ¿agregar árboles puede causar sobreajuste? ¿Y en el boosting?**
  Respuesta: En el bosque no: más árboles estabilizan el promedio y solo cuestan tiempo. En el boosting sí: cada árbol corrige más, y llega un punto en que corrige ruido; por eso se usa la parada temprana.
- **¿Qué tienen en común XGBoost, LightGBM y `HistGradientBoostingClassifier`?**
  Respuesta: Son implementaciones de gradient boosting que agrupan los valores de cada variable en histogramas para probar pocos cortes, lo que las hace mucho más rápidas con muchos datos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los árboles extremadamente aleatorios (*Extra Trees*) y en qué se diferencian de un bosque aleatorio al elegir los cortes?
   Pista: busca `ExtraTreesClassifier` en la documentación de scikit-learn y el artículo de Geurts, Ernst y Wehenkel (2006).
2. ¿Por qué un bosque o un boosting no pueden predecir valores fuera del rango que vieron en el entrenamiento, y cuándo es un problema?
   Pista: busca «tree-based models extrapolation».
3. ¿Qué es GOSS (*Gradient-based One-Side Sampling*) y cómo ayuda a LightGBM a entrenar más rápido?
   Pista: busca el artículo de LightGBM de Ke y otros en NeurIPS 2017.
4. ¿Qué son las restricciones monótonas en un boosting y por qué le interesarían a un área de riesgo o de precios?
   Pista: busca `monotonic_cst` en la documentación de `HistGradientBoostingClassifier`.
5. ¿Por qué las probabilidades de un bosque aleatorio suelen quedar lejos de 0 y de 1, y cómo se corrigen?
   Pista: busca «random forest probability calibration» y `CalibratedClassifierCV`.

## Para saber más

### Para saber más

- [scikit-learn: Decision Trees](https://scikit-learn.org/stable/modules/tree.html) · CART, criterios de impureza y poda por costo y complejidad, en inglés
- [scikit-learn: Ensembles](https://scikit-learn.org/stable/modules/ensemble.html) · bagging, bosques, AdaBoost y gradient boosting con histogramas, en inglés
- [XGBoost: A Scalable Tree Boosting System](https://arxiv.org/abs/1603.02754) · el artículo de Chen y Guestrin (2016), en inglés
- [Why do tree-based models still outperform deep learning on tabular data?](https://arxiv.org/abs/2207.08815) · el estudio de Grinsztajn, Oyallon y Varoquaux (2022), en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · el capítulo 8 trata árboles, bagging, bosques y boosting, con ediciones en R y en Python, en inglés
