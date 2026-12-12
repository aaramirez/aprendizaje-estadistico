---
titulo: "Máquinas de soporte vectorial y kernels"
curso: "Aprendizaje automático"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Máquinas de soporte vectorial y kernels

*Entre todas las fronteras que separan dos clases, la máquina de soporte vectorial elige la que deja el margen más ancho, y la decide con unos pocos puntos. Con el truco del kernel separa en un espacio más grande sin calcularlo nunca. Este capítulo la prueba con los clientes que cancelan y responde cuándo conviene usarla hoy.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html.

## El hiperplano de margen máximo

Joaquín Varela, el ingeniero de datos que arma las tablas de Retención, pasó por el escritorio de Ximena con una pregunta: «En la universidad me enseñaron que las máquinas de soporte vectorial eran lo mejor que había para clasificar. ¿Las probaste con los clientes?». Ximena no las había probado. Este capítulo es esa prueba, y su respuesta tiene dos partes: las ideas de la SVM están entre las más bonitas del aprendizaje automático, y en este problema no le ganan al boosting del capítulo 07.

> **Imagínalo así.** En un salón de fiestas hay dos grupos de mesas, los invitados de la novia a un lado y los del novio al otro, y tienes que trazar el pasillo por donde pasarán los mozos. Puedes trazarlo de muchas formas, pero el mejor pasillo es el más ancho posible: el que deja más espacio a cada lado, para que nadie choque con una silla. Ese pasillo lo deciden solo las mesas del borde. Las del fondo podrían moverse y el pasillo seguiría igual.

La **máquina de soporte vectorial** (*support vector machine*, SVM) es un clasificador que busca exactamente ese pasillo. En dos variables, la frontera es una recta; en tres, un plano; con quince variables, como las de Retención, es un **hiperplano** (*hyperplane*): la versión de un plano en muchas dimensiones, que parte el espacio en dos mitades. Se escribe como $w \cdot x + b = 0$, donde $x$ son las variables de un cliente, $w$ es un vector con un peso por variable y $b$ un número que corre la frontera. Un cliente con $w \cdot x + b > 0$ queda del lado de «cancela» y uno con valor negativo, del lado de «se queda». Hasta aquí es lo mismo que la logística del capítulo 03: una frontera lineal.

La diferencia está en cuál de todas las fronteras posibles se elige. Cuando las clases se pueden separar, hay infinitas rectas que lo hacen, y la SVM elige la del **margen** (*margin*) más ancho: la distancia entre la frontera y los puntos más cercanos de cada clase.

*Diagrama: **El hiperplano de margen máximo.** A la izquierda, dos clases de puntos y tres rectas que las separan sin errores; todas pasan rozando algún punto. A la derecha, la recta que elige la SVM, con la franja del margen a cada lado (rosa) y la flecha que mide su ancho. Los tres puntos con anillo tocan el borde de la franja: son los vectores de soporte. Fíjate en que ningún punto entra en la franja y en que la recta queda justo en el medio.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html#08-diagrama-1))

¿Por qué el margen más ancho? Porque deja la mayor distancia de seguridad para los casos nuevos. Un cliente nuevo que se parece a los de una clase, pero no es idéntico a ninguno, cae cerca de ellos; si la frontera pasa rozando, ese pequeño desplazamiento lo manda al lado equivocado. Con un margen ancho, la frontera tolera más variación. La teoría estadística detrás de esta intuición, desarrollada por Vladimir Vapnik y sus colegas entre los años sesenta y noventa, muestra que un margen más ancho se traduce en una cota mejor del error en datos nuevos.

La cuenta tiene una forma limpia. Si se fija la escala de $w$ para que los puntos más cercanos cumplan $w \cdot x + b = \pm 1$, el ancho del margen es $2 / \lVert w \rVert$. Ensanchar el margen es lo mismo que achicar $\lVert w \rVert$. La SVM resuelve entonces un problema de optimización: hacer $\lVert w \rVert^2 / 2$ lo más chico posible, con la condición de que cada punto quede de su lado y fuera del margen. Es un problema convexo, como el de la regresión lineal: tiene una sola solución y se puede encontrar con exactitud.

