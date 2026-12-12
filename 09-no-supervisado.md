---
titulo: "Aprendizaje no supervisado: agrupar y reducir dimensión"
curso: "Aprendizaje automático"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Aprendizaje no supervisado: agrupar y reducir dimensión

*Sin una etiqueta que predecir, el aprendizaje busca estructura: grupos de clientes parecidos, unas pocas direcciones que resumen muchas variables y los casos que no se parecen a nadie. Este capítulo recorre k-means, el agrupamiento jerárquico, DBSCAN, PCA, t-SNE, UMAP y la detección de anomalías con los clientes de Retención, y muestra cómo juzgar un resultado que no tiene respuesta correcta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html.

## Agrupar sin etiquetas: qué es un buen grupo

El modelo de boosting ya dice a quién llamar. Fernando Aguilar tiene ahora otra pregunta: «Marisol les ofrece a todos el mismo descuento. ¿Qué tipos de clientes tenemos? A lo mejor no todos necesitan lo mismo». Esta vez no hay nada que predecir. Nadie etiquetó a los clientes por tipo; Ximena tiene que descubrir los tipos en los datos.

Ese es el terreno del **aprendizaje no supervisado** (*unsupervised learning*), que el capítulo 01 presentó: hay variables, pero no hay etiqueta. La tarea más común es el **agrupamiento** (*clustering*): formar grupos, o **clústeres** (*clusters*), de casos parecidos entre sí y distintos de los demás. Las otras dos de este capítulo son reducir la dimensión y encontrar casos raros.

> **Imagínalo así.** Te regalan una caja con mil botones mezclados y te piden ordenarlos. Nadie te dice cuántos tipos hay. Puedes agruparlos por color, por tamaño o por número de agujeros, y cada criterio da grupos distintos, todos razonables. Un buen orden es uno en que los botones de cada montón se parecen mucho entre sí, los montones se distinguen a simple vista y, sobre todo, te sirve para lo que necesitabas: coser una camisa.

Un buen grupo cumple dos condiciones que se pueden medir:

- **Cohesión** (*cohesion*): sus miembros están cerca entre sí.
- **Separación** (*separation*): está lejos de los otros grupos.

Las dos dependen de qué significa «cerca», y aquí está la decisión más importante de todo el capítulo. Casi todos los métodos miden la **distancia euclidiana** (*Euclidean distance*), la de la regla, entre los clientes. Si una variable va de 0 a 1.000 GB y otra de 0 a 11 reclamos, la primera decide sola quién está cerca de quién. Por eso, antes de agrupar, las variables se **estandarizan** (*standardize*): a cada una se le resta su media y se la divide por su desviación estándar, para que todas pesen parecido. Ximena usa diez variables de comportamiento de los clientes, estandarizadas, y deja afuera la etiqueta `cancela`.

*Diagrama: **Un buen grupo y el dendrograma.** A la izquierda, diez clientes en tres grupos. Para el cliente C, la línea sólida mide la distancia a su propio grupo (a, la cohesión) y la punteada, la distancia al grupo vecino más cercano (b, la separación); con las dos se calcula su silueta. A la derecha, el agrupamiento jerárquico de los mismos diez clientes: se lee de abajo hacia arriba, y la altura de cada unión dice cuán distintos eran los grupos que se unieron. La línea roja punteada corta el árbol en tres grupos.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html#09-diagrama-1))

La medida que combina las dos condiciones se llama **silueta** (*silhouette*). Para cada punto, $a$ es su distancia media a los de su grupo y $b$, su distancia media a los del grupo vecino más cercano. Su silueta es $(b - a)/\max(a, b)$: cerca de 1 si está bien ubicado, cerca de 0 si está en la frontera entre dos grupos y negativa si estaría mejor en otro. La silueta de un agrupamiento es el promedio de la de todos los puntos.

