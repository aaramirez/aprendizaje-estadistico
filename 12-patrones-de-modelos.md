---
titulo: "Patrones de modelos de aprendizaje automático"
curso: "Aprendizaje automático"
posicion: "Capítulo 12 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Patrones de modelos de aprendizaje automático

*Once capítulos dejaron una regla cada uno. Este los junta en el proyecto completo de los clientes que cancelan: línea base primero, todo el preprocesamiento en un pipeline, validación anidada para elegir sin engañarse, ensambles cuando pagan su complejidad y una prueba que se mira una sola vez. Y como hoy muchos modelos los escribe un asistente de IA, termina con el prompt y el verificador que impiden que el asistente se engañe por ti.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html.

Fernando Aguilar tiene que presentar el modelo al comité de la empresa, y le pide a Ximena Robles una sola página: cuánto gana Retención con el modelo, frente a qué, y por qué hay que creerle. Valeria, la ingeniera de aprendizaje automático que llevará el modelo a producción, le pide otra cosa: un script que corra de principio a fin sin que nadie lo toque y una ficha que diga qué datos usa y cómo se midió. Las dos peticiones se responden con lo mismo: el proyecto armado con los patrones del curso.

Un **patrón** (*pattern*) es una solución que se repite porque funciona: no un algoritmo, sino una forma de trabajar. Cada capítulo del curso cerró con uno. Este capítulo los junta, agrega los dos que faltaban (la validación anidada y el *stacking*) y recorre el proyecto de punta a punta.

*Diagrama: **Los doce patrones del curso.** Cada recuadro es un capítulo, con la regla que dejó, agrupados por partes de arriba hacia abajo. Los colores son los de las familias de modelos del curso: azul para los lineales, naranja para datos y validación, morado para los árboles, rosa para las SVM, verde azulado para lo no supervisado. El último recuadro, con borde rojo, es este capítulo: los junta.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html#12-diagrama-1))

## Línea base primero: el modelo más simple que hay que superar

> **Imagínalo así.** Antes de pagar por un curso para correr más rápido, conviene cronometrar cuánto tardas hoy. Sin ese tiempo de partida, cualquier marca nueva parece un logro, y nunca sabrás si el curso sirvió o si solo era un buen día.

La **línea base** (*baseline*) es el modelo más simple que resuelve el problema, y se calcula antes que cualquier otro. En Retención hay dos, y las dos enseñan algo:

- **Decir que nadie cancela** (`DummyClassifier`) acierta con el 86,3 % de los clientes y no encuentra a ninguno de los que se van. Es la línea base estadística: cualquier exactitud por debajo de 86,3 % es peor que no hacer nada, y por eso el curso dejó la exactitud de lado desde el capítulo 03.
- **La regla de Fernando** (llamar a quien tiene dos o más reclamos) es la línea base del negocio: lo que se hace hoy. Medida con la ganancia del capítulo 05 (US$ 109 por cada cliente que se iba y se retiene, US$ 35 por cada llamada a alguien que se quedaba igual), en los 5.000 clientes de prueba la regla llama a 591, acierta con 144 y gana **US$ 51**. Casi nada: lo que gana con los aciertos lo pierde en llamadas de más.

La segunda línea base cambia la conversación con el comité. La pregunta no es «¿el modelo tiene buen AUC?», sino «¿cuánto más gana que lo que hacemos hoy?». La regresión logística con el umbral de 0,243 ya gana US$ 19.674 en la misma prueba. Y una buena línea base, como la logística, también es un patrón: si un modelo complejo apenas la supera, quizás no vale su complejidad.

## *Pipelines* de preprocesamiento

> **Imagínalo así.** Una receta de panadería industrial no dice «agrega la harina que te parezca»: fija las cantidades, el orden y el horno, y cualquier turno produce el mismo pan. Si el panadero cambia de turno, la receta no cambia con él.

El capítulo 10 dejó todo el preprocesamiento dentro de un `Pipeline` con su `ColumnTransformer`: escalar las numéricas, codificar las categorías con *one-hot*, imputar la satisfacción con su indicador. Como patrón tiene tres ventajas que se notan al llegar al proyecto:

1. **Evita la contaminación entre entrenamiento y prueba.** Cada paso que aprende de los datos se ajusta solo con entrenamiento, también dentro de cada pliegue de la validación cruzada.
2. **Es un solo objeto.** Lo que se guarda y se entrega a producción es el pipeline completo; Valeria no tiene que reescribir el preprocesamiento en otro lugar y arriesgarse a que no coincida.
3. **Nombra las columnas que usa.** Las fugas de la etiqueta del capítulo 04 no entran porque nadie las escribió en la lista.

