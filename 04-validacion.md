---
titulo: "Validación: entrenamiento, validación y prueba"
curso: "Aprendizaje automático"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Validación: entrenamiento, validación y prueba

*Ximena comparó quince modelos mirando el mismo conjunto de prueba, y con otra semilla el ganador cambia. Este capítulo enseña a medir sin engañarse: tres conjuntos con tres usos, la validación cruzada, particiones por cliente y en el tiempo, la búsqueda de hiperparámetros y la fuga de datos que convierte un AUC de 0,80 en uno de 0,96.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html.

## Entrenamiento, validación y prueba: tres conjuntos, tres usos

Fernando Aguilar quiere una respuesta para el comité del lunes: «¿con qué modelo armamos la lista de octubre?». Ximena Robles tiene una tabla con quince filas: la regresión logística con y sin pesos, k vecinos con cinco valores de k, Bayes ingenuo, árboles de tres profundidades y algunas variantes más. Todas medidas en los mismos 5.000 clientes de prueba. La mejor es la logística, con AUC 0,798.

Antes de mandarla, Ximena hace una prueba de curiosidad: cambia `random_state=42` por otros números al partir los datos, sin tocar nada más. Con la semilla 2 la logística da 0,792; con la 5, 0,818. El mismo modelo, los mismos 20.000 clientes, y una diferencia de 0,026 solo por cuáles quedaron para probar. En su tabla, varias filas están separadas por menos que eso. Y hay algo peor: eligió la mejor fila mirando la prueba quince veces. Ese 0,798 ya no es un número sobre datos que el modelo no vio.

> **Imagínalo así.** Un equipo de fútbol entrena toda la semana, juega amistosos para decidir la alineación y después juega el partido que cuenta. Si el técnico decidiera la alineación mirando el resultado del partido oficial, ya no sería un partido oficial: sería otro amistoso. Los entrenamientos enseñan, los amistosos sirven para elegir y el partido oficial dice cuánto vale el equipo. Cada uno tiene su uso y no se mezclan.

El capítulo 01 partió los datos en dos: **entrenamiento** (*training set*) y **prueba** (*test set*). Para un solo modelo alcanza. Pero el oficio consiste en elegir: entre modelos, entre valores de k, entre variables. Cada decisión tomada mirando la prueba la contamina un poco. Por eso se usan tres conjuntos:

- **Entrenamiento**: los datos con los que cada modelo aprende sus coeficientes, sus vecinos o sus cortes.
- **Validación** (*validation set*): datos que el modelo no usó para aprender, pero que sí se usan para **elegir**: qué modelo, qué hiperparámetros, qué variables. Es el amistoso.
- **Prueba**: datos que no participan en ninguna decisión. Se guardan bajo llave y se usan **una vez**, al final, con el modelo ya elegido, para dar el número que se le comunica al negocio. Es el partido oficial.

*Diagrama: **Tres conjuntos, tres usos.** Arriba, los 20.000 clientes del 1 de julio de 2026, partidos con `train_test_split` estratificado. A la izquierda, los 15.000 de entrenamiento: dentro de ellos, la validación cruzada rota cinco pliegues (el pliegue ámbar valida y los otros entrenan) para elegir modelo, hiperparámetros y variables. A la derecha, los 5.000 de prueba, bajo llave hasta el final. Abajo, el cierre: el modelo elegido se reentrena con los 15.000 y se mide una sola vez en la prueba.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-diagrama-1))

La forma más sencilla de tener validación es partir en tres de una vez: por ejemplo, 60 % para entrenar, 20 % para validar y 20 % para probar. Funciona cuando sobran datos. Con 20.000 clientes y solo 2.747 que cancelan, cada parte que se aparta es una parte con la que el modelo no aprende, y un conjunto de validación chico es ruidoso: Ximena midió la logística en veinte particiones distintas de 1.000 clientes de validación y el AUC fue de 0,759 a 0,827. Con esa dispersión, elegir entre dos modelos que difieren en 0,01 es tirar una moneda. La solución habitual es la de la sección siguiente.

