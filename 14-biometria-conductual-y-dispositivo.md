---
titulo: "Biometría conductual y huella del dispositivo"
curso: "Aprendizaje automático"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Biometría conductual y huella del dispositivo

*La clave correcta ya no prueba quién la escribe. Este capítulo mide cómo escribe una persona y desde qué equipo entra, y la compara con su propia historia: tiempos entre teclas, la huella del dispositivo, detectores de una sola clase, tasas de falsa aceptación y de falso rechazo, perfiles armados con pocas sesiones y una puntuación de riesgo que decide si se deja pasar, se pregunta o se bloquea. Con tu propio tecleo, medido en la página sin salir de ella.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html.

El capítulo 13 buscó el fraude en las relaciones entre cuentas. Este mira dentro de una sola sesión, y reúne tres ideas del curso: la detección de anomalías del [capítulo 09](https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html), el umbral que se elige por el costo de los errores del [capítulo 05](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html) y la partición por grupo del [capítulo 04](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html), que aquí será por persona.

Aurora Salcedo, científica de datos del equipo antifraude de Banco Ejemplo, recibe una pregunta que parece simple. Un domingo a las 23:05, quien encontró la cartera robada de Patricia Rojas llamó al banco haciéndose pasar por ella para cambiar el celular registrado, y lo frenó una aprobación en la app: la app estaba en el teléfono de Patricia, no en el suyo. La pregunta del comité es la inversa: ¿y si algún día el intruso tiene la clave y entra a la app desde otro equipo? La clave sería correcta. ¿Qué más puede decir el banco sobre quién está del otro lado?

## La analogía de la firma: no importa qué escribes, sino cómo lo escribes

> **Imagínalo así.** Dos personas pueden escribir el mismo nombre, con la misma letra y en el mismo papel, y un perito distingue cuál es la firma verdadera. No mira qué dice, sino cómo se trazó: la presión, la velocidad, dónde el trazo duda. Un falsificador copia la forma; el ritmo le cuesta mucho más.

La **biometría conductual** (*behavioral biometrics*) mide cómo hace algo una persona, no qué sabe ni qué tiene: el ritmo con que escribe, cómo toca la pantalla, cómo sostiene el teléfono. Se distingue de la biometría física, la huella dactilar o el rostro, en dos cosas. No pide un gesto especial, porque se mide mientras la persona usa la app como siempre. Y no da un «sí» o un «no» seguro, sino un grado de parecido que cambia con el cansancio, el apuro o un teclado distinto.

La segunda fuente de este capítulo no es la persona sino su equipo. La **huella del dispositivo** (*device fingerprint*) es el conjunto de rasgos que el teléfono o el navegador dejan ver al conectarse: modelo, sistema, idioma, zona horaria, red. Ninguno identifica solo; juntos casi siempre distinguen a un equipo de otros.

Las dos se usan igual: no se comparan con una lista de culpables, sino con la historia de la misma persona. Ese es el giro del capítulo. En los capítulos anteriores, un modelo aprendía de miles de clientes qué separa a los que cancelan de los que no. Aquí no hay ejemplos de «Patricia falsa»: solo hay a Patricia, y la pregunta es si esta sesión se parece a ella.

## Señales de tecleo, ratón y toque: tiempos entre teclas, presión, trayectorias y ritmo

> **Imagínalo así.** Los radiotelegrafistas reconocían a un colega por cómo marcaba el código Morse, aunque los puntos y las rayas fueran los mismos: cada mano tenía su cadencia. Una frase escrita en un teclado tiene la misma cadencia, y se puede medir al milisegundo.

Al escribir, cada tecla produce dos eventos: cuando se aprieta y cuando se suelta. En un navegador son los eventos `keydown` y `keyup`, y su momento exacto se lee con `performance.now()`, un reloj de alta resolución que cuenta milisegundos desde que se abrió la página. Con esos dos momentos por tecla salen las medidas de la **dinámica de tecleo** (*keystroke dynamics*):

- **Tiempo de sostener** (*hold time* o *dwell time*): cuánto pasa entre apretar y soltar una tecla.
- **Tiempo de vuelo** (*flight time*): cuánto pasa entre soltar una tecla y apretar la siguiente. Puede ser negativo: quien escribe rápido aprieta la siguiente antes de soltar la anterior.
- **De apretar a apretar** (*down-down*): la suma de los dos.

Con la frase «banco ejemplo», de 13 teclas contando el espacio, cada intento da 25 números: 13 de sostener y 12 de vuelo. Ese vector de 25 números es una fila de datos como las de los clientes de Retención, y todo lo que el curso enseñó sobre variables vale aquí.

*Diagrama: **Los tiempos de una pulsación.** Cada tecla de «ban…» es una barra que empieza al apretarla y termina al soltarla, con el tiempo de izquierda a derecha. El largo de la barra es el tiempo de sostener; la flecha magenta, el vuelo de la b a la a; la flecha azul, un vuelo negativo, porque la n se apretó antes de soltar la a. A la derecha, las otras señales del mismo tipo: el toque, el ratón, los sensores y el ritmo de la sesión.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html#14-diagrama-1))