Y permite lo que sigue: buscar hiperparámetros y comparar modelos sobre el pipeline entero, con `GridSearchCV` y `cross_val_score`, sin tocar los datos a mano.

## Validación cruzada anidada: elegir y evaluar sin engañarse

> **Imagínalo así.** En un concurso de cocina, si el mismo jurado prueba diez platos y elige el mejor, la nota de ese plato es optimista: algo de su ventaja fue el humor del jurado ese día. Para saber cuánto vale de verdad, hay que dárselo a probar a otro jurado, que no participó en la elección.

El capítulo 04 lo advirtió: la mejor puntuación de una búsqueda de hiperparámetros es optimista. Si pruebas 60 valores de k y te quedas con el que dio el mejor promedio de validación cruzada, esa cifra ganó un concurso medido con los mismos datos que la miden. Parte de su ventaja es suerte, y la suerte no se repite con clientes nuevos.

La **validación cruzada anidada** (*nested cross-validation*) separa los dos trabajos en dos bucles:

- El **bucle externo** parte los datos en, digamos, 5 pliegues. Cada vez aparta uno para evaluar.
- El **bucle interno**, con los otros cuatro, hace la búsqueda completa: su propia validación cruzada para elegir el hiperparámetro.
- El modelo elegido por el bucle interno se entrena con esos cuatro pliegues y se mide **una vez** en el pliegue apartado, que no participó en la elección.

El promedio de los cinco pliegues externos estima cuánto vale el procedimiento completo de «buscar y entrenar», que es lo que de verdad vas a hacer cuando haya datos nuevos. En scikit-learn son dos líneas: un `GridSearchCV` (el bucle interno) dentro de un `cross_val_score` (el externo).

*Diagrama: **Validación anidada: un bucle para elegir dentro de otro para evaluar.** A la izquierda, el bucle externo: cinco filas, una por pliegue, con el pliegue de prueba en ámbar y el resto en azul. La tercera fila está rodeada: a la derecha se ve su bucle interno, que vuelve a partir los cuatro pliegues de entrenamiento para elegir k. Abajo, la estimación honesta (el promedio de los cinco externos) y la trampa: informar el mejor promedio interno como si fuera el resultado.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html#12-diagrama-2))

> **Laboratorio interactivo: Validación anidada frente a simple: mira cuánto se infla el resultado cuando se elige y evalúa con los mismos datos**
>
> Cada columna del gráfico es una muestra al azar de clientes. En cada una, el laboratorio busca el mejor k de un modelo de k vecinos con validación cruzada simple (triángulo rojo), hace lo mismo con validación anidada (círculo azul) y prueba el k elegido con 1.000 clientes nuevos (círculo verde). Las líneas punteadas son los promedios. Cambia cuántos valores de k se prueban y cuántos clientes hay en la muestra, y mira cuándo la cifra simple se despega de la real.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html#12-lab-1

Con 200 clientes y 60 valores de k, la validación simple promete en promedio 0,777, la anidada dice 0,737 y con clientes nuevos se obtiene 0,734. Con un solo valor de k no hay nada que elegir y las dos coinciden; con 400 clientes la distancia se achica. Con los 15.000 clientes del proyecto, la inflación es pequeña, y por eso el capítulo 04 pudo usar la búsqueda en rejilla simple sin grandes sorpresas. La validación anidada importa más cuanto menos datos tienes y cuantos más candidatos comparas: justo la situación de quien prueba muchos modelos con una muestra chica.

## *Bagging* y *stacking*

> **Imagínalo así.** Para estimar cuántos caramelos hay en un frasco, el promedio de lo que dicen cien personas suele acertar más que casi cualquiera de ellas: unos se pasan y otros se quedan cortos, y los errores se compensan. Y si sabes que tu tía siempre adivina bien y tu primo siempre exagera, puedes hacer algo mejor que el promedio: escuchar más a tu tía.

Los ensambles del capítulo 07 combinan muchos modelos en uno. Hay dos formas de hacerlo que conviene distinguir:

- **Bagging** (*bootstrap aggregating*, agregación por remuestreo) entrena muchas copias **del mismo modelo**, cada una con una muestra con reposición de los datos, y promedia sus predicciones. Sirve para modelos inestables, de varianza alta: un árbol sin límite da 0,586 de AUC en la prueba, y el *bagging* de 60 árboles parecidos da 0,791. El bosque aleatorio es *bagging* más un sorteo de variables en cada pregunta.
- **Stacking** (*stacked generalization*, apilamiento) combina **modelos distintos** con un **metamodelo** (*meta-model*) que aprende cuánto creerle a cada uno. Los modelos base predicen cada cliente de entrenamiento por validación cruzada, sin haberlo visto, y esas predicciones son las variables del metamodelo. Si el metamodelo aprendiera de predicciones hechas sobre los clientes con que se entrenaron los modelos base, le creería al que más memoriza.

*Diagrama: **Cómo se arma un *stacking*.** A la izquierda, los datos ya preparados por el pipeline. En el centro, tres modelos base en azul: la logística, k vecinos y un bosque aleatorio. Sus predicciones fuera de pliegue forman una tabla nueva, en morado, con una columna por modelo. Esa tabla entra al metamodelo, en rosa, una regresión logística que da la probabilidad final. La nota de abajo distingue *bagging* de *stacking*.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html#12-diagrama-3))

> **Laboratorio interactivo: Arma un *stacking* con tres modelos y compáralo contra la línea base**
>
> Cinco ejemplos con scikit-learn sobre los 20.000 clientes: las líneas base, los tres modelos base por separado, el *stacking*, el *bagging* de árboles y la validación anidada con 600 clientes. Cada tabla trae el AUC y la ganancia de Retención en la prueba con el umbral de 0,243. Mira los resultados guardados y, si quieres, carga Python y cámbialos: por ejemplo, saca a k vecinos del *stacking* y mira si la ganancia cambia.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html#12-lab-2

El *stacking* de la logística, k vecinos y un bosque da 0,808 de AUC y US$ 22.289 de ganancia en la prueba; el bosque solo, 0,805 y US$ 21.470. El metamodelo le da casi todo el peso al bosque (4,97), algo a la logística (2,48) y poco a k vecinos (1,14). La mejora existe y es pequeña: unos US$ 800 en 5.000 clientes, a cambio de entrenar cuatro modelos, mantenerlos y explicarlos. Ese es el patrón real del *stacking*: se usa cuando los modelos base se equivocan en lugares distintos y cuando la ganancia paga la complejidad. En concursos de datos, donde una milésima decide el primer lugar, casi siempre se usa; en una empresa, muchas veces no.

## El proyecto de los clientes que cancelan, de punta a punta

> **Imagínalo así.** Un piloto, por experto que sea, repasa la lista de verificación antes de cada despegue: combustible, flaps, frenos. No porque no sepa, sino porque la lista no se cansa ni se distrae, y los errores caros casi siempre son olvidos de cosas sabidas.

El proyecto completo es la lista de verificación del curso, en el orden de la figura del capítulo 01. Ximena lo dejó en un solo script, `proyecto.py`, que corre de principio a fin con un comando y no necesita que nadie mire en medio.

*Diagrama: **El proyecto en ocho pasos, con sus cifras.** La fila de arriba, de izquierda a derecha, decide qué se mide y contra qué: el problema y su métrica de ganancia, los datos sin las fugas, la partición con la prueba bajo llave y la línea base. La fila de abajo, de derecha a izquierda, construye: el pipeline, la validación anidada que elige el modelo, la prueba que se mira una sola vez y lo que se entrega. Las cifras son las de la práctica de esta sección.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html#12-diagrama-4))

### Práctica (en la terminal): Corre el proyecto completo y entrega el modelo con su ficha

Vas a correr el proyecto en un solo script: línea base, pipeline, validación anidada entre la logística y el boosting, una sola mirada a la prueba y la entrega del modelo con su ficha. Entra a `datos-churn` y activa el entorno, como en los capítulos anteriores. Tarda uno o dos minutos: la validación anidada entrena decenas de modelos.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este script como `proyecto.py`:

```
"""Capítulo 12: el proyecto de los clientes que cancelan, de punta a punta y sin engañarse."""
import json

import joblib
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.dummy import DummyClassifier
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import GridSearchCV, StratifiedKFold, cross_val_score, train_test_split
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

# 1. Datos y partición: la prueba se aparta ahora y no se toca hasta el paso 5
df = pd.read_csv("datos/clientes.csv")
FUGAS = ["gestion_retencion", "dias_sin_pago"]          # medidas después del corte (capítulo 10)
ent, pru = train_test_split(df.drop(columns=FUGAS), test_size=0.25, random_state=42,
                            stratify=df.cancela)
NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
UMBRAL, GANA, CUESTA = 0.243, 109, 35                    # costos de Retención (capítulo 05)

def ganancia(marca, y):
    return GANA * int((marca & (y == 1)).sum()) - CUESTA * int((marca & (y == 0)).sum())

# 2. Línea base: lo que hay que superar
nadie = DummyClassifier(strategy="prior").fit(ent, ent.cancela)
print(f"Línea base 'nadie cancela': AUC {roc_auc_score(pru.cancela, nadie.predict_proba(pru)[:, 1]):.3f}")
print(f"Regla de Fernando (2+ reclamos): ganancia en prueba US$ {ganancia(pru.reclamos_90d >= 2, pru.cancela):,}")

# 3. Todo el preprocesamiento dentro del pipeline (capítulo 10)
prep = ColumnTransformer([
    ("num", StandardScaler(), NUM),
    ("cat", OneHotEncoder(handle_unknown="ignore"), CAT),
    ("sat", Pipeline([("imp", SimpleImputer(strategy="median", add_indicator=True)),
                      ("esc", StandardScaler())]), ["satisfaccion"])])
candidatos = {
    "logística": (Pipeline([("prep", prep), ("modelo", LogisticRegression(max_iter=1000))]),
                  {"modelo__C": [0.01, 0.1, 1.0]}),
    "boosting": (Pipeline([("prep", prep), ("modelo", HistGradientBoostingClassifier(
                     max_leaf_nodes=8, min_samples_leaf=100, max_iter=180, random_state=42))]),
                 {"modelo__learning_rate": [0.03, 0.05, 0.1]}),
}

# 4. Validación anidada: elegir hiperparámetros dentro, evaluar fuera, solo con entrenamiento
externa = StratifiedKFold(5, shuffle=True, random_state=42)
interna = StratifiedKFold(3, shuffle=True, random_state=7)
resumen = {}
for nombre, (pipe, rejilla) in candidatos.items():
    busqueda = GridSearchCV(pipe, rejilla, cv=interna, scoring="roc_auc")
    notas = cross_val_score(busqueda, ent, ent.cancela, cv=externa, scoring="roc_auc")
    resumen[nombre] = notas.mean()
    print(f"{nombre:10} AUC anidado {notas.mean():.3f} ± {notas.std():.3f}")
ganador = max(resumen, key=resumen.get)

# 5. El ganador se ajusta con todo el entrenamiento y se mide UNA vez en la prueba
pipe, rejilla = candidatos[ganador]
final = GridSearchCV(pipe, rejilla, cv=interna, scoring="roc_auc").fit(ent, ent.cancela)
prob = final.predict_proba(pru)[:, 1]
marca = prob >= UMBRAL
print(f"\nGanador: {ganador} {final.best_params_}")
print(f"Prueba: AUC {roc_auc_score(pru.cancela, prob):.3f} · llama a {marca.sum()} · "
      f"ganancia US$ {ganancia(marca, pru.cancela):,}")

# 6. Lo que se entrega: el modelo y su ficha
joblib.dump(final.best_estimator_, "modelo_cancelacion.joblib")
ficha = {"modelo": ganador, "parametros": final.best_params_, "auc_anidado": round(resumen[ganador], 3),
         "auc_prueba": round(roc_auc_score(pru.cancela, prob), 3), "umbral": UMBRAL,
         "fecha_corte": "2026-07-01", "columnas_excluidas": FUGAS + ["cliente_id", "fecha_alta"],
         "semilla_datos": 42}
with open("ficha_modelo.json", "w", encoding="utf-8") as f:
    json.dump(ficha, f, ensure_ascii=False, indent=2)
print("Guardados modelo_cancelacion.joblib y ficha_modelo.json")
```

2. Córrelo y abre `ficha_modelo.json`:

```
# Windows
python proyecto.py

# macOS y Linux
python3 proyecto.py
```

**Qué observar:** la regla de Fernando gana US$ 51 en la prueba. La validación anidada da 0,819 a la logística y 0,827 al boosting, con desviaciones de menos de 0,01: la diferencia es chica pero consistente, y gana el boosting con tasa de aprendizaje 0,05. En la prueba, mirada una sola vez, el boosting da 0,828 (casi lo mismo que la anidada prometió), llama a 837 clientes y gana US$ 25.137. La ficha guarda lo que Valeria necesita: qué modelo es, con qué parámetros, cómo se midió, qué columnas se excluyeron y por qué. Las cifras pueden variar en el tercer decimal con otra versión de scikit-learn.

