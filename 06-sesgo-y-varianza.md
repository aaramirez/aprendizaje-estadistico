---
titulo: "Sesgo y varianza, y curvas de aprendizaje"
curso: "Aprendizaje automático"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sesgo y varianza, y curvas de aprendizaje

*Joaquín puede extraer los 150.000 clientes en vez de 20.000, y Ximena podría probar modelos más complejos. Fernando quiere saber cuál de las dos cosas vale la pena. Este capítulo enseña a responderlo antes de gastar: el dilema entre sesgo y varianza, las curvas de validación y de aprendizaje, cómo leerlas para decidir qué cambiar y el doble descenso de los modelos muy grandes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html.

## El dilema sesgo y varianza

La lista de octubre funciona, y Fernando Aguilar quiere mejorarla. Tiene dos ofertas sobre la mesa. Joaquín Varela puede extraer los 150.000 clientes en vez de la muestra de 20.000: dos semanas de trabajo. Y Ximena podría dedicar ese tiempo a probar modelos más complejos que la regresión logística. «¿Qué hacemos primero?», pregunta Fernando. Ximena no lo sabe todavía, pero sabe que hay una forma de averiguarlo sin gastar las dos semanas: preguntarle al modelo qué le falta.

> **Imagínalo así.** Cuatro tiradores practican con la misma escopeta, cada uno con un lote distinto de cartuchos. El primero agrupa los disparos y en el centro. El segundo los agrupa, pero corridos a la izquierda: la mira está desviada y por más que dispare seguirá corrida. El tercero los centra en promedio, pero desparramados: cada lote lo lleva a otro lado. El cuarto, corrido y desparramado. Desviado y desparramado son dos defectos distintos, y se corrigen de maneras distintas: uno ajustando la mira, el otro afirmando el pulso.

*Diagrama: **Sesgo y varianza en cuatro dianas.** Cada punto rojo es la predicción de un mismo tipo de modelo entrenado con una muestra distinta de datos; la cruz negra es el promedio de esas predicciones y el centro de la diana, el valor real. Arriba, sesgo bajo: el promedio cae en el centro. Abajo, sesgo alto: cae corrido. A la izquierda, varianza baja: los puntos quedan juntos. A la derecha, varianza alta: se desparraman. El sobreajuste vive arriba a la derecha y el subajuste, abajo a la izquierda.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-1))

La analogía tiene una traducción precisa. Imagina que pudieras repetir el proyecto muchas veces, cada vez con otra muestra de clientes del mismo mundo, y entrenar el mismo tipo de modelo en cada una. Para un cliente dado obtendrías muchas predicciones. Con ellas se definen dos cantidades:

- **Sesgo** (*bias*): cuánto se aleja el **promedio** de esas predicciones del valor real. Es un error sistemático: el modelo es demasiado rígido para la forma de los datos y se equivoca siempre hacia el mismo lado. Es el subajuste del capítulo 01.
- **Varianza** (*variance*): cuánto se **dispersan** las predicciones de una muestra a otra. Es un error de inestabilidad: el modelo es tan flexible que copia el ruido de cada muestra. Es el sobreajuste.

Y hay un tercer término que ningún modelo toca: el **ruido irreducible** (*irreducible error*), la parte del resultado que las variables no pueden explicar. En el problema de Retención es grande. Aun sabiendo con exactitud que un grupo de clientes cancela el 20 %, no hay forma de saber cuáles cinco de cada veinte se van: depende de cosas que no están en la tabla, como una mudanza o la oferta de un vecino. Por eso ningún modelo del curso pasa de 0,81 de AUC.

Cuando el error se mide al cuadrado, como en la regresión o en el puntaje de Brier del capítulo 05, los tres términos se suman exactamente:

$$
\text{error esperado} = \text{sesgo}^2 + \text{varianza} + \text{ruido}
$$

