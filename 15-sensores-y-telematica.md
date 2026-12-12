---
titulo: "Datos de sensores y telemática"
curso: "Aprendizaje automático"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Datos de sensores y telemática

*El teléfono de un conductor registra decenas de números por segundo mientras maneja: cómo acelera, cómo gira y dónde está. Este capítulo sigue esa señal desde que sale del sensor hasta que se convierte en un puntaje: limpiarla, cortarla en viajes, contar frenadas y curvas, juntar semanas de viajes por conductor y, al final, comprobar contra los siniestros que el puntaje de verdad separa a quien choca más.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html.

Tobías Olivares, científico de datos del área actuarial de Seguros Ejemplo, tiene un encargo nuevo. La aseguradora ofrece a los clientes de su cartera de auto una app de manejo: el cliente la instala en su teléfono, la app registra sus viajes y, si maneja con cuidado, recibe un descuento al renovar. Diez mil asegurados la usan desde julio de 2025. La pregunta para Tobías es la de siempre en este curso, con datos que no se parecen a ninguna tabla anterior: ¿el puntaje que calcula la app separa de verdad a los conductores que chocan más? Todos los datos de este capítulo son simulados.

Lo que aprendiste sigue valiendo. Agregar muchas filas en una por cliente es lo que hizo el capítulo 10 ([Variables y pipelines](https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html)); validar en el tiempo y en clientes que el modelo no vio es el capítulo 04 ([Validación](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html)); ordenar por riesgo y medir cuánto concentra el modelo se parece a la curva ROC del capítulo 05 ([Métricas](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html)). Lo nuevo es todo lo que pasa antes de tener una tabla: la señal.

*Diagrama: **Del sensor al puntaje, en seis pasos.** De izquierda a derecha: el teléfono mide (acelerómetro, giroscopio y GPS), la señal se limpia, se corta en viajes, cada viaje se resume en características, los viajes de semanas se agregan en un puntaje por conductor y el puntaje se valida contra los siniestros. Debajo de cada paso, qué cantidad de datos queda: de millones de lecturas por conductor a un solo número. La flecha roja de abajo vuelve de la validación al principio: si el puntaje no separa, el problema suele estar en la limpieza o en el corte, no en el modelo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html#15-diagrama-1))

## La señal de manejo: acelerómetro, giroscopio y GPS, con su frecuencia y su ruido

> **Imagínalo así.** Un médico que ausculta no oye solo el corazón: oye también la respiración, el roce de la ropa y el ruido de la sala. Su oficio es separar el latido de todo lo demás. Con la señal de un teléfono en un auto pasa lo mismo: la frenada está ahí, mezclada con los baches, el motor y la mano que acomoda el teléfono.

Un teléfono trae tres sensores que sirven para medir el manejo:

- El **acelerómetro** (*accelerometer*) mide la aceleración en tres ejes, en metros por segundo al cuadrado (m/s²), **incluida la gravedad**. Quieto sobre la mesa marca 9,8 m/s² hacia arriba. Una frenada fuerte de un auto ronda los 3 a 5 m/s², es decir, de 0,3 a 0,5 veces la gravedad (0,3 g a 0,5 g).
- El **giroscopio** (*gyroscope*) mide la velocidad de giro alrededor de cada eje, en radianes por segundo. Sirve para ver las curvas y para saber si el teléfono se movió dentro del auto.
- El **GPS** (*Global Positioning System*, sistema de posicionamiento global) da la posición, la velocidad y la hora. Con cielo despejado, un teléfono suele ubicarse dentro de un radio de unos 4,9 m, y bastante peor entre edificios, puentes y árboles.

Cada sensor entrega datos a su propio ritmo, su **frecuencia de muestreo** (*sampling rate*), medida en hercios (Hz), es decir, muestras por segundo. El GPS suele dar una posición por segundo (1 Hz). El acelerómetro puede dar cientos: en Android, una app pide un ritmo con `SensorManager` y el sistema lo limita a 200 Hz salvo que la app declare un permiso especial; en iOS, el marco Core Motion cumple el mismo papel. Las apps de telemática suelen pedir entre 10 y 50 Hz, porque cada muestra gasta batería y datos móviles.

Cada lectura trae ruido. El acelerómetro vibra con el motor y salta con cada bache; el GPS se desvía metros, y a veces cientos de metros cuando la señal rebota en un edificio. Además, el teléfono no está alineado con el auto: va en un soporte, en el bolsillo o en el asiento, inclinado de cualquier manera, así que el «adelante» del teléfono casi nunca es el «adelante» del auto.

*Diagrama: **Lo que mide el teléfono y lo que pasó en el auto.** Arriba, el teléfono en su soporte, inclinado, con dos de sus ejes (y, z) en azul, y los ejes del auto (adelante, al lado, arriba) en verde: no coinciden, y por eso parte de la gravedad cae en el eje «adelante». Abajo, diez segundos de la aceleración hacia adelante: en gris la señal cruda, con dos baches que bajan más que la frenada; en naranja la misma señal filtrada, donde los baches desaparecen y la frenada queda como un valle ancho que cruza el umbral rojo de −3 m/s².* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html#15-diagrama-2))

## Limpiar la señal: saltos de GPS, filtros que suavizan y la orientación del teléfono

> **Imagínalo así.** Para saber cuánto pesa alguien que no se queda quieto en la balanza, no sirve leer la aguja en un instante: se mira dónde oscila durante unos segundos. Promediar en el tiempo borra los saltos rápidos y deja lo que dura.

La limpieza tiene tres trabajos, uno por cada clase de ruido.

**Los saltos del GPS.** Si un punto aparece 300 metros al lado del anterior un segundo después, el auto habría ido a más de 1.000 km/h. La regla más simple descarta todo punto que implique una velocidad imposible y rellena el hueco interpolando. Después, una **mediana móvil** (*moving median*) de pocos segundos borra los desvíos chicos sin correr los bordes. Las plataformas grandes hacen además ***map matching*** (ajuste al mapa): pegan cada punto a la calle más probable.

**Los baches y la vibración.** Un bache dura unas décimas de segundo; una frenada dura uno o dos segundos. Esa diferencia de duración es la que permite separarlos. Un **filtro** (*filter*) que suaviza la señal deja pasar lo lento y frena lo rápido:

- La **media móvil** (*moving average*) reemplaza cada muestra por el promedio de las que la rodean en una ventana. Con 10 muestras por segundo, una ventana de 1 s promedia 10 lecturas: el bache, que sube y baja en tres, casi se anula; la frenada, que dura veinte, se mantiene.
- El **filtro paso bajo** (*low-pass filter*) hace lo mismo con más precisión: se le dice a partir de qué frecuencia cortar. Un filtro de Butterworth de 0,5 Hz deja pasar lo que oscila más despacio que una vez cada dos segundos y atenúa lo más rápido. En SciPy se diseña con `butter` y se aplica con `filtfilt`, que lo pasa hacia adelante y hacia atrás para no correr la señal en el tiempo.

Hay un costo: una ventana demasiado larga también aplana las frenadas cortas. El tamaño de la ventana es un hiperparámetro, como la profundidad de un árbol, y se elige mirando cuántos eventos reales se encuentran y cuántos falsos aparecen.

**La orientación del teléfono.** Si el teléfono está inclinado 12° hacia adelante, una parte de la gravedad, $9{,}8 \times \operatorname{sen}(12°) \approx 2{,}0$ m/s², aparece todo el tiempo en el eje «adelante». Una frenada de −4 m/s² se lee como −2 m/s² y deja de parecer brusca. Hay dos remedios. Uno usa la física: en una parada el auto no acelera, así que lo que mide el teléfono quieto es pura inclinación, y se resta. El otro usa los sensores combinados: Android ofrece la **aceleración lineal** (*linear acceleration*), que ya descuenta la gravedad, y con el giroscopio y la dirección del viaje que da el GPS se rota la señal a los ejes del auto. Cada vez que el teléfono se mueve dentro del auto hay que volver a calcularlo.

> **Laboratorio interactivo: Del acelerómetro a la frenada: mueve el umbral y la ventana sobre una señal de viaje simulada y mira cuántas frenadas bruscas cuenta y cuántas son baches**
>
> Cuatro minutos de un viaje simulado a 10 muestras por segundo, con tres frenadas bruscas reales (las franjas verdes), baches cada tanto y el teléfono inclinado. En gris, la señal cruda; en azul, la suavizada con la ventana que elijas. Mueve el umbral y la ventana y mira la cuenta: frenadas encontradas, baches contados como frenadas y frenadas perdidas. Después quita la corrección de la inclinación.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html#15-lab-1

En el laboratorio, con la señal cruda y el umbral en 3 m/s², cuenta 21 frenadas: 17 son baches o vaivenes. Con una ventana de medio segundo a dos segundos quedan justo las tres reales; con 2,5 s se pierde la más corta, y con 3 s, dos. Y sin corregir la inclinación, ninguna ventana que borre los baches encuentra una sola frenada.

### Práctica (en la terminal): Limpia la señal de un día de manejo y córtalo en viajes

Vas a simular un día del teléfono de un conductor de prueba (el acelerómetro a 10 Hz y el GPS a 1 Hz, con baches, saltos de GPS y el teléfono inclinado), limpiar la señal, contar frenadas bruscas con varios filtros y cortar el día en viajes. Entra a `datos-churn` y activa el entorno, como en los capítulos anteriores. No hace falta instalar nada: SciPy llegó con scikit-learn en el capítulo 01.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `senal_viaje.py` dentro de `datos-churn`:

```
"""Capítulo 15: de la señal cruda del teléfono a los viajes y las frenadas bruscas.

Simula un día del teléfono de un conductor de prueba de Seguros Ejemplo: el acelerómetro
a 10 muestras por segundo y el GPS a una por segundo, con ruido, baches, saltos de GPS y el
teléfono inclinado en su soporte. Después limpia la señal, cuenta las frenadas bruscas y
corta el día en viajes. Todo es simulado (semilla 15).
"""
import numpy as np
import pandas as pd
from scipy.signal import butter, filtfilt, medfilt

rng = np.random.default_rng(15)
HZ = 10                      # muestras del acelerómetro por segundo
UMBRAL = 3.0                 # frenada brusca: desaceleración de 3 m/s² o más (unos 0,3 g)

# 1. El día: tramos de manejo (velocidad objetivo km/h, segundos, aceleración m/s²) y paradas
#    Las paradas de 0 km/h dentro de un tramo son semáforos y atascos; FRENA marca una frenada brusca.
FRENA = 4.0
manana = [(45, 70, 1.5), (0, 40, 2.0), (50, 120, 1.5), (20, 3, FRENA), (50, 80, 1.5), (0, 75, 2.0),
          (60, 200, 1.2), (0, 150, 1.8), (40, 90, 1.5), (0, 60, 2.0), (35, 60, 1.5), (0, 240, 2.0),  # paquete: 4 min
          (55, 150, 1.5), (25, 3, FRENA), (55, 160, 1.5), (0, 50, 2.0), (45, 120, 1.5), (0, 1, 2.0)]
tarde = [(50, 100, 1.5), (0, 85, 2.0), (65, 260, 1.2), (30, 3, FRENA), (60, 90, 1.5), (0, 420, 2.0),  # panadería: 7 min
         (45, 140, 1.5), (0, 35, 2.0), (50, 150, 1.5), (0, 1, 2.0)]

def tramo(fases, v0=0.0):
    """Velocidad (m/s) y aceleración real a 10 Hz siguiendo las fases."""
    v, vs, acs = v0, [], []
    for objetivo, mantener, acel in fases:
        objetivo /= 3.6
        while abs(v - objetivo) > 1e-6:                       # acelera o frena hasta el objetivo
            paso = np.clip(objetivo - v, -acel / HZ, acel / HZ)
            acs.append(paso * HZ); v += paso; vs.append(v)
        for _ in range(int(mantener * HZ)):                   # mantiene con pequeñas variaciones
            a = 0.0 if objetivo == 0 else rng.normal(0, 0.15)
            v = max(v + a / HZ, 0.0) if objetivo else 0.0
            acs.append(a); vs.append(v)
    return np.array(vs), np.array(acs)

v1, a1 = tramo(manana)
v2, a2 = tramo(tarde)
t1 = 7 * 3600 + 10 * 60 + np.arange(len(v1)) / HZ             # sale a las 07:10
t2 = 17 * 3600 + 30 * 60 + np.arange(len(v2)) / HZ            # vuelve a salir a las 17:30 (9 h estacionado)
t, vel, a_real = np.concatenate([t1, t2]), np.concatenate([v1, v2]), np.concatenate([a1, a2])

# 2. Lo que mide el teléfono: inclinación en el soporte, vibración y baches
INCLINACION = 2.0                                             # teléfono inclinado unos 12°: 9,8 × sen(12°) ≈ 2,0 m/s²
acel = a_real + INCLINACION + rng.normal(0, 0.5, len(t))
for i in np.flatnonzero((vel > 3) & (rng.random(len(t)) < 1 / (HZ * 25))):   # un bache cada ~25 s en marcha
    acel[i:i + 3] += np.array([-6.0, 5.0, -2.5])[: len(acel[i:i + 3])] * rng.uniform(0.7, 1.2)

# 3. GPS a 1 Hz: posición a lo largo del camino, con 4,9 m de ruido y 1 % de saltos
seg = slice(None, None, HZ)
dist = np.cumsum(vel) / HZ
gx = dist[seg] + rng.normal(0, 4.9, len(dist[seg]))
salto = rng.random(len(gx)) < 0.01
gx[salto] += rng.choice([-1, 1], salto.sum()) * rng.uniform(150, 400, salto.sum())
tg = t[seg]

print("== GPS")
vel_gps = np.abs(np.diff(gx)) / np.maximum(np.diff(tg), 1) * 3.6
print(f"velocidad máxima cruda: {vel_gps.max():.0f} km/h; distancia cruda {np.abs(np.diff(gx)).sum() / 1000:.1f} km")
ok = np.ones(len(gx), bool)
for i in range(1, len(gx)):                                   # descarta puntos que implican más de 160 km/h
    j = np.flatnonzero(ok[:i])[-1]
    if abs(gx[i] - gx[j]) / max(tg[i] - tg[j], 1) * 3.6 > 160:
        ok[i] = False
gx_l = medfilt(np.interp(tg, tg[ok], gx[ok]), 5)              # rellena y suaviza con una mediana de 5 s
vel_l = np.abs(gx_l[5:] - gx_l[:-5]) / np.maximum(tg[5:] - tg[:-5], 1) * 3.6   # velocidad en ventanas de 5 s
paso_real = np.diff(dist[seg])
print(f"puntos descartados: {(~ok).sum()} de {len(gx)}")
print(f"velocidad máxima limpia: {vel_l[tg[5:] - tg[:-5] <= 5].max():.0f} km/h (real {vel.max() * 3.6:.0f})")
print(f"distancia limpia {np.abs(np.diff(gx_l)).sum() / 1000:.1f} km (real {paso_real.sum() / 1000:.1f} km)")

# 4. Orientación: en las paradas el auto no acelera, así que lo que se mide ahí es la inclinación
quieto = vel < 0.1
desvio = acel[quieto].mean()
print(f"\n== Orientación: desvío medido en {quieto.sum() / HZ / 60:.0f} min de paradas: {desvio:.2f} m/s² (simulado {INCLINACION})")

def frenadas(senal, umbral=UMBRAL):
    """Cuenta tramos seguidos por debajo de -umbral, uniendo los que están a menos de 1 s."""
    bajo = np.flatnonzero(senal <= -umbral)
    if len(bajo) == 0:
        return np.array([], int)
    cortes = np.flatnonzero(np.diff(bajo) > HZ) + 1
    return np.array([g[0] for g in np.split(bajo, cortes)])

def contar(nombre, senal):
    ev = frenadas(senal)
    reales = frenadas(a_real, FRENA - 0.1)
    acierta = sum(np.any(np.abs(ev - r) < 3 * HZ) for r in reales)
    print(f"{nombre:34} {len(ev):3} frenadas · {acierta} de {len(reales)} reales · {len(ev) - acierta} falsas")

print(f"\n== Frenadas bruscas (umbral {UMBRAL} m/s²)")
contar("señal cruda", acel)
corregida = acel - desvio
contar("cruda sin la inclinación", corregida)
contar("media móvil de 1 s", np.convolve(corregida, np.ones(HZ) / HZ, mode="same"))
contar("media móvil de 3 s", np.convolve(corregida, np.ones(3 * HZ) / (3 * HZ), mode="same"))
b, a = butter(2, 0.5, fs=HZ)                                  # paso bajo de Butterworth, corte en 0,5 Hz
contar("paso bajo de 0,5 Hz (Butterworth)", filtfilt(b, a, corregida))
contar("paso bajo de 0,5 Hz, sin corregir", filtfilt(b, a, acel))

# 5. Viajes: una parada (velocidad < 3 km/h o un hueco en los datos) de T minutos o más corta el viaje
filtrada = filtfilt(b, a, corregida)
mov = vel * 3.6 >= 3
print("\n== Viajes según el tiempo de parada que corta")
for T in [1, 3, 5, 10]:
    viaje = np.zeros(len(t), int)
    n, ult = 0, None
    for i in np.flatnonzero(mov):
        if ult is None or t[i] - t[ult] > T * 60:
            n += 1
        viaje[i] = n
        ult = i
    filas = []
    for k in range(1, n + 1):
        m = viaje == k
        ev = frenadas(np.where(m, filtrada, 0))
        km = (vel[m].sum() / HZ) / 1000
        filas.append({"viaje": k, "inicio": pd.to_datetime(t[m][0], unit="s").strftime("%H:%M"),
                      "minutos": round((t[m][-1] - t[m][0]) / 60, 1), "km": round(km, 1),
                      "vel_max": round(vel[m].max() * 3.6), "frenadas": len(ev),
                      "frenadas_100km": round(len(ev) / km * 100, 1)})
    tabla = pd.DataFrame(filas)
    print(f"\nT = {T} min: {n} viajes")
    if T in (1, 5):
        print(tabla.to_string(index=False))
```

2. Córrelo:

```
# Windows
python senal_viaje.py

# macOS y Linux
python3 senal_viaje.py
```

**Qué observar:** con el GPS crudo, el auto llega a unos 1.469 km/h y recorre 49,7 km; al descartar los 27 puntos imposibles y suavizar, la distancia baja a 29,5 km (la real es 28,0) y la velocidad máxima a 85 km/h (la real es 70: los teléfonos calculan la velocidad con el efecto Doppler, que es más preciso que restar posiciones). En los 19 minutos de paradas, el acelerómetro mide 2,00 m/s² de inclinación, la que se simuló. La señal cruda cuenta 42 frenadas, de las cuales solo 1 es real; la media móvil de 1 s y el paso bajo de 0,5 Hz encuentran las 3 reales sin ninguna falsa; la media de 3 s pierde una; y el paso bajo sin corregir la inclinación no encuentra ninguna. Con un corte de 1 minuto el día tiene 8 viajes; con 3 minutos, 4; con 5, 3; con 10, 2.