## Validación cruzada de k pliegues

La **validación cruzada de k pliegues** (*k-fold cross-validation*) usa todos los datos de entrenamiento para validar, sin tocar la prueba. Se parte el entrenamiento en k partes del mismo tamaño, los **pliegues** (*folds*). En la primera vuelta, el pliegue 1 valida y los otros k − 1 entrenan; en la segunda, valida el pliegue 2; y así hasta que cada pliegue validó una vez. El resultado son k números, que se resumen con su promedio y su desviación.

> **Imagínalo así.** Cinco amigos quieren saber si una receta nueva gusta. Si siempre prueba la misma persona, el veredicto depende de su paladar. En cambio, cada noche cocinan cuatro y prueba el quinto, rotando hasta que todos probaron una vez. Al final tienen cinco opiniones de gente que no cocinó ese día, y su promedio dice mucho más que una sola.

*Diagrama: **Validación cruzada de cinco pliegues.** Cada fila es una vuelta: el pliegue ámbar valida y los cuatro restantes entrenan. A la derecha, el AUC de la regresión logística en cada vuelta, tal como lo da scikit-learn con los 15.000 clientes de entrenamiento: 0,801, 0,799, 0,817, 0,798 y 0,786. Abajo, el promedio (0,800) con su banda de una desviación (± 0,010). Cada cliente valida una vez y entrena cuatro.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-diagrama-2))

En scikit-learn es una línea. `cross_val_score` recibe el modelo (mejor si es un **pipeline**, *pipeline*, que incluye el preprocesamiento, como verás en el capítulo 10), los datos y la forma de partir, y devuelve un número por pliegue:

```
from sklearn.model_selection import StratifiedKFold, cross_val_score

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
aucs = cross_val_score(modelo, ent, ent.cancela, cv=cv, scoring="roc_auc")
print(aucs.mean(), aucs.std())    # 0,800 y 0,010 para la logística
```

El promedio, 0,800, es la estimación del desempeño; la desviación, 0,010, dice cuánto se mueve de una partición a otra. Si dos modelos difieren en menos que esa desviación, la validación cruzada no alcanza para decir cuál es mejor, y conviene preferir el más simple.

¿Cuántos pliegues? Con k = 5 cada modelo entrena con el 80 % de los datos; con k = 10, con el 90 %, y la estimación se parece más a lo que daría el modelo entrenado con todo, a cambio de entrenar el doble de veces. Para la logística de Ximena da casi igual: 0,800 ± 0,010 con 3 pliegues y 0,801 ± 0,012 con 10. Cinco o diez es la costumbre; con muy pocos datos se usan más, hasta el extremo de dejar un solo caso fuera en cada vuelta. Y si se quiere todavía más estabilidad, se repite la validación cruzada con varias semillas (`RepeatedStratifiedKFold`) y se promedia todo.

Una advertencia que suele olvidarse: el modelo que se entrega no es ninguno de los cinco de las vueltas. La validación cruzada **estima** cuánto rinde una receta (este modelo, con estas variables y estos hiperparámetros); una vez elegida, se entrena de nuevo con los 15.000 clientes completos.

> **Laboratorio interactivo: Validación cruzada animada: mira rotar los pliegues y el promedio que resulta**
>
> 1.500 clientes del conjunto de entrenamiento y una regresión logística que se entrena de verdad en tu navegador en cada vuelta. Pulsa «Rotar los pliegues» para ver una vuelta a la vez, cambia k y compara pliegues estratificados con pliegues al azar. Fíjate en la distancia entre la peor y la mejor vuelta, y en la franja roja que muestra cuántos cancelan dentro de cada pliegue.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-lab-2

## Particiones estratificadas, por grupo y en el tiempo