La demostración está en [Inferencia](https://aaramirez.github.io/mate-inferencia/temario.html); aquí importa la consecuencia. Hacer el modelo más flexible baja el sesgo y sube la varianza; hacerlo más rígido hace lo contrario. No se pueden bajar los dos a la vez cambiando solo la complejidad: hay que encontrar el punto donde la suma es mínima. Eso es el **dilema sesgo y varianza** (*bias-variance tradeoff*).

*Diagrama: **El dilema en una gráfica.** El eje horizontal es la complejidad del modelo: el grado de un polinomio, la profundidad de un árbol o el inverso de k en k vecinos. La curva roja es el sesgo al cuadrado, que baja; la azul, la varianza, que sube; la punteada, el ruido, que no cambia. La curva negra es la suma, el error en datos nuevos, con forma de U y su mínimo en el punto verde. La zona izquierda es el subajuste y la derecha, el sobreajuste. Las formas son ilustrativas.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-2))

En la vida real nunca se tienen cien muestras del mismo mundo: se tiene una. Pero en una simulación sí se pueden sacar cien, porque se conoce la verdad. El laboratorio siguiente usa la tasa real de cancelación según la antigüedad de los clientes de contrato mensual (alta en los primeros meses, con un pico en el primer aniversario y cada vez más baja después), saca cien muestras de clientes y ajusta en cada una un polinomio. Ahí se ven, por fin, el sesgo y la varianza como cosas que se miden.

> **Laboratorio interactivo: Entrena el mismo modelo en cien muestras distintas y mira la dispersión de sus predicciones**
>
> Cien muestras de clientes de contrato mensual, sacadas de la tasa real de cancelación según la antigüedad. En cada una se ajusta un polinomio del grado que elijas. Mira las cien curvas, su promedio y la verdad, y a la derecha cuánto suman el sesgo al cuadrado y la varianza para cada grado. Sube el grado, cambia la cantidad de clientes por muestra y fíjate en qué grado queda el mínimo.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-lab-2

Dos cosas se ven en el laboratorio que conviene retener. Con grado 0 o 1, las cien curvas se parecen mucho entre sí, pero ninguna ve el riesgo de los primeros meses ni el pico del aniversario: sesgo. Con grado 8 o 10 y pocos clientes, cada muestra da una curva distinta, sobre todo en las antigüedades altas, donde hay pocos clientes: varianza. Y el grado que mejor equilibra depende de cuántos datos hay: con más clientes por muestra, la varianza de los modelos flexibles baja y conviene más complejidad. Esa es la idea que convierte el dilema en una herramienta de decisión.

## Curvas de validación: el error contra la complejidad

En un proyecto real no hay cien muestras, pero hay validación cruzada. Una **curva de validación** (*validation curve*) dibuja el desempeño en entrenamiento y en validación para varios valores de un hiperparámetro que controla la complejidad. Es la forma práctica de ver la U de la figura anterior con datos de verdad.

> **Imagínalo así.** Ajustar la presión de las llantas de una bicicleta. Muy bajas, la bici se arrastra en cualquier camino. Muy altas, rebota en cada piedra. Hay que probar varias presiones en el camino que vas a recorrer y quedarte con la que mejor anda, sabiendo que la mejor para el asfalto no es la mejor para la tierra.

En scikit-learn, `validation_curve` hace la validación cruzada para cada valor del hiperparámetro y devuelve los resultados de entrenamiento y de validación. Ximena la corrió con un árbol de decisión, variando la profundidad máxima:

| Profundidad | AUC en entrenamiento | AUC en validación |
|---|---|---|
| 1 | 0,638 | 0,636 |
| 3 | 0,722 | 0,710 |
| 6 | 0,796 | **0,753** |
| 10 | 0,894 | 0,690 |
| 20 | 1,000 | 0,589 |