## Segmentar en viajes: cuándo empieza, cuándo termina y quién manejaba

> **Imagínalo así.** En una película, una escena termina cuando cambia el lugar o pasa el tiempo; un corte de dos segundos dentro de una conversación no la convierte en dos escenas. Decidir dónde termina un viaje es decidir cuánto silencio hace falta para cambiar de escena.

La app no sabe cuándo empieza un viaje: lo infiere. Los sistemas operativos ayudan con el **reconocimiento de actividad** (*activity recognition*), que combina los sensores para decir si la persona camina, va en bicicleta o en un vehículo, y despierta a la app cuando cree que empezó un trayecto. El final es más difícil. Un semáforo de 40 segundos no termina un viaje; dejar un paquete durante cuatro minutos, tal vez; estacionar nueve horas en el trabajo, seguro.

La regla habitual es un **tiempo de parada** (*stop time*): si la velocidad queda por debajo de unos pocos km/h, o no llegan datos, durante T minutos o más, el viaje se corta ahí. El día de la práctica lo muestra: el mismo recorrido son 8 viajes con T = 1 minuto, 3 con T = 5 y 2 con T = 10. Y la elección no es inocente, porque cambia las características: con T = 1, un tramo de 4,0 km con una frenada da 25,2 frenadas cada 100 km; con T = 5, ese tramo queda dentro de un viaje de 15,8 km con dos frenadas, y la tasa baja a 12,7. Los viajes cortos tienen tasas extremas por puro azar, el mismo problema de los clientes con pocos meses del capítulo 10. Lo que importa es fijar una regla y usarla igual en todos los conductores y en todos los periodos.

*Diagrama: **Un día cortado en viajes con tres reglas distintas.** Arriba, los tramos en marcha del día de la práctica: la mañana sale a las 07:10, el auto queda estacionado nueve horas y la tarde sale a las 17:30. Las paradas están rotuladas con su duración: semáforos de menos de un minuto, un atasco de 2,5 minutos, un paquete de 4 minutos, la panadería de 7 minutos. Debajo, tres barras: con un corte de 1 minuto quedan 8 viajes; con 5 minutos, 3; con 10 minutos, 2. Abajo, las señales que ayudan a saber quién manejaba.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html#15-diagrama-3))

> **Laboratorio interactivo: Segmentación de viajes: ajusta el tiempo de parada que corta un viaje y mira cómo cambian el número de viajes y sus características**
>
> El día simulado de la práctica, con su velocidad segundo a segundo. Mueve el tiempo de parada que corta un viaje, de medio minuto a 15 minutos, y mira cómo cambian los colores de los viajes, la tabla con los minutos, kilómetros y velocidad máxima de cada uno, y el promedio de kilómetros por viaje. Busca los valores donde el número de viajes salta.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html#15-lab-2

Queda la pregunta más incómoda: **¿quién manejaba?** El teléfono del asegurado viaja también cuando él va de pasajero, en taxi o en bus, y esos viajes no son su manejo. Las plataformas usan varias señales: si el teléfono se conectó por Bluetooth al auto o a una baliza pegada al parabrisas, de qué lado del auto se sube la persona (el giro del teléfono al entrar), si el recorrido sigue rutas de transporte público con paradas regulares y, al final, la confirmación del propio cliente en la app. Es un problema de clasificación con su propio modelo y su propia tasa de error, y conviene medirlo: un pasajero de taxi atribuido al asegurado ensucia su puntaje con el estilo de otro.

## Características del viaje: frenadas y aceleraciones bruscas, velocidad, curvas, horario y uso del teléfono

> **Imagínalo así.** Un profesor de manejo no anota cada metro del examen: anota cuántas veces frenaste tarde, si tomaste la curva rápido, si miraste el teléfono. De media hora de recorrido salen cinco o seis marcas que resumen cómo manejas.

Con la señal limpia y cortada, cada viaje se resume en una fila. Las características más usadas en el mercado son pocas y tienen una razón física o de comportamiento detrás:

- **Frenadas y aceleraciones bruscas** (*harsh braking*, *harsh acceleration*): cuántas veces la aceleración filtrada cruzó un umbral (por ejemplo, −3 m/s² para frenar y +3 m/s² para acelerar), por cada 100 km. Una frenada brusca suele ser la consecuencia de ir distraído o demasiado cerca.
- **Velocidad**: la máxima, la media y, sobre todo, la parte del tiempo por encima del límite de la vía, que exige saber el límite de cada calle (otra vez, el mapa).
- **Curvas**: la **aceleración lateral** (*lateral acceleration*), que se calcula con el giroscopio o con la velocidad y el cambio de rumbo. Tomar una curva a 4 m/s² laterales es distinto que tomarla a 2.
- **Horario**: la parte de los kilómetros de noche o en horas punta. No describe cómo manejas, sino cuándo te expones.
- **Uso del teléfono**: minutos con la pantalla encendida y desbloqueada, o con el teléfono en la mano, mientras el auto se mueve. Es de las señales que más se asocian al riesgo y de las que más preocupan en privacidad.
- **Exposición**: kilómetros y horas al volante. Es la variable más vieja de todas: el seguro de **pago por uso** (*pay as you drive*) cobra por kilómetro, y el de **pago según cómo manejas** (*pay how you drive*) suma las demás.

