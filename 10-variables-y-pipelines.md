---
titulo: "Ingeniería de variables y pipelines con scikit-learn"
curso: "Aprendizaje automático"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ingeniería de variables y pipelines con scikit-learn

*Un modelo solo ve números. Escalar, codificar categorías, rellenar vacíos y crear variables nuevas cambia lo que el modelo puede aprender, y hacerlo fuera de lugar infla los resultados sin que nadie lo note. Este capítulo arma, bloque por bloque, el pipeline de los clientes que cancelan y atrapa las dos columnas con fuga que venían escondidas en la extracción.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html.

Fernando Aguilar, el gerente de Retención, quiere la lista de clientes en riesgo todos los meses, no una vez. Eso cambia el trabajo de Ximena Robles: cada mes Joaquín Varela, el ingeniero de datos, va a entregar una extracción nueva, y el modelo tiene que preparar esos datos exactamente igual que los de entrenamiento. Y Joaquín ya avisó que la próxima trae más columnas: 200 indicadores diarios de uso de la app. En el capítulo 04, dos columnas de su primera extracción, `gestion_retencion` y `dias_sin_pago`, resultaron ser fugas que miraban el futuro. Ximena no quiere depender de acordarse, cada mes, de sacarlas a mano.

Hasta aquí el curso preparó los datos casi sin mirarlos. Ahora toca abrir esa caja. Lo que entra al modelo se decide en la **ingeniería de variables** (*feature engineering*): escoger, transformar y crear las columnas con las que el modelo aprende. Y lo que se decide ahí tiene que vivir dentro de un **pipeline** (*pipeline*, tubería), una cadena de pasos que se ajusta y se aplica como si fuera un solo modelo. Al final del capítulo vas a tener un pipeline que no deja entrar las fugas de la etiqueta ni crea fugas nuevas al preparar los datos.

## Escalar y normalizar: quién lo necesita y quién no

> **Imagínalo así.** Si comparas a dos personas por su estatura en centímetros y su peso en toneladas, la estatura decide todo: 10 cm de diferencia pesan más que cualquier diferencia de peso escrita en toneladas, que siempre será un número chiquito. Para que las dos cuenten, hay que ponerlas en una misma regla. Escalar es eso: cambiar la unidad de cada columna para que ninguna grite más fuerte solo por cómo se mide.

En la tabla de clientes, `consumo_gb` va de 0 a más de 1.000 y `reclamos_90d` va de 0 a 6. Para un modelo que mide distancias, como k vecinos, la diferencia entre dos clientes es casi pura diferencia de consumo: un reclamo más vale lo mismo que un GB más, es decir, nada. Por eso los modelos sensibles a la unidad necesitan **escalar** (*scaling*) las columnas antes de aprender.

Hay tres maneras comunes, todas en `sklearn.preprocessing`:

- **Estandarizar** (*standardization*, `StandardScaler`): a cada valor se le resta la media de su columna y se divide por la desviación estándar. El resultado se lee en «desviaciones respecto del promedio»: un cliente con `consumo_gb` estandarizado de 2 consume dos desviaciones más que el cliente típico. Es la opción por defecto.
- **Llevar a un rango** (*min-max scaling*, `MinMaxScaler`): la columna queda entre 0 y 1. Útil cuando el modelo espera valores acotados, pero un solo valor extremo aplasta a todos los demás contra el cero.
- **Escalado robusto** (*robust scaling*, `RobustScaler`): usa la mediana y el rango intercuartílico en lugar de la media y la desviación, así que los atípicos pesan menos.

Ojo: se dice «normalizar» para cualquiera de las tres, pero en scikit-learn `Normalizer` hace otra cosa: divide cada **fila** para que su longitud sea 1. Conviene nombrar la transformación exacta.

No todos los modelos lo necesitan. La regla es mecánica: si el modelo mide distancias (k vecinos, SVM, k-means) o castiga el tamaño de los coeficientes (ridge, lasso, la logística regularizada que usa scikit-learn por defecto), escalar cambia el resultado. Si el modelo solo pregunta «¿este valor es mayor que tal umbral?», como un árbol, un bosque o el boosting, escalar no cambia nada, porque no cambia el orden de los valores.

