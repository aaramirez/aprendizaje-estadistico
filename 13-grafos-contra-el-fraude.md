---
titulo: "Grafos y redes para detectar fraude"
curso: "Aprendizaje automático"
posicion: "Capítulo 13 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Grafos y redes para detectar fraude

*Una cuenta nueva que recibe transferencias y las reenvía el mismo día puede ser un estudiante que divide el alquiler o una mula de una red de lavado. Mirada sola, la fila no lo dice. Mirada junto a las cuentas con que comparte teléfono, dispositivo y dirección, muchas veces sí. Este capítulo dibuja los datos como un grafo, mide quién conecta a quién, encuentra los grupos que se conectan demasiado entre sí, extiende la sospecha desde los fraudes confirmados y convierte todo eso en variables para un boosting, validado sin la fuga que esconden los datos conectados.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html.

## Del registro suelto a la red: cuentas, teléfonos, dispositivos y direcciones como nodos y aristas (los recorridos de grafos están en Algoritmos y estructuras de datos)

Durante doce capítulos, cada fila fue un cliente que decidía solo. La validación del [capítulo 04](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html), las métricas del [05](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html) y los árboles del [07](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html) daban por hecho que una fila no sabe nada de las demás. Esta última parte del curso rompe ese supuesto.

Aurora Salcedo es científica de datos del equipo antifraude de **Banco Ejemplo**, un banco mediano ficticio de la región con unos 800 mil clientes. Su problema son las **mulas** (*money mules*): personas que prestan o abren una cuenta para que pase por ella dinero robado, a cambio de una comisión. Vista sola, una mula se parece a un cliente común. Pero las mulas no trabajan solas. Las recluta alguien, y ese alguien suele abrirles la cuenta desde su propio celular, darles el mismo teléfono de contacto o inscribirlas en la misma dirección inventada. La pista no está en la fila, sino en lo que la fila comparte con otras.

> **Imagínalo así.** En las películas de detectives hay una pared con fotos y papeles, y el investigador los une con hilos rojos: esta persona llamó a este número, este número aparece en aquel contrato, aquel contrato tiene la firma de otra persona. Ninguna foto dice mucho sola. Lo que delata a la banda es la forma de la telaraña: muchos hilos que vuelven siempre al mismo punto.

Esa pared es un **grafo** (*graph*): un conjunto de **nodos** (*nodes*, también vértices) unidos por **aristas** (*edges*). En el grafo de Aurora hay nodos de cuatro tipos (cuentas, teléfonos, dispositivos y direcciones) y dos clases de aristas: una cuenta se une a cada teléfono, dispositivo o dirección que registró, y dos cuentas se unen cuando una le transfirió a la otra. Las aristas pueden tener un **peso** (*weight*), como el número de transferencias.

*Diagrama: **De la tabla al grafo.** A la izquierda, cinco filas de la tabla de cuentas, cada una con su teléfono, su dispositivo y su dirección; vistas como filas parecen independientes. A la derecha, las mismas filas como grafo: las cuentas son círculos y cada teléfono, dispositivo o dirección es un solo nodo, aunque aparezca en varias filas. Tres cuentas que no tienen nada raro por separado resultan colgar del mismo celular y de la misma dirección, y una de ellas le transfiere a la cuarta.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html#13-diagrama-1))

Unos pocos términos alcanzan para todo el capítulo. Los **vecinos** (*neighbors*) de un nodo son los que están unidos a él por una arista. Un **camino** (*path*) es una sucesión de aristas que lleva de un nodo a otro, y su largo es el número de **saltos** (*hops*). Dos cuentas que comparten teléfono están a dos saltos: cuenta, teléfono, cuenta. Un **componente conexo** (*connected component*) es un pedazo del grafo en el que se puede ir de cualquier nodo a cualquier otro.