Partir al azar supone que cada fila es independiente de las demás y que el futuro se parece al pasado. En los datos de Retención, las dos cosas pueden fallar. Hay cuatro maneras de partir, y elegir la correcta es parte del diseño del problema, no un detalle técnico.

*Diagrama: **Cuatro maneras de partir.** Cada panel muestra seis clientes (filas) durante ocho meses (columnas); en claro, lo que entrena, y en oscuro, lo que prueba. Al azar, cada foto cae donde le toque. Estratificada, cada lado conserva la proporción de fotos que terminan en cancelación (los triángulos). Por grupo, todas las fotos de un mismo cliente quedan del mismo lado. En el tiempo, todo lo anterior al corte entrena y todo lo posterior prueba. Abajo de cada panel, cuándo se usa.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-diagrama-3))

**Estratificada** (*stratified*). Con 13,7 % de cancelaciones, un pliegue al azar puede salir con muchos o pocos clientes que cancelan. Ximena lo midió con 1.000 clientes en 10 pliegues: sin estratificar, la tasa de cada pliegue fue de 10 % a 22 %; estratificando, todos quedaron entre 15 % y 16 %. La **estratificación** reparte cada clase en la misma proporción en todos los pliegues, y por eso las mediciones tienen menos ruido. En clasificación es lo normal: `train_test_split(..., stratify=y)` y `StratifiedKFold`. De hecho, `cross_val_score` ya estratifica sola cuando el problema es de clasificación y le pasas un número de pliegues.

**Por grupo** (*group split*). Joaquín Varela le pasa a Ximena un segundo archivo, `historial.csv`: fotos mensuales de 6.376 clientes entre julio de 2025 y junio de 2026, 54.345 filas en total. El mismo cliente aparece hasta doce veces, y sus rasgos cambian poco de un mes a otro: el contrato es el mismo, la antigüedad sube de a uno, los reclamos se mueven despacio. Si se parte al azar por filas, casi todos los clientes de la prueba también están en el entrenamiento con la foto del mes anterior o del siguiente. Un modelo flexible no necesita aprender qué señales anuncian una cancelación: le basta con **reconocer al cliente**. La partición por grupo pone todas las fotos de un cliente del mismo lado, con `GroupShuffleSplit` o `GroupKFold` y el parámetro `groups=cliente_id`.

**En el tiempo** (*temporal split*). El modelo de Ximena se va a usar en julio para predecir lo que pasará de julio a septiembre. Nunca va a tener datos del futuro. La partición honesta imita eso: se entrena con los meses viejos y se prueba con los nuevos. Así se mide además algo que ninguna partición al azar ve: si el mundo cambió. Si llega un competidor en marzo, un modelo probado en abril lo sufre; uno probado al azar, no. Para validación cruzada en el tiempo está `TimeSeriesSplit`, que entrena siempre con el pasado y valida con el bloque siguiente.

Ximena entrenó un bosque aleatorio (el capítulo 07 lo explica; aquí basta saber que es un modelo muy flexible) sobre el historial con las tres particiones:

| Partición | AUC en la prueba | Qué mide |
|---|---|---|
| Al azar por filas | 0,837 | Lo bien que reconoce a clientes que ya vio |
| Por cliente (25 % de los clientes) | 0,766 | Lo bien que predice a un cliente nuevo |
| En el tiempo (entrena hasta marzo, prueba abril a junio) | 0,779 | Lo bien que predice los meses que vienen |

La diferencia, 0,07 de AUC, es el error que esconde una mala partición. En la partición al azar, el 98 % de las fotos de prueba eran de clientes que el bosque ya había visto.

> **Laboratorio interactivo: El error que se esconde con una mala partición: separa al azar o por cliente y compara**
>
> Fotos mensuales de 300 clientes del historial y un modelo de k vecinos que se entrena en tu navegador. Elige la partición y mira en la cuadrícula qué fotos van a prueba; las barras comparan el AUC de las tres. Baja k a 1 para ver al modelo que más se beneficia de reconocer al mismo cliente, y pulsa «Otra partición al azar» para comprobar que la diferencia no es suerte.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-lab-1