*Diagrama: **Quién necesita escalar.** Cada fila es una familia de modelos, con el color que tiene en todo el curso. La segunda columna dice si hay que escalar (en rojo, sí) y la tercera, por qué. Arriba los que miden distancias o penalizan coeficientes; abajo los que solo comparan con umbrales. La regla de la última línea resume la tabla.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html#10-diagrama-3))

En los datos de Retención el efecto se ve con una cifra. La regresión logística con las once numéricas da un AUC de 0,758 en el conjunto de prueba, escalando o sin escalar: con 15.000 clientes, la penalización por defecto pesa poco y el modelo es casi el mismo. Con k vecinos (k = 51), en cambio, el AUC pasa de 0,695 sin escalar a 0,737 escalando. El laboratorio de la sección del pipeline te deja comprobarlo.

## Codificar categorías: *one-hot*, ordinal y por objetivo

> **Imagínalo así.** Un formulario impreso que pregunta «¿Cómo paga?» con cinco casillas para marcar es una codificación *one-hot*: una casilla por opción, y solo una marcada. Nadie pensaría que «tarjeta» es el doble de «débito» por estar dos casillas más abajo. Escribir 1, 2, 3, 4 y 5 en lugar de casillas sería invitar al modelo a pensar exactamente eso.

El modelo trabaja con números, y la tabla tiene texto: `tipo_cliente`, `region`, `contrato`, `metodo_pago`, `plan`. Pasarlas a números se llama **codificar** (*encoding*), y hay tres maneras que importan:

- **One-hot** (*one-hot encoding*, una columna por categoría, `OneHotEncoder`): `region` se vuelve cuatro columnas, `region_Norte`, `region_Centro`, `region_Sur` y `region_Oriente`, con un 1 en la que corresponde y 0 en las demás. No inventa ningún orden. Es la opción por defecto para categorías con pocos valores. Con `handle_unknown="ignore"`, una categoría que aparece por primera vez en datos nuevos (un método de pago que se lanzó después del entrenamiento) no rompe el modelo: deja todas sus columnas en cero. En modelos lineales sin penalización se suele quitar una de las columnas (`drop="first"`), porque las cuatro juntas siempre suman 1 y eso las vuelve redundantes.
- **Ordinal** (*ordinal encoding*, `OrdinalEncoder`): un entero por categoría. Tiene sentido cuando hay un orden real, como en `plan`: Básico, Estándar, Plus y Premium van de menos a más. Para los árboles también funciona bien con categorías sin orden, porque un árbol puede partir «plan ≤ 1» sin creer que la distancia entre 1 y 2 signifique algo.
- **Por objetivo** (*target encoding*, `TargetEncoder`): cada categoría se reemplaza por la tasa de cancelación de los clientes que la tienen. Una región se vuelve 0,248 si allí cancela el 24,8 %. Sirve cuando hay cientos de categorías (un código postal, el modelo del equipo instalado), donde *one-hot* crearía cientos de columnas casi vacías.

La codificación por objetivo merece una advertencia: usa la etiqueta para construir una variable. Si la tasa de cada categoría se calcula con todos los clientes, incluido el que se está prediciendo, el modelo ve una parte de la respuesta. Una categoría con tres clientes, dos de los cuales cancelaron, «predice» de maravilla a esos tres. Por eso el `TargetEncoder` de scikit-learn calcula las tasas por pliegues dentro de su propio ajuste (*cross fitting*): cada cliente recibe una tasa calculada sin él.

En el pipeline de Ximena las cuatro categorías van en *one-hot* y dan 13 columnas; `plan` queda fuera porque repite a `precio_plan`.

## Imputar faltantes dentro del modelo

> **Imagínalo así.** Si en una encuesta impresa alguien deja en blanco la pregunta del ingreso, quien tabula tiene dos tareas, no una: escribir algo en la casilla para que la planilla se pueda sumar, y anotar al margen «esta no la contestó». La segunda anotación vale tanto como la primera, porque quienes no contestan no son una muestra al azar de los que sí.

La columna `satisfaccion` es la nota de 0 a 10 de una encuesta trimestral, y el 59,1 % de los clientes no la contestó. La mayoría de los modelos de scikit-learn rechazan una tabla con vacíos: la regresión logística se detiene con el error «Input X contains NaN». Hay que **imputar** (*impute*), es decir, rellenar cada vacío con un valor estimado.

