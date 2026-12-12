---
titulo: "Métricas: matriz de confusión, ROC y calibración"
curso: "Aprendizaje automático"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Métricas: matriz de confusión, ROC y calibración

*«El modelo acierta en el 87 % de los clientes», le dice Ximena a Fernando. Marisol hace la pregunta incómoda: «¿y a cuántos de los que se van encuentra?». A 16 de cada 100. Este capítulo enseña a leer la matriz de confusión, a mover el umbral, a comparar modelos con las curvas ROC y PR, a revisar si las probabilidades dicen la verdad y a elegir la métrica por lo que cuesta cada error.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html.

## La matriz de confusión

Con la validación del capítulo 04 en orden, Ximena presenta la regresión logística en la reunión de Retención: exactitud de 87,1 % en los 5.000 clientes de prueba. Fernando Aguilar asiente. Marisol Cárdenas, que dirige a los 12 agentes que llaman a los clientes, pregunta otra cosa: «De los que se van, ¿a cuántos me encuentra la lista?». Ximena busca el dato: de 687 que cancelan, la lista encuentra a 111. Dieciséis de cada cien.

La exactitud no mentía, pero contestaba otra pregunta. Para saber qué le pasa a cada cliente hace falta mirar los aciertos y los errores por separado.

> **Imagínalo así.** Un detector de humo puede fallar de dos maneras. Puede sonar cuando alguien tuesta pan, una falsa alarma que molesta pero no hace daño grave. O puede quedarse callado durante un incendio, un error que puede costarlo todo. Decir «el detector acierta el 99 % de los días» no dice nada útil: casi ningún día hay incendio. Lo que importa es cuántos incendios detecta y cuántas falsas alarmas da.

La **matriz de confusión** (*confusion matrix*) cuenta los cuatro casos posibles cuando un modelo responde sí o no. Se llama **positivo** al caso que interesa encontrar, aquí «cancela», sin que eso signifique que sea bueno:

- **Verdadero positivo** (*true positive*, VP): el modelo dice «cancela» y el cliente cancela. Una llamada útil.
- **Falso negativo** (*false negative*, FN): dice «se queda» y el cliente cancela. Se fue sin que nadie lo llamara.
- **Falso positivo** (*false positive*, FP): dice «cancela» y el cliente se iba a quedar. Una llamada y un descuento de más.
- **Verdadero negativo** (*true negative*, VN): dice «se queda» y se queda.

*Diagrama: **La matriz de confusión y lo que se calcula con ella.** A la izquierda, la matriz de la regresión logística con el umbral 0,5 en los 5.000 clientes de prueba: las filas son lo que pasó y las columnas, lo que predijo el modelo. En verde, los aciertos (111 y 4.244); en rojo, los errores (576 y 69). La columna izquierda son los 180 clientes que Marisol llamaría. A la derecha, cada métrica con su fórmula, el cálculo con estos números y la pregunta que responde.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-diagrama-1))

En scikit-learn, `confusion_matrix(y, prediccion)` devuelve la matriz con las filas en el orden de las clases, 0 y luego 1: arriba a la izquierda quedan los verdaderos negativos y abajo a la derecha los verdaderos positivos. Es el mismo contenido que la figura, en otro orden. Conviene acostumbrarse a mirar siempre la matriz completa antes que cualquier resumen: cuatro números dicen todo lo que un modelo de dos clases hizo en un conjunto de datos.

## Exactitud, precisión, exhaustividad y F1

De la matriz salen las métricas de uso diario. Cada una responde una pregunta distinta, y el error más común es usar una cuando la pregunta del negocio es otra.

**Exactitud** (*accuracy*): la parte de clientes bien clasificados, $(VP + VN) / \text{total}$. La logística da 0,871. Pero la línea base del capítulo 01, decir que nadie cancela, da 0,863 sin encontrar a nadie. Con clases desbalanceadas, la exactitud premia al modelo que casi siempre dice «se queda».