> **Un caso real.** **El número de paciente que predecía el cáncer.** En la competencia KDD Cup de 2008 había que detectar cáncer de mama en imágenes médicas. Varios equipos descubrieron que el número de identificación del paciente predecía muy bien el diagnóstico: los identificadores se habían asignado por tandas que venían de centros distintos, con proporciones de casos distintas. Un modelo que usara esa columna ganaba puntos en la competencia y no servía en ningún hospital. Kaufman, Rosset y Perlich lo documentaron en 2012 en un artículo que se volvió referencia sobre fugas de datos. La lección vale para cualquier identificador, incluido `cliente_id`: si el orden o el origen de las filas dice algo de la etiqueta, el modelo lo aprende.

## Elegir hiperparámetros: búsqueda en rejilla y aleatoria

Un modelo tiene dos clases de números. Los **parámetros** (*parameters*) los aprende solo, de los datos: los coeficientes de la logística, los cortes de un árbol. Los **hiperparámetros** (*hyperparameters*) se fijan antes de entrenar y controlan cómo aprende: la k de k vecinos, la profundidad máxima de un árbol, la fuerza de la regularización (el parámetro `C` de la logística en scikit-learn es el inverso de la lambda del capítulo 02). Elegirlos es una decisión, y las decisiones se toman con validación, nunca con la prueba.

> **Imagínalo así.** Afinar una guitarra antes del concierto: se prueban las clavijas una por una y se escucha cómo suena, pero en el ensayo, no frente al público. Si afinas durante el concierto, el público escucha cada intento. Los hiperparámetros se afinan en la validación; la prueba es el concierto.

La **búsqueda en rejilla** (*grid search*) prueba todas las combinaciones de una lista de valores y mide cada una con validación cruzada. `GridSearchCV` lo hace, se queda con la mejor y la reentrena con todos los datos de entrenamiento:

```
from sklearn.model_selection import GridSearchCV

rejilla = {"logisticregression__C": [0.001, 0.01, 0.1, 1, 10, 100]}
busca = GridSearchCV(modelo, rejilla, cv=cv, scoring="roc_auc").fit(ent, ent.cancela)
busca.best_params_, busca.best_score_    # C = 0,1 y AUC de validación 0,800
```

Para la logística, la rejilla dice algo útil aunque parezca aburrido: de C = 0,01 a C = 100, todos dan 0,800. Con 15.000 clientes y 22 columnas, la logística no está sobreajustando y la regularización casi no importa. Para k vecinos, en cambio, la misma búsqueda muestra un camino claro: k = 1 da 0,577; k = 15, 0,743; k = 101, 0,778; k = 201, 0,782. El nombre del parámetro lleva el prefijo del paso del pipeline (`logisticregression__`) para que scikit-learn sepa a qué pieza pertenece.

La rejilla crece rápido. Ximena quiso afinar el *gradient boosting* del capítulo 03 con cuatro hiperparámetros: cuatro tasas de aprendizaje, cuatro tamaños de árbol, cuatro mínimos de clientes por hoja y tres números de árboles. Son 192 combinaciones, y con cinco pliegues, 960 entrenamientos. La **búsqueda aleatoria** (*random search*) sortea un número fijo de combinaciones de ese espacio: con `RandomizedSearchCV` y 20 sorteos (100 entrenamientos) encontró una combinación con 0,810 de validación cruzada, que en la prueba dio 0,811, casi lo mismo que la configuración ajustada a mano de las cifras de referencia (0,812).

¿Por qué funciona sortear? Porque casi siempre solo uno o dos hiperparámetros importan de verdad, y la rejilla gasta casi todos sus intentos repitiendo los mismos valores de los que importan mientras varía los que no. Veinte sorteos prueban veinte valores distintos de cada uno. Bergstra y Bengio lo mostraron en 2012 y desde entonces la búsqueda aleatoria es el punto de partida razonable cuando hay más de dos hiperparámetros. Existen métodos que aprenden de los intentos anteriores para elegir el siguiente; bibliotecas como Optuna o Hyperopt los ofrecen, a noviembre de 2026, como ejemplos del mercado.