Antes de rellenar, una pregunta que viene del curso de Ciencia de datos: ¿por qué falta? En la encuesta contestan menos los clientes que reclaman: el 55 % de los que no tienen reclamos deja la nota vacía, y el 79 % de los que tienen tres. Es un **faltante no al azar** (MNAR, *missing not at random*): que falte dice algo del cliente. Rellenar con la mediana y olvidar el vacío borra esa información. La solución es doble y scikit-learn la hace en una línea, `SimpleImputer(strategy="median", add_indicator=True)`:

1. **Rellena** cada vacío con la mediana de los que sí contestaron.
2. **Agrega un indicador** (*missing indicator*): una columna `missingindicator_satisfaccion` que vale 1 si el cliente no contestó. El modelo puede aprender que no contestar también predice.

Hay imputadores más finos, como `KNNImputer`, que rellena con el promedio de los clientes más parecidos. Y algunos modelos no necesitan imputar: `HistGradientBoostingClassifier` acepta vacíos y aprende para qué lado del árbol mandarlos.

Lo importante del título está en las palabras «dentro del modelo». La mediana que rellena los vacíos es algo que se **aprende de los datos**, igual que un coeficiente. Si se calcula con los 20.000 clientes antes de partir, el conjunto de prueba ya ayudó a construirla. Con una mediana el efecto es pequeño; con otros pasos no lo es, como vas a ver al final del capítulo. Por eso el imputador va dentro del pipeline, y se ajusta solo con entrenamiento.

Una última verificación, que Ximena hizo antes de usar la columna: ¿cuándo se contestó la encuesta? Joaquín confirmó que la del segundo trimestre cerró el 30 de junio, antes del corte del 1 de julio. Si hubiera sido la de septiembre, la nota de un cliente que ya pidió la baja estaría contaminada por esa decisión. Esa pregunta, «¿cuándo se midió?», va a volver.

## Crear variables: fechas, proporciones, agregados por cliente

> **Imagínalo así.** Un médico no anota solo el peso y la estatura del paciente: calcula el índice de masa corporal, el peso dividido por la estatura al cuadrado, porque esa combinación dice algo que ninguno de los dos números dice por separado. Crear variables es poner en una columna el conocimiento que el modelo, solo, tardaría mucho en descubrir o no descubriría nunca.

Los datos crudos casi nunca vienen en la forma que mejor sirve para predecir. Los tipos de variables que más se crean son tres.

**Variables de fecha.** Una fecha como `fecha_alta = 2025-07-14` no le sirve al modelo tal cual. De ella salen variables útiles: el mes de alta (¿los clientes que llegaron en la promoción de diciembre se van más?), el día de la semana, los meses de antigüedad y, sobre todo, la distancia a fechas que importan. En Retención hay una conocida: el **primer aniversario**. Entre los meses 11 y 13 vencen muchos contratos y descuentos, y la cancelación sube. Un modelo lineal ve la antigüedad como una recta y no puede dibujar ese pico; la variable `aniversario`, que vale 1 entre los meses 11 y 13, se lo entrega hecho.

**Proporciones e interacciones.** `consumo_gb` y `velocidad_mbps` solas dicen poco sobre si el plan le queda chico a un cliente; su cociente, `gb_por_mbps`, lo dice mejor. Una **interacción** (*interaction*) es una variable que combina dos condiciones: `sur_barato` vale 1 si el cliente es del Sur y su plan cuesta US$ 30 o menos, justo los clientes a los que les llegó un competidor con fibra barata. La logística, sola, suma el efecto del Sur y el del precio por separado; con la interacción puede aprender que juntos pesan mucho más.

**Agregados por cliente.** Cuando hay varias filas por cliente, como en `historial.csv`, que guarda una foto por mes, se resumen en una: el promedio de reclamos de los últimos tres meses, la tendencia del consumo (¿baja mes a mes?), cuántos meses seguidos pagó tarde. Se calculan con `groupby("cliente_id")` y una regla estricta: **solo con los meses anteriores al corte**. Un promedio de reclamos que incluya agosto, para un modelo que predice desde el 1 de julio, es información del futuro.

En el pipeline, estas variables se crean con un `FunctionTransformer`, que envuelve una función de pandas como si fuera un paso de scikit-learn:

```
def nuevas(d):
    """Variables creadas: el primer aniversario, el mes de alta, el uso del plan y el Sur con plan barato."""
    return pd.DataFrame({"aniversario": d.antiguedad_meses.between(11, 13).astype(int),
                         "mes_alta": pd.to_datetime(d.fecha_alta).dt.month,
                         "gb_por_mbps": d.consumo_gb / d.velocidad_mbps,
                         "sur_barato": ((d.region == "Sur") & (d.precio_plan <= 30)).astype(int)})
```

Ojo con una diferencia. Esta función no aprende nada de los datos: cada cliente se transforma solo con sus propias columnas, así que no puede filtrar información entre clientes. Un agregado como «la tasa de cancelación de su barrio», en cambio, sí aprende de los demás clientes, y entonces vale la misma advertencia que con la codificación por objetivo.

## Seleccionar variables

> **Imagínalo así.** Una maleta para un viaje de cinco días no lleva todo el ropero. Lo que no vas a usar pesa, ocupa lugar y te hace perder tiempo buscando lo que sí necesitas. Pero vaciar la maleta mirando el pronóstico de otra ciudad es peor que no vaciarla: decides con información equivocada.

Más columnas no siempre es mejor. Las que no tienen relación con la cancelación agregan ruido, dan al modelo más oportunidades de memorizar casualidades y hacen más difícil explicar sus decisiones. **Seleccionar variables** (*feature selection*) es quedarse con las que aportan. Hay tres familias de métodos:

- **Filtros** (*filter methods*): miden cada columna por separado contra la etiqueta (una correlación, una prueba F, la información mutua) y se quedan con las mejores. `SelectKBest(f_classif, k=10)` deja las 10 con mayor estadístico F. Son rápidos.
- **Envoltorios** (*wrapper methods*): prueban subconjuntos con el modelo real. `RFE` (*recursive feature elimination*, eliminación recursiva) entrena, quita la variable menos útil y repite. Son caros y fáciles de sobreajustar.
- **Embebidos** (*embedded methods*): la selección ocurre al entrenar. Lasso, que viste en el capítulo 02, lleva a cero los coeficientes que no aportan; `SelectFromModel` usa esos coeficientes o las importancias de un bosque para filtrar.

En la tabla de Retención la selección más valiosa no la hizo ningún algoritmo, sino el conocimiento del negocio: `cliente_id` no se usa (es un número de fila), `dia_facturacion` y `personas_hogar` no tienen relación con cancelar, y `plan` y `velocidad_mbps` repiten a `precio_plan`. Quedan 15 columnas originales, más la satisfacción y las cuatro creadas. Con tan pocas, seleccionar automáticamente ayuda poco: `SelectKBest` con 10 baja el AUC de la logística de 0,824 a 0,811. La selección automática brilla cuando hay cientos o miles de columnas, y es justo ahí donde más fácil se vuelve una fuga, porque elegir columnas mirando la etiqueta es aprender de ella.

## `Pipeline` y `ColumnTransformer` en scikit-learn

> **Imagínalo así.** Una línea de ensamblaje de autos no deja que cada obrero improvise el orden: primero el chasis, después el motor, después la pintura. Y cada estación tiene sus herramientas para su tipo de pieza: la de vidrios no toca los neumáticos. El `Pipeline` es el orden de las estaciones; el `ColumnTransformer` es el reparto de piezas, cada tipo de columna a su estación.

Todo lo anterior se puede hacer a mano con pandas. El problema aparece al usar el modelo: hay que repetir los mismos pasos, con las mismas medias y las mismas categorías, en cada cliente nuevo, y hacerlo a mano en dos lugares es la receta para que algún día no coincidan. scikit-learn lo resuelve con dos piezas:

- **`ColumnTransformer`** reparte las columnas: a cada grupo le aplica su transformación y al final junta todo en una sola tabla. Las numéricas van al escalador, las categorías al *one-hot*, la satisfacción al imputador.
- **`Pipeline`** (o su atajo `make_pipeline`) encadena pasos: la salida de uno es la entrada del siguiente, y el último es el modelo.

El conjunto se comporta como un solo modelo con dos métodos que hacen cosas distintas, y conviene distinguirlos bien:

- **`fit`** (ajustar) **aprende**: el escalador aprende medias y desviaciones, el codificador aprende qué categorías existen, el imputador aprende la mediana y el modelo aprende sus coeficientes.
- **`transform`** y **`predict`** **aplican** lo aprendido a cualquier tabla, sin volver a aprender nada.