**Precisión** (*precision*): de los que el modelo marca, cuántos cancelan de verdad, $VP / (VP + FP)$. Con el umbral 0,5, 111 de 180: 0,617. Le importa a Marisol, porque cada llamada inútil cuesta.

**Exhaustividad** (*recall*), también llamada **sensibilidad** (*sensitivity*) o tasa de verdaderos positivos: de los que cancelan, cuántos encuentra el modelo, $VP / (VP + FN)$. 111 de 687: 0,162. Le importa a Fernando, porque cada cliente que se va sin llamada es dinero perdido.

**F1** (*F1 score*): la **media armónica** (*harmonic mean*) de precisión y exhaustividad, $2 \cdot P \cdot E / (P + E)$. A diferencia del promedio común, castiga que una de las dos sea baja: con 0,617 y 0,162, el promedio sería 0,39 pero el F1 es 0,256. Sirve para resumir en un número cuando no hay costos claros, y por eso mismo hay que usarlo con cuidado: supone que los dos errores pesan parecido.

Dos métricas más miran a los que se quedan. La **especificidad** (*specificity*), $VN / (VN + FP)$, dice cuántos de los que se quedan fueron bien dejados en paz: 0,984. Su complemento, la **tasa de falsos positivos** (*false positive rate*), 0,016, es el eje horizontal de la curva ROC que viene más adelante.

Con estas métricas, la regla de Fernando (llamar a quien tiene dos o más reclamos en 90 días) se puede comparar de igual a igual: en la prueba marca a 591 clientes, con precisión 0,244 y exhaustividad 0,210. Encuentra más clientes que la logística con el umbral 0,5, pero con la mitad de precisión. ¿Cuál es mejor? Todavía no se puede decir: depende de dónde se ponga el umbral y de cuánto cueste cada error. Las dos secciones siguientes y la última del capítulo lo resuelven.

`classification_report` imprime todas estas métricas para cada clase de una vez, y es lo primero que conviene mirar después de la matriz.

## El umbral de decisión

La logística no responde «cancela» o «se queda». Responde una probabilidad para cada cliente, y alguien decide desde qué probabilidad se llama. Ese corte es el **umbral de decisión** (*decision threshold*). El método `predict` de scikit-learn usa 0,5 sin preguntarle a nadie; `predict_proba` devuelve las probabilidades y deja la decisión en tus manos.

> **Imagínalo así.** La sensibilidad de un detector de metales en un aeropuerto. Muy sensible, suena con un cinturón y la fila se vuelve eterna. Poco sensible, no suena con nada y pasan cosas que no deberían. El aparato es el mismo; lo que cambia es dónde está la perilla. Y la perilla no la decide el fabricante: la decide el aeropuerto según lo que le cueste cada error.

En el problema de Retención, el 0,5 es un umbral muy alto. La tasa de cancelación es de 13,7 %, así que pocos clientes llegan a una probabilidad de 50 %: solo 180 de 5.000. Al bajar el umbral se marca a más gente, se encuentra a más de los que se van y se llama a más de los que se quedaban:

| Umbral | Llamadas | Aciertos (VP) | Precisión | Exhaustividad |
|---|---|---|---|---|
| 0,5 | 180 | 111 | 0,617 | 0,162 |
| 0,3 | 622 | 283 | 0,455 | 0,412 |
| 0,243 | 882 | 351 | 0,398 | 0,511 |
| 0,1 | 2.266 | 567 | 0,250 | 0,825 |

Precisión y exhaustividad se mueven en sentido contrario: no hay umbral que mejore las dos. El modelo es el mismo en todas las filas; lo único que cambia es la decisión que se toma con él. Por eso tiene sentido separar dos preguntas: qué tan bien **ordena** el modelo a los clientes del más al menos riesgoso, y dónde conviene **cortar** esa lista. La primera la responden las curvas de la sección siguiente; la segunda, los costos.