Dos cuidados. Primero, la mejor puntuación de una búsqueda es optimista: entre 100 configuraciones, alguna sale bien en parte por suerte. Por eso la prueba sigue siendo necesaria, y el capítulo 12 muestra la validación cruzada anidada, que mide también el efecto de elegir. Segundo, el preprocesamiento (escalar, imputar, codificar) va dentro del pipeline que se busca, para que se ajuste en cada pliegue solo con sus datos de entrenamiento; el capítulo 10 explica por qué.

> **Laboratorio interactivo: Validar con scikit-learn en la página**
>
> Los 20.000 clientes del curso, generados en tu navegador con la semilla 42. Elige un ejemplo (la partición que cambia con la semilla, la validación cruzada, pliegues estratificados, el historial partido de tres maneras, la búsqueda en rejilla y la fuga), edítalo y ejecútalo. Antes de cargar Python ves el resultado guardado.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-lab-3

## Fuga de datos: la información del futuro que se cuela

Joaquín armó la extracción con todo lo que había en la base, y el capítulo 01 dejó dos columnas en espera: `gestion_retencion` y `dias_sin_pago`. Ximena las prueba. La logística con `gestion_retencion` sube de 0,798 a 0,892 de AUC; con `dias_sin_pago`, a 0,931; con las dos, a 0,959. Un salto así, en un problema donde ningún modelo honesto pasa de 0,81, no es una buena noticia: es una alarma.

Una **fuga de datos** (*data leakage*) es información que el modelo usa al entrenar y al evaluarse, pero que no tendrá cuando se use de verdad. El modelo aprende algo real (la relación existe en los datos), pero inútil: es como apostar en una carrera ya corrida.

> **Imagínalo así.** Un concurso de pronósticos deportivos donde, por error, la planilla de respuestas trae una columna con el marcador final. Quien la usa acierta todo y gana el concurso. Nadie aprendió nada de fútbol: la información venía del futuro. El día que haya que pronosticar un partido de verdad, esa columna estará vacía.

*Diagrama: **La línea del tiempo de la fuga.** La línea negra es la fecha de corte, el 1 de julio de 2026: a su izquierda, lo que se sabía de cada cliente ese día; entre julio y septiembre, la ventana en la que se observa si cancela. La línea roja punteada es el 5 de octubre, el día de la extracción. `gestion_retencion` se registró dentro de la ventana de la etiqueta y `dias_sin_pago` se contó hasta la extracción: las dos miran el futuro. Abajo, la pregunta que detecta cualquier fuga.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-diagrama-4))

Marisol Cárdenas, la supervisora de las llamadas, dio la pista sin saberlo: «llamar a quien ya pidió la baja no sirve». `gestion_retencion` vale 1 cuando el CRM registró una gestión de retención entre julio y septiembre, y casi todas esas gestiones son clientes que llamaron para darse de baja: la tiene el 55 % de los que cancelan y el 3 % de los demás. No es una señal previa: es la cancelación misma, vista desde la tabla de gestiones. `dias_sin_pago` es más sutil. Se calculó el 5 de octubre, día de la extracción, y no el 1 de julio. Quien canceló en agosto dejó de pagar, así que el 5 de octubre acumula semanas sin pago. La columna parece una variable de facturación inocente; en realidad mide la consecuencia de haber cancelado.

Las fugas tienen tres formas comunes:

- **Fuga de la etiqueta** (*target leakage*): una variable que se registra después de lo que se quiere predecir, o que es la etiqueta disfrazada. Las dos columnas de Joaquín.
- **Contaminación entre entrenamiento y prueba** (*train-test contamination*): calcular algo con todos los datos antes de partir. Escalar con la media de los 20.000 clientes, imputar faltantes con el promedio de todos o elegir las variables más correlacionadas con la etiqueta usando también la prueba. El capítulo 10 la resuelve con pipelines.
- **Fuga por la partición**: el mismo cliente en los dos lados, o el futuro en el entrenamiento, como en la sección anterior.