En un teléfono no hay teclado físico, y las señales cambian. El **toque** da la presión y el área del dedo en las pantallas que la informan, dónde cae cada toque dentro de cada tecla virtual y cómo se desliza el dedo. Los **sensores de movimiento**, el acelerómetro y el giroscopio, dicen con qué inclinación y con cuánto temblor se sostiene el teléfono mientras se escribe. En una computadora, el **ratón** deja una trayectoria: las personas mueven el cursor en curvas, aceleran y frenan antes del clic; un programa suele ir en línea recta o saltar. Y la sesión entera tiene su ritmo: en qué orden se recorren las pantallas, cuánto se demora en cada una, si los datos se escriben o se pegan.

Esas señales no se miden con una sola sesión. Un tiempo de sostener de 120 ms no dice nada en abstracto; dice algo cuando la misma persona suele sostener 95 ms con una variación de 10. La unidad del análisis es la persona contra sí misma.

> **Laboratorio interactivo: ¿Es la misma persona?: escribe una frase varias veces, arma tu perfil de tecleo y mira cómo se separa del de otra persona o de un robot**
>
> El laboratorio captura de verdad tu tecleo con `keydown`, `keyup` y `performance.now()`, y no envía nada fuera de la página. Escribe «banco ejemplo» seis veces para armar tu perfil y después varias veces más para medirte contra él. Luego prueba a otra persona simulada, a un robot que escribe con tiempos constantes y a un robot que copia tu promedio. Mueve el umbral y mira cómo cambian las dos tasas de error. Si estás en un celular, los teclados virtuales no informan las teclas: usa los botones con las muestras simuladas de Patricia.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html#14-lab-1

Lo que el laboratorio enseña en un minuto vale para cualquier sistema. Tu perfil tiene una forma propia, con teclas que sostienes más y pasos entre teclas que te cuestan más. Otra persona escribe la misma frase con otra forma, aunque tenga una velocidad parecida, y su distancia a tu perfil sale alta. El robot de tiempos constantes queda lejísimos: ninguna persona sostiene todas las teclas 50 ms. Y el robot que copia tu promedio pasa cualquier umbral, porque su distancia es casi cero; lo delata justo eso, que ninguna persona escribe tan igual a su propio promedio. Por eso los sistemas reales ponen también un piso: lo demasiado perfecto es sospechoso.

## La huella del dispositivo y de la sesión: navegador, sistema, red, emuladores y su estabilidad en el tiempo

> **Imagínalo así.** Un portero de edificio no pide documentos a cada vecino: los reconoce por el auto, el perro, la hora a la que vuelven. Si un día el vecino llega en un auto prestado, el portero lo nota, pero no llama a la policía: le pregunta. Si llega alguien con las llaves del vecino, a las tres de la mañana y en una moto que nunca vio, la conversación es otra.

Cuando la app de Banco Ejemplo se conecta, puede leer del teléfono decenas de rasgos: el modelo, la versión del sistema y de la app, el idioma, la zona horaria, el tamaño de la pantalla, si hay un acceso remoto abierto. En la web, el navegador informa su **agente de usuario** (*user agent*), el texto que dice qué navegador y sistema es, y deja medir otras cosas, como las fuentes instaladas o la forma exacta en que dibuja un gráfico (las técnicas llamadas *canvas* y WebGL fingerprinting). Del lado del banco se ve la **dirección IP** (*Internet Protocol address*) desde la que llega la conexión y a qué red pertenece: un hogar, un operador móvil, una oficina, un centro de datos.

La huella sirve por dos propiedades que no siempre van juntas:

- **Cuánto distingue.** El idioma español lo comparten millones de equipos; el identificador de instalación de la app, uno solo.
- **Cuánto dura.** La zona horaria casi nunca cambia; la versión del navegador cambia cada pocas semanas y la IP puede cambiar cada vez que el teléfono pasa del Wi-Fi a los datos.

*Diagrama: **La huella del dispositivo: lo que distingue y lo que dura.** Las señales se ubican según cuánto distinguen a un equipo de otros (eje horizontal) y cuánto duran sin cambiar (eje vertical). Arriba a la derecha, resaltado, lo valioso: el identificador de instalación, la llave registrada al enrolar el teléfono, el modelo exacto. Abajo a la derecha, lo que distingue pero cambia y se compara con tolerancia. A la derecha, en azul, las señales que alertan siempre, sin mirar la historia: emulador, root o jailbreak, acceso remoto, automatización y redes de centro de datos.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html#14-diagrama-2))

El trabajo de Peter Eckersley en la Electronic Frontier Foundation, de 2010, midió cuánto distingue una huella armada solo con lo que un navegador informaba al pedírselo. En 470.161 navegadores, el 83,6 % tenía una huella que ninguno de los otros compartía, y la huella llevaba al menos 18,1 bits de información: elegido un navegador al azar, cabía esperar que solo uno de cada 286.777 compartiera su huella. También midió la otra propiedad: las huellas cambiaban rápido, pero una regla simple adivinaba el 99,1 % de las veces cuándo una huella nueva era la versión actualizada de una ya vista. Las dos cifras resumen el oficio: casi única, pero no fija.