La tabla se lee de izquierda a derecha en la complejidad. Con profundidad 1, entrenamiento y validación son bajos y casi iguales: el árbol es demasiado simple, sesgo. Al crecer, los dos suben hasta profundidad 6, el mejor punto de validación. Desde ahí, entrenamiento sigue subiendo hasta acertar todo (1,000) mientras validación se desploma: el árbol memoriza, varianza. El **hueco** entre las dos curvas es la medida práctica de la varianza; la distancia de la curva de validación a lo que se necesita, la del sesgo.

Con k vecinos la complejidad va al revés: menos vecinos, más flexible. Con k = 1 el entrenamiento es 1,000 y la validación 0,577; con k = 51, 0,814 y 0,772; con k = 201, 0,795 y 0,782. Aquí la validación casi no deja de subir hasta k muy grande, señal de que con 15.000 clientes y variables tan ruidosas, k vecinos necesita promediar a muchos vecinos para no copiar ruido.

## Curvas de aprendizaje: el error contra la cantidad de datos

La pregunta de Fernando no es sobre complejidad, sino sobre datos: ¿sirve tener más clientes? Para eso está la **curva de aprendizaje** (*learning curve*): el desempeño en entrenamiento y en validación según cuántos ejemplos se usan para entrenar, con la complejidad fija.

> **Imagínalo así.** Un estudiante que prepara un examen con cada vez más ejercicios resueltos. Con tres ejercicios, los resuelve perfecto pero se pierde ante uno nuevo. Con cincuenta, lo que sabe se parece a lo que rinde en ejercicios nuevos. Si a los cincuenta ya rinde igual que a los cuarenta, darle cien no le servirá: lo que le falta no son ejercicios, es otro método de estudio.

La forma típica es siempre la misma. Con pocos datos, el modelo acierta mucho en entrenamiento (le es fácil ajustarse a pocos casos) y poco en validación. Al agregar datos, entrenamiento baja un poco y validación sube. Las dos curvas se acercan. Lo que importa es **dónde** se juntan y **si** siguen acercándose. `learning_curve` las calcula con validación cruzada para los tamaños que le pidas.

*Diagrama: **Dos curvas de aprendizaje reales, dos diagnósticos.** En el eje horizontal, los clientes usados para entrenar, en escala logarítmica, de 300 a 12.000; en el vertical, el AUC con validación cruzada de cinco pliegues. La línea discontinua azul es el entrenamiento y la sólida roja, la validación. A la izquierda, la regresión logística: desde unos 6.000 clientes las dos curvas se juntan en 0,80 y ya no se mueven. A la derecha, el *gradient boosting*: la validación sigue subiendo al final y queda un hueco de 0,03 con el entrenamiento.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-3))

Los números de Ximena:

| Clientes | Logística: entrenamiento | Logística: validación | Boosting: entrenamiento | Boosting: validación |
|---|---|---|---|---|
| 300 | 0,842 | 0,761 | 0,820 | 0,729 |
| 1.000 | 0,809 | 0,783 | 0,939 | 0,757 |
| 3.000 | 0,805 | 0,795 | 0,896 | 0,788 |
| 6.000 | 0,804 | 0,799 | 0,867 | 0,800 |
| 12.000 | 0,804 | 0,800 | 0,839 | 0,808 |

La logística cuenta una historia de **sesgo**. Con 300 clientes tiene un hueco de 0,08 (varianza), pero a los 6.000 ya casi no hay hueco: entrenamiento y validación valen 0,80. Duplicar los datos de 6.000 a 12.000 sube la validación en una milésima. Una recta (en el espacio de las variables escaladas) no puede ver el pico del aniversario, el escalón de la velocidad ni las interacciones del capítulo 01, y más clientes no le van a enseñar a verlas.

El *gradient boosting* cuenta otra. Con pocos datos es peor que la logística (0,729 contra 0,761 con 300 clientes): es más flexible y copia ruido. Pero con más datos la pasa, y a los 12.000 su validación todavía sube y su entrenamiento todavía baja hacia ella. A este modelo más datos sí le servirían, aunque poco: al ritmo de la última duplicación, unas centésimas.