> **Laboratorio interactivo: Mueve el umbral y mira la matriz de confusión y el punto sobre la curva ROC**
>
> Las probabilidades reales de tres modelos en los 5.000 clientes de prueba. Mueve el umbral y mira cómo cambian la matriz, las métricas y el punto rojo sobre las curvas ROC y de precisión y exhaustividad. El rombo gris es la regla de Fernando: busca un umbral que la supere en precisión y en exhaustividad a la vez. Cambia de modelo y observa que el AUC no depende del umbral.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-lab-1

## Curva ROC y área bajo la curva; curva de precisión y exhaustividad

Si se recorren todos los umbrales, de 1 a 0, y para cada uno se dibuja un punto con la tasa de falsos positivos en el eje horizontal y la exhaustividad en el vertical, se obtiene la **curva ROC** (*Receiver Operating Characteristic*, característica operativa del receptor). El nombre viene de los radares de la Segunda Guerra Mundial, donde había que distinguir aviones de ruido. La curva empieza en (0, 0), con un umbral tan alto que nadie es marcado, y termina en (1, 1), cuando todos lo son. Un modelo que adivina al azar queda sobre la diagonal; uno perfecto sube derecho hasta (0, 1).

*Diagrama: **Las dos curvas de la regresión logística, con datos reales.** A la izquierda, la curva ROC (azul) con el área bajo ella sombreada, la diagonal del azar y los puntos de los umbrales 0,5 y 0,243: bajar el umbral mueve el punto hacia arriba y a la derecha. A la derecha, la curva de precisión y exhaustividad con la línea del azar en 13,7 %, la tasa de cancelación: la precisión empieza alta con los pocos clientes más riesgosos y cae a medida que se marca a más gente.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-diagrama-2))

El **área bajo la curva ROC** (*area under the curve*, AUC) resume la curva en un número entre 0,5 (azar) y 1 (perfecto). Tiene una lectura concreta: es la probabilidad de que, tomando al azar un cliente que cancela y uno que se queda, el modelo le dé más riesgo al que cancela. La logística tiene AUC 0,798: acierta ese orden en cerca de 8 de cada 10 parejas. El *gradient boosting* del capítulo 03 llega a 0,812 y k vecinos con k = 15, a 0,751. El AUC compara modelos sin elegir un umbral y no cambia si las probabilidades se estiran o se encogen mientras el orden se mantenga.

Su debilidad aparece con clases muy desbalanceadas. El eje horizontal divide los falsos positivos entre los 4.313 clientes que se quedan, un número grande, así que cientos de llamadas inútiles se ven como un movimiento pequeño. La **curva de precisión y exhaustividad** (*precision-recall curve*, curva PR) pone la exhaustividad en el eje horizontal y la precisión en el vertical, y por eso muestra justo lo que le preocupa a Marisol: cuánto se ensucia la lista al querer encontrar a más. Su resumen es la **precisión promedio** (*average precision*, AP). La logística tiene 0,421, contra 0,137 de un modelo al azar (que es la tasa de cancelación); el *gradient boosting*, 0,452.

Otra manera de leer lo mismo, que los equipos de negocio entienden enseguida: ordenar a los 5.000 clientes por riesgo y partirlos en diez tramos de 500. En el primer tramo, el 10 % más riesgoso, cancela el 47,4 %; en el segundo, el 28,2 %; en el último, casi nadie. Si Marisol solo pudiera hacer 500 llamadas, llamaría a ese primer tramo y encontraría a 237 de los 687 que se van. Esta **precisión en los primeros k** (*precision at k*) es la métrica natural cuando la capacidad de acción es fija.

## Calibración: cuando el modelo dice 70 %, ¿pasa 70 % de las veces?

El AUC dice si el modelo ordena bien. No dice si sus probabilidades significan lo que dicen. Un modelo que da 0,9 a los riesgosos y 0,8 a los demás puede ordenar perfecto y, aun así, exagerar todo. Para usar las probabilidades en cuentas de dinero, como en la sección final, hace falta otra cualidad: la **calibración** (*calibration*).