Las apps tienen una ventaja sobre la web. Al enrolar el teléfono, la app puede guardar una llave criptográfica en el chip seguro del equipo y firmar con ella cada sesión; esa firma no se copia a otro teléfono. Y los sistemas operativos ofrecen servicios que certifican que la app corre sin modificar en un equipo real: **Play Integrity API** en Android y **App Attest** de Apple, que forma parte de DeviceCheck, en iOS. El dispositivo de confianza y su enrolamiento son tema de [Banca digital y omnicanal](https://aaramirez.github.io/banca-digital/temario.html); aquí interesa qué hace el modelo con esas señales.

Algunas señales no se comparan con la historia de nadie. Un **emulador** (*emulator*), un teléfono simulado en una computadora, es raro para cualquier clienta y muy común en las granjas de fraude, que corren cientos a la vez. Lo mismo un teléfono con **root** o **jailbreak** (con las protecciones del sistema desactivadas), una aplicación de acceso remoto abierta durante la sesión o una IP de centro de datos. Esas van como reglas fijas o como variables con mucho peso.

### Práctica (en el navegador): Mira la huella que deja tu navegador

Vas a ver con tus propios ojos parte de lo que cualquier sitio puede leer de tu navegador, y cuánto distingue esa combinación. Solo se lee: no se cambia ninguna configuración.

1. Abre cualquier página, por ejemplo este capítulo, y abre las herramientas de desarrollador con F12 (en macOS, Cmd + Opción + I). Ve a la pestaña **Consola** (*Console*). Si Chrome te pide escribir `allow pasting` antes de pegar, escríbelo.
2. Pega esta línea y pulsa Enter:

```
({agente: navigator.userAgent, idioma: navigator.language, zona: Intl.DateTimeFormat().resolvedOptions().timeZone, pantalla: screen.width + "x" + screen.height, nucleos: navigator.hardwareConcurrency, tactil: navigator.maxTouchPoints})
```

3. Abre [Cover Your Tracks](https://coveryourtracks.eff.org/), el sitio de la Electronic Frontier Foundation, y pulsa el botón de prueba. Al final, abre el informe detallado de tu huella.
4. Repite el paso 2 en otro navegador o en una ventana privada y compara.

**Qué observar:** en la consola, seis rasgos que tu navegador entrega sin pedir permiso. En el informe de Cover Your Tracks, cuántos bits de información aporta cada rasgo y si tu huella es única entre los visitantes recientes del sitio: los más raros, como la zona horaria poco común o las fuentes instaladas, aportan más bits. En la ventana privada, la mayoría de los rasgos no cambia: la huella no depende de las cookies. Los resultados varían según tu navegador y su versión.

## Un usuario contra su propio perfil: detección de anomalías con una sola clase y distancias al comportamiento habitual

> **Imagínalo así.** Tu médico no compara tu presión con la de un atleta, sino con la tuya de los últimos años. Una presión de 130 puede ser normal en otra persona y una alarma en ti, si siempre tuviste 110.

El capítulo 09 detectó clientes raros respecto de todos los demás. Aquí cada persona tiene su propio detector, entrenado solo con sus sesiones. Es la **clasificación de una clase** (*one-class classification*): el modelo aprende cómo es lo normal para Patricia y mide cuánto se aleja cada sesión nueva, sin haber visto nunca a un impostor. Cuatro detectores sirven para esto:

- **z por característica.** Para cada una de las 25 medidas, cuántas desviaciones estándar se aleja el intento del promedio de la persona, en valor absoluto, y el promedio de esas 25 cantidades. Es lo que mide el laboratorio. Una sola medida rara pesa poco, porque se promedia con las otras 24.
- **Distancia de Mahalanobis** (*Mahalanobis distance*), propuesta por Prasanta Chandra Mahalanobis en 1936: también mide en desviaciones, pero tiene en cuenta que las medidas se mueven juntas. Si Patricia escribe más lento, suben a la vez el sostener y el vuelo; la distancia de Mahalanobis no castiga eso y sí castiga una combinación que ella nunca hace. Necesita estimar la **matriz de covarianza** (*covariance matrix*), cómo varía cada par de medidas, y con 25 medidas son 325 números.
- **SVM de una clase** (`OneClassSVM`), la máquina de soporte vectorial del [capítulo 08](https://aaramirez.github.io/aprendizaje-estadistico/08-svm-y-kernels.html) adaptada para envolver los datos normales con una frontera.
- **Isolation Forest**, del capítulo 09: cuántas preguntas al azar hacen falta para aislar el intento.

*Diagrama: **Un usuario contra su propio perfil, en dos medidas.** Los 20 intentos de Patricia (verdes) forman una nube inclinada: cuando escribe más lento, sube el sostener y sube el vuelo. El rombo punteado es la frontera de z por característica y la elipse magenta, la de Mahalanobis; las dos envuelven a todos los intentos de Patricia. Los diez intentos de otra persona (naranjas), que sostiene más y vuela menos, entran cinco al rombo y ninguno a la elipse. El robot constante queda lejos; el que copia el promedio, en el centro.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html#14-diagrama-3))

Para elegir un umbral hacen falta dos tasas de error, que son las del capítulo 05 con otro nombre:

- **Tasa de falsa aceptación** (FAR, *false acceptance rate*): la proporción de intentos ajenos que el detector deja pasar.
- **Tasa de falso rechazo** (FRR, *false rejection rate*): la proporción de intentos de la persona que el detector rechaza.

Al subir el umbral de distancia baja la FRR y sube la FAR. El punto donde se cruzan es la **tasa de error igual** (EER, *equal error rate*), la cifra con que se comparan los detectores en la literatura: un solo número que no depende de elegir un umbral.

> **Un caso real.** El estudio de referencia de la dinámica de tecleo es de Kevin Killourhy y Roy Maxion, de la Universidad Carnegie Mellon, presentado en 2009. Cincuenta y una personas escribieron la clave `.tie5Roanl` 400 veces cada una, en 8 sesiones de 50, y los autores compararon 14 detectores con el mismo protocolo: perfil con las primeras 200 repeticiones de cada persona, pruebas con el resto y, como impostores, las primeras 5 repeticiones de cada una de las otras 50. El mejor, una distancia de Manhattan escalada (pariente cercana de la z por característica), tuvo una EER media de 9,6 %; el vecino más cercano con Mahalanobis, 10,0 %; el conteo de z atípicas y la SVM de una clase, 10,2 % y 10,3 %; la Mahalanobis simple, 11,0 %. Los datos están publicados y son el punto de partida de muchos trabajos posteriores.

La práctica repite ese protocolo con 30 personas simuladas. Cada una escribe «banco ejemplo» 60 veces en 4 sesiones, con su velocidad propia, sus tiempos propios por tecla, un ruido de un intento a otro, un cambio pequeño de velocidad entre sesiones y, en el 3 % de los pasos entre teclas, una duda de 200 a 600 ms. Se valida como enseñó el capítulo 04 para datos agrupados: el perfil sale de las primeras sesiones de cada persona, las pruebas propias son de sesiones posteriores y los impostores son personas cuyo tecleo no entró al perfil.

*Diagrama: **FAR y FRR contra el umbral.** Las curvas salen de la práctica: z por característica, las 30 personas simuladas juntas, 900 intentos propios y 4.350 ajenos. Al subir el umbral, la FAR (naranja) sube desde cero y la FRR (verde) baja desde casi cien por ciento; se cruzan con el umbral 1,24, donde las dos valen alrededor de 11,7 %. A la derecha, dos puntos de la curva que muestran el costo de cada extremo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html#14-diagrama-4))

### Práctica (en la terminal): Perfiles de tecleo simulados: cuatro detectores, FAR, FRR y EER por persona

Vas a simular a 30 personas, armar el perfil de cada una y medir cuatro detectores de una clase con el protocolo de Carnegie Mellon, persona por persona. Entra a `datos-churn` y activa el entorno, como en los capítulos anteriores; no hace falta instalar nada nuevo. Tarda alrededor de medio minuto.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `tecleo.py` dentro de `datos-churn`:

```
"""Capítulo 14: ¿es la misma persona? Perfiles de tecleo simulados y detección de anomalías de una clase.

Simula a 30 personas que escriben «banco ejemplo» 60 veces en 4 sesiones. Cada muestra tiene
25 tiempos en milisegundos: cuánto se sostiene cada tecla (13) y cuánto pasa entre soltar una
y apretar la siguiente (12). Todo es inventado, con semilla fija.
"""
import numpy as np
from sklearn.covariance import LedoitWolf
from sklearn.ensemble import IsolationForest
from sklearn.preprocessing import StandardScaler
from sklearn.svm import OneClassSVM

FRASE = "banco ejemplo"
T = len(FRASE)                                   # 13 teclas: 13 sostenidos y 12 vuelos
PERSONAS, SESIONES, POR_SESION = 30, 4, 15
rng = np.random.default_rng(14)

def nueva_persona():
    vel = rng.lognormal(0, 0.25)                 # unos escriben rápido y otros despacio
    return {"sost": 95 * vel * rng.lognormal(0, 0.15, T),        # ms que sostiene cada tecla
            "dd": 190 * vel * rng.lognormal(0, 0.22, T - 1)}     # ms de una pulsación a la siguiente

def muestras(p, n, ses_vel):
    sost = p["sost"] * ses_vel * rng.lognormal(0, 0.13, (n, T))
    dd = p["dd"] * ses_vel * rng.lognormal(0, 0.25, (n, T - 1))
    dd += (rng.random((n, T - 1)) < 0.03) * rng.uniform(200, 600, (n, T - 1))   # dudas ocasionales
    vuelo = dd - sost[:, :-1]                   # de soltar una tecla a apretar la siguiente (puede ser < 0)
    return np.hstack([sost, vuelo])

gente = [nueva_persona() for _ in range(PERSONAS)]
datos = []                                       # datos[persona][sesion] -> matriz (15, 25)
for p in gente:
    datos.append([muestras(p, POR_SESION, rng.lognormal(0, 0.06)) for _ in range(SESIONES)])

# Cuatro detectores de una clase: aprenden solo de la persona y devuelven «qué tan raro» (más alto, más raro)
def det_z(ent):
    mu, sd = ent.mean(0), ent.std(0) + 1e-6
    return lambda X: np.abs((X - mu) / sd).mean(1)

def det_mahalanobis(ent):
    lw = LedoitWolf().fit(ent)                   # covarianza encogida: con pocas muestras la común no se invierte
    return lambda X: np.sqrt(lw.mahalanobis(X))

def det_svm(ent):
    esc = StandardScaler().fit(ent)
    svm = OneClassSVM(nu=0.1, gamma="scale").fit(esc.transform(ent))
    return lambda X: -svm.decision_function(esc.transform(X))

def det_bosque(ent):
    bosque = IsolationForest(n_estimators=200, random_state=0).fit(ent)
    return lambda X: -bosque.score_samples(X)

DETECTORES = {"z por característica": det_z, "Mahalanobis": det_mahalanobis,
              "SVM de una clase": det_svm, "Isolation Forest": det_bosque}

def far_frr(gen, imp, u):
    """FRR: genuinos rechazados (puntaje > u). FAR: impostores aceptados (puntaje <= u)."""
    return (imp <= u).mean(), (gen > u).mean()

def eer(gen, imp):
    """Tasa de error igual: el umbral donde FAR y FRR se cruzan."""
    mejor = (2, 0, 0)
    for u in np.unique(np.concatenate([gen, imp])):
        fa, fr = far_frr(gen, imp, u)
        if abs(fa - fr) < mejor[0]:
            mejor = (abs(fa - fr), (fa + fr) / 2, u)
    return mejor[1], mejor[2]

def evaluar(fabrica, i, n_ent=20, pruebas=(2, 3)):
    ent = np.vstack(datos[i])[:n_ent]                                  # las primeras sesiones: el perfil
    gen = np.vstack([datos[i][s] for s in pruebas])                    # sesiones posteriores: la misma persona
    imp = np.vstack([datos[j][0][:5] for j in range(PERSONAS) if j != i])   # 5 intentos de cada una de las otras 29
    f = fabrica(ent)
    return f(gen), f(imp), f

# 1. Tasa de error igual por persona, con 20 muestras de perfil
print(f"{PERSONAS} personas · perfil con 20 muestras · prueba: 30 propias de las sesiones 3 y 4 "
      f"y 145 de las otras personas\n")
print(f"{'detector':22} EER media   mínima  máxima")
for nombre, fab in DETECTORES.items():
    eers = []
    for i in range(PERSONAS):
        gen, imp, _ = evaluar(fab, i)
        eers.append(eer(gen, imp)[0])
    print(f"{nombre:22} {np.mean(eers):6.1%}   {np.min(eers):6.1%}  {np.max(eers):6.1%}")

# 2. Un mismo umbral para todos (z por característica): el que iguala FAR y FRR con todos juntos
todos = [evaluar(det_z, i)[:2] for i in range(PERSONAS)]
_, u_comun = eer(np.concatenate([g for g, _ in todos]), np.concatenate([m for _, m in todos]))
fars = np.array([far_frr(g, m, u_comun)[0] for g, m in todos])
frrs = np.array([far_frr(g, m, u_comun)[1] for g, m in todos])
print(f"\nz por característica con un mismo umbral para todos (distancia {u_comun:.2f}):")
print(f"  FAR media {fars.mean():.1%} (de {fars.min():.1%} a {fars.max():.1%}) · "
      f"FRR media {frrs.mean():.1%} (de {frrs.min():.1%} a {frrs.max():.1%})")
print(f"  personas con FAR o FRR mayor que 20 %: {((fars > 0.2) | (frrs > 0.2)).sum()} de {PERSONAS}")

# 3. Pocas muestras de perfil: cuánto empeora con 5, 10, 20 y 30
print("\nEER media según cuántas muestras tiene el perfil:")
print(f"{'muestras':>9}  {'z':>6}  {'Mahalanobis':>11}")
for n in (5, 10, 20, 30):
    ez = np.mean([eer(*evaluar(det_z, i, n)[:2])[0] for i in range(PERSONAS)])
    em = np.mean([eer(*evaluar(det_mahalanobis, i, n)[:2])[0] for i in range(PERSONAS)])
    print(f"{n:>9}  {ez:6.1%}  {em:11.1%}")

# 4. El perfil envejece: perfil de la sesión 1, probado en las sesiones 2, 3 y 4
print("\nPerfil armado solo con la sesión 1 (15 muestras), probado sesión por sesión (z):")
for s in (1, 2, 3):
    e = np.mean([eer(*evaluar(det_z, i, 15, (s,))[:2])[0] for i in range(PERSONAS)])
    print(f"  sesión {s + 1}: EER media {e:.1%}")

# 5. Dos robots contra el perfil de la persona 1 (la que hace de Patricia)
i = 0
gen, imp, f = evaluar(det_z, i)
_, u = eer(gen, imp)
ent = np.vstack(datos[i])[:20]
mu = ent.mean(0)
constante = np.hstack([np.full(T, 50.0), np.full(T - 1, 30.0)])[None, :]
imitador = mu + rng.uniform(-5, 5, (20, 2 * T - 1))
loo = [det_z(np.delete(ent, k, 0))(ent[k:k + 1])[0] for k in range(len(ent))]   # la persona contra sí misma
print(f"\nRobots contra el perfil de la persona 1 (umbral de su EER: distancia {u:.2f}):")
print(f"  robot constante (50 ms y 30 ms): distancia {f(constante)[0]:.2f} -> "
      f"{'aceptado' if f(constante)[0] <= u else 'rechazado'}")
print(f"  robot que copia su promedio ±5 ms: distancia media {f(imitador).mean():.2f}, "
      f"aceptados {np.mean(f(imitador) <= u):.0%}")
print(f"  la persona contra su propio perfil: distancia mínima {min(loo):.2f}, media {np.mean(loo):.2f}")
```

2. Córrelo:

```
# Windows
python tecleo.py

# macOS y Linux
python3 tecleo.py
```

3. Abre `tecleo.py`, cambia `< 0.03` por `< 0` en la línea de las dudas ocasionales (nadie duda nunca) y vuelve a correrlo. Compara la primera tabla con la de antes.

**Qué observar:** la z por característica tiene la mejor EER media, 10,0 %, muy cerca del 9,6 % del estudio de Carnegie Mellon; Isolation Forest le sigue con 10,9 %, la SVM de una clase da 15,7 % y Mahalanobis, 27,5 %. La media esconde mucho: según la persona, la EER de la z va de 0,3 % a 36,6 %. Con un mismo umbral para todos (1,24), la FAR y la FRR medias valen 11,7 %, pero 8 de las 30 personas tienen alguna de las dos por encima de 20 %, y a una se la rechaza el 76,7 % de las veces. Sin las dudas ocasionales, la z baja a 5,5 % y Mahalanobis, a 12,2 %. Con otra versión de scikit-learn, las cifras pueden variar en el tercer decimal.

La práctica deja tres lecciones. La primera es que el detector más simple gana, igual que en el estudio real. La z por característica promedia 25 desviaciones, y una duda de medio segundo en un solo paso entre teclas apenas la mueve. Mahalanobis, en cambio, suma cuadrados, y una sola medida rara la dispara; además, con 20 intentos tiene que estimar 325 covarianzas, y ni el encogimiento de Ledoit y Wolf, que estabiliza la matriz cuando hay pocas filas, alcanza. Cuando la práctica quita las dudas, Mahalanobis mejora a menos de la mitad: el problema no era la idea, sino los datos reales, que siempre traen tropiezos.

La segunda: la EER media es un promedio de personas muy distintas. Hay quienes escriben con un ritmo tan propio que nadie se les parece, y quienes escriben de forma tan común o tan variable que el detector los confunde. Por eso cada persona necesita su propio umbral o, al menos, un umbral calibrado sobre su propia variación, y por eso en producción se miden la FAR y la FRR por persona, no solo en total.

La tercera la mostró el robot: el que copia el promedio queda a 0,11 de distancia, cuando la propia persona nunca baja de 0,65. Una distancia demasiado baja es una alarma, no un premio.

## Pocos ejemplos por persona: perfiles que se arman con las primeras sesiones y se actualizan

> **Imagínalo así.** Un sastre que acaba de conocerte toma pocas medidas y deja margen en las costuras. Con cada prueba ajusta. Y si en un año cambias de talla, no te hace el traje con las medidas viejas.

Un cliente nuevo de Banco Ejemplo no trae cien sesiones. El **enrolamiento** (*enrollment*) es la etapa en que el sistema arma el primer perfil con las primeras sesiones, y mientras tanto el comportamiento pesa poco en la decisión: el banco se apoya en el dispositivo y en los otros factores. La práctica mide cuánto cuesta empezar con poco: con 5 intentos, la EER media de la z es 13,5 %; con 10, 11,4 %; con 20, 10,0 %; con 30, 8,6 %. Mahalanobis no mejora en ese rango: con 25 medidas, 30 intentos siguen siendo pocos para su matriz.

El perfil también envejece. La forma de escribir cambia con la práctica, con un teléfono nuevo o con una lesión en la mano. En la práctica, un perfil armado solo con la primera sesión da 9,3 % de EER en la segunda, 10,5 % en la tercera y 10,7 % en la cuarta. Por eso los perfiles se **actualizan** (*template update*) de dos formas comunes:

- **Ventana móvil:** el perfil son las últimas N sesiones aceptadas, por ejemplo las últimas 30; lo viejo sale solo.
- **Promedio que olvida:** cada sesión aceptada mueve un poco el promedio y la variación, con más peso para lo reciente.

Las dos tienen el mismo riesgo: si se actualiza con una sesión que en realidad era del intruso, el perfil empieza a parecerse a él. Se llama **envenenamiento del perfil** (*template poisoning*), y se evita actualizando solo con sesiones aceptadas con mucha confianza: las que pasaron con distancia baja, desde un dispositivo de confianza y sin un segundo factor pedido. El laboratorio 1 tiene esa casilla: actívala y mira cómo tu perfil se ajusta con tus intentos aceptados y no con los de la otra persona.

Un último cuidado: el capítulo 04 advirtió que mezclar en entrenamiento y prueba datos del mismo grupo infla los resultados. Aquí el grupo es la persona y también el tiempo. Un sistema que se evalúa con intentos de la misma sesión que armó el perfil promete tasas que en la vida real no cumple.

## La puntuación de riesgo de la sesión: combinar comportamiento, dispositivo y contexto en un número que decide

> **Imagínalo así.** En un aeropuerto, el agente no decide con una sola señal. Pasaporte válido, rostro que coincide, equipaje normal: pasa. Pasaporte válido, pero un vuelo comprado en efectivo una hora antes y nervios: una revisión más. Ninguna señal sola decide; la suma, sí.

Ninguna de las dos fuentes del capítulo decide sola. El tecleo falla con un teclado nuevo o con prisa; la huella falla con cada actualización. Lo que llega al motor antifraude es una **puntuación de riesgo de la sesión** (*session risk score*) que combina tres familias:

1. **Comportamiento:** la distancia al perfil de tecleo y de toque, y las alarmas de automatización (demasiado perfecto, datos pegados, ratón en línea recta).
2. **Dispositivo y sesión:** cuánto sorprende cada rasgo en la historia de la clienta, más las reglas que alertan siempre, como el emulador.
3. **Contexto de la operación:** no es lo mismo consultar el saldo que transferir todo a una cuenta que se registró hace cinco minutos.

Una forma transparente de medir la sorpresa de la huella es en **bits**: si Patricia entró 2 veces desde una laptop en 120 sesiones, ver una laptop cuesta unos log₂(120 ÷ 2) ≈ 6 bits; su teléfono de siempre, casi 0. Cada rasgo se pondera por lo que distingue y lo que dura: la versión de la app pesa poco, porque cambiar de versión es normal.

*Diagrama: **La puntuación de riesgo de una sesión, paso a paso.** Participantes arriba: la app de Patricia con su kit de desarrollo (SDK), el colector de señales, el servicio de perfiles, el servicio de modelos y el motor de riesgo; el tiempo corre hacia abajo. ① La app junta la huella y los tiempos, sin el texto; ② los envía cifrados; ③ y ④ el colector trae los perfiles de Patricia; ⑤ y ⑥ los modelos calculan la distancia del tecleo y la sorpresa de la huella; ⑦ y ⑧ el motor suma contexto y reglas; ⑨ la decisión vuelve a la app; ⑩ si se aceptó con confianza, se actualiza el perfil.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html#14-diagrama-5))

> **Laboratorio interactivo: Huella del dispositivo: cambia el navegador, la red, el idioma y la zona horaria de una sesión y mira cuánto se aleja del perfil y cuánto sube el riesgo**
>
> La historia simulada de Patricia tiene 120 sesiones en 90 días. Elige una sesión de ejemplo o arma la tuya: dispositivo, versión, red, idioma, zona horaria, hora y operación, más la distancia del tecleo del laboratorio 1. Las barras muestran cuántos puntos aporta cada parte y la escala de abajo, la decisión: permitir, pedir un segundo factor o bloquear y revisar.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/14-biometria-conductual-y-dispositivo.html#14-lab-2

Las cuatro sesiones de ejemplo del laboratorio cuentan el caso entero. Patricia en su teléfono, en su casa y de noche suma menos de 4 puntos: pasa sin que nadie le pregunte nada. Después de actualizar la app, la versión nueva suma 6 puntos y la sesión llega a 13: la huella cambió, pero de una forma que se explica. El intruso con un emulador, una VPN, de madrugada y con un tecleo que no se parece al de ella llega al tope de 100. El caso interesante es el del medio.

> **En la práctica.** **El lunes de Patricia.** El lunes después del robo, Patricia entra a la banca por internet desde la laptop de su trabajo para revisar sus movimientos. Para el banco, casi todo es nuevo: un equipo que usó 2 veces en 90 días, el Wi-Fi de una oficina y el mediodía. La huella suma unos 43 puntos. Su tecleo, en cambio, está a 0,95 de su perfil: es ella. La puntuación queda en 44, en la zona del segundo factor: el banco no la bloquea, le pide aprobar el ingreso en la app de su teléfono, y ella entra en diez segundos. Ese es el objetivo de combinar señales: que un cambio honesto cueste un paso más y no una llamada al centro de contacto. Si el comportamiento también hubiera estado lejos, el mismo equipo nuevo habría terminado en un bloqueo.

En producción, la suma de puntos del laboratorio suele reemplazarse por un modelo: la distancia del tecleo, los bits de sorpresa de cada rasgo, las reglas y el contexto entran como variables a un ensamble de árboles como los del [capítulo 07](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html), entrenado con los casos de fraude confirmados, y su probabilidad se calibra como en el capítulo 05 para que los umbrales signifiquen lo que dicen. Los umbrales se eligen con el costo de cada error: un falso rechazo cuesta una clienta molesta y quizás una llamada; una falsa aceptación, una cuenta vaciada. Productos del mercado como BioCatch o LexisNexis ThreatMetrix, la biblioteca abierta FingerprintJS o los puntajes de robot de reCAPTCHA de Google y Turnstile de Cloudflare (ejemplos públicos a diciembre de 2026) empaquetan partes de este flujo. Cómo el banco convierte esa puntuación en reglas, casos y analistas es el tema de [Motores antifraude](https://aaramirez.github.io/antifraude/temario.html), en su capítulo de toma de cuenta; vigilar que los modelos no se degraden en producción, de [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html).

## Privacidad y consentimiento: qué se mide, qué se guarda y por cuánto tiempo

> **Imagínalo así.** El portero que reconoce tu auto es útil. El mismo portero anotando en un cuaderno a qué hora sale cada vecino, con quién y en qué auto, y vendiendo el cuaderno, ya no lo es. La diferencia no está en lo que ve, sino en lo que guarda y para qué.

Medir cómo escribe una persona es medir algo de su cuerpo. Varias leyes de protección de datos lo tratan así: el Reglamento General de Protección de Datos europeo (RGPD) define los datos biométricos incluyendo las características de comportamiento que permiten identificar a una persona, y pone su tratamiento para identificarla entre las categorías especiales, con más exigencias. Las leyes de la región varían, y el tema completo, con los principios, los derechos y las leyes, está en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). Desde el modelo, cuatro decisiones de diseño cuentan:

- **Qué se mide.** Tiempos, no texto. El laboratorio 1 guarda cuándo apretaste cada tecla, no qué escribiste en el campo, aunque en una frase fija las dos cosas se crucen. En un campo de clave, ni siquiera los tiempos deberían permitir reconstruirla.
- **Qué se guarda.** El perfil (promedios y variaciones), no cada sesión cruda. Lo que no se guarda no se puede filtrar.
- **Por cuánto tiempo.** Lo que necesita la ventana móvil y la investigación de un caso, con un plazo escrito y un borrado que se cumple.
- **Para qué.** Para proteger la cuenta de la clienta, dicho en el aviso de privacidad y sin reusarlo para publicidad ni para decidir un crédito.

El laboratorio de este capítulo lo dice antes de capturar: nada sale de la página y todo se borra al recargarla. Un banco tiene que poder decir algo igual de claro, y cumplirlo.

## Lo que te llevas

La clave correcta ya no prueba quién la escribe; el ritmo y el equipo, en buena medida, sí. La biometría conductual convierte cada intento en un vector de tiempos (sostener, vuelo, toque, trayectoria) y la huella del dispositivo, en un conjunto de rasgos que distinguen más o menos y duran más o menos. Las dos se comparan con la historia de la misma persona, con detectores de una clase: la z por característica, simple y resistente a los tropiezos, ganó en la práctica con 10,0 % de EER, como en el estudio de Carnegie Mellon. El umbral se elige mirando la FAR y la FRR de cada persona, no solo la media, y con un piso para lo demasiado perfecto. Los perfiles nacen con pocas sesiones, envejecen y se actualizan solo con lo aceptado con confianza. Y la decisión final sale de sumar comportamiento, dispositivo y contexto, para que un cambio honesto cueste un segundo factor y un intruso, un bloqueo.

## Pruébate

### Pruébate

- **¿Qué es el tiempo de vuelo y por qué puede ser negativo?**
  Respuesta: Es lo que pasa entre soltar una tecla y apretar la siguiente. Es negativo cuando la siguiente se aprieta antes de soltar la anterior, algo común en quien escribe rápido.
- **¿Por qué se usa detección de anomalías de una clase y no un clasificador entrenado con impostores?**
  Respuesta: Porque de cada persona solo hay ejemplos suyos: no hay sesiones de «Patricia falsa» para entrenar, y los impostores del futuro no se parecen a los del pasado. El detector aprende solo cómo es lo normal para ella.
- **Si subes el umbral de distancia, ¿qué pasa con la FAR y con la FRR?**
  Respuesta: La FAR sube, porque más intentos ajenos quedan por debajo del umbral, y la FRR baja, porque se rechazan menos intentos de la persona.
- **¿Por qué Mahalanobis perdió contra la z por característica en la práctica, y qué cambió al quitar las dudas?**
  Respuesta: Porque suma cuadrados, y una sola medida rara la dispara, y porque con 20 intentos estima mal 325 covarianzas. Sin las dudas ocasionales bajó de 27,5 % a 12,2 % de EER.
- **Un robot copia el promedio de tecleo de Patricia y queda a 0,11 de su perfil. ¿Cómo se lo detecta?**
  Respuesta: Con un piso: Patricia contra su propio perfil nunca baja de 0,65. Una distancia demasiado baja, o dos intentos idénticos al milisegundo, delatan una copia.
- **¿Por qué el perfil solo se actualiza con sesiones aceptadas con mucha confianza?**
  Respuesta: Para evitar el envenenamiento: si una sesión del intruso entrara al perfil, el perfil empezaría a parecerse a él y lo dejaría pasar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué era el «puño» (*fist*) de un telegrafista y cómo se usó para reconocer operadores enemigos en la Segunda Guerra Mundial?
   Pista: busca «telegraph fist identification World War II».
2. ¿Qué son las User-Agent Client Hints y por qué los navegadores recortaron la información del agente de usuario?
   Pista: busca «User-Agent reduction Chrome».
3. ¿Qué dice la segunda directiva europea de servicios de pago (PSD2) sobre los elementos de «inherencia» de la autenticación reforzada, y si la biometría conductual puede contar como uno?
   Pista: busca «EBA opinion strong customer authentication 2019 behavioural biometrics».
4. ¿Qué es un ataque de presentación (*presentation attack*) y qué propone la norma ISO/IEC 30107 para detectarlo?
5. ¿Qué es el aprendizaje federado y cómo permitiría entrenar modelos de comportamiento sin sacar los datos del teléfono?
   Pista: busca «federated learning keyboard Gboard».

## Para saber más

### Para saber más

- [Keystroke Dynamics: Benchmark Data Set](https://www.cs.cmu.edu/~keystroke/) · los datos y resultados de Killourhy y Maxion, con las EER de cada detector, en inglés
- [How Unique Is Your Web Browser?](https://coveryourtracks.eff.org/static/browser-uniqueness.pdf) · el estudio de Peter Eckersley sobre la huella del navegador, en inglés
- [scikit-learn: Novelty and Outlier Detection](https://scikit-learn.org/stable/modules/outlier_detection.html) · OneClassSVM, IsolationForest y la covarianza robusta, en inglés
- [Play Integrity API](https://developer.android.com/google/play/integrity) · cómo una app de Android comprueba que corre sin modificar en un equipo real, en inglés