> **Laboratorio interactivo: La curva que dice si faltan datos o falta modelo: agrega datos y complejidad y mira las dos curvas**
>
> Tres mil clientes de contrato mensual con dos variables, la antigüedad y la velocidad entregada, y un modelo de k vecinos que se entrena de verdad en tu navegador. A la izquierda, la curva de aprendizaje para el k que elijas; a la derecha, la curva de validación para la cantidad de clientes que elijas. El error es el puntaje de Brier, así que aquí más bajo es mejor. Pon k = 1 y mira el hueco; sube k y agrega clientes y mira cómo se cierra.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-lab-1

> **Un caso real.** **Más datos le ganaron a mejores algoritmos.** En 2001, Michele Banko y Eric Brill, investigadores de Microsoft, compararon varios algoritmos en una tarea de lenguaje: elegir la palabra correcta entre pares que se confunden, como *then* y *than*. Al darles cada vez más texto de entrenamiento, de un millón a mil millones de palabras, todos mejoraron sin parar, y el orden entre algoritmos cambió: algunos de los peores con pocos datos quedaron entre los mejores con muchos. Sus curvas de aprendizaje todavía subían al final. El trabajo inspiró el ensayo «La irrazonable efectividad de los datos» de Halevy, Norvig y Pereira (2009). La lección tiene letra chica: vale para problemas donde las curvas siguen subiendo, como el lenguaje. En problemas como el de Retención, donde la curva se aplana pronto por el ruido, más datos rinden poco.

## Diagnosticar: ¿más datos, más variables o un modelo distinto?

Con las dos curvas sobre la mesa, el diagnóstico se vuelve una lectura casi mecánica. No dice qué modelo usar, pero sí qué tipo de cambio puede ayudar y cuál es tiempo perdido.

*Diagrama: **Del síntoma al remedio.** Arriba, el punto de partida: mirar juntas las curvas de entrenamiento y de validación. A la izquierda, hueco grande entre las dos: varianza, con sus remedios. Al centro, las dos curvas malas y juntas, cerca de la línea base: sesgo, donde más datos no ayudan. A la derecha, una validación sospechosamente buena: posible fuga, que se investiga con las herramientas del capítulo 04. Abajo, en qué rama cae cada ejemplo del curso.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-5))

**Si hay varianza** (hueco grande, el modelo acierta mucho más en lo que vio): más datos ayudan, si la curva de aprendizaje todavía sube; también regularizar más (subir lambda en ridge o lasso, como en el capítulo 02), simplificar el modelo (menos profundidad, más vecinos), quitar variables que solo aportan ruido o promediar muchos modelos, que es lo que hacen los bosques del capítulo 07.

**Si hay sesgo** (las dos curvas juntas y por debajo de lo que se necesita): más datos **no** ayudan, y es el error más caro de no diagnosticar. Ayudan las mejores variables (el capítulo 10 crea variables a partir de fechas, proporciones y agregados), un modelo más flexible (árboles y *boosting* en el capítulo 07, kernels en el 08), menos regularización o agregar términos que el modelo no puede construir solo, como las interacciones del capítulo 02.

**Si la validación es demasiado buena**, antes de celebrar, se revisa la fuga. Un AUC de 0,96 en un problema que nadie resuelve por encima de 0,81 es la logística con `gestion_retencion` y `dias_sin_pago`, no un descubrimiento.

Hay un cuarto caso que las curvas también muestran: las dos se juntan en un valor alto y estable. Ahí lo que queda es casi todo ruido irreducible, y el mejor uso del tiempo ya no es el modelo, sino la decisión que se toma con él, como el umbral del capítulo 05.