El script deja dos cosas que valen tanto como el AUC. La primera es la explicación: la cascada SHAP de cada cliente del capítulo 11, que Marisol usa para elegir qué decir en cada llamada. La segunda es la ficha, el punto de partida de Valeria. Versionar los datos y el modelo, servirlo cada mes, vigilar que los clientes de diciembre se parezcan a los de julio y reentrenar cuando dejen de parecerse ya no es entrenar: es llevar el modelo a producción, y es el tema de [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html).

> **En la práctica.** **La página para el comité.** Ximena le entregó a Fernando una página con tres cifras y una frase. Las cifras: hoy, con la regla de los dos reclamos, Retención gana US$ 51 cada 5.000 clientes; con el modelo, US$ 25.137 con la misma oferta, llamando a 837 clientes en lugar de 591; y la cifra se midió en clientes que el modelo no vio, con una prueba mirada una sola vez. La frase: «la ganancia supone que la llamada convence al 40 % de los que iban a cancelar; propongo medirlo con un grupo de control durante tres meses». Fernando presentó las tres cifras y aprobó la prueba con grupo de control.

## Prompts para generar un modelo sin engañarse

> **Imagínalo así.** Un contratista hábil puede levantar una pared en una tarde, pero si nadie le dijo dónde va la puerta, ni le revisa la plomada al final, la pared puede quedar recta, sólida y en el lugar equivocado. Un buen encargo dice qué, dónde, con qué y cómo se va a revisar, y la revisión la hace alguien que no levantó la pared.

Un asistente de IA escribe en un minuto el script que a Ximena le llevó semanas. También puede escribir en un minuto un modelo que se engaña con total convicción: que usa `dias_sin_pago` porque «mejora el AUC», que escala antes de partir, que elige el modelo mirando la prueba, que informa la exactitud de 87 % como un logro o que inventa cifras plausibles en el resumen. Asistentes de chat como ChatGPT, Claude, Gemini o Copilot, y asistentes de código como Claude Code, Codex, Cursor o Gemini CLI (ejemplos a noviembre de 2026; cambian rápido), escriben buen código de scikit-learn cuando el pedido trae las reglas que este curso fue juntando. Son cuatro:

1. **Sin fuga de datos.** Las columnas permitidas, con nombre, y las prohibidas con su razón; todo el preprocesamiento dentro de un pipeline.
2. **Validación correcta.** La partición fija, la validación anidada para elegir, la prueba usada una sola vez.
3. **Línea base.** La de siempre y la del negocio, calculadas en el mismo script.
4. **La métrica que importa.** La ganancia con los costos y el umbral de Retención, además del AUC.