Llamar `pipeline.fit(ent, ent.cancela)` ajusta todos los pasos, en orden, solo con el conjunto de entrenamiento. Llamar `pipeline.predict_proba(pru)` pasa a los clientes de prueba por los mismos pasos con lo ya aprendido. Con `set_output(transform="pandas")` y `get_feature_names_out()` se ve qué columnas entran al modelo.

*Diagrama: **El pipeline de Ximena.** A la izquierda entra la tabla de clientes tal como llega. El recuadro punteado es el `ColumnTransformer`: cuatro carriles, uno por tipo de columna, cada uno con su transformación en naranja y, a la derecha, cuántas columnas produce (11, 13, 2 y 4). Las 30 columnas se juntan y entran a la regresión logística, en azul, que da la probabilidad de cancelar. Abajo, la diferencia entre `fit`, que aprende y se hace solo con entrenamiento, y `transform`/`predict`, que aplican lo aprendido.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html#10-diagrama-1))

> **Laboratorio interactivo: Un pipeline que se arma por bloques: agrega pasos y mira la tabla que entra al modelo**
>
> Empiezas con las once numéricas crudas y una regresión logística (AUC 0,758). Enciende los bloques uno a uno y mira tres cosas: el código que se arma solo, la tabla de cinco clientes que entra al modelo y el AUC en los 5.000 de prueba. Después cambia el modelo a k vecinos y prueba con y sin «Escalar». Los resultados están guardados; si pulsas «Cargar Python», el mismo código corre en tu navegador con scikit-learn y puedes editarlo.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html#10-lab-1

El recorrido completo del laboratorio, con la logística: numéricas crudas 0,758; con las categorías codificadas 0,798 (la cifra de referencia del curso, porque entra el contrato, la variable más fuerte); más la satisfacción imputada con su indicador 0,816; más las cuatro variables creadas 0,824. Cada bloque le dio al modelo algo que no podía ver.

### Práctica (en la terminal): Arma el pipeline completo y busca las columnas sospechosas

Vas a medir cuánto ordena cada columna por sí sola, armar el pipeline de la figura y comparar el modelo honesto con los que usan las dos columnas de la extracción. Entra a `datos-churn` y activa el entorno, como en los capítulos anteriores.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este script como `pipeline.py`:

```
"""Capítulo 10: busca las columnas con fuga y arma el pipeline completo, sin fugas, con scikit-learn."""
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import cross_val_score, train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import FunctionTransformer, OneHotEncoder, StandardScaler

df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)

# 1. Sospechosos: ¿alguna columna sola ordena demasiado bien a los que cancelan?
print("AUC de cada columna numérica, sola (en entrenamiento):")
for col in ent.select_dtypes("number").columns.drop(["cliente_id", "cancela"]):
    auc = roc_auc_score(ent.cancela, ent[col].fillna(ent[col].median()))
    auc = max(auc, 1 - auc)
    print(f"  {col:22} {auc:.3f}{'   <- revisar: ¿existía el 1 de julio?' if auc > 0.70 else ''}")

# 2. El pipeline: cada tipo de columna con su preparación
NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
NUEVAS = ["aniversario", "mes_alta", "gb_por_mbps", "sur_barato"]

def nuevas(d):
    """Variables creadas: el primer aniversario, el mes de alta, el uso del plan y el Sur con plan barato."""
    return pd.DataFrame({"aniversario": d.antiguedad_meses.between(11, 13).astype(int),
                         "mes_alta": pd.to_datetime(d.fecha_alta).dt.month,
                         "gb_por_mbps": d.consumo_gb / d.velocidad_mbps,
                         "sur_barato": ((d.region == "Sur") & (d.precio_plan <= 30)).astype(int)})

def pipeline(extra=()):
    prep = ColumnTransformer([
        ("num", StandardScaler(), NUM + list(extra)),
        ("cat", OneHotEncoder(handle_unknown="ignore"), CAT),
        ("sat", make_pipeline(SimpleImputer(strategy="median", add_indicator=True), StandardScaler()),
         ["satisfaccion"]),
        ("nuevas", make_pipeline(FunctionTransformer(nuevas, feature_names_out=lambda t, c: NUEVAS),
                                 StandardScaler()),
         ["antiguedad_meses", "fecha_alta", "consumo_gb", "velocidad_mbps", "region", "precio_plan"]),
    ], verbose_feature_names_out=False)
    return make_pipeline(prep, LogisticRegression(max_iter=1000))

print("\n                          validación cruzada   prueba")
for nombre, extra in [("honesto", ()), ("+ gestion_retencion", ("gestion_retencion",)),
                      ("+ dias_sin_pago", ("dias_sin_pago",))]:
    modelo = pipeline(extra)
    cv = cross_val_score(modelo, ent, ent.cancela, cv=5, scoring="roc_auc")
    modelo.fit(ent, ent.cancela)
    prueba = roc_auc_score(pru.cancela, modelo.predict_proba(pru)[:, 1])
    print(f"{nombre:24} {cv.mean():.3f} ± {cv.std():.3f}      {prueba:.3f}")

modelo = pipeline().fit(ent, ent.cancela)
print("\nColumnas que entran al modelo:", len(modelo[0].get_feature_names_out()))
print(list(modelo[0].get_feature_names_out()))
```