## Vectores de soporte: los puntos que importan

En la solución de ese problema pasa algo notable: la frontera depende solo de los puntos que quedan justo sobre el borde del margen. Esos puntos se llaman **vectores de soporte** (*support vectors*), porque «sostienen» la frontera, como los pilares sostienen un puente. Todos los demás podrían moverse, desaparecer o duplicarse, mientras no crucen el margen, y la frontera seguiría en el mismo lugar.

Matemáticamente, la SVM se puede reescribir en su **forma dual** (*dual form*), donde la frontera queda como una suma ponderada sobre los puntos de entrenamiento:

$$
f(x) = \sum_i \alpha_i \, y_i \, (x_i \cdot x) + b
$$

Cada punto de entrenamiento $x_i$ tiene un peso $\alpha_i$, y su etiqueta $y_i$ vale +1 o −1. Para casi todos los puntos, $\alpha_i = 0$: no aportan nada. Solo los vectores de soporte tienen $\alpha_i > 0$. Para clasificar a un cliente nuevo, la SVM lo compara con cada vector de soporte mediante el producto $x_i \cdot x$, que mide cuánto se parecen, y suma esas comparaciones con sus pesos.

Esto tiene dos consecuencias prácticas. La primera: el modelo entrenado es compacto cuando hay pocos vectores de soporte, y lento cuando hay muchos, porque cada predicción recorre todos. La segunda, que es la puerta del resto del capítulo: los datos solo aparecen en la fórmula dentro de productos entre pares de puntos. Si cambiamos ese producto por otra medida de parecido, cambiamos la forma de la frontera sin tocar nada más. Ese es el truco del kernel, que llega dos secciones más abajo.

Lo que la SVM entrega para cada cliente no es una probabilidad: es $f(x)$, una distancia firmada a la frontera, que en scikit-learn se obtiene con `decision_function`. Para ordenar clientes por riesgo y calcular el AUC basta, porque solo importa el orden. Si hace falta una probabilidad, scikit-learn la estima con `probability=True`, que ajusta una curva logística sobre esas distancias con validación cruzada interna: es más lento y no siempre queda bien calibrada.

## Margen suave y el parámetro C

Con datos reales, las clases casi nunca se separan del todo. Entre los clientes de Retención hay algunos que tenían todo para quedarse y cancelaron, y otros con todos los síntomas que siguen ahí. Ninguna frontera los deja a todos de su lado, y la SVM de margen duro no tiene solución.

> **Imagínalo así.** Volvamos al pasillo del salón. Algunos invitados del novio se sentaron entre los de la novia. Puedes trazar un pasillo angosto y torcido que respete a cada uno, o uno ancho y derecho que deje a esos pocos del lado equivocado. El organizador decide cuánto le importa cada invitado mal ubicado frente al ancho del pasillo.

La solución de Corinna Cortes y Vladimir Vapnik, en 1995, fue el **margen suave** (*soft margin*): se permite que algunos puntos entren al margen o lo crucen, y cada uno paga una multa proporcional a cuánto se metió. Esa invasión se llama **holgura** (*slack*) y se escribe $\xi_i$: vale 0 para los puntos bien ubicados fuera del margen, entre 0 y 1 para los que están dentro del margen pero del lado correcto, y más de 1 para los que quedaron del lado equivocado. El problema pasa a ser:

$$
\min_{w,\,b} \; \tfrac{1}{2}\lVert w \rVert^2 + C \sum_i \xi_i
$$

El **parámetro C** dice cuánto pesa la suma de multas frente al ancho del margen. Esa multa por punto, $\max(0,\, 1 - y_i f(x_i))$, se llama **pérdida bisagra** (*hinge loss*), por la forma de su gráfico: cero mientras el punto está bien ubicado, y una recta que crece cuando entra al margen.