Hay una investigación pública que conviene conocer. En 2017, Mario Wüthrich propuso resumir cada conductor con un mapa de calor de velocidad contra aceleración y agrupar esos mapas con k-means, el agrupamiento del capítulo 09 ([No supervisado](https://aaramirez.github.io/aprendizaje-estadistico/09-no-supervisado.html)), en lugar de elegir umbrales a mano. Es la misma idea de este curso con otra forma de variable: cuando no sabes qué resumen sirve, deja que los datos propongan uno y valídalo después.

## Del viaje al conductor: agregar semanas de viajes en un puntaje estable

> **Imagínalo así.** Una sola partida de ajedrez no dice si alguien juega bien: pudo tener un mal día. El sistema Elo de los ajedrecistas da a cada jugador un número que se mueve poco con cada partida y mucho con cien. Un puntaje de manejo necesita lo mismo: muchos viajes, y que cada uno mueva el número un poco.

El conductor no es un viaje. Para pasar de miles de filas a una por persona se agregan las semanas, como en el capítulo 10 se agregaban las facturas por cliente. Dos cuidados importan más que el modelo:

1. **Sumar antes de dividir.** La tasa de frenadas de un conductor es el total de frenadas sobre el total de kilómetros, no el promedio de las tasas de cada viaje. Si no, un viaje de 600 metros con una frenada (167 por cada 100 km) pesa lo mismo que uno de 40 km.
2. **Encoger a quien tiene pocos datos.** Un conductor con una semana de 150 km tiene una tasa muy ruidosa. La solución clásica, que la actuaría llama **credibilidad** (*credibility*), es mezclar su tasa con la de la cartera, dándole más peso a la suya cuanto más maneja: $\text{tasa} = \dfrac{\text{frenadas} + m \cdot \text{tasa de la cartera}}{\text{km} + m}$, donde $m$ son los kilómetros «de confianza» que se le prestan a la cartera. Es la misma idea que la regularización del capítulo 02: un poco de sesgo a cambio de mucha menos varianza.

Con las características por conductor, Tobías entrena un modelo de conteo: una regresión de Poisson (`PoissonRegressor` en scikit-learn), que predice cuántos siniestros espera tener cada conductor por semestre, con los kilómetros entre las variables. La predicción se pasa a una escala que entienda el cliente: 70 puntos es el conductor promedio y cada 20 puntos menos duplican el riesgo esperado. Un árbol potenciado también serviría; aquí basta un modelo que se pueda explicar al regulador variable por variable, como pedía el capítulo 11 ([Interpretabilidad](https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html)).

### Práctica (en la terminal): Del viaje al conductor y del puntaje al siniestro

Vas a simular un año de semanas de manejo de 10.000 conductores, agregarlas por conductor, entrenar el puntaje con la mitad de la cartera y validarlo en la otra mitad contra los siniestros del semestre siguiente: frecuencia por decil, curva de concentración y estabilidad. Trabaja en `datos-churn` con el entorno activo. Tarda unos diez segundos.

1. Guarda este programa como `puntaje_conductores.py`:

```
"""Capítulo 15: del viaje al conductor y del puntaje al siniestro.

Simula un año de semanas de manejo de 10.000 conductores de la cartera de auto de Seguros
Ejemplo (julio de 2025 a junio de 2026), agrega las semanas en características por conductor,
entrena un puntaje con la mitad de la cartera y lo valida en la otra mitad contra los
siniestros del semestre siguiente. Todo es simulado (semilla 15).
"""
import numpy as np
import pandas as pd
from scipy.stats import spearmanr
from sklearn.linear_model import PoissonRegressor
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

rng = np.random.default_rng(15)
N, SEMANAS = 10_000, 52                       # semanas 0-25: semestre 1; 26-51: semestre 2

# 1. Cada conductor tiene un estilo oculto (z) que el modelo nunca ve
z = rng.normal(0, 1, N)
km_sem = rng.lognormal(np.log(160), 0.5, N)                         # km por semana
frenadas_100 = np.exp(np.log(3.0) + 0.45 * z + rng.normal(0, 0.25, N))
acel_100 = np.exp(np.log(2.5) + 0.35 * z + rng.normal(0, 0.35, N))
noche = np.clip(rng.beta(1.5, 12, N) * np.exp(0.2 * z), 0, 0.9)     # parte de los km de noche
exceso = 1 / (1 + np.exp(-(-3.2 + 0.5 * z + rng.normal(0, 0.5, N))))  # parte del tiempo sobre el límite
telefono = np.exp(np.log(0.8) + 0.35 * z + rng.normal(0, 0.6, N))  # minutos de pantalla por hora

# 2. Las semanas: lo que la app cuenta, con el ruido de cada semana
km = rng.gamma(4, km_sem[:, None] / 4, (N, SEMANAS))
horas = km / 32
sem = pd.DataFrame({
    "conductor": np.repeat(np.arange(N), SEMANAS),
    "semana": np.tile(np.arange(SEMANAS), N),
    "km": km.ravel(),
    "frenadas": rng.poisson(km * frenadas_100[:, None] / 100).ravel(),
    "aceleraciones": rng.poisson(km * acel_100[:, None] / 100).ravel(),
    "km_noche": (km * rng.beta(2, 2 * (1 - noche[:, None]) / noche[:, None] + 1e-9, (N, SEMANAS))).ravel(),
    "min_exceso": rng.poisson(horas * 60 * exceso[:, None]).ravel(),
    "min_telefono": rng.poisson(horas * telefono[:, None]).ravel(),
    "horas": horas.ravel(),
})

# 3. Siniestros de cada semestre: dependen del estilo, de los km y de lo que el teléfono no ve
riesgo = (km_sem / 160) ** 0.6 * np.exp(0.45 * z + 0.15 * np.log(telefono / 0.8) + 2 * noche + rng.normal(0, 0.3, N))
lam = 0.045 * riesgo / riesgo.mean()                                # 4,5 % por semestre en promedio
sin1, sin2 = rng.poisson(lam), rng.poisson(lam)
print(f"Siniestros: semestre 1 {sin1.sum()} ({sin1.mean():.1%}), semestre 2 {sin2.sum()} ({sin2.mean():.1%})")

CREDIB_KM = 100                                                     # km de «credibilidad» de la cartera

def agregar(s, credib=True):
    """De semanas a una fila por conductor. Las tasas se encogen hacia la cartera si hay pocos km."""
    g = s.groupby("conductor").sum()
    m = CREDIB_KM if credib else 0
    base_f, base_a = g.frenadas.sum() / g.km.sum(), g.aceleraciones.sum() / g.km.sum()
    return pd.DataFrame({
        "log_km_semana": np.log(g.km / s.semana.nunique()),
        "log_frenadas_100km": np.log(100 * (g.frenadas + m * base_f) / (g.km + m) + 0.1),
        "log_acel_100km": np.log(100 * (g.aceleraciones + m * base_a) / (g.km + m) + 0.1),
        "pct_noche": g.km_noche / g.km,
        "pct_exceso": g.min_exceso / (g.horas * 60),
        "telefono_min_hora": g.min_telefono / g.horas,
    })

X1 = agregar(sem[sem.semana < 26])
X2 = agregar(sem[sem.semana >= 26])
print(f"Semanas agregadas: {len(sem):,} filas -> {len(X1):,} conductores")

# 4. El puntaje: Poisson con la mitad de la cartera (semestre 1 -> siniestros del semestre 1)
ent = rng.permutation(N) < N // 2
modelo = make_pipeline(StandardScaler(), PoissonRegressor(alpha=1e-4)).fit(X1[ent], sin1[ent])
coef = pd.Series(modelo[-1].coef_, index=X1.columns).round(3)
print("\nCoeficientes (variables estandarizadas):\n" + coef.to_string())

def puntaje(X):
    """De 0 a 100: 70 es el conductor promedio y cada 20 puntos menos duplican el riesgo."""
    rel = modelo.predict(X) / modelo.predict(X1[ent]).mean()
    return np.clip(70 - 20 * np.log2(rel), 0, 100)

p1, p2 = puntaje(X1), puntaje(X2)
pru = ~ent

# 5. Validar contra el semestre siguiente, en conductores que el modelo no vio
dec = pd.qcut(-p1[pru], 10, labels=False) + 1                       # decil 1: el mejor puntaje
tabla = pd.DataFrame({"decil": dec, "puntaje": p1[pru], "siniestros": sin2[pru]}).groupby("decil").agg(
    conductores=("puntaje", "size"), puntaje_medio=("puntaje", "mean"), siniestros=("siniestros", "sum"))
tabla["frecuencia"] = (tabla.siniestros / tabla.conductores).map("{:.1%}".format)
print("\nFrecuencia del semestre 2 por decil del puntaje del semestre 1 (conductores de prueba):")
print(tabla.round(1).to_string())

def gini(score_riesgo, y):
    """Curva de concentración: ordena del más riesgoso al menos riesgoso y acumula siniestros."""
    orden = np.argsort(-score_riesgo, kind="stable")
    x = np.arange(1, len(y) + 1) / len(y)
    c = np.cumsum(y[orden]) / y.sum()
    area = np.trapezoid(np.r_[0, c], np.r_[0, x])
    return 2 * area - 1, c[int(0.2 * len(y)) - 1]

for nombre, s in [("puntaje completo", -p1[pru]), ("solo kilómetros", X1.log_km_semana[pru].to_numpy()),
                  ("al azar", rng.random(pru.sum())), ("riesgo real (oculto)", lam[pru])]:
    g, top = gini(s, sin2[pru])
    print(f"Gini {nombre:22} {g:.3f} · el 20 % peor concentra el {top:.0%} de los siniestros")

# 6. Estabilidad: el mismo conductor en dos semestres
rho = spearmanr(p1, p2).statistic
d1, d2 = pd.qcut(p1, 10, labels=False), pd.qcut(p2, 10, labels=False)

def psi(a, b, bordes):
    pa = np.histogram(a, bordes)[0] / len(a) + 1e-6
    pb = np.histogram(b, bordes)[0] / len(b) + 1e-6
    return float(np.sum((pb - pa) * np.log(pb / pa)))

bordes = np.r_[-1, np.quantile(p1, np.linspace(0.1, 0.9, 9)), 101]
print(f"\nEstabilidad: correlación de rangos entre semestres {rho:.3f}; "
      f"{np.mean(np.abs(d1 - d2) <= 1):.0%} queda a un decil o menos; PSI {psi(p1, p2, bordes):.3f}")
s2 = sem[sem.semana >= 26].copy()
s2["frenadas"] = rng.binomial(s2.frenadas * 2, 0.625)               # versión nueva de la app: cuenta 25 % más
p2b = puntaje(agregar(s2))
print(f"Puntaje medio: semestre 1 {p1.mean():.1f}, semestre 2 {p2.mean():.1f}")
print(f"Si una versión nueva de la app cuenta 25 % más frenadas: puntaje medio {p2b.mean():.1f}, "
      f"PSI {psi(p1, p2b, bordes):.3f}")

# 7. ¿Cuántas semanas hacen falta? Y encoger las tasas de quien maneja poco
print("\nSemanas  correlación con el puntaje de 26 semanas · error de frenadas/100 km (crudo / encogido)")
for k in [1, 2, 4, 8, 13]:
    parte = sem[sem.semana < k]
    r = spearmanr(puntaje(agregar(parte)), p1).statistic
    g = parte.groupby("conductor").sum()
    base = g.frenadas.sum() / g.km.sum()
    cruda = 100 * g.frenadas / g.km
    encogida = 100 * (g.frenadas + CREDIB_KM * base) / (g.km + CREDIB_KM)
    e0, e1 = np.mean((cruda - frenadas_100) ** 2), np.mean((encogida - frenadas_100) ** 2)
    print(f"{k:6}   {r:.3f} · {e0:.2f} / {e1:.2f}")
```

2. Córrelo:

```
# Windows
python puntaje_conductores.py

# macOS y Linux
python3 puntaje_conductores.py
```

**Qué observar:** las 520.000 semanas se vuelven 10.000 filas. Los coeficientes más grandes son los de los kilómetros (0,272) y las frenadas (0,271), seguidos por la noche (0,177) y el exceso de velocidad (0,165). En los 5.000 conductores de prueba, la frecuencia de siniestros del semestre siguiente sube del 0,6 % en el mejor decil al 12,0 % en el peor, aunque no de manera perfecta (el decil 8 baja a 3,8 %: con unos 20 siniestros por decil, el azar se nota). El Gini del puntaje es 0,365, frente a 0,163 de los kilómetros solos, 0,014 al azar y 0,414 del riesgo real que en la vida nunca se conoce. Entre los dos semestres, la correlación de rangos es 0,978 y el PSI, 0,000. Con una sola semana de datos, el puntaje se parece al de 26 semanas solo con 0,778 de correlación; con 4, 0,942. Y encoger la tasa de frenadas hacia la cartera reduce su error a la mitad con una semana (de 3,23 a 1,49). Las cifras pueden cambiar en el tercer decimal con otra versión de NumPy.

¿Cuántas semanas hacen falta? La última tabla de la práctica responde con la simulación: con una semana, el puntaje se parece al definitivo solo con 0,778 de correlación de rangos; con cuatro, 0,942; con ocho, 0,975. Por eso muchas apps no muestran un puntaje hasta que el conductor junta varias semanas o unos cientos de kilómetros, y por eso el descuento se calcula al renovar, no cada día.

## Validar contra siniestros: frecuencia por grupo de puntaje, curva de concentración y estabilidad en el tiempo

> **Imagínalo así.** Un pronóstico del tiempo no se juzga por lo bonito del mapa, sino por si llovió los días que dijo que llovería. Un puntaje de manejo se juzga igual: por si chocaron más los que tenían peor puntaje, en un periodo que el puntaje no vio.

Un puntaje que nadie contrastó con siniestros es una opinión con decimales. La validación tiene tres pruebas, y las tres se hacen con conductores que no entrenaron el modelo y con siniestros **posteriores** al periodo en que se midió el manejo: el puntaje del semestre 1 contra los choques del semestre 2. Es la partición en el tiempo del capítulo 04.

**1. Frecuencia por grupo de puntaje.** Se ordenan los conductores por puntaje, se parten en diez grupos del mismo tamaño (**deciles**, *deciles*) y se calcula la **frecuencia de siniestros** (*claim frequency*) de cada uno: siniestros sobre conductores. Si el puntaje sirve, la frecuencia sube de grupo en grupo. En la práctica sube del 0,6 % al 12,0 %, veinte veces, con un tropiezo en el decil 8. Con 500 conductores y 20 siniestros por grupo, una diferencia de cinco choques es ruido: por eso la tabla se mira entera, no grupo por grupo.

**2. Curva de concentración y Gini.** Se ordenan los conductores del más riesgoso al menos riesgoso y se dibuja, para cada parte de la cartera, qué parte de los siniestros acumula. Es la **curva de Lorenz** (*Lorenz curve*) de los economistas, que mide cómo se concentra el ingreso, usada aquí para los choques. Si el puntaje no sabe nada, la curva es la diagonal: el 20 % de los conductores tiene el 20 % de los siniestros. Si sabe, la curva sube rápido: en la práctica, el 20 % con peor puntaje concentra el 43 %. El **índice de Gini** (*Gini index*) resume la curva en un número: el doble del área entre la curva y la diagonal, de 0 (no ordena nada) a 1 (todos los choques en los primeros). No es el Gini de impureza de los árboles del capítulo 07, aunque lleve el mismo apellido; es pariente del AUC del capítulo 05: cuando los siniestros son raros, como aquí, queda cerca de $2 \times \text{AUC} - 1$.

*Diagrama: **Las tres pruebas del puntaje, con las cifras de la práctica.** A la izquierda, la frecuencia de siniestros del semestre 2 en cada decil del puntaje del semestre 1, del mejor (0,6 %) al peor (12,0 %), con el tropiezo del decil 8. Al centro, las curvas de concentración: la diagonal del azar, los kilómetros solos (Gini 0,163), el puntaje completo (0,365) y el riesgo real oculto (0,414). A la derecha, la estabilidad: correlación de rangos entre semestres, la parte de los conductores que queda a un decil o menos de donde estaba, y el PSI con y sin el cambio de versión de la app.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html#15-diagrama-4))

El Gini se lee por comparación, nunca solo. El puntaje completo (0,365) le gana con holgura a los kilómetros solos (0,163), que es lo que haría un seguro de pago por uso, y queda cerca del riesgo real (0,414), el techo que la simulación permite ver y la vida nunca. Que no llegue al techo es inevitable: parte del riesgo está en cosas que el teléfono no mide.

**3. Estabilidad en el tiempo.** Un conductor no cambia de estilo cada semestre, así que su puntaje tampoco debería. Se miden dos cosas. La primera, si cada persona queda en un lugar parecido: en la práctica, la correlación de rangos entre semestres es 0,978 y el 96 % queda a un decil o menos. La segunda, si la distribución de la cartera se movió, con el **índice de estabilidad poblacional** (PSI, *Population Stability Index*): se parte el puntaje del primer periodo en diez tramos y se compara qué parte de los conductores cae en cada tramo en el segundo. Por convención del mercado, menos de 0,1 se lee como estable y más de 0,25 como un cambio que hay que investigar.

La distribución también se mueve por razones que nada tienen que ver con el manejo. En la práctica, una versión nueva de la app que cuenta un 25 % más de frenadas baja el puntaje medio de 75,3 a 72,1, pero el PSI apenas llega a 0,041. El índice no lo marca como alarma; la serie del puntaje medio semana a semana, sí. Por eso la vigilancia mira las dos cosas, y por eso cada cambio de versión del detector se anota junto a los datos.

> **Laboratorio interactivo: Del puntaje al siniestro: agrupa a mil conductores simulados por puntaje y mira si la frecuencia de siniestros sube de grupo en grupo**
>
> Mil conductores simulados con un año de siniestros. Elige con qué se ordenan (el puntaje completo, solo los kilómetros, solo las frenadas o al azar), en cuántos grupos se parten y cuántos meses de siniestros se observan. Mira las barras de frecuencia, la curva de concentración y el Gini. Con mil conductores hay muchos menos siniestros que en la práctica: fíjate cuánto se mueven las barras.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html#15-lab-3

> **En la práctica.** **Lo que Tobías le llevó al comité.** El comité de producto quería saber si el descuento de la app estaba bien dado. Tobías llevó una página con tres gráficos: la frecuencia por decil, la curva de concentración contra la de los kilómetros solos y la estabilidad entre semestres. Y llevó dos advertencias. La primera: los conductores que instalan la app no son una muestra al azar de la cartera, porque se apuntan los que creen que manejan bien, así que la frecuencia baja del grupo con app no prueba que la app los haga manejar mejor; para eso haría falta un experimento. La segunda: el detector de frenadas es parte del modelo, y una versión nueva de la app puede mover los puntajes sin que nadie maneje distinto. El comité pidió que cada cambio de versión pase por la misma validación antes de publicarse, igual que un modelo nuevo.

> **Un caso real.** En 2019, Montserrat Guillén, Jens Perch Nielsen, Mercedes Ayuso y Ana M. Pérez-Marín publicaron en *Risk Analysis* un estudio con datos de telemática de asegurados de un seguro de pago por uso. Con un modelo de Poisson inflado en ceros, que usa la distancia recorrida en el año como exposición, encontraron que el exceso de velocidad y el manejo urbano aumentan el número esperado de siniestros. Es la misma estructura de este capítulo: kilómetros como exposición, características del manejo como variables y siniestros reales como respuesta.

El uso del puntaje en el precio, del descuento a la tarifa por kilómetro, es tema de [Tarificación y suscripción](https://aaramirez.github.io/tarificacion-y-suscripcion/temario.html) (capítulo 10, «Geografía, telemática y clima»). La telemática dentro del trabajo actuarial, con los seguros paramétricos y los sensores de casas, está en [Ciencia de datos actuariales](https://aaramirez.github.io/actuaria/temario.html) (capítulo 17, «Telemática, IoT y seguros paramétricos»), y lo que el seguro de auto es por dentro, en [Cómo funciona una aseguradora](https://aaramirez.github.io/seguros/temario.html). Qué se puede medir, qué se guarda y con qué consentimiento es [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). La teoría de los filtros, de la media móvil a la función de transferencia, está en [Series de tiempo](https://aaramirez.github.io/mate-series-de-tiempo/temario.html); los sensores por dentro, en [Sistemas embebidos](https://aaramirez.github.io/sistemas-embebidos/temario.html); y vigilar un puntaje en producción, semana a semana, es [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html).

*Diagrama: **Dónde vive cada paso.** En la franja de la izquierda, el teléfono del conductor con la app: el SDK de telemática lee los sensores, detecta el viaje y lo sube comprimido por HTTPS cuando hay Wi-Fi. En la franja central, la plataforma de telemática en la nube: recibe los viajes, los limpia, los ajusta al mapa, detecta los eventos y calcula las características. En la franja de la derecha, los sistemas de la aseguradora: el almacén de datos donde se juntan viajes, pólizas y siniestros, el modelo que calcula el puntaje y el motor de tarificación que aplica el descuento al renovar. A la derecha, la flecha roja de la validación: los siniestros vuelven al modelo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html#15-diagrama-5))

## La idea clave

La señal de un sensor no es un dato listo: es una mezcla de lo que pasó y de todo lo demás. El acelerómetro mide la gravedad y los baches junto con las frenadas, el GPS salta y el teléfono va inclinado. Primero se limpia: se descartan los saltos imposibles, se filtra para quedarse con lo lento (media móvil o paso bajo) y se resta la inclinación. Después se corta en viajes con una regla de tiempo de parada que se fija una vez y se usa siempre, y se decide quién manejaba. Cada viaje se resume en pocas características con sentido físico; las semanas se suman antes de dividir y las tasas de quien maneja poco se encogen hacia la cartera. Y el puntaje se valida como cualquier modelo, con conductores y siniestros que no vio: la frecuencia debe subir de grupo en grupo, la curva de concentración debe despegarse de la diagonal y de los kilómetros solos, y el puntaje debe ser estable mientras nadie cambie su forma de manejar.

## Pruébate

### Pruébate

- **¿Por qué una media móvil de 1 s borra un bache y conserva una frenada?**
  Respuesta: Porque el bache dura unas décimas de segundo y sube y baja: al promediarlo con las muestras vecinas casi se anula. La frenada dura uno o dos segundos en la misma dirección, así que el promedio la conserva.
- **Un teléfono inclinado 12° hacia adelante, ¿cómo afecta a la cuenta de frenadas y cómo se corrige?**
  Respuesta: Agrega unos 2 m/s² constantes en el eje «adelante», y una frenada de −4 m/s² se lee como −2 m/s², por debajo del umbral. Se corrige restando lo que el teléfono mide en las paradas, o con la aceleración lineal y la rotación a los ejes del auto.
- **Con un corte de 1 minuto, un tramo de 4 km con una frenada da 25 frenadas cada 100 km. ¿Qué cambia con un corte de 5 minutos y qué enseña?**
  Respuesta: Ese tramo queda dentro de un viaje de casi 16 km con dos frenadas, y la tasa baja a 12,7. Enseña que la regla de corte cambia las características: hay que fijarla y usarla igual para todos.
- **¿Por qué la tasa de frenadas de un conductor se calcula sumando frenadas y kilómetros antes de dividir?**
  Respuesta: Porque el promedio de las tasas de cada viaje le da el mismo peso a un viaje de 600 m que a uno de 40 km, y los viajes cortos tienen tasas extremas por azar.
- **Un puntaje tiene Gini 0,36 y los kilómetros solos, 0,16. ¿Qué significa cada número?**
  Respuesta: Ordenando por el puntaje, los siniestros se concentran mucho más en los primeros conductores que ordenando solo por kilómetros. El Gini es el doble del área entre la curva de concentración y la diagonal: 0 si no ordena nada.
- **¿Por qué el puntaje del semestre 1 se valida con los siniestros del semestre 2 y en conductores que no entrenaron el modelo?**
  Respuesta: Para medir lo que se va a usar: predecir siniestros futuros de conductores nuevos. Validar con los mismos conductores y el mismo periodo infla el resultado, como cualquier fuga.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de muestreo de Nyquist y Shannon, y qué frecuencia mínima haría falta para no perder un bache que dura 0,1 s?
   Pista: busca «Nyquist frequency aliasing».
2. ¿Cómo funciona un filtro de Kalman y por qué se usa para fusionar el GPS con el acelerómetro?
   Pista: busca «Kalman filter GPS IMU sensor fusion».
3. ¿Cómo mide un receptor GPS la velocidad con el efecto Doppler, sin restar posiciones?
4. ¿Qué son los cuaterniones y por qué se prefieren a los ángulos de Euler para describir la orientación de un teléfono?
   Pista: busca «gimbal lock».
5. ¿Qué es la selección adversa y cómo afecta a un seguro donde los clientes eligen si instalan la app de manejo?
   Pista: busca «adverse selection usage-based insurance».

## Para saber más

### Para saber más

- [Android: Motion sensors](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion) · acelerómetro, giroscopio, gravedad y aceleración lineal, en inglés
- [Apple: Core Motion](https://developer.apple.com/documentation/coremotion) · el marco de iOS para los sensores de movimiento, en inglés
- [SciPy: scipy.signal.butter](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.butter.html) · cómo se diseña el filtro paso bajo de la práctica, en inglés
- [GPS Accuracy](https://archive.gps.gov/systems/gps/performance/accuracy/) · la precisión del GPS y de los teléfonos, del gobierno de Estados Unidos (archivo), en inglés
- [The use of telematics devices to improve automobile insurance rates](https://openaccess.city.ac.uk/id/eprint/20226/) · el artículo de Guillén, Nielsen, Ayuso y Pérez-Marín (2019), versión aceptada de acceso abierto, en inglés
- [Covariate selection from telematics car driving data](https://doi.org/10.1007/s13385-017-0149-z) · el artículo de Wüthrich (2017) con los mapas de velocidad y aceleración, en inglés
