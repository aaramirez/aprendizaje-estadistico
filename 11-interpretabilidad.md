---
titulo: "Interpretabilidad: explicar un modelo y una predicción"
curso: "Aprendizaje automático"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interpretabilidad: explicar un modelo y una predicción

*Un modelo que acierta pero no se puede explicar despierta dudas en quien lo usa y esconde sus errores a quien lo construye. Este capítulo enseña a explicar el modelo de los clientes que cancelan en dos escalas: qué variables pesan en general y por qué un cliente concreto tiene un 69 % de riesgo. Y enseña también lo que ninguna explicación dice.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html.

La primera lista del modelo llegó al equipo de retención un lunes. Marisol Cárdenas, la supervisora, la miró con cuidado y le escribió a Ximena: «El cliente 104260 tiene 69 % de riesgo. Tiene dos reclamos; con la regla de Fernando también lo llamábamos. Pero el 107981 tiene uno de los riesgos más altos y es un cliente nuevo. ¿Qué le digo cuando lo llame? ¿Le ofrezco el descuento o le pregunto por la velocidad?». Y Fernando Aguilar, el gerente, tenía su propia pregunta: «Antes de cambiar la regla que usamos hace años, quiero entender qué está mirando este modelo».

Las dos preguntas son distintas. Fernando quiere saber cómo decide el modelo en general; Marisol, por qué decidió así con un cliente. La **interpretabilidad** (*interpretability*) es el conjunto de técnicas para responder las dos, y este capítulo las recorre con el modelo de boosting de los capítulos anteriores.

## Por qué explicar: confianza, depuración y regulación

> **Imagínalo así.** Un médico que receta un tratamiento sin decir por qué puede acertar, pero el paciente no sabe si confiar, otro médico no puede revisar la decisión y, si algo sale mal, nadie sabe qué falló. «Tiene la presión alta y por eso le receto esto» no garantiza que el tratamiento funcione, pero permite discutirlo, corregirlo y aprender.

Explicar un modelo sirve para tres cosas distintas, y conviene saber cuál persigues en cada momento:

1. **Confianza y adopción.** El equipo de retención va a usar la lista si entiende por qué un cliente está arriba. Una explicación que coincide con lo que Marisol ve en sus llamadas (reclamos, velocidad mala, fin de la promoción) vale más que cualquier AUC para que el modelo se use.
2. **Depuración** (*debugging*). La explicación muestra en qué se apoya el modelo, y a veces se apoya en algo que no debería: una fuga de datos, un error de captura, una variable que no va a existir al predecir. El capítulo 10 encontró dos fugas mirando fechas; en este capítulo vas a ver que la importancia de las variables también las delata.
3. **Regulación y derechos.** Cuando un modelo toma decisiones que afectan a personas (un crédito, un empleo, un seguro), varias leyes piden poder explicar esas decisiones y revisarlas. Un modelo de cancelación que decide a quién se le ofrece un descuento es de bajo riesgo, pero el mismo oficio sirve para uno de crédito. La equidad (que el modelo no trate peor a un grupo) y el marco legal son temas de [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

Hay dos escalas de explicación. Una **explicación global** (*global explanation*) describe el modelo entero: qué variables pesan más en promedio, cómo cambia la predicción al mover una variable. Una **explicación local** (*local explanation*) describe una sola predicción: por qué este cliente tiene 69 %. Fernando pide la primera; Marisol, la segunda.

*Diagrama: **El mapa de los métodos de interpretabilidad.** Las columnas separan lo global (cómo decide el modelo) de lo local (por qué este cliente). Las filas separan los modelos que se leen por diseño, arriba, de los métodos agnósticos, abajo, que sirven para cualquier modelo porque solo le piden predicciones. Cada recuadro tiene un ejemplo con los datos de Retención. SHAP aparece en las dos columnas de abajo: explica un cliente, y promediado sobre muchos, explica el modelo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html#11-diagrama-1))

## Modelos interpretables por diseño

> **Imagínalo así.** Una receta de cocina escrita se entiende leyéndola: dos tazas de harina, un huevo, horno a 180 grados. Un plato de un gran chef se puede probar y adivinar, pero no leer. Algunos modelos son recetas; otros son platos de chef, y a esos hay que probarlos de muchas maneras para entenderlos.

El camino más directo a un modelo explicable es usar uno que se pueda leer entero. Son tres los más comunes:

- **La regresión logística.** Cada coeficiente dice cuánto cambian las **odds** (*odds*, la probabilidad de cancelar dividida por la de quedarse) cuando una variable sube. Con las variables escaladas, el coeficiente de `contrato_anual` es −1,02: elevar *e* a esa cifra da 0,36, es decir, el contrato anual divide las odds de cancelar por casi tres, con todo lo demás igual. Le siguen la antigüedad (−0,60), ser negocio (−0,57) y pagar con débito (−0,56). Es una explicación global y, a la vez, local: la contribución de cada variable a un cliente es su coeficiente por cuánto se aleja del promedio.
- **Un árbol poco profundo.** Un árbol de profundidad 3 cabe en una pantalla y es una lista de reglas: si la antigüedad es baja y la velocidad está muy por debajo de lo contratado y casi no usa la app, más de la mitad de esos clientes cancela. Cualquiera puede seguirlo con un cliente en la mano.
- **Los modelos aditivos** (*generalized additive models*, GAM, modelos aditivos generalizados): en lugar de un coeficiente por variable, aprenden una curva por variable y suman las curvas. Así pueden dibujar el pico del aniversario o el escalón de la velocidad y seguir siendo legibles. La biblioteca InterpretML ofrece una versión moderna, las **máquinas aditivas explicables** (*explainable boosting machines*, EBM).

El precio de leer el modelo es, a veces, algo de exactitud. En los datos de Retención la logística da 0,798 de AUC, el árbol de profundidad 3 da 0,717 y el boosting 0,812. Entre la logística y el boosting hay poca distancia, y eso es información valiosa: si la diferencia es chica, el modelo legible puede ser la mejor decisión. Cuando la distancia es grande, o cuando el modelo complejo ya está en uso, entran los métodos agnósticos.

> **Un caso real.** **La neumonía y el asma.** En los años noventa, un equipo entrenó modelos para predecir qué pacientes con neumonía tenían bajo riesgo de morir y podían tratarse en casa. Uno de los modelos, basado en reglas, aprendió que tener asma *bajaba* el riesgo. Era cierto en los datos: los pacientes con asma y neumonía iban directo a cuidados intensivos y, gracias a esa atención, morían menos. Un modelo que mandara a casa a los asmáticos los habría puesto en peligro. Rich Caruana y sus colegas contaron el caso en 2015 como argumento a favor de los modelos que se pueden leer: la regla se vio porque estaba escrita, y una red neuronal con la misma exactitud la habría escondido.

## Importancia por permutación

> **Imagínalo así.** Para saber cuánto aporta un jugador a un equipo de fútbol, una prueba brutal es reemplazarlo por alguien elegido al azar de la tribuna y ver cuánto empeora el resultado. Si el equipo juega igual, ese jugador no era tan importante. Si se desarma, lo era.

La **importancia por permutación** (*permutation importance*) aplica esa prueba a cada variable. El procedimiento es simple y funciona con cualquier modelo:

1. Mide el AUC del modelo en el conjunto de prueba.
2. Baraja al azar una columna, por ejemplo `contrato`: cada cliente queda con el contrato de otro, y el resto de sus datos intacto.
3. Vuelve a medir el AUC. La diferencia es la importancia de esa columna.
4. Repite varias veces para promediar el azar del barajado, y haz lo mismo con cada columna.

En el boosting de Retención, barajar `antiguedad_meses` baja el AUC en 0,062; `contrato`, en 0,052; `region`, en 0,034; `uso_app_30d`, en 0,028, y `reclamos_90d`, en 0,016. Las columnas que el modelo no usa dan cero. Con `permutation_importance` de scikit-learn, si el modelo es un pipeline, se barajan las columnas originales: `region` se baraja entera, no cada una de sus cuatro columnas *one-hot*.

Hay tres cuidados al leer estas cifras:

- **Se mide en datos que el modelo no vio.** En entrenamiento, un modelo que memorizó una columna inútil la vería como importante.
- **Las variables correlacionadas se reparten la importancia.** `reclamos_90d` y `llamadas_soporte_90d` dicen casi lo mismo: si barajas una, la otra suple, y las dos parecen menos importantes de lo que es su información compartida. Barajarlas juntas da una cifra más honesta.
- **La importancia por impureza del capítulo 07** (`feature_importances_` de los árboles) es rápida, pero se calcula en entrenamiento y favorece a las variables con muchos valores distintos, como `consumo_gb`. Para decidir, mejor la de permutación en prueba.

> **Laboratorio interactivo: Coeficientes, reglas, importancia por permutación y dependencia parcial con scikit-learn**
>
> Cinco ejemplos sobre los mismos datos: los coeficientes de la logística, el árbol de profundidad 3 escrito como reglas, la importancia por permutación del boosting, la misma importancia en el modelo con las dos columnas de la extracción y la dependencia parcial de la antigüedad. Mira primero los resultados guardados; con «Cargar Python» los puedes correr y cambiar en tu navegador. En el cuarto ejemplo, compara la importancia de `dias_sin_pago` con la del contrato.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html#11-lab-3

El cuarto ejemplo del laboratorio es la cuarta señal de fuga del capítulo 10: en el modelo con las columnas de la extracción, barajar `dias_sin_pago` hace caer el AUC en 0,189, más de veinte veces lo que cae al barajar el contrato. Ninguna variable de comportamiento de un cliente debería pesar así. Cuando una importancia se dispara, la pregunta no es «¡qué hallazgo!» sino «¿cuándo se midió esta columna?».

## Dependencia parcial y curvas ICE

> **Imagínalo así.** Un ingeniero de sonido que quiere saber qué hace la perilla de los graves la gira de punta a punta con la canción sonando, dejando todas las demás perillas quietas, y escucha cómo cambia el sonido. Si lo hace con muchas canciones, aprende qué hace la perilla en general y también que en algunas canciones casi no se nota.

La importancia dice cuánto pesa una variable, pero no cómo: ¿la cancelación sube o baja con la antigüedad? ¿En línea recta, de golpe o con un pico? La **dependencia parcial** (*partial dependence*, PDP) responde girando la perilla:

1. Elige una variable, por ejemplo la antigüedad, y un valor, digamos 12 meses.
2. A todos los clientes de una muestra impónles 12 meses de antigüedad, sin tocar nada más.
3. Promedia la probabilidad de cancelar que da el modelo. Ese es un punto de la curva.
4. Repite para cada valor posible, de 1 a 96 meses, y dibuja la curva.

Las **curvas ICE** (*individual conditional expectation*, expectativa condicional individual) son lo mismo sin promediar: una curva por cliente. La dependencia parcial es el promedio de todas las curvas ICE. Mirar las dos a la vez muestra si todos los clientes reaccionan parecido o si el promedio esconde grupos que se comportan distinto.

> **Laboratorio interactivo: Dependencia parcial: mueve una variable y mira cómo cambia la predicción promedio**
>
> El modelo es un boosting de 60 árboles entrenado con 9 variables (AUC 0,807), y la muestra son 300 clientes de prueba. Elige una variable y mueve el deslizador: a todos los clientes se les impone ese valor. La curva gruesa es la dependencia parcial; las grises, las curvas ICE de 40 clientes. Busca el pico de la antigüedad entre los meses 11 y 13 y el escalón de la velocidad cerca del 80 %. Después compara los grupos de contrato mensual y anual.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html#11-lab-2

Las dos formas que el laboratorio muestra son las que la regresión logística no podía ver sin ayuda. Con la antigüedad, la probabilidad promedio baja de 20,0 % en el primer mes a 15,6 % en el noveno, sube a 17,6 % entre los meses 11 y 13 y cae a 13,2 % en el 14: es el primer aniversario. Con la velocidad entregada, la probabilidad es de 19,8 % al 79 % y de 13,1 % al 80 %: un escalón. Nadie le dijo al boosting que existían; los encontró en los datos, y la dependencia parcial los hace visibles.

El método tiene un punto débil: imponer un valor a todos crea clientes que no existen. Si dos variables están muy correlacionadas, como `precio_plan` y `velocidad_mbps`, imponer un precio de US$ 20 a un cliente de 1.000 Mbps produce una combinación que nunca se vio, y el modelo responde cualquier cosa. Los **gráficos ALE** (*accumulated local effects*) corrigen este problema mirando solo cambios pequeños alrededor de valores reales.

## SHAP: repartir una predicción entre las variables

> **Imagínalo así.** Tres amigos comparten un taxi y cada uno se baja en un lugar distinto. ¿Cuánto debe pagar cada uno? No basta con mirar quién vive más lejos, porque compartir el viaje abarata a todos. Una forma justa es imaginar todos los órdenes posibles en que podrían haberse subido, calcular cuánto agrega cada uno al costo en cada orden y promediar. Eso propuso Lloyd Shapley en 1953 para repartir ganancias entre jugadores, y le valió el Nobel de Economía en 2012.

**SHAP** (*SHapley Additive exPlanations*, explicaciones aditivas de Shapley) aplica ese reparto a una predicción. Los «jugadores» son las variables y la «ganancia» es la diferencia entre la predicción para este cliente y la predicción promedio. El **valor de Shapley** (*Shapley value*) de cada variable es lo que agrega, en promedio, sobre todos los órdenes posibles en que las variables podrían «llegar» a la predicción. Cuando una variable no está, se reemplaza por los valores de un conjunto de clientes de **fondo** (*background*).

El resultado tiene una propiedad que lo hace muy útil: **los valores suman exactamente** la diferencia entre la predicción del cliente y el promedio. Para el cliente 107981, el promedio de los clientes es −2,20 en log-odds (10,0 % de probabilidad) y su predicción es 3,21 (96,1 %). Los 5,41 puntos de diferencia se reparten así: reclamos +1,11 (tiene siete en 90 días), fin de la promoción +1,02, velocidad al 78,7 % +0,84, un mes de antigüedad +0,80, región Sur +0,63, contrato mensual +0,49, y el resto, menos. Las cuentas se hacen en la escala de log-odds porque ahí las contribuciones se suman; la probabilidad se recupera al final.

*Diagrama: **La cascada SHAP del cliente 107981.** Se lee de arriba hacia abajo. La primera barra es el punto de partida: la predicción promedio de los clientes, 10 %. Cada barra roja es lo que una variable agrega, empezando donde termina la anterior, con su valor de Shapley a la derecha. La última barra, morada, es la predicción del cliente: 96,1 %. El eje de abajo marca probabilidades, pero está en escala de log-odds para que las barras se puedan sumar.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html#11-diagrama-2))

> **Laboratorio interactivo: Explica una predicción: elige un cliente y mira cuánto empuja cada variable hacia cancelar**
>
> Elige uno de los siete clientes de prueba y lee la cascada: desde el promedio, cada barra roja empuja hacia cancelar y cada verde hacia quedarse. Los valores de Shapley se calculan aquí mismo, exactos, sobre las 512 combinaciones de las 9 variables. Después modifica al cliente: cámbiale el contrato, súbele la velocidad o quítale reclamos, y mira cómo se reparte de nuevo la explicación.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html#11-lab-1

Calcular los valores de Shapley exactos exige probar todas las combinaciones de variables: con 9 variables son 512, y con 30 serían más de mil millones. Por eso la biblioteca `shap` usa atajos. Para árboles y ensambles de árboles, **TreeSHAP** calcula los valores exactos en tiempo razonable aprovechando la estructura del árbol; para cualquier otro modelo, **KernelSHAP** los aproxima con muestras. Y como cada cliente tiene su explicación, se pueden juntar: el promedio de los valores absolutos de SHAP por variable es otra importancia global, y el gráfico de enjambre (*beeswarm*) muestra a la vez cuánto pesa cada variable y en qué dirección empuja según su valor.

### Práctica (en la terminal): Explica el boosting en lo global y para un cliente

Vas a calcular la importancia por permutación, guardar la dependencia parcial con curvas ICE de dos variables y repartir con SHAP la predicción del cliente 107981. Entra a `datos-churn`, activa el entorno e instala `shap`, que es lo único nuevo.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate
pip install shap

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
pip install shap
```

1. Guarda este script como `interpretar.py`:

```
"""Capítulo 11: explica el modelo de boosting de los clientes que cancelan, en lo global y para un cliente."""
import matplotlib
import pandas as pd
import shap
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.inspection import PartialDependenceDisplay, permutation_importance
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder

matplotlib.use("Agg")  # guarda los gráficos en archivos, sin abrir ventanas
df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)
NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
prep = ColumnTransformer([("num", "passthrough", NUM),
                          ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), CAT)],
                         verbose_feature_names_out=False)