- **C chico:** los errores salen baratos. El margen se ensancha, muchos puntos quedan adentro y todos ellos pasan a ser vectores de soporte. El modelo es más simple: más sesgo, menos varianza.
- **C grande:** cada error cuesta caro. El margen se angosta para dejar fuera a casi todos; con datos ruidosos, la frontera persigue a cada punto. Menos sesgo, más varianza.

C es un hiperparámetro de regularización, como el lambda de ridge en el capítulo 02, pero al revés: un C grande regulariza **menos**. En scikit-learn vale 1 por omisión, y se elige con validación cruzada.

*Diagrama: **El mismo traslape con dos valores de C.** A la izquierda, C = 0,05: el margen es ancho (2,61), casi todos los puntos del centro quedan dentro de él y 24 son vectores de soporte; las líneas punteadas negras son las holguras, cuánto invade cada punto. A la derecha, C = 100: el margen se angosta a 0,37, solo 5 puntos lo tocan y la frontera gira para dejar mal clasificado a uno solo. Compara la dirección de las dos fronteras: un solo parámetro cambia la respuesta.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html#08-diagrama-2))

> **Laboratorio interactivo: Mueve C y gamma y mira cómo cambian el margen y los vectores de soporte**
>
> Una SVM de verdad, entrenada en tu navegador con el algoritmo SMO cada vez que mueves algo. Empieza con «Con traslape» y kernel lineal: mueve C de un extremo a otro y cuenta los anillos. Después cambia a «Uno dentro de otro» con kernel gaussiano y sube gamma hasta el máximo. Termina con «60 clientes», 30 que cancelan y 30 que se quedan, con su antigüedad y su velocidad.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html#08-lab-2

Un detalle importa mucho con los clientes de Retención: solo el 13,7 % cancela. Con la pérdida bisagra, al margen le conviene dejar a muchos de los que cancelan del lado de «se queda», porque son pocos y sus multas suman menos que las de mover la frontera. La solución es la misma del capítulo 03: pesar más los errores de la clase chica. En scikit-learn, `class_weight="balanced"` multiplica la C de cada clase por la inversa de su frecuencia, unas seis veces más para los que cancelan. Con 4.000 clientes y kernel gaussiano, el AUC de prueba pasa de 0,726 sin pesos a 0,784 con pesos. En una SVM con clases desbalanceadas, eso no es un ajuste fino: es obligatorio.

## El truco del kernel: polinómico y gaussiano

Hay problemas en que ninguna recta sirve, con margen suave o sin él. Si los clientes que cancelan estuvieran rodeados por los que se quedan, como la yema dentro de la clara, cualquier recta dejaría a la mitad de cada grupo del lado equivocado.

> **Imagínalo así.** Sobre una mesa hay monedas rojas en el centro y azules alrededor, y te piden separarlas con una hoja de papel recta. En la mesa es imposible. Pero si das un golpe desde abajo, justo en el centro, las rojas saltan más alto que las azules, y en el aire una hoja horizontal las separa sin problema. Agregar una dimensión, la altura, convirtió un problema imposible en uno fácil.

La idea es crear variables nuevas a partir de las que hay. Si a cada punto $(x_1, x_2)$ se le agrega $z = x_1^2 + x_2^2$, su distancia al centro al cuadrado, los del centro quedan abajo y los de afuera arriba, y un plano horizontal los separa. Ese plano, visto desde arriba, es un círculo en el plano original. A la función que lleva cada punto al espacio grande se la llama **transformación de variables** (*feature map*) y se escribe $\phi(x)$.

> **Laboratorio interactivo: El truco del kernel en 2D y 3D: levanta los puntos y mira aparecer el plano que los separa**
>
> Sube «Levantar los puntos» de 0 a 100 %: cada punto sube según una variable nueva. Gira la vista para ver el plano de perfil y mueve su altura hasta que no quede ningún punto del lado equivocado. Mira el panel de la derecha: el mismo plano, de vuelta en el plano original. Repite con «Cuadrantes cruzados», donde la variable nueva es $x \cdot y$.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html#08-lab-1