> **En la práctica.** **La respuesta para Fernando.** Ximena llevó las dos curvas de aprendizaje a la reunión. «Si seguimos con la logística, los 150.000 clientes no nos dan nada: la curva está plana desde los 6.000. El *gradient boosting* sí aprovecharía más datos, pero poco. Lo que más promete es darle al modelo información que hoy no tiene.» Fernando aprobó otra cosa: que Joaquín, en vez de extraer más filas, sume columnas nuevas, como el historial de pagos «al corte» y las interacciones con la app por semana. Ximena se quedó con dos tareas: probar los ensambles de árboles y construir variables mejores, los temas de los capítulos 07 y 10.

> **Laboratorio interactivo: Curvas de aprendizaje y de validación con scikit-learn en la página**
>
> Los 20.000 clientes del curso, generados en tu navegador. Elige un ejemplo (la curva de aprendizaje de la logística, la del *gradient boosting*, la curva de validación de un árbol y la dispersión de las predicciones de un árbol entrenado con treinta muestras distintas), edítalo y ejecútalo. Antes de cargar Python ves el resultado guardado.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-lab-3

### Práctica (en la terminal): Las curvas que diagnostican, en tu computadora

Vas a calcular las curvas de aprendizaje de la logística y del *gradient boosting* y la curva de validación de un árbol según su profundidad, y a guardarlas en una imagen. Entra a `datos-churn` y activa el entorno, como en el capítulo 01.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `curvas.py`:

```
"""Curvas de aprendizaje y de validación para diagnosticar sesgo y varianza."""
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedKFold, learning_curve, train_test_split, validation_curve
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.tree import DecisionTreeClassifier

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)

def prep():
    return ColumnTransformer([("num", StandardScaler(), NUM),
                              ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), CAT)])

cv = StratifiedKFold(5, shuffle=True, random_state=42)
modelos = {"logística": make_pipeline(prep(), LogisticRegression(max_iter=1000)),
           "gradient boosting": make_pipeline(prep(), HistGradientBoostingClassifier(
               learning_rate=0.05, max_leaf_nodes=8, min_samples_leaf=100, max_iter=180, random_state=42))}
fig, ax = plt.subplots(1, 3, figsize=(14, 4), sharey=True)
for i, (nombre, m) in enumerate(modelos.items()):
    n, e, v = learning_curve(m, ent, ent.cancela, cv=cv, scoring="roc_auc", n_jobs=-1,
                             train_sizes=[300, 1000, 3000, 6000, 12000], shuffle=True, random_state=42)
    print(f"Curva de aprendizaje · {nombre}")
    print(pd.DataFrame({"clientes": n, "entrenamiento": e.mean(1).round(3),
                        "validación": v.mean(1).round(3)}).to_string(index=False), "\n")
    ax[i].plot(n, e.mean(1), "--o", label="entrenamiento")
    ax[i].plot(n, v.mean(1), "-o", label="validación")
    ax[i].set(title=f"Aprendizaje: {nombre}", xscale="log", xlabel="clientes")
    ax[i].legend()

prof = [1, 2, 3, 4, 6, 8, 10, 15, 20]
e, v = validation_curve(make_pipeline(prep(), DecisionTreeClassifier(random_state=42)), ent, ent.cancela,
                        param_name="decisiontreeclassifier__max_depth", param_range=prof,
                        cv=cv, scoring="roc_auc", n_jobs=-1)
print("Curva de validación · árbol de decisión")
print(pd.DataFrame({"profundidad": prof, "entrenamiento": e.mean(1).round(3),
                    "validación": v.mean(1).round(3)}).to_string(index=False))
ax[2].plot(prof, e.mean(1), "--o", label="entrenamiento")
ax[2].plot(prof, v.mean(1), "-o", label="validación")
ax[2].set(title="Validación: árbol", xlabel="profundidad máxima")
ax[2].legend()
ax[0].set_ylabel("AUC")
fig.tight_layout()
fig.savefig("curvas.png", dpi=110)
print("Gráficas en curvas.png")
```

