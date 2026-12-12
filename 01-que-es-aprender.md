---
titulo: "Qué es aprender de los datos"
curso: "Aprendizaje automático"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/aprendizaje-estadistico/01-que-es-aprender.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es aprender de los datos

*Aprender, para una máquina, es encontrar en ejemplos del pasado una regla que sirva para casos que todavía no vio. Este capítulo distingue los tipos de aprendizaje y de problema, muestra la diferencia entre memorizar y generalizar, recorre el flujo de un proyecto y presenta el problema que acompaña todo el curso: los clientes que cancelan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/01-que-es-aprender.html.

## Programar reglas frente a aprender de ejemplos

Ximena Robles trabaja como analista de datos en el área de Retención de una empresa que vende un servicio por suscripción a hogares y pequeños negocios: instala, mantiene y factura cada mes a unos 150.000 clientes. Cada mes, unos cuantos de esos clientes llaman para darse de baja. Retención tiene un equipo de doce agentes, que supervisa Marisol Cárdenas, que llama a clientes con riesgo de irse y les ofrece un descuento. La pregunta de cada mes es a quién llamar.

Hoy la respuesta es una regla. Fernando Aguilar, el gerente de Retención, la escribió hace dos años: «llamar a los clientes con dos o más reclamos en los últimos 90 días». Tiene sentido: quien reclama está molesto. Pero Fernando sospecha que se le escapan muchos, y Ximena tiene a mano algo que la regla no usa: los datos de miles de clientes del pasado, con lo que les pasó después. Unos cancelaron y otros no.

> **Imagínalo así.** Piensa en cómo aprende un niño a reconocer un perro. Nadie le da una definición («cuadrúpedo, con pelo, que ladra»): con esa regla confundiría a un gato y no reconocería a un perro sin pelo. Le muestran perros, muchos y distintos, y le dicen «perro» cada vez. Al poco tiempo reconoce perros que nunca vio. No memorizó los perros de su barrio: encontró lo que tienen en común.

Esa es la diferencia entre dos formas de resolver un problema con una computadora:

- **Programar reglas.** Una persona piensa la regla y la escribe; la computadora la aplica. Funciona cuando la regla se conoce y es estable, como calcular una factura.
- **Aprender de ejemplos.** Se le dan a la computadora muchos casos del pasado junto con su respuesta, y un algoritmo busca por sí mismo la regla que mejor los explica. A esto se le llama **aprendizaje automático** (*machine learning*, ML): construir programas que mejoran su desempeño en una tarea a partir de la experiencia, es decir, de los datos.

El resultado de aprender es un **modelo** (*model*): la regla encontrada, guardada como un conjunto de números. Los datos con que se describe cada caso se llaman **variables** (*features*, también «características» o «atributos»): para un cliente, su contrato, su antigüedad, sus reclamos. La respuesta conocida de cada caso del pasado es la **etiqueta** (*label*): si canceló o no. El proceso de buscar la regla se llama **entrenamiento** (*training*), y usar el modelo con un caso nuevo para obtener su respuesta probable, **predicción** (*prediction*).

*Diagrama: **Programar reglas frente a aprender de ejemplos.** Arriba, lo que hace hoy Retención: Fernando escribe la regla, el programa la aplica a los datos de cada cliente y sale un «llamar» o «no llamar». Abajo, el aprendizaje automático: entran las variables de 20.000 clientes del pasado y sus etiquetas (si cancelaron), el entrenamiento produce un modelo, y el modelo recibe la foto de un cliente nuevo y devuelve una probabilidad. La diferencia está en quién escribe la regla: arriba, una persona; abajo, el algoritmo, a partir de los ejemplos.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/01-que-es-aprender.html#01-diagrama-1))

El aprendizaje no reemplaza al conocimiento del negocio. La regla de Fernando contiene una intuición valiosa, y un buen modelo la va a usar: los reclamos serán una de sus variables. Lo que cambia es que el modelo puede combinar veinte señales a la vez, con el peso justo para cada una, y volver a calcular esos pesos cuando el mundo cambie.

## Supervisado, no supervisado y por refuerzo

Según qué información tenga el algoritmo para aprender, se distinguen tres grandes familias.

> **Imagínalo así.** Aprender a cocinar con un maestro que prueba cada plato y te dice «le falta sal» es aprendizaje supervisado: hay una respuesta correcta para cada intento. Ordenar la despensa sin que nadie te diga cómo, poniendo juntas las cosas parecidas, es no supervisado: tú descubres los grupos. Aprender a andar en bicicleta es por refuerzo: nadie te dice qué hacer con cada músculo, pero cada caída y cada metro recorrido te dicen si vas bien.

| Familia | Qué tiene para aprender | Qué busca | Ejemplo en la empresa |
|---|---|---|---|
| **Supervisado** (*supervised learning*) | Variables y una etiqueta para cada caso | Predecir la etiqueta de casos nuevos | ¿Este cliente cancelará? ¿Cuántos GB consumirá? |
| **No supervisado** (*unsupervised learning*) | Solo variables, sin etiqueta | Estructura: grupos, patrones, casos raros | Grupos de clientes que usan el servicio de forma parecida |
| **Por refuerzo** (*reinforcement learning*) | Un agente que actúa y recibe recompensas o castigos | Una forma de actuar que acumule más recompensa | Qué oferta hacer en cada llamada para que el cliente se quede más tiempo |