modelo = make_pipeline(prep, HistGradientBoostingClassifier(
    learning_rate=0.05, max_leaf_nodes=8, min_samples_leaf=100, max_iter=180, random_state=42))
modelo.fit(ent[NUM + CAT].astype({c: float for c in NUM}), ent.cancela)
X = pru[NUM + CAT].astype({c: float for c in NUM})

# 1. Global: ¿cuánto baja el AUC si barajo cada columna?
r = permutation_importance(modelo, X, pru.cancela, scoring="roc_auc", n_repeats=5, random_state=42)
imp = pd.Series(r.importances_mean, index=X.columns).sort_values(ascending=False)
print("Importancia por permutación (baja del AUC en prueba):")
print(imp.round(4).head(8).to_string())

# 2. Global: dependencia parcial con curvas ICE de la antigüedad y la velocidad
d = PartialDependenceDisplay.from_estimator(modelo, X.sample(500, random_state=42),
                                            ["antiguedad_meses", "velocidad_pct"], kind="both",
                                            subsample=60, random_state=42)
d.figure_.savefig("dependencia_parcial.png", dpi=120, bbox_inches="tight")
print("\nGuardado dependencia_parcial.png")

# 3. Local: SHAP para un cliente (en log-odds: las contribuciones suman exacto)
Xt = pd.DataFrame(modelo[0].transform(X), columns=modelo[0].get_feature_names_out(), index=X.index)
explicador = shap.TreeExplainer(modelo[-1])
fila = pru.index[pru.cliente_id == 107981][0]
sv = explicador(Xt.loc[[fila]])
contrib = pd.Series(sv.values[0], index=Xt.columns).sort_values(key=abs, ascending=False)
p = modelo.predict_proba(X.loc[[fila]])[0, 1]
print(f"\nCliente 107981: probabilidad de cancelar {p:.1%} (canceló: {pru.cancela[fila]})")
print(f"Base (log-odds promedio): {sv.base_values[0]:.2f}")
print(contrib.round(2).head(6).to_string())
print(f"Base + contribuciones = {sv.base_values[0] + sv.values[0].sum():.2f} en log-odds")
```

2. Córrelo y abre `dependencia_parcial.png`:

```
# Windows
python interpretar.py