2. Córrelo (tarda uno o dos minutos) y abre `curvas.png`:

```
# Windows
python curvas.py

# macOS y Linux
python3 curvas.py
```

3. Cambia `max_leaf_nodes=8` por `max_leaf_nodes=64` y `min_samples_leaf=100` por `min_samples_leaf=5` en el *gradient boosting*, vuelve a correrlo y mira qué le pasa al hueco entre las dos curvas.

**Qué observar:** en la logística, entrenamiento y validación terminan en 0,804 y 0,800: curvas juntas y planas, sesgo. En el *gradient boosting*, la validación sube hasta 0,808 y el entrenamiento baja hasta 0,839: todavía hay hueco y la validación sigue subiendo. En el árbol, la validación es máxima con profundidad 6 (0,753) y cae a 0,589 con profundidad 20, mientras el entrenamiento llega a 1,000. Con el *boosting* más flexible del paso 3, el entrenamiento llega a 1,000 hasta con 6.000 clientes y la validación final baja a 0,794: el hueco crece de 0,03 a 0,15, más varianza. Con otras versiones de scikit-learn las cifras pueden variar en el tercer decimal.

## El doble descenso en los modelos grandes

La U del dilema describe bien los modelos de este curso. Pero los modelos muy grandes, como las redes neuronales con millones de parámetros, hacen algo que durante décadas pareció imposible: tienen muchos más parámetros que ejemplos, aciertan todo en entrenamiento y aun así generalizan bien. En 2019, Mikhail Belkin y sus colegas mostraron que, si se sigue agrandando el modelo más allá del punto de sobreajuste, el error de prueba puede **volver a bajar**. Lo llamaron **doble descenso** (*double descent*).

> **Imagínalo así.** Dibujar una curva que pase por veinte puntos. Con un lápiz rígido no llegas a todos (sesgo). Con justo la flexibilidad para tocar los veinte, la curva hace piruetas violentas entre punto y punto (el peor caso). Con muchísima más flexibilidad, hay infinitas curvas que tocan los veinte puntos, y si eliges la más suave de todas, vuelve a verse razonable.

*Diagrama: **El doble descenso.** En el eje horizontal, el tamaño del modelo; en el vertical, el error. La línea discontinua azul es el entrenamiento, que llega a cero en el umbral de interpolación, cuando el modelo tiene justo los parámetros para pasar por todos los ejemplos. La línea roja es el error de prueba: baja, sube hasta un pico en ese umbral y vuelve a bajar en el régimen sobreparametrizado. A la izquierda del pico, la U clásica de este capítulo. La forma es ilustrativa.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-4))

El pico está en el **umbral de interpolación** (*interpolation threshold*): el tamaño en que el modelo apenas alcanza a pasar por todos los puntos de entrenamiento, y lo hace de la peor manera posible. Más allá, entre todas las soluciones que memorizan, el algoritmo de entrenamiento tiende a encontrar las más suaves, y eso funciona como una regularización que nadie programó. Nakkiran y otros mostraron el mismo fenómeno en redes profundas en 2019, también al aumentar las épocas de entrenamiento o al cambiar la cantidad de datos.

¿Contradice el capítulo? No: lo extiende. Para los modelos clásicos y tabulares como los de Retención, que viven a la izquierda del pico, la U y las curvas de este capítulo siguen siendo la herramienta. El doble descenso explica por qué las redes enormes no obedecen la intuición clásica, y se estudia a fondo en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html). La lección que sí se lleva a cualquier modelo es la del capítulo: antes de decidir qué cambiar, mide las dos curvas.

## La idea clave

El error de un modelo en datos nuevos tiene tres partes: el sesgo, que es lo que se equivoca en promedio por ser demasiado rígido; la varianza, que es cuánto cambia de una muestra a otra por ser demasiado flexible; y el ruido, que ningún modelo baja. La curva de validación muestra el dilema contra la complejidad, con su punto de equilibrio. La curva de aprendizaje muestra si más datos ayudarían: si las dos curvas ya se juntaron, no. Leídas juntas, dicen qué hacer: con varianza, más datos o más regularización; con sesgo, mejores variables o un modelo más flexible; con una validación demasiado buena, buscar la fuga. Se leen las curvas antes de decidir qué cambiar.