Casi todo el curso trata del aprendizaje supervisado, porque es el que resuelve la mayoría de los problemas de una empresa: predecir algo que se va a saber después. El capítulo 09 está dedicado al no supervisado. El aprendizaje por refuerzo tiene su propio curso, [Aprendizaje por refuerzo](https://aaramirez.github.io/aprendizaje-por-refuerzo/temario.html).

## Regresión y clasificación

Dentro del aprendizaje supervisado, la forma de la etiqueta decide el tipo de problema:

- **Regresión** (*regression*): la etiqueta es un número que puede tomar muchos valores. ¿Cuántos GB consumirá este cliente el próximo mes? ¿Cuántos minutos durará esta visita técnica?
- **Clasificación** (*classification*): la etiqueta es una de pocas categorías, llamadas **clases** (*classes*). ¿Cancela o se queda? ¿El correo es una queja, una consulta o un pedido de baja? Con dos clases se habla de clasificación **binaria** (*binary*); con más, de **multiclase** (*multiclass*).

Del lado no supervisado, la tarea más común es el **agrupamiento** (*clustering*): formar grupos de casos parecidos sin que nadie haya dicho cuáles son los grupos.

La frontera entre regresión y clasificación es más delgada de lo que parece. Un modelo de clasificación como el de Ximena no responde solo «cancela» o «se queda»: casi siempre calcula primero una **probabilidad** (*probability*), un número entre 0 y 1, y después se decide a partir de qué valor se llama al cliente. Ese valor se llama **umbral** (*threshold*), y elegirlo bien vale dinero: el capítulo 05 lo calcula con los costos de Retención.

> **Laboratorio interactivo: Clasifica diez problemas de negocio: ¿regresión, clasificación o agrupamiento?**
>
> Para cada problema de la empresa, elige su tipo y pulsa «Revisar». Fíjate en la pregunta que decide: ¿la respuesta es un número, una de pocas clases, o no hay respuesta guardada y se buscan grupos?
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/01-que-es-aprender.html#01-lab-2

Elegir el tipo de problema es la primera decisión técnica de un proyecto, y conviene tomarla con quien va a usar el resultado. Fernando no necesita saber cuántos días faltan para que un cliente se vaya; necesita saber a quién llamar este mes. Eso es una clasificación.

## Generalizar: el objetivo es acertar en datos que el modelo no vio

Un modelo vale por lo que acierta en casos que todavía no ocurrieron. Los clientes de julio ya cancelaron o no; lo que Fernando necesita es saber qué harán los de noviembre. A esa capacidad de acertar fuera de los ejemplos con que se aprendió se le llama **generalizar** (*generalization*).

> **Imagínalo así.** Un estudiante consigue las respuestas del examen del año pasado y las memoriza. Si le toman las mismas preguntas, saca un diez. Si le cambian los números, no sabe por dónde empezar. Otro estudiante usa los exámenes viejos para practicar el método. Los dos sacan diez en el examen viejo; solo uno aprobará el nuevo. Un modelo se juzga con el examen nuevo.

Como no se puede esperar al futuro para evaluar, se lo simula: antes de entrenar, se separa una parte de los datos y se guarda bajo llave. El modelo aprende solo con el resto, el **conjunto de entrenamiento** (*training set*), y al final se mide con los casos que nunca vio, el **conjunto de prueba** (*test set*). Si acierta allí, hay razones para creer que acertará con los clientes de noviembre.

Ximena separa así los 20.000 clientes del curso: 15.000 para entrenar y 5.000 para probar, cuidando que la proporción de clientes que cancelan sea la misma en las dos partes. El capítulo 04 agrega un tercer conjunto, el de **validación** (*validation set*), para elegir entre modelos sin gastar la prueba, y muestra particiones más finas: por cliente y en el tiempo.

> **Un caso real.** Entre 2008 y 2015, Google publicó Flu Trends, un modelo que estimaba los casos de gripe en Estados Unidos a partir de las búsquedas en internet. Los primeros años coincidía muy bien con los datos oficiales. En la temporada 2012-2013 llegó a estimar casi el doble de casos que los reales. Entre otras causas, el modelo había elegido, entre millones de búsquedas, las que coincidían con la gripe en los años de entrenamiento, y algunas solo coincidían por casualidad o por la estación del año. Acertaba en los datos con que se armó y fallaba en los nuevos. Un análisis muy citado de 2014, publicado en la revista *Science*, lo usó como advertencia: muchos datos no reemplazan la prueba honesta en datos que el modelo no vio.

La prueba tiene una regla de oro: se usa una sola vez, al final. Si Ximena mira el resultado en la prueba, ajusta el modelo y vuelve a mirar, la prueba deja de ser «datos que el modelo no vio»: ella misma le está pasando información. Es como dejar que el estudiante vea el examen nuevo antes de rendirlo.

## Sobreajuste y subajuste

Hay dos maneras de no generalizar, y son opuestas.

- **Subajuste** (*underfitting*): el modelo es demasiado simple para el problema. No capta ni siquiera los patrones que hay en los datos de entrenamiento, así que se equivoca mucho en los dos conjuntos. Es como explicar la cancelación solo con el tipo de cliente.
- **Sobreajuste** (*overfitting*): el modelo es tan flexible que aprende también el ruido, las casualidades de los datos de entrenamiento. Acierta casi todo en entrenamiento y mucho menos en prueba. Memorizó.

Lo que separa a uno del otro es la **complejidad** (*complexity*) o **capacidad** (*capacity*) del modelo: cuántas formas distintas puede tomar la regla que aprende. Una recta tiene poca; una curva que puede doblarse en cada punto, mucha. Con poca capacidad hay subajuste; con demasiada para los datos disponibles, sobreajuste.

*Diagrama: **Subajuste, buen ajuste y sobreajuste sobre los mismos datos.** Los tres paneles muestran los mismos puntos (gris) y la regla que aprende un modelo de distinta complejidad (línea azul). A la izquierda, una recta no sigue la curva: se equivoca igual con los datos que vio y con los nuevos. Al centro, una curva suave sigue la tendencia sin perseguir cada punto. A la derecha, una línea pasa por todos los puntos: su error con lo que vio es casi cero (barra azul) y con datos nuevos es el más alto (barra roja). La diferencia entre las dos barras es la señal del sobreajuste.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/01-que-es-aprender.html#01-diagrama-2))

La señal práctica del sobreajuste es la brecha entre el desempeño en entrenamiento y en prueba. La señal del subajuste es un desempeño pobre en los dos. Un modelo sano tiene un desempeño razonable en entrenamiento y parecido en prueba. El capítulo 06 convierte esta idea en curvas que dicen si conviene conseguir más datos o un modelo más potente.

> **Laboratorio interactivo: Un modelo que memoriza y otro que generaliza: sube la complejidad y mira el error en datos nuevos**
>
> El modelo-tabla divide el plano en casillas y, en cada casilla, predice lo que hizo la mayoría de los clientes con que aprendió. Sube el número de casillas y mira las dos curvas: aciertos con los clientes que vio y con 2.000 clientes nuevos. Busca el punto en que la curva roja empieza a caer y después cambia a 300 clientes para aprender.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/01-que-es-aprender.html#01-lab-1

La muestra del laboratorio está balanceada a propósito: la mitad cancela y la otra mitad se queda, para que el efecto se vea con claridad y la marca de referencia sea tirar una moneda (50 %). En los datos reales cancela el 13,7 %, y eso trae su propio problema, que aparece en la práctica de este capítulo y se resuelve en el capítulo 03.

Dos cosas protegen contra el sobreajuste, y el curso las usa todo el tiempo: tener más datos (con más ejemplos, memorizar el ruido se vuelve más difícil) y limitar o castigar la complejidad del modelo, que es lo que hace la **regularización** del capítulo 02.

## El flujo de un proyecto de aprendizaje automático

Un modelo no empieza en el algoritmo. Empieza en una decisión del negocio y termina cuando alguien la toma mejor. En el medio hay un flujo de pasos que se repite en casi todos los proyectos, desde los de una empresa pequeña hasta los de una gran plataforma.

> **Imagínalo así.** Construir una casa no empieza eligiendo la marca del cemento. Empieza por saber quién la va a habitar y cuánto se puede gastar, sigue con el terreno y los planos, y solo después llegan los materiales. Y antes de entregarla, alguien revisa que la puerta cierre. El algoritmo es el cemento: importa, pero no es lo primero.

Los pasos, con lo que significan en Retención:

1. **Problema y métrica.** Qué decisión se mejora (a quién llamar), qué se predice exactamente (cancelar en los 90 días siguientes a una fecha) y cómo se va a medir el éxito (cuánto dinero salva la lista, no cuántos aciertos tiene).
2. **Datos.** Reunir la foto de cada cliente en la fecha de corte y su etiqueta. Aquí aparece uno de los errores más caros del oficio: la **fuga de datos** (*data leakage*), usar información que no estaría disponible en el momento de predecir. El capítulo 04 la persigue.
3. **Partir.** Separar entrenamiento, validación y prueba antes de mirar nada.
4. **Línea base.** El modelo más simple posible, que hay que superar: decir que nadie cancela, o la regla de Fernando. Se llama **línea base** (*baseline*).
5. **Modelos.** Probar algoritmos de distintas familias: lineales, vecinos, árboles.
6. **Validar y medir.** Comparar con la métrica correcta, elegir el umbral, diagnosticar.
7. **Interpretar.** Entender qué aprendió el modelo y por qué marca a cada cliente.
8. **Entregar.** Dejar el modelo listo para usarse cada mes, cosa que en este curso termina en una lista y en un pipeline. Llevarlo a **producción** (*production*), con versiones, monitoreo y reentrenamiento, es el tema del curso [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html).

*Diagrama: **El flujo de un proyecto de aprendizaje automático y los capítulos del curso.** Se lee como una ese: de izquierda a derecha en la fila de arriba (problema y métrica, datos, partición, línea base) y de derecha a izquierda en la de abajo (modelos, validar y medir, interpretar, entregar). Cada caja dice qué se hace en ese paso en Retención y qué capítulos lo tratan. La caja de modelos muestra las familias del curso con el color que usan en todas las figuras y laboratorios: azul para los lineales, verde para los vecinos, ámbar para Bayes ingenuo, morado para los árboles, rosa para las SVM y verde azulado para lo no supervisado. La flecha punteada es la vuelta más frecuente: cuando la validación no convence, se regresa a los datos o a los modelos.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/01-que-es-aprender.html#01-diagrama-3))

Este flujo se parece a **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*, proceso estándar entre industrias para la minería de datos), una guía de 1999 que todavía se usa y que el curso de [Ciencia de datos](https://aaramirez.github.io/ciencia-de-datos/temario.html) presenta junto con el ciclo de un análisis. La diferencia de énfasis está en los pasos 3, 4 y 6: en aprendizaje automático, la mitad del oficio es no engañarse.

## Los clientes que cancelan: el ejemplo que recorre el curso

Para que cada idea tenga un caso concreto, el curso resuelve un solo problema de punta a punta: predecir qué clientes van a **cancelar** el servicio. En la industria se le dice ***churn*** (abandono o rotación de clientes). Aquí importa el **abandono voluntario** (*voluntary churn*), el del cliente que decide irse; el involuntario, el que deja de pagar, es el del modelo de mora que el curso de [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html) lleva a producción. La empresa es la misma de ese curso. Todos los datos son inventados.

Las personas que aparecen:

- **Ximena Robles**, analista de datos de Retención: viene de hacer análisis con Python y pandas, y en este curso da el salto a construir modelos.
- **Fernando Aguilar**, gerente de Retención: dueño del problema y del presupuesto de las ofertas; pide, pregunta y decide.
- **Joaquín Varela**, ingeniero de datos: conoce las tablas del **CRM** (*Customer Relationship Management*, gestión de la relación con clientes) y de facturación, y arma la extracción.
- **Marisol Cárdenas**, supervisora del equipo de retención: usa la lista cada mes y sabe cuánto cuesta cada llamada.

Con Fernando, Ximena dejó escrita la definición del problema. Es la ficha que el curso usa en todos los capítulos:

| Elemento | Definición |
|---|---|
| Qué se predice | `cancela` = 1 si el cliente cancela por decisión propia en los 90 días siguientes a la fecha de corte |
| Fecha de corte | 1 de julio de 2026: las variables describen a cada cliente ese día |
| Datos | Una muestra al azar de 20.000 clientes activos en esa fecha; cancela el 13,7 % (2.747) |
| Acción | Marisol llama al cliente y le ofrece un descuento |
| Costos | Un cliente que se va vale US$ 360 (doce meses de margen); la llamada con oferta cuesta US$ 35 y convence a 4 de cada 10 de los que iban a cancelar |

Los costos parecen un detalle administrativo y son la mitad del problema. Llamar a alguien que se iba a quedar igual cuesta US$ 35 desperdiciados; no llamar a alguien que se va cuesta la parte de esos US$ 360 que la oferta habría salvado. El capítulo 05 convierte esas cifras en el umbral que da más ganancia.

La tabla de clientes que extrae Joaquín tiene 25 columnas. Estas son las principales:

| Grupo | Columnas |
|---|---|
| Quién es | `cliente_id`, `fecha_alta`, `antiguedad_meses`, `tipo_cliente` (hogar o negocio), `region` |
| Qué contrató | `plan`, `precio_plan`, `velocidad_mbps`, `contrato` (mensual o anual), `metodo_pago`, `servicios_extra`, `fin_promo_60d` (su descuento de bienvenida vence pronto) |
| Cómo lo usa y cómo le va | `consumo_gb`, `velocidad_pct` (velocidad entregada sobre la contratada), `caidas_90d`, `reclamos_90d`, `llamadas_soporte_90d`, `facturas_tarde_12m`, `uso_app_30d`, `satisfaccion` (encuesta, muchas veces vacía) |
| Lo que pasó después | `cancela` |

Y dos columnas más, `gestion_retencion` y `dias_sin_pago`, que Joaquín agregó porque «estaban en la base». Parecen inocentes. No lo son, y el capítulo 04 explica por qué; por ahora, ningún modelo del curso las usa.

Los datos salen de un **generador de datos sintéticos** (*synthetic data generator*), un programa que fabrica clientes realistas pero inventados a partir de una **semilla** (*random seed*), el número que fija la secuencia de azar. La misma semilla da siempre los mismos clientes, así que tus cifras serán las del curso. El generador esconde a propósito los efectos que un buen modelo debería encontrar, y también algunas trampas.

### Práctica (en la terminal): Crea los datos de los clientes

Vas a crear la carpeta del curso, un entorno virtual con las bibliotecas que se usan en todos los capítulos, y los datos. Necesitas Python 3.10 o más reciente; la instalación pesa unos 250 MB.

```
# Windows
mkdir $HOME\datos-churn
cd $HOME\datos-churn
python -m venv .venv
.venv\Scripts\activate
pip install numpy pandas scikit-learn matplotlib

# macOS y Linux
mkdir -p ~/datos-churn
cd ~/datos-churn
python3 -m venv .venv
source .venv/bin/activate
pip install numpy pandas scikit-learn matplotlib
```

1. Guarda este programa como `generar_clientes.py` dentro de `datos-churn`. Es el generador de todo el curso.

```
"""Clientes sintéticos para el curso «Aprendizaje automático»: quién cancela el servicio.

Fabrica una muestra de clientes de una empresa ficticia de servicios por suscripción,
tal como estaban el 1 de julio de 2026 (la fecha de corte), y si cancelaron o no en los
90 días siguientes (columna cancela). Todo es inventado.

    clientes.csv   un cliente por fila, foto del 1 de julio de 2026
    historial.csv  fotos mensuales de julio de 2025 a junio de 2026: el mismo cliente
                   aparece en varios meses (sirve para partir por cliente y en el tiempo)

Uso: python generar_clientes.py [--n 20000] [--semilla 42] [--carpeta datos]
"""
import argparse
from pathlib import Path

import numpy as np
import pandas as pd

CORTE = pd.Timestamp("2026-07-01")
REGIONES = ["Norte", "Centro", "Sur", "Oriente"]
PLANES = ["Básico", "Estándar", "Plus", "Premium"]
PRECIO = {"Básico": 20.0, "Estándar": 30.0, "Plus": 45.0, "Premium": 60.0}
MBPS = {"Básico": 100, "Estándar": 300, "Plus": 600, "Premium": 1000}
METODOS = ["debito", "tarjeta", "efectivo", "transferencia", "billetera"]

def perfil(rng, n):
    """Lo que no cambia de un mes a otro: quién es el cliente y qué contrató."""
    negocio = rng.random(n) < 0.18
    p_plan = np.where(negocio[:, None], [0.10, 0.30, 0.35, 0.25], [0.32, 0.41, 0.18, 0.09])
    plan = np.array(PLANES)[(rng.random(n)[:, None] > p_plan.cumsum(1)).sum(1)]
    return pd.DataFrame({
        "tipo_cliente": np.where(negocio, "negocio", "hogar"),
        "region": rng.choice(REGIONES, n, p=[0.30, 0.32, 0.20, 0.18]),
        "plan": plan,
        "metodo_pago": rng.choice(METODOS, n, p=[0.30, 0.25, 0.25, 0.12, 0.08]),
        "personas_hogar": np.where(negocio, 0, rng.choice([1, 2, 3, 4, 5, 6], n,
                                                          p=[0.18, 0.27, 0.23, 0.19, 0.09, 0.04])),
        "dia_facturacion": rng.choice([1, 10, 20], n),
        "riesgo": rng.normal(0, 1, n),        # la situación de cada cliente: nadie la ve
        "propension_reclamo": rng.gamma(2.0, 0.5, n),
        "u_contrato": rng.random(n), "u_extra": rng.random(n),
        "extra_base": rng.poisson(0.5 + 0.3 * negocio),
        "f_consumo": rng.lognormal(0, 0.22, n), "f_velocidad": rng.normal(0, 1, n),
    })

def foto(rng, p, antiguedad):
    """Lo que se mide en una fecha: uso, calidad, reclamos y el riesgo de cancelar."""
    n = len(p)
    negocio = (p.tipo_cliente == "negocio").to_numpy()
    precio = p.plan.map(PRECIO).to_numpy()
    mbps = p.plan.map(MBPS).to_numpy()
    anual = p.u_contrato.to_numpy() < np.clip(0.25 + 0.25 * negocio + 0.004 * antiguedad, 0, 0.8)
    extra = np.minimum(p.extra_base.to_numpy() + (p.u_extra.to_numpy() < 0.012 * antiguedad), 3)
    rampa = 1 - np.exp(-antiguedad / 4)          # los primeros meses se usa menos
    consumo = ((60 + 70 * p.personas_hogar.to_numpy() + 0.12 * mbps + 150 * negocio
                + 0.10 * mbps * negocio) * rampa * p.f_consumo.to_numpy() * rng.lognormal(0, 0.1, n)).round(1)
    sur = (p.region == "Sur").to_numpy()
    vel = np.clip(91 - 6 * sur + 6.5 * p.f_velocidad.to_numpy() + rng.normal(0, 2.5, n), 45, 100).round(1)
    caidas = rng.poisson(0.5 + 0.03 * (100 - vel))
    reclamos = rng.poisson(p.propension_reclamo.to_numpy() * (0.25 + 0.3 * caidas
                                                              + 0.6 * (vel < 80)))
    llamadas = rng.poisson(0.4 + 0.9 * reclamos)
    tarde = rng.poisson(np.exp(-0.9 + 0.6 * p.riesgo.to_numpy()).clip(0, 8))
    app = rng.poisson(np.exp(1.4 - 0.25 * p.riesgo.to_numpy() + 0.3 * negocio))
    promo = (antiguedad <= 13) & (rng.random(n) < 0.45) | (rng.random(n) < 0.05)
    fin_promo = promo & (rng.random(n) < 0.35)
    mensual = ~anual
    basico_lleno = (precio == 20) & (consumo > 320)   # el plan ya le queda chico
    aniversario = (antiguedad >= 11) & (antiguedad <= 13)  # se cumple el primer año
    logit = (-2.25 + 1.0 * mensual - 0.75 * np.log1p(antiguedad / 6) + 0.7 * aniversario
             + 0.40 * np.minimum(reclamos, 3) + 0.20 * caidas + 1.0 * (vel < 80)
             + 0.4 * fin_promo + 1.1 * (fin_promo & mensual)
             + 1.3 * (sur & (precio <= 30)) + 1.0 * basico_lleno
             - 0.32 * extra - 0.10 * app
             + 0.012 * (precio - 30) + 0.12 * tarde - 0.35 * negocio
             + 0.35 * (p.metodo_pago == "efectivo").to_numpy()
             - 0.30 * (p.metodo_pago == "debito").to_numpy()
             + 0.45 * p.riesgo.to_numpy())
    return pd.DataFrame({
        "antiguedad_meses": antiguedad, "contrato": np.where(anual, "anual", "mensual"),
        "precio_plan": precio, "velocidad_mbps": mbps, "servicios_extra": extra,
        "consumo_gb": consumo, "velocidad_pct": vel, "caidas_90d": caidas,
        "reclamos_90d": reclamos, "llamadas_soporte_90d": llamadas,
        "facturas_tarde_12m": tarde, "uso_app_30d": app, "fin_promo_60d": fin_promo.astype(int),
    }), logit

def clientes(n, semilla):
    rng = np.random.default_rng(semilla)
    p = perfil(rng, n)
    antiguedad = np.clip(rng.exponential(28, n).astype(int) + 1, 1, 96)
    f, logit = foto(rng, p, antiguedad)
    cancela = (rng.random(n) < 1 / (1 + np.exp(-(logit + rng.normal(0, 0.6, n))))).astype(int)
    # Encuesta de satisfacción (0 a 10): la contesta solo una parte, y menos los descontentos
    nota = np.clip(np.round(8.2 - 0.9 * f.reclamos_90d - 0.5 * p.riesgo - 1.2 * cancela
                            + rng.normal(0, 1.3, n)), 0, 10)
    contesta = rng.random(n) < np.clip(0.45 - 0.08 * f.reclamos_90d, 0.1, 0.6)
    # FUGAS DE DATOS: las dos se registran DESPUÉS de la fecha de corte
    gestion = np.where(cancela == 1, rng.random(n) < 0.55, rng.random(n) < 0.03).astype(int)
    sin_pago = np.where(cancela == 1, rng.integers(12, 90, n),
                        np.clip(rng.integers(0, 31, n) + 7 * f.facturas_tarde_12m, 0, 80))
    alta = CORTE - pd.to_timedelta(antiguedad * 30.4 + rng.integers(0, 28, n), unit="D")
    df = pd.concat([p.iloc[:, :6], f], axis=1)   # sin las columnas ocultas
    df.insert(0, "cliente_id", np.arange(100001, 100001 + n))
    df.insert(1, "fecha_alta", alta.strftime("%Y-%m-%d"))
    df["satisfaccion"] = np.where(contesta, nota, np.nan)
    df["gestion_retencion"] = gestion
    df["dias_sin_pago"] = sin_pago
    df["cancela"] = cancela
    orden = ["cliente_id", "fecha_alta", "antiguedad_meses", "tipo_cliente", "region", "plan",
             "precio_plan", "velocidad_mbps", "contrato", "metodo_pago", "dia_facturacion",
             "personas_hogar", "servicios_extra", "consumo_gb", "velocidad_pct", "caidas_90d",
             "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m", "uso_app_30d",
             "fin_promo_60d", "satisfaccion", "gestion_retencion", "dias_sin_pago", "cancela"]
    return df[orden]

def historial(n, semilla):
    """Fotos mensuales de una población que se mueve: entran clientes nuevos y otros se van."""
    rng = np.random.default_rng(semilla + 1)
    meses = pd.date_range("2025-07-01", "2026-09-01", freq="MS")
    p = perfil(rng, n)
    antig = np.clip(rng.exponential(28, n).astype(int) + 1, 1, 96)
    activo = np.ones(n, bool)
    sale = np.full(n, -1)
    filas = []
    for i, mes in enumerate(meses):
        nuevos = rng.binomial(n, 0.025) if i else 0       # altas del mes
        if nuevos:
            p = pd.concat([p, perfil(rng, nuevos)], ignore_index=True)
            antig = np.concatenate([antig, np.ones(nuevos, int)])
            activo = np.concatenate([activo, np.ones(nuevos, bool)])
            sale = np.concatenate([sale, np.full(nuevos, -1)])
        f, logit = foto(rng, p, antig)
        idx = np.flatnonzero(activo)
        if mes <= pd.Timestamp("2026-06-01"):
            filas.append(f.iloc[idx].assign(cliente_id=300001 + idx, mes_corte=mes.strftime("%Y-%m"),
                                            _i=i, _pos=idx).join(p.iloc[idx][["tipo_cliente", "region",
                                                                               "plan", "metodo_pago"]]))
        # probabilidad de irse este mes (aprox. un tercio del riesgo a 90 días)
        prob = 1 / (1 + np.exp(-(logit[idx] - 1.25 + rng.normal(0, 0.6, len(idx)))))
        se_va = idx[rng.random(len(idx)) < prob]
        activo[se_va] = False
        sale[se_va] = i
        antig = antig + 1
    h = pd.concat(filas, ignore_index=True)
    s = sale[h._pos.to_numpy()]
    h["cancela"] = ((s >= h._i) & (s <= h._i + 2)).astype(int)
    orden = ["cliente_id", "mes_corte", "antiguedad_meses", "tipo_cliente", "region", "plan",
             "precio_plan", "contrato", "metodo_pago", "servicios_extra", "consumo_gb",
             "velocidad_pct", "caidas_90d", "reclamos_90d", "llamadas_soporte_90d",
             "facturas_tarde_12m", "uso_app_30d", "fin_promo_60d", "cancela"]
    return h[orden].sort_values(["mes_corte", "cliente_id"], ignore_index=True)

if __name__ == "__main__":
    a = argparse.ArgumentParser(description=__doc__.splitlines()[0])
    a.add_argument("--n", type=int, default=20000, help="clientes de la muestra (20000)")
    a.add_argument("--semilla", type=int, default=42)
    a.add_argument("--carpeta", default="datos")
    a = a.parse_args()
    carpeta = Path(a.carpeta)
    carpeta.mkdir(parents=True, exist_ok=True)
    c = clientes(a.n, a.semilla)
    c.to_csv(carpeta / "clientes.csv", index=False)
    print(f"{carpeta / 'clientes.csv'}: {len(c):,} clientes, cancela el {c.cancela.mean():.1%}")
    h = historial(a.n // 4, a.semilla)
    h.to_csv(carpeta / "historial.csv", index=False)
    print(f"{carpeta / 'historial.csv'}: {len(h):,} filas de {h.cliente_id.nunique():,} clientes, "
          f"cancela el {h.cancela.mean():.1%}")
```

2. Corre el generador:

```
# Windows
python generar_clientes.py

# macOS y Linux
python3 generar_clientes.py
```

3. Abre `datos/clientes.csv` con cualquier editor de texto o una hoja de cálculo y mira las primeras filas.
4. Corre el generador con `--semilla 7` y compara lo que imprime y las primeras filas de `clientes.csv`. Después córrelo otra vez sin opciones, para volver a los datos del curso.

**Qué observar:** el programa tarda un par de segundos y escribe dos archivos en `datos-churn/datos`. El primero, `clientes.csv`, tiene 20.000 clientes y una tasa de cancelación de 13,7 %: es el que usan casi todos los capítulos. El segundo, `historial.csv`, tiene 54.345 fotos mensuales de 6.376 clientes y espera al capítulo 04. La primera fila de `clientes.csv` es el cliente 100001: un hogar del Norte con plan Plus de US$ 45, contrato mensual, seis meses de antigüedad, que no canceló. Mira la columna `satisfaccion`: muchas filas la tienen vacía. Con la semilla 7 cambian los clientes, uno por uno, pero la tasa vuelve a dar 13,7 % y el historial cambia apenas (53.995 filas): los efectos escondidos son los mismos, porque la semilla cambia el azar, no las reglas.

Con los datos listos, Ximena hace lo primero que se hace en cualquier proyecto: medir la línea base. Si dice que nadie cancela, acierta con el 86,3 % de los clientes, porque solo el 13,7 % cancela. Es una cifra alta que no sirve para nada: no encuentra a ninguno de los que se van. Cualquier modelo que presuma de «86 % de aciertos» en este problema no ha demostrado nada todavía. Fernando lo resumió mejor que ella: «Ese modelo ya lo tengo; se llama no hacer nada».

### Práctica (en la terminal): Un modelo que memoriza, en tu computadora

Vas a comparar cuatro formas de decidir sobre los mismos 5.000 clientes de prueba: decir que nadie cancela, la regla de Fernando, un árbol de decisión sin límite de tamaño y uno con límite. Los árboles son el tema del capítulo 07; aquí basta saber que un árbol sin límite puede crecer hasta tener una hoja para cada cliente.

1. Con el entorno activado y dentro de `datos-churn`, guarda este programa como `memoriza.py`:

```
"""Un árbol que memoriza y otro que generaliza, frente a la línea base y la regla de Fernando."""
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier

df = pd.read_csv("datos/clientes.csv")
VARIABLES = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
             "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
             "uso_app_30d", "fin_promo_60d", "tipo_cliente", "region", "contrato", "metodo_pago"]
X = pd.get_dummies(df[VARIABLES])          # las categorías pasan a columnas de 0 y 1
y = df["cancela"]
X_ent, X_pru, y_ent, y_pru = train_test_split(X, y, test_size=0.25, random_state=42, stratify=y)
print(f"Entrenamiento: {len(X_ent)} clientes · prueba: {len(X_pru)} · cancelan en prueba: {y_pru.sum()}")

def informe(nombre, pred_ent, pred_pru):
    atrapa = ((pred_pru == 1) & (y_pru == 1)).sum()
    print(f"{nombre:<30} aciertos: entrenamiento {(pred_ent == y_ent).mean():6.1%}"
          f" | prueba {(pred_pru == y_pru).mean():6.1%} | atrapa {atrapa} de {y_pru.sum()}")

informe("Nadie cancela", y_ent * 0, y_pru * 0)
informe("Regla: 2 o más reclamos", (X_ent.reclamos_90d >= 2).astype(int),
        (X_pru.reclamos_90d >= 2).astype(int))
for profundidad in [None, 4]:
    arbol = DecisionTreeClassifier(max_depth=profundidad, random_state=42).fit(X_ent, y_ent)
    informe(f"Árbol, profundidad {profundidad or 'sin límite'}", arbol.predict(X_ent), arbol.predict(X_pru))
```

2. Córrelo:

```
# Windows
python memoriza.py

# macOS y Linux
python3 memoriza.py
```

3. Anota, para cada fila, los aciertos en entrenamiento y en prueba, y cuántos de los 687 clientes que cancelan en la prueba atrapa.

**Qué observar:** «nadie cancela» acierta 86,3 % y no atrapa a nadie. La regla de Fernando acierta menos (80,2 %) pero atrapa a 144. El árbol sin límite acierta 100 % en entrenamiento y 79,1 % en prueba: memorizó a los 15.000 clientes y con los nuevos le va peor que a no hacer nada. El árbol de profundidad 4 acierta casi lo mismo en los dos conjuntos (86,6 % y 86,5 %): generaliza, pero solo atrapa a 22, porque con tan pocos clientes que cancelan casi siempre le conviene decir «se queda». La exactitud no alcanza para juzgar este problema: el capítulo 03 empieza a resolverlo y el capítulo 05 lo resuelve del todo. Las cifras pueden variar en algún decimal con otras versiones de scikit-learn.

> **En la práctica.** **La primera reunión.** Ximena le mostró a Fernando las cuatro filas de `memoriza.py`. Él preguntó por qué el árbol «perfecto» era el peor, y ella lo explicó con el estudiante que memoriza el examen viejo. Acordaron tres cosas para el resto del proyecto: ningún modelo se presenta sin su resultado en datos que no vio, la marca a superar es la regla de los reclamos, y el éxito se mide en dinero salvado. Joaquín quedó en revisar de dónde salían `gestion_retencion` y `dias_sin_pago`. Lo primero que Ximena va a probar es la herramienta más vieja y más útil del oficio: la regresión.

## La idea clave

Aprender de los datos es encontrar, a partir de ejemplos con su respuesta, una regla que acierte en casos que el modelo no vio. Según haya o no etiqueta, el aprendizaje es supervisado o no supervisado; según la etiqueta sea un número o una clase, el problema es de regresión o de clasificación. Memorizar no es aprender: un modelo demasiado flexible acierta todo en entrenamiento y falla con los datos nuevos (sobreajuste), y uno demasiado simple falla en los dos (subajuste). Por eso el éxito se mide siempre en un conjunto de prueba que se guarda bajo llave, contra una línea base, siguiendo un flujo que empieza en la decisión del negocio.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre una variable y una etiqueta?**
  Respuesta: Las variables describen cada caso (contrato, antigüedad, reclamos) y están disponibles al predecir; la etiqueta es la respuesta que se quiere predecir (si canceló), conocida solo para los casos del pasado.
- **Predecir cuántos minutos durará una visita técnica, ¿es regresión o clasificación?**
  Respuesta: Regresión: la respuesta es un número que puede tomar muchos valores.
- **Un modelo acierta 99 % en entrenamiento y 70 % en prueba. ¿Qué le pasa?**
  Respuesta: Sobreajuste: aprendió el ruido de los datos de entrenamiento y no generaliza. La brecha grande entre los dos resultados es la señal.
- **¿Por qué el conjunto de prueba se usa una sola vez, al final?**
  Respuesta: Porque si se mira, se ajusta el modelo y se vuelve a mirar, la prueba deja de ser datos que el modelo no vio y su resultado queda inflado.
- **Si solo el 13,7 % de los clientes cancela, ¿qué exactitud tiene decir que nadie cancela, y por qué no sirve?**
  Respuesta: 86,3 %. No sirve porque no encuentra a ninguno de los clientes que se van, que son justamente los que importan.
- **¿Por qué la fecha de corte es parte de la definición del problema?**
  Respuesta: Porque fija qué se sabía al momento de predecir: las variables deben describir al cliente ese día, y la etiqueta, lo que pasó después. Sin ella se cuela información del futuro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Quién usó por primera vez la expresión *machine learning* y qué programa construyó para demostrarla?
   Pista: busca «Arthur Samuel» y «damas».
2. ¿Qué dice el teorema «no hay almuerzo gratis» (*no free lunch*) sobre elegir un algoritmo de aprendizaje?
   Pista: busca «Wolpert no free lunch theorem».
3. ¿Qué son el aprendizaje semisupervisado y el autosupervisado, y por qué importan cuando etiquetar es caro?
   Pista: busca «self-supervised learning».
4. ¿Qué es la navaja de Ockham y cómo se relaciona con preferir modelos simples?
5. ¿Qué fue el concurso Netflix Prize y por qué la empresa no llevó a producción la solución ganadora tal cual?
   Pista: busca «Netflix Prize engineering cost».

## Para saber más

### Para saber más

- [An Introduction to Statistical Learning](https://www.statlearning.com/) · el libro de referencia del curso, gratuito, con ediciones en R y en Python, en inglés
- [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) · 43 reglas prácticas de Google para proyectos reales, en inglés
- [Underfitting vs. Overfitting](https://scikit-learn.org/stable/auto_examples/model_selection/plot_underfitting_overfitting.html) · el ejemplo de scikit-learn con polinomios de grado creciente, en inglés
- [Google Flu Trends](https://en.wikipedia.org/wiki/Google_Flu_Trends) · la historia del caso, con enlaces al análisis de 2014 en Science, en inglés