El problema de crear las columnas a mano es que crecen sin control. Con quince variables, todos los productos de grado 2 son 120 columnas nuevas; hasta grado 3, más de 800. Y la SVM no necesita las columnas: en su forma dual solo usa productos entre pares de puntos. Si hubiera una función que diera directamente $\phi(x_i) \cdot \phi(x_j)$ a partir de los puntos originales, la SVM trabajaría en el espacio grande sin construirlo jamás. Esa función se llama **kernel** (*núcleo*), y reemplazar el producto por un kernel es el **truco del kernel** (*kernel trick*).

*Diagrama: **El mismo número por dos caminos.** Arriba, dos clientes con dos variables. El camino largo los lleva a tres dimensiones con φ y multiplica allí: da 25. El atajo, en rosa, eleva al cuadrado su producto en el plano original: también da 25, con una sola multiplicación. Abajo, una tabla con los tres kernels más usados: su fórmula, el espacio que simulan y la forma de la frontera que dibujan en el plano.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html#08-diagrama-3))

Los tres kernels que trae `SVC` de scikit-learn, con el parámetro `kernel`:

- **Lineal** (`"linear"`): el producto de siempre, $x \cdot z$. La frontera es un hiperplano en las variables originales.
- **Polinómico** (`"poly"`): $(\gamma \, x \cdot z + r)^d$. Equivale a trabajar con todos los productos de variables hasta grado $d$, y dibuja fronteras curvas suaves.
- **Gaussiano** o **de base radial** (`"rbf"`, *radial basis function*): $\exp(-\gamma \lVert x - z \rVert^2)$. Vale 1 si los dos puntos son iguales y cae hacia 0 a medida que se alejan. Equivale a un espacio de infinitas dimensiones, y la frontera puede tomar casi cualquier forma: islas, curvas, bolsillos. Es el kernel por omisión.

El parámetro **gamma** ($\gamma$) del kernel gaussiano es el alcance de cada punto. Con gamma chico, cada vector de soporte influye en una zona amplia y la frontera es suave. Con gamma grande, cada punto solo influye en su vecindario inmediato, y la frontera se enrosca alrededor de los puntos de entrenamiento: memoriza. Gamma y C se ajustan juntos, con una búsqueda en rejilla como la del capítulo 04, y se compensan: un gamma grande con un C grande es la receta del sobreajuste.

El kernel gaussiano mide distancias, así que las variables tienen que estar en escalas comparables. Sin escalar, el consumo de los clientes, con desviación de unos 130 GB, aplasta a los reclamos, con desviación de 1: la distancia entre dos clientes es casi solo la diferencia de consumo. Con los clientes de Retención, la SVM gaussiana sin escalar cae a 0,708 de AUC. Escalar dentro del pipeline, como muestra el capítulo 10, no es opcional con una SVM.

## SVM para regresión

La misma maquinaria sirve para predecir números. La **regresión de soporte vectorial** (*support vector regression*, SVR) da vuelta la idea del margen: en vez de una calle vacía entre dos clases, busca un tubo de ancho $\varepsilon$ alrededor de la curva de predicción que contenga a la mayor cantidad de puntos. Los errores menores que $\varepsilon$ no cuentan; solo pagan multa los puntos que quedan fuera del tubo, y esos son los vectores de soporte.

> **Imagínalo así.** Un sastre que ajusta un pantalón no persigue cada milímetro: tiene una tolerancia, y mientras la tela esté dentro de ella, no corta. Solo corrige donde se pasa. La SVR trabaja con esa tolerancia: $\varepsilon$ es cuánto error se acepta sin castigo.

