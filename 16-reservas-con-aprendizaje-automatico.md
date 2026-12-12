---
titulo: "Reservas siniestro a siniestro con aprendizaje automático"
curso: "Aprendizaje automático"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Reservas siniestro a siniestro con aprendizaje automático

*Una aseguradora debe hoy lo que pagará mañana por los choques que ya ocurrieron. El triángulo de desarrollo lo estima con totales; un modelo puede mirar cada siniestro abierto, con su cobertura, sus pagos y la reserva de su ajustador. Este capítulo arma ese modelo para la cartera de auto de una aseguradora ficticia: el costo final con árboles potenciados validados en el tiempo, el tiempo de cierre con análisis de supervivencia y la comparación honesta con el chain ladder.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html.

El último capítulo del curso junta casi todo lo anterior. La validación en el tiempo del [capítulo 04](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html) decide cómo se entrena; el costo de equivocarse por arriba o por abajo, del [capítulo 05](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html), decide qué se mide; los árboles potenciados del [capítulo 07](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html) hacen la predicción; las explicaciones del [capítulo 11](https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html) la vuelven presentable, y la línea base del [capítulo 12](https://aaramirez.github.io/aprendizaje-estadistico/12-patrones-de-modelos.html) es aquí un método actuarial clásico que hay que respetar.

Tobías Olivares, científico de datos del área actuarial de Seguros Ejemplo, una aseguradora mediana de la región, ya conoce la cartera de auto por la telemática del [capítulo 15](https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html). Ahora el actuario a cargo de las reservas le hace otra pregunta: al 31 de diciembre de 2023, ¿cuánto falta pagar por los siniestros que ya ocurrieron? El triángulo da una cifra; la suma de lo que dicen los ajustadores da otra; y desde 2022 la cartera crece con flotas de reparto que chocan con lesionados. Todos los datos del capítulo son simulados, con semilla fija, y por eso tienen algo que ningún dato real tiene: el simulador sabe qué se pagó después del corte, y se puede comprobar quién acertó.

*Diagrama: **Los mismos siniestros, dos maneras de mirarlos.** En el centro, los siniestros abiertos al corte, cada uno con su cobertura, su edad, lo pagado y la reserva del ajustador. A la izquierda, en rojo, el triángulo los suma por año de ocurrencia y año de desarrollo y proyecta las celdas punteadas con factores: robusto, pero ciego a quién es quién. A la derecha, en morado, el modelo caso a caso predice cuánto falta pagar en cada uno y suma. Abajo, la idea del capítulo: cuando las dos cifras se separan, la diferencia dice dónde mirar.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html#16-diagrama-1))

## Del triángulo al modelo individual: qué se pierde al sumar

> **Imagínalo así.** Una familia guarda en un cajón los sobres de las cuentas pendientes: la del dentista, la del taller, la cuota del colegio. Para saber cuánto debe, puede mirar el total de cada mes del año pasado y suponer que este año será parecido. O puede abrir cada sobre y leer cuánto dice. Lo primero es rápido y casi siempre funciona; lo segundo cuesta más, pero se da cuenta si este año apareció un sobre distinto, como el de una cirugía.

Cuando alguien choca, la aseguradora no paga en el acto: recibe el **aviso** (*notice of loss*), abre un expediente, un **ajustador** (*claims adjuster*) estima el daño y los pagos llegan semanas, meses o años después. Mientras tanto, la deuda existe y se registra como **reserva de siniestros** (*claims reserve*), el dinero que se separa hoy para pagar mañana. Tiene dos partes:

- La de los siniestros **avisados y no liquidados**, o **RBNS** (*reported but not settled*): la aseguradora sabe que existen, pero aún no terminó de pagarlos.
- La de los **ocurridos y no avisados**, o **IBNR** (*incurred but not reported*): el choque ya pasó, pero nadie llamó todavía. Un lesionado puede presentar su reclamo meses después del accidente.

*Diagrama: **La vida de un siniestro frente a la fecha de corte.** El tiempo corre hacia la derecha y la línea roja vertical es el corte del 31 de diciembre de 2023. A se cerró antes del corte: no hay nada que reservar. B se avisó y sigue abierto: tiene un pago y varias revisiones de reserva (R), y sus pagos futuros, punteados, son la reserva RBNS. C ocurrió antes del corte, pero el aviso llega después: es el IBNR. D ocurre después y no es deuda todavía. A la derecha, qué se hace con cada uno.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html#16-diagrama-2))

La herramienta clásica para estimar las dos partes juntas es el **triángulo de desarrollo** (*loss development triangle*): una tabla con los años de ocurrencia en las filas, los años transcurridos desde la ocurrencia en las columnas y, en cada celda, lo pagado acumulado. El **chain ladder** (método de la escalera) calcula cuánto crece en promedio cada columna respecto de la anterior, los **factores de desarrollo** (*development factors*), y los usa para completar la parte de abajo del triángulo. Su teoría, sus supuestos y cuánto puede equivocarse, con el modelo de Mack y el *bootstrap*, están en [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html), cap. 10 «Reservas estocásticas: triángulos, *chain ladder*, Mack y *bootstrap*». Aquí solo se usa para contrastar.

El triángulo tiene virtudes enormes: cabe en 21 números, no depende de la opinión de nadie y estima el IBNR sin saber nada de los siniestros que faltan. Pero al sumar se pierde quién es quién. Si un año trae más lesiones, que se pagan mucho más despacio que un parabrisas, el triángulo le aplica el ritmo de pago de los años viejos. Mirar cada caso recupera lo que la suma borra: la cobertura, el abogado, la reserva que el ajustador revisó la semana pasada.

### Práctica (en la terminal): Simula la cartera de auto y calcula su chain ladder

Vas a generar los siniestros de Seguros Ejemplo de 2018 a 2023, con sus pagos y las revisiones de reserva de cada ajustador, armar el triángulo al 31 de diciembre de 2023 y compararlo con lo que de verdad se pagó después. Entra a `datos-churn`, activa el entorno e instala `lifelines`, que se usa más adelante, y `chainladder`, el paquete de reservas de la comunidad actuarial, que aquí solo confirma la cuenta y puede tardar unos minutos en instalarse.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate
pip install lifelines chainladder

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
pip install lifelines chainladder
```

1. Guarda este programa como `siniestros.py`. Es el simulador de todo el capítulo: cada siniestro tiene su fecha de ocurrencia, aviso y cierre, sus pagos parciales y las revisiones de reserva de su ajustador. La función `foto` corta la historia en una fecha y devuelve solo lo que se sabía ese día.

```
"""Capítulo 16: la cartera de auto de Seguros Ejemplo, simulada siniestro a siniestro (semilla 42).

python siniestros.py      escribe datos/siniestros.csv y datos/movimientos.csv
from siniestros import foto, triangulo   para cortar la historia en cualquier fecha
"""
from pathlib import Path

import numpy as np
import pandas as pd

INICIO = pd.Timestamp("2018-01-01")
COBERTURAS = {  # mediana del costo (US$), dispersión, aviso medio (días), cierre medio (días), pagos máx.
    "daños propios":     (1400, 0.8,   6,  60, 2),
    "daños a terceros":  (1800, 0.9,  15, 120, 3),
    "robo":              (9000, 0.5,   2,  90, 1),
    "lesiones":          (6000, 1.0,  45, 420, 8),
}

def simular(semilla=42):
    rng = np.random.default_rng(semilla)
    sin, mov = [], []
    sid = 0
    for anio in range(2018, 2024):
        n = int(2400 * 1.05 ** (anio - 2018))
        p_les = 0.10 if anio < 2022 else (0.14 if anio == 2022 else 0.18)   # flotas de reparto desde 2022
        p = np.array([0.56, 0.26, 0.08, 0.0]) * (1 - p_les) / 0.90
        p[3] = p_les
        p = p / p.sum()
        dias_anio = (pd.Timestamp(f"{anio + 1}-01-01") - pd.Timestamp(f"{anio}-01-01")).days
        base = (pd.Timestamp(f"{anio}-01-01") - INICIO).days
        for _ in range(n):
            sid += 1
            cob = rng.choice(list(COBERTURAS), p=p)
            med, disp, aviso_m, cierre_m, pmax = COBERTURAS[cob]
            ocurre = base + int(rng.integers(dias_anio))
            region = rng.choice(["Norte", "Centro", "Sur"], p=[0.3, 0.45, 0.25])
            edad = int(np.clip(rng.normal(41, 12), 18, 80))
            abogado = cob == "lesiones" and rng.random() < 0.35
            costo = med * np.exp(disp * rng.normal()) * (2.0 if abogado else 1.0) * (1.04 ** (anio - 2018))
            costo *= 1.25 if edad < 25 else 1.0
            if cob in ("daños propios", "daños a terceros") and rng.random() < 0.08:
                costo = 0.0                                   # rechazado: se cierra sin pago
            aviso_medio = aviso_m * (7 if (cob == "lesiones" and rng.random() < 0.10) else 1)
            aviso = ocurre + int(rng.exponential(aviso_medio))
            escala = cierre_m * (2.2 if abogado else 1.0) * (max(costo, 1) / med) ** 0.25
            dura = max(3, int(escala * rng.gamma(2.0, 0.5)))
            cierre = aviso + dura
            f_abog = aviso + int(rng.uniform(0.1, 0.5) * dura) if abogado else -1
            # pagos parciales entre el aviso y el cierre; el último, al cerrar
            k = 0 if costo == 0 else int(rng.integers(1, pmax + 1))
            fechas = np.sort(rng.integers(aviso + 1, cierre + 1, size=k)) if k else np.array([], int)
            if k:
                fechas[-1] = cierre
                partes = rng.dirichlet(np.ones(k)) * costo
            # reserva del ajustador: revisada al avisar, con cada pago y cada 90 días
            revis = sorted(set([aviso] + list(fechas[:-1] if k else []) + list(range(aviso + 90, cierre, 90))))
            pagado, j = 0.0, 0
            sesgo = -0.35 if cob == "lesiones" else 0.10
            for f in revis:
                while j < k and fechas[j] <= f:
                    pagado += partes[j]; j += 1
                frac = (f - aviso) / dura
                falta = max(costo - pagado, 0)
                if falta == 0 and f == aviso:
                    falta = med * 0.6                              # el rechazo todavía no se sabe
                if f == aviso:
                    res = med * (1.0 if cob != "lesiones" else 0.8)  # reserva inicial por tabla
                else:
                    if abogado and f >= f_abog:
                        sesgo_f = 0.0
                    else:
                        sesgo_f = sesgo * (1 - frac)
                    res = falta * np.exp(sesgo_f + (0.6 * (1 - frac) + 0.15) * rng.normal())
                mov.append((sid, f, "reserva", round(res, 2)))
            for f, m in zip(fechas, partes if k else []):
                mov.append((sid, int(f), "pago", round(m, 2)))
            mov.append((sid, cierre, "cierre", 0.0))
            sin.append((sid, cob, region, edad, ocurre, aviso, cierre, f_abog, round(costo, 2)))
    s = pd.DataFrame(sin, columns=["siniestro_id", "cobertura", "region", "edad_conductor", "ocurre",
                                   "aviso", "cierre", "abogado_dia", "costo_final"])
    m = pd.DataFrame(mov, columns=["siniestro_id", "dia", "tipo", "monto"])
    return s, m

def a_fecha(d):
    return INICIO + pd.to_timedelta(d, unit="D")

def foto(sin, mov, corte):
    """Lo que se sabía de cada siniestro avisado el día `corte` (un Timestamp). Nada posterior entra."""
    c = (pd.Timestamp(corte) - INICIO).days
    s = sin[sin.aviso <= c].copy()
    m = mov[mov.dia <= c]
    pag = m[m.tipo == "pago"].groupby("siniestro_id").monto.agg(["sum", "count"])
    s["pagado"] = s.siniestro_id.map(pag["sum"]).fillna(0.0)
    s["n_pagos"] = s.siniestro_id.map(pag["count"]).fillna(0).astype(int)
    res = m[m.tipo == "reserva"].sort_values("dia").groupby("siniestro_id").monto.last()
    ult = m.groupby("siniestro_id").dia.max()
    s["abierto"] = s.cierre > c
    s["reserva_ajustador"] = np.where(s.abierto, s.siniestro_id.map(res).fillna(0.0), 0.0)
    s["edad_dias"] = c - s.ocurre
    s["retraso_aviso"] = s.aviso - s.ocurre
    s["dias_sin_movimiento"] = c - s.siniestro_id.map(ult)
    s["abogado"] = ((s.abogado_dia >= 0) & (s.abogado_dia <= c)).astype(int)
    s["anio_ocurrencia"] = a_fecha(s.ocurre).dt.year
    return s

def triangulo(sin, mov, corte, tipo="pago"):
    """Triángulo acumulado por año de ocurrencia y año de desarrollo (12, 24, … meses) al `corte`."""
    c = (pd.Timestamp(corte) - INICIO).days
    m = mov[(mov.tipo == tipo) & (mov.dia <= c)].merge(sin[["siniestro_id", "ocurre"]], on="siniestro_id")
    m["anio"] = a_fecha(m.ocurre).dt.year
    m["desarrollo"] = (a_fecha(m.dia).dt.year - m.anio + 1) * 12
    t = m.pivot_table(index="anio", columns="desarrollo", values="monto", aggfunc="sum").fillna(0).cumsum(axis=1)
    ultimo = pd.Timestamp(corte).year
    for a in t.index:
        t.loc[a, [d for d in t.columns if a + d // 12 - 1 > ultimo]] = np.nan
    return t

if __name__ == "__main__":
    sin, mov = simular()
    Path("datos").mkdir(exist_ok=True)
    s = sin.copy()
    for col in ["ocurre", "aviso", "cierre"]:
        s[col] = a_fecha(s[col]).dt.date
    s["abogado_dia"] = np.where(sin.abogado_dia >= 0, a_fecha(sin.abogado_dia.clip(lower=0)).dt.date, None)
    s.rename(columns={"abogado_dia": "abogado_fecha"}).to_csv("datos/siniestros.csv", index=False)
    mov.assign(fecha=a_fecha(mov.dia).dt.date).drop(columns="dia").to_csv("datos/movimientos.csv", index=False)
    print(f"{len(sin):,} siniestros y {len(mov):,} movimientos de 2018 a 2023 (datos/siniestros.csv y movimientos.csv)")
    anio = a_fecha(sin.ocurre).dt.year
    print("\nSiniestros por año y parte que son lesiones:")
    print(pd.DataFrame({"siniestros": sin.groupby(anio).size(),
                        "% lesiones": (sin.cobertura == "lesiones").groupby(anio).mean().mul(100).round(1)}).to_string())
    f = foto(sin, mov, "2023-12-31")
    uno = f[(f.cobertura == "lesiones") & f.abierto & (f.abogado == 1) & (f.edad_dias < 700)].iloc[0]
    print(f"\nLo que se sabe al 31-12-2023 del siniestro {uno.siniestro_id} ({uno.cobertura}):")
    print(uno[["region", "edad_conductor", "edad_dias", "retraso_aviso", "pagado", "n_pagos",
               "reserva_ajustador", "dias_sin_movimiento", "abogado"]].to_string())
```

2. Guarda este otro como `triangulo.py`:

```
"""Capítulo 16: el triángulo de pagos de Seguros Ejemplo al 31-12-2023 y su chain ladder."""
import pandas as pd

from siniestros import INICIO, foto, simular, triangulo

CORTE = pd.Timestamp("2023-12-31")
sin, mov = simular()
tri = triangulo(sin, mov, CORTE)
pd.set_option("display.width", 120)
print("Pagos acumulados (miles de US$) por año de ocurrencia y meses de desarrollo:")
print((tri / 1000).round(0).to_string())

# Chain ladder a mano: factores ponderados por volumen, columna contra columna
cols = list(tri.columns)
factores = {}
for a, b in zip(cols[:-1], cols[1:]):
    filas = tri[b].notna()
    factores[b] = tri.loc[filas, b].sum() / tri.loc[filas, a].sum()
print("\nFactores de desarrollo:", " ".join(f"{b - 12}→{b}: {f:.3f}" for b, f in factores.items()))

ultimo = tri.ffill(axis=1).iloc[:, -1]
proy = tri.copy()
for a, b in zip(cols[:-1], cols[1:]):
    proy[b] = proy[b].fillna(proy[a] * factores[b])
reserva_cl = proy.iloc[:, -1] - ultimo

# Lo que dicen los ajustadores y lo que de verdad faltaba pagar (el simulador conoce el futuro)
f = foto(sin, mov, CORTE)
c = (CORTE - INICIO).days
fut = mov[(mov.tipo == "pago") & (mov.dia > c)].merge(sin[["siniestro_id", "ocurre"]], on="siniestro_id")
fut = fut[fut.ocurre <= c]
fut["anio"] = (INICIO + pd.to_timedelta(fut.ocurre, unit="D")).dt.year
tabla = pd.DataFrame({
    "pagado": ultimo,
    "reserva ajustadores": f.groupby("anio_ocurrencia").reserva_ajustador.sum(),
    "chain ladder": reserva_cl,
    "lo que se pagó después": fut.groupby("anio").monto.sum(),
}).fillna(0)
tabla.loc["total"] = tabla.sum()
print("\nReservas al corte (miles de US$):")
print((tabla / 1000).round(0).to_string())
print(f"\nSiniestros abiertos al corte: {int(f.abierto.sum()):,} de {len(f):,} avisados; "
      f"ocurridos y todavía sin avisar: {int(((sin.ocurre <= c) & (sin.aviso > c)).sum())}")

# La misma cuenta con el paquete chainladder (opcional): debe dar la misma reserva
try:
    import chainladder as cl
    largo = tri.stack().rename("pagado").reset_index()
    largo["origen"] = largo.anio.astype(str) + "-01-01"
    largo["valoracion"] = (largo.anio + largo.desarrollo // 12 - 1).astype(str) + "-12-31"
    t = cl.Triangle(largo, origin="origen", development="valoracion", columns="pagado", cumulative=True)
    print(f"Con chainladder: reserva US$ {float(cl.Chainladder().fit(t).ibnr_.sum()) / 1e3:,.0f} mil")
except ImportError:
    print("(chainladder no está instalado: se omite la comprobación)")
```

3. Córrelos:

```
# Windows
python siniestros.py
python triangulo.py

# macOS y Linux
python3 siniestros.py
python3 triangulo.py
```

**Qué observar:** el simulador crea 16.324 siniestros, de 2.400 en 2018 a 3.063 en 2023, y las lesiones pasan de cerca del 10 % a 14,4 % en 2022 y 18,1 % en 2023. En el triángulo, el factor de 12 a 24 meses es 1,525: casi todo lo de un año se paga en sus dos primeros años. Al corte hay 1.257 siniestros abiertos y 142 ocurridos que nadie avisó. El chain ladder reserva US$ 9,147 millones, la suma de los ajustadores US$ 10,340 millones (sin IBNR) y lo que de verdad se pagó después fue US$ 14,645 millones. El paquete `chainladder` da la misma reserva que la cuenta a mano. La mayor diferencia está en 2023: el triángulo reserva 6,43 millones y faltaban 9,63.

## Las características de cada siniestro abierto

> **Imagínalo así.** Un médico que recibe a un paciente no adivina con el promedio de la sala de espera: mira su ficha. Edad, motivo de la consulta, cuánto tiempo lleva enfermo, qué tratamientos ya recibió, qué dijo el último especialista. Con esa ficha predice mejor cuánto tardará en recuperarse que con cualquier promedio.

La ficha de un siniestro abierto se arma con lo que el sistema de siniestros ya registra. En la cartera de Seguros Ejemplo son diez **características** (*features*):

- **Cobertura** (*coverage*): daños propios, daños a terceros, robo o lesiones. Es la variable que más pesa, porque cada cobertura tiene su costo típico y su ritmo de pago. En otras carteras se agrega el **ramo** (*line of business*): auto, hogar, salud.
- **Región** y **edad del conductor**, los datos de la póliza.
- **Edad del caso** (*claim age*): días desde la ocurrencia hasta el corte. Un siniestro de lesiones de dos años no se parece a uno de dos semanas.
- **Retraso del aviso** (*reporting delay*): días entre la ocurrencia y el aviso. Un aviso tardío suele anunciar un reclamo complicado.
- **Lo pagado hasta hoy** y **el número de pagos**.
- **La reserva del ajustador** (*case reserve*): su estimación de lo que falta. Es la variable más informativa y la más delicada, porque trae el criterio, y los sesgos, de una persona.
- **Días sin movimiento** y si ya hay un **abogado** en el caso.

Todas se calculan con una **foto** (*snapshot*) de la cartera en una fecha: lo que se sabía ese día y nada más. Es la regla de las fugas de datos del [capítulo 04](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html) y del pipeline del [capítulo 10](https://aaramirez.github.io/aprendizaje-estadistico/10-variables-y-pipelines.html), con una trampa propia de las reservas: un siniestro tiene muchas versiones de cada dato. La reserva del ajustador cambia cada pocos meses; si la foto del 31 de diciembre de 2021 usa la reserva que el ajustador escribió en marzo de 2022, el modelo está leyendo el futuro. Por eso la función `foto` filtra los movimientos por fecha antes de calcular cualquier cosa.

Un ejemplo es el siniestro 10351, una lesión en la región Sur con un conductor de 29 años: ocurrió el 23 de marzo de 2022, se avisó 63 días después y al corte tenía 648 días, un pago de US$ 5.189,80, un abogado desde abril de 2023 y una reserva de US$ 2.547,62. El simulador sabe cómo termina: un último pago de US$ 2.525,51 en junio de 2024. Aquí el ajustador acertó casi al dólar; en otros casos, no.

## Predecir el costo final: el objetivo, las colas largas y la validación en el tiempo

> **Imagínalo así.** Para saber si un pronosticador del tiempo es bueno, no le preguntas qué habría dicho ayer con el diario de hoy en la mano: le pides el pronóstico del lunes el domingo y esperas al lunes. Si te muestra que acertó el pasado sabiendo lo que pasó, no te dijo nada.

**El objetivo.** El modelo podría predecir el **costo final** (*ultimate cost*) del siniestro, pero lo que importa para la reserva es lo que **falta pagar** (*outstanding amount*): costo final menos lo ya pagado. Tobías predice lo segundo, que además vale cero para los casos que se cerrarán sin otro pago, como un reclamo rechazado.

**Las colas largas.** El costo de los siniestros tiene una **cola larga** (*long tail*): la mayoría son chicos y unos pocos son enormes. En la cartera simulada, la mediana de una lesión está cerca de US$ 8.600 y la más cara pasa de US$ 260.000. Con un error cuadrático, como el de la regresión del [capítulo 02](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html), los pocos casos grandes dominan el aprendizaje. Hay tres salidas habituales:

- **Transformar el objetivo con un logaritmo.** Doma la cola, pero al volver a la escala original la suma de las predicciones queda corta: el promedio de los logaritmos no es el logaritmo del promedio. Para una reserva, que es una suma, ese sesgo es grave.
- **Usar una pérdida pensada para montos positivos y asimétricos**, como la de **Poisson**, la **gamma** o la de **Tweedie** (*Tweedie loss*). Estas pérdidas mantienen la escala original, de modo que la suma de las predicciones tiende a cuadrar con la suma real. El `HistGradientBoostingRegressor` de scikit-learn acepta `loss="poisson"` y `loss="gamma"`; XGBoost y LightGBM aceptan además Tweedie.
- **Predecir cuantiles** (*quantile regression*) además del valor esperado, para saber cuánto podría costar un caso en un mal escenario.

**La validación en el tiempo.** La partición al azar del capítulo 04 aquí es una trampa: mezclaría fotos de 2023 en el entrenamiento de un modelo que se evalúa en 2021. Tobías arma una foto por cada 31 de diciembre. Cada foto tiene los siniestros abiertos ese día, con sus características de ese día, y como objetivo lo que faltaba pagar según lo que se sabe hoy, al 31 de diciembre de 2023: si el caso ya cerró, su costo final; si sigue abierto, lo pagado más la reserva actual, que es el mejor dato disponible.

*Diagrama: **Validación en el tiempo con fotos de la cartera.** Arriba, el calendario con una foto cada 31 de diciembre. Primera fila: el modelo aprende con las fotos de 2019 y 2020 y se mide con la de 2021, que no vio; el recuadro trae las cifras de esa prueba. Segunda fila: el modelo final aprende con las tres fotos y se aplica a los 1.257 abiertos del 31 de diciembre de 2023. Abajo, de dónde sale el objetivo de cada foto y por qué trae adentro el sesgo del ajustador cuando el caso todavía no cerró.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html#16-diagrama-3))

### Práctica (en la terminal): Entrena el modelo caso a caso y compáralo con el chain ladder

Vas a entrenar un boosting que predice cuánto falta pagar en cada siniestro abierto, validarlo con la foto de 2021, aplicarlo al corte de 2023, sumarle el IBNR y compararlo con el chain ladder y con lo que de verdad se pagó. Sigue en `datos-churn`, con `siniestros.py` en la misma carpeta y el entorno activo.

1. Guarda este programa como `caso_a_caso.py`:

```
"""Capítulo 16: reserva siniestro a siniestro con árboles potenciados, validada en el tiempo."""
import numpy as np
import pandas as pd
from sklearn.ensemble import HistGradientBoostingRegressor

from siniestros import INICIO, foto, simular, triangulo

CORTE = pd.Timestamp("2023-12-31")
c = (CORTE - INICIO).days
sin, mov = simular()
hoy = foto(sin, mov, CORTE)                       # lo único que se sabe del futuro de las fotos viejas
sabido = hoy.set_index("siniestro_id")
costo_sabido = np.where(sabido.abierto, sabido.pagado + sabido.reserva_ajustador, sabido.costo_final)
costo_sabido = pd.Series(costo_sabido, index=sabido.index)

VARS = ["cobertura", "region", "edad_conductor", "edad_dias", "retraso_aviso", "pagado", "n_pagos",
        "reserva_ajustador", "dias_sin_movimiento", "abogado"]

def abiertos(fecha):
    f = foto(sin, mov, fecha)
    f = f[f.abierto].copy()
    f["falta"] = (f.siniestro_id.map(costo_sabido) - f.pagado).clip(lower=0)  # objetivo: lo que faltaba pagar
    for col in ["cobertura", "region"]:
        f[col] = f[col].astype("category")
    return f

def modelo():
    return HistGradientBoostingRegressor(loss="poisson", learning_rate=0.05, max_iter=300,
                                         max_leaf_nodes=15, min_samples_leaf=40,
                                         categorical_features="from_dtype", random_state=42)

# 1. Validación en el tiempo: entrena con las fotos de 2019 y 2020, mide con la de 2021
ent = pd.concat([abiertos("2019-12-31"), abiertos("2020-12-31")])
val = abiertos("2021-12-31")
m = modelo().fit(ent[VARS], ent.falta)
val["pred"] = m.predict(val[VARS])
print(f"Validación (foto del 31-12-2021, {len(val)} abiertos): faltaba pagar US$ {val.falta.sum() / 1e6:.2f} M")
print(f"  ajustadores dicen US$ {val.reserva_ajustador.sum() / 1e6:.2f} M · modelo dice US$ {val.pred.sum() / 1e6:.2f} M")
print(f"  error medio por siniestro: ajustadores US$ {(val.reserva_ajustador - val.falta).abs().mean():,.0f} · "
      f"modelo US$ {(val.pred - val.falta).abs().mean():,.0f}")
print(val.groupby("cobertura", observed=True)[["falta", "reserva_ajustador", "pred"]].sum().div(1e3).round(0))

# 2. Modelo final con las tres fotos, aplicado a los abiertos del 31-12-2023
ent = pd.concat([abiertos("2019-12-31"), abiertos("2020-12-31"), abiertos("2021-12-31")])
m = modelo().fit(ent[VARS], ent.falta)
hoy_ab = hoy[hoy.abierto].copy()
for col in ["cobertura", "region"]:
    hoy_ab[col] = hoy_ab[col].astype(pd.CategoricalDtype(ent[col].cat.categories))
hoy_ab["pred"] = m.predict(hoy_ab[VARS])

# 3. Los no avisados (IBNR): cuántos faltan por mes de ocurrencia y cuánto cuesta uno avisado tarde
hist = sin[(sin.ocurre < (pd.Timestamp("2021-01-01") - INICIO).days)].copy()
hist["retraso"] = hist.aviso - hist.ocurre
hist["costo"] = hist.siniestro_id.map(costo_sabido)
ibnr = {2022: 0.0, 2023: 0.0}
for cob, h in hist.groupby("cobertura"):          # por cobertura: así el IBNR también ve la mezcla nueva
    for d in range(0, 730, 30):                   # ocurridos hace d a d+30 días
        av = ((hoy.cobertura == cob) & (hoy.ocurre > c - d - 30) & (hoy.ocurre <= c - d)).sum()
        tarde = h[h.retraso > d + 15]
        if len(tarde):
            s = len(tarde) / len(h)
            ibnr[2023 if d < 365 else 2022] += av * s / (1 - s) * tarde.costo.mean()
print(f"\nIBNR estimado: US$ {sum(ibnr.values()) / 1e6:.2f} M")

# 4. Chain ladder sobre el mismo corte, en un solo triángulo y en dos (lesiones y el resto)
def chain_ladder(tri):
    cols, proy = list(tri.columns), tri.copy()
    for a, b in zip(cols[:-1], cols[1:]):
        fil = tri[b].notna()
        proy[b] = proy[b].fillna(proy[a] * tri.loc[fil, b].sum() / tri.loc[fil, a].sum())
    return proy.iloc[:, -1] - tri.ffill(axis=1).iloc[:, -1]

les = sin.cobertura == "lesiones"
por_cob = sum(chain_ladder(triangulo(sin[g], mov[mov.siniestro_id.isin(sin[g].siniestro_id)], CORTE))
              for g in (les, ~les))

# 5. Lo que de verdad se pagó después del corte (el simulador conoce el futuro)
fut = mov[(mov.tipo == "pago") & (mov.dia > c)].merge(sin[["siniestro_id", "ocurre", "cobertura"]], on="siniestro_id")
fut = fut[fut.ocurre <= c]
fut["anio"] = (INICIO + pd.to_timedelta(fut.ocurre, unit="D")).dt.year
t = pd.DataFrame({"chain ladder": chain_ladder(triangulo(sin, mov, CORTE)),
                  "ajustadores": hoy.groupby("anio_ocurrencia").reserva_ajustador.sum(),
                  "caso a caso": hoy_ab.groupby("anio_ocurrencia").pred.sum().add(pd.Series(ibnr), fill_value=0),
                  "CL por cobertura": por_cob,
                  "real": fut.groupby("anio").monto.sum()}).fillna(0)
t.loc["total"] = t.sum()
print("\nReserva al 31-12-2023 (miles de US$; el caso a caso incluye el IBNR):")
print((t / 1e3).round(0).to_string())
rbns = fut[fut.siniestro_id.isin(hoy_ab.siniestro_id)].groupby("cobertura").monto.sum()
print("\nSolo los abiertos avisados, por cobertura (miles de US$):")
print(pd.DataFrame({"ajustadores": hoy_ab.groupby("cobertura", observed=True).reserva_ajustador.sum(),
                    "caso a caso": hoy_ab.groupby("cobertura", observed=True).pred.sum(),
                    "real": rbns}).div(1e3).round(0).to_string())
```

2. Córrelo (tarda menos de un minuto):

```
# Windows
python caso_a_caso.py

# macOS y Linux
python3 caso_a_caso.py
```

**Qué observar:** en la foto de 2021, con 915 siniestros abiertos, faltaban US$ 6,65 millones; los ajustadores decían 6,15 y el modelo 6,37. El error medio por siniestro baja de US$ 3.679 con la reserva del ajustador a US$ 3.321 con el modelo, sobre todo porque corrige la tendencia de los ajustadores a quedarse cortos en daños propios. Al corte de 2023, el modelo suma US$ 11,0 millones para los abiertos y el IBNR estimado agrega 1,16: en total, US$ 12,16 millones frente a los 9,15 del chain ladder y los 14,65 reales. La última tabla compara los abiertos por cobertura: el modelo queda más cerca que los ajustadores en tres de las cuatro, y en lesiones se queda corto por algo más de un millón. Con otra versión de scikit-learn las cifras pueden variar en el último dígito.

## Predecir el tiempo de cierre: datos censurados y análisis de supervivencia

> **Imagínalo así.** Una heladería quiere saber cuánto dura en promedio un helado en la vitrina antes de agotarse. A las ocho de la noche cierra y anota: las bandejas que se vaciaron, con su hora; las que todavía tienen helado, sin hora de fin. Si promedia solo las vacías, el resultado es demasiado corto, porque las bandejas que más duran son justo las que siguen llenas. Las llenas no dicen cuándo se acaban, pero sí dicen algo: que duraron por lo menos hasta las ocho.

La reserva no es solo cuánto, también es cuándo: el tiempo de cierre sirve para descontar los pagos futuros, repartir el trabajo de los ajustadores y detectar casos estancados. El problema es que al corte muchos siniestros siguen abiertos y no se sabe cuándo cerrarán. Un dato así se llama **censurado** (*censored*): se sabe que la duración es al menos tanto, no cuánto. Aquí es **censura por la derecha** (*right censoring*), porque lo que falta es el final.

Tirar los abiertos parece prudente y es el peor error posible, porque los abiertos no son una muestra al azar: son los largos. Contarlos como si cerraran el día del corte también acorta las duraciones. El **análisis de supervivencia** (*survival analysis*) usa a cada caso mientras se lo vio abierto. Su pieza central es la **función de supervivencia** (*survival function*): la probabilidad de que un siniestro siga abierto después de t días. Su teoría, con la fuerza de mortalidad, está en [Matemática actuarial](https://aaramirez.github.io/mate-matematica-actuarial/temario.html), cap. 4 «Fundamentos de la teoría de la mortalidad: la función de supervivencia»; aquí se usa con dos herramientas:

- El **estimador de Kaplan-Meier** (*Kaplan-Meier estimator*), publicado por Edward Kaplan y Paul Meier en 1958. En cada día en que cierran casos, calcula qué fracción de los que seguían abiertos y en observación cerró, y multiplica las fracciones que sobreviven. Un caso censurado cuenta en todos los denominadores hasta el corte y después sale sin haber cerrado.
- El **modelo de riesgos proporcionales de Cox** (*Cox proportional hazards model*), de David Cox, 1972. Explica el **riesgo** (*hazard*), la tasa de cierre de cada día entre los que siguen abiertos, como un riesgo base multiplicado por un factor por cada característica. Ese factor es la **razón de riesgos** (*hazard ratio*): 0,5 significa que, en cada día, ese tipo de caso cierra a la mitad de ritmo.

Para medir un modelo de supervivencia no sirve el AUC del capítulo 05 tal cual, porque hay casos sin final. Se usa el **índice de concordancia** (*concordance index*): de todos los pares de casos donde se sabe cuál cerró primero, qué fracción ordena bien el modelo. Vale 0,5 si ordena al azar y 1 si acierta todos.

### Práctica (en la terminal): Estima el tiempo de cierre con Kaplan-Meier y Cox

Vas a comparar tres maneras de estimar cuánto tarda en cerrarse un siniestro avisado desde 2021, visto al 31 de diciembre de 2023, y a ajustar un modelo de Cox con lo que se sabe al recibir el aviso. Usa `lifelines`, que instalaste en la primera práctica. Sigue en `datos-churn` con el entorno activo.

1. Guarda este programa como `cierre.py`:

```
"""Capítulo 16: cuánto tarda en cerrarse un siniestro, con los abiertos como datos censurados."""
import numpy as np
import pandas as pd
from lifelines import CoxPHFitter, KaplanMeierFitter

from siniestros import INICIO, foto, simular

CORTE = pd.Timestamp("2023-12-31")
c = (CORTE - INICIO).days
sin, mov = simular()
f = foto(sin, mov, CORTE)
f = f[f.aviso >= (pd.Timestamp("2021-01-01") - INICIO).days].copy()     # avisados en 2021, 2022 y 2023
f["dias"] = np.where(f.abierto, c - f.aviso, f.cierre - f.aviso)        # hasta el cierre o hasta hoy
f["cerrado"] = (~f.abierto).astype(int)
f["dias_reales"] = f.cierre - f.aviso                                    # solo el simulador lo sabe

print(f"{len(f):,} siniestros avisados desde 2021; abiertos al corte: {int(f.abierto.sum()):,}\n")
print("Mediana de días hasta el cierre:")
print(f"{'cobertura':18}{'solo cerrados':>15}{'abiertos = hoy':>16}{'Kaplan-Meier':>14}{'real':>8}")
for cob, g in [("todas", f)] + list(f.groupby("cobertura")):
    km = KaplanMeierFitter().fit(g.dias, g.cerrado)
    print(f"{cob:18}{g[g.cerrado == 1].dias.median():>15.0f}{g.dias.median():>16.0f}"
          f"{km.median_survival_time_:>14.0f}{g.dias_reales.median():>8.0f}")

les = f[f.cobertura == "lesiones"]
km = KaplanMeierFitter().fit(les.dias, les.cerrado)
print(f"\nLesiones: probabilidad de seguir abierto a los 365 días: Kaplan-Meier {km.predict(365):.2f}, "
      f"real {(les.dias_reales > 365).mean():.2f}, ignorando los abiertos {(les[les.cerrado == 1].dias > 365).mean():.2f}")

# Cox: qué acelera o frena el cierre, con lo que se sabe al recibir el aviso
X = pd.get_dummies(f[["cobertura", "region"]], drop_first=False).drop(columns=["cobertura_daños propios", "region_Centro"])
X = X.astype(float).assign(retraso_aviso=f.retraso_aviso / 30, menor_25=(f.edad_conductor < 25).astype(float),
                           dias=f.dias, cerrado=f.cerrado)
cox = CoxPHFitter(penalizer=0.01).fit(X, "dias", "cerrado")
print("\nCox: razón de riesgos de cerrarse (menos de 1 = se cierra más lento que daños propios en el Centro)")
print(cox.summary["exp(coef)"].round(2).to_string())
print(f"Concordancia: {cox.concordance_index_:.3f}")
```

2. Córrelo:

```
# Windows
python cierre.py

# macOS y Linux
python3 cierre.py
```

**Qué observar:** de 8.715 siniestros avisados desde 2021, 1.182 siguen abiertos. En daños propios, que cierran rápido, las tres maneras dan casi lo mismo (45, 45 y 47 días, reales 47). En lesiones se separan: ignorando los abiertos, la mediana es 267 días; contándolos como cerrados hoy, 257; Kaplan-Meier dice 439, y la real, que solo sabe el simulador, es 453. Ignorar los abiertos promete que el 32 % de las lesiones sigue abierto al año; Kaplan-Meier dice 59 % y la verdad es 61 %. En el modelo de Cox, las lesiones cierran a un ritmo de 0,07 veces el de daños propios, los daños a terceros a 0,43 y el robo a 0,60; la región no importa, como en el simulador. La concordancia es 0,673.

*Diagrama: **Tres maneras de estimar el tiempo de cierre de las lesiones.** Barras con la mediana de días hasta el cierre de las lesiones avisadas desde 2021, vistas al 31 de diciembre de 2023: ignorando los abiertos (rojo), contándolos como cerrados hoy (naranja), Kaplan-Meier (azul) y la real (punteada). Abajo, la probabilidad de seguir abierto al año del aviso con cada método y por qué los dos primeros se quedan cortos. Las cifras son las de la práctica.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html#16-diagrama-4))

> **Laboratorio interactivo: Censura en vivo: mira cómo cambia el tiempo de cierre estimado si se ignoran o se usan los siniestros todavía abiertos**
>
> A la izquierda, veinte siniestros en el calendario: los cerrados terminan en un punto lleno; los abiertos, en un círculo vacío sobre la línea roja del corte, y su futuro aparece punteado. A la derecha, la probabilidad de seguir abierto según los días desde el aviso, con los tres métodos y la curva real. Mueve la fecha de corte hacia atrás y hacia adelante y cambia de cobertura. Mira cuándo la curva roja se despega de la real y cuándo la mediana de Kaplan-Meier todavía no se puede estimar.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html#16-lab-2

El laboratorio simula su propia cartera con la misma receta, así que sus cifras difieren de las de la práctica, pero no el patrón: al corte de 2023, ignorar los abiertos da a las lesiones una mediana de 257 días, Kaplan-Meier 521 y la real es 492. Al corte de 2021, Kaplan-Meier no da mediana: la curva no bajó del 50 %. No es una falla; con un año de historia, el método admite que no sabe cuándo se cierra la mitad de las lesiones.

## Árboles potenciados con censura: los casos que todavía no terminan también enseñan

El modelo de costo tiene el mismo problema escondido. En la foto de 2019, una lesión con abogado puede seguir abierta en 2023. Su objetivo, lo pagado más la reserva actual, no es un dato sino una estimación del ajustador, y los casos largos son justo los caros. Hay cuatro maneras de tratarlos, de peor a mejor:

1. **Tirarlos.** El modelo aprende solo de casos que cerraron rápido, que son los baratos, y subestima sistemáticamente.
2. **Usar lo pagado más la reserva**, como hace la práctica. Conserva los casos, pero hereda el sesgo del ajustador justo donde más pesa. En la práctica, esa es una de las razones por las que el modelo se queda corto en lesiones.
3. **Pesar los casos cerrados por la probabilidad de haber cerrado**, la **ponderación por la inversa de la probabilidad de censura** (*inverse probability of censoring weighting*, IPCW): un caso que cerró aunque era de los que rara vez cierran tan pronto cuenta más, porque representa también a los parecidos que siguen abiertos. La probabilidad se estima con Kaplan-Meier.
4. **Usar un modelo que entienda la censura desde adentro.** El *gradient boosting* del capítulo 07 funciona con cualquier pérdida que se pueda derivar, y existen pérdidas de supervivencia: la **verosimilitud parcial de Cox** (*Cox partial likelihood*) y el **modelo de tiempo de falla acelerado** (*accelerated failure time*, AFT). XGBoost trae los objetivos `survival:cox` y `survival:aft`; scikit-survival trae `GradientBoostingSurvivalAnalysis` y los **bosques aleatorios de supervivencia** (*random survival forests*). En estos modelos, un caso abierto aporta lo que se sabe de él: que duró al menos hasta el corte.

Un siniestro abierto no es un dato faltante: es un dato incompleto, y lo incompleto también enseña. La práctica usa `lifelines` porque se instala sin compilar nada; scikit-survival, en algunas combinaciones de Windows y Python, necesita compilar una dependencia.

## Comparar con chain ladder: misma cartera, dos reservas y dónde se separan

> **Imagínalo así.** Dos médicos estiman cuántas camas hará falta el mes que viene. Uno mira la ocupación de los últimos años; el otro, la lista de pacientes internados hoy. Si coinciden, bien. Si no, la pregunta útil no es quién tiene razón, sino por qué difieren: quizás llegó una epidemia que la historia no conoce, o quizás la lista de hoy no ve a los que todavía no llegaron.

La práctica deja una tabla con cinco reservas para la misma cartera, el mismo corte y la misma verdad. En miles de dólares:

| Año de ocurrencia | Chain ladder | Ajustadores (sin IBNR) | Caso a caso | Chain ladder por cobertura | Lo que se pagó después |
|---|---|---|---|---|---|
| 2018 | 0 | 273 | 257 | 0 | 381 |
| 2019 | 40 | 211 | 246 | 50 | 245 |
| 2020 | 286 | 614 | 652 | 275 | 698 |
| 2021 | 764 | 606 | 595 | 752 | 684 |
| 2022 | 1.627 | 2.719 | 2.567 | 2.354 | 3.006 |
| 2023 | 6.429 | 5.916 | 7.844 | 9.834 | 9.631 |
| **Total** | **9.147** | **10.340** | **12.161** | **13.265** | **14.645** |

Las cifras se separan en dos lugares, y cada uno enseña algo distinto:

- **En 2023, por la mezcla.** El triángulo único proyecta 2023 con factores de años en que uno de cada diez siniestros era una lesión; en 2023 son casi dos de cada diez, y se pagan mucho más despacio. El caso a caso ve la cobertura de cada abierto y sube a 7,84 millones. Cuando Tobías le mostró la diferencia al actuario, la respuesta actuarial fue inmediata: separar el triángulo en dos, lesiones y el resto. El chain ladder por cobertura da 9,83 millones para 2023, casi exacto. El modelo no reemplazó al triángulo: le avisó dónde estaba ciego.
- **En los años viejos, por la cola.** El triángulo tiene seis columnas y su último factor sale de un solo año, así que para 2018 a 2020 deja casi nada: 0, 40 y 286 mil dólares, aunque faltaban 381, 245 y 698. Los juicios de lesiones de esos años siguen abiertos y los ajustadores los conocen. El caso a caso, que los ve uno por uno, da 257, 246 y 652. En el triángulo eso se arregla con un **factor de cola** (*tail factor*), que se elige con otras fuentes; el modelo lo encuentra en la ficha de cada caso.

Nadie acierta el total: el futuro trajo más lesiones caras de las esperadas. Pero el triángulo por cobertura para el año reciente y el caso a caso para los años viejos quedan mucho más cerca juntos que por separado. Con otras cuatro semillas del simulador el orden se repitió: el triángulo único siempre fue el más bajo y el caso a caso, el más cercano de los tres que no separan coberturas.

> **Laboratorio interactivo: Triángulo frente a caso a caso: corta la historia en una fecha, estima la reserva con los dos métodos y compáralas con lo que de verdad se pagó**
>
> A la izquierda, el triángulo de pagos al corte: las celdas azules son lo conocido, la de borde grueso es la diagonal del corte y las punteadas son lo que proyecta el chain ladder. A la derecha, por año de ocurrencia, lo que de verdad se pagó después (barra gris), el chain ladder (rombo rojo), el caso a caso con IBNR (círculo azul) y la suma de los ajustadores (raya). Mueve la fecha de corte, apaga el cambio de mezcla y prueba el triángulo por cobertura.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html#16-lab-1

En el laboratorio, con el corte de 2023 y el cambio de mezcla, el triángulo único se queda 38 % corto, como en la práctica, y el caso a caso queda 5 % por encima. Sin el cambio de mezcla, el triángulo mejora mucho: su supuesto central vuelve a ser cierto. El caso a caso del laboratorio es una tabla de correcciones a la reserva del ajustador por cobertura y edad del caso, lo que aprendería un árbol poco profundo; por eso sus cifras no son las del boosting de la práctica.

## Del modelo a la reserva: sumar casos, agregar los no avisados y explicar el número

> **Imagínalo así.** Un contador no presenta un balance con una sola cifra al final. Presenta cada rubro, lo compara con el año anterior y explica las diferencias grandes. Nadie firma un número que no entiende, por bueno que sea el método que lo produjo.

El modelo predice casos; la reserva es un número contable. Pasar de uno al otro tiene tres pasos.

**Sumar los abiertos.** La predicción de cada siniestro abierto se suma por año de ocurrencia y por cobertura. Para que la suma tenga sentido, el modelo tiene que estar **calibrado en el agregado** (*calibrated in aggregate*): que la suma de sus predicciones cuadre con la suma real en la validación. Es la calibración del capítulo 05 aplicada a montos, y la razón para preferir la pérdida de Poisson a un logaritmo.

**Agregar los no avisados.** El modelo caso a caso no puede ver los siniestros que nadie avisó: hay que estimarlos aparte. La práctica mira en los años viejos qué fracción de cada cobertura se avisa tarde y cuánto cuestan esos avisos; aplicado a los avisados recientes, da US$ 1,16 millones. Hacerlo por cobertura importa: con el promedio de toda la cartera, el IBNR daba 0,71 millones, porque no veía que en 2023 hay más lesiones, que son las que más tarde se avisan. Aun así, el IBNR real resultó cercano a 2,3 millones: los avisos tardíos de lesiones caras son lo más difícil de estimar con cualquier método.

**Explicar y decidir.** El número que se registra lo decide el actuario, no el modelo, y lo firma con un margen por la incertidumbre. Para eso necesita explicaciones en su idioma: por año y por cobertura, como la tabla de la sección anterior, y por caso, con SHAP como en el [capítulo 11](https://aaramirez.github.io/aprendizaje-estadistico/11-interpretabilidad.html), para revisar los siniestros donde el modelo y el ajustador más difieren. La incertidumbre del triángulo se mide con Mack y *bootstrap* en [Teoría del riesgo](https://aaramirez.github.io/mate-teoria-del-riesgo/temario.html); la del caso a caso, con cuantiles o simulando muchos futuros posibles para cada caso.

*Diagrama: **Del modelo a la reserva.** Arriba, de izquierda a derecha: los 1.257 abiertos, el modelo caso a caso con su suma por cobertura, el IBNR estimado y la reserva caso a caso de US$ 12,16 millones. Abajo, de derecha a izquierda: el contraste con el triángulo, de un solo triángulo o con las lesiones aparte, y con la suma de los ajustadores, y la decisión del actuario con su explicación. La franja final dice lo que de verdad se pagó, que solo el simulador conoce. Cifras de la práctica, en millones de US$.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/16-reservas-con-aprendizaje-automatico.html#16-diagrama-5))

> **En la práctica.** **La página para el comité de reservas.** Tobías no propuso cambiar el método de reservas. Propuso tres cosas: separar las lesiones en su propio triángulo desde el cierre de 2023, porque el modelo mostró que el triángulo único no veía la nueva mezcla; correr el modelo caso a caso cada trimestre como contraste, con una alerta cuando por algún año o cobertura se separe más de 15 % del triángulo; y entregar a los ajustadores la lista de los casos donde el modelo más difiere de su reserva, para que los revisen. La reserva la siguió firmando el actuario; el modelo pasó a ser el segundo par de ojos. Llevarlo a producción, con sus datos versionados y su vigilancia de deriva, es el tema de [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html); cómo vive una reserva en el área de siniestros, de [Siniestros](https://aaramirez.github.io/siniestros/temario.html), y la aseguradora completa, de [Cómo funciona una aseguradora](https://aaramirez.github.io/seguros/temario.html).

> **Un caso real.** La reserva caso a caso con aprendizaje automático es un campo de investigación activo y reciente. En 2016, Arthur Charpentier y Mathieu Pigeon compararon métodos agregados («macro») e individuales («micro») de reservas desde la econometría. En 2018, Mario Wüthrich publicó en el *Scandinavian Actuarial Journal* uno de los primeros trabajos que aplican árboles de regresión a siniestros individuales, para predecir el número de pagos futuros; en 2019, Massimo De Felice y Franco Moriconi extendieron la idea a un modelo de frecuencia y severidad con árboles de clasificación y de regresión.

## La idea clave

Una reserva es una predicción de lo que falta pagar por lo que ya ocurrió. El triángulo la hace con totales: robusto, simple y capaz de estimar los no avisados, pero ciego a quién es quién. El modelo caso a caso mira la ficha de cada siniestro abierto, con su cobertura, su edad, sus pagos y la reserva de su ajustador, y predice con árboles potenciados y una pérdida que respeta las colas largas. Se valida en el tiempo, con fotos que solo saben lo que se sabía ese día. El tiempo de cierre se modela con supervivencia, porque los casos abiertos son los largos y tirarlos acorta todo. Y el resultado no reemplaza al triángulo: lo contrasta, y la diferencia dice dónde mirar.

Con este capítulo termina el curso. Empezó separando memorizar de generalizar, con clientes que cancelaban un servicio, y siguió con la misma pregunta en cada capítulo: ¿cómo sé que este modelo acierta en datos que no vio? Las respuestas: validar sin fugas, elegir la métrica por el costo de los errores, leer las curvas, combinar modelos débiles, explicar cada predicción y empezar por una línea base. La última parte cambió de datos (grafos, sesiones, viajes, siniestros) y el oficio no cambió: aquí la línea base era un método actuarial clásico, la validación era en el tiempo y la métrica era la reserva que de verdad se iba a pagar.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre la reserva RBNS y la IBNR, y cuál de las dos no puede estimar un modelo caso a caso por sí solo?**
  Respuesta: La RBNS es la de los siniestros avisados que siguen abiertos; la IBNR, la de los ocurridos que nadie avisó todavía. El modelo caso a caso necesita una ficha por siniestro, así que no ve los no avisados: el IBNR se estima aparte, por ejemplo con el retraso de aviso de otros años.
- **¿Por qué la foto del 31 de diciembre de 2021 no puede usar la reserva que el ajustador escribió en marzo de 2022?**
  Respuesta: Porque sería información del futuro: en la fecha de la foto esa reserva no existía. El modelo aprendería con datos que en producción nunca tendrá, y su validación quedaría inflada.
- **¿Por qué predecir el logaritmo del costo y volver a la escala original deja corta la reserva?**
  Respuesta: Porque el promedio de los logaritmos es menor que el logaritmo del promedio: al deshacer la transformación, cada predicción se acerca a la mediana, no al promedio, y la suma de las predicciones, que es la reserva, queda baja.
- **Al corte, el 55 % de las lesiones avisadas siguen abiertas. ¿Qué pasa con la mediana del tiempo de cierre si se calcula solo con las cerradas?**
  Respuesta: Sale demasiado corta, porque las abiertas son justo las largas: en la práctica dio 267 días frente a 453 reales. Kaplan-Meier, que usa a cada abierta mientras se la vio abierta, dio 439.
- **En el modelo de Cox, las lesiones tienen una razón de riesgos de 0,07 frente a daños propios. ¿Qué significa?**
  Respuesta: Que, en cada día, una lesión que sigue abierta tiene una probabilidad de cerrarse de alrededor de 7 % la de un caso de daños propios que sigue abierto: se cierran mucho más despacio.
- **El caso a caso y el chain ladder se separan sobre todo en 2023. ¿Qué hizo el actuario con esa diferencia y por qué no reemplazó el triángulo por el modelo?**
  Respuesta: Separó el triángulo en lesiones y el resto, porque la diferencia mostró que la mezcla había cambiado. No lo reemplazó porque el triángulo por cobertura acertó el año reciente y estima los no avisados, mientras el modelo fue mejor en los años viejos: juntos ven más que cada uno por separado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la distribución de Tweedie y por qué es tan usada en seguros para modelar montos con muchos ceros?
   Pista: busca «Tweedie compound Poisson gamma insurance».
2. ¿Qué es el método de Bornhuetter-Ferguson y en qué situación se prefiere al chain ladder para el año más reciente?
3. ¿Qué es el ajuste por riesgo (*risk adjustment*) de la norma IFRS 17 y cómo se relaciona con el margen que el actuario agrega a la reserva?
4. ¿Qué son los riesgos competitivos (*competing risks*) en el análisis de supervivencia, y por qué un siniestro que se cierra con pago y otro que se cierra rechazado podrían tratarse como dos eventos distintos?
   Pista: busca «Aalen-Johansen estimator» o «competing risks lifelines».
5. ¿Cómo se comprueba el supuesto de riesgos proporcionales del modelo de Cox?
   Pista: busca «Schoenfeld residuals» en la documentación de lifelines.

## Para saber más

### Para saber más

- [lifelines: Survival analysis with lifelines](https://lifelines.readthedocs.io/en/latest/Survival%20analysis%20with%20lifelines.html) · censura, Kaplan-Meier y Cox, con ejemplos en Python, en inglés
- [chainladder-python](https://github.com/casact/chainladder-python) · el paquete de reservas de la Casualty Actuarial Society, con triángulos, Mack y bootstrap, en inglés
- [XGBoost: Survival Analysis with Accelerated Failure Time](https://xgboost.readthedocs.io/en/stable/tutorials/aft_survival_analysis.html) · árboles potenciados con datos censurados, en inglés
- [scikit-survival: Gradient Boosted Models](https://scikit-survival.readthedocs.io/en/stable/user_guide/boosting.html) · boosting con pérdida de Cox e IPCW, en inglés
- [Macro vs. Micro Methods in Non-Life Claims Reserving](https://arxiv.org/abs/1602.08773) · Charpentier y Pigeon (2016), triángulo frente a caso a caso, en inglés
- [Claim Watching and Individual Claims Reserving Using Classification and Regression Trees](https://www.mdpi.com/2227-9091/7/4/102) · De Felice y Moriconi (2019), acceso abierto, en inglés