> **Imagínalo así.** Un pronóstico del tiempo está bien calibrado si, de todos los días en que anunció 30 % de lluvia, llovió más o menos en 3 de cada 10. Si anunció 30 % y llovió en 8 de cada 10, el pronosticador puede ser bueno para decir qué días son más lluviosos que otros, pero sus porcentajes no sirven para decidir si llevar paraguas.

Para revisarla se arma un **diagrama de calibración** (*reliability diagram*): se ordena a los clientes por la probabilidad que da el modelo, se los parte en grupos (por ejemplo, diez de igual tamaño) y en cada grupo se compara la probabilidad promedio que dijo el modelo con la proporción que de verdad canceló. Si los puntos caen sobre la diagonal, el modelo está calibrado. En scikit-learn lo calcula `calibration_curve`.

La logística de Ximena está bien calibrada: en su grupo más riesgoso dice 0,49 y cancela el 0,47; en el de 0,18, cancela el 0,19. No es casualidad: la logística se entrena minimizando la **pérdida logarítmica** (*log loss*), que castiga directamente las probabilidades mal puestas. En cambio, la logística con `class_weight="balanced"` del capítulo 03, que da más peso a los que cancelan para marcar a más gente, tiene exactamente el mismo AUC (0,798) y probabilidades infladas: en promedio dice 39,8 % cuando la tasa real es 13,7 %, y en su grupo más riesgoso dice 0,85 cuando cancela el 0,48. Ordena igual de bien; sus números no sirven para calcular ganancias.

Una medida de un solo número es el **puntaje de Brier** (*Brier score*): el error cuadrático promedio entre la probabilidad y lo que pasó (1 si canceló, 0 si no). Más bajo es mejor. La logística tiene 0,098; decir 13,7 % a todos daría 0,119; la logística balanceada, 0,183, peor que no saber nada. El puntaje lo propuso el meteorólogo Glenn Brier en 1950, precisamente para evaluar pronósticos de lluvia.

Un modelo descalibrado se puede **recalibrar**: se le pone encima una función que corrige sus probabilidades sin cambiar el orden de los clientes. El **escalado de Platt** (*Platt scaling*) ajusta una pequeña regresión logística sobre la probabilidad original; la **regresión isotónica** (*isotonic regression*) ajusta una escalera que solo puede subir. En scikit-learn las dos están en `CalibratedClassifierCV`, que ajusta la corrección con datos que el modelo no usó para aprender. Si se calibra con los mismos datos con que se evalúa, el resultado sale optimista: es la regla del capítulo 04 otra vez.

> **Laboratorio interactivo: Calibración: cuando el modelo dice una probabilidad, ¿cuántos cancelan de verdad?**
>
> El diagrama de calibración de cuatro modelos en clientes de prueba. Compara la logística con la balanceada: el mismo orden y probabilidades muy distintas. Prueba k vecinos y el *gradient boosting*, cambia el número de grupos y pulsa «Recalibradas con Platt» para corregir las probabilidades con la otra mitad de los datos. Mira el puntaje de Brier en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-lab-3

> **Un caso real.** **Los pronosticadores de lluvia que sí estaban calibrados.** En 1977, los estadísticos Allan Murphy y Robert Winkler revisaron miles de pronósticos de precipitación del Servicio Meteorológico Nacional de Estados Unidos, que desde fines de los años sesenta se publicaban como probabilidades. Encontraron que los pronosticadores estaban notablemente bien calibrados: cuando decían 30 %, llovía cerca del 30 % de las veces, y así en casi toda la escala. El estudio se volvió la referencia de que las probabilidades pueden y deben verificarse contra lo que pasa, y su método es el mismo diagrama de calibración que hoy se usa con los modelos.

## Métricas de regresión: MAE, RMSE y R²

Cuando la respuesta es un número, como el consumo de datos del capítulo 02, no hay matriz de confusión: el error de cada cliente es la distancia entre lo predicho y lo real. Las métricas difieren en cómo suman esas distancias.