2. Córrelo:

```
# Windows
python pipeline.py

# macOS y Linux
python3 pipeline.py
```

3. Fíjate en que `cross_val_score` recibe el pipeline entero, no una tabla ya preparada: en cada pliegue ajusta el escalador, el imputador y el modelo solo con los otros cuatro pliegues.

**Qué observar:** de las columnas numéricas, solo dos pasan de 0,70 de AUC por sí solas: `gestion_retencion` (0,759) y `dias_sin_pago` (0,891), muy por encima de la mejor variable honesta, `antiguedad_meses` (0,667). El pipeline honesto da 0,827 en validación cruzada y 0,824 en prueba, con 30 columnas. Con `gestion_retencion` sube a 0,904 y con `dias_sin_pago`, a 0,940, y las dos mediciones coinciden: como viste en el capítulo 04, la validación cruzada no ve la fuga de la etiqueta. La prueba de sospecha del paso 1, en cambio, la señaló antes de entrenar nada. Con otra versión de scikit-learn las cifras pueden variar en el tercer decimal.

## Por qué el pipeline evita la fuga de datos

> **Imagínalo así.** Un profesor que escribe el examen final después de corregir las tareas, y copia en él las preguntas que más le costaron a sus alumnos, va a obtener notas altísimas. No porque sus alumnos sepan más, sino porque el examen ya conoce a sus alumnos. Para que la nota diga algo, el examen se escribe sin mirar las respuestas de quienes lo van a dar.

El capítulo 04 separó tres formas de **fuga de datos** (*data leakage*): la fuga de la etiqueta, la contaminación entre entrenamiento y prueba, y la fuga por la partición. Allí quedó pendiente la segunda, y es la que el pipeline resuelve.

**La contaminación entre entrenamiento y prueba** (*train-test contamination*) ocurre cuando un paso que aprende de los datos (escalar, imputar, codificar por objetivo, seleccionar variables) se ajusta con todos los clientes antes de partir en entrenamiento y validación. La validación ya «votó» en el preprocesamiento, y la cifra sale mejor de lo que será con clientes nuevos. Con una media o una mediana el efecto es mínimo. Con la selección de variables puede ser enorme, porque elegir columnas es mirar la etiqueta: entre muchas columnas inútiles, como los 200 indicadores de la app, algunas se parecen a `cancela` por pura casualidad, y si las elegiste mirando también los datos de validación, la validación las va a premiar.

El pipeline cierra esta puerta por construcción. Cuando le pasas el pipeline entero a `cross_val_score` o a `GridSearchCV`, cada pliegue ajusta todos los pasos solo con su parte de entrenamiento y después los aplica a su parte de validación. No hay manera de que un dato de validación entre en un `fit`.

*Diagrama: **Preparar y luego partir, o partir y luego preparar.** Se leen las dos columnas de arriba hacia abajo. A la izquierda, con fuga: el escalador y el selector se ajustan con todos los clientes (paso ② en rojo) y recién después se parte, así que la validación ya influyó. A la derecha, sin fuga: primero se parte y el pipeline completo, en naranja, se ajusta solo con entrenamiento y se aplica a la validación. Abajo de cada columna, la cifra que resulta en el laboratorio: 0,806 medido contra 0,744 real a la izquierda, y 0,740 contra 0,744 a la derecha.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html#10-diagrama-2))