En scikit-learn es `SVR`, con los mismos kernels, C y gamma, más `epsilon`. Ximena la probó con la regresión del capítulo 02, predecir el consumo en GB de cada cliente, entrenando con 4.000 clientes. La regresión lineal tuvo un error absoluto medio de 69,0 GB y un R² de 0,511; la SVR con kernel gaussiano, C = 100 y un tubo de 10 GB bajó a 66,6 GB y 0,540, porque capta algo de la curvatura del consumo frente a las personas del hogar. Mejora poco, tarda treinta veces más y es más difícil de explicar que una recta con coeficientes.

## Cuándo usar SVM hoy

Entre fines de los años noventa y comienzos de la década de 2010, la SVM con kernel fue el clasificador de referencia en casi todo: texto, imágenes, bioinformática.

> **Un caso real.** En 1998, Thorsten Joachims publicó un estudio que se volvió clásico: clasificó noticias de la agencia Reuters por tema (economía, granos, petróleo y decenas más) usando como variables las palabras de cada noticia, miles de columnas. Las SVM superaron a todos los métodos de la época, incluidos Bayes ingenuo, k vecinos y los árboles de decisión de entonces, y casi sin ajustar parámetros. La razón: con muchas más variables que ejemplos, casi todo se puede separar con un hiperplano, y lo que importa es elegir bien entre todos los posibles. El margen máximo hace justamente eso.

Después llegaron el boosting con histogramas para las tablas y las redes neuronales para imágenes, audio y texto, y la SVM quedó en un lugar más chico. Ximena hizo su propia prueba con los clientes de Retención:

| Modelo (prueba de 5.000 clientes) | Filas de entrenamiento | AUC prueba | Tiempo de entrenamiento |
|---|---|---|---|
| Logística | 15.000 | 0,798 | 0,1 s |
| SVM lineal (`LinearSVC`) | 15.000 | 0,795 | 0,1 s |
| SVM gaussiana, balanceada | 4.000 | 0,784 | 1,2 s |
| SVM gaussiana, balanceada | 15.000 | 0,789 | 18 s |
| Boosting del capítulo 07 | 15.000 | 0,812 | 1,4 s |

> **En la práctica.** **La respuesta para Joaquín.** Ximena le mostró la tabla. La SVM lineal empata con la logística: las dos son fronteras lineales y solo cambian la pérdida. La gaussiana, con los pesos por clase y una búsqueda de C y gamma en 2.000 clientes, llegó a 0,792 en prueba; con los 15.000 clientes tardó dieciocho segundos en entrenar y nueve mil de ellos quedaron como vectores de soporte, así que también sería lenta para puntuar a los 150.000 clientes cada mes. Joaquín preguntó por qué entonces se la enseñaban como lo mejor. «Lo fue», contestó Ximena, «cuando las tablas eran chicas y no existían los boosting rápidos. El margen y el kernel siguen apareciendo en todas partes; la SVM como modelo, en este problema, no».

El tiempo es el límite más duro. Entrenar una SVM con kernel crece entre el cuadrado y el cubo del número de filas: en la práctica de abajo, pasar de 4.000 a 8.000 clientes multiplica el tiempo por seis. Más allá de unas decenas de miles de filas se vuelve impráctica, salvo con la SVM lineal (`LinearSVC`), que escala bien porque no usa kernel.

Cuándo sigue siendo una buena opción:

- **Datos medianos o chicos, con muchas variables:** texto representado por sus palabras, datos genómicos, espectros de laboratorio. Allí el margen máximo regulariza bien.
- **Cuando se puede definir un parecido a medida:** existen kernels para cadenas de texto, grafos o secuencias de ADN, que comparan objetos sin convertirlos antes en una tabla.
- **Como línea base lineal rápida**, con `LinearSVC`, en problemas de texto con cientos de miles de columnas.
- **Detección de anomalías** con la SVM de una clase (`OneClassSVM`), que el capítulo 09 menciona entre los métodos para casos raros.