# macOS y Linux
python3 interpretar.py
```

**Qué observar:** la importancia por permutación pone primero la antigüedad (0,062), el contrato (0,052) y la región (0,034). En la imagen, la línea punteada es la dependencia parcial y las finas, las curvas ICE: la antigüedad cae con un escalón después del primer año y la velocidad salta cerca del 80 %. Para el cliente 107981 este boosting (no el del laboratorio, que tiene 9 variables) da 89,2 %, con reclamos, velocidad, antigüedad, fin de promoción y región Sur como mayores contribuciones; y la última línea confirma que la base más las contribuciones da exactamente su predicción en log-odds (2,11). Fíjate en `contrato_anual` con +0,39: el cliente no tiene contrato anual, y esa ausencia empuja hacia cancelar. Con otras versiones de scikit-learn o de `shap`, las cifras pueden variar en el tercer decimal.

## LIME y los contrafactuales

> **Imagínalo así.** La Tierra es redonda, pero el plano de tu barrio es plano y funciona perfecto para caminarlo. Una explicación local hace lo mismo con un modelo curvo: en el vecindario de un cliente, lo aproxima con algo simple que sirve para ese lugar y en ningún otro.

**LIME** (*Local Interpretable Model-agnostic Explanations*, explicaciones locales agnósticas e interpretables), propuesto por Marco Ribeiro y sus colegas en 2016, construye ese plano del barrio. Genera muchos clientes parecidos al que se quiere explicar, alterando un poco sus valores; le pide al modelo una predicción para cada uno; y ajusta a esas predicciones una regresión lineal pesada por cercanía. Los coeficientes de esa regresión son la explicación. Es intuitivo y funciona con cualquier modelo, incluso con texto e imágenes, pero tiene un problema conocido: como los vecinos se sortean, dos corridas pueden dar explicaciones distintas para el mismo cliente, y el resultado depende de cómo se defina «cercano». SHAP, con sus valores que suman exacto, se volvió más común para datos tabulares.

Un **contrafactual** (*counterfactual explanation*) responde otra pregunta, la que más le sirve a Marisol: ¿qué tendría que cambiar para que la predicción cambie? El cliente 104260 tiene 69,2 % de probabilidad de cancelar: contrato mensual, 8 meses, dos reclamos y una velocidad entregada de apenas 64,5 % de lo contratado. Si la velocidad llegara al 85 %, la probabilidad bajaría a 27,6 %; si pasara a contrato anual, a 37,5 %. Las dos son palancas, de distinto dueño: la velocidad es un problema de la red; el contrato, una oferta de retención. La antigüedad, en cambio, aparece en la explicación pero no es palanca de nadie: no se le pueden regalar meses a un cliente. Un buen contrafactual propone cambios posibles, pequeños y que alguien pueda hacer.

> **En la práctica.** **El guion de Marisol.** Con la cascada SHAP de cada cliente, Ximena agregó a la lista una columna con las dos variables que más empujan hacia cancelar, escritas en lenguaje del equipo: «velocidad baja», «fin de promoción», «reclamos». Marisol armó un guion por motivo. Al 104260 no lo llaman para ofrecerle un descuento: primero se abre una orden para revisar su velocidad, y la llamada es para contarle que ya se está revisando. Al 107981, nuevo y con la promoción por vencer, sí le ofrecen pasar a contrato anual con descuento.

## Lo que una explicación no dice: correlación no es causa

> **Imagínalo así.** En las ciudades con más bomberos hay más incendios. Un modelo que predice incendios aprendería que los bomberos son una gran señal, y una explicación SHAP diría, con toda razón, que la cantidad de bomberos empuja mucho la predicción. Nadie concluiría que hay que despedir bomberos para tener menos incendios: las ciudades grandes tienen más de los dos.

Todo lo anterior explica **al modelo**, no al mundo. SHAP dice cuánto empujó cada variable la predicción; no dice que cambiar esa variable vaya a cambiar lo que hace el cliente. El modelo aprendió asociaciones, y una asociación puede venir de una causa común, de una causa en sentido contrario o de una casualidad.

*Diagrama: **Dos maneras en que una variable predice sin causar.** En cada caso, las flechas sólidas son causas y la línea punteada morada es lo que aprende el modelo. A la izquierda, las caídas y la mala velocidad provocan a la vez reclamos y cancelaciones: las llamadas a soporte predicen la cancelación, pero atender menos llamadas no arregla la red. A la derecha, un cliente contento (algo que nadie mide) usa más la app y cancela menos: la app parece retener, pero obligar a usarla puede no servir. Abajo de cada caso, la decisión equivocada que evita leer bien el diagrama.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html#11-diagrama-3))

Para saber si una acción cambia la cancelación hace falta otra herramienta: un **experimento** (*experiment*, prueba A/B), en el que a un grupo elegido al azar se le aplica la acción y a otro no, y se comparan sus cancelaciones. Retención lo puede hacer con su propia lista: llamar con oferta a la mitad de los clientes de riesgo alto, elegidos al azar, y comparar con la otra mitad. Es la única forma de saber cuántos se quedaron gracias a la llamada, y así se mide y se vuelve a comprobar la cifra en que se apoyan los costos del curso: que la llamada convence al 40 % de los que iban a cancelar.

Hay tres límites más que conviene tener a mano cuando alguien muestra una explicación:

- **La explicación es del modelo que tienes.** Si el modelo está mal (sobreajustado, con fugas), su explicación describe fielmente un modelo malo.
- **Las variables correlacionadas confunden el reparto.** Si dos variables dicen lo mismo, el reparto entre ellas puede ser arbitrario: SHAP le puede dar casi todo a `reclamos_90d` y casi nada a `llamadas_soporte_90d`, o al revés con otro modelo igual de bueno.
- **Una explicación convincente no es una explicación correcta.** Las personas aceptamos más fácil una historia que encaja con lo que ya creíamos. Que la cascada coincida con la intuición de Marisol es tranquilizador, pero no es una prueba.

## La idea clave

Explicar sirve para confiar, para depurar y para responder a quien tiene derecho a saber. Lo global se explica con modelos que se leen por diseño (coeficientes, árboles cortos, modelos aditivos) o, para cualquier modelo, con la importancia por permutación, que mide cuánto cae la métrica al barajar una columna, y con la dependencia parcial y las curvas ICE, que muestran la forma del efecto. Lo individual se explica con SHAP, que reparte la diferencia entre la predicción del cliente y el promedio con valores que suman exacto, o con LIME y los contrafactuales, que dicen qué tendría que cambiar. Ninguna de estas herramientas mide causas: explican al modelo, y para saber si una acción funciona hace falta un experimento.

## Pruébate

### Pruébate

- **Fernando pregunta qué mira el modelo en general y Marisol por qué un cliente tiene 69 %. ¿Qué tipo de explicación pide cada uno y con qué método la responderías?**
  Respuesta: Fernando pide una explicación global (importancia por permutación, dependencia parcial o SHAP promediado); Marisol, una local (la cascada SHAP o un contrafactual de ese cliente).
- **¿Por qué la importancia por permutación se calcula en el conjunto de prueba y no en el de entrenamiento?**
  Respuesta: Porque en entrenamiento un modelo que memorizó una columna inútil la vería como importante. En prueba se mide cuánto depende el modelo de la columna para acertar en clientes que no vio.
- **Barajar `reclamos_90d` baja poco el AUC. ¿Significa que los reclamos no importan?**
  Respuesta: No necesariamente: `llamadas_soporte_90d` dice casi lo mismo y suple la información cuando se baraja una sola. Hay que barajarlas juntas para medir lo que aportan.
- **¿Qué propiedad hace que la cascada SHAP termine exactamente en la predicción del cliente?**
  Respuesta: Los valores de Shapley suman exactamente la diferencia entre la predicción del cliente y la predicción promedio (la base). Por eso se calculan en log-odds, donde se suman.
- **El contrafactual dice que el cliente 104260 bajaría de 69,2 % a 27,6 % si su velocidad llegara al 85 %. ¿Prueba eso que arreglar su velocidad lo retendrá?**
  Respuesta: No. Dice cómo cambia la predicción del modelo, no cómo cambia la conducta del cliente. Para saber si la acción retiene hace falta un experimento con grupos al azar.
- **¿Por qué la dependencia parcial puede engañar con `precio_plan` y `velocidad_mbps`?**
  Respuesta: Porque están muy correlacionadas, e imponer un precio a todos crea combinaciones que no existen (un plan de US$ 20 con 1.000 Mbps), en las que el modelo responde cualquier cosa.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un modelo sustituto global (*global surrogate*) y cómo se mide qué tan fiel es a la caja negra que imita?
   Pista: busca «global surrogate model fidelity».
2. ¿Qué es el modelado de *uplift* y por qué es distinto predecir quién va a cancelar de predecir a quién convence una llamada?
   Pista: busca «uplift modeling churn».
3. ¿Qué son las anclas (*anchors*) que propusieron los autores de LIME en 2018 y en qué se diferencian de LIME?
4. ¿Qué son los valores de interacción de SHAP y cómo mostrarían la interacción entre la región Sur y el precio del plan?
   Pista: busca «SHAP interaction values».
5. ¿Qué dicen las propiedades de eficiencia, simetría, jugador nulo y aditividad que definen el valor de Shapley?

## Para saber más

### Para saber más

- [Interpretable Machine Learning](https://christophm.github.io/interpretable-ml-book/) · el libro libre de Christoph Molnar sobre todos estos métodos, en inglés
- [scikit-learn: Permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html) · el método y sus cuidados con variables correlacionadas, en inglés
- [scikit-learn: Partial dependence and individual conditional expectation plots](https://scikit-learn.org/stable/modules/partial_dependence.html) · PDP e ICE con código, en inglés
- [Documentación de SHAP](https://shap.readthedocs.io/en/latest/) · TreeSHAP, KernelSHAP y los gráficos de cascada y enjambre, en inglés