> **Imagínalo así.** Dos repartidores llegan tarde. Uno llega 10 minutos tarde todos los días; el otro llega a tiempo casi siempre y un día llega con dos horas de retraso. En promedio de minutos pueden quedar parecidos, pero si a ti te importa sobre todo no quedarte sin almuerzo un día, preferirás al primero. Elegir la métrica es decir cuánto te duele un error grande.

- **Error absoluto medio** (*mean absolute error*, MAE): el promedio de las distancias, $\frac{1}{n}\sum |y - \hat{y}|$. Se lee en las unidades de la respuesta. La regresión lineal del capítulo 02, entrenada con 300 clientes, tiene MAE de 74,3 GB en la prueba: en promedio se equivoca en unos 74 GB por cliente.
- **Raíz del error cuadrático medio** (*root mean squared error*, RMSE): eleva cada error al cuadrado, promedia y saca la raíz, $\sqrt{\frac{1}{n}\sum (y - \hat{y})^2}$. También en GB, pero pesa más los errores grandes: 98,8 GB para el mismo modelo. Cuanto más se separan RMSE y MAE, más errores grandes hay.
- **Coeficiente de determinación** (*coefficient of determination*, R²): cuánto mejor es el modelo que predecir siempre la media, $R^2 = 1 - \frac{\sum (y - \hat{y})^2}{\sum (y - \bar{y})^2}$. Vale 1 si acierta todo, 0 si es igual que la media y puede ser negativo si es peor, como el polinomio sin freno del capítulo 02. La lineal tiene 0,458.

La línea base también existe aquí: predecir la media del entrenamiento para todos da MAE de 105,1 GB, RMSE de 134,6 GB y R² prácticamente 0. Un modelo de regresión se juzga contra eso, igual que uno de clasificación se juzga contra «nadie cancela».

Hay una métrica popular que conviene usar con cuidado: el **error porcentual absoluto medio** (*mean absolute percentage error*, MAPE), que divide cada error por el valor real. Es fácil de comunicar («nos equivocamos en 20 %»), pero explota cuando hay valores reales cercanos a cero, como un cliente que casi no consumió datos. Y siempre que se pueda, conviene traducir el error a la decisión: si el consumo predicho sirve para ofrecer un cambio de plan, lo que importa es a cuántos clientes se les ofrece el plan equivocado.

## El costo de cada error: elegir la métrica por el negocio

La pregunta de la reunión sigue abierta: ¿qué umbral? Ninguna métrica de las anteriores la responde sola. La responde el negocio, con los números que Fernando y Marisol conocen y que el capítulo 01 dejó escritos:

- un cliente que se va vale **US$ 360**, doce meses de margen de US$ 30;
- la acción de retención, la llamada más el descuento, cuesta **US$ 35** por cliente contactado;
- la oferta convence al **40 %** de los que iban a cancelar.

De ahí sale el valor de cada casilla de la matriz. Un verdadero positivo gana $0{,}40 \times 360 - 35 = 109$ dólares. Un falso positivo cuesta 35: la llamada y el descuento para alguien que se quedaba igual. Un falso negativo cuesta 109: la ganancia que se pierde por no llamar. Un verdadero negativo no cuesta nada. La **ganancia** de una lista es $109 \cdot VP - 35 \cdot FP$.

*Diagrama: **Del costo de cada error al umbral.** De izquierda a derecha: los datos del negocio, que ponen Fernando y Marisol; el valor de cada tipo de acierto y de error; la cuenta que da el umbral, y la ganancia en los 5.000 clientes de prueba con cada estrategia. Abajo, una guía para elegir la métrica según qué error sea más caro.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-diagrama-3))

Si las probabilidades están calibradas, el umbral se puede calcular antes de mirar ningún dato. Llamar a un cliente con probabilidad $p$ de cancelar gana en promedio $p \times 109$ y cuesta en promedio $(1 - p) \times 35$. Conviene llamar cuando lo primero supera a lo segundo, es decir, cuando

$$
p > \frac{35}{35 + 109} = 0{,}243
$$

En la prueba, ese umbral da la mejor ganancia de la tabla:

| Estrategia | Llamadas | Aciertos | Ganancia |
|---|---|---|---|
| Llamar a nadie | 0 | 0 | US$ 0 |
| Llamar a todos | 5.000 | 687 | −US$ 76.072 |
| Regla de Fernando (2 o más reclamos) | 591 | 144 | US$ 51 |
| Logística, umbral 0,5 | 180 | 111 | US$ 9.684 |
| Logística, umbral 0,3 | 622 | 283 | US$ 18.982 |
| **Logística, umbral 0,243** | **882** | **351** | **US$ 19.674** |
| Logística, umbral 0,1 | 2.266 | 567 | US$ 2.338 |

Tres lecturas. Primero, el mismo modelo duplica la ganancia solo por cambiar el umbral de 0,5 a 0,243: la decisión vale tanto como el modelo. Segundo, la regla de Fernando, que encuentra a más clientes que la logística con 0,5, casi no gana dinero: llama a demasiada gente que se iba a quedar. Tercero, el umbral teórico funciona porque la logística está calibrada; con la versión balanceada, cuyas probabilidades están infladas, el mismo 0,243 marcaría a muchos más clientes de los que conviene. Calibración y costos van juntos.

El umbral que maximiza la ganancia en la prueba cae muy cerca del teórico, alrededor de 0,25. Pero no se elige mirando la prueba: se calcula con los costos o se busca con validación cruzada, por la misma razón que todo lo demás en el capítulo 04.

Cuando no hay costos en dólares, la guía es la de la figura: si el falso negativo es el error caro (un cliente valioso que se va, un fraude que pasa, una enfermedad sin diagnosticar), se mira la exhaustividad y se baja el umbral; si el caro es el falso positivo (una acción costosa o molesta), se mira la precisión y se sube; para comparar modelos sin decidir todavía, el AUC o la precisión promedio; y si la capacidad de acción es fija, la precisión en los primeros k.

> **Laboratorio interactivo: Asigna un costo a cada error y encuentra el umbral que da más ganancia**
>
> La curva de ganancia de la logística en los 5.000 clientes de prueba según el umbral, con los costos de Retención. Mueve el valor del cliente, el costo de la llamada y la parte que convence la oferta, y mira cómo se corre el mejor umbral y cómo cambia la tabla de estrategias. Prueba un costo de llamada alto para ver cuándo conviene no llamar a nadie.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-lab-2

> **Laboratorio interactivo: Métricas con scikit-learn en la página**
>
> Los 20.000 clientes del curso, generados en tu navegador. Elige un ejemplo (matriz e informe de clasificación, AUC y precisión promedio, el umbral de más ganancia, la calibración de la logística normal y la balanceada, y las métricas de regresión del consumo), edítalo y ejecútalo. Antes de cargar Python ves el resultado guardado.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-lab-4

### Práctica (en la terminal): Todas las métricas del modelo de cancelación, en tu computadora

Vas a calcular la matriz y el informe de clasificación, el AUC, la precisión promedio y el puntaje de Brier, la ganancia con cinco umbrales y la calibración, y a guardar las curvas ROC, PR y de calibración en una imagen. Entra a `datos-churn` y activa el entorno, como en el capítulo 01.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `metricas.py`:

```
"""Métricas del modelo de cancelación: matriz, ROC y PR, umbral por costos y calibración."""
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.calibration import calibration_curve
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import (average_precision_score, brier_score_loss, classification_report,
                             confusion_matrix, precision_recall_curve, roc_auc_score, roc_curve)
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)
prep = ColumnTransformer([("num", StandardScaler(), NUM),
                          ("cat", OneHotEncoder(handle_unknown="ignore"), CAT)])
modelo = make_pipeline(prep, LogisticRegression(max_iter=1000)).fit(ent, ent.cancela)
p, y = modelo.predict_proba(pru)[:, 1], pru.cancela.to_numpy()

# 1. Matriz de confusión e informe con el umbral 0,5
print(confusion_matrix(y, p >= 0.5))
print(classification_report(y, p >= 0.5, target_names=["se queda", "cancela"], digits=3))

# 2. Métricas que no dependen del umbral
print(f"AUC {roc_auc_score(y, p):.3f} · precisión promedio {average_precision_score(y, p):.3f}"
      f" · Brier {brier_score_loss(y, p):.4f}\n")

# 3. Ganancia según el umbral: cada acierto gana 109, cada falso positivo cuesta 35
GANA, CUESTA = 0.40 * 360 - 35, 35
filas = []
for t in [0.1, 0.2, 0.243, 0.3, 0.5]:
    vp, fp = ((p >= t) & (y == 1)).sum(), ((p >= t) & (y == 0)).sum()
    filas.append({"umbral": t, "llamadas": vp + fp, "aciertos": vp, "ganancia US$": vp * GANA - fp * CUESTA})
print(pd.DataFrame(filas).to_string(index=False), "\n")

# 4. Calibración en 10 grupos de igual tamaño
real, dice = calibration_curve(y, p, n_bins=10, strategy="quantile")
print("dice:", dice.round(2))
print("pasa:", real.round(2))

# 5. Las tres gráficas en un archivo
fig, ax = plt.subplots(1, 3, figsize=(13, 4))
fpr, tpr, _ = roc_curve(y, p)
ax[0].plot(fpr, tpr); ax[0].plot([0, 1], [0, 1], "--")
ax[0].set(title="ROC", xlabel="tasa de falsos positivos", ylabel="exhaustividad")
prec, exh, _ = precision_recall_curve(y, p)
ax[1].plot(exh, prec); ax[1].axhline(y.mean(), ls="--")
ax[1].set(title="Precisión y exhaustividad", xlabel="exhaustividad", ylabel="precisión")
ax[2].plot(dice, real, "o-"); ax[2].plot([0, 0.6], [0, 0.6], "--")
ax[2].set(title="Calibración", xlabel="probabilidad que dice", ylabel="cancelan de verdad")
fig.tight_layout()
fig.savefig("metricas.png", dpi=110)
print("Gráficas en metricas.png")
```

2. Córrelo y abre `metricas.png`:

```
# Windows
python metricas.py

# macOS y Linux
python3 metricas.py
```

3. Agrega `class_weight="balanced"` a `LogisticRegression(...)`, vuelve a correrlo y compara la calibración y la ganancia con el umbral 0,243.

**Qué observar:** la matriz es `[[4244 69] [576 111]]` (scikit-learn pone primero a los que se quedan). El informe da precisión 0,617 y exhaustividad 0,162 para «cancela», y exactitud 0,871. El AUC es 0,798, la precisión promedio 0,421 y el Brier 0,0982. La ganancia pasa de US$ 9.684 con el umbral 0,5 a US$ 19.674 con 0,243. En la calibración, «dice» y «pasa» casi coinciden en los diez grupos. Con la versión balanceada, el AUC no cambia, pero «dice» queda muy por encima de «pasa» y el umbral 0,243 marca a muchos más clientes y gana menos. Con otras versiones de scikit-learn las cifras pueden variar en el tercer decimal.

> **En la práctica.** **La lista de octubre.** Ximena volvió a la reunión con otra lámina. Ya no decía «87 % de exactitud», sino: «Con el umbral 0,243, en cada 5.000 clientes llamamos a 882, encontramos a la mitad de los que se van y ganamos unos US$ 19.700, frente a US$ 51 con la regla de los reclamos». Marisol preguntó si sus agentes daban abasto; la respuesta llevó a una segunda versión de la lista, ordenada por riesgo, para que el equipo llame de arriba hacia abajo hasta donde alcance. Fernando pidió una sola cosa más: que el umbral se recalcule si cambia el precio del descuento.

## La idea clave