Lo más peligroso es que **la validación cruzada no detecta la fuga de la etiqueta**: con las dos columnas, la validación cruzada da 0,895 y 0,932, igual de inflada que la prueba, porque todos los pliegues comparten el mismo error. Ninguna técnica de partición protege de una columna que mira el futuro. Lo que protege es una pregunta, hecha columna por columna: **¿este dato existía el 1 de julio, el día en que el modelo tendría que predecir?** Y tres hábitos que la acompañan: desconfiar de un salto grande de desempeño, mirar qué variables pesan más en el modelo (si la más importante es una que nadie esperaba, investigarla; el capítulo 11 da las herramientas) y pedirle al dueño de cada tabla la fecha en que se calcula cada campo.

> **En la práctica.** **La fecha al lado de cada columna.** Ximena le pidió a Joaquín que agregara a la extracción una columna de metadatos que no va al modelo: la fecha en que se calculó cada variable. Ahí quedó escrito lo que ya sospechaban: `dias_sin_pago`, calculada el 5 de octubre, y `gestion_retencion`, registrada entre julio y septiembre. Las dos siguen en la tabla, porque sirven para otros análisis, pero quedan fuera de cualquier modelo de cancelación. Joaquín se comprometió a calcular los días sin pago «al corte» en la próxima extracción, y la plantilla del área trae desde entonces una regla escrita: toda variable se calcula con lo que se sabía en la fecha de corte, y la que no se pueda calcular así, no entra.

## El conjunto de prueba se usa una sola vez

Volvamos a la tabla de quince filas. Cada vez que Ximena miró la prueba y cambió algo, el modelo aprendió un poco de esos 5.000 clientes a través de ella. Ningún coeficiente vio la prueba, pero las decisiones sí. Al final, la mejor fila tiene un número optimista: la mejor de quince mediciones ruidosas tiende a ser una que tuvo suerte. Es la misma razón por la que la mejor puntuación de una búsqueda de hiperparámetros sobrestima.

La regla es simple de decir y difícil de cumplir: **la prueba se mira una vez, al final, con el modelo ya elegido**. Todo lo demás se decide con validación cruzada sobre el entrenamiento. Ximena rehízo el trabajo así: eligió con validación cruzada (logística, 0,800 ± 0,010, y con la búsqueda aleatoria, el *gradient boosting*, 0,810), reentrenó los dos finalistas con los 15.000 clientes y miró la prueba una sola vez: 0,798 y 0,811. Los dos números de prueba se parecen a los de validación, que es justo lo que se espera cuando nadie hizo trampa.

¿Y si ya se rompió el candado? Si la prueba se usó para decidir, deja de ser prueba. Lo honesto es decirlo («este número está algo inflado») y, cuando se pueda, conseguir datos nuevos: en Retención es fácil, porque cada trimestre trae clientes nuevos con su etiqueta. El modelo elegido en julio se puede volver a medir en octubre con clientes que nadie miró. Esa medición en datos posteriores es, además, la primera forma de vigilancia de un modelo en producción, que el curso [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html) lleva mucho más lejos.

### Práctica (en la terminal): Validar sin engañarse, en tu computadora

Vas a correr, sobre los datos del curso, la validación cruzada de la logística, una búsqueda en rejilla de C con la prueba usada una sola vez, el historial partido al azar y por cliente, y la fuga. Necesitas la carpeta `datos-churn` con sus datos y el entorno del capítulo 01.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `validar.py` dentro de `datos-churn`:

```
"""Validación honesta: validación cruzada, búsqueda en rejilla, particiones del historial y la fuga."""
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import (GridSearchCV, GroupKFold, KFold, StratifiedKFold,
                                     cross_val_score, train_test_split)
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]

def logistica(num=NUM):
    prep = ColumnTransformer([("num", StandardScaler(), num),
                              ("cat", OneHotEncoder(handle_unknown="ignore"), CAT)])
    return make_pipeline(prep, LogisticRegression(max_iter=1000))

df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)
cv = StratifiedKFold(5, shuffle=True, random_state=42)

# 1. Validación cruzada sobre los 15.000 de entrenamiento
aucs = cross_val_score(logistica(), ent, ent.cancela, cv=cv, scoring="roc_auc")
print("1. Validación cruzada:", aucs.round(3), f"promedio {aucs.mean():.3f} ± {aucs.std():.3f}")

# 2. Búsqueda en rejilla de C, y la prueba una sola vez al final
busca = GridSearchCV(logistica(), {"logisticregression__C": [0.001, 0.01, 0.1, 1, 10]},
                     cv=cv, scoring="roc_auc").fit(ent, ent.cancela)
auc_prueba = roc_auc_score(pru.cancela, busca.predict_proba(pru)[:, 1])
print("2. Mejor C:", busca.best_params_["logisticregression__C"],
      f"· validación {busca.best_score_:.3f} · prueba (una sola vez) {auc_prueba:.3f}")

# 3. El historial: pliegues al azar frente a pliegues por cliente
h = pd.read_csv("datos/historial.csv")
bosque = make_pipeline(ColumnTransformer([("num", "passthrough", NUM),
                                          ("cat", OneHotEncoder(handle_unknown="ignore"), CAT)]),
                       RandomForestClassifier(100, random_state=42, n_jobs=-1))
azar = cross_val_score(bosque, h, h.cancela, cv=KFold(5, shuffle=True, random_state=42), scoring="roc_auc")
grupo = cross_val_score(bosque, h, h.cancela, cv=GroupKFold(5), groups=h.cliente_id, scoring="roc_auc")
print(f"3. Historial · pliegues al azar {azar.mean():.3f} · pliegues por cliente {grupo.mean():.3f}")

# 4. La fuga: misma validación, con y sin las columnas que miran el futuro
for extra in [[], ["gestion_retencion"], ["dias_sin_pago"]]:
    nombre = "+ " + extra[0] if extra else "modelo honesto"
    auc = cross_val_score(logistica(NUM + extra), ent, ent.cancela, cv=cv, scoring="roc_auc").mean()
    print(f"4. {nombre:20} validación cruzada {auc:.3f}")
```

2. Córrelo (el bosque sobre el historial tarda alrededor de un minuto):

```
# Windows
python validar.py

# macOS y Linux
python3 validar.py
```

3. Cambia `GroupKFold(5)` por `KFold(5, shuffle=True, random_state=42)` en la línea de `grupo`, vuelve a correrlo y compara.

**Qué observar:** la validación cruzada da cinco AUC entre 0,786 y 0,817, con promedio 0,800 ± 0,010. La rejilla elige C = 0,1 con 0,800 de validación, y la prueba, mirada una sola vez, da 0,798: casi lo mismo, porque nadie la usó para decidir. En el historial, los pliegues al azar dan 0,831 y los pliegues por cliente 0,757; al cambiar `GroupKFold` por `KFold`, la diferencia desaparece y los dos números quedan inflados. Las dos fugas suben la validación cruzada a 0,895 y 0,932: la validación no las detecta. Con otras versiones de scikit-learn las cifras pueden variar en el tercer decimal.

## La idea clave

Medir bien es separar usos. El entrenamiento enseña, la validación elige y la prueba informa, una sola vez, al final. La validación cruzada de k pliegues usa todo el entrenamiento para validar y da, además de un promedio, una desviación que dice cuánto confiar en las diferencias. La partición tiene que imitar el uso real: estratificada si las clases están desbalanceadas, por grupo si un cliente aparece varias veces, en el tiempo si el modelo predecirá meses que no han pasado. Los hiperparámetros se buscan con validación cruzada, en rejilla o con sorteos. Y ninguna partición protege de la fuga de la etiqueta: solo la pregunta de si cada dato existía en la fecha de corte.