Y cuándo no: tablas grandes con columnas de distinto tipo, como la de Retención, donde el boosting gana en precisión y en tiempo; y cuando se necesitan probabilidades bien calibradas o explicaciones simples por cliente.

### Práctica (en la terminal): La SVM con los clientes de Retención y el costo de crecer

Vas a comparar la logística con una SVM lineal y con la SVM gaussiana, con y sin pesos por clase, y a medir cómo crece el tiempo de entrenamiento al duplicar las filas. Entra a `datos-churn` y activa el entorno; no hace falta instalar nada nuevo.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `svm.py` dentro de `datos-churn`:

```
"""Máquinas de soporte vectorial sobre los clientes que cancelan (capítulo 08)."""
import time

import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.svm import SVC, LinearSVC

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)

def prep():
    # La SVM mide distancias: las numéricas se escalan siempre
    return ColumnTransformer([("num", StandardScaler(), NUM),
                              ("cat", OneHotEncoder(handle_unknown="ignore"), CAT)])

def probar(nombre, modelo, filas):
    datos = ent.sample(filas, random_state=42) if filas < len(ent) else ent
    t = time.time()
    m = make_pipeline(prep(), modelo).fit(datos, datos.cancela)
    seg = time.time() - t
    puntaje = m.decision_function(pru)          # distancia firmada a la frontera
    sv = int(m[-1].n_support_.sum()) if hasattr(m[-1], "n_support_") else None
    print(f"{nombre:34} {filas:>6} filas  AUC prueba {roc_auc_score(pru.cancela, puntaje):.3f}"
          f"  {seg:6.1f} s" + (f"  {sv} vectores de soporte" if sv else ""))

probar("logística", LogisticRegression(max_iter=1000), 15000)
probar("SVM lineal (LinearSVC)", LinearSVC(), 15000)
probar("SVM gaussiana, sin pesos", SVC(kernel="rbf"), 4000)
probar("SVM gaussiana, balanceada", SVC(kernel="rbf", class_weight="balanced"), 4000)
probar("SVM gaussiana, balanceada", SVC(kernel="rbf", class_weight="balanced"), 8000)
probar("SVM gaussiana, balanceada", SVC(kernel="rbf", class_weight="balanced"), 15000)
```

2. Córrelo (tarda menos de un minuto):

```
# Windows
python svm.py

# macOS y Linux
python3 svm.py
```

3. Quita `StandardScaler()` (escribe `"passthrough"` en su lugar) y vuelve a correrlo.

**Qué observar:** la logística y la SVM lineal dan 0,798 y 0,795 en un décimo de segundo. La gaussiana sin pesos se queda en 0,732 y con pesos sube a 0,784, con unos 2.500 vectores de soporte de 4.000 clientes. Al pasar de 4.000 a 8.000 filas, el tiempo se multiplica por alrededor de seis, y con 15.000 tarda unos veinte segundos para un AUC de 0,789: más datos no la hicieron mejor que la logística. Sin escalar, las SVM pierden varias centésimas de AUC. Los tiempos dependen de tu computadora, y con otras versiones de scikit-learn las cifras pueden variar en el tercer decimal.

> **Laboratorio interactivo: SVM con scikit-learn, en la página**
>
> El código del capítulo corriendo en tu navegador: la SVM lineal frente a la logística, el kernel gaussiano con y sin pesos por clase, escalar o no escalar, los tres kernels, una búsqueda de C y gamma con validación cruzada y la SVR para predecir el consumo. Las SVM con kernel entrenan con 4.000 clientes o menos, para que tarden segundos y no minutos.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html#08-lab-3

## La idea clave

La SVM elige, entre todas las fronteras que separan dos clases, la que deja el margen más ancho, y esa frontera la deciden solo los vectores de soporte, los puntos del borde. Con datos que se traslapan, el margen suave permite errores y el parámetro C fija cuánto cuestan: C chico da margen ancho y más sesgo; C grande, margen angosto y más varianza. Como la SVM solo usa productos entre pares de puntos, el truco del kernel los reemplaza por una medida de parecido, polinómica o gaussiana, y separa en un espacio más grande sin calcularlo; gamma controla el alcance de cada punto. Exige escalar las variables, pesar las clases desbalanceadas y paciencia, porque crece con el cuadrado de las filas. Hoy brilla con datos medianos y muchas variables; en tablas grandes como la de Retención, el boosting gana.