> **Laboratorio interactivo: Escalar antes o después de partir: el resultado inflado por la fuga**
>
> Hay 400 clientes para entrenar y 1.500 clientes nuevos para comprobar. Para cada paso elige si se ajusta con todos los datos antes de partir o dentro del pipeline, y compara las dos barras: lo que promete la validación cruzada y lo que pasa con los clientes nuevos. Prueba primero escalar e imputar «antes»; después enciende la selección entre 216 columnas en sus dos versiones, y por último mete al modelo las dos columnas que el capítulo 04 descubrió como fugas.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html#10-lab-2

El último paso del laboratorio agrega algo que el capítulo 04 no podía mostrar: cuánto vale de verdad el modelo con fuga. La validación cruzada con `gestion_retencion` y `dias_sin_pago` promete 0,957. Con clientes nuevos tal como se ven el 1 de julio, sin gestión registrada todavía y con los días sin pago de ese día, el mismo modelo da 0,727: peor que el modelo honesto, que da 0,788. Un modelo con fuga no es un modelo bueno con un número inflado; es un modelo peor.

**Atrapar la fuga de la etiqueta.** Esa fuga viene en la tabla, y ningún pipeline la detecta solo: si le das las columnas, las usa. Pero el pipeline sí puede impedir que entren, y el proyecto puede revisar cada extracción antes de entrenar. Ximena puso tres guardias:

1. **La fecha de cada columna.** Desde el capítulo 04, la extracción trae al lado de cada variable la fecha en que se calculó. Antes de entrenar, una función revisa que ninguna de las columnas que usa el modelo tenga fecha posterior al corte, y si la encuentra, detiene el entrenamiento con un error. Las dos columnas del capítulo 04 siguen en la tabla, para otros análisis, pero no pueden entrar a la lista.
2. **Una lista explícita de columnas.** El `ColumnTransformer` nombra cada columna que usa y, por defecto (`remainder="drop"`), descarta todas las demás. Si Joaquín agrega 200 columnas nuevas o vuelve a traer `dias_sin_pago`, no entran al modelo hasta que alguien las escriba en la lista. Es lo contrario de `df.drop(columns=[...])`, que deja pasar todo lo que nadie se acordó de quitar.
3. **Una prueba de sospecha.** Cada mes, el script mide el AUC de cada columna sola y avisa si alguna pasa de 0,70: más que la mejor variable honesta, la antigüedad, que llega a 0,667. Es la práctica de este capítulo. No prueba que haya fuga, pero obliga a preguntar.

*Diagrama: **Tres guardias entre la extracción y el modelo.** Los datos entran por la izquierda, con sus columnas y la fecha de cada una. La primera guardia, la revisión de fechas, rechaza cualquier columna calculada después del corte. La segunda es la lista explícita del `ColumnTransformer`: lo que no está escrito, no entra. La tercera, la prueba de sospecha, mide cada columna sola y levanta una alarma si alguna predice demasiado. A la derecha, el pipeline que se ajusta dentro de cada pliegue. En rojo, por dónde salen las dos columnas de la primera extracción.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html#10-diagrama-4))

> **Un caso real.** **El hospital escondido en la radiografía.** En 2018, John Zech y sus colegas entrenaron una red neuronal para detectar neumonía en radiografías de tórax de tres sistemas de hospitales. El modelo funcionaba mejor con imágenes de los hospitales con los que se había entrenado que con las de otro. Una de las razones: la red también aprendía a reconocer de qué hospital venía cada imagen, por marcas en la placa y detalles del equipo, y los hospitales tenían tasas de neumonía muy distintas. Parte de lo que «predecía» era el origen de la imagen, no el pulmón. Es una fuga con la misma forma que la de Joaquín: información que está en los datos de entrenamiento y que no dice nada útil sobre el caso nuevo.

> **En la práctica.** **La extracción de octubre.** La siguiente extracción llegó con los 200 indicadores de la app y, como se acordó en el capítulo 04, con `gestion_retencion` y `dias_sin_pago` todavía en la tabla. El pipeline de Ximena no se enteró de ninguna: su lista de columnas no las nombra. La revisión de fechas dejó escrito en el registro del entrenamiento que las dos son posteriores al corte y quedaron fuera. Los indicadores de la app quedaron en espera: antes de sumarlos, Ximena quiere compararlos con validación anidada (capítulo 12), para no repetir lo que el laboratorio mostró con la selección hecha antes de partir. El pipeline honesto completo quedó en 0,824 de AUC en prueba.

## La idea clave