Hay una tercera condición que no mide ninguna fórmula: que el grupo **sirva**. El capítulo 07 del curso de [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html) segmenta clientes con reglas fijadas a mano (RFM) y propone cuatro preguntas para validar un segmento con el negocio: tamaño útil, distinto de los demás, estable en el tiempo y con una acción asociada. Valen igual para los grupos de un algoritmo.

## k-means y cómo elegir k: codo y silueta

El método de agrupamiento más usado es **k-means** (*k medias*). Pide de antemano el número de grupos, $k$, y representa cada grupo por su **centro** o **centroide** (*centroid*): el promedio de sus miembros.

> **Imagínalo así.** Una cadena quiere abrir tres bodegas para abastecer a sus tiendas. Pone tres alfileres al azar en el mapa, asigna cada tienda a la bodega más cercana, y después mueve cada alfiler al centro de las tiendas que le tocaron. Con los alfileres en otro lugar, algunas tiendas quedan más cerca de otra bodega, así que reasigna. Repite hasta que nada cambia. Eso es k-means.

El algoritmo, que se conoce como **algoritmo de Lloyd** (*Lloyd's algorithm*), alterna dos pasos:

1. **Asignar:** cada punto se va con el centro más cercano.
2. **Mover:** cada centro se coloca en el promedio de los puntos que le tocaron.

Se repite hasta que ningún punto cambia de grupo. Cada vuelta baja la **inercia** (*inertia*), la suma de las distancias al cuadrado de cada punto a su centro, así que el algoritmo siempre termina. Lo que no garantiza es llegar a la mejor solución posible: según dónde caigan los centros iniciales, puede quedarse en una peor. Por eso scikit-learn elige los centros iniciales con **k-means++**, que los reparte lejos unos de otros, y repite todo varias veces (`n_init`) para quedarse con la menor inercia.

> **Laboratorio interactivo: k-means paso a paso: asigna, mueve los centros y repite hasta que se estabilicen**
>
> Trescientos clientes al azar, con su antigüedad y su consumo del último mes. Pulsa «1 · Asignar» y «2 · Mover los centros» varias veces y mira la línea punteada que deja cada centro. Después pulsa «Repetir hasta que se estabilice» y lee la forma de los grupos. Ahora activa «Estandarizar las dos variables» y repite. Termina probando «Otros centros iniciales».
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html#09-lab-1

k-means tiene supuestos que conviene conocer. Como cada punto se va con el centro más cercano, la frontera entre dos grupos es una recta a mitad de camino entre sus centros: los grupos salen **convexos** (*convex*, sin entrantes) y de tamaños parecidos, como manchas redondas. Si los grupos verdaderos tienen forma de luna, de anillo o tamaños muy distintos, k-means los parte mal. Y siempre asigna todos los puntos a algún grupo, incluso los que no se parecen a nadie.

Queda la pregunta de cuántos grupos pedir. Hay dos herramientas clásicas:

- **El codo** (*elbow method*): se entrena k-means con distintos valores de $k$ y se grafica la inercia. Siempre baja, porque con más centros cada punto queda más cerca de uno, pero si hay grupos reales, la curva cae fuerte hasta el $k$ correcto y después se aplana. Ese quiebre es el codo.
- **La silueta media** para cada $k$: se elige el que la hace más alta.

*Diagrama: **El codo y la silueta, con y sin grupos reales.** A la izquierda, la inercia relativa a k = 2: la línea gris punteada viene de datos simulados con cuatro manchas y tiene un codo claro en k = 4; la línea verde azulada son los 20.000 clientes y baja suave, sin codo. A la derecha, la silueta media para cada k: las manchas simuladas llegan a 0,76 en k = 4; los clientes rondan 0,1 para cualquier k.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html#09-diagrama-3))

Con los clientes de Retención, la figura da una lección incómoda. No hay codo, y la silueta más alta es 0,19 con $k = 2$ y luego queda cerca de 0,12. Los clientes no vienen en manchas separadas: forman una nube continua, con zonas más y menos pobladas. k-means igual la parte, y la partición puede ser útil, pero el número de grupos no lo dicta la estadística. Ximena eligió $k = 4$ porque Retención puede manejar cuatro campañas distintas, y porque los cuatro grupos se pueden describir:

| Grupo | Clientes | Lo que lo distingue | Cancela |
|---|---|---|---|
| Nuevos y de plan barato | 8.330 | 15 meses de antigüedad y US$ 27 de plan, en promedio | 16 % |
| Con problemas técnicos | 2.697 | 2,2 reclamos, 3 llamadas a soporte y 1,7 caídas en 90 días; velocidad del 85 % | 27 % |
| Antiguos con más servicios | 4.337 | 57 meses de antigüedad y 1,75 servicios extra | 5 % |
| Plan caro y mucho consumo | 4.636 | US$ 50 de plan y 388 GB al mes | 10 % |

La última columna usa la etiqueta, que k-means nunca vio. Que los grupos cancelen tan distinto, del 5 % al 27 %, es una buena señal: un grupo útil se nota en algo que no se usó para formarlo.

> **En la práctica.** **Cuatro grupos, cuatro conversaciones.** Ximena presentó la tabla a Fernando y a Marisol. El grupo de los problemas técnicos cambió la discusión: a esos clientes un descuento no les arregla nada; necesitan una visita técnica, y quien la decide no es Retención. Fernando propuso derivarlos al área técnica antes de llamarlos. Para los antiguos con más servicios, Marisol sugirió no llamar con descuentos: cancelan poco y la llamada cuesta US$ 35. Los nuevos de plan barato son el grupo más grande y el del aniversario del capítulo 07. Nadie pidió cambiar el modelo de boosting: los grupos no predicen mejor, pero ayudan a decidir qué decir en cada llamada.

## Agrupamiento jerárquico y dendrogramas

k-means da una partición plana. El **agrupamiento jerárquico** (*hierarchical clustering*) da toda una familia de particiones anidadas, desde un grupo por cliente hasta un solo grupo con todos, y deja elegir después dónde cortar.

La versión más usada es la **aglomerativa** (*agglomerative*): empieza con cada punto en su propio grupo y, en cada paso, une los dos grupos más parecidos. Lo que cambia entre variantes es cómo se mide la distancia entre dos grupos, el **enlace** (*linkage*):

- **Simple** (*single*): la distancia entre sus puntos más cercanos. Sigue formas alargadas, pero encadena grupos a través de puntos sueltos.
- **Completo** (*complete*): la distancia entre sus puntos más lejanos. Da grupos compactos.
- **Promedio** (*average*): el promedio de todas las distancias entre pares.
- **Ward:** une los dos grupos que menos aumentan la varianza interna. Busca lo mismo que k-means y es el enlace por omisión de `AgglomerativeClustering` en scikit-learn.

El resultado se dibuja como un **dendrograma** (*dendrogram*), el árbol de la derecha de la primera figura. Cada unión es una línea horizontal a la altura de la distancia entre los grupos que se unen. Cortar el dendrograma con una línea horizontal decide cuántos grupos quedan; un buen lugar es justo debajo de un salto alto, donde dos grupos muy distintos estaban por unirse.

El precio es la memoria: el método aglomerativo necesita las distancias entre todos los pares de puntos, unos 200 millones de pares con 20.000 clientes. En la práctica se usa con muestras o con datos chicos. Ximena lo corrió con una muestra de 2.000 clientes y $k = 4$, y lo comparó con k-means usando el **índice de Rand ajustado** (*adjusted Rand index*, ARI), que vale 1 cuando dos agrupamientos coinciden del todo y 0 cuando coinciden como al azar. Dio 0,16: coinciden poco. En una nube sin manchas claras, cada algoritmo corta por otro lugar. Los grupos no son una propiedad de los datos, sino de cómo se los corta.

## DBSCAN: grupos por densidad y ruido

**DBSCAN** (*Density-Based Spatial Clustering of Applications with Noise*, agrupamiento espacial por densidad con ruido), de Ester, Kriegel, Sander y Xu, de 1996, cambia la idea de grupo: un grupo es una zona densa de puntos, separada de otras por zonas vacías, tenga la forma que tenga.

> **Imagínalo así.** Mira una ciudad de noche desde un avión. Los barrios son manchas de luces apretadas, unidas por calles iluminadas, y entre ellos hay campo oscuro. Nadie te dijo cuántos barrios hay ni qué forma tienen: los ves porque las luces están juntas. Las casas solas en medio del campo no pertenecen a ningún barrio.

DBSCAN tiene dos parámetros: un radio, `eps` ($\varepsilon$), y un número mínimo de vecinos, `min_samples`. Con ellos clasifica cada punto:

- **Núcleo** (*core*): tiene al menos `min_samples` puntos, contándose, dentro de su radio.
- **Borde** (*border*): no tiene vecinos suficientes, pero está dentro del radio de un núcleo.
- **Ruido** (*noise*): no está cerca de ningún núcleo. scikit-learn le pone la etiqueta −1.

Un grupo crece de núcleo en núcleo: si dos núcleos se alcanzan, están en el mismo grupo.

*Diagrama: **Núcleo, borde y ruido.** Treinta y un puntos con radio 0,95 y cuatro vecinos mínimos. Los círculos punteados muestran el radio alrededor de tres puntos: el núcleo tiene muchos vecinos adentro; el borde tiene un núcleo dentro de su radio, pero pocos vecinos; el ruido no alcanza a ningún núcleo. Se forman dos grupos de formas distintas y seis puntos quedan como ruido.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html#09-diagrama-2))

Sus ventajas son las debilidades de k-means: no pide el número de grupos, encuentra formas arbitrarias y separa el ruido en vez de forzarlo dentro de un grupo. Su debilidad es que usa un solo radio para todo el espacio: si un grupo es apretado y otro disperso, ningún `eps` sirve para los dos.

> **Laboratorio interactivo: Los mismos datos con k-means y DBSCAN: dónde acierta y dónde falla cada uno**
>
> Cinco formas de datos inventados, con los dos algoritmos lado a lado. Empieza con «Tres manchas»: los dos aciertan. Pasa a «Dos lunas» y «Anillos», y busca un radio con el que DBSCAN acierte. Prueba «Manchas con ruido» y mira qué hace cada uno con los puntos sueltos. Termina con «Densidades distintas»: ¿hay algún radio que sirva?
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html#09-lab-2

Con los clientes de Retención, DBSCAN da la misma respuesta que la silueta, por otro camino: con un radio chico salen veinte grupitos en los bordes y miles de clientes como ruido; con uno más grande, casi todos caen en un solo grupo gigante. Nunca aparecen varios grupos grandes y separados, porque no los hay.

## PCA: reducir dimensión conservando la varianza

Ximena describe a cada cliente con diez variables. No se pueden graficar diez dimensiones, y muchas variables dicen casi lo mismo: los reclamos y las llamadas a soporte tienen una correlación de 0,66. **Reducir la dimensión** (*dimensionality reduction*) es resumir muchas variables en pocas, perdiendo lo menos posible.

> **Imagínalo así.** La sombra de una tetera en la pared depende de dónde pongas la lámpara. Desde arriba, la sombra es un círculo y no se distingue de una taza. De costado, se ven el pico y el asa, y la reconoces enseguida. Las dos sombras son planas, pero una conserva mucho más de la forma. PCA busca la posición de la lámpara que da la sombra más informativa.

El **análisis de componentes principales** (*principal component analysis*, PCA) busca nuevas direcciones en el espacio de las variables, llamadas **componentes principales** (*principal components*), con dos condiciones. La primera componente es la dirección en que los datos están más dispersos: la que conserva más **varianza** (*variance*). La segunda es la de más varianza entre las perpendiculares a la primera, y así sucesivamente. Cada componente es una combinación lineal de las variables originales, con pesos llamados **cargas** (*loadings*). PCA es una rotación: con todas las componentes no se pierde nada; la reducción viene de quedarse con las primeras. La teoría, con autovalores y la descomposición en valores singulares, está en [Multivariante](https://aaramirez.github.io/mate-multivariante/temario.html).

> **Laboratorio interactivo: PCA en vivo: gira los datos y mira cuánta varianza explica cada componente**
>
> Una nube de puntos de dos variables estandarizadas. Gira el eje verde y mira las sombras de los puntos sobre él: cuanto más estiradas, más varianza conserva. Busca el ángulo que la hace máxima y compáralo con «Ir a la primera componente». Después baja la correlación a 0 y súbela a 0,95: ¿cuánto resume la primera componente en cada caso?
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html#09-lab-3

Con las diez variables estandarizadas de los clientes, la primera componente explica el 19,5 % de la varianza, las dos primeras el 34,6 %, y hacen falta siete para pasar del 80 %. Es lo que pasa cuando las variables están poco correlacionadas: no hay atajo. Las cargas dicen qué resume cada componente: la primera pesa sobre todo reclamos, llamadas y caídas, una especie de «índice de problemas técnicos»; la segunda, antigüedad, servicios, consumo y precio, «el tamaño de la relación con la empresa». Graficar a los clientes en esas dos componentes separa al grupo de los problemas técnicos del resto.

PCA se usa para visualizar, para comprimir variables muy correlacionadas antes de un modelo y para quitar ruido. Igual que k-means, depende de la escala: sin estandarizar, la primera componente sería casi solo el consumo, la variable con más varianza en sus unidades.

## t-SNE y UMAP para ver datos de muchas dimensiones

PCA es lineal: solo puede rotar y proyectar. Si la estructura de los datos es curva, una proyección plana la aplasta. Los métodos de **aprendizaje de variedades** (*manifold learning*) buscan un mapa en dos dimensiones que conserve quién es vecino de quién, aunque deforme todo lo demás.

> **Imagínalo así.** El mapa del metro de una gran ciudad no respeta las distancias ni las curvas reales de las vías: estaciones lejanas aparecen cerca y las líneas se dibujan rectas. Pero conserva lo que importa para viajar: qué estación sigue a cuál y dónde se combinan las líneas. t-SNE y UMAP dibujan mapas de metro de los datos.

- **t-SNE** (*t-distributed Stochastic Neighbor Embedding*), de van der Maaten y Hinton, de 2008, calcula para cada punto qué tan probable es que otro sea su vecino, en el espacio original y en el mapa, y acomoda el mapa para que las dos se parezcan. Su parámetro principal, la **perplejidad** (*perplexity*), es aproximadamente cuántos vecinos considera cada punto. Está en scikit-learn como `TSNE`.
- **UMAP** (*Uniform Manifold Approximation and Projection*), de McInnes, Healy y Melville, de 2018, sigue una idea parecida con otra base matemática; es mucho más rápido con muchos puntos y suele conservar mejor la estructura global. Está en la biblioteca `umap-learn`, fuera de scikit-learn.

Los dos sirven para mirar, no para medir. En un mapa de t-SNE, el tamaño de los grupos y las distancias entre ellos no significan casi nada, y con otra perplejidad o con otra semilla el dibujo cambia. Un mapa con islas bien separadas no prueba que haya grupos: t-SNE puede dibujar islas en datos sin estructura. Por eso se usan para explorar y generar hipótesis, que después se comprueban con otras herramientas, y casi nunca como variables de entrada de un modelo.

## Detección de anomalías

La última tarea no busca grupos sino lo contrario: los casos que no se parecen a ningún grupo. Una **anomalía** (*anomaly*), también llamada valor atípico (*outlier*), es un caso tan distinto del resto que hace sospechar de otro origen: un fraude, una falla, un error de carga o, simplemente, un cliente muy poco común.

> **Un caso real.** Un conjunto de datos público muy usado para estudiar fraude tiene 284.807 transacciones con tarjeta de crédito hechas por clientes europeos en dos días de septiembre de 2013, que el grupo de aprendizaje automático de la Universidad Libre de Bruselas publicó en la plataforma Kaggle. Solo 492 son fraudes, el 0,172 %. Con tan pocos ejemplos de la clase que importa, y con defraudadores que cambian de táctica, muchos sistemas no esperan a tener etiquetas: marcan las transacciones que se apartan del comportamiento habitual de cada tarjeta y las mandan a revisar. Es detección de anomalías: no sabe qué es un fraude, solo qué es lo normal.

Los tres métodos más conocidos en scikit-learn:

- **Isolation Forest** (bosque de aislamiento), de Liu, Ting y Zhou, de 2008: arma árboles con preguntas al azar y mide cuántas preguntas hacen falta para aislar a cada punto. Los raros se aíslan con muy pocas, porque están solos en su zona. Es rápido y funciona bien con muchas variables.
- **LOF** (*Local Outlier Factor*, factor de anomalía local): compara la densidad alrededor de cada punto con la de sus vecinos. Detecta puntos raros dentro de su vecindario, aunque no lo sean en el conjunto.
- **SVM de una clase** (`OneClassSVM`): la SVM del capítulo 08 adaptada para envolver a los datos normales con una frontera; lo que queda afuera es anómalo.

Todos necesitan que alguien diga qué proporción se espera de anomalías, el parámetro `contamination`, o un umbral sobre su puntaje. Ximena marcó el 1 % más raro de los clientes con Isolation Forest: 200 clientes con medianas de 4 reclamos, 5 llamadas a soporte y 3 caídas en 90 días, cuando el cliente típico tiene 0, 0 y 1, y con la velocidad por debajo del 80 %. Cancelan el 27,5 %, el doble que el total. Anómalo solo quiere decir poco común: antes de llamarlo fraude o error, alguien tiene que mirar el caso.

### Práctica (en la terminal): Grupos, componentes y casos raros de los clientes

Vas a elegir k con el codo y la silueta, describir cuatro grupos de k-means, ver cuánta varianza explica PCA y marcar el 1 % de clientes más raros; después dibujarás un mapa con PCA y t-SNE. Entra a `datos-churn` y activa el entorno; no hace falta instalar nada nuevo.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `segmentar.py` dentro de `datos-churn`:

```
"""Grupos de clientes, PCA y casos raros, sin usar la etiqueta (capítulo 09)."""
import pandas as pd
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA
from sklearn.ensemble import IsolationForest
from sklearn.metrics import silhouette_score
from sklearn.preprocessing import StandardScaler

VARS = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
        "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m", "uso_app_30d"]
df = pd.read_csv("datos/clientes.csv")
X = StandardScaler().fit_transform(df[VARS])     # media 0 y desviación 1: todas pesan igual

# 1. Elegir k: inercia (codo) y silueta
print("k   inercia   silueta")
for k in range(2, 9):
    km = KMeans(n_clusters=k, n_init=10, random_state=42).fit(X)
    sil = silhouette_score(X, km.labels_, sample_size=4000, random_state=42)
    print(f"{k}  {km.inertia_:9.0f}   {sil:.3f}")

# 2. Cuatro grupos, descritos con los promedios; la etiqueta se mira recién al final
df["grupo"] = KMeans(n_clusters=4, n_init=10, random_state=42).fit_predict(X)
perfil = df.groupby("grupo")[VARS + ["cancela"]].mean()
perfil.insert(0, "clientes", df.grupo.value_counts().sort_index())
pd.set_option("display.width", 160)
print("\nPerfil de los grupos:")
print(perfil.T.round(2))

# 3. PCA: cuánta varianza explican las componentes
pca = PCA().fit(X)
print("\nVarianza explicada acumulada (%):", (100 * pca.explained_variance_ratio_.cumsum()).round(1))
df[["pc1", "pc2"]] = pca.transform(X)[:, :2]

# 4. Casos raros: el 1 % más fácil de aislar
df["raro"] = IsolationForest(contamination=0.01, random_state=42).fit_predict(X) == -1
print(f"\n{df.raro.sum()} clientes raros; cancelan el {df[df.raro].cancela.mean():.1%} "
      f"(el total, {df.cancela.mean():.1%})")
df[["cliente_id", "grupo", "pc1", "pc2", "raro"]].to_csv("datos/segmentos.csv", index=False)
print("Guardado datos/segmentos.csv")
```

2. Guarda este segundo programa como `mapa.py`, que dibuja 2.000 clientes con PCA y con t-SNE, coloreados por grupo:

```
"""PCA y t-SNE de 2.000 clientes, coloreados por grupo (capítulo 09). Requiere segmentos.csv."""
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.manifold import TSNE
from sklearn.preprocessing import StandardScaler

VARS = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
        "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m", "uso_app_30d"]
df = pd.read_csv("datos/clientes.csv").merge(pd.read_csv("datos/segmentos.csv"), on="cliente_id")
m = df.sample(2000, random_state=42)
xy = TSNE(n_components=2, perplexity=30, random_state=42).fit_transform(StandardScaler().fit_transform(m[VARS]))
fig, ejes = plt.subplots(1, 2, figsize=(11, 5))
ejes[0].scatter(m.pc1, m.pc2, c=m.grupo, cmap="tab10", s=6)
ejes[0].set_title("PCA: dos componentes")
ejes[1].scatter(xy[:, 0], xy[:, 1], c=m.grupo, cmap="tab10", s=6)
ejes[1].set_title("t-SNE (perplejidad 30)")
fig.savefig("mapa_clientes.png", dpi=110, bbox_inches="tight")
print("Guardado mapa_clientes.png")
```

3. Córrelos en orden (el primero tarda unos segundos; t-SNE, alrededor de medio minuto) y abre `mapa_clientes.png`:

```
# Windows
python segmentar.py
python mapa.py

# macOS y Linux
python3 segmentar.py
python3 mapa.py
```

4. Cambia `perplexity=30` por `5` y luego por `100`, y compara los mapas.

**Qué observar:** la inercia baja de 175.338 a 121.578 sin un codo claro, y la silueta queda entre 0,10 y 0,19: no hay grupos naturales. Los cuatro grupos coinciden con la tabla del capítulo, y sus tasas de cancelación van del 5 % al 27 % aunque k-means nunca vio la etiqueta. Las dos primeras componentes suman el 34,6 % de la varianza. Los 200 clientes raros cancelan el 27,5 %. En el mapa, PCA separa al grupo de los problemas técnicos a lo largo del eje horizontal; t-SNE dibuja zonas más definidas, y su forma cambia con la perplejidad, mientras que los datos son los mismos. Con otras versiones de scikit-learn, las cifras pueden variar en el tercer decimal y el mapa de t-SNE puede verse distinto.

> **Laboratorio interactivo: Agrupar, reducir y encontrar raros con scikit-learn, en la página**
>
> El código del capítulo corriendo en tu navegador sobre los 20.000 clientes: cuatro grupos de k-means con su perfil, el codo y la silueta, las componentes de PCA, el agrupamiento jerárquico en una muestra, DBSCAN y los clientes raros con Isolation Forest. Prueba cambiar el número de grupos o las variables de `VARS` y mira cómo cambian los perfiles.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html#09-lab-4

## La idea clave

Sin etiqueta, aprender es descubrir estructura, y el resultado se juzga por su cohesión, su separación y, sobre todo, por si sirve para decidir. k-means alterna asignar y mover centros hasta estabilizarse; pide k, prefiere grupos redondos y depende de la escala, así que primero se estandariza. El codo y la silueta ayudan a elegir k cuando hay grupos reales; cuando no los hay, lo decide el negocio. El agrupamiento jerárquico da un dendrograma que se corta donde convenga, y DBSCAN encuentra grupos de cualquier forma y separa el ruido. PCA resume muchas variables en pocas direcciones que conservan la mayor varianza; t-SNE y UMAP dibujan mapas que sirven para mirar, no para medir. Y la detección de anomalías marca lo poco común para que una persona lo revise.

## Pruébate

### Pruébate

- **¿Por qué hay que estandarizar las variables antes de k-means?**
  Respuesta: Porque k-means mide distancias euclidianas, y una variable con números grandes, como el consumo en GB, dominaría la distancia. Estandarizadas, todas pesan parecido.
- **En k-means, ¿por qué el resultado puede cambiar si cambian los centros iniciales, y qué hace scikit-learn para evitarlo?**
  Respuesta: Porque el algoritmo baja la inercia paso a paso y puede quedarse en una solución peor que la mejor posible. scikit-learn reparte los centros iniciales con k-means++ y repite el algoritmo `n_init` veces, quedándose con la menor inercia.
- **Un punto tiene a = 2 y b = 3. ¿Cuánto vale su silueta y qué significa?**
  Respuesta: $(3 - 2)/3 \approx 0{,}33$: está más cerca de su grupo que del vecino, pero no por mucho.
- **¿Qué hace DBSCAN con un cliente que no está cerca de ningún núcleo, y qué haría k-means con el mismo cliente?**
  Respuesta: DBSCAN lo marca como ruido (etiqueta −1) y no lo pone en ningún grupo; k-means lo asigna igual al centro más cercano, y ese cliente corre el centro.
- **La primera componente principal de los clientes pesa sobre todo reclamos, llamadas y caídas. ¿Cómo la interpretarías?**
  Respuesta: Como un índice de problemas técnicos del servicio: los clientes con valores altos en esa componente reclaman, llaman a soporte y sufren cortes más que el resto.
- **¿Por qué no conviene sacar conclusiones de las distancias entre islas en un mapa de t-SNE?**
  Respuesta: Porque t-SNE solo intenta conservar quién es vecino de quién; las distancias entre grupos y sus tamaños en el mapa no reflejan las del espacio original y cambian con la perplejidad y la semilla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es HDBSCAN y cómo resuelve el problema de DBSCAN con grupos de densidades distintas?
   Pista: busca `HDBSCAN` en la documentación de scikit-learn.
2. ¿Qué son los modelos de mezcla gaussiana y en qué se diferencia una asignación «blanda», con probabilidades, de la de k-means?
   Pista: busca `GaussianMixture` y el algoritmo EM.
3. ¿Qué es la maldición de la dimensionalidad y por qué las distancias entre puntos se parecen todas cuando hay cientos de variables?
4. ¿Qué es el estadístico de la brecha (*gap statistic*) para elegir k y qué compara?
   Pista: busca el artículo de Tibshirani, Walther y Hastie (2001).
5. ¿Cómo combina el PCA con kernel (*Kernel PCA*) las ideas de este capítulo y del anterior?
   Pista: busca `KernelPCA` en la documentación de scikit-learn.

## Para saber más

### Para saber más

- [scikit-learn: Clustering](https://scikit-learn.org/stable/modules/clustering.html) · k-means, jerárquico, DBSCAN y una tabla que compara todos los métodos sobre las mismas formas, en inglés
- [scikit-learn: Novelty and Outlier Detection](https://scikit-learn.org/stable/modules/outlier_detection.html) · Isolation Forest, LOF y la SVM de una clase, en inglés
- [How to Use t-SNE Effectively](https://distill.pub/2016/misread-tsne/) · Wattenberg, Viégas y Johnson muestran, con ejemplos interactivos, cómo engaña un mapa de t-SNE, en inglés
- [UMAP: documentación](https://umap-learn.readthedocs.io/) · cómo funciona UMAP y cómo usarlo desde Python, en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · el capítulo 12 trata PCA y agrupamiento, en inglés