## Pruébate

### Pruébate

- **Un modelo da 0,99 de AUC en entrenamiento y 0,70 en validación. ¿Sesgo o varianza, y qué probarías?**
  Respuesta: Varianza: el hueco es enorme. Probaría regularizar más, simplificar el modelo o, si la curva de aprendizaje todavía sube, conseguir más datos.
- **La curva de aprendizaje de la logística está plana desde 6.000 clientes, con entrenamiento y validación en 0,80. ¿Sirve extraer los 150.000?**
  Respuesta: No para ese modelo: las curvas ya se juntaron y no se mueven, es sesgo. Sirve más agregar variables o usar un modelo más flexible.
- **¿Por qué con k = 1 el AUC de entrenamiento de k vecinos es 1,000?**
  Respuesta: Porque cada cliente de entrenamiento es su propio vecino más cercano: el modelo devuelve su propia etiqueta y acierta siempre. No dice nada de cómo le irá con clientes nuevos.
- **En la curva de validación del árbol, ¿por qué la profundidad 6 es mejor que la 20 aunque la 20 acierta todo en entrenamiento?**
  Respuesta: Porque lo que importa es la validación: con profundidad 6 es 0,753 y con 20, 0,589. El árbol de profundidad 20 memoriza a los clientes de entrenamiento y no generaliza.
- **¿Qué es el ruido irreducible en el problema de Retención y qué consecuencia tiene?**
  Respuesta: Es la parte de la cancelación que las variables no explican (una mudanza, una oferta de la competencia que nadie registró). Pone un techo: ningún modelo pasa de cerca de 0,81 de AUC, por más datos o complejidad que tenga.
- **¿Qué pasa en el umbral de interpolación del doble descenso?**
  Respuesta: El modelo tiene justo los parámetros para pasar por todos los ejemplos de entrenamiento y lo hace con una solución muy inestable: el error de prueba alcanza un pico. Con modelos mucho más grandes, vuelve a bajar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la dimensión de Vapnik-Chervonenkis (VC) y qué dice sobre cuántos datos necesita un modelo para generalizar?
   Pista: busca «VC dimension generalization bound».
2. ¿Cómo se descompone en sesgo y varianza el error de clasificación cuando se cuenta con aciertos y errores (pérdida 0-1) en vez de errores al cuadrado?
   Pista: busca «Domingos unified bias-variance decomposition».
3. ¿Qué es el *grokking*, el fenómeno en que una red generaliza de golpe mucho después de haber memorizado el entrenamiento?
   Pista: busca el artículo de Power y otros (2022).
4. ¿Qué son las leyes de escala de los modelos de lenguaje y qué relación tienen con las curvas de aprendizaje?
   Pista: busca «Kaplan scaling laws 2020» y «Chinchilla».
5. ¿Qué es la regularización implícita del descenso de gradiente y por qué ayuda a explicar el segundo descenso?
   Pista: busca «implicit regularization gradient descent minimum norm».

## Para saber más

### Para saber más

- [scikit-learn: Validation curves](https://scikit-learn.org/stable/modules/learning_curve.html) · validation_curve y learning_curve, con ejemplos de sesgo y varianza, en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · el capítulo 2 explica el dilema sesgo y varianza con gráficas, en inglés
- [Reconciling modern machine learning practice and the bias-variance trade-off](https://arxiv.org/abs/1812.11118) · el artículo de Belkin y otros sobre el doble descenso, en inglés
- [Deep Double Descent](https://arxiv.org/abs/1912.02292) · Nakkiran y otros, el doble descenso en redes profundas, en inglés