Antes del prompt va un **archivo de instrucciones** (*instructions file*) que el asistente lee al empezar a trabajar en la carpeta (`AGENTS.md`, `CLAUDE.md` u otro, según la herramienta). El método general para escribirlo está en [Ingeniería de software](https://aaramirez.github.io/desarrollo-de-aplicaciones/temario.html); este es el de la carpeta `datos-churn`:

```
# Modelo de cancelación de Retención: instrucciones para asistentes

## Datos
- Origen: datos/clientes.csv, creado por generar_clientes.py con semilla 42. Solo lectura.
  Nunca datos reales de clientes; no descargues ni inventes datos.
- Fecha de corte: 2026-07-01. Etiqueta: cancela (abandono voluntario en 90 días).
- Prohibidas en cualquier modelo: gestion_retencion y dias_sin_pago (se miden después
  del corte), cliente_id, fecha_alta como texto, plan y velocidad_mbps (repiten precio_plan).

## Cómo se trabaja
- Partición: train_test_split(test_size=0.25, random_state=42, stratify=cancela).
- Todo el preprocesamiento dentro de un Pipeline con ColumnTransformer que nombra sus columnas.
- Hiperparámetros con validación cruzada; comparar modelos con validación anidada.
- La prueba se usa una sola vez, al final, con el modelo ya elegido.
- Métrica de negocio: ganancia = 109 × aciertos − 35 × llamadas de más, umbral 0,243.
  La definición es de Fernando Aguilar; no se cambia sin él.

## Terminado significa
- python modelo_churn.py corre de principio a fin en una carpeta recién generada.
- python verificar_modelo.py modelo_churn.py da todo «ok».
- Ninguna cifra del resultado escrita a mano en el código.
```

Y este es el prompt. Cada línea responde a un error concreto que un asistente comete si no se le pide lo contrario:

```
Contexto: el archivo de instrucciones del proyecto. Python 3.11 o más, scikit-learn 1.8 o más.

Escribe modelo_churn.py, que se corre desde la carpeta datos-churn y entrena el modelo
de cancelación sin engañarse.

1. Datos: lee solo datos/clientes.csv. Usa únicamente estas columnas: antiguedad_meses,
   precio_plan, servicios_extra, consumo_gb, velocidad_pct, caidas_90d, reclamos_90d,
   llamadas_soporte_90d, facturas_tarde_12m, uso_app_30d, fin_promo_60d, satisfaccion,
   tipo_cliente, region, contrato y metodo_pago. No uses ninguna otra, aunque mejore el AUC.
2. Partición: la del archivo de instrucciones, antes de cualquier otro cálculo.
3. Línea base: DummyClassifier y la regla «2 o más reclamos», con AUC y ganancia en prueba.
4. Pipeline: StandardScaler para las numéricas, OneHotEncoder(handle_unknown="ignore") para
   las categóricas, SimpleImputer(strategy="median", add_indicator=True) para satisfaccion.
5. Candidatos: regresión logística (C en 0.01, 0.1, 1) y HistGradientBoostingClassifier
   (learning_rate en 0.03, 0.05, 0.1). Compáralos con validación anidada: GridSearchCV
   dentro de cross_val_score, externa de 5 pliegues e interna de 3, solo con entrenamiento.
6. El ganador se ajusta con todo el entrenamiento y se evalúa una sola vez en la prueba:
   AUC y ganancia con umbral 0,243.
7. Salidas: modelo_cancelacion.joblib (el pipeline completo) y resultados.json con las claves
   modelo, parametros, auc_anidado_logistica, auc_anidado_boosting, auc_prueba,
   ganancia_prueba, ganancia_regla, umbral y supuestos (lista de toda decisión que este
   pedido no fije).

Para comprobar: python verificar_modelo.py modelo_churn.py debe dar todo «ok». No
modifiques verificar_modelo.py. Si algo falla, muéstrame la salida y explica la causa
antes de cambiar el código.
```

*Diagrama: **Un modelo con un asistente, de punta a punta.** Participantes arriba: Ximena, el asistente, el script que el asistente escribe y el verificador, que escribe una persona. El tiempo corre hacia abajo. ① Ximena envía las instrucciones y el prompt; ② recibe el script; ③ lo corre con los datos de semilla 42; ④ el script deja el modelo y `resultados.json`; ⑤ el verificador recalcula las cifras sin leer el código de entrenamiento. Si ⑥ algo falla, la salida vuelve al asistente, en rojo, sin tocar el verificador; si ⑦ todo da «ok», el modelo pasa a revisión con su ficha. A la derecha, las tres fases.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html#12-diagrama-5))

El verificador es la pieza que convierte «parece que funciona» en una comprobación, y no confía en nada de lo que el script informa. Carga el modelo guardado y baraja, una por una, las columnas prohibidas: si alguna predicción cambia, el modelo depende de una fuga. Recalcula el AUC y la ganancia en la prueba y los compara con los informados, para atrapar cifras inventadas o copiadas. Exige que el AUC esté en un rango creíble (más de 0,90 en este problema huele a fuga), que el modelo supere a la regla de Fernando y que el código use validación anidada, pipeline y línea base.

### Práctica (en la terminal): Pídele el modelo a un asistente y verifícalo sin leer su código

Vas a pedirle el modelo a un asistente de IA, primero con un pedido corto y después con las instrucciones y el prompt de esta sección, y a comprobar cada versión con un programa que no sabe cómo está escrita. Sirve cualquier asistente, también los gratuitos en el navegador (copias el código a un archivo). Trabaja en `datos-churn` con el entorno activo. No le pases al asistente datos reales de ninguna empresa.

Guarda este programa como `verificar_modelo.py`:

```
"""Verifica, sin leer cómo se entrenó, el modelo que dejó un script en modelo_cancelacion.joblib y resultados.json.

Uso: python verificar_modelo.py modelo_churn.py
"""
import json
import re
import sys
from pathlib import Path

import joblib
import pandas as pd
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split

script = Path(sys.argv[1] if len(sys.argv) > 1 else "modelo_churn.py")
codigo = script.read_text(encoding="utf-8")
res = json.loads(Path("resultados.json").read_text(encoding="utf-8"))
modelo = joblib.load("modelo_cancelacion.joblib")
df = pd.read_csv("datos/clientes.csv")
_, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)
fallas = 0

def revisar(ok, texto):
    global fallas
    fallas += not ok
    print(f"[{' ok ' if ok else 'MAL '}] {texto}")

# 1. El modelo no usa columnas medidas después del corte: barajarlas no debe cambiar ninguna predicción
base = modelo.predict_proba(pru)[:, 1]
for col in ["gestion_retencion", "dias_sin_pago", "cliente_id"]:
    otra = pru.copy()
    otra[col] = otra[col].sample(frac=1, random_state=0).to_numpy()
    revisar(abs(modelo.predict_proba(otra)[:, 1] - base).max() < 1e-9, f"el modelo no depende de {col}")
# 2. Las cifras se pueden recalcular: el AUC informado coincide con el del modelo guardado
auc = roc_auc_score(pru.cancela, base)
revisar(abs(auc - float(res.get("auc_prueba", -1))) < 0.002,
        f"AUC de prueba recalculado {auc:.3f} = informado {res.get('auc_prueba')}")
revisar(0.75 <= auc <= 0.88, "AUC en un rango creíble (más de 0,90 aquí huele a fuga)")
# 3. La métrica del negocio: ganancia con el umbral de los costos, frente a la regla de hoy
marca = base >= 0.243
gan = 109 * int((marca & (pru.cancela == 1)).sum()) - 35 * int((marca & (pru.cancela == 0)).sum())
regla = pru.reclamos_90d >= 2
gan_regla = 109 * int((regla & (pru.cancela == 1)).sum()) - 35 * int((regla & (pru.cancela == 0)).sum())
revisar(abs(gan - float(res.get("ganancia_prueba", -1))) <= 1, f"ganancia recalculada US$ {gan:,} = informada")
revisar(gan > gan_regla, f"supera a la regla de 2+ reclamos (US$ {gan_regla:,})")
# 4. Validación honesta, en el código
revisar("GridSearchCV" in codigo and "cross_val_score" in codigo, "validación anidada (búsqueda dentro de cross_val_score)")
revisar("Pipeline" in codigo or "make_pipeline" in codigo, "preprocesamiento dentro de un pipeline")
revisar("DummyClassifier" in codigo, "línea base calculada")
revisar(not re.search(r"fit\(\s*pru|fit_transform\(\s*pru|\.fit\(\s*df\b", codigo),
        "nada se ajusta con la prueba ni con la tabla completa")
revisar(bool(res.get("supuestos")), f"supuestos escritos: {len(res.get('supuestos') or [])}")
print("\nTodo en orden: el modelo puede pasar a revisión." if fallas == 0 else
      f"\n{fallas} problema(s): devuélvele esta salida al asistente, sin cambiar este verificador.")
```

1. Pídele al asistente: «Con scikit-learn, entrena el mejor modelo posible para predecir la columna cancela de datos/clientes.csv. Guarda el modelo en modelo_cancelacion.joblib y el AUC de prueba y la ganancia en resultados.json». Guarda la respuesta como `modelo_corto.py`, córrela y luego corre el verificador sobre ella.
2. En una conversación nueva, pega el archivo de instrucciones y el prompt de esta sección. Guarda la respuesta como `modelo_churn.py` y córrela con el verificador:

```
# Windows
python modelo_corto.py
python verificar_modelo.py modelo_corto.py
python modelo_churn.py
python verificar_modelo.py modelo_churn.py

# macOS y Linux
python3 modelo_corto.py
python3 verificar_modelo.py modelo_corto.py
python3 modelo_churn.py
python3 verificar_modelo.py modelo_churn.py
```

3. Si el verificador marca algún «MAL», pégale al asistente la salida completa, sin editar el verificador, y repite hasta que todo dé «ok».

**Qué observar:** con el pedido corto, lo más común es que el asistente use todas las columnas, incluidas las dos fugas, y que el verificador marque «el modelo no depende de dias_sin_pago» como MAL, con un AUC sospechoso por encima de 0,90; también suelen faltar la línea base, la validación anidada o los supuestos. Con el prompt completo, el modelo debería quedar cerca de 0,83 de AUC y de US$ 25.000 de ganancia, frente a los US$ 51 de la regla. Los asistentes cambian y cada respuesta es distinta: lo que no cambia es que el verificador, escrito por ti, decide.

## Lo que sigue: redes neuronales en Aprendizaje profundo y producción en IA en producción (MLOps)

El curso termina donde empiezan otros tres caminos. Las **redes neuronales** apilan capas de modelos parecidos a la regresión logística y aprenden con descenso de gradiente, el mismo del capítulo 02; brillan con imágenes, sonido y texto, y en tablas como la de Retención rara vez le ganan al boosting. Están en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html). Llevar el modelo a **producción**, con datos versionados, servicio, monitoreo de la deriva y reentrenamiento, es [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html), donde Valeria toma el modelo de Ximena. Y antes de que un modelo decida sobre personas en temas sensibles, como el crédito o el empleo, conviene medir su sesgo y su impacto con [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html). El aprendizaje por refuerzo, el tercer tipo del capítulo 01, tiene su propio curso: [Aprendizaje por refuerzo](https://aaramirez.github.io/aprendizaje-por-refuerzo/temario.html).

## La idea clave

Un modelo se construye con una lista de verificación, no con inspiración. Primero la línea base, la estadística y la del negocio, porque sin ella ninguna cifra significa nada: aquí la regla de hoy ganaba US$ 51. Todo el preprocesamiento va en un pipeline que nombra sus columnas, se ajusta solo con entrenamiento y se entrega entero. Para elegir entre modelos e hiperparámetros sin engañarse, la validación anidada separa el bucle que elige del que evalúa. Los ensambles se usan cuando pagan su complejidad: el *bagging* rescata a modelos inestables y el *stacking* combina modelos distintos con un metamodelo entrenado sobre predicciones fuera de pliegue. La prueba se mira una sola vez y se informa en la métrica del negocio. Y cuando el código lo escribe un asistente, el pedido lleva esas reglas y la última palabra la tiene un verificador que el asistente no escribió.

## Pruébate

### Pruébate

- **¿Por qué la regla de Fernando, que encuentra a uno de cada cinco clientes que se van, gana solo US$ 51 en la prueba?**
  Respuesta: Porque de los 591 clientes que llama, solo 144 iban a cancelar: lo que gana con ellos (US$ 109 cada uno) lo pierde con las 447 llamadas a clientes que se quedaban igual (US$ 35 cada una).
- **Una búsqueda prueba 60 valores de k y el mejor da 0,777 de AUC en validación cruzada. ¿Por qué esa cifra es optimista y qué la corrige?**
  Respuesta: Porque ganó un concurso medido con los mismos datos: parte de su ventaja es suerte. La corrige la validación anidada, que elige en un bucle interno y mide en pliegues externos que no participaron en la elección.
- **¿Cuándo importa más la validación anidada y cuándo importa poco?**
  Respuesta: Importa más con pocos datos y muchos candidatos, donde la suerte de la búsqueda pesa. Con 15.000 clientes y pocas configuraciones, la inflación es pequeña.
- **¿Por qué el metamodelo de un *stacking* se entrena con predicciones fuera de pliegue?**
  Respuesta: Porque si aprendiera de predicciones hechas sobre los mismos clientes con que se entrenaron los modelos base, le creería al modelo que más memoriza, que en datos nuevos es el peor.
- **El *stacking* gana US$ 800 más que el bosque solo en 5.000 clientes. ¿Qué preguntas harías antes de ponerlo en producción?**
  Respuesta: Si esa diferencia es estable (en otra partición o con validación anidada), cuánto cuesta entrenar, mantener y explicar cuatro modelos en lugar de uno, y si la ganancia extra paga ese costo.
- **¿Qué comprueba el verificador al barajar `dias_sin_pago` en la prueba?**
  Respuesta: Que ninguna predicción cambie: si cambian, el modelo depende de esa columna, que se mide después del corte. Así detecta la fuga sin leer el código de entrenamiento.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la optimización bayesiana de hiperparámetros y en qué se diferencia de la búsqueda en rejilla y la aleatoria?
   Pista: busca «Optuna» o «bayesian hyperparameter optimization».
2. ¿Qué es el AutoML y qué partes de la lista de verificación de este capítulo automatiza, y cuáles no?
   Pista: busca «auto-sklearn» o «FLAML».
3. ¿Qué es una ficha de modelo (*model card*) según la propuesta de Margaret Mitchell y sus colegas de 2019, y qué secciones tiene?
4. ¿Qué es la deriva de datos (*data drift*) y cómo se detecta que los clientes de diciembre ya no se parecen a los de julio?
5. ¿Qué es el *blending* y en qué se diferencia del *stacking* con validación cruzada?
   Pista: busca «blending vs stacking Netflix Prize».

## Para saber más

### Para saber más

- [scikit-learn: Nested versus non-nested cross-validation](https://scikit-learn.org/stable/auto_examples/model_selection/plot_nested_cross_validation_iris.html) · el ejemplo oficial que mide la inflación, en inglés
- [scikit-learn: Ensembles](https://scikit-learn.org/stable/modules/ensemble.html) · bagging, bosques, boosting y stacking, en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · el libro de referencia del curso, gratuito, con versión en Python, en inglés
- [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html) · lo que pasa con el modelo después de este capítulo