## Pruébate

### Pruébate

- **¿Para qué sirve el conjunto de validación, si ya existe el de prueba?**
  Respuesta: Para elegir: modelos, hiperparámetros y variables. La prueba no puede usarse para elegir porque dejaría de ser una medición sobre datos que no participaron en ninguna decisión.
- **Dos modelos dan 0,800 ± 0,010 y 0,806 ± 0,012 en validación cruzada de cinco pliegues. ¿Cuál eliges?**
  Respuesta: La diferencia es menor que la desviación entre pliegues, así que la validación no permite decir que uno sea mejor. Conviene preferir el más simple o el más fácil de explicar y mantener.
- **¿Por qué partir el historial al azar por filas infla el AUC?**
  Respuesta: Porque el mismo cliente aparece en varios meses con rasgos casi iguales; al partir por filas, casi todos los clientes de la prueba tienen fotos en el entrenamiento y el modelo los reconoce en vez de predecir. La partición por cliente lo evita.
- **¿Qué diferencia hay entre un parámetro y un hiperparámetro? Da un ejemplo de cada uno.**
  Respuesta: El parámetro lo aprende el modelo de los datos (un coeficiente de la logística); el hiperparámetro se fija antes de entrenar y controla cómo aprende (la k de k vecinos o el C de la logística).
- **Una variable sube el AUC de 0,80 a 0,93. ¿Qué preguntas haces antes de celebrar?**
  Respuesta: Si ese dato existía en la fecha de corte, cuándo y cómo se calcula, y si no es la etiqueta disfrazada. Un salto así en un problema difícil suele ser una fuga.
- **¿Por qué la validación cruzada no detecta `dias_sin_pago`?**
  Respuesta: Porque la fuga está en los datos: todos los pliegues tienen la columna calculada después del corte, así que el modelo la aprovecha en todos y el resultado sale igual de inflado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la validación cruzada dejando uno fuera (*leave-one-out*) y por qué su estimación puede tener mucha varianza aunque use casi todos los datos en cada vuelta?
   Pista: busca «LOOCV bias variance» en el capítulo 5 de «An Introduction to Statistical Learning».
2. ¿Por qué la desviación entre pliegues subestima la incertidumbre real de la validación cruzada?
   Pista: busca el artículo de Bengio y Grandvalet (2004) «No unbiased estimator of the variance of k-fold cross-validation».
3. ¿Qué son la purga y el embargo en la validación de modelos financieros, y qué problema de las particiones en el tiempo resuelven?
   Pista: busca «purged k-fold cross-validation López de Prado».
4. ¿Cómo funciona la optimización bayesiana de hiperparámetros y qué es un estimador de Parzen con estructura de árbol (TPE)?
   Pista: busca la documentación de Optuna sobre sus *samplers*.
5. ¿Qué propone el «holdout reutilizable» para poder consultar varias veces un conjunto de prueba sin inflarlo?
   Pista: busca Dwork y otros, «The reusable holdout», *Science* 2015.

## Para saber más

### Para saber más

- [scikit-learn: Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html) · validación cruzada, pliegues por grupo y en el tiempo, con diagramas de cada partición, en inglés
- [scikit-learn: Tuning the hyper-parameters of an estimator](https://scikit-learn.org/stable/modules/grid_search.html) · GridSearchCV, RandomizedSearchCV y la búsqueda por mitades, en inglés
- [Random Search for Hyper-Parameter Optimization](https://www.jmlr.org/papers/v13/bergstra12a.html) · el artículo de Bergstra y Bengio (2012) sobre por qué sortear le gana a la rejilla, en inglés
- [scikit-learn: Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html) · fugas de datos y cómo evitarlas con pipelines, en inglés