Cómo recorrer un grafo, buscar el camino más corto o guardar sus aristas en memoria es el tema de [Algoritmos y estructuras de datos](https://aaramirez.github.io/algoritmos/temario.html). Aquí se usan ya hechos. En Python, la biblioteca **networkx** trae todo lo de este capítulo para grafos de miles o cientos de miles de nodos. Cuando el grafo crece a cientos de millones de aristas, los bancos lo guardan en una **base de datos de grafos** (*graph database*), como Neo4j, Amazon Neptune o TigerGraph (ejemplos públicos del mercado).

## Centralidad: grado, intermediación y PageRank

> **Imagínalo así.** En un colegio hay tres maneras de ser importante. Está el popular, que conoce a todo el mundo. Está el que conoce a poca gente, pero es el único que tiene amigos en dos cursos que no se hablan, así que todos los chismes entre esos cursos pasan por él. Y está el que no es tan popular, pero es el mejor amigo de los populares. Si quieres saber quién mueve el colegio, los tres importan, y por razones distintas.

Una **medida de centralidad** (*centrality measure*) le pone a cada nodo un número que dice cuán importante es su posición en la red. Hay muchas; tres resuelven casi todo:

- **Grado** (*degree*): cuántos vecinos tiene un nodo. Un celular con siete cuentas tiene grado 7. Es el popular del colegio: barato de calcular y muy fácil de explicar.
- **Intermediación** (*betweenness centrality*): qué fracción de los caminos más cortos entre todos los pares de nodos pasa por este nodo. La propuso el sociólogo Linton Freeman en 1977, y el algoritmo que la calcula rápido, en un tiempo proporcional a nodos por aristas, es de Ulrik Brandes (2001). Es el que lleva los chismes: alta en los **puentes** (*bridges*) entre grupos, aunque tengan pocas conexiones.
- **PageRank**: la importancia que reparte la red. Un nodo es importante si lo tocan nodos importantes. Sergey Brin y Larry Page lo publicaron en 1998 para ordenar páginas web: alguien salta de nodo en nodo por las aristas y, con probabilidad 0,15, se aburre y salta a un nodo cualquiera. El PageRank de un nodo es la fracción del tiempo que pasa en él. Ese 0,85 es el **factor de amortiguación** (*damping factor*), el parámetro `alpha` de networkx.

*Diagrama: **Tres centralidades sobre la misma red.** Tres veces el mismo grafo de once nodos: un grupo apretado a la izquierda, otro a la derecha y un único nodo que los une. En cada copia, el tamaño de los nodos es una medida distinta. Por grado gana el centro del grupo izquierdo, que toca a cinco; por intermediación gana el puente, que tiene solo tres vecinos pero por el que pasan todos los caminos entre los grupos; por PageRank gana otra vez el centro, porque sus vecinos le devuelven importancia.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html#13-diagrama-2))

> **Laboratorio interactivo: Red de mulas: explora un grafo de cuentas, teléfonos y dispositivos, ordena los nodos por centralidad y mira cuántas cuentas quedan aisladas al quitar el primero**
>
> Una red chica y simulada de Banco Ejemplo: 28 cuentas y 12 teléfonos, dispositivos y direcciones. Elige una medida, mira los cinco primeros y pulsa «Quitar el primero de la lista» las veces que quieras: la red pierde ese nodo, las medidas se recalculan y la lectura dice en cuántos pedazos quedó lo que el nodo tocaba. Al final, pulsa «Mostrar cuáles son mulas» y compara.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html#13-lab-1

En la red del laboratorio, el grado y la intermediación ponen primero a D1, el celular del reclutador, con siete cuentas. Quitarlo parte lo que tocaba en tres pedazos y deja 9 cuentas separadas del pedazo más grande: la recolectora sigue unida a siete mulas, dos mulas quedan del lado de las víctimas y del edificio, y una queda sola. PageRank, en cambio, pone primero a A3, un edificio con seis cuentas registradas sin número de apartamento: legítimas todas. Esa es la lección: la centralidad encuentra a los nodos que sostienen la red, y algunos son el celular de un reclutador, pero otros son un edificio, una oficina o un cibercafé. Con los datos completos de la práctica de este capítulo pasa lo mismo, y más fuerte: los cinco nodos de más grado en toda la red y los cinco de más PageRank son direcciones de edificios y teléfonos o computadoras de oficinas, sin una sola mula.

La centralidad sirve para priorizar y para explicar, no para condenar. Y la intermediación exacta, en un grafo de millones de nodos, no se termina de calcular: networkx la aproxima con el parámetro `k`, desde una muestra de nodos de partida.

## Detección de comunidades: Louvain y el grupo que se conecta demasiado entre sí

> **Imagínalo así.** En el comedor de una empresa nadie asigna las mesas, y aun así cada día se forman las mismas: los de sistemas en una, los de ventas en otra. Se reconocen porque los de una mesa hablan mucho entre sí y poco con las demás. Ahora imagina una mesa de siete personas que, además, almuerzan juntas todos los días, llegan en el mismo auto y se van a la misma hora: ya no es un grupo, es una pandilla.

El [capítulo 09](https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html) agrupó clientes por parecido: dos clientes estaban cerca si tenían antigüedades y consumos parecidos. En un grafo, el parecido lo dan las aristas. Una **comunidad** (*community*) es un conjunto de nodos con muchas aristas entre sí y pocas hacia afuera, y la **detección de comunidades** (*community detection*) las encuentra sin que nadie diga cuántas hay.

Para saber si una partición en comunidades es buena hace falta una medida. La más usada es la **modularidad** (*modularity*), de Mark Newman y Michelle Girvan (2004): compara las aristas que caen dentro de cada comunidad con las que caerían si las mismas conexiones se repartieran al azar, respetando el grado de cada nodo. Si $m$ es el número de aristas, $L_c$ las aristas dentro de la comunidad $c$ y $d_c$ la suma de los grados de sus nodos,

$$
Q = \sum_c \left[ \frac{L_c}{m} - \gamma \left( \frac{d_c}{2m} \right)^2 \right]
$$

El primer término es la fracción de aristas que quedan dentro; el segundo, la que quedaría dentro por azar. Una $Q$ cercana a 0 dice que las comunidades no son mejores que el azar; por encima de 0,3 suele haber estructura clara. La **resolución** $\gamma$ (*resolution*) es una perilla: con 1 se obtiene la modularidad original; más alta, comunidades más chicas; más baja, más grandes.

Probar todas las particiones posibles es imposible. El **método de Louvain** (*Louvain method*), publicado en 2008 por Vincent Blondel, Jean-Loup Guillaume, Renaud Lambiotte y Etienne Lefebvre, y llamado así por la Universidad Católica de Lovaina, en Bélgica, sube la modularidad de a poco, en dos fases que se repiten:

1. **Mover nodos.** Cada nodo empieza en su propia comunidad. Se visitan los nodos uno por uno y cada uno se muda a la comunidad vecina donde más sube $Q$, si alguna la sube. Se dan pasadas hasta que nadie se mueve.
2. **Agregar.** Cada comunidad se convierte en un solo nodo, y las aristas entre comunidades, en aristas con peso. Sobre ese grafo más chico se vuelve a la fase 1.

Termina cuando ninguna de las dos fases sube más la modularidad. Es rápido, y por eso es el más usado. Tiene dos detalles prácticos. El resultado depende del orden en que visita los nodos, así que en networkx se fija `seed` en `louvain_communities`, como el `random_state` de scikit-learn. Y a veces deja comunidades mal conectadas por dentro: el **método de Leiden** (*Leiden algorithm*), de Vincent Traag, Ludo Waltman y Nees Jan van Eck (2019), lo corrige.

*Diagrama: **Louvain en dos fases.** Arriba a la izquierda, un grafo de doce nodos donde cada nodo es su propia comunidad. ① En la fase 1, cada nodo se muda a la comunidad vecina donde más sube la modularidad y se forman cuatro colores. ② En la fase 2, cada color pasa a ser un solo nodo, con un número que guarda sus aristas internas y aristas con peso hacia los otros. ③ Se repite la fase 1 sobre ese grafo chico y los cuatro se juntan de a dos. Abajo de cada paso, su modularidad, que pasa de −0,084 a 0,381 y a 0,447, y en la franja inferior, la condición de parada.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html#13-diagrama-3))

Tobías Olivares, científico de datos del área actuarial de **Seguros Ejemplo**, una aseguradora mediana ficticia de la región con una cartera de auto, usa lo mismo con otros nodos. En su grafo, dos personas se unen cuando chocaron entre sí, y cada persona se une al taller que reparó su auto y a la clínica que la atendió si hubo lesiones. Los choques reales son entre desconocidos: dos personas, un choque, y cada una se va a su taller. Un **anillo de fraude** (*fraud ring*) de siniestros fingidos deja otra forma: las mismas pocas personas chocan una y otra vez entre ellas, en el mismo taller y con la misma clínica.

> **Laboratorio interactivo: Comunidades en vivo: corre la detección de comunidades sobre un mes de siniestros conectados y mira aparecer el anillo que se repite**
>
> Un mes simulado de siniestros de auto de Seguros Ejemplo: 63 personas, 5 talleres y 3 clínicas. Corre Louvain paso a paso, con «Una pasada» y «Agregar», o de una vez con «Correr hasta el final». La comunidad rodeada es la que más choca por dentro. Mueve la resolución, cambia el orden de visita y, al final, pulsa «Mostrar el anillo simulado».
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html#13-lab-2

En el mes simulado, la primera pasada mueve 41 de los 71 nodos y deja 32 comunidades, con modularidad 0,359: casi todos quedan con su pareja de choque y su taller, y ya asoma un grupo de 5 personas con 6 choques entre ellas. Al correr hasta el final quedan 5 comunidades y la modularidad sube a 0,589. Una es exactamente el anillo: 7 personas con 10 choques entre ellas, 1,43 por persona, contra 0,5 de una pareja de desconocidos que chocó una vez. Las otras cuatro no son sospechosas: se arman alrededor de los talleres más populares, que atienden a medio barrio. Igual que con la centralidad, una comunidad no es una acusación. Lo que la vuelve sospechosa es lo que tiene adentro: que choque demasiado entre sí, que casi no tenga choques hacia afuera, que todos usen el mismo taller.

## Propagación de etiquetas: del fraude confirmado a sus vecinos sospechosos

> **Imagínalo así.** Una gota de tinta en un vaso de agua tiñe primero lo que la rodea y después, cada vez más pálido, el resto. Si dejas caer dos gotas en un rincón, ese rincón queda oscuro y el otro extremo apenas cambia de color. Y si el vaso tuviera un tabique, la tinta nunca llegaría al otro lado.

Aurora no empieza de cero: cada mes, los analistas del banco confirman algunas cuentas como fraude, después de un reclamo de la víctima o de una investigación. El grafo permite estirar esas pocas etiquetas. La **propagación de etiquetas** (*label propagation*) reparte la sospecha de las cuentas confirmadas entre sus vecinas, y de esas a las suyas, perdiendo fuerza en cada salto. Es **aprendizaje semisupervisado** (*semi-supervised learning*): usa unas pocas etiquetas y la estructura de muchos datos sin etiquetar.

La versión que usa el laboratorio es la **difusión de etiquetas** (*label spreading*) de Dengyong Zhou y sus colegas (2004). Cada cuenta tiene una sospecha $f$; las confirmadas parten con 1 y las demás con 0. En cada salto,

$$
f^{(t+1)} = \alpha \, S \, f^{(t)} + (1 - \alpha) \, y
$$

donde $S$ reparte la sospecha de cada cuenta entre sus vecinas (normalizada por el grado de las dos, para que un nodo con cien vecinos no inunde a todos), $y$ vale 1 en las confirmadas y $\alpha$ dice cuánto se transmite. El término $(1-\alpha)\,y$ reinyecta la sospecha en las confirmadas en cada salto: sin él, todo se diluiría hasta quedar parejo. Con los saltos, $f$ converge a un valor fijo. Otra forma muy usada de lo mismo es el **PageRank personalizado** (*personalized PageRank*): el caminante del PageRank, cuando se aburre, en lugar de saltar a cualquier nodo vuelve siempre a una cuenta confirmada. En networkx es `pagerank` con el argumento `personalization`, y es lo que usa la práctica.

> **Laboratorio interactivo: Propagación de etiquetas paso a paso: marca dos cuentas como fraude y mira cómo la sospecha se extiende y se diluye en cada salto**
>
> Las 28 cuentas del primer laboratorio, unidas directamente cuando comparten algo. Empiezan marcadas dos mulas, M2 y M7. Pulsa «Un salto más» y mira cómo se tiñen sus vecinas; la tabla dice cuánta sospecha llega, en promedio, a uno, dos, tres o más saltos. Marca otras cuentas con un clic, mueve α y el umbral de revisión, y compara cuántas mulas van a revisión y cuántas cuentas legítimas las acompañan.
>
> Las 28 cuentas del primer laboratorio, ahora unidas directamente cuando comparten un teléfono, un dispositivo o una dirección, o cuando una le transfirió a la otra. Toca o haz clic en una cuenta para marcarla (o desmarcarla) como fraude confirmado.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html#13-lab-3

Con M2 y M7 marcadas y $\alpha = 0{,}8$, después de diez saltos las cuentas a un salto tienen en promedio el 73 % de la sospecha más alta; a dos saltos, el 12 %; a tres, el 5 %. Las 9 cuentas de los hogares y la oficina, sin ningún camino hacia una marcada, siguen en cero. Con $\alpha = 0{,}5$ la sospecha viaja menos: 65 %, 5 % y 1 %. Con el umbral en 20 %, a revisión van 9 cuentas, y las 9 son las mulas no marcadas y la recolectora. Si se baja el umbral a 10 %, entra una décima: V1, una víctima, que está a dos saltos porque le transfirió a una mula. Esa es la debilidad de la propagación: no distingue al que está cerca del fraude porque participa del que está cerca porque lo sufrió. La sospecha que propaga es una variable más, no un veredicto.

### Práctica (en la terminal): Centralidad, comunidades y propagación en la red de Banco Ejemplo

Vas a construir una red simulada de Banco Ejemplo con 2.228 cuentas y unas 7.000 entidades, medir su centralidad, buscar comunidades con Louvain y propagar la sospecha desde dos fraudes confirmados. Entra a `datos-churn`, activa el entorno e instala networkx, que pesa unos pocos MB:

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate
pip install networkx

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
pip install networkx
```

1. Guarda este generador como `red_banco.py` dentro de `datos-churn`. Lo usan las dos prácticas del capítulo:

```
"""Red simulada de Banco Ejemplo: cuentas, teléfonos, dispositivos y direcciones (capítulo 13).

Todo es inventado, con semilla fija. Hay hogares que comparten dirección, edificios
con muchas cuentas en la misma dirección, pequeñas empresas cuyos empleados registran
el teléfono de la oficina y redes de mulas que comparten teléfonos, dispositivos y
direcciones falsas, y que pasan el dinero en cadena hasta una cuenta recolectora.

    G, cuentas = red_banco()   # grafo de networkx y tabla de cuentas (pandas)
"""
import networkx as nx
import numpy as np
import pandas as pd

def red_banco(semilla=42, n_hogares=1100, n_anillos=14):
    rng = np.random.default_rng(semilla)
    G = nx.Graph()
    filas = []
    cont = {"C": 0, "T": 0, "D": 0, "A": 0}

    def nuevo(tipo):
        cont[tipo] += 1
        nombre = f"{tipo}{cont[tipo]:04d}"
        G.add_node(nombre, tipo={"C": "cuenta", "T": "telefono", "D": "dispositivo", "A": "direccion"}[tipo])
        return nombre

    def cuenta(anillo, rol, antiguedad, entradas, reenvio):
        c = nuevo("C")
        filas.append({"cuenta": c, "anillo": anillo, "rol": rol, "fraude": int(anillo >= 0),
                      "antiguedad_dias": int(antiguedad), "entradas_30d": int(entradas),
                      "reenvio_24h": round(float(reenvio), 2)})
        return c

    # 1. Hogares legítimos: 1 a 4 cuentas con la misma dirección
    legitimas = []
    edificios = [nuevo("A") for _ in range(5)]          # direcciones sin número de apartamento
    comercios = [nuevo("D") for _ in range(12)]         # computadoras de un negocio o un cibercafé
    for _ in range(n_hogares):
        tam = rng.choice([1, 2, 3, 4], p=[0.55, 0.25, 0.13, 0.07])
        direccion = edificios[rng.integers(5)] if rng.random() < 0.06 else nuevo("A")
        tel_casa = nuevo("T")
        tableta = nuevo("D") if tam > 1 and rng.random() < 0.4 else None
        for _ in range(tam):
            antig = rng.uniform(5, 365) if rng.random() < 0.25 else rng.uniform(365, 4000)
            c = cuenta(-1, "legitima", antig, rng.poisson(3), rng.beta(2, 5))
            legitimas.append(c)
            G.add_edge(c, direccion)
            G.add_edge(c, tel_casa if rng.random() < 0.15 else nuevo("T"))
            G.add_edge(c, nuevo("D"))
            if rng.random() < 0.3:
                G.add_edge(c, nuevo("D"))                 # un segundo equipo: la computadora
            if rng.random() < 0.05:
                G.add_edge(c, comercios[rng.integers(len(comercios))])
            if tableta:
                G.add_edge(c, tableta)
    # pequeñas empresas: empleados que registran el teléfono y la computadora de la oficina
    for _ in range(10):
        tel, pc, oficina = nuevo("T"), nuevo("D"), nuevo("A")
        for _ in range(rng.integers(6, 26)):
            c = cuenta(-1, "legitima", rng.uniform(30, 3000), rng.poisson(3), rng.beta(2, 5))
            legitimas.append(c)
            G.add_edge(c, tel if rng.random() < 0.6 else nuevo("T"))
            G.add_edge(c, pc if rng.random() < 0.6 else nuevo("D"))
            G.add_edge(c, oficina if rng.random() < 0.4 else nuevo("A"))
        for _ in range(8):                                # se pagan entre colegas
            a, b = rng.choice(legitimas[-6:], 2, replace=False)
            G.add_edge(a, b, tipo="transferencia")
    # transferencias entre conocidos legítimos
    for _ in range(400):
        a, b = rng.choice(legitimas, 2, replace=False)
        G.add_edge(a, b, tipo="transferencia")

    # 2. Redes de mulas: comparten pocos teléfonos y dispositivos del reclutador
    for k in range(n_anillos):
        tam = int(rng.integers(6, 28))
        tels = [nuevo("T") for _ in range(rng.integers(1, 4))]
        dispos = [nuevo("D") for _ in range(rng.integers(1, 5))]
        falsas = [nuevo("A") for _ in range(rng.integers(1, 4))]
        recolectora = cuenta(k, "recolectora", rng.uniform(20, 400), rng.poisson(8), rng.beta(4, 3))
        G.add_edge(recolectora, dispos[0])
        cuidado = rng.uniform(0.3, 0.9)                   # unas redes se cuidan más que otras
        mulas = []
        for _ in range(tam - 1):
            # la mitad abre una cuenta nueva; la otra presta la suya, que ya tenía años
            antig = rng.exponential(120) + 5 if rng.random() < 0.5 else rng.uniform(365, 3000)
            m = cuenta(k, "mula", antig, rng.poisson(4), rng.beta(3, 4))
            mulas.append(m)
            if rng.random() < cuidado:                    # entra desde un equipo del reclutador
                G.add_edge(m, dispos[rng.integers(len(dispos))])
            if rng.random() < cuidado:
                G.add_edge(m, tels[rng.integers(len(tels))])
            if rng.random() < 0.6:
                G.add_edge(m, nuevo("T"))                 # su propio teléfono
            G.add_edge(m, falsas[rng.integers(len(falsas))] if rng.random() < 0.6 else nuevo("A"))
            if rng.random() < 0.5:
                G.add_edge(m, nuevo("D"))                 # su propio teléfono inteligente
        # el dinero en cadena: víctimas -> mulas de primera capa -> segunda capa -> recolectora
        capa1 = mulas[: len(mulas) // 2]
        capa2 = mulas[len(mulas) // 2:] or capa1
        for m in capa1:
            if rng.random() < 0.7:                        # una víctima le transfiere
                G.add_edge(legitimas[rng.integers(len(legitimas))], m, tipo="transferencia")
            G.add_edge(m, capa2[rng.integers(len(capa2))], tipo="transferencia")
        for m in capa2:
            G.add_edge(m, recolectora, tipo="transferencia")

    cuentas = pd.DataFrame(filas).set_index("cuenta")
    return G, cuentas
```

2. Guarda este programa como `explorar_red.py`:

```
"""Capítulo 13: centralidad, comunidades y propagación en la red simulada de Banco Ejemplo."""
import networkx as nx
from networkx.algorithms.community import louvain_communities, modularity

from red_banco import red_banco

G, cuentas = red_banco(semilla=42)
tipos = nx.get_node_attributes(G, "tipo")
print(f"Nodos: {G.number_of_nodes()} · aristas: {G.number_of_edges()} · "
      f"cuentas: {len(cuentas)} · en redes de mulas: {cuentas.fraude.sum()}")
print(f"Componentes conectados: {nx.number_connected_components(G)} · "
      f"el más grande tiene {len(max(nx.connected_components(G), key=len))} nodos")

def es_victima(n):
    """Cuenta legítima que le transfirió a una mula."""
    return cuentas.rol[n] == "legitima" and any(
        G.edges[n, v].get("tipo") == "transferencia" and cuentas.fraude.get(v, 0) for v in G[n])

def describir(n):
    if tipos[n] == "cuenta":
        return f"cuenta {cuentas.rol[n]}" + (" (víctima: le transfirió a una mula)" if es_victima(n) else "")
    vec = [v for v in G[n] if tipos[v] == "cuenta"]
    return f"{tipos[n]}, {sum(cuentas.fraude[v] for v in vec)} de sus {len(vec)} cuentas son mulas"

# 1. Centralidad en toda la red: grado y PageRank
pr = nx.pagerank(G, alpha=0.85)
for nombre, medida in [("grado", dict(G.degree())), ("PageRank", pr)]:
    print(f"\nTop 5 por {nombre} en toda la red:")
    for n in sorted(medida, key=medida.get, reverse=True)[:5]:
        print(f"  {n} {medida[n]:8.4f} · {describir(n)}")

# 2. Comunidades con Louvain (con semilla: el resultado depende del orden en que visita los nodos)
comunidades = louvain_communities(G, seed=42)
print(f"\nLouvain: {len(comunidades)} comunidades · modularidad {modularity(G, comunidades):.3f}")
filas = []
for com in comunidades:
    cs = [n for n in com if tipos[n] == "cuenta"]
    if len(cs) >= 6:
        filas.append((cuentas.fraude[cs].mean(), len(cs), len(com), com))
filas.sort(key=lambda f: f[0], reverse=True)
print("Las 16 comunidades con 6 o más cuentas que tienen más mulas:")
for frac, ncs, nn, _ in filas[:16]:
    print(f"  {ncs:3} cuentas, {nn:3} nodos · {frac:4.0%} mulas")
sospechosas = sum(1 for f in filas if f[0] >= 0.4)
print(f"De {len(filas)} comunidades con 6 o más cuentas, {sospechosas} tienen 40 % o más de mulas "
      f"(hay {cuentas.anillo.max() + 1} redes simuladas)")

# 3. Intermediación dentro de la comunidad más sospechosa, y qué pasa al quitar el primero
S = G.subgraph(filas[0][3]).copy()
inter = nx.betweenness_centrality(S)
print(f"\nDentro de la comunidad más sospechosa ({len(S)} nodos), top 5 por intermediación:")
for n in sorted(inter, key=inter.get, reverse=True)[:5]:
    print(f"  {n} {inter[n]:.3f} · {describir(n)}")
primero = max(inter, key=inter.get)
S.remove_node(primero)
partes = sorted(nx.connected_components(S), key=len, reverse=True)
sueltas = sum(1 for p in partes[1:] for n in p if tipos[n] == "cuenta")
print(f"Al quitar {primero}, la comunidad se parte en {len(partes)} pedazos y {sueltas} cuentas "
      f"quedan separadas del grupo principal")

# 4. Propagación: de dos fraudes confirmados a sus vecinos (PageRank personalizado)
anillo0 = cuentas.index[cuentas.anillo == 0]
semillas = list(anillo0[:2])
pp = nx.pagerank(G, alpha=0.85, personalization={n: 1 for n in semillas})
sospecha = cuentas.index.difference(semillas).to_series().map(pp).sort_values(ascending=False)
top20 = sospecha.head(20)
print(f"\nSemillas: {semillas} (una red de {len(anillo0)} cuentas)")
print(f"De las 20 cuentas más sospechosas, {cuentas.fraude[top20.index].sum()} son mulas y "
      f"{(cuentas.anillo[top20.index] == 0).sum()} son de la red de las semillas")
for n in top20.index[:6]:
    print(f"  {n}: sospecha {sospecha[n]:.4f} · {describir(n)}")
```

3. Córrelo. Tarda unos segundos:

```
# Windows
python explorar_red.py

# macOS y Linux
python3 explorar_red.py
```

**Qué observar:** la red tiene 9.232 nodos, 8.611 aristas y 2.228 cuentas, de las que 194 son mulas o recolectoras de 14 redes; está partida en 1.399 componentes, y el más grande tiene 4.309 nodos. Los cinco primeros por grado y por PageRank son direcciones de edificios y teléfonos o computadoras de oficinas, con 0 mulas. Louvain encuentra 1.449 comunidades con modularidad 0,980; de las 65 que tienen 6 o más cuentas, 12 tienen 40 % o más de mulas (la más sospechosa, 79 %), y después de las 14 primeras la proporción cae a 4 %. Dentro de la más sospechosa, el primero por intermediación es C1877, una víctima, el puente entre la red y su hogar; quitarla separa 3 cuentas. Desde dos cuentas confirmadas, el PageRank personalizado pone entre las 20 más sospechosas a 19 mulas de esa misma red y una víctima. Con otra versión de networkx, las comunidades pueden cambiar un poco.

## Características de grafo para un modelo: grado, vecinos marcados, tamaño de la comunidad y su lugar en un ensamble de árboles

> **Imagínalo así.** Un médico no diagnostica solo con tu temperatura: pregunta también si alguien en tu casa está enfermo, dónde trabajas y con quién viajaste. Esas preguntas no son sobre ti, sino sobre tu entorno, y a veces dicen más que el termómetro.

El modelo que decide cada día necesita una tabla: una fila por cuenta y una columna por variable. Las **características de grafo** (*graph features*) son columnas que resumen el entorno de cada cuenta en la red. Aurora usa nueve, en tres familias:

| Familia | Variables | Qué pregunta |
|---|---|---|
| Vecindario inmediato | `grado`, `max_cuentas_telefono`, `max_cuentas_dispositivo`, `max_cuentas_direccion` | ¿Con cuántas cosas se conecta y cuántas otras cuentas cuelgan de su teléfono, su dispositivo o su dirección? |
| A dos saltos | `vecinos_2_saltos`, `vecinos_marcados` | ¿Cuántas cuentas comparten algo con ella, y cuántas de esas ya se confirmaron como fraude? |
| Toda la red | `pagerank`, `tam_comunidad` | ¿Qué tan central es y de qué tamaño es la comunidad donde la pone Louvain? |

Junto a ellas van las variables de siempre de la cuenta: su antigüedad, cuántas transferencias recibió en 30 días y qué fracción reenvió en menos de 24 horas. Con todo eso, el modelo es el de siempre: un **boosting** como el del capítulo 07, `HistGradientBoostingClassifier`, que no necesita escalar las variables, toma escalones como «más de 5 cuentas en el mismo celular» y combina variables que por separado dicen poco.

`vecinos_marcados` es distinta de las otras: usa **etiquetas**: cuenta cuántas vecinas a dos saltos ya están confirmadas como fraude. Es la más poderosa y la más peligrosa, porque mezcla la respuesta con la pregunta. Si al calcularla para una cuenta de prueba se cuentan las etiquetas de otras cuentas de prueba, se filtra la respuesta, la fuga de datos del capítulo 04 con otro disfraz. La regla es la de los pipelines del [capítulo 10](https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html): todo lo que aprende de las etiquetas se calcula solo con las de entrenamiento, dentro de cada pliegue. La práctica lo hace así, y aun así, como se verá en la última sección, no alcanza.

> **En la práctica.** **De la pared de hilos a la cola de los analistas.** En un equipo antifraude, el grafo vive en una base de datos de grafos que se actualiza con cada cuenta, teléfono y transferencia. Cada noche se recalculan las variables de grafo y se guardan donde el modelo las busca (un almacén de características, en [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html)). Las cuentas de más riesgo llegan a la cola de los analistas con su vecindario dibujado: el celular compartido, las otras doce cuentas y las tres ya confirmadas. La regla, la decisión de bloquear y el trabajo del analista son del motor antifraude, el tema de [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html).

## Redes de mulas y anillos de fraude: el dinero en cadena y los siniestros que chocan siempre entre sí

> **Imagínalo así.** Para que nadie siga una pelota de un lado al otro de la cancha, se la pasan entre muchos jugadores, rápido y en zigzag. Al final, el que patea al arco no es el que la recibió primero, y desde la tribuna cuesta reconstruir el camino.

Una **red de mulas** mueve dinero robado en cadena. La víctima, engañada con una llamada falsa o una inversión milagrosa, transfiere a una mula de primera capa. Esa mula se queda con su comisión y reenvía el resto, en horas, a otra mula, y así una o dos capas más hasta una **cuenta recolectora** (*collector account*), desde donde se retira el dinero o se cambia a otra moneda. Cada salto borra el rastro y reparte el riesgo. En el grafo deja tres huellas: transferencias que entran y salen el mismo día, cuentas que cuelgan de los mismos pocos teléfonos y dispositivos del reclutador, y direcciones repetidas que no existen. Lo que hace el banco para detener el lavado, y lo que exige la regulación, es el tema de [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html).

Un **anillo de siniestros** fabrica choques. Las mismas personas se turnan para ser asegurado y tercero, o chocan a propósito a desconocidos, y cada siniestro pasa por el mismo taller, que infla la reparación, y por la misma clínica, que certifica lesiones. Mirado de a uno, cada siniestro parece normal; en el grafo, no. Cómo se tramita un siniestro y dónde se lo investiga está en [Siniestros](https://aaramirez.github.io/siniestros/temario.html).

*Diagrama: **Dos fraudes, la misma forma.** Arriba, el dinero en cadena de una red de mulas, de izquierda a derecha: dos víctimas transfieren a tres mulas de primera capa, que reenvían a dos de segunda capa, que pasan todo a la recolectora; debajo, el celular del reclutador y una dirección falsa unen a casi todas las mulas. Abajo, un anillo de siniestros: siete personas unidas por choques repetidos (líneas gruesas), todas colgando del mismo taller y de la misma clínica, junto a dos choques reales entre desconocidos que van a talleres distintos.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html#13-diagrama-4))

Las dos formas traen un problema al validar: los miembros de un grupo se parecen mucho entre sí. Comparten teléfono, taller, dirección, comunidad y vecinos marcados. Un modelo que vio a seis mulas de una red reconoce a la séptima sin haber aprendido nada sobre las mulas en general.

## Validar sin fugas cuando los datos están conectados: partir por comunidad y por tiempo

> **Imagínalo así.** Si un profesor toma un examen de diez preguntas y antes reparte ocho resueltas, los alumnos que memorizaron sacan buena nota sin entender nada. Para saber si aprendieron, el examen tiene que traer problemas que nadie vio, no los mismos con otros números.

El capítulo 04 lo mostró con el historial de clientes: si el mismo cliente aparece en varias filas, partir al azar pone al cliente de los dos lados, y el modelo lo reconoce en vez de predecir. En un grafo pasa lo mismo, pero el «cliente repetido» es la red entera. Si se parte al azar, casi todas las mulas de prueba tienen compañeras de su misma red en el entrenamiento: el modelo conoce su celular, su dirección falsa, el tamaño exacto de su comunidad y, sobre todo, sus vecinas ya marcadas. Eso no es lo que va a pasar en producción, donde lo que importa es detectar una red **nueva**, de la que todavía no se confirmó a nadie.

La partición que imita eso es la **partición por comunidad** (*community-based split*): se detectan las comunidades con todo el grafo (sin etiquetas, así que no hay fuga) y se pasan como grupos a `GroupKFold`, para que cada comunidad quede entera de un solo lado. En la prueba solo hay redes que el modelo nunca vio.

*Diagrama: **Al azar o por comunidad.** A la izquierda, la misma red partida al azar: las cuentas de prueba (en ámbar) quedan rodeadas de compañeras de entrenamiento (en azul), y cada mula de prueba tiene en promedio 6,9 vecinas ya marcadas. A la derecha, partida por comunidad: cada red queda entera de un lado, y las mulas de prueba no tienen ninguna vecina marcada. Abajo, el AUC de los mismos modelos con cada partición, con las cifras de la práctica de esta sección.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html#13-diagrama-5))

### Práctica (en la terminal): Variables de grafo en un boosting, validado al azar y por comunidad

Vas a entrenar el mismo boosting con y sin variables de grafo, y a validarlo de dos maneras: con pliegues al azar y con pliegues por comunidad de Louvain. La variable `vecinos_marcados` se calcula dentro de cada pliegue, solo con las etiquetas de entrenamiento. Necesitas `red_banco.py` de la práctica anterior en la misma carpeta y el entorno activo. Tarda menos de un minuto.

1. Guarda este programa como `modelo_grafo.py`:

```
"""Capítulo 13: variables de grafo en un boosting, validado al azar y por comunidad."""
import networkx as nx
import numpy as np
import pandas as pd
from networkx.algorithms.community import louvain_communities
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.metrics import average_precision_score, roc_auc_score
from sklearn.model_selection import GroupKFold, StratifiedKFold

from red_banco import red_banco

G, cuentas = red_banco(semilla=42)
tipos = nx.get_node_attributes(G, "tipo")
y = cuentas.fraude

# 1. Variables de grafo que no usan etiquetas: se calculan una vez para todas las cuentas
def cuentas_en(n):
    return sum(1 for v in G[n] if tipos[v] == "cuenta")

def vecinos_cuenta(c):
    """Cuentas a dos saltos: comparten teléfono, dispositivo o dirección, o se transfirieron."""
    vec = set()
    for v in G[c]:
        if tipos[v] == "cuenta":
            vec.add(v)
        else:
            vec.update(w for w in G[v] if tipos[w] == "cuenta")
    vec.discard(c)
    return vec

comunidad = {}
for i, com in enumerate(louvain_communities(G, seed=42)):
    for n in com:
        comunidad[n] = i
grupos = np.array([comunidad[c] for c in cuentas.index])
tam_com = pd.Series(grupos).map(pd.Series(grupos).value_counts())      # cuentas en su comunidad
pr = nx.pagerank(G)
vecinos = {c: vecinos_cuenta(c) for c in cuentas.index}

X = cuentas[["antiguedad_dias", "entradas_30d", "reenvio_24h"]].copy()
X["grado"] = [G.degree(c) for c in cuentas.index]
for tipo in ["telefono", "dispositivo", "direccion"]:
    X[f"max_cuentas_{tipo}"] = [max([cuentas_en(v) for v in G[c] if tipos[v] == tipo], default=0)
                                for c in cuentas.index]
X["vecinos_2_saltos"] = [len(vecinos[c]) for c in cuentas.index]
X["pagerank"] = [pr[c] * 1e4 for c in cuentas.index]
X["tam_comunidad"] = tam_com.values
TABULARES = ["antiguedad_dias", "entradas_30d", "reenvio_24h"]

# 2. La variable que usa etiquetas: vecinos ya marcados como fraude, SOLO con las etiquetas de entrenamiento
def vecinos_marcados(marcadas):
    return np.array([len(vecinos[c] & marcadas) for c in cuentas.index])

def validar(columnas, particion, con_marcados, nombre):
    probs = np.zeros(len(y))
    for ent, pru in particion:
        marcadas = set(cuentas.index[ent][y.iloc[ent] == 1])        # lo que el banco ya confirmó
        Xf = X[columnas].copy()
        if con_marcados:
            Xf["vecinos_marcados"] = vecinos_marcados(marcadas)
        modelo = HistGradientBoostingClassifier(max_iter=200, learning_rate=0.05, random_state=42)
        modelo.fit(Xf.iloc[ent], y.iloc[ent])
        probs[pru] = modelo.predict_proba(Xf.iloc[pru])[:, 1]
    print(f"{nombre:<52} AUC {roc_auc_score(y, probs):.3f} · precisión promedio "
          f"{average_precision_score(y, probs):.3f}")
    return probs

print(f"Cuentas: {len(y)} · mulas: {y.sum()} ({y.mean():.1%}) · comunidades: {len(set(grupos))}\n")
azar = list(StratifiedKFold(5, shuffle=True, random_state=42).split(X, y))
porcom = list(GroupKFold(5).split(X, y, groups=grupos))
validar(TABULARES, azar, False, "Solo variables de la cuenta, partición al azar")
validar(TABULARES, porcom, False, "Solo variables de la cuenta, partición por comunidad")
todas = list(X.columns)
validar(todas, azar, True, "Con variables de grafo, partición al azar")
validar(todas, porcom, True, "Con variables de grafo, partición por comunidad")
validar(todas, azar, False, "Con grafo sin vecinos marcados, partición al azar")
validar(todas, porcom, False, "Con grafo sin vecinos marcados, por comunidad")

# 3. ¿De dónde sale la diferencia? Vecinos marcados de las mulas de prueba en cada partición
for nombre, particion in [("al azar", azar), ("por comunidad", porcom)]:
    medias = []
    for ent, pru in particion:
        marcadas = set(cuentas.index[ent][y.iloc[ent] == 1])
        vm = vecinos_marcados(marcadas)[pru]
        medias.append(vm[y.iloc[pru].to_numpy() == 1].mean())
    print(f"Mulas de prueba, partición {nombre}: {np.mean(medias):.1f} vecinos ya marcados en promedio")
```

2. Córrelo:

```
# Windows
python modelo_grafo.py

# macOS y Linux
python3 modelo_grafo.py
```

**Qué observar:** hay 2.228 cuentas, 194 mulas (8,7 %) y 626 comunidades con cuentas. Solo con las variables de la cuenta, el boosting da AUC 0,771 al azar y 0,760 por comunidad: poca diferencia, porque esas variables no reconocen a nadie. Con las variables de grafo, al azar da 0,998, casi perfecto; por comunidad cae a 0,729, **peor que sin grafo**. Sin `vecinos_marcados`, las variables de grafo dan 0,995 al azar y 0,952 por comunidad, con precisión promedio 0,961 y 0,710. La última línea explica el derrumbe: al azar, cada mula de prueba tiene 6,9 vecinas ya marcadas en promedio; por comunidad, 0. Las cifras pueden variar en el tercer decimal con otra versión de scikit-learn o de networkx.

El resultado tiene tres lecturas:

1. **Al azar, todo parece perfecto.** El 0,998 mide cuán bien reconoce el modelo a las compañeras de redes que ya conoce, no cuán bien encuentra redes nuevas.
2. **La variable más poderosa puede ser la más traicionera.** En el entrenamiento, toda mula tiene vecinas marcadas, así que el boosting aprende que «sin vecinas marcadas, no es mula». En una red nueva nadie está marcado todavía, y el modelo deja pasar justo lo que importa. Peor: algunas cuentas legítimas, como las víctimas que le transfirieron a una mula ya confirmada, sí tienen vecinas marcadas, y el modelo las pone por encima de las mulas. La salida no es tirar la variable, sino entrenarla como se va a usar: calcularla, para cada cuenta de entrenamiento, ocultando las etiquetas de su propia comunidad.
3. **La estructura sí generaliza.** Sin `vecinos_marcados`, las variables de grafo dan 0,952 por comunidad, contra 0,760 sin grafo: compartir celular con muchas cuentas o tener muchos vecinos a dos saltos son rasgos de cualquier red de mulas. La caída de la precisión promedio, de 0,961 a 0,710, es la parte de la cifra al azar que era reconocimiento.

Falta una segunda partición: **en el tiempo**, como en el capítulo 04. Las redes nacen y se apagan, y las etiquetas llegan tarde, cuando la víctima reclama. La validación honesta reconstruye el grafo como estaba en una fecha de corte, calcula las variables con las aristas y las etiquetas que existían ese día, entrena con lo anterior al corte y prueba con las cuentas que aparecieron después. Un modelo que vio el grafo de diciembre para predecir noviembre conoce aristas del futuro, la fuga de la etiqueta de siempre. Lo mejor es combinar las dos: entrenar con el pasado y medir aparte cuánto acierta en redes nuevas y en cuentas nuevas de redes ya conocidas.

## Lo que sigue: las redes neuronales de grafos (GNN), que aprenden directamente sobre la red, quedan fuera de este curso

Este capítulo diseñó las características de grafo a mano. Las **redes neuronales de grafos** (*graph neural networks*, GNN) aprenden esas características solas. Cada nodo arma una representación numérica juntando las de sus vecinos, capa tras capa, de modo que con dos capas «ve» a dos saltos, y la red aprende con descenso de gradiente qué juntar y cómo. Las más conocidas son las redes convolucionales de grafos (*graph convolutional networks*, GCN) de Thomas Kipf y Max Welling (2017), GraphSAGE de William Hamilton, Rex Ying y Jure Leskovec (2017), que sirve para nodos que el modelo no vio al entrenar, y las redes de atención en grafos (*graph attention networks*, GAT) de Petar Veličković y sus colegas (2018). En Python se usan con PyTorch Geometric o DGL.

Tienen las mismas trampas de este capítulo: una GNN también se infla si se valida al azar. Las redes neuronales están en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html). El oficio de este capítulo no cambia con ellas: medir el entorno, validar como se va a usar y sospechar de una cifra perfecta.

## La idea clave

Cuando los datos son relaciones, cada fila deja de estar sola. Un grafo muestra lo que ninguna fila dice: el celular del que cuelgan doce cuentas, la comunidad que choca demasiado entre sí, la cuenta a un salto de un fraude confirmado. La centralidad (grado, intermediación, PageRank) ordena qué mirar primero, pero también premia a edificios y oficinas legítimos. Louvain encuentra comunidades subiendo la modularidad, con resultados que dependen de la semilla y de la resolución. La propagación estira unas pocas etiquetas confirmadas hacia sus vecinas, perdiendo fuerza en cada salto y alcanzando también a las víctimas. Todo eso se convierte en columnas para un boosting. Y como los miembros de una red se parecen entre sí, se valida partiendo por comunidad y en el tiempo: al azar, el modelo reconoce redes que ya vio y la cifra sale casi perfecta, y la variable más poderosa, los vecinos marcados, puede hundir al modelo justo frente a una red nueva.

## Pruébate

### Pruébate

- **¿Por qué un teléfono compartido por siete cuentas no prueba que esas cuentas sean mulas?**
  Respuesta: Porque los edificios, las oficinas, los hogares grandes y los cibercafés también comparten teléfonos, dispositivos o direcciones. En la práctica, los cinco nodos de más grado de toda la red eran legítimos. La centralidad ordena qué mirar, pero el contexto (antigüedad, reenvíos, comunidad) decide.
- **Un nodo tiene solo dos vecinos y, sin embargo, la intermediación más alta de la red. ¿Cómo puede ser?**
  Respuesta: Porque es un puente: une dos grupos que no tienen otra conexión, así que todos los caminos más cortos entre esos grupos pasan por él. La intermediación no cuenta vecinos, sino caminos.
- **¿Qué mide la modularidad y por qué su segundo término resta algo?**
  Respuesta: Mide cuántas aristas quedan dentro de las comunidades en comparación con las que quedarían por azar con los mismos grados. El segundo término es esa fracción esperada por azar: sin restarla, poner todo en una sola comunidad sería siempre lo mejor.
- **¿Por qué la difusión de etiquetas suma $(1-\alpha)\,y$ en cada salto?**
  Respuesta: Para reinyectar la sospecha en las cuentas confirmadas. Sin ese término, la sospecha se repartiría y diluiría hasta quedar pareja en todo el componente, y se perdería la información de dónde estaba el fraude.
- **Con partición al azar, el boosting con variables de grafo da 0,998 de AUC; por comunidad, 0,729. ¿Cuál le llevarías al comité y por qué?**
  Respuesta: La partición por comunidad, porque imita el uso real: detectar redes nuevas, de las que no se confirmó a nadie. El 0,998 mide cuán bien reconoce a las compañeras de redes ya vistas, gracias a sus vecinas marcadas.
- **¿Por qué el modelo con `vecinos_marcados` queda por debajo del modelo sin grafo al partir por comunidad?**
  Respuesta: Porque aprendió que una mula siempre tiene vecinas marcadas, y en una red nueva ninguna las tiene. Además, algunas víctimas sí tienen una vecina marcada (le transfirieron a una mula ya confirmada), y el modelo las sube en la lista.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la centralidad de vector propio (*eigenvector centrality*) y en qué se parece y se diferencia de PageRank?
   Pista: busca `eigenvector_centrality` en la documentación de networkx.
2. ¿Qué es el límite de resolución de la modularidad y por qué impide encontrar comunidades muy chicas en redes muy grandes?
   Pista: busca el artículo de Fortunato y Barthélemy de 2007.
3. ¿Qué es un grafo heterogéneo o de conocimiento, y cómo se guarda en una base de datos de grafos con un lenguaje de consultas como Cypher o GQL?
   Pista: busca «ISO GQL» y «Cypher query language».
4. ¿Qué son los *node embeddings* como node2vec y cómo convierten cada nodo en un vector sin una red neuronal de grafos?
   Pista: busca el artículo de Grover y Leskovec de 2016.
5. ¿Cómo se calculan variables de grafo «en el tiempo», con ventanas que solo miran las aristas de los últimos 30 o 90 días?
   Pista: busca «temporal graph features» o «time-windowed graph features fraud».

## Para saber más

### Para saber más

- [NetworkX: louvain_communities](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.community.louvain.louvain_communities.html) · la función de la práctica, con sus parámetros resolution y seed, en inglés
- [Fast unfolding of communities in large networks](https://arxiv.org/abs/0803.0476) · el artículo de Blondel, Guillaume, Lambiotte y Lefebvre (2008) que presentó el método de Louvain, en inglés
- [From Louvain to Leiden: guaranteeing well-connected communities](https://arxiv.org/abs/1810.08473) · el artículo de Traag, Waltman y van Eck (2019), en inglés
- [scikit-learn: GroupKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupKFold.html) · la validación por grupos que usa la práctica, en inglés
- [Semi-Supervised Classification with Graph Convolutional Networks](https://arxiv.org/abs/1609.02907) · el artículo de Kipf y Welling (2017) que popularizó las GNN, en inglés