Un modelo solo ve números, y lo que se le da cambia lo que puede aprender. Se escala cuando el modelo mide distancias o penaliza coeficientes; se codifican las categorías con *one-hot* (u ordinal si hay orden real, o por objetivo si son cientos, con cuidado); se imputan los faltantes con un indicador que conserva el hecho de que faltaban; se crean variables que entregan al modelo lo que no ve solo, como el aniversario o el Sur con plan barato; y se seleccionan variables primero con conocimiento del negocio. Todo paso que aprende de los datos va dentro de un `Pipeline` con su `ColumnTransformer`, que se ajusta solo con entrenamiento y se valida entero. Eso cierra la contaminación entre entrenamiento y prueba. La fuga de la etiqueta, una columna que todavía no existe al predecir, no la ve ningún pipeline: se atrapa con la fecha de cada dato, una lista explícita de columnas y una prueba de sospecha que obliga a preguntar.

## Pruébate

### Pruébate

- **¿Por qué k vecinos sin escalar da un AUC de 0,695 y escalando, 0,737, mientras que la logística da 0,758 en los dos casos?**
  Respuesta: Porque k vecinos mide distancias y, sin escalar, `consumo_gb` (de 0 a más de 1.000) decide casi toda la distancia. La logística con 15.000 clientes casi no siente su penalización, y sin penalización la escala no cambia sus predicciones.
- **¿Por qué no conviene codificar `metodo_pago` como 1, 2, 3, 4 y 5 para una regresión logística?**
  Respuesta: Porque el modelo leería un orden y distancias que no existen (como si «tarjeta» fuera el doble de «débito»). Para categorías sin orden se usa *one-hot*.
- **¿Qué agrega `add_indicator=True` al imputar la satisfacción, y por qué importa aquí?**
  Respuesta: Una columna que vale 1 si el cliente no contestó. Importa porque el faltante no es al azar: contestan menos los que reclaman, y no contestar también predice.
- **Un compañero calcula la media de cada columna con los 20.000 clientes, escala, y después parte en entrenamiento y prueba. ¿Qué error comete y qué tan grave es en este caso?**
  Respuesta: Ajusta un paso que aprende (la media y la desviación) con datos de prueba: es una fuga por el preprocesamiento. Con una media el efecto es mínimo, pero el mismo hábito con la selección de variables o la codificación por objetivo infla mucho los resultados.
- **¿Por qué es más seguro nombrar en el `ColumnTransformer` las columnas que entran que quitar con `drop` las que no deben entrar?**
  Respuesta: Porque con la lista explícita, cualquier columna nueva de la extracción (los 200 indicadores, o una fuga que vuelve) queda fuera hasta que alguien decida incluirla; con `drop`, todo lo que nadie se acordó de quitar entra al modelo.
- **¿Qué diferencia hay entre `fit` y `transform` en un pipeline?**
  Respuesta: `fit` aprende de los datos (medias, categorías, medianas, coeficientes) y se hace solo con entrenamiento; `transform` y `predict` aplican lo aprendido a cualquier tabla sin volver a aprender.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la información mutua (*mutual information*) y por qué puede encontrar relaciones que la correlación no ve?
   Pista: busca `mutual_info_classif` en la documentación de scikit-learn.
2. ¿Qué transformaciones de potencia existen, como Box-Cox y Yeo-Johnson, y cuándo conviene usarlas en una columna muy asimétrica como el consumo?
   Pista: busca `PowerTransformer`.
3. ¿Qué es un *feature store* y qué problema resuelve cuando las mismas variables se calculan para entrenar y para predecir en producción?
4. ¿Qué es la discretización (*binning*) con `KBinsDiscretizer` y cuándo conviene convertir una variable numérica en intervalos?
5. ¿Qué es el *hashing trick* para codificar categorías con millones de valores distintos?
   Pista: busca `FeatureHasher`.

## Para saber más

### Para saber más

- [scikit-learn: Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html) · la fuga por el preprocesamiento explicada con código, en inglés
- [scikit-learn: Pipelines and composite estimators](https://scikit-learn.org/stable/modules/compose.html) · Pipeline, ColumnTransformer y FunctionTransformer, en inglés
- [scikit-learn: Imputation of missing values](https://scikit-learn.org/stable/modules/impute.html) · imputadores e indicadores de faltantes, en inglés
- [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html) · los tipos de faltantes y la limpieza antes de modelar