Una métrica es una pregunta, y hay que elegir la que hace el negocio. La matriz de confusión cuenta los cuatro casos; la exactitud engaña cuando las clases están desbalanceadas; la precisión mira a los que se marca y la exhaustividad a los que se busca. El umbral es una decisión separada del modelo: las curvas ROC y PR miden qué tan bien ordena, y el AUC y la precisión promedio lo resumen sin cortar. Para que las probabilidades sirvan en cuentas de dinero tienen que estar calibradas. Y con el costo de cada error, el umbral sale de una cuenta: aquí, 0,243, que duplica la ganancia del 0,5 con el mismo modelo.

## Pruébate

### Pruébate

- **Un modelo tiene exactitud de 0,87 en un problema donde el 13,7 % cancela. ¿Es bueno?**
  Respuesta: No se puede saber con ese dato: decir que nadie cancela ya da 0,863. Hay que mirar la matriz de confusión, la exhaustividad y la precisión, o el AUC.
- **¿Qué diferencia hay entre precisión y exhaustividad, dicho con las llamadas de Marisol?**
  Respuesta: La precisión es qué parte de las llamadas fue a clientes que iban a cancelar; la exhaustividad es qué parte de los clientes que cancelan recibió una llamada.
- **Bajas el umbral de 0,5 a 0,3. ¿Qué pasa con la precisión, la exhaustividad y el AUC?**
  Respuesta: La exhaustividad sube, la precisión baja y el AUC no cambia, porque mide el orden de los clientes y no depende del umbral.
- **Dos modelos tienen el mismo AUC, pero uno dice en promedio 40 % de probabilidad cuando la tasa real es 13,7 %. ¿Qué le pasa y por qué importa?**
  Respuesta: Está mal calibrado: ordena igual de bien pero exagera las probabilidades. Importa cuando las probabilidades se usan para calcular ganancias o umbrales, como el 0,243.
- **Si la llamada con descuento costara US$ 70 en vez de 35, ¿el umbral sube o baja? Calcúlalo.**
  Respuesta: Sube. Un acierto gana 0,40 × 360 − 70 = 74 y un falso positivo cuesta 70, así que el umbral es 70 / (70 + 74) ≈ 0,486.
- **¿Por qué el RMSE de la regresión del consumo (98,8 GB) es mayor que su MAE (74,3 GB)?**
  Respuesta: Porque el RMSE eleva los errores al cuadrado antes de promediar y pesa más los errores grandes; la diferencia indica que hay clientes con errores mucho mayores que el típico.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el coeficiente de correlación de Matthews (MCC) y por qué algunos lo prefieren al F1 con clases desbalanceadas?
   Pista: busca «Matthews correlation coefficient Chicco Jurman».
2. ¿Qué es el estadístico de Kolmogórov-Smirnov (KS) que se usa en los modelos de crédito y cómo se relaciona con la curva ROC?
   Pista: busca «KS statistic credit scoring».
3. ¿Qué son las reglas de puntuación propias (*proper scoring rules*) y por qué la pérdida logarítmica y el puntaje de Brier lo son, pero la exactitud no?
4. ¿Qué son el modelado de *uplift* y los «persuadibles», y por qué cambian la cuenta de la campaña si la oferta no convence a todos por igual?
   Pista: busca «uplift modeling churn persuadables».
5. ¿Cómo funciona por dentro la regresión isotónica y qué algoritmo la calcula?
   Pista: busca «pool adjacent violators algorithm».

## Para saber más

### Para saber más

- [scikit-learn: Metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html) · todas las métricas de clasificación y regresión, con sus fórmulas, en inglés
- [scikit-learn: Probability calibration](https://scikit-learn.org/stable/modules/calibration.html) · diagramas de calibración, Platt e isotónica con CalibratedClassifierCV, en inglés
- [scikit-learn: Tuning the decision threshold](https://scikit-learn.org/stable/modules/classification_threshold.html) · TunedThresholdClassifierCV y el ejemplo de umbral sensible a costos, en inglés
- [Google: Classification](https://developers.google.com/machine-learning/crash-course/classification) · el módulo del curso intensivo de Google sobre umbrales, matriz de confusión, ROC y AUC, en inglés