## Pruébate

### Pruébate

- **¿Qué son los vectores de soporte y qué pasa con la frontera si se borra un punto que no es vector de soporte?**
  Respuesta: Son los puntos que quedan sobre el borde del margen o dentro de él, los únicos con peso distinto de cero en la solución. Si se borra cualquier otro punto, la frontera no cambia.
- **Si aumentas C, ¿el margen se ensancha o se angosta? ¿Por qué?**
  Respuesta: Se angosta: C es el precio de cada punto que invade el margen, y si los errores salen caros, la SVM prefiere un margen angosto que deje fuera a casi todos.
- **¿Por qué hay que escalar las variables antes de una SVM con kernel gaussiano?**
  Respuesta: Porque el kernel gaussiano mide distancias entre clientes; sin escalar, la variable con números más grandes (el consumo en GB) domina la distancia y las demás casi no cuentan.
- **¿Qué permite hacer el truco del kernel que no se podría hacer creando las variables a mano?**
  Respuesta: Trabajar en espacios enormes, incluso de infinitas dimensiones como el del kernel gaussiano, sin construir las columnas: el kernel entrega directamente el producto entre dos puntos en ese espacio.
- **¿Por qué `class_weight="balanced"` es tan importante en una SVM con los clientes de Retención?**
  Respuesta: Porque solo el 13,7 % cancela: sin pesos, a la pérdida bisagra le conviene dejar a muchos de los que cancelan del lado de «se queda». Con pesos, cada error con un cliente que cancela cuesta unas seis veces más.
- **¿Qué devuelve `decision_function` y por qué sirve para calcular el AUC aunque no sea una probabilidad?**
  Respuesta: La distancia firmada de cada cliente a la frontera. El AUC solo depende del orden de los clientes por riesgo, y ese orden lo da igual la distancia que una probabilidad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el teorema de Mercer y qué condición tiene que cumplir una función para poder usarse como kernel?
   Pista: busca «Mercer's theorem positive semidefinite kernel».
2. ¿Qué son la dimensión VC (Vapnik-Chervonenkis) y la minimización del riesgo estructural, y qué relación tienen con el margen?
   Pista: busca «VC dimension margin bound».
3. ¿Cómo aproximan `Nystroem` y `RBFSampler` de scikit-learn un kernel gaussiano para usarlo con millones de filas?
   Pista: busca «kernel approximation» en la documentación de scikit-learn y el artículo de Rahimi y Recht (2007).
4. `LinearSVC` usa por omisión la pérdida bisagra al cuadrado (`squared_hinge`). ¿En qué se diferencia de la bisagra y qué cambia en la solución?
   Pista: busca el parámetro `loss` de `LinearSVC` y la documentación de LIBLINEAR.
5. ¿Cómo se usan los kernels de cadenas (*string kernels*) para clasificar secuencias de proteínas o textos sin convertirlos antes en una tabla?

## Para saber más

### Para saber más

- [scikit-learn: Support Vector Machines](https://scikit-learn.org/stable/modules/svm.html) · SVC, LinearSVC, SVR, kernels, pesos por clase y consejos prácticos, en inglés
- [scikit-learn: RBF SVM parameters](https://scikit-learn.org/stable/auto_examples/svm/plot_rbf_parameters.html) · cómo cambian las fronteras con C y gamma, con un mapa de validación, en inglés
- [LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/) · la biblioteca que usa SVC de scikit-learn por dentro, con su guía práctica para elegir el kernel, C y gamma, en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · el capítulo 9 trata las SVM y los kernels, en inglés
