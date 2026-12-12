# Aprendizaje automático

> Cómo aprende una máquina de los datos: regresión, clasificación, validación, métricas, árboles y ensambles, SVM, aprendizaje no supervisado, pipelines e interpretabilidad, y su uso contra el fraude y el riesgo con grafos, biometría conductual, telemática y reservas siniestro a siniestro, con scikit-learn corriendo en la página.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/aprendizaje-estadistico/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/temario.html.

## Parte 1 · Aprender de los datos

Qué significa aprender y los primeros modelos para predecir un número o una clase.

### 01. Qué es aprender de los datos

Supervisado y no supervisado, memorizar frente a generalizar, y el flujo de un proyecto.

- Programar reglas frente a aprender de ejemplos
- Supervisado, no supervisado y por refuerzo (este último está en Aprendizaje por refuerzo)
- Regresión y clasificación
- Generalizar: el objetivo es acertar en datos que el modelo no vio
- Sobreajuste y subajuste
- El flujo de un proyecto de aprendizaje automático
- Los clientes que cancelan: el ejemplo que recorre el curso

**Laboratorios**

- Un modelo que memoriza y otro que generaliza: sube la complejidad y mira el error en datos nuevos
- Clasifica diez problemas de negocio: ¿regresión, clasificación o agrupamiento?

**Lo que te llevas:** Medir el éxito en datos que el modelo no vio.

### 02. Regresión predictiva y regularización

La regresión usada para predecir y cómo ridge y lasso la frenan cuando hay muchas variables.

- La regresión lineal como predictor (la teoría y la inferencia están en Modelos lineales)
- Función de pérdida y descenso de gradiente
- Variables polinómicas e interacciones
- Demasiadas variables: por qué el modelo se descontrola
- Ridge: encoger los coeficientes
- Lasso: apagar variables, y la red elástica

**Laboratorios**

- La penalización que encoge coeficientes: mueve lambda y mira cómo cada coeficiente va a cero
- Ajusta un polinomio de grado creciente y mira el error de entrenamiento y de prueba

**Lo que te llevas:** Regularizar para cambiar un poco de sesgo por mucha menos varianza.

### 03. Clasificación: logística, k vecinos y Bayes ingenuo

Tres maneras de separar clases y las fronteras de decisión que dibuja cada una.

- Qué es una frontera de decisión
- Regresión logística: probabilidades en lugar de números
- k vecinos más cercanos: decidir por parecido
- Bayes ingenuo: probabilidades que se multiplican
- Más de dos clases: uno contra todos y *softmax*
- Clases desbalanceadas: pocos clientes cancelan

**Laboratorios**

- Fronteras de decisión que se mueven: cambia el modelo y k, y mira la frontera sobre los puntos
- Pon puntos en el plano con el ratón y mira cómo clasifica cada modelo

**Lo que te llevas:** Cada clasificador dibuja una frontera distinta: elegir es elegir su forma.

## Parte 2 · Medir con honestidad

Validar sin engañarse, elegir la métrica que importa al negocio y diagnosticar si falta modelo o faltan datos.

### 04. Validación: entrenamiento, validación y prueba

Particiones, validación cruzada y la fuga de datos que infla los resultados.

- Entrenamiento, validación y prueba: tres conjuntos, tres usos
- Validación cruzada de k pliegues
- Particiones estratificadas, por grupo y en el tiempo
- Elegir hiperparámetros: búsqueda en rejilla y aleatoria
- Fuga de datos: la información del futuro que se cuela
- El conjunto de prueba se usa una sola vez

**Laboratorios**

- El error que se esconde con una mala partición: separa al azar o por cliente y compara
- Validación cruzada animada: mira rotar los pliegues y el promedio que resulta

**Lo que te llevas:** Validación cruzada y un conjunto de prueba que no se toca hasta el final.

### 05. Métricas: matriz de confusión, ROC y calibración

Precisión, exhaustividad, curvas ROC y PR, calibración y el costo de cada error.

- La matriz de confusión
- Exactitud, precisión, exhaustividad y F1
- El umbral de decisión
- Curva ROC y área bajo la curva; curva de precisión y exhaustividad
- Calibración: cuando el modelo dice 70 %, ¿pasa 70 % de las veces?
- Métricas de regresión: MAE, RMSE y R²
- El costo de cada error: elegir la métrica por el negocio

**Laboratorios**

- Mueve el umbral y mira la matriz de confusión y el punto sobre la curva ROC
- Asigna un costo a cada error y encuentra el umbral que da más ganancia

**Lo que te llevas:** La métrica se elige por el costo de los errores, no por costumbre.

### 06. Sesgo y varianza, y curvas de aprendizaje

Diagnosticar si al modelo le faltan datos o le falta capacidad.

- El dilema sesgo y varianza
- Curvas de validación: el error contra la complejidad
- Curvas de aprendizaje: el error contra la cantidad de datos
- Diagnosticar: ¿más datos, más variables o un modelo distinto?
- El doble descenso en los modelos grandes (se profundiza en Aprendizaje profundo)

**Laboratorios**

- La curva que dice si faltan datos o falta modelo: agrega datos y complejidad y mira las dos curvas
- Entrena el mismo modelo en cien muestras distintas y mira la dispersión de sus predicciones

**Lo que te llevas:** Leer las curvas antes de decidir qué cambiar.

## Parte 3 · Modelos más potentes

Árboles que se combinan, márgenes amplios con kernels y la estructura que aparece sin etiquetas.

### 07. Árboles y ensambles: bosques y boosting

Un árbol que pregunta, un bosque que vota y el boosting que corrige errores: XGBoost y LightGBM.

- Árboles de decisión: preguntas que parten los datos
- Impureza, ganancia y poda
- *Bagging* y bosques aleatorios
- *Boosting*: AdaBoost y *gradient boosting*
- XGBoost, LightGBM y CatBoost
- Por qué los ensambles de árboles ganan en datos tabulares

**Laboratorios**

- Un árbol que crece: mueve la profundidad y mira las particiones del plano
- Un bosque que vota: mira la predicción de cada árbol y el voto final
- *Boosting* paso a paso: cada árbol nuevo corrige los residuos del anterior

**Lo que te llevas:** Combinar muchos modelos débiles en uno fuerte.

### 08. Máquinas de soporte vectorial y kernels

El margen más ancho posible y el truco que separa lo que no se separa en el plano.

- El hiperplano de margen máximo
- Vectores de soporte: los puntos que importan
- Margen suave y el parámetro C
- El truco del kernel: polinómico y gaussiano
- SVM para regresión
- Cuándo usar SVM hoy

**Laboratorios**

- El truco del kernel en 2D y 3D: levanta los puntos y mira aparecer el plano que los separa
- Mueve C y gamma y mira cómo cambian el margen y los vectores de soporte

**Lo que te llevas:** Separar en un espacio más grande sin calcularlo: el truco del kernel.

### 09. Aprendizaje no supervisado: agrupar y reducir dimensión

k-means, jerárquico, DBSCAN, PCA, t-SNE y UMAP.

- Agrupar sin etiquetas: qué es un buen grupo
- k-means y cómo elegir k: codo y silueta
- Agrupamiento jerárquico y dendrogramas
- DBSCAN: grupos por densidad y ruido
- PCA: reducir dimensión conservando la varianza (la teoría está en Multivariante)
- t-SNE y UMAP para ver datos de muchas dimensiones
- Detección de anomalías

**Laboratorios**

- k-means paso a paso: asigna, mueve los centros y repite hasta que se estabilicen
- Los mismos datos con k-means y DBSCAN: dónde acierta y dónde falla cada uno
- PCA en vivo: gira los datos y mira cuánta varianza explica cada componente

**Lo que te llevas:** Agrupar y reducir dimensión para descubrir estructura sin etiquetas.

## Parte 4 · Del cuaderno al proyecto

Preparar las variables, armar pipelines sin fugas, explicar las predicciones y reunir los patrones del oficio.

### 10. Ingeniería de variables y pipelines con scikit-learn

Escalar, codificar, imputar y crear variables dentro de un pipeline que no filtra información.

- Escalar y normalizar: quién lo necesita y quién no
- Codificar categorías: *one-hot*, ordinal y por objetivo
- Imputar faltantes dentro del modelo
- Crear variables: fechas, proporciones, agregados por cliente
- Seleccionar variables
- `Pipeline` y `ColumnTransformer` en scikit-learn
- Por qué el pipeline evita la fuga de datos

**Laboratorios**

- Un pipeline que se arma por bloques: agrega pasos y mira la tabla que entra al modelo
- Escalar antes o después de partir: el resultado inflado por la fuga

**Lo que te llevas:** Todo el preprocesamiento dentro del pipeline, ajustado solo con datos de entrenamiento.

### 11. Interpretabilidad: explicar un modelo y una predicción

Importancia de variables, dependencia parcial, SHAP y sus límites.

- Por qué explicar: confianza, depuración y regulación (la equidad está en IA responsable)
- Modelos interpretables por diseño
- Importancia por permutación
- Dependencia parcial y curvas ICE
- SHAP: repartir una predicción entre las variables
- LIME y los contrafactuales
- Lo que una explicación no dice: correlación no es causa

**Laboratorios**

- Explica una predicción: elige un cliente y mira cuánto empuja cada variable hacia cancelar
- Dependencia parcial: mueve una variable y mira cómo cambia la predicción promedio

**Lo que te llevas:** Explicar lo global con importancias y lo individual con SHAP.

### 12. Patrones de modelos de aprendizaje automático

Línea base primero, pipelines, validación anidada y *stacking*, y el proyecto completo.

- Línea base primero: el modelo más simple que hay que superar
- *Pipelines* de preprocesamiento
- Validación cruzada anidada: elegir y evaluar sin engañarse
- *Bagging* y *stacking*
- El proyecto de los clientes que cancelan, de punta a punta
- Prompts para generar un modelo sin engañarse: pipeline sin fuga de datos, validación correcta, línea base y la métrica que importa al negocio
- Lo que sigue: redes neuronales en Aprendizaje profundo y producción en IA en producción (MLOps)

**Laboratorios**

- Validación anidada frente a simple: mira cuánto se infla el resultado cuando se elige y evalúa con los mismos datos
- Arma un *stacking* con tres modelos y compáralo contra la línea base

**Lo que te llevas:** Línea base primero, pipelines, validación anidada y *stacking*.

## Parte 5 · Aprendizaje automático contra el fraude y el riesgo

Datos que no caben en una tabla simple: relaciones entre cuentas, el ritmo con que alguien escribe, la señal de un viaje en auto y la historia de cada siniestro abierto.

### 13. Grafos y redes para detectar fraude

Transacciones y relaciones dibujadas como un grafo: quién conecta a quién, qué grupos aparecen y cómo convertir esa estructura en variables para un modelo.

- Del registro suelto a la red: cuentas, teléfonos, dispositivos y direcciones como nodos y aristas (los recorridos de grafos están en Algoritmos y estructuras de datos)
- Centralidad: grado, intermediación y PageRank para encontrar el nodo que lo une todo
- Detección de comunidades: Louvain y el grupo que se conecta demasiado entre sí
- Propagación de etiquetas: del fraude confirmado a sus vecinos sospechosos
- Características de grafo para un modelo: grado, vecinos marcados, tamaño de la comunidad y su lugar en un ensamble de árboles
- Redes de mulas y anillos de fraude: el dinero en cadena y los siniestros que chocan siempre entre sí
- Validar sin fugas cuando los datos están conectados: partir por comunidad y por tiempo
- Lo que sigue: las redes neuronales de grafos (GNN), que aprenden directamente sobre la red, quedan fuera de este curso

**Laboratorios**

- Red de mulas: explora un grafo de cuentas, teléfonos y dispositivos, ordena los nodos por centralidad y mira cuántas cuentas quedan aisladas al quitar el primero
- Comunidades en vivo: corre la detección de comunidades sobre un mes de siniestros conectados y mira aparecer el anillo que se repite
- Propagación de etiquetas paso a paso: marca dos cuentas como fraude y mira cómo la sospecha se extiende y se diluye en cada salto

**Lo que te llevas:** El fraude organizado se esconde en las relaciones: medirlas como variables vuelve visible lo que una fila sola no muestra.

### 14. Biometría conductual y huella del dispositivo

Cómo escribe, toca y mueve el teléfono una persona, y qué dice el dispositivo con que entra, convertidos en un modelo que la compara con su propio perfil.

- La analogía de la firma: no importa qué escribes, sino cómo lo escribes
- Señales de tecleo, ratón y toque: tiempos entre teclas, presión, trayectorias y ritmo
- La huella del dispositivo y de la sesión: navegador, sistema, red, emuladores y su estabilidad en el tiempo
- Un usuario contra su propio perfil: detección de anomalías con una sola clase y distancias al comportamiento habitual
- Pocos ejemplos por persona: perfiles que se arman con las primeras sesiones y se actualizan
- La puntuación de riesgo de la sesión: combinar comportamiento, dispositivo y contexto en un número que decide
- Privacidad y consentimiento: qué se mide, qué se guarda y por cuánto tiempo (a fondo en Protección de datos)

**Laboratorios**

- ¿Es la misma persona?: escribe una frase varias veces, arma tu perfil de tecleo y mira cómo se separa del de otra persona o de un robot
- Huella del dispositivo: cambia el navegador, la red, el idioma y la zona horaria de una sesión y mira cuánto se aleja del perfil y cuánto sube el riesgo

**Lo que te llevas:** Comparar a cada persona contra sí misma: lo raro se define por su historia, no por la del promedio.

### 15. Datos de sensores y telemática

De la señal cruda del acelerómetro y el GPS a un puntaje de manejo que se valida contra los siniestros reales.

- La señal de manejo: acelerómetro, giroscopio y GPS, con su frecuencia y su ruido
- Limpiar la señal: saltos de GPS, filtros que suavizan y la orientación del teléfono
- Segmentar en viajes: cuándo empieza, cuándo termina y quién manejaba
- Características del viaje: frenadas y aceleraciones bruscas, velocidad, curvas, horario y uso del teléfono
- Del viaje al conductor: agregar semanas de viajes en un puntaje estable
- Validar contra siniestros: frecuencia por grupo de puntaje, curva de concentración y estabilidad en el tiempo

**Laboratorios**

- Del acelerómetro a la frenada: mueve el umbral y la ventana sobre una señal de viaje simulada y mira cuántas frenadas bruscas cuenta y cuántas son baches
- Segmentación de viajes: ajusta el tiempo de parada que corta un viaje y mira cómo cambian el número de viajes y sus características
- Del puntaje al siniestro: agrupa a mil conductores simulados por puntaje y mira si la frecuencia de siniestros sube de grupo en grupo

**Lo que te llevas:** Una señal de sensor vale lo que vale su limpieza: primero segmentar y limpiar, después modelar, y siempre validar contra el resultado real.

### 16. Reservas siniestro a siniestro con aprendizaje automático

Del triángulo que suma todo al modelo que mira cada siniestro abierto: cuánto costará al final, cuándo se cerrará y qué gana frente al *chain ladder*.

- Del triángulo al modelo individual: qué se pierde al sumar y qué se gana al mirar cada caso (el triángulo a fondo está en Teoría del riesgo, cap. 10 «Reservas estocásticas: triángulos, *chain ladder*, Mack y *bootstrap*»)
- Las características de cada siniestro abierto: ramo, cobertura, edad del caso, pagos y reserva del ajustador hasta hoy
- Predecir el costo final: el objetivo, las colas largas y la validación en el tiempo
- Predecir el tiempo de cierre: datos censurados y análisis de supervivencia
- Árboles potenciados con censura: los casos que todavía no terminan también enseñan
- Comparar con *chain ladder*: misma cartera, dos reservas y dónde se separan
- Del modelo a la reserva: sumar casos, agregar los siniestros no avisados y explicar el número al actuario

**Laboratorios**

- Triángulo frente a caso a caso: corta la historia en una fecha, estima la reserva con los dos métodos y compáralas con lo que de verdad se pagó
- Censura en vivo: mira cómo cambia el tiempo de cierre estimado si se ignoran o se usan los siniestros todavía abiertos

**Lo que te llevas:** Mirar cada siniestro no reemplaza al triángulo: lo contrasta, y la censura se modela en lugar de tirarse.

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

---

# Regresión predictiva y regularización

*La regresión lineal es el primer modelo que conviene probar cuando se predice un número, y el más fácil de entender. Este capítulo la usa para predecir el consumo de cada cliente, muestra cómo aprende con una función de pérdida y el descenso de gradiente, y cómo ridge y lasso la frenan cuando hay muchas variables para pocos datos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html.

## La regresión lineal como predictor

Fernando llegó con una sospecha. Varios clientes que cancelaron el mes pasado tenían el plan Básico, el de 100 Mbps, y en la llamada de salida dijeron lo mismo: «el internet ya no me alcanza». Ximena lo comprobó en los datos: de los 5.596 clientes con plan Básico, los 1.354 que consumen más de 320 GB al mes cancelan el 20,7 %; los demás, el 14,6 %. El plan les quedó chico. Fernando quiere ofrecerles un cambio de plan antes de que se cansen, y para eso necesita saber cuánto va a consumir cada cliente. La respuesta es un número: es un problema de regresión.

> **Imagínalo así.** Un taxista experimentado calcula la tarifa antes de llegar: un banderazo fijo, más tanto por kilómetro, más tanto por minuto de tráfico. No conoce la fórmula del taxímetro, pero de tanto ver viajes aprendió cuánto pesa cada cosa. La regresión lineal hace lo mismo con los datos: encuentra un punto de partida y cuánto suma cada variable.

La **regresión lineal** (*linear regression*) predice un número como una suma ponderada de las variables:

$$
\hat{y} = b_0 + b_1 x_1 + b_2 x_2 + \dots + b_p x_p
$$

$\hat{y}$ (se lee «y sombrero») es la predicción: los GB que consumirá el cliente. Cada $x$ es una variable (personas en el hogar, velocidad del plan, antigüedad…), cada $b$ es su **coeficiente** (*coefficient*), cuánto suma o resta esa variable, y $b_0$ es el **intercepto** (*intercept*), el punto de partida. Entrenar el modelo es encontrar los coeficientes que mejor reproducen los consumos conocidos.

En estadística, la regresión se usa también para otra cosa: para **inferir**, es decir, para decir si el efecto de una variable es real o puede ser casualidad, con intervalos de confianza y pruebas. Esa mirada, con sus supuestos y demostraciones, está en el curso de [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/temario.html). Aquí importa la otra: la regresión como **predictor** (*predictor*), juzgada solo por cuánto acierta con clientes que no vio.

Para que los efectos de este capítulo se vean con claridad, Ximena entrena con una muestra pequeña, de 300 clientes, y mide con otros 5.000. Es la situación de cualquier proyecto que empieza con pocos datos. Usa 16 variables: 12 numéricas y 4 categóricas (tipo de cliente, región, contrato y método de pago), convertidas en columnas de ceros y unos. Para medir el error usa dos cifras que el capítulo 05 explica a fondo:

- El **error absoluto medio** o **MAE** (*Mean Absolute Error*): cuántos GB se equivoca el modelo, en promedio, con cada cliente.
- El **coeficiente de determinación** o **R²** (*R squared*): qué parte de la variación del consumo explica el modelo. 1 es perfecto; 0 es lo mismo que predecir el promedio para todos; puede ser negativo si el modelo es peor que eso.

Los resultados, en los 5.000 clientes de prueba:

| Modelo | MAE | R² |
|---|---|---|
| Línea base: predecir el promedio (276,7 GB) para todos | 105,1 GB | 0 |
| Regresión lineal con las 16 variables | 74,3 GB | 0,458 |

La regresión baja el error en casi un tercio. No es un modelo perfecto, y no puede serlo: dos hogares con el mismo plan y las mismas personas consumen distinto por razones que no están en los datos. Lo importante es que el R² en entrenamiento (0,492) se parece al de prueba (0,458): el modelo no memorizó.

## Función de pérdida y descenso de gradiente

¿Cómo encuentra el modelo los coeficientes? Necesita dos cosas: una forma de medir qué tan mal lo hace con unos coeficientes dados, y una forma de mejorarlos.

Lo primero es la **función de pérdida** (*loss function*), un número que resume todos los errores. En regresión, la más usada es el **error cuadrático medio** o **MSE** (*Mean Squared Error*):

$$
\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}\left(y_i - \hat{y}_i\right)^2
$$

Para cada cliente $i$ se toma el error (consumo real $y_i$ menos predicción $\hat{y}_i$), se eleva al cuadrado para que los errores por arriba y por abajo no se cancelen, y se promedia. Elevar al cuadrado tiene otra consecuencia: un error de 100 GB pesa cuatro veces más que uno de 50. Entrenar es encontrar los coeficientes que hacen la pérdida lo más chica posible.

> **Imagínalo así.** Estás en una montaña, de noche, con niebla, y quieres bajar al valle. No ves el valle, pero sientes con los pies hacia dónde baja el terreno. Das un paso en esa dirección, vuelves a tantear, das otro. Donde la pendiente es fuerte, los pasos rinden mucho; cerca del fondo, casi nada. Si das pasos enormes, puedes saltar por encima del valle y terminar en la ladera de enfrente.

Para la regresión lineal existe una fórmula que da los coeficientes exactos de una vez, el método de **mínimos cuadrados** (*least squares*), y es lo que usa `LinearRegression` de scikit-learn. Pero casi todos los demás modelos, desde la regresión logística del capítulo 03 hasta las redes neuronales, no tienen fórmula. Aprenden con el **descenso de gradiente** (*gradient descent*), la montaña de la analogía:

1. Se empieza con coeficientes cualesquiera.
2. Se calcula la pérdida.
3. Se calcula el **gradiente** (*gradient*): hacia dónde y cuánto sube la pérdida si se mueve cada coeficiente un poquito. Es la pendiente bajo los pies.
4. Se mueve cada coeficiente un paso en sentido contrario, de tamaño **tasa de aprendizaje** (*learning rate*) por gradiente.
5. Se repite hasta que la pérdida casi no baje.

*Diagrama: **El descenso de gradiente.** A la izquierda, la pérdida (eje vertical) para cada valor de un coeficiente (eje horizontal): una curva en forma de U con el mínimo abajo. Los círculos numerados son los pasos del algoritmo: el primero está en una ladera empinada y da un salto largo; a medida que se acerca al fondo, la pendiente se suaviza y los pasos se acortan solos. A la derecha, las cuatro acciones que se repiten en cada vuelta: predecir, medir la pérdida, calcular el gradiente y dar un paso en sentido contrario. Con muchos coeficientes la curva es una superficie de muchas dimensiones, pero el método es el mismo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-diagrama-1))

La tasa de aprendizaje es el primer **hiperparámetro** (*hyperparameter*) del curso: un valor que no se aprende de los datos, sino que se elige antes de entrenar. Muy chica, el modelo tarda una eternidad en llegar al fondo; muy grande, salta de un lado al otro y nunca baja. En scikit-learn, `SGDRegressor` entrena una regresión lineal con descenso de gradiente y deja elegir esa tasa. El cálculo del gradiente usa derivadas; si quieres ver de dónde salen, están en [Mate para ML](https://aaramirez.github.io/mate/).

## Variables polinómicas e interacciones

«Lineal» no quiere decir que el modelo solo dibuje rectas. Quiere decir que es lineal en los coeficientes: cada coeficiente multiplica algo y los resultados se suman. Ese «algo» puede ser una variable transformada.

El consumo crece rápido los primeros meses de un cliente, mientras se acostumbra al servicio, y después se estabiliza. Una recta no puede dibujar esa curva: dice que cada mes de antigüedad suma lo mismo, el primero y el cuadragésimo. Pero si se agregan como variables nuevas la antigüedad al cuadrado y al cubo, la suma ponderada puede doblarse:

$$
\hat{y} = b_0 + b_1\,\text{antigüedad} + b_2\,\text{antigüedad}^2 + b_3\,\text{antigüedad}^3
$$

A esto se le llama **variables polinómicas** (*polynomial features*), y el exponente más alto es el **grado** (*degree*) del polinomio. Hay un segundo truco del mismo tipo: la **interacción** (*interaction*), el producto de dos variables. Un negocio con plan de 1.000 Mbps no consume como «un negocio» más «un plan de 1.000 Mbps»: la velocidad pesa más en los negocios que en los hogares. La variable `negocio × velocidad` le permite al modelo aprender ese efecto combinado.

En scikit-learn, `PolynomialFeatures(2)` crea de una vez todos los cuadrados y todos los productos de a pares. Cuidado con lo que eso significa: con las 21 columnas de Ximena, el grado 2 produce 252.

> **Laboratorio interactivo: Ajusta un polinomio de grado creciente y mira el error de entrenamiento y de prueba**
>
> Los puntos azules son 15 hogares de 3 personas con plan Estándar; los grises, otros mil para probar. Sube el grado y mira cómo la curva se dobla: primero sigue la subida de los primeros meses, después persigue cada punto azul. Compara las dos curvas de error y cambia a 60 clientes para entrenar.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-lab-2

Con 15 hogares, el polinomio de grado 5 es el mejor en prueba (59 GB de error medio frente a 77 del grado 0). Desde el grado 8 el error de prueba se dispara, aunque el de entrenamiento sigue bajando. Con 60 hogares, los grados altos se portan mucho mejor: con más ejemplos, la curva tiene menos libertad para perseguir el ruido. Es el sobreajuste del capítulo 01, ahora con un número que lo controla.

## Demasiadas variables: por qué el modelo se descontrola

Ximena hizo la prueba con sus 300 clientes: todas las variables, sus cuadrados y sus productos, 252 columnas. El resultado parece un error de cálculo:

| Modelo | Variables | R² entrenamiento | R² prueba | MAE prueba |
|---|---|---|---|---|
| Lineal | 21 | 0,492 | 0,458 | 74,3 GB |
| Polinomio de grado 2 | 252 | 0,894 | **−2,162** | 176,7 GB |

En entrenamiento, el polinomio explica casi el 90 % de la variación. En prueba, el R² es negativo: predice mucho peor que dar el promedio a todos. Con 252 coeficientes para 300 clientes, el modelo tiene casi un botón para cada cliente y los usa para pasar cerca de cada uno, ruido incluido.

> **Imagínalo así.** Con dos puntos se traza una recta exacta; con tres, una parábola exacta. Con tantos coeficientes como datos, siempre hay una curva que pasa por todos. Que pase por todos no dice nada sobre la curva verdadera: dice que tenías demasiados botones para tan pocos puntos.

Hay un segundo problema, más silencioso, y aparece incluso en la regresión lineal simple. Mira dos de sus coeficientes:

| Variable | Coeficiente en la regresión lineal |
|---|---|
| `velocidad_mbps` | +190,9 GB |
| `precio_plan` | −154,7 GB |

¿Un plan más caro hace consumir 155 GB menos? No. Las dos variables salen del plan: el de 100 Mbps cuesta US$ 20, el de 1.000 Mbps cuesta US$ 60. Dicen casi lo mismo, y cuando dos variables están tan relacionadas, el modelo puede darle mucho a una y quitarle casi lo mismo a la otra sin que la pérdida cambie. A eso se le llama **colinealidad** (*collinearity*). Con otros 300 clientes, los dos coeficientes podrían salir con otros valores, incluso con los signos al revés.

Los dos problemas tienen el mismo nombre técnico: **varianza** (*variance*). Un modelo tiene varianza alta cuando su resultado cambia mucho si se entrena con otra muestra de los mismos datos. Su contrario es el **sesgo** (*bias*): el error que comete un modelo por ser demasiado simple, incluso con datos infinitos. La recta que no puede doblarse para seguir los primeros meses tiene sesgo; el polinomio de 252 variables, varianza.

*Diagrama: **Sesgo y varianza en tres dianas.** Imagina que entrenas el mismo modelo cien veces, cada vez con otra muestra de 300 clientes, y que cada cruz es la predicción que da para un mismo cliente; el centro verde es su consumo real. A la izquierda, el modelo sin freno: en promedio apunta al centro, pero cada cruz cae lejos (poco sesgo, mucha varianza). Al centro, el modelo regularizado: las cruces quedan un poco corridas del centro, pero muy juntas (un poco de sesgo, poca varianza): en conjunto, se equivoca menos. A la derecha, un modelo demasiado frenado: todas las cruces juntas y lejos (subajuste). El capítulo 06 mide este dilema con curvas.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-diagrama-3))

La salida natural sería usar menos variables, pero ¿cuáles? Probar todas las combinaciones de 252 variables es imposible. La **regularización** (*regularization*) resuelve el problema de otra forma: deja todas las variables, pero le cobra al modelo por usar coeficientes grandes.

## Ridge: encoger los coeficientes

**Ridge** (también llamada regresión de cresta o regularización L2) cambia lo que el modelo minimiza. Ya no busca solo la pérdida más chica, sino la pérdida más una penalización por el tamaño de los coeficientes:

$$
\text{pérdida} + \lambda \sum_{j=1}^{p} b_j^2
$$

La letra $\lambda$ (lambda) es la fuerza de la penalización, otro hiperparámetro. Con $\lambda = 0$ es la regresión de siempre. Con $\lambda$ grande, cualquier coeficiente grande cuesta caro, y el modelo prefiere repartir el efecto entre varias variables y mantener todos los coeficientes chicos. Con $\lambda$ enorme, todos los coeficientes se acercan a cero y el modelo predice el promedio para todos.

> **Imagínalo así.** Piensa en cada coeficiente atado a cero con un elástico. Sin elástico ($\lambda = 0$), cada uno se va adonde mejor ajusta los datos, aunque sea lejísimos. Con un elástico firme, solo se aleja de cero un coeficiente que de verdad lo vale, y dos variables gemelas, como la velocidad y el precio, terminan tirando juntas en vez de pelearse.

Dos detalles prácticos:

- **Escalar antes.** La penalización suma los coeficientes al cuadrado, y el tamaño de un coeficiente depende de las unidades de su variable: el coeficiente de la velocidad en Mbps es mil veces más chico que en Gbps. Por eso las variables se **estandarizan** (*standardize*) antes, llevándolas a media 0 y desviación 1 con `StandardScaler`. Así la penalización trata a todas por igual. El capítulo 10 explica cómo hacerlo sin filtrar información de la prueba.
- **Elegir λ con validación cruzada.** No se elige mirando la prueba. `RidgeCV` prueba una lista de valores con **validación cruzada** (*cross-validation*) sobre los datos de entrenamiento y se queda con el mejor. La validación cruzada es el tema del capítulo 04; por ahora basta saber que reparte el entrenamiento en partes y usa cada una, por turnos, como prueba interna.

En scikit-learn el parámetro se llama `alpha`, no `lambda`, porque `lambda` es una palabra reservada de Python.

> **Laboratorio interactivo: La penalización que encoge coeficientes: mueve lambda y mira cómo cada coeficiente va a cero**
>
> Son 300 clientes y 11 variables estandarizadas: en azul las que explican el consumo, en rojo el precio (que repite a la velocidad) y en gris las que no influyen. Con ridge, sube λ y mira cómo se encogen todos a la vez. Después cambia a lasso y mira cuáles caen a cero primero. Fíjate en el error con clientes nuevos.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-lab-1

Con el polinomio de 252 variables, `RidgeCV` eligió una penalización fuerte (`alpha` = 412) y el R² en prueba pasó de −2,162 a 0,311. Es un rescate enorme, pero todavía queda por debajo de la regresión lineal simple (0,458): ridge achica los 252 coeficientes, pero no se libra de ninguno, y la mayoría eran ruido.

## Lasso: apagar variables, y la red elástica

**Lasso** (*Least Absolute Shrinkage and Selection Operator*, operador de selección y contracción por mínimo absoluto, o regularización L1) cambia el cuadrado por el valor absoluto:

$$
\text{pérdida} + \lambda \sum_{j=1}^{p} |b_j|
$$

El cambio parece menor y tiene una consecuencia grande: lasso lleva muchos coeficientes a **cero exacto**. Un coeficiente en cero es una variable que el modelo dejó de usar. Lasso, entonces, regulariza y además **selecciona variables** (*feature selection*).

> **Imagínalo así.** Ridge es un impuesto proporcional al cuadrado de lo que ganas: todos pagan, nadie queda en cero, y los que ganan mucho pagan muchísimo. Lasso es una cuota fija por cada peso: a los que ganan poco no les conviene seguir en el negocio y cierran. Las variables que aportan poco, cierran.

La razón geométrica se ve mejor en un dibujo con solo dos coeficientes.

*Diagrama: **Por qué lasso deja coeficientes en cero y ridge no.** En cada plano, el eje horizontal es el coeficiente de la velocidad y el vertical, el del precio. El punto rojo de la derecha es la solución sin freno, y las elipses a su alrededor son combinaciones de coeficientes con la misma pérdida: cuanto más lejos del punto, más pérdida. La regularización obliga a quedarse dentro de la figura azul. Ridge la convierte en un círculo, y la primera elipse que lo toca lo hace en un punto cualquiera del borde, con los dos coeficientes distintos de cero. Lasso la convierte en un rombo con esquinas sobre los ejes, y la elipse casi siempre toca primero una esquina: allí el coeficiente del precio vale exactamente cero.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-diagrama-2))

Los resultados de Ximena con lasso:

| Modelo | R² prueba | MAE prueba | Coeficientes en cero |
|---|---|---|---|
| Polinomio de grado 2 + lasso (`alpha` = 5,6) | 0,433 | 75,9 GB | 205 de 252 |
| Lineal + lasso (`alpha` = 2,9) | 0,451 | 74,5 GB | 13 de 21 |

Con el polinomio, lasso se quedó con 47 de las 252 variables y llevó el R² de −2,162 a 0,433. Con las variables lineales, apagó 13 de 21: `precio_plan` (repetía a la velocidad), la región, el contrato, el método de pago, las caídas, las llamadas, el uso de la app y las facturas tarde. Se quedaron las personas del hogar, el tipo de cliente, la velocidad, la antigüedad y cuatro más con coeficientes chicos. Es casi exactamente la receta que esconde el generador: el consumo depende de quién vive en la casa, del plan y de cuánto tiempo lleva el cliente, no de cómo paga. El error es prácticamente el de la regresión lineal completa con la mitad de las variables, y un modelo con menos variables es más fácil de explicar y de mantener.

Lasso tiene un defecto: entre dos variables muy parecidas, se queda con una casi al azar y apaga la otra. La **red elástica** (*elastic net*) combina las dos penalizaciones, con un parámetro que dice cuánto de cada una (`l1_ratio` en scikit-learn: 1 es lasso puro, 0 es ridge puro). Con variables gemelas, tiende a conservarlas juntas y a la vez apaga las inútiles. Es una buena opción por omisión cuando hay muchas variables y no se sabe cuáles importan.

> **Un caso real.** En genómica es común medir la actividad de 20.000 genes en unos pocos cientos de pacientes: muchas más variables que casos. Una regresión común no tiene solución única en esas condiciones, y fue justamente ese tipo de problemas el que hizo popular a lasso después de que Robert Tibshirani la publicara en 1996. Además de predecir, la lista de genes con coeficiente distinto de cero les dice a los investigadores dónde mirar. La advertencia que se repite en ese campo vale también para Retención: que lasso elija una variable no prueba que cause el resultado, y con otra muestra podría elegir otra parecida.

### Práctica (en la terminal): Regulariza el modelo de consumo en tu computadora

Vas a entrenar los cinco modelos del capítulo con los mismos 300 clientes y compararlos en 5.000. Necesitas el entorno y los datos del capítulo 01.

1. Entra a la carpeta del curso y activa el entorno:

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

2. Guarda este programa como `regularizar.py`:

```
"""Predecir el consumo con 300 clientes: regresión lineal, polinomio, ridge y lasso."""
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LassoCV, LinearRegression, RidgeCV
from sklearn.metrics import mean_absolute_error, r2_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, PolynomialFeatures, StandardScaler

df = pd.read_csv("datos/clientes.csv")
NUM = ["antiguedad_meses", "personas_hogar", "velocidad_mbps", "precio_plan", "servicios_extra",
       "velocidad_pct", "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "dia_facturacion"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
ent, pru = train_test_split(df, train_size=300, test_size=5000, random_state=42)

def prep():
    return ColumnTransformer([("num", StandardScaler(), NUM),
                              ("cat", OneHotEncoder(drop="first", sparse_output=False), CAT)])

def poli():
    return [PolynomialFeatures(2, include_bias=False), StandardScaler()]

modelos = {
    "Lineal": make_pipeline(prep(), LinearRegression()),
    "Polinomio sin freno": make_pipeline(prep(), *poli(), LinearRegression()),
    "Polinomio + ridge": make_pipeline(prep(), *poli(), RidgeCV(alphas=np.logspace(-2, 4, 40))),
    "Polinomio + lasso": make_pipeline(prep(), *poli(), LassoCV(cv=5, random_state=42, max_iter=50000)),
    "Lineal + lasso": make_pipeline(prep(), LassoCV(cv=5, random_state=42)),
}
media = ent.consumo_gb.mean()
print(f"{'Predecir la media':<22} MAE prueba {mean_absolute_error(pru.consumo_gb, [media] * len(pru)):6.1f} GB")
for nombre, m in modelos.items():
    m.fit(ent, ent.consumo_gb)
    coef = m[-1].coef_
    extra = f" | alfa {m[-1].alpha_:.1f}" if hasattr(m[-1], "alpha_") else ""
    print(f"{nombre:<22} MAE prueba {mean_absolute_error(pru.consumo_gb, m.predict(pru)):6.1f} GB"
          f" | R2 entrenamiento {r2_score(ent.consumo_gb, m.predict(ent)):6.3f}"
          f" | R2 prueba {r2_score(pru.consumo_gb, m.predict(pru)):6.3f}"
          f" | coeficientes en cero {(coef == 0).sum()} de {coef.size}{extra}")

nombres = modelos["Lineal"][0].get_feature_names_out()
tabla = pd.DataFrame({"lineal": modelos["Lineal"][-1].coef_,
                      "lasso": modelos["Lineal + lasso"][-1].coef_}, index=nombres).round(1)
print(tabla.loc[["num__velocidad_mbps", "num__precio_plan", "num__personas_hogar",
                 "cat__tipo_cliente_negocio", "num__dia_facturacion", "cat__region_Sur"]])
```

3. Córrelo:

```
# Windows
python regularizar.py

# macOS y Linux
python3 regularizar.py
```

4. Cambia `PolynomialFeatures(2, ...)` por `PolynomialFeatures(3, ...)` en la función `poli` y vuelve a correrlo. Después cambia `train_size=300` por `train_size=3000`.

**Qué observar:** con 300 clientes, la regresión lineal da un R² de 0,458 en prueba; el polinomio sin freno, 0,894 en entrenamiento y −2,162 en prueba; ridge lo rescata a 0,311 y lasso a 0,433 con 205 coeficientes en cero. La tabla final muestra la colinealidad: en la lineal, la velocidad suma 190,9 GB y el precio resta 154,7; lasso deja el precio en cero y le da a la velocidad un valor razonable. Con grado 3 hay 2.023 variables para 300 clientes: el polinomio sin freno da un R² de 1,000 en entrenamiento (pasa por todos los puntos) y sigue siendo peor que el promedio en prueba, y lasso apaga 1.929 de las 2.023. Con 3.000 clientes para entrenar y grado 2, el polinomio sin freno ya no se descontrola (R² 0,535 en prueba, mejor que la lineal) y lasso llega a 0,563: más datos y más regularización son dos remedios para la misma enfermedad. Los decimales pueden variar un poco con otras versiones de scikit-learn.

> **Laboratorio interactivo: Ridge y lasso con scikit-learn en tu navegador**
>
> Elige un ejemplo y lee primero el resultado guardado. Después pulsa «Cargar Python con scikit-learn»: se descargan unos 40 MB, se generan los 20.000 clientes con la semilla del curso y puedes editar y ejecutar el código. Prueba otros valores de `alphas`, quita variables de la lista o cambia el grado del polinomio.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/02-regresion-y-regularizacion.html#02-lab-3

> **En la práctica.** **La lista de cambio de plan.** Ximena entregó el modelo lineal con lasso: ocho variables, un error medio de 74,5 GB y una tabla que Fernando entendió sin explicación, porque cada coeficiente se lee como «tantos GB más por cada persona en el hogar». Con él calculó el consumo esperado de cada cliente del plan Básico y marcó a los que pasarían de 320 GB el próximo mes. Marisol propuso no llamarlos con un descuento, sino con una oferta de cambio de plan, que cuesta menos. Fernando hizo la pregunta que lleva al capítulo siguiente: «Esto me dice quién consume mucho. ¿Pero quién se va a ir?».

## La idea clave

La regresión lineal predice un número como una suma ponderada de variables, y aprende sus coeficientes minimizando una función de pérdida, con una fórmula o con descenso de gradiente. Con variables polinómicas e interacciones puede dibujar curvas, pero cada variable agregada es un botón más para memorizar el ruido: con muchas variables para pocos datos, o con variables gemelas, los coeficientes se descontrolan (varianza alta). La regularización le cobra al modelo por usar coeficientes grandes: ridge los encoge a todos y lasso apaga los que no sirven. Se cambia un poco de sesgo por mucha menos varianza, y la fuerza de la penalización se elige con validación cruzada, nunca mirando la prueba.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre usar la regresión para inferir y para predecir?**
  Respuesta: Para inferir importa si el efecto de cada variable es real (intervalos, pruebas, supuestos); para predecir importa cuánto acierta con datos que el modelo no vio.
- **¿Por qué el error cuadrático medio eleva los errores al cuadrado?**
  Respuesta: Para que los errores por arriba y por abajo no se cancelen al sumarlos, y para castigar más los errores grandes.
- **¿Qué pasa en el descenso de gradiente si la tasa de aprendizaje es demasiado grande?**
  Respuesta: Los pasos saltan por encima del mínimo, de una ladera a la otra, y la pérdida no baja o crece.
- **Un modelo tiene R² de 0,89 en entrenamiento y −2,16 en prueba. ¿Qué le pasa y qué harías?**
  Respuesta: Sobreajuste por varianza alta: demasiadas variables para pocos datos. Regularizar (ridge o lasso con validación cruzada), quitar variables o conseguir más datos.
- **¿Por qué hay que estandarizar las variables antes de ridge o lasso?**
  Respuesta: Porque la penalización depende del tamaño de los coeficientes, y ese tamaño depende de las unidades de cada variable. Estandarizadas, la penalización las trata a todas por igual.
- **¿Qué ventaja tiene lasso sobre ridge, y qué ventaja tiene la red elástica sobre lasso?**
  Respuesta: Lasso lleva coeficientes a cero exacto y selecciona variables; la red elástica, además, tiende a conservar juntas las variables muy parecidas en vez de elegir una al azar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el descenso de gradiente estocástico y por qué se usa con muchos datos?
   Pista: busca «stochastic gradient descent mini-batch».
2. ¿Qué es el factor de inflación de la varianza (VIF) y cómo se usa para detectar colinealidad?
3. ¿Qué es la regresión de cuantiles y cuándo conviene predecir la mediana en vez del promedio?
   Pista: busca «quantile regression scikit-learn».
4. ¿Por qué la regularización L2 se puede ver como poner una distribución «a priori» sobre los coeficientes?
   Pista: busca «ridge regression Bayesian prior».
5. ¿Qué es la regresión de Huber y por qué es menos sensible a los valores atípicos?
   Pista: busca «HuberRegressor».

## Para saber más

### Para saber más

- [Linear Models en scikit-learn](https://scikit-learn.org/stable/modules/linear_model.html) · la guía oficial de mínimos cuadrados, ridge, lasso y red elástica, en inglés
- [Plot Ridge coefficients as a function of the regularization](https://scikit-learn.org/stable/auto_examples/linear_model/plot_ridge_path.html) · el camino de los coeficientes de ridge en scikit-learn, como en el laboratorio, en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · su capítulo 6 trata la regularización con ejemplos en Python, en inglés
- [Gradient descent, how neural networks learn](https://www.3blue1brown.com/lessons/gradient-descent) · la explicación visual de 3Blue1Brown, en inglés

---

# Clasificación: logística, k vecinos y Bayes ingenuo

*Clasificar es decidir de qué lado de una frontera cae cada caso. Este capítulo presenta tres clasificadores clásicos, la regresión logística, k vecinos más cercanos y Bayes ingenuo, muestra la frontera que dibuja cada uno, cómo se pasa a más de dos clases y por qué, cuando pocos clientes cancelan, el modelo con más aciertos puede ser el que menos sirve.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html.

## Qué es una frontera de decisión

«Esto me dice quién consume mucho. ¿Pero quién se va a ir?». La pregunta de Fernando cambia el tipo de problema. Ya no se predice un número, sino una de dos clases: cancela o se queda. Es una **clasificación** (*classification*), y es el corazón del proyecto de Retención.

> **Imagínalo así.** En una fiesta, alguien te pide separar a los invitados en dos grupos: los que van a bailar y los que no. No conoces a nadie, pero miras su edad y qué tan cerca están de la pista. Podrías trazar una línea en el piso: «de aquí para allá, bailan». Podrías, en cambio, mirar a cada persona y preguntarte con quién está conversando. O podrías calcular, por cada rasgo, qué tan típico es de los bailarines. Son tres maneras de separar, y cada una traza una línea distinta en el piso.

Si cada cliente se dibuja como un punto en un plano, con una variable en cada eje, un clasificador divide el plano en dos zonas: la de los clientes que predice como «cancela» y la de los que predice como «se queda». La línea que separa las zonas es la **frontera de decisión** (*decision boundary*). Con dos variables es una línea en un plano; con quince, una superficie en un espacio de quince dimensiones que nadie puede dibujar, pero que funciona igual.

Cada familia de modelos tiene su manera de trazar fronteras, y esa manera es su sello. Algunos solo saben trazar rectas; otros siguen cualquier forma que tengan los datos, incluso la forma del ruido. Elegir un clasificador es, en buena parte, elegir qué formas de frontera le permites.

> **Laboratorio interactivo: Pon puntos en el plano con el ratón y mira cómo clasifica cada modelo**
>
> Los tres planos muestran los mismos puntos y la zona que cada modelo marca como «cancela». Agrega puntos con un clic (o tocando) y mira cómo se mueven las tres fronteras. Prueba los ejemplos «Una isla» y «Cuatro esquinas», y después baja k a 1.
>
> Haz clic (o toca) en cualquiera de los tres planos para agregar un punto; mantén pulsada la tecla Mayúsculas para agregar de la otra clase. Un clic sobre un punto lo borra.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-lab-2

Una advertencia antes de seguir: en el laboratorio, el porcentaje de aciertos se mide sobre los mismos puntos con que aprendió cada modelo. Con k = 1, k vecinos acierta siempre el 100 %, y ya sabes desde el capítulo 01 que eso no prueba nada. En el resto del capítulo, todas las cifras son en los 5.000 clientes de prueba.

## Regresión logística: probabilidades en lugar de números

Ximena empieza por lo que ya conoce. ¿Por qué no usar la regresión lineal del capítulo 02, con la etiqueta 1 para los que cancelan y 0 para los que no? Porque una suma ponderada puede dar cualquier número: −0,4, 1,7, 12. Una probabilidad tiene que quedar entre 0 y 1.

La **regresión logística** (*logistic regression*) resuelve eso en dos pasos. Primero calcula un **puntaje** (*score*) con una suma ponderada, igual que la regresión lineal:

$$
z = b_0 + b_1 x_1 + b_2 x_2 + \dots + b_p x_p
$$

Después pasa ese puntaje por la **función sigmoide** (*sigmoid*, también llamada función logística), que convierte cualquier número en uno entre 0 y 1:

$$
p = \frac{1}{1 + e^{-z}}
$$

Un puntaje muy negativo da una probabilidad cercana a 0; un puntaje 0 da exactamente 0,5; uno muy positivo, cercana a 1. A pesar del nombre, la regresión logística es un clasificador: predice la probabilidad de una clase.

> **Imagínalo así.** La sigmoide funciona como un regulador de luz con tope. Puedes girar la perilla todo lo que quieras hacia un lado o hacia el otro, pero la luz nunca baja de apagada ni sube de su máximo. En el medio, cada vuelta cambia mucho la luz; en los extremos, casi nada.

*Diagrama: **De las variables a la decisión en la regresión logística.** Se lee de izquierda a derecha. Las variables de un cliente (naranja) entran a una suma ponderada que da un puntaje (azul), que puede ser cualquier número. La sigmoide convierte el puntaje en una probabilidad: en el gráfico, un puntaje de +0,9 se vuelve 0,71. Por último, el umbral (rojo) convierte la probabilidad en una decisión: si es mayor o igual, Marisol llama. Lo que se aprende de los datos son los coeficientes del paso 2; la sigmoide es siempre la misma, y el umbral lo elige el negocio.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-diagrama-1))

La frontera de decisión de la logística es el lugar donde la probabilidad vale exactamente el umbral. Con el umbral de 0,5, es donde el puntaje vale 0, y como el puntaje es una suma ponderada, esa frontera es una **recta** (con más variables, un plano). Esa es su fuerza y su límite: es estable, rápida y fácil de explicar, pero no puede dibujar una isla.

Para entrenar, la logística no usa el error cuadrático, sino la **pérdida logarítmica** o **entropía cruzada** (*log loss*, *cross-entropy*): castiga muy fuerte decir «probabilidad 0,02» a un cliente que sí canceló. No hay fórmula para los coeficientes, así que se buscan con métodos como el descenso de gradiente del capítulo 02.

Los coeficientes se leen de una forma particular. La logística trabaja con **chances** (*odds*): la probabilidad de cancelar dividida por la de quedarse. Si la probabilidad es 0,2, las chances son 0,2/0,8 = 0,25, «una a cuatro». El puntaje $z$ es el logaritmo de las chances, y cada coeficiente dice cuánto cambia ese logaritmo. En el modelo de Ximena, pasar de contrato mensual a anual resta 1,05 al puntaje; como $e^{-1{,}05} \approx 0{,}35$, las chances de cancelar de un cliente anual son cerca de un tercio de las de uno mensual con todo lo demás igual. Los coeficientes más grandes, con las variables numéricas escaladas:

| Variable | Coeficiente | Lectura |
|---|---|---|
| `contrato` anual | −1,02 | El contrato anual protege mucho |
| `antiguedad_meses` | −0,60 | Los clientes nuevos se van más |
| `tipo_cliente` negocio | −0,57 | Los negocios se van menos que los hogares |
| `metodo_pago` débito | −0,56 | El débito automático retiene |
| `region` Sur | +0,41 | En el Sur se va más gente (las otras regiones, cerca de −0,47) |
| `uso_app_30d` | −0,38 | Quien usa la app está más comprometido |
| `reclamos_90d` | +0,34 | La intuición de Fernando, confirmada |

Para medir qué tan bien ordena a los clientes, sin depender del umbral, Ximena usa el **AUC** (*Area Under the ROC Curve*, área bajo la curva ROC): la probabilidad de que el modelo le dé más puntaje a un cliente que cancela que a uno que se queda, tomados al azar. 0,5 es tirar una moneda y 1 es perfecto. La logística llega a **0,798**. El capítulo 05 explica de dónde sale el nombre y cómo se dibuja la curva.

## k vecinos más cercanos: decidir por parecido

El segundo clasificador no aprende ninguna fórmula. **k vecinos más cercanos** (*k-nearest neighbors*, k-NN) guarda a todos los clientes de entrenamiento y, cuando llega uno nuevo, busca los k más parecidos y deja que voten. Si 4 de sus 15 vecinos cancelaron, la probabilidad es 4/15 = 0,27.

> **Imagínalo así.** Te mudas a un barrio nuevo y no sabes si conviene comprar paraguas. Miras qué hacen tus vecinos. Si miras solo al de al lado, puede que justo sea un excéntrico. Si miras a los quince más cercanos, te haces una idea más confiable. Si miras a toda la ciudad, ya no estás mirando tu barrio.

*Diagrama: **Cómo decide k vecinos.** La estrella verde es un cliente nuevo; los triángulos rojos son clientes que cancelaron y los círculos grises, clientes que se quedaron. Los tres círculos verdes marcan a sus vecinos para k = 1, 5 y 15. A la derecha, el voto de cada grupo: con k = 1, su único vecino canceló y la predicción es «cancela»; con k = 5 cancelan 2 de 5, y con k = 15, 4 de 15: los dos dicen «se queda». El mismo cliente, tres respuestas: k es la decisión más importante de este modelo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-diagrama-2))

Tres cosas hay que saber de k vecinos:

- **k controla la complejidad.** Con k = 1, el modelo copia la respuesta del cliente más parecido: memoriza. En los datos de Ximena acierta el 100 % en entrenamiento y en prueba ordena casi al azar (AUC 0,583). Con k = 51, el AUC sube a 0,776, y con k = 101, a 0,781. Un k más grande suaviza la frontera: menos varianza, más sesgo. Es el mismo dilema del capítulo 02 con otro botón.
- **La distancia depende de las unidades.** «Parecido» se mide con una distancia, normalmente la **distancia euclidiana** (*Euclidean distance*), la de la regla. Si la antigüedad va de 1 a 96 y la velocidad entregada de 55 a 100, una diferencia de 20 meses pesa más que una de 20 puntos de velocidad solo por las unidades. Por eso, con k vecinos, escalar las variables no es opcional.
- **Es perezoso.** No hay entrenamiento: todo el trabajo ocurre al predecir, comparando con los 15.000 clientes guardados. Se le llama **aprendizaje perezoso** (*lazy learning*). Con 150.000 clientes y muchas variables, predecir puede ser lento.

## Bayes ingenuo: probabilidades que se multiplican

El tercer clasificador viene de la teoría de la probabilidad. **Bayes ingenuo** (*naive Bayes*) se pregunta, para cada rasgo del cliente, qué tan común es entre los que cancelan comparado con los que se quedan, y combina esas comparaciones multiplicándolas.

> **Imagínalo así.** Un médico sabe que cierta enfermedad es rara: la tiene una persona de cada cien. Un paciente llega con fiebre, que es tres veces más común entre los enfermos que entre los sanos, y con dolor de cabeza, dos veces más común. El médico no descarta la enfermedad por rara ni la confirma por los síntomas: parte de lo raro que es y ajusta con cada síntoma, uno por uno. Eso es razonar con el teorema de Bayes.

El punto de partida es la proporción de base: de los 20.000 clientes, 2.747 cancelan y 17.253 se quedan, una chance de 1 a 6,3. Después, cada rasgo multiplica esa chance por su **razón de verosimilitud** (*likelihood ratio*): cuánto más frecuente es el rasgo entre los que cancelan que entre los que se quedan.

*Diagrama: **Bayes ingenuo, paso a paso, para un cliente.** El cliente tiene contrato mensual, dos o más reclamos y una promoción que vence en los próximos 60 días. Se parte de la chance de base (0,159). El contrato mensual aparece en el 80,1 % de los que cancelan y en el 55,5 % de los que se quedan: multiplica por 1,44. Los reclamos, por 2,15; la promoción que vence, por 3,41. La chance final es 1,68 a 1, una probabilidad de 63 %. Abajo, lo «ingenuo»: el cálculo supone que los rasgos son independientes entre sí. En los datos hay 104 clientes con los tres rasgos y canceló el 68,3 %: esta vez, la suposición casi no se nota.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-diagrama-3))

La palabra **ingenuo** (*naive*) se refiere a esa suposición: que, dentro de cada clase, los rasgos no tienen nada que ver entre sí. Casi nunca es cierto: los reclamos y las llamadas a soporte van juntos, y el modelo cuenta dos veces la misma evidencia. Sorprende lo bien que funciona igual, y es rapidísimo: entrenar es contar.

Para las variables numéricas, como la antigüedad, Bayes ingenuo **gaussiano** (*Gaussian naive Bayes*) supone que en cada clase siguen una campana de Gauss y compara qué tan alta está cada campana en el valor del cliente. La teoría de esas campanas y del teorema de Bayes está en [Probabilidad](https://aaramirez.github.io/mate-probabilidad/temario.html).

Con las 15 variables, `GaussianNB` llega a un AUC de **0,770**, algo por debajo de la logística. Su rasgo más visible está en las probabilidades: como multiplica evidencia repetida, son demasiado extremas. Con el umbral de 0,5 marca a 919 clientes de 5.000, y a 456 les da más de 0,9. Ordena razonablemente, pero sus porcentajes no se toman al pie de la letra; el capítulo 05 muestra cómo **calibrarlos** (*calibration*).

> **Laboratorio interactivo: Fronteras de decisión que se mueven: cambia el modelo y k, y mira la frontera sobre los puntos**
>
> Son 400 clientes reales de contrato mensual con dos variables: antigüedad y velocidad entregada. Cambia de modelo, mueve k y activa «Pesar más a los que cancelan». Las tarjetas miden cada frontera en otros 2.000 clientes. Después apaga «Escalar las variables» con k vecinos y mira qué le pasa a la frontera.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-lab-1

Con estas dos variables y el umbral de 0,5, los tres modelos casi no marcan a nadie: en ninguna zona del plano la mayoría cancela. No es un error del laboratorio; es el problema de la última sección de este capítulo.

## Más de dos clases: uno contra todos y *softmax*

Marisol anota en cada llamada de baja el motivo que da el cliente: precio, calidad del servicio, una oferta de la competencia o una mudanza. Si Retención quisiera predecir el motivo, para preparar la oferta correcta antes de llamar, el problema tendría cuatro clases. Es una **clasificación multiclase** (*multiclass classification*).

k vecinos y Bayes ingenuo la resuelven sin cambios: los vecinos votan entre cuatro opciones, y Bayes calcula una chance por clase. La logística necesita una de dos adaptaciones:

- **Uno contra todos** (*one-vs-rest*, OvR): se entrenan cuatro modelos binarios, «precio o no», «calidad o no», «competencia o no», «mudanza o no», y gana el que da la probabilidad más alta. Funciona con cualquier clasificador binario; en scikit-learn, `OneVsRestClassifier`.
- **Softmax** (o regresión logística **multinomial**, *multinomial logistic regression*): un solo modelo calcula un puntaje para cada clase y la función *softmax* los convierte en probabilidades que suman 1:

$$
p_k = \frac{e^{z_k}}{\sum_j e^{z_j}}
$$

Si los puntajes de un cliente son 2,0 para precio, 1,0 para competencia, 0,5 para calidad y −1,0 para mudanza, las probabilidades quedan en 61 %, 22 %, 14 % y 3 %. La exponencial agranda las diferencias, y la división hace que todo sume 100 %. En scikit-learn, `LogisticRegression` usa softmax por omisión cuando la etiqueta tiene más de dos clases. La misma función es la última capa de casi todas las redes neuronales que clasifican, como verás en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html).

## Clases desbalanceadas: pocos clientes cancelan

Ximena junta los resultados de los tres modelos en los 5.000 clientes de prueba, con el umbral de 0,5:

| Modelo | AUC | Exactitud | Exhaustividad | Clientes marcados |
|---|---|---|---|---|
| Línea base: nadie cancela | 0,500 | 86,3 % | 0 % | 0 |
| Regresión logística | 0,798 | **87,1 %** | 16,2 % | 180 |
| k vecinos (k = 51) | 0,776 | 86,6 % | 5,1 % | 55 |
| Bayes ingenuo | 0,770 | 81,6 % | **49,8 %** | 919 |

La **exactitud** (*accuracy*) es la proporción de aciertos. La **exhaustividad** (*recall*, también sensibilidad) es la proporción de los que cancelan que el modelo encuentra: de los 687 que cancelan en la prueba, ¿a cuántos marca? Mira las dos columnas a la vez. El modelo con más exactitud, la logística, encuentra a uno de cada seis que se van. El de menos exactitud, Bayes ingenuo, encuentra a la mitad. Y la línea base, que no sirve para nada, tiene casi la misma exactitud que el mejor.

> **Imagínalo así.** Un detector de incendios que nunca suena acierta 364 días al año: solo se equivoca el día del incendio. Si lo juzgas por su porcentaje de aciertos, es excelente. Si lo juzgas por lo que tiene que hacer, es inútil. Con eventos raros, acertar en lo común es fácil; lo difícil es lo raro.

Esto pasa cuando las clases están **desbalanceadas** (*imbalanced classes*): una es mucho más frecuente que la otra. Solo el 13,7 % cancela, así que decir «se queda» casi siempre es acertar, y un modelo entrenado para acertar lo más posible aprende a decirlo casi siempre. Con el umbral de 0,5, solo marca a quien tiene más chances de irse que de quedarse, y con estos datos son muy pocos.

Hay tres remedios, y no son excluyentes:

- **Mover el umbral.** El modelo ya ordena a los clientes (eso es lo que mide el AUC); el umbral decide a partir de dónde se llama. Con el umbral en 0,243, la logística encuentra al 51,1 % de los que se van, marcando a 882 clientes. ¿Por qué 0,243? Porque con los costos de Retención es el que da más ganancia; el capítulo 05 hace la cuenta.
- **Pesar las clases.** Se le dice al modelo que equivocarse con un cliente que cancela cuesta más que con uno que se queda. En scikit-learn, `class_weight="balanced"` pesa cada clase en proporción inversa a su frecuencia. La logística con pesos encuentra al 73,7 % de los que se van, a cambio de marcar a 1.698 clientes y bajar la exactitud a 72,5 %.
- **Remuestrear** (*resampling*): entrenar con más copias de los que cancelan o con menos de los que se quedan. Tiene un efecto parecido a pesar, con el riesgo de que las copias se cuelen en la validación si se hace antes de partir los datos.

Ninguno de los tres cambia el AUC de la logística (0,798 en los tres casos): el orden de los clientes es el mismo. Lo que cambia es dónde se corta la lista, y con eso, el reparto entre los dos errores posibles: llamar a quien se iba a quedar, o no llamar a quien se va.

> **Un caso real.** Un conjunto de datos público muy usado para practicar es el de transacciones con tarjeta de crédito de un banco europeo durante dos días de septiembre de 2013, publicado por un grupo de investigación de la Universidad Libre de Bruselas: 284.807 transacciones, de las cuales 492 son fraudes, el 0,17 %. Un modelo que declara todo legítimo tiene una exactitud del 99,83 %. Por eso, en detección de fraude, nadie reporta la exactitud: se habla de cuántos fraudes se detectan y de cuántas alarmas falsas se generan por cada uno, que es lo que de verdad le cuesta a un banco.

### Práctica (en la terminal): Compara los tres clasificadores en tu computadora

Vas a entrenar los tres modelos del capítulo y la logística con pesos, y a medirlos en los 5.000 clientes de prueba. Necesitas el entorno y los datos del capítulo 01.

1. Entra a la carpeta del curso y activa el entorno:

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

2. Guarda este programa como `clasificar.py`:

```
"""Tres clasificadores frente a la línea base, con exactitud y exhaustividad."""
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.dummy import DummyClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, recall_score, roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import KNeighborsClassifier
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

df = pd.read_csv("datos/clientes.csv")
NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)

def prep():
    return ColumnTransformer([("num", StandardScaler(), NUM),
                              ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), CAT)])

modelos = {
    "Línea base (nadie cancela)": DummyClassifier(strategy="most_frequent"),
    "Regresión logística": LogisticRegression(max_iter=1000),
    "k vecinos (k = 51)": KNeighborsClassifier(n_neighbors=51),
    "Bayes ingenuo": GaussianNB(),
    "Logística con pesos": LogisticRegression(max_iter=1000, class_weight="balanced"),
}
print(f"Prueba: {len(pru)} clientes, {pru.cancela.sum()} cancelan\n")
for nombre, clf in modelos.items():
    modelo = make_pipeline(prep(), clf).fit(ent, ent.cancela)
    prob = modelo.predict_proba(pru)[:, 1]
    pred = (prob >= 0.5).astype(int)
    print(f"{nombre:<28} AUC {roc_auc_score(pru.cancela, prob):.3f} | exactitud {accuracy_score(pru.cancela, pred):6.1%}"
          f" | exhaustividad {recall_score(pru.cancela, pred):6.1%} | marca a {pred.sum():>4}")

logistica = make_pipeline(prep(), LogisticRegression(max_iter=1000)).fit(ent, ent.cancela)
coef = pd.Series(logistica[-1].coef_[0], index=logistica[0].get_feature_names_out())
print("\nLos 6 coeficientes más grandes de la logística:")
print(coef.round(2).sort_values(key=abs, ascending=False).head(6).to_string())
```

3. Córrelo:

```
# Windows
python clasificar.py

# macOS y Linux
python3 clasificar.py
```

4. Cambia `n_neighbors=51` por 1 y después por 151, y vuelve a correrlo. Después quita `StandardScaler()` de la función `prep` (cámbialo por `"passthrough"`) y compara k vecinos.

**Qué observar:** la línea base tiene 86,3 % de exactitud y no encuentra a nadie. La logística tiene la mejor exactitud (87,1 %) y el mejor AUC (0,798), pero solo encuentra al 16,2 % de los que se van; con pesos encuentra al 73,7 % y la exactitud baja a 72,5 %, con el mismo AUC. Con k = 1 el AUC de k vecinos cae a 0,583: memoriza. Sin escalar, el AUC de k vecinos baja de 0,776 a 0,694 (la etiqueta de la fila sigue diciendo k = 51 aunque cambies el valor), porque `consumo_gb`, que llega a más de 1.000, domina todas las distancias. Los coeficientes de la logística confirman lo que intuía Fernando y agregan lo que no veía: el contrato y la antigüedad pesan más que los reclamos. Los decimales pueden variar un poco con otras versiones de scikit-learn.

> **Laboratorio interactivo: Entrena los tres clasificadores con scikit-learn en tu navegador**
>
> Lee el resultado guardado de cada ejemplo y, si quieres ejecutarlo, pulsa «Cargar Python con scikit-learn» (unos 40 MB): se generan los 20.000 clientes con la semilla del curso. Prueba otros valores de k, cambia el umbral en el último ejemplo o agrega `class_weight="balanced"` a Bayes ingenuo y mira qué pasa.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html#03-lab-3

> **En la práctica.** **La reunión de los dos errores.** Ximena llevó la tabla a Fernando y a Marisol. Fernando quería el modelo con 87,1 % de aciertos; Marisol hizo la cuenta al revés: con esa lista llamaría a 180 de cada 5.000 clientes y dejaría ir a cinco de cada seis. La logística con pesos le gustó más, hasta que Ximena tradujo los 1.698 marcados a la empresa entera: más de 50.000 llamadas al mes para doce agentes. Acordaron que el umbral no lo iba a elegir ni el modelo ni la costumbre del 0,5, sino el costo de cada error y la capacidad del equipo. Antes de eso, Joaquín tenía que responder una pregunta incómoda: si `gestion_retencion` y `dias_sin_pago` podían usarse. Esa conversación abre el capítulo 04.

## La idea clave

Un clasificador divide el espacio de las variables en zonas, y la línea entre ellas es su frontera de decisión. La regresión logística convierte una suma ponderada en una probabilidad con la sigmoide y traza fronteras rectas; k vecinos decide por el voto de los casos más parecidos y traza fronteras que siguen a los datos, más suaves cuanto más grande es k; Bayes ingenuo multiplica la evidencia de cada rasgo como si fueran independientes y traza curvas. Con más de dos clases se usa uno contra todos o softmax. Cuando una clase es rara, la exactitud engaña: hay que mirar cuántos de la clase rara encuentra el modelo y mover el umbral o pesar las clases según lo que cuesta cada error.

## Pruébate

### Pruébate

- **¿Por qué no sirve la regresión lineal para predecir una probabilidad?**
  Respuesta: Porque una suma ponderada puede dar cualquier número, incluso negativos o mayores que 1. La logística pasa esa suma por la sigmoide, que la deja entre 0 y 1.
- **¿Qué forma tiene la frontera de decisión de la regresión logística y por qué?**
  Respuesta: Una recta (o un plano con más variables), porque la frontera está donde el puntaje, que es una suma ponderada, vale un valor fijo.
- **En k vecinos, ¿qué pasa con k = 1 y con un k enorme?**
  Respuesta: Con k = 1 memoriza (sobreajuste: acierta todo en entrenamiento y generaliza mal); con un k enorme vota casi toda la base y predice lo mismo para todos (subajuste).
- **¿Por qué hay que escalar las variables antes de usar k vecinos?**
  Respuesta: Porque la distancia suma diferencias en las unidades de cada variable, y la de mayor rango dominaría la decisión solo por sus unidades.
- **¿Qué tiene de «ingenuo» Bayes ingenuo y qué consecuencia tiene?**
  Respuesta: Supone que los rasgos son independientes dentro de cada clase; cuando no lo son, cuenta la misma evidencia varias veces y sus probabilidades se vuelven demasiado extremas.
- **Un modelo de cancelación tiene 87 % de exactitud. ¿Por qué no basta para saber si sirve?**
  Respuesta: Porque si cancela el 13,7 %, decir que nadie cancela ya da 86,3 %. Hay que mirar cuántos de los que cancelan encuentra (exhaustividad) y a cuántos marca de más.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la «maldición de la dimensionalidad» y por qué afecta tanto a k vecinos?
   Pista: busca «curse of dimensionality nearest neighbors».
2. ¿Qué es SMOTE y en qué se diferencia de copiar al azar los casos de la clase rara?
   Pista: busca «SMOTE imbalanced-learn».
3. ¿Por qué Bayes ingenuo se hizo famoso como filtro de correo basura a fines de los años noventa?
   Pista: busca «A Plan for Spam» de Paul Graham.
4. ¿Qué otras distancias se usan en k vecinos, como la de Manhattan o la del coseno, y cuándo conviene cada una?
5. ¿Qué es el análisis discriminante lineal (LDA) y en qué se parece a la regresión logística?
   Pista: busca «LinearDiscriminantAnalysis scikit-learn».

## Para saber más

### Para saber más

- [Classifier comparison](https://scikit-learn.org/stable/auto_examples/classification/plot_classifier_comparison.html) · las fronteras de diez clasificadores de scikit-learn sobre los mismos datos, en inglés
- [Logistic regression en scikit-learn](https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression) · la guía oficial, con regularización y multiclase, en inglés
- [Naive Bayes en scikit-learn](https://scikit-learn.org/stable/modules/naive_bayes.html) · las variantes gaussiana, multinomial y de Bernoulli, en inglés
- [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) · el conjunto de datos público del caso real, en inglés

---

# Validación: entrenamiento, validación y prueba

*Ximena comparó quince modelos mirando el mismo conjunto de prueba, y con otra semilla el ganador cambia. Este capítulo enseña a medir sin engañarse: tres conjuntos con tres usos, la validación cruzada, particiones por cliente y en el tiempo, la búsqueda de hiperparámetros y la fuga de datos que convierte un AUC de 0,80 en uno de 0,96.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html.

## Entrenamiento, validación y prueba: tres conjuntos, tres usos

Fernando Aguilar quiere una respuesta para el comité del lunes: «¿con qué modelo armamos la lista de octubre?». Ximena Robles tiene una tabla con quince filas: la regresión logística con y sin pesos, k vecinos con cinco valores de k, Bayes ingenuo, árboles de tres profundidades y algunas variantes más. Todas medidas en los mismos 5.000 clientes de prueba. La mejor es la logística, con AUC 0,798.

Antes de mandarla, Ximena hace una prueba de curiosidad: cambia `random_state=42` por otros números al partir los datos, sin tocar nada más. Con la semilla 2 la logística da 0,792; con la 5, 0,818. El mismo modelo, los mismos 20.000 clientes, y una diferencia de 0,026 solo por cuáles quedaron para probar. En su tabla, varias filas están separadas por menos que eso. Y hay algo peor: eligió la mejor fila mirando la prueba quince veces. Ese 0,798 ya no es un número sobre datos que el modelo no vio.

> **Imagínalo así.** Un equipo de fútbol entrena toda la semana, juega amistosos para decidir la alineación y después juega el partido que cuenta. Si el técnico decidiera la alineación mirando el resultado del partido oficial, ya no sería un partido oficial: sería otro amistoso. Los entrenamientos enseñan, los amistosos sirven para elegir y el partido oficial dice cuánto vale el equipo. Cada uno tiene su uso y no se mezclan.

El capítulo 01 partió los datos en dos: **entrenamiento** (*training set*) y **prueba** (*test set*). Para un solo modelo alcanza. Pero el oficio consiste en elegir: entre modelos, entre valores de k, entre variables. Cada decisión tomada mirando la prueba la contamina un poco. Por eso se usan tres conjuntos:

- **Entrenamiento**: los datos con los que cada modelo aprende sus coeficientes, sus vecinos o sus cortes.
- **Validación** (*validation set*): datos que el modelo no usó para aprender, pero que sí se usan para **elegir**: qué modelo, qué hiperparámetros, qué variables. Es el amistoso.
- **Prueba**: datos que no participan en ninguna decisión. Se guardan bajo llave y se usan **una vez**, al final, con el modelo ya elegido, para dar el número que se le comunica al negocio. Es el partido oficial.

*Diagrama: **Tres conjuntos, tres usos.** Arriba, los 20.000 clientes del 1 de julio de 2026, partidos con `train_test_split` estratificado. A la izquierda, los 15.000 de entrenamiento: dentro de ellos, la validación cruzada rota cinco pliegues (el pliegue ámbar valida y los otros entrenan) para elegir modelo, hiperparámetros y variables. A la derecha, los 5.000 de prueba, bajo llave hasta el final. Abajo, el cierre: el modelo elegido se reentrena con los 15.000 y se mide una sola vez en la prueba.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-diagrama-1))

La forma más sencilla de tener validación es partir en tres de una vez: por ejemplo, 60 % para entrenar, 20 % para validar y 20 % para probar. Funciona cuando sobran datos. Con 20.000 clientes y solo 2.747 que cancelan, cada parte que se aparta es una parte con la que el modelo no aprende, y un conjunto de validación chico es ruidoso: Ximena midió la logística en veinte particiones distintas de 1.000 clientes de validación y el AUC fue de 0,759 a 0,827. Con esa dispersión, elegir entre dos modelos que difieren en 0,01 es tirar una moneda. La solución habitual es la de la sección siguiente.

## Validación cruzada de k pliegues

La **validación cruzada de k pliegues** (*k-fold cross-validation*) usa todos los datos de entrenamiento para validar, sin tocar la prueba. Se parte el entrenamiento en k partes del mismo tamaño, los **pliegues** (*folds*). En la primera vuelta, el pliegue 1 valida y los otros k − 1 entrenan; en la segunda, valida el pliegue 2; y así hasta que cada pliegue validó una vez. El resultado son k números, que se resumen con su promedio y su desviación.

> **Imagínalo así.** Cinco amigos quieren saber si una receta nueva gusta. Si siempre prueba la misma persona, el veredicto depende de su paladar. En cambio, cada noche cocinan cuatro y prueba el quinto, rotando hasta que todos probaron una vez. Al final tienen cinco opiniones de gente que no cocinó ese día, y su promedio dice mucho más que una sola.

*Diagrama: **Validación cruzada de cinco pliegues.** Cada fila es una vuelta: el pliegue ámbar valida y los cuatro restantes entrenan. A la derecha, el AUC de la regresión logística en cada vuelta, tal como lo da scikit-learn con los 15.000 clientes de entrenamiento: 0,801, 0,799, 0,817, 0,798 y 0,786. Abajo, el promedio (0,800) con su banda de una desviación (± 0,010). Cada cliente valida una vez y entrena cuatro.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-diagrama-2))

En scikit-learn es una línea. `cross_val_score` recibe el modelo (mejor si es un **pipeline**, *pipeline*, que incluye el preprocesamiento, como verás en el capítulo 10), los datos y la forma de partir, y devuelve un número por pliegue:

```
from sklearn.model_selection import StratifiedKFold, cross_val_score

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
aucs = cross_val_score(modelo, ent, ent.cancela, cv=cv, scoring="roc_auc")
print(aucs.mean(), aucs.std())    # 0,800 y 0,010 para la logística
```

El promedio, 0,800, es la estimación del desempeño; la desviación, 0,010, dice cuánto se mueve de una partición a otra. Si dos modelos difieren en menos que esa desviación, la validación cruzada no alcanza para decir cuál es mejor, y conviene preferir el más simple.

¿Cuántos pliegues? Con k = 5 cada modelo entrena con el 80 % de los datos; con k = 10, con el 90 %, y la estimación se parece más a lo que daría el modelo entrenado con todo, a cambio de entrenar el doble de veces. Para la logística de Ximena da casi igual: 0,800 ± 0,010 con 3 pliegues y 0,801 ± 0,012 con 10. Cinco o diez es la costumbre; con muy pocos datos se usan más, hasta el extremo de dejar un solo caso fuera en cada vuelta. Y si se quiere todavía más estabilidad, se repite la validación cruzada con varias semillas (`RepeatedStratifiedKFold`) y se promedia todo.

Una advertencia que suele olvidarse: el modelo que se entrega no es ninguno de los cinco de las vueltas. La validación cruzada **estima** cuánto rinde una receta (este modelo, con estas variables y estos hiperparámetros); una vez elegida, se entrena de nuevo con los 15.000 clientes completos.

> **Laboratorio interactivo: Validación cruzada animada: mira rotar los pliegues y el promedio que resulta**
>
> 1.500 clientes del conjunto de entrenamiento y una regresión logística que se entrena de verdad en tu navegador en cada vuelta. Pulsa «Rotar los pliegues» para ver una vuelta a la vez, cambia k y compara pliegues estratificados con pliegues al azar. Fíjate en la distancia entre la peor y la mejor vuelta, y en la franja roja que muestra cuántos cancelan dentro de cada pliegue.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-lab-2

## Particiones estratificadas, por grupo y en el tiempo

Partir al azar supone que cada fila es independiente de las demás y que el futuro se parece al pasado. En los datos de Retención, las dos cosas pueden fallar. Hay cuatro maneras de partir, y elegir la correcta es parte del diseño del problema, no un detalle técnico.

*Diagrama: **Cuatro maneras de partir.** Cada panel muestra seis clientes (filas) durante ocho meses (columnas); en claro, lo que entrena, y en oscuro, lo que prueba. Al azar, cada foto cae donde le toque. Estratificada, cada lado conserva la proporción de fotos que terminan en cancelación (los triángulos). Por grupo, todas las fotos de un mismo cliente quedan del mismo lado. En el tiempo, todo lo anterior al corte entrena y todo lo posterior prueba. Abajo de cada panel, cuándo se usa.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-diagrama-3))

**Estratificada** (*stratified*). Con 13,7 % de cancelaciones, un pliegue al azar puede salir con muchos o pocos clientes que cancelan. Ximena lo midió con 1.000 clientes en 10 pliegues: sin estratificar, la tasa de cada pliegue fue de 10 % a 22 %; estratificando, todos quedaron entre 15 % y 16 %. La **estratificación** reparte cada clase en la misma proporción en todos los pliegues, y por eso las mediciones tienen menos ruido. En clasificación es lo normal: `train_test_split(..., stratify=y)` y `StratifiedKFold`. De hecho, `cross_val_score` ya estratifica sola cuando el problema es de clasificación y le pasas un número de pliegues.

**Por grupo** (*group split*). Joaquín Varela le pasa a Ximena un segundo archivo, `historial.csv`: fotos mensuales de 6.376 clientes entre julio de 2025 y junio de 2026, 54.345 filas en total. El mismo cliente aparece hasta doce veces, y sus rasgos cambian poco de un mes a otro: el contrato es el mismo, la antigüedad sube de a uno, los reclamos se mueven despacio. Si se parte al azar por filas, casi todos los clientes de la prueba también están en el entrenamiento con la foto del mes anterior o del siguiente. Un modelo flexible no necesita aprender qué señales anuncian una cancelación: le basta con **reconocer al cliente**. La partición por grupo pone todas las fotos de un cliente del mismo lado, con `GroupShuffleSplit` o `GroupKFold` y el parámetro `groups=cliente_id`.

**En el tiempo** (*temporal split*). El modelo de Ximena se va a usar en julio para predecir lo que pasará de julio a septiembre. Nunca va a tener datos del futuro. La partición honesta imita eso: se entrena con los meses viejos y se prueba con los nuevos. Así se mide además algo que ninguna partición al azar ve: si el mundo cambió. Si llega un competidor en marzo, un modelo probado en abril lo sufre; uno probado al azar, no. Para validación cruzada en el tiempo está `TimeSeriesSplit`, que entrena siempre con el pasado y valida con el bloque siguiente.

Ximena entrenó un bosque aleatorio (el capítulo 07 lo explica; aquí basta saber que es un modelo muy flexible) sobre el historial con las tres particiones:

| Partición | AUC en la prueba | Qué mide |
|---|---|---|
| Al azar por filas | 0,837 | Lo bien que reconoce a clientes que ya vio |
| Por cliente (25 % de los clientes) | 0,766 | Lo bien que predice a un cliente nuevo |
| En el tiempo (entrena hasta marzo, prueba abril a junio) | 0,779 | Lo bien que predice los meses que vienen |

La diferencia, 0,07 de AUC, es el error que esconde una mala partición. En la partición al azar, el 98 % de las fotos de prueba eran de clientes que el bosque ya había visto.

> **Laboratorio interactivo: El error que se esconde con una mala partición: separa al azar o por cliente y compara**
>
> Fotos mensuales de 300 clientes del historial y un modelo de k vecinos que se entrena en tu navegador. Elige la partición y mira en la cuadrícula qué fotos van a prueba; las barras comparan el AUC de las tres. Baja k a 1 para ver al modelo que más se beneficia de reconocer al mismo cliente, y pulsa «Otra partición al azar» para comprobar que la diferencia no es suerte.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-lab-1

> **Un caso real.** **El número de paciente que predecía el cáncer.** En la competencia KDD Cup de 2008 había que detectar cáncer de mama en imágenes médicas. Varios equipos descubrieron que el número de identificación del paciente predecía muy bien el diagnóstico: los identificadores se habían asignado por tandas que venían de centros distintos, con proporciones de casos distintas. Un modelo que usara esa columna ganaba puntos en la competencia y no servía en ningún hospital. Kaufman, Rosset y Perlich lo documentaron en 2012 en un artículo que se volvió referencia sobre fugas de datos. La lección vale para cualquier identificador, incluido `cliente_id`: si el orden o el origen de las filas dice algo de la etiqueta, el modelo lo aprende.

## Elegir hiperparámetros: búsqueda en rejilla y aleatoria

Un modelo tiene dos clases de números. Los **parámetros** (*parameters*) los aprende solo, de los datos: los coeficientes de la logística, los cortes de un árbol. Los **hiperparámetros** (*hyperparameters*) se fijan antes de entrenar y controlan cómo aprende: la k de k vecinos, la profundidad máxima de un árbol, la fuerza de la regularización (el parámetro `C` de la logística en scikit-learn es el inverso de la lambda del capítulo 02). Elegirlos es una decisión, y las decisiones se toman con validación, nunca con la prueba.

> **Imagínalo así.** Afinar una guitarra antes del concierto: se prueban las clavijas una por una y se escucha cómo suena, pero en el ensayo, no frente al público. Si afinas durante el concierto, el público escucha cada intento. Los hiperparámetros se afinan en la validación; la prueba es el concierto.

La **búsqueda en rejilla** (*grid search*) prueba todas las combinaciones de una lista de valores y mide cada una con validación cruzada. `GridSearchCV` lo hace, se queda con la mejor y la reentrena con todos los datos de entrenamiento:

```
from sklearn.model_selection import GridSearchCV

rejilla = {"logisticregression__C": [0.001, 0.01, 0.1, 1, 10, 100]}
busca = GridSearchCV(modelo, rejilla, cv=cv, scoring="roc_auc").fit(ent, ent.cancela)
busca.best_params_, busca.best_score_    # C = 0,1 y AUC de validación 0,800
```

Para la logística, la rejilla dice algo útil aunque parezca aburrido: de C = 0,01 a C = 100, todos dan 0,800. Con 15.000 clientes y 22 columnas, la logística no está sobreajustando y la regularización casi no importa. Para k vecinos, en cambio, la misma búsqueda muestra un camino claro: k = 1 da 0,577; k = 15, 0,743; k = 101, 0,778; k = 201, 0,782. El nombre del parámetro lleva el prefijo del paso del pipeline (`logisticregression__`) para que scikit-learn sepa a qué pieza pertenece.

La rejilla crece rápido. Ximena quiso afinar el *gradient boosting* del capítulo 03 con cuatro hiperparámetros: cuatro tasas de aprendizaje, cuatro tamaños de árbol, cuatro mínimos de clientes por hoja y tres números de árboles. Son 192 combinaciones, y con cinco pliegues, 960 entrenamientos. La **búsqueda aleatoria** (*random search*) sortea un número fijo de combinaciones de ese espacio: con `RandomizedSearchCV` y 20 sorteos (100 entrenamientos) encontró una combinación con 0,810 de validación cruzada, que en la prueba dio 0,811, casi lo mismo que la configuración ajustada a mano de las cifras de referencia (0,812).

¿Por qué funciona sortear? Porque casi siempre solo uno o dos hiperparámetros importan de verdad, y la rejilla gasta casi todos sus intentos repitiendo los mismos valores de los que importan mientras varía los que no. Veinte sorteos prueban veinte valores distintos de cada uno. Bergstra y Bengio lo mostraron en 2012 y desde entonces la búsqueda aleatoria es el punto de partida razonable cuando hay más de dos hiperparámetros. Existen métodos que aprenden de los intentos anteriores para elegir el siguiente; bibliotecas como Optuna o Hyperopt los ofrecen, a noviembre de 2026, como ejemplos del mercado.

Dos cuidados. Primero, la mejor puntuación de una búsqueda es optimista: entre 100 configuraciones, alguna sale bien en parte por suerte. Por eso la prueba sigue siendo necesaria, y el capítulo 12 muestra la validación cruzada anidada, que mide también el efecto de elegir. Segundo, el preprocesamiento (escalar, imputar, codificar) va dentro del pipeline que se busca, para que se ajuste en cada pliegue solo con sus datos de entrenamiento; el capítulo 10 explica por qué.

> **Laboratorio interactivo: Validar con scikit-learn en la página**
>
> Los 20.000 clientes del curso, generados en tu navegador con la semilla 42. Elige un ejemplo (la partición que cambia con la semilla, la validación cruzada, pliegues estratificados, el historial partido de tres maneras, la búsqueda en rejilla y la fuga), edítalo y ejecútalo. Antes de cargar Python ves el resultado guardado.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-lab-3

## Fuga de datos: la información del futuro que se cuela

Joaquín armó la extracción con todo lo que había en la base, y el capítulo 01 dejó dos columnas en espera: `gestion_retencion` y `dias_sin_pago`. Ximena las prueba. La logística con `gestion_retencion` sube de 0,798 a 0,892 de AUC; con `dias_sin_pago`, a 0,931; con las dos, a 0,959. Un salto así, en un problema donde ningún modelo honesto pasa de 0,81, no es una buena noticia: es una alarma.

Una **fuga de datos** (*data leakage*) es información que el modelo usa al entrenar y al evaluarse, pero que no tendrá cuando se use de verdad. El modelo aprende algo real (la relación existe en los datos), pero inútil: es como apostar en una carrera ya corrida.

> **Imagínalo así.** Un concurso de pronósticos deportivos donde, por error, la planilla de respuestas trae una columna con el marcador final. Quien la usa acierta todo y gana el concurso. Nadie aprendió nada de fútbol: la información venía del futuro. El día que haya que pronosticar un partido de verdad, esa columna estará vacía.

*Diagrama: **La línea del tiempo de la fuga.** La línea negra es la fecha de corte, el 1 de julio de 2026: a su izquierda, lo que se sabía de cada cliente ese día; entre julio y septiembre, la ventana en la que se observa si cancela. La línea roja punteada es el 5 de octubre, el día de la extracción. `gestion_retencion` se registró dentro de la ventana de la etiqueta y `dias_sin_pago` se contó hasta la extracción: las dos miran el futuro. Abajo, la pregunta que detecta cualquier fuga.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/04-validacion.html#04-diagrama-4))

Marisol Cárdenas, la supervisora de las llamadas, dio la pista sin saberlo: «llamar a quien ya pidió la baja no sirve». `gestion_retencion` vale 1 cuando el CRM registró una gestión de retención entre julio y septiembre, y casi todas esas gestiones son clientes que llamaron para darse de baja: la tiene el 55 % de los que cancelan y el 3 % de los demás. No es una señal previa: es la cancelación misma, vista desde la tabla de gestiones. `dias_sin_pago` es más sutil. Se calculó el 5 de octubre, día de la extracción, y no el 1 de julio. Quien canceló en agosto dejó de pagar, así que el 5 de octubre acumula semanas sin pago. La columna parece una variable de facturación inocente; en realidad mide la consecuencia de haber cancelado.

Las fugas tienen tres formas comunes:

- **Fuga de la etiqueta** (*target leakage*): una variable que se registra después de lo que se quiere predecir, o que es la etiqueta disfrazada. Las dos columnas de Joaquín.
- **Contaminación entre entrenamiento y prueba** (*train-test contamination*): calcular algo con todos los datos antes de partir. Escalar con la media de los 20.000 clientes, imputar faltantes con el promedio de todos o elegir las variables más correlacionadas con la etiqueta usando también la prueba. El capítulo 10 la resuelve con pipelines.
- **Fuga por la partición**: el mismo cliente en los dos lados, o el futuro en el entrenamiento, como en la sección anterior.

Lo más peligroso es que **la validación cruzada no detecta la fuga de la etiqueta**: con las dos columnas, la validación cruzada da 0,895 y 0,932, igual de inflada que la prueba, porque todos los pliegues comparten el mismo error. Ninguna técnica de partición protege de una columna que mira el futuro. Lo que protege es una pregunta, hecha columna por columna: **¿este dato existía el 1 de julio, el día en que el modelo tendría que predecir?** Y tres hábitos que la acompañan: desconfiar de un salto grande de desempeño, mirar qué variables pesan más en el modelo (si la más importante es una que nadie esperaba, investigarla; el capítulo 11 da las herramientas) y pedirle al dueño de cada tabla la fecha en que se calcula cada campo.

> **En la práctica.** **La fecha al lado de cada columna.** Ximena le pidió a Joaquín que agregara a la extracción una columna de metadatos que no va al modelo: la fecha en que se calculó cada variable. Ahí quedó escrito lo que ya sospechaban: `dias_sin_pago`, calculada el 5 de octubre, y `gestion_retencion`, registrada entre julio y septiembre. Las dos siguen en la tabla, porque sirven para otros análisis, pero quedan fuera de cualquier modelo de cancelación. Joaquín se comprometió a calcular los días sin pago «al corte» en la próxima extracción, y la plantilla del área trae desde entonces una regla escrita: toda variable se calcula con lo que se sabía en la fecha de corte, y la que no se pueda calcular así, no entra.

## El conjunto de prueba se usa una sola vez

Volvamos a la tabla de quince filas. Cada vez que Ximena miró la prueba y cambió algo, el modelo aprendió un poco de esos 5.000 clientes a través de ella. Ningún coeficiente vio la prueba, pero las decisiones sí. Al final, la mejor fila tiene un número optimista: la mejor de quince mediciones ruidosas tiende a ser una que tuvo suerte. Es la misma razón por la que la mejor puntuación de una búsqueda de hiperparámetros sobrestima.

La regla es simple de decir y difícil de cumplir: **la prueba se mira una vez, al final, con el modelo ya elegido**. Todo lo demás se decide con validación cruzada sobre el entrenamiento. Ximena rehízo el trabajo así: eligió con validación cruzada (logística, 0,800 ± 0,010, y con la búsqueda aleatoria, el *gradient boosting*, 0,810), reentrenó los dos finalistas con los 15.000 clientes y miró la prueba una sola vez: 0,798 y 0,811. Los dos números de prueba se parecen a los de validación, que es justo lo que se espera cuando nadie hizo trampa.

¿Y si ya se rompió el candado? Si la prueba se usó para decidir, deja de ser prueba. Lo honesto es decirlo («este número está algo inflado») y, cuando se pueda, conseguir datos nuevos: en Retención es fácil, porque cada trimestre trae clientes nuevos con su etiqueta. El modelo elegido en julio se puede volver a medir en octubre con clientes que nadie miró. Esa medición en datos posteriores es, además, la primera forma de vigilancia de un modelo en producción, que el curso [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html) lleva mucho más lejos.

### Práctica (en la terminal): Validar sin engañarse, en tu computadora

Vas a correr, sobre los datos del curso, la validación cruzada de la logística, una búsqueda en rejilla de C con la prueba usada una sola vez, el historial partido al azar y por cliente, y la fuga. Necesitas la carpeta `datos-churn` con sus datos y el entorno del capítulo 01.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `validar.py` dentro de `datos-churn`:

```
"""Validación honesta: validación cruzada, búsqueda en rejilla, particiones del historial y la fuga."""
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import (GridSearchCV, GroupKFold, KFold, StratifiedKFold,
                                     cross_val_score, train_test_split)
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]

def logistica(num=NUM):
    prep = ColumnTransformer([("num", StandardScaler(), num),
                              ("cat", OneHotEncoder(handle_unknown="ignore"), CAT)])
    return make_pipeline(prep, LogisticRegression(max_iter=1000))

df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)
cv = StratifiedKFold(5, shuffle=True, random_state=42)

# 1. Validación cruzada sobre los 15.000 de entrenamiento
aucs = cross_val_score(logistica(), ent, ent.cancela, cv=cv, scoring="roc_auc")
print("1. Validación cruzada:", aucs.round(3), f"promedio {aucs.mean():.3f} ± {aucs.std():.3f}")

# 2. Búsqueda en rejilla de C, y la prueba una sola vez al final
busca = GridSearchCV(logistica(), {"logisticregression__C": [0.001, 0.01, 0.1, 1, 10]},
                     cv=cv, scoring="roc_auc").fit(ent, ent.cancela)
auc_prueba = roc_auc_score(pru.cancela, busca.predict_proba(pru)[:, 1])
print("2. Mejor C:", busca.best_params_["logisticregression__C"],
      f"· validación {busca.best_score_:.3f} · prueba (una sola vez) {auc_prueba:.3f}")

# 3. El historial: pliegues al azar frente a pliegues por cliente
h = pd.read_csv("datos/historial.csv")
bosque = make_pipeline(ColumnTransformer([("num", "passthrough", NUM),
                                          ("cat", OneHotEncoder(handle_unknown="ignore"), CAT)]),
                       RandomForestClassifier(100, random_state=42, n_jobs=-1))
azar = cross_val_score(bosque, h, h.cancela, cv=KFold(5, shuffle=True, random_state=42), scoring="roc_auc")
grupo = cross_val_score(bosque, h, h.cancela, cv=GroupKFold(5), groups=h.cliente_id, scoring="roc_auc")
print(f"3. Historial · pliegues al azar {azar.mean():.3f} · pliegues por cliente {grupo.mean():.3f}")

# 4. La fuga: misma validación, con y sin las columnas que miran el futuro
for extra in [[], ["gestion_retencion"], ["dias_sin_pago"]]:
    nombre = "+ " + extra[0] if extra else "modelo honesto"
    auc = cross_val_score(logistica(NUM + extra), ent, ent.cancela, cv=cv, scoring="roc_auc").mean()
    print(f"4. {nombre:20} validación cruzada {auc:.3f}")
```

2. Córrelo (el bosque sobre el historial tarda alrededor de un minuto):

```
# Windows
python validar.py

# macOS y Linux
python3 validar.py
```

3. Cambia `GroupKFold(5)` por `KFold(5, shuffle=True, random_state=42)` en la línea de `grupo`, vuelve a correrlo y compara.

**Qué observar:** la validación cruzada da cinco AUC entre 0,786 y 0,817, con promedio 0,800 ± 0,010. La rejilla elige C = 0,1 con 0,800 de validación, y la prueba, mirada una sola vez, da 0,798: casi lo mismo, porque nadie la usó para decidir. En el historial, los pliegues al azar dan 0,831 y los pliegues por cliente 0,757; al cambiar `GroupKFold` por `KFold`, la diferencia desaparece y los dos números quedan inflados. Las dos fugas suben la validación cruzada a 0,895 y 0,932: la validación no las detecta. Con otras versiones de scikit-learn las cifras pueden variar en el tercer decimal.

## La idea clave

Medir bien es separar usos. El entrenamiento enseña, la validación elige y la prueba informa, una sola vez, al final. La validación cruzada de k pliegues usa todo el entrenamiento para validar y da, además de un promedio, una desviación que dice cuánto confiar en las diferencias. La partición tiene que imitar el uso real: estratificada si las clases están desbalanceadas, por grupo si un cliente aparece varias veces, en el tiempo si el modelo predecirá meses que no han pasado. Los hiperparámetros se buscan con validación cruzada, en rejilla o con sorteos. Y ninguna partición protege de la fuga de la etiqueta: solo la pregunta de si cada dato existía en la fecha de corte.

## Pruébate

### Pruébate

- **¿Para qué sirve el conjunto de validación, si ya existe el de prueba?**
  Respuesta: Para elegir: modelos, hiperparámetros y variables. La prueba no puede usarse para elegir porque dejaría de ser una medición sobre datos que no participaron en ninguna decisión.
- **Dos modelos dan 0,800 ± 0,010 y 0,806 ± 0,012 en validación cruzada de cinco pliegues. ¿Cuál eliges?**
  Respuesta: La diferencia es menor que la desviación entre pliegues, así que la validación no permite decir que uno sea mejor. Conviene preferir el más simple o el más fácil de explicar y mantener.
- **¿Por qué partir el historial al azar por filas infla el AUC?**
  Respuesta: Porque el mismo cliente aparece en varios meses con rasgos casi iguales; al partir por filas, casi todos los clientes de la prueba tienen fotos en el entrenamiento y el modelo los reconoce en vez de predecir. La partición por cliente lo evita.
- **¿Qué diferencia hay entre un parámetro y un hiperparámetro? Da un ejemplo de cada uno.**
  Respuesta: El parámetro lo aprende el modelo de los datos (un coeficiente de la logística); el hiperparámetro se fija antes de entrenar y controla cómo aprende (la k de k vecinos o el C de la logística).
- **Una variable sube el AUC de 0,80 a 0,93. ¿Qué preguntas haces antes de celebrar?**
  Respuesta: Si ese dato existía en la fecha de corte, cuándo y cómo se calcula, y si no es la etiqueta disfrazada. Un salto así en un problema difícil suele ser una fuga.
- **¿Por qué la validación cruzada no detecta `dias_sin_pago`?**
  Respuesta: Porque la fuga está en los datos: todos los pliegues tienen la columna calculada después del corte, así que el modelo la aprovecha en todos y el resultado sale igual de inflado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la validación cruzada dejando uno fuera (*leave-one-out*) y por qué su estimación puede tener mucha varianza aunque use casi todos los datos en cada vuelta?
   Pista: busca «LOOCV bias variance» en el capítulo 5 de «An Introduction to Statistical Learning».
2. ¿Por qué la desviación entre pliegues subestima la incertidumbre real de la validación cruzada?
   Pista: busca el artículo de Bengio y Grandvalet (2004) «No unbiased estimator of the variance of k-fold cross-validation».
3. ¿Qué son la purga y el embargo en la validación de modelos financieros, y qué problema de las particiones en el tiempo resuelven?
   Pista: busca «purged k-fold cross-validation López de Prado».
4. ¿Cómo funciona la optimización bayesiana de hiperparámetros y qué es un estimador de Parzen con estructura de árbol (TPE)?
   Pista: busca la documentación de Optuna sobre sus *samplers*.
5. ¿Qué propone el «holdout reutilizable» para poder consultar varias veces un conjunto de prueba sin inflarlo?
   Pista: busca Dwork y otros, «The reusable holdout», *Science* 2015.

## Para saber más

### Para saber más

- [scikit-learn: Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html) · validación cruzada, pliegues por grupo y en el tiempo, con diagramas de cada partición, en inglés
- [scikit-learn: Tuning the hyper-parameters of an estimator](https://scikit-learn.org/stable/modules/grid_search.html) · GridSearchCV, RandomizedSearchCV y la búsqueda por mitades, en inglés
- [Random Search for Hyper-Parameter Optimization](https://www.jmlr.org/papers/v13/bergstra12a.html) · el artículo de Bergstra y Bengio (2012) sobre por qué sortear le gana a la rejilla, en inglés
- [scikit-learn: Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html) · fugas de datos y cómo evitarlas con pipelines, en inglés

---

# Métricas: matriz de confusión, ROC y calibración

*«El modelo acierta en el 87 % de los clientes», le dice Ximena a Fernando. Marisol hace la pregunta incómoda: «¿y a cuántos de los que se van encuentra?». A 16 de cada 100. Este capítulo enseña a leer la matriz de confusión, a mover el umbral, a comparar modelos con las curvas ROC y PR, a revisar si las probabilidades dicen la verdad y a elegir la métrica por lo que cuesta cada error.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html.

## La matriz de confusión

Con la validación del capítulo 04 en orden, Ximena presenta la regresión logística en la reunión de Retención: exactitud de 87,1 % en los 5.000 clientes de prueba. Fernando Aguilar asiente. Marisol Cárdenas, que dirige a los 12 agentes que llaman a los clientes, pregunta otra cosa: «De los que se van, ¿a cuántos me encuentra la lista?». Ximena busca el dato: de 687 que cancelan, la lista encuentra a 111. Dieciséis de cada cien.

La exactitud no mentía, pero contestaba otra pregunta. Para saber qué le pasa a cada cliente hace falta mirar los aciertos y los errores por separado.

> **Imagínalo así.** Un detector de humo puede fallar de dos maneras. Puede sonar cuando alguien tuesta pan, una falsa alarma que molesta pero no hace daño grave. O puede quedarse callado durante un incendio, un error que puede costarlo todo. Decir «el detector acierta el 99 % de los días» no dice nada útil: casi ningún día hay incendio. Lo que importa es cuántos incendios detecta y cuántas falsas alarmas da.

La **matriz de confusión** (*confusion matrix*) cuenta los cuatro casos posibles cuando un modelo responde sí o no. Se llama **positivo** al caso que interesa encontrar, aquí «cancela», sin que eso signifique que sea bueno:

- **Verdadero positivo** (*true positive*, VP): el modelo dice «cancela» y el cliente cancela. Una llamada útil.
- **Falso negativo** (*false negative*, FN): dice «se queda» y el cliente cancela. Se fue sin que nadie lo llamara.
- **Falso positivo** (*false positive*, FP): dice «cancela» y el cliente se iba a quedar. Una llamada y un descuento de más.
- **Verdadero negativo** (*true negative*, VN): dice «se queda» y se queda.

*Diagrama: **La matriz de confusión y lo que se calcula con ella.** A la izquierda, la matriz de la regresión logística con el umbral 0,5 en los 5.000 clientes de prueba: las filas son lo que pasó y las columnas, lo que predijo el modelo. En verde, los aciertos (111 y 4.244); en rojo, los errores (576 y 69). La columna izquierda son los 180 clientes que Marisol llamaría. A la derecha, cada métrica con su fórmula, el cálculo con estos números y la pregunta que responde.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-diagrama-1))

En scikit-learn, `confusion_matrix(y, prediccion)` devuelve la matriz con las filas en el orden de las clases, 0 y luego 1: arriba a la izquierda quedan los verdaderos negativos y abajo a la derecha los verdaderos positivos. Es el mismo contenido que la figura, en otro orden. Conviene acostumbrarse a mirar siempre la matriz completa antes que cualquier resumen: cuatro números dicen todo lo que un modelo de dos clases hizo en un conjunto de datos.

## Exactitud, precisión, exhaustividad y F1

De la matriz salen las métricas de uso diario. Cada una responde una pregunta distinta, y el error más común es usar una cuando la pregunta del negocio es otra.

**Exactitud** (*accuracy*): la parte de clientes bien clasificados, $(VP + VN) / \text{total}$. La logística da 0,871. Pero la línea base del capítulo 01, decir que nadie cancela, da 0,863 sin encontrar a nadie. Con clases desbalanceadas, la exactitud premia al modelo que casi siempre dice «se queda».

**Precisión** (*precision*): de los que el modelo marca, cuántos cancelan de verdad, $VP / (VP + FP)$. Con el umbral 0,5, 111 de 180: 0,617. Le importa a Marisol, porque cada llamada inútil cuesta.

**Exhaustividad** (*recall*), también llamada **sensibilidad** (*sensitivity*) o tasa de verdaderos positivos: de los que cancelan, cuántos encuentra el modelo, $VP / (VP + FN)$. 111 de 687: 0,162. Le importa a Fernando, porque cada cliente que se va sin llamada es dinero perdido.

**F1** (*F1 score*): la **media armónica** (*harmonic mean*) de precisión y exhaustividad, $2 \cdot P \cdot E / (P + E)$. A diferencia del promedio común, castiga que una de las dos sea baja: con 0,617 y 0,162, el promedio sería 0,39 pero el F1 es 0,256. Sirve para resumir en un número cuando no hay costos claros, y por eso mismo hay que usarlo con cuidado: supone que los dos errores pesan parecido.

Dos métricas más miran a los que se quedan. La **especificidad** (*specificity*), $VN / (VN + FP)$, dice cuántos de los que se quedan fueron bien dejados en paz: 0,984. Su complemento, la **tasa de falsos positivos** (*false positive rate*), 0,016, es el eje horizontal de la curva ROC que viene más adelante.

Con estas métricas, la regla de Fernando (llamar a quien tiene dos o más reclamos en 90 días) se puede comparar de igual a igual: en la prueba marca a 591 clientes, con precisión 0,244 y exhaustividad 0,210. Encuentra más clientes que la logística con el umbral 0,5, pero con la mitad de precisión. ¿Cuál es mejor? Todavía no se puede decir: depende de dónde se ponga el umbral y de cuánto cueste cada error. Las dos secciones siguientes y la última del capítulo lo resuelven.

`classification_report` imprime todas estas métricas para cada clase de una vez, y es lo primero que conviene mirar después de la matriz.

## El umbral de decisión

La logística no responde «cancela» o «se queda». Responde una probabilidad para cada cliente, y alguien decide desde qué probabilidad se llama. Ese corte es el **umbral de decisión** (*decision threshold*). El método `predict` de scikit-learn usa 0,5 sin preguntarle a nadie; `predict_proba` devuelve las probabilidades y deja la decisión en tus manos.

> **Imagínalo así.** La sensibilidad de un detector de metales en un aeropuerto. Muy sensible, suena con un cinturón y la fila se vuelve eterna. Poco sensible, no suena con nada y pasan cosas que no deberían. El aparato es el mismo; lo que cambia es dónde está la perilla. Y la perilla no la decide el fabricante: la decide el aeropuerto según lo que le cueste cada error.

En el problema de Retención, el 0,5 es un umbral muy alto. La tasa de cancelación es de 13,7 %, así que pocos clientes llegan a una probabilidad de 50 %: solo 180 de 5.000. Al bajar el umbral se marca a más gente, se encuentra a más de los que se van y se llama a más de los que se quedaban:

| Umbral | Llamadas | Aciertos (VP) | Precisión | Exhaustividad |
|---|---|---|---|---|
| 0,5 | 180 | 111 | 0,617 | 0,162 |
| 0,3 | 622 | 283 | 0,455 | 0,412 |
| 0,243 | 882 | 351 | 0,398 | 0,511 |
| 0,1 | 2.266 | 567 | 0,250 | 0,825 |

Precisión y exhaustividad se mueven en sentido contrario: no hay umbral que mejore las dos. El modelo es el mismo en todas las filas; lo único que cambia es la decisión que se toma con él. Por eso tiene sentido separar dos preguntas: qué tan bien **ordena** el modelo a los clientes del más al menos riesgoso, y dónde conviene **cortar** esa lista. La primera la responden las curvas de la sección siguiente; la segunda, los costos.

> **Laboratorio interactivo: Mueve el umbral y mira la matriz de confusión y el punto sobre la curva ROC**
>
> Las probabilidades reales de tres modelos en los 5.000 clientes de prueba. Mueve el umbral y mira cómo cambian la matriz, las métricas y el punto rojo sobre las curvas ROC y de precisión y exhaustividad. El rombo gris es la regla de Fernando: busca un umbral que la supere en precisión y en exhaustividad a la vez. Cambia de modelo y observa que el AUC no depende del umbral.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-lab-1

## Curva ROC y área bajo la curva; curva de precisión y exhaustividad

Si se recorren todos los umbrales, de 1 a 0, y para cada uno se dibuja un punto con la tasa de falsos positivos en el eje horizontal y la exhaustividad en el vertical, se obtiene la **curva ROC** (*Receiver Operating Characteristic*, característica operativa del receptor). El nombre viene de los radares de la Segunda Guerra Mundial, donde había que distinguir aviones de ruido. La curva empieza en (0, 0), con un umbral tan alto que nadie es marcado, y termina en (1, 1), cuando todos lo son. Un modelo que adivina al azar queda sobre la diagonal; uno perfecto sube derecho hasta (0, 1).

*Diagrama: **Las dos curvas de la regresión logística, con datos reales.** A la izquierda, la curva ROC (azul) con el área bajo ella sombreada, la diagonal del azar y los puntos de los umbrales 0,5 y 0,243: bajar el umbral mueve el punto hacia arriba y a la derecha. A la derecha, la curva de precisión y exhaustividad con la línea del azar en 13,7 %, la tasa de cancelación: la precisión empieza alta con los pocos clientes más riesgosos y cae a medida que se marca a más gente.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-diagrama-2))

El **área bajo la curva ROC** (*area under the curve*, AUC) resume la curva en un número entre 0,5 (azar) y 1 (perfecto). Tiene una lectura concreta: es la probabilidad de que, tomando al azar un cliente que cancela y uno que se queda, el modelo le dé más riesgo al que cancela. La logística tiene AUC 0,798: acierta ese orden en cerca de 8 de cada 10 parejas. El *gradient boosting* del capítulo 03 llega a 0,812 y k vecinos con k = 15, a 0,751. El AUC compara modelos sin elegir un umbral y no cambia si las probabilidades se estiran o se encogen mientras el orden se mantenga.

Su debilidad aparece con clases muy desbalanceadas. El eje horizontal divide los falsos positivos entre los 4.313 clientes que se quedan, un número grande, así que cientos de llamadas inútiles se ven como un movimiento pequeño. La **curva de precisión y exhaustividad** (*precision-recall curve*, curva PR) pone la exhaustividad en el eje horizontal y la precisión en el vertical, y por eso muestra justo lo que le preocupa a Marisol: cuánto se ensucia la lista al querer encontrar a más. Su resumen es la **precisión promedio** (*average precision*, AP). La logística tiene 0,421, contra 0,137 de un modelo al azar (que es la tasa de cancelación); el *gradient boosting*, 0,452.

Otra manera de leer lo mismo, que los equipos de negocio entienden enseguida: ordenar a los 5.000 clientes por riesgo y partirlos en diez tramos de 500. En el primer tramo, el 10 % más riesgoso, cancela el 47,4 %; en el segundo, el 28,2 %; en el último, casi nadie. Si Marisol solo pudiera hacer 500 llamadas, llamaría a ese primer tramo y encontraría a 237 de los 687 que se van. Esta **precisión en los primeros k** (*precision at k*) es la métrica natural cuando la capacidad de acción es fija.

## Calibración: cuando el modelo dice 70 %, ¿pasa 70 % de las veces?

El AUC dice si el modelo ordena bien. No dice si sus probabilidades significan lo que dicen. Un modelo que da 0,9 a los riesgosos y 0,8 a los demás puede ordenar perfecto y, aun así, exagerar todo. Para usar las probabilidades en cuentas de dinero, como en la sección final, hace falta otra cualidad: la **calibración** (*calibration*).

> **Imagínalo así.** Un pronóstico del tiempo está bien calibrado si, de todos los días en que anunció 30 % de lluvia, llovió más o menos en 3 de cada 10. Si anunció 30 % y llovió en 8 de cada 10, el pronosticador puede ser bueno para decir qué días son más lluviosos que otros, pero sus porcentajes no sirven para decidir si llevar paraguas.

Para revisarla se arma un **diagrama de calibración** (*reliability diagram*): se ordena a los clientes por la probabilidad que da el modelo, se los parte en grupos (por ejemplo, diez de igual tamaño) y en cada grupo se compara la probabilidad promedio que dijo el modelo con la proporción que de verdad canceló. Si los puntos caen sobre la diagonal, el modelo está calibrado. En scikit-learn lo calcula `calibration_curve`.

La logística de Ximena está bien calibrada: en su grupo más riesgoso dice 0,49 y cancela el 0,47; en el de 0,18, cancela el 0,19. No es casualidad: la logística se entrena minimizando la **pérdida logarítmica** (*log loss*), que castiga directamente las probabilidades mal puestas. En cambio, la logística con `class_weight="balanced"` del capítulo 03, que da más peso a los que cancelan para marcar a más gente, tiene exactamente el mismo AUC (0,798) y probabilidades infladas: en promedio dice 39,8 % cuando la tasa real es 13,7 %, y en su grupo más riesgoso dice 0,85 cuando cancela el 0,48. Ordena igual de bien; sus números no sirven para calcular ganancias.

Una medida de un solo número es el **puntaje de Brier** (*Brier score*): el error cuadrático promedio entre la probabilidad y lo que pasó (1 si canceló, 0 si no). Más bajo es mejor. La logística tiene 0,098; decir 13,7 % a todos daría 0,119; la logística balanceada, 0,183, peor que no saber nada. El puntaje lo propuso el meteorólogo Glenn Brier en 1950, precisamente para evaluar pronósticos de lluvia.

Un modelo descalibrado se puede **recalibrar**: se le pone encima una función que corrige sus probabilidades sin cambiar el orden de los clientes. El **escalado de Platt** (*Platt scaling*) ajusta una pequeña regresión logística sobre la probabilidad original; la **regresión isotónica** (*isotonic regression*) ajusta una escalera que solo puede subir. En scikit-learn las dos están en `CalibratedClassifierCV`, que ajusta la corrección con datos que el modelo no usó para aprender. Si se calibra con los mismos datos con que se evalúa, el resultado sale optimista: es la regla del capítulo 04 otra vez.

> **Laboratorio interactivo: Calibración: cuando el modelo dice una probabilidad, ¿cuántos cancelan de verdad?**
>
> El diagrama de calibración de cuatro modelos en clientes de prueba. Compara la logística con la balanceada: el mismo orden y probabilidades muy distintas. Prueba k vecinos y el *gradient boosting*, cambia el número de grupos y pulsa «Recalibradas con Platt» para corregir las probabilidades con la otra mitad de los datos. Mira el puntaje de Brier en cada caso.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-lab-3

> **Un caso real.** **Los pronosticadores de lluvia que sí estaban calibrados.** En 1977, los estadísticos Allan Murphy y Robert Winkler revisaron miles de pronósticos de precipitación del Servicio Meteorológico Nacional de Estados Unidos, que desde fines de los años sesenta se publicaban como probabilidades. Encontraron que los pronosticadores estaban notablemente bien calibrados: cuando decían 30 %, llovía cerca del 30 % de las veces, y así en casi toda la escala. El estudio se volvió la referencia de que las probabilidades pueden y deben verificarse contra lo que pasa, y su método es el mismo diagrama de calibración que hoy se usa con los modelos.

## Métricas de regresión: MAE, RMSE y R²

Cuando la respuesta es un número, como el consumo de datos del capítulo 02, no hay matriz de confusión: el error de cada cliente es la distancia entre lo predicho y lo real. Las métricas difieren en cómo suman esas distancias.

> **Imagínalo así.** Dos repartidores llegan tarde. Uno llega 10 minutos tarde todos los días; el otro llega a tiempo casi siempre y un día llega con dos horas de retraso. En promedio de minutos pueden quedar parecidos, pero si a ti te importa sobre todo no quedarte sin almuerzo un día, preferirás al primero. Elegir la métrica es decir cuánto te duele un error grande.

- **Error absoluto medio** (*mean absolute error*, MAE): el promedio de las distancias, $\frac{1}{n}\sum |y - \hat{y}|$. Se lee en las unidades de la respuesta. La regresión lineal del capítulo 02, entrenada con 300 clientes, tiene MAE de 74,3 GB en la prueba: en promedio se equivoca en unos 74 GB por cliente.
- **Raíz del error cuadrático medio** (*root mean squared error*, RMSE): eleva cada error al cuadrado, promedia y saca la raíz, $\sqrt{\frac{1}{n}\sum (y - \hat{y})^2}$. También en GB, pero pesa más los errores grandes: 98,8 GB para el mismo modelo. Cuanto más se separan RMSE y MAE, más errores grandes hay.
- **Coeficiente de determinación** (*coefficient of determination*, R²): cuánto mejor es el modelo que predecir siempre la media, $R^2 = 1 - \frac{\sum (y - \hat{y})^2}{\sum (y - \bar{y})^2}$. Vale 1 si acierta todo, 0 si es igual que la media y puede ser negativo si es peor, como el polinomio sin freno del capítulo 02. La lineal tiene 0,458.

La línea base también existe aquí: predecir la media del entrenamiento para todos da MAE de 105,1 GB, RMSE de 134,6 GB y R² prácticamente 0. Un modelo de regresión se juzga contra eso, igual que uno de clasificación se juzga contra «nadie cancela».

Hay una métrica popular que conviene usar con cuidado: el **error porcentual absoluto medio** (*mean absolute percentage error*, MAPE), que divide cada error por el valor real. Es fácil de comunicar («nos equivocamos en 20 %»), pero explota cuando hay valores reales cercanos a cero, como un cliente que casi no consumió datos. Y siempre que se pueda, conviene traducir el error a la decisión: si el consumo predicho sirve para ofrecer un cambio de plan, lo que importa es a cuántos clientes se les ofrece el plan equivocado.

## El costo de cada error: elegir la métrica por el negocio

La pregunta de la reunión sigue abierta: ¿qué umbral? Ninguna métrica de las anteriores la responde sola. La responde el negocio, con los números que Fernando y Marisol conocen y que el capítulo 01 dejó escritos:

- un cliente que se va vale **US$ 360**, doce meses de margen de US$ 30;
- la acción de retención, la llamada más el descuento, cuesta **US$ 35** por cliente contactado;
- la oferta convence al **40 %** de los que iban a cancelar.

De ahí sale el valor de cada casilla de la matriz. Un verdadero positivo gana $0{,}40 \times 360 - 35 = 109$ dólares. Un falso positivo cuesta 35: la llamada y el descuento para alguien que se quedaba igual. Un falso negativo cuesta 109: la ganancia que se pierde por no llamar. Un verdadero negativo no cuesta nada. La **ganancia** de una lista es $109 \cdot VP - 35 \cdot FP$.

*Diagrama: **Del costo de cada error al umbral.** De izquierda a derecha: los datos del negocio, que ponen Fernando y Marisol; el valor de cada tipo de acierto y de error; la cuenta que da el umbral, y la ganancia en los 5.000 clientes de prueba con cada estrategia. Abajo, una guía para elegir la métrica según qué error sea más caro.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-diagrama-3))

Si las probabilidades están calibradas, el umbral se puede calcular antes de mirar ningún dato. Llamar a un cliente con probabilidad $p$ de cancelar gana en promedio $p \times 109$ y cuesta en promedio $(1 - p) \times 35$. Conviene llamar cuando lo primero supera a lo segundo, es decir, cuando

$$
p > \frac{35}{35 + 109} = 0{,}243
$$

En la prueba, ese umbral da la mejor ganancia de la tabla:

| Estrategia | Llamadas | Aciertos | Ganancia |
|---|---|---|---|
| Llamar a nadie | 0 | 0 | US$ 0 |
| Llamar a todos | 5.000 | 687 | −US$ 76.072 |
| Regla de Fernando (2 o más reclamos) | 591 | 144 | US$ 51 |
| Logística, umbral 0,5 | 180 | 111 | US$ 9.684 |
| Logística, umbral 0,3 | 622 | 283 | US$ 18.982 |
| **Logística, umbral 0,243** | **882** | **351** | **US$ 19.674** |
| Logística, umbral 0,1 | 2.266 | 567 | US$ 2.338 |

Tres lecturas. Primero, el mismo modelo duplica la ganancia solo por cambiar el umbral de 0,5 a 0,243: la decisión vale tanto como el modelo. Segundo, la regla de Fernando, que encuentra a más clientes que la logística con 0,5, casi no gana dinero: llama a demasiada gente que se iba a quedar. Tercero, el umbral teórico funciona porque la logística está calibrada; con la versión balanceada, cuyas probabilidades están infladas, el mismo 0,243 marcaría a muchos más clientes de los que conviene. Calibración y costos van juntos.

El umbral que maximiza la ganancia en la prueba cae muy cerca del teórico, alrededor de 0,25. Pero no se elige mirando la prueba: se calcula con los costos o se busca con validación cruzada, por la misma razón que todo lo demás en el capítulo 04.

Cuando no hay costos en dólares, la guía es la de la figura: si el falso negativo es el error caro (un cliente valioso que se va, un fraude que pasa, una enfermedad sin diagnosticar), se mira la exhaustividad y se baja el umbral; si el caro es el falso positivo (una acción costosa o molesta), se mira la precisión y se sube; para comparar modelos sin decidir todavía, el AUC o la precisión promedio; y si la capacidad de acción es fija, la precisión en los primeros k.

> **Laboratorio interactivo: Asigna un costo a cada error y encuentra el umbral que da más ganancia**
>
> La curva de ganancia de la logística en los 5.000 clientes de prueba según el umbral, con los costos de Retención. Mueve el valor del cliente, el costo de la llamada y la parte que convence la oferta, y mira cómo se corre el mejor umbral y cómo cambia la tabla de estrategias. Prueba un costo de llamada alto para ver cuándo conviene no llamar a nadie.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-lab-2

> **Laboratorio interactivo: Métricas con scikit-learn en la página**
>
> Los 20.000 clientes del curso, generados en tu navegador. Elige un ejemplo (matriz e informe de clasificación, AUC y precisión promedio, el umbral de más ganancia, la calibración de la logística normal y la balanceada, y las métricas de regresión del consumo), edítalo y ejecútalo. Antes de cargar Python ves el resultado guardado.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html#05-lab-4

### Práctica (en la terminal): Todas las métricas del modelo de cancelación, en tu computadora

Vas a calcular la matriz y el informe de clasificación, el AUC, la precisión promedio y el puntaje de Brier, la ganancia con cinco umbrales y la calibración, y a guardar las curvas ROC, PR y de calibración en una imagen. Entra a `datos-churn` y activa el entorno, como en el capítulo 01.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `metricas.py`:

```
"""Métricas del modelo de cancelación: matriz, ROC y PR, umbral por costos y calibración."""
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.calibration import calibration_curve
from sklearn.compose import ColumnTransformer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import (average_precision_score, brier_score_loss, classification_report,
                             confusion_matrix, precision_recall_curve, roc_auc_score, roc_curve)
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)
prep = ColumnTransformer([("num", StandardScaler(), NUM),
                          ("cat", OneHotEncoder(handle_unknown="ignore"), CAT)])
modelo = make_pipeline(prep, LogisticRegression(max_iter=1000)).fit(ent, ent.cancela)
p, y = modelo.predict_proba(pru)[:, 1], pru.cancela.to_numpy()

# 1. Matriz de confusión e informe con el umbral 0,5
print(confusion_matrix(y, p >= 0.5))
print(classification_report(y, p >= 0.5, target_names=["se queda", "cancela"], digits=3))

# 2. Métricas que no dependen del umbral
print(f"AUC {roc_auc_score(y, p):.3f} · precisión promedio {average_precision_score(y, p):.3f}"
      f" · Brier {brier_score_loss(y, p):.4f}\n")

# 3. Ganancia según el umbral: cada acierto gana 109, cada falso positivo cuesta 35
GANA, CUESTA = 0.40 * 360 - 35, 35
filas = []
for t in [0.1, 0.2, 0.243, 0.3, 0.5]:
    vp, fp = ((p >= t) & (y == 1)).sum(), ((p >= t) & (y == 0)).sum()
    filas.append({"umbral": t, "llamadas": vp + fp, "aciertos": vp, "ganancia US$": vp * GANA - fp * CUESTA})
print(pd.DataFrame(filas).to_string(index=False), "\n")

# 4. Calibración en 10 grupos de igual tamaño
real, dice = calibration_curve(y, p, n_bins=10, strategy="quantile")
print("dice:", dice.round(2))
print("pasa:", real.round(2))

# 5. Las tres gráficas en un archivo
fig, ax = plt.subplots(1, 3, figsize=(13, 4))
fpr, tpr, _ = roc_curve(y, p)
ax[0].plot(fpr, tpr); ax[0].plot([0, 1], [0, 1], "--")
ax[0].set(title="ROC", xlabel="tasa de falsos positivos", ylabel="exhaustividad")
prec, exh, _ = precision_recall_curve(y, p)
ax[1].plot(exh, prec); ax[1].axhline(y.mean(), ls="--")
ax[1].set(title="Precisión y exhaustividad", xlabel="exhaustividad", ylabel="precisión")
ax[2].plot(dice, real, "o-"); ax[2].plot([0, 0.6], [0, 0.6], "--")
ax[2].set(title="Calibración", xlabel="probabilidad que dice", ylabel="cancelan de verdad")
fig.tight_layout()
fig.savefig("metricas.png", dpi=110)
print("Gráficas en metricas.png")
```

2. Córrelo y abre `metricas.png`:

```
# Windows
python metricas.py

# macOS y Linux
python3 metricas.py
```

3. Agrega `class_weight="balanced"` a `LogisticRegression(...)`, vuelve a correrlo y compara la calibración y la ganancia con el umbral 0,243.

**Qué observar:** la matriz es `[[4244 69] [576 111]]` (scikit-learn pone primero a los que se quedan). El informe da precisión 0,617 y exhaustividad 0,162 para «cancela», y exactitud 0,871. El AUC es 0,798, la precisión promedio 0,421 y el Brier 0,0982. La ganancia pasa de US$ 9.684 con el umbral 0,5 a US$ 19.674 con 0,243. En la calibración, «dice» y «pasa» casi coinciden en los diez grupos. Con la versión balanceada, el AUC no cambia, pero «dice» queda muy por encima de «pasa» y el umbral 0,243 marca a muchos más clientes y gana menos. Con otras versiones de scikit-learn las cifras pueden variar en el tercer decimal.

> **En la práctica.** **La lista de octubre.** Ximena volvió a la reunión con otra lámina. Ya no decía «87 % de exactitud», sino: «Con el umbral 0,243, en cada 5.000 clientes llamamos a 882, encontramos a la mitad de los que se van y ganamos unos US$ 19.700, frente a US$ 51 con la regla de los reclamos». Marisol preguntó si sus agentes daban abasto; la respuesta llevó a una segunda versión de la lista, ordenada por riesgo, para que el equipo llame de arriba hacia abajo hasta donde alcance. Fernando pidió una sola cosa más: que el umbral se recalcule si cambia el precio del descuento.

## La idea clave

Una métrica es una pregunta, y hay que elegir la que hace el negocio. La matriz de confusión cuenta los cuatro casos; la exactitud engaña cuando las clases están desbalanceadas; la precisión mira a los que se marca y la exhaustividad a los que se busca. El umbral es una decisión separada del modelo: las curvas ROC y PR miden qué tan bien ordena, y el AUC y la precisión promedio lo resumen sin cortar. Para que las probabilidades sirvan en cuentas de dinero tienen que estar calibradas. Y con el costo de cada error, el umbral sale de una cuenta: aquí, 0,243, que duplica la ganancia del 0,5 con el mismo modelo.

## Pruébate

### Pruébate

- **Un modelo tiene exactitud de 0,87 en un problema donde el 13,7 % cancela. ¿Es bueno?**
  Respuesta: No se puede saber con ese dato: decir que nadie cancela ya da 0,863. Hay que mirar la matriz de confusión, la exhaustividad y la precisión, o el AUC.
- **¿Qué diferencia hay entre precisión y exhaustividad, dicho con las llamadas de Marisol?**
  Respuesta: La precisión es qué parte de las llamadas fue a clientes que iban a cancelar; la exhaustividad es qué parte de los clientes que cancelan recibió una llamada.
- **Bajas el umbral de 0,5 a 0,3. ¿Qué pasa con la precisión, la exhaustividad y el AUC?**
  Respuesta: La exhaustividad sube, la precisión baja y el AUC no cambia, porque mide el orden de los clientes y no depende del umbral.
- **Dos modelos tienen el mismo AUC, pero uno dice en promedio 40 % de probabilidad cuando la tasa real es 13,7 %. ¿Qué le pasa y por qué importa?**
  Respuesta: Está mal calibrado: ordena igual de bien pero exagera las probabilidades. Importa cuando las probabilidades se usan para calcular ganancias o umbrales, como el 0,243.
- **Si la llamada con descuento costara US$ 70 en vez de 35, ¿el umbral sube o baja? Calcúlalo.**
  Respuesta: Sube. Un acierto gana 0,40 × 360 − 70 = 74 y un falso positivo cuesta 70, así que el umbral es 70 / (70 + 74) ≈ 0,486.
- **¿Por qué el RMSE de la regresión del consumo (98,8 GB) es mayor que su MAE (74,3 GB)?**
  Respuesta: Porque el RMSE eleva los errores al cuadrado antes de promediar y pesa más los errores grandes; la diferencia indica que hay clientes con errores mucho mayores que el típico.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el coeficiente de correlación de Matthews (MCC) y por qué algunos lo prefieren al F1 con clases desbalanceadas?
   Pista: busca «Matthews correlation coefficient Chicco Jurman».
2. ¿Qué es el estadístico de Kolmogórov-Smirnov (KS) que se usa en los modelos de crédito y cómo se relaciona con la curva ROC?
   Pista: busca «KS statistic credit scoring».
3. ¿Qué son las reglas de puntuación propias (*proper scoring rules*) y por qué la pérdida logarítmica y el puntaje de Brier lo son, pero la exactitud no?
4. ¿Qué son el modelado de *uplift* y los «persuadibles», y por qué cambian la cuenta de la campaña si la oferta no convence a todos por igual?
   Pista: busca «uplift modeling churn persuadables».
5. ¿Cómo funciona por dentro la regresión isotónica y qué algoritmo la calcula?
   Pista: busca «pool adjacent violators algorithm».

## Para saber más

### Para saber más

- [scikit-learn: Metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html) · todas las métricas de clasificación y regresión, con sus fórmulas, en inglés
- [scikit-learn: Probability calibration](https://scikit-learn.org/stable/modules/calibration.html) · diagramas de calibración, Platt e isotónica con CalibratedClassifierCV, en inglés
- [scikit-learn: Tuning the decision threshold](https://scikit-learn.org/stable/modules/classification_threshold.html) · TunedThresholdClassifierCV y el ejemplo de umbral sensible a costos, en inglés
- [Google: Classification](https://developers.google.com/machine-learning/crash-course/classification) · el módulo del curso intensivo de Google sobre umbrales, matriz de confusión, ROC y AUC, en inglés

---

# Sesgo y varianza, y curvas de aprendizaje

*Joaquín puede extraer los 150.000 clientes en vez de 20.000, y Ximena podría probar modelos más complejos. Fernando quiere saber cuál de las dos cosas vale la pena. Este capítulo enseña a responderlo antes de gastar: el dilema entre sesgo y varianza, las curvas de validación y de aprendizaje, cómo leerlas para decidir qué cambiar y el doble descenso de los modelos muy grandes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html.

## El dilema sesgo y varianza

La lista de octubre funciona, y Fernando Aguilar quiere mejorarla. Tiene dos ofertas sobre la mesa. Joaquín Varela puede extraer los 150.000 clientes en vez de la muestra de 20.000: dos semanas de trabajo. Y Ximena podría dedicar ese tiempo a probar modelos más complejos que la regresión logística. «¿Qué hacemos primero?», pregunta Fernando. Ximena no lo sabe todavía, pero sabe que hay una forma de averiguarlo sin gastar las dos semanas: preguntarle al modelo qué le falta.

> **Imagínalo así.** Cuatro tiradores practican con la misma escopeta, cada uno con un lote distinto de cartuchos. El primero agrupa los disparos y en el centro. El segundo los agrupa, pero corridos a la izquierda: la mira está desviada y por más que dispare seguirá corrida. El tercero los centra en promedio, pero desparramados: cada lote lo lleva a otro lado. El cuarto, corrido y desparramado. Desviado y desparramado son dos defectos distintos, y se corrigen de maneras distintas: uno ajustando la mira, el otro afirmando el pulso.

*Diagrama: **Sesgo y varianza en cuatro dianas.** Cada punto rojo es la predicción de un mismo tipo de modelo entrenado con una muestra distinta de datos; la cruz negra es el promedio de esas predicciones y el centro de la diana, el valor real. Arriba, sesgo bajo: el promedio cae en el centro. Abajo, sesgo alto: cae corrido. A la izquierda, varianza baja: los puntos quedan juntos. A la derecha, varianza alta: se desparraman. El sobreajuste vive arriba a la derecha y el subajuste, abajo a la izquierda.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-1))

La analogía tiene una traducción precisa. Imagina que pudieras repetir el proyecto muchas veces, cada vez con otra muestra de clientes del mismo mundo, y entrenar el mismo tipo de modelo en cada una. Para un cliente dado obtendrías muchas predicciones. Con ellas se definen dos cantidades:

- **Sesgo** (*bias*): cuánto se aleja el **promedio** de esas predicciones del valor real. Es un error sistemático: el modelo es demasiado rígido para la forma de los datos y se equivoca siempre hacia el mismo lado. Es el subajuste del capítulo 01.
- **Varianza** (*variance*): cuánto se **dispersan** las predicciones de una muestra a otra. Es un error de inestabilidad: el modelo es tan flexible que copia el ruido de cada muestra. Es el sobreajuste.

Y hay un tercer término que ningún modelo toca: el **ruido irreducible** (*irreducible error*), la parte del resultado que las variables no pueden explicar. En el problema de Retención es grande. Aun sabiendo con exactitud que un grupo de clientes cancela el 20 %, no hay forma de saber cuáles cinco de cada veinte se van: depende de cosas que no están en la tabla, como una mudanza o la oferta de un vecino. Por eso ningún modelo del curso pasa de 0,81 de AUC.

Cuando el error se mide al cuadrado, como en la regresión o en el puntaje de Brier del capítulo 05, los tres términos se suman exactamente:

$$
\text{error esperado} = \text{sesgo}^2 + \text{varianza} + \text{ruido}
$$

La demostración está en [Inferencia](https://aaramirez.github.io/mate-inferencia/temario.html); aquí importa la consecuencia. Hacer el modelo más flexible baja el sesgo y sube la varianza; hacerlo más rígido hace lo contrario. No se pueden bajar los dos a la vez cambiando solo la complejidad: hay que encontrar el punto donde la suma es mínima. Eso es el **dilema sesgo y varianza** (*bias-variance tradeoff*).

*Diagrama: **El dilema en una gráfica.** El eje horizontal es la complejidad del modelo: el grado de un polinomio, la profundidad de un árbol o el inverso de k en k vecinos. La curva roja es el sesgo al cuadrado, que baja; la azul, la varianza, que sube; la punteada, el ruido, que no cambia. La curva negra es la suma, el error en datos nuevos, con forma de U y su mínimo en el punto verde. La zona izquierda es el subajuste y la derecha, el sobreajuste. Las formas son ilustrativas.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-2))

En la vida real nunca se tienen cien muestras del mismo mundo: se tiene una. Pero en una simulación sí se pueden sacar cien, porque se conoce la verdad. El laboratorio siguiente usa la tasa real de cancelación según la antigüedad de los clientes de contrato mensual (alta en los primeros meses, con un pico en el primer aniversario y cada vez más baja después), saca cien muestras de clientes y ajusta en cada una un polinomio. Ahí se ven, por fin, el sesgo y la varianza como cosas que se miden.

> **Laboratorio interactivo: Entrena el mismo modelo en cien muestras distintas y mira la dispersión de sus predicciones**
>
> Cien muestras de clientes de contrato mensual, sacadas de la tasa real de cancelación según la antigüedad. En cada una se ajusta un polinomio del grado que elijas. Mira las cien curvas, su promedio y la verdad, y a la derecha cuánto suman el sesgo al cuadrado y la varianza para cada grado. Sube el grado, cambia la cantidad de clientes por muestra y fíjate en qué grado queda el mínimo.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-lab-2

Dos cosas se ven en el laboratorio que conviene retener. Con grado 0 o 1, las cien curvas se parecen mucho entre sí, pero ninguna ve el riesgo de los primeros meses ni el pico del aniversario: sesgo. Con grado 8 o 10 y pocos clientes, cada muestra da una curva distinta, sobre todo en las antigüedades altas, donde hay pocos clientes: varianza. Y el grado que mejor equilibra depende de cuántos datos hay: con más clientes por muestra, la varianza de los modelos flexibles baja y conviene más complejidad. Esa es la idea que convierte el dilema en una herramienta de decisión.

## Curvas de validación: el error contra la complejidad

En un proyecto real no hay cien muestras, pero hay validación cruzada. Una **curva de validación** (*validation curve*) dibuja el desempeño en entrenamiento y en validación para varios valores de un hiperparámetro que controla la complejidad. Es la forma práctica de ver la U de la figura anterior con datos de verdad.

> **Imagínalo así.** Ajustar la presión de las llantas de una bicicleta. Muy bajas, la bici se arrastra en cualquier camino. Muy altas, rebota en cada piedra. Hay que probar varias presiones en el camino que vas a recorrer y quedarte con la que mejor anda, sabiendo que la mejor para el asfalto no es la mejor para la tierra.

En scikit-learn, `validation_curve` hace la validación cruzada para cada valor del hiperparámetro y devuelve los resultados de entrenamiento y de validación. Ximena la corrió con un árbol de decisión, variando la profundidad máxima:

| Profundidad | AUC en entrenamiento | AUC en validación |
|---|---|---|
| 1 | 0,638 | 0,636 |
| 3 | 0,722 | 0,710 |
| 6 | 0,796 | **0,753** |
| 10 | 0,894 | 0,690 |
| 20 | 1,000 | 0,589 |

La tabla se lee de izquierda a derecha en la complejidad. Con profundidad 1, entrenamiento y validación son bajos y casi iguales: el árbol es demasiado simple, sesgo. Al crecer, los dos suben hasta profundidad 6, el mejor punto de validación. Desde ahí, entrenamiento sigue subiendo hasta acertar todo (1,000) mientras validación se desploma: el árbol memoriza, varianza. El **hueco** entre las dos curvas es la medida práctica de la varianza; la distancia de la curva de validación a lo que se necesita, la del sesgo.

Con k vecinos la complejidad va al revés: menos vecinos, más flexible. Con k = 1 el entrenamiento es 1,000 y la validación 0,577; con k = 51, 0,814 y 0,772; con k = 201, 0,795 y 0,782. Aquí la validación casi no deja de subir hasta k muy grande, señal de que con 15.000 clientes y variables tan ruidosas, k vecinos necesita promediar a muchos vecinos para no copiar ruido.

## Curvas de aprendizaje: el error contra la cantidad de datos

La pregunta de Fernando no es sobre complejidad, sino sobre datos: ¿sirve tener más clientes? Para eso está la **curva de aprendizaje** (*learning curve*): el desempeño en entrenamiento y en validación según cuántos ejemplos se usan para entrenar, con la complejidad fija.

> **Imagínalo así.** Un estudiante que prepara un examen con cada vez más ejercicios resueltos. Con tres ejercicios, los resuelve perfecto pero se pierde ante uno nuevo. Con cincuenta, lo que sabe se parece a lo que rinde en ejercicios nuevos. Si a los cincuenta ya rinde igual que a los cuarenta, darle cien no le servirá: lo que le falta no son ejercicios, es otro método de estudio.

La forma típica es siempre la misma. Con pocos datos, el modelo acierta mucho en entrenamiento (le es fácil ajustarse a pocos casos) y poco en validación. Al agregar datos, entrenamiento baja un poco y validación sube. Las dos curvas se acercan. Lo que importa es **dónde** se juntan y **si** siguen acercándose. `learning_curve` las calcula con validación cruzada para los tamaños que le pidas.

*Diagrama: **Dos curvas de aprendizaje reales, dos diagnósticos.** En el eje horizontal, los clientes usados para entrenar, en escala logarítmica, de 300 a 12.000; en el vertical, el AUC con validación cruzada de cinco pliegues. La línea discontinua azul es el entrenamiento y la sólida roja, la validación. A la izquierda, la regresión logística: desde unos 6.000 clientes las dos curvas se juntan en 0,80 y ya no se mueven. A la derecha, el *gradient boosting*: la validación sigue subiendo al final y queda un hueco de 0,03 con el entrenamiento.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-3))

Los números de Ximena:

| Clientes | Logística: entrenamiento | Logística: validación | Boosting: entrenamiento | Boosting: validación |
|---|---|---|---|---|
| 300 | 0,842 | 0,761 | 0,820 | 0,729 |
| 1.000 | 0,809 | 0,783 | 0,939 | 0,757 |
| 3.000 | 0,805 | 0,795 | 0,896 | 0,788 |
| 6.000 | 0,804 | 0,799 | 0,867 | 0,800 |
| 12.000 | 0,804 | 0,800 | 0,839 | 0,808 |

La logística cuenta una historia de **sesgo**. Con 300 clientes tiene un hueco de 0,08 (varianza), pero a los 6.000 ya casi no hay hueco: entrenamiento y validación valen 0,80. Duplicar los datos de 6.000 a 12.000 sube la validación en una milésima. Una recta (en el espacio de las variables escaladas) no puede ver el pico del aniversario, el escalón de la velocidad ni las interacciones del capítulo 01, y más clientes no le van a enseñar a verlas.

El *gradient boosting* cuenta otra. Con pocos datos es peor que la logística (0,729 contra 0,761 con 300 clientes): es más flexible y copia ruido. Pero con más datos la pasa, y a los 12.000 su validación todavía sube y su entrenamiento todavía baja hacia ella. A este modelo más datos sí le servirían, aunque poco: al ritmo de la última duplicación, unas centésimas.

> **Laboratorio interactivo: La curva que dice si faltan datos o falta modelo: agrega datos y complejidad y mira las dos curvas**
>
> Tres mil clientes de contrato mensual con dos variables, la antigüedad y la velocidad entregada, y un modelo de k vecinos que se entrena de verdad en tu navegador. A la izquierda, la curva de aprendizaje para el k que elijas; a la derecha, la curva de validación para la cantidad de clientes que elijas. El error es el puntaje de Brier, así que aquí más bajo es mejor. Pon k = 1 y mira el hueco; sube k y agrega clientes y mira cómo se cierra.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-lab-1

> **Un caso real.** **Más datos le ganaron a mejores algoritmos.** En 2001, Michele Banko y Eric Brill, investigadores de Microsoft, compararon varios algoritmos en una tarea de lenguaje: elegir la palabra correcta entre pares que se confunden, como *then* y *than*. Al darles cada vez más texto de entrenamiento, de un millón a mil millones de palabras, todos mejoraron sin parar, y el orden entre algoritmos cambió: algunos de los peores con pocos datos quedaron entre los mejores con muchos. Sus curvas de aprendizaje todavía subían al final. El trabajo inspiró el ensayo «La irrazonable efectividad de los datos» de Halevy, Norvig y Pereira (2009). La lección tiene letra chica: vale para problemas donde las curvas siguen subiendo, como el lenguaje. En problemas como el de Retención, donde la curva se aplana pronto por el ruido, más datos rinden poco.

## Diagnosticar: ¿más datos, más variables o un modelo distinto?

Con las dos curvas sobre la mesa, el diagnóstico se vuelve una lectura casi mecánica. No dice qué modelo usar, pero sí qué tipo de cambio puede ayudar y cuál es tiempo perdido.

*Diagrama: **Del síntoma al remedio.** Arriba, el punto de partida: mirar juntas las curvas de entrenamiento y de validación. A la izquierda, hueco grande entre las dos: varianza, con sus remedios. Al centro, las dos curvas malas y juntas, cerca de la línea base: sesgo, donde más datos no ayudan. A la derecha, una validación sospechosamente buena: posible fuga, que se investiga con las herramientas del capítulo 04. Abajo, en qué rama cae cada ejemplo del curso.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-5))

**Si hay varianza** (hueco grande, el modelo acierta mucho más en lo que vio): más datos ayudan, si la curva de aprendizaje todavía sube; también regularizar más (subir lambda en ridge o lasso, como en el capítulo 02), simplificar el modelo (menos profundidad, más vecinos), quitar variables que solo aportan ruido o promediar muchos modelos, que es lo que hacen los bosques del capítulo 07.

**Si hay sesgo** (las dos curvas juntas y por debajo de lo que se necesita): más datos **no** ayudan, y es el error más caro de no diagnosticar. Ayudan las mejores variables (el capítulo 10 crea variables a partir de fechas, proporciones y agregados), un modelo más flexible (árboles y *boosting* en el capítulo 07, kernels en el 08), menos regularización o agregar términos que el modelo no puede construir solo, como las interacciones del capítulo 02.

**Si la validación es demasiado buena**, antes de celebrar, se revisa la fuga. Un AUC de 0,96 en un problema que nadie resuelve por encima de 0,81 es la logística con `gestion_retencion` y `dias_sin_pago`, no un descubrimiento.

Hay un cuarto caso que las curvas también muestran: las dos se juntan en un valor alto y estable. Ahí lo que queda es casi todo ruido irreducible, y el mejor uso del tiempo ya no es el modelo, sino la decisión que se toma con él, como el umbral del capítulo 05.

> **En la práctica.** **La respuesta para Fernando.** Ximena llevó las dos curvas de aprendizaje a la reunión. «Si seguimos con la logística, los 150.000 clientes no nos dan nada: la curva está plana desde los 6.000. El *gradient boosting* sí aprovecharía más datos, pero poco. Lo que más promete es darle al modelo información que hoy no tiene.» Fernando aprobó otra cosa: que Joaquín, en vez de extraer más filas, sume columnas nuevas, como el historial de pagos «al corte» y las interacciones con la app por semana. Ximena se quedó con dos tareas: probar los ensambles de árboles y construir variables mejores, los temas de los capítulos 07 y 10.

> **Laboratorio interactivo: Curvas de aprendizaje y de validación con scikit-learn en la página**
>
> Los 20.000 clientes del curso, generados en tu navegador. Elige un ejemplo (la curva de aprendizaje de la logística, la del *gradient boosting*, la curva de validación de un árbol y la dispersión de las predicciones de un árbol entrenado con treinta muestras distintas), edítalo y ejecútalo. Antes de cargar Python ves el resultado guardado.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-lab-3

### Práctica (en la terminal): Las curvas que diagnostican, en tu computadora

Vas a calcular las curvas de aprendizaje de la logística y del *gradient boosting* y la curva de validación de un árbol según su profundidad, y a guardarlas en una imagen. Entra a `datos-churn` y activa el entorno, como en el capítulo 01.

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
```

1. Guarda este programa como `curvas.py`:

```
"""Curvas de aprendizaje y de validación para diagnosticar sesgo y varianza."""
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedKFold, learning_curve, train_test_split, validation_curve
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.tree import DecisionTreeClassifier

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)

def prep():
    return ColumnTransformer([("num", StandardScaler(), NUM),
                              ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), CAT)])

cv = StratifiedKFold(5, shuffle=True, random_state=42)
modelos = {"logística": make_pipeline(prep(), LogisticRegression(max_iter=1000)),
           "gradient boosting": make_pipeline(prep(), HistGradientBoostingClassifier(
               learning_rate=0.05, max_leaf_nodes=8, min_samples_leaf=100, max_iter=180, random_state=42))}
fig, ax = plt.subplots(1, 3, figsize=(14, 4), sharey=True)
for i, (nombre, m) in enumerate(modelos.items()):
    n, e, v = learning_curve(m, ent, ent.cancela, cv=cv, scoring="roc_auc", n_jobs=-1,
                             train_sizes=[300, 1000, 3000, 6000, 12000], shuffle=True, random_state=42)
    print(f"Curva de aprendizaje · {nombre}")
    print(pd.DataFrame({"clientes": n, "entrenamiento": e.mean(1).round(3),
                        "validación": v.mean(1).round(3)}).to_string(index=False), "\n")
    ax[i].plot(n, e.mean(1), "--o", label="entrenamiento")
    ax[i].plot(n, v.mean(1), "-o", label="validación")
    ax[i].set(title=f"Aprendizaje: {nombre}", xscale="log", xlabel="clientes")
    ax[i].legend()

prof = [1, 2, 3, 4, 6, 8, 10, 15, 20]
e, v = validation_curve(make_pipeline(prep(), DecisionTreeClassifier(random_state=42)), ent, ent.cancela,
                        param_name="decisiontreeclassifier__max_depth", param_range=prof,
                        cv=cv, scoring="roc_auc", n_jobs=-1)
print("Curva de validación · árbol de decisión")
print(pd.DataFrame({"profundidad": prof, "entrenamiento": e.mean(1).round(3),
                    "validación": v.mean(1).round(3)}).to_string(index=False))
ax[2].plot(prof, e.mean(1), "--o", label="entrenamiento")
ax[2].plot(prof, v.mean(1), "-o", label="validación")
ax[2].set(title="Validación: árbol", xlabel="profundidad máxima")
ax[2].legend()
ax[0].set_ylabel("AUC")
fig.tight_layout()
fig.savefig("curvas.png", dpi=110)
print("Gráficas en curvas.png")
```

2. Córrelo (tarda uno o dos minutos) y abre `curvas.png`:

```
# Windows
python curvas.py

# macOS y Linux
python3 curvas.py
```

3. Cambia `max_leaf_nodes=8` por `max_leaf_nodes=64` y `min_samples_leaf=100` por `min_samples_leaf=5` en el *gradient boosting*, vuelve a correrlo y mira qué le pasa al hueco entre las dos curvas.

**Qué observar:** en la logística, entrenamiento y validación terminan en 0,804 y 0,800: curvas juntas y planas, sesgo. En el *gradient boosting*, la validación sube hasta 0,808 y el entrenamiento baja hasta 0,839: todavía hay hueco y la validación sigue subiendo. En el árbol, la validación es máxima con profundidad 6 (0,753) y cae a 0,589 con profundidad 20, mientras el entrenamiento llega a 1,000. Con el *boosting* más flexible del paso 3, el entrenamiento llega a 1,000 hasta con 6.000 clientes y la validación final baja a 0,794: el hueco crece de 0,03 a 0,15, más varianza. Con otras versiones de scikit-learn las cifras pueden variar en el tercer decimal.

## El doble descenso en los modelos grandes

La U del dilema describe bien los modelos de este curso. Pero los modelos muy grandes, como las redes neuronales con millones de parámetros, hacen algo que durante décadas pareció imposible: tienen muchos más parámetros que ejemplos, aciertan todo en entrenamiento y aun así generalizan bien. En 2019, Mikhail Belkin y sus colegas mostraron que, si se sigue agrandando el modelo más allá del punto de sobreajuste, el error de prueba puede **volver a bajar**. Lo llamaron **doble descenso** (*double descent*).

> **Imagínalo así.** Dibujar una curva que pase por veinte puntos. Con un lápiz rígido no llegas a todos (sesgo). Con justo la flexibilidad para tocar los veinte, la curva hace piruetas violentas entre punto y punto (el peor caso). Con muchísima más flexibilidad, hay infinitas curvas que tocan los veinte puntos, y si eliges la más suave de todas, vuelve a verse razonable.

*Diagrama: **El doble descenso.** En el eje horizontal, el tamaño del modelo; en el vertical, el error. La línea discontinua azul es el entrenamiento, que llega a cero en el umbral de interpolación, cuando el modelo tiene justo los parámetros para pasar por todos los ejemplos. La línea roja es el error de prueba: baja, sube hasta un pico en ese umbral y vuelve a bajar en el régimen sobreparametrizado. A la izquierda del pico, la U clásica de este capítulo. La forma es ilustrativa.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/06-sesgo-y-varianza.html#06-diagrama-4))

El pico está en el **umbral de interpolación** (*interpolation threshold*): el tamaño en que el modelo apenas alcanza a pasar por todos los puntos de entrenamiento, y lo hace de la peor manera posible. Más allá, entre todas las soluciones que memorizan, el algoritmo de entrenamiento tiende a encontrar las más suaves, y eso funciona como una regularización que nadie programó. Nakkiran y otros mostraron el mismo fenómeno en redes profundas en 2019, también al aumentar las épocas de entrenamiento o al cambiar la cantidad de datos.

¿Contradice el capítulo? No: lo extiende. Para los modelos clásicos y tabulares como los de Retención, que viven a la izquierda del pico, la U y las curvas de este capítulo siguen siendo la herramienta. El doble descenso explica por qué las redes enormes no obedecen la intuición clásica, y se estudia a fondo en [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html). La lección que sí se lleva a cualquier modelo es la del capítulo: antes de decidir qué cambiar, mide las dos curvas.

## La idea clave

El error de un modelo en datos nuevos tiene tres partes: el sesgo, que es lo que se equivoca en promedio por ser demasiado rígido; la varianza, que es cuánto cambia de una muestra a otra por ser demasiado flexible; y el ruido, que ningún modelo baja. La curva de validación muestra el dilema contra la complejidad, con su punto de equilibrio. La curva de aprendizaje muestra si más datos ayudarían: si las dos curvas ya se juntaron, no. Leídas juntas, dicen qué hacer: con varianza, más datos o más regularización; con sesgo, mejores variables o un modelo más flexible; con una validación demasiado buena, buscar la fuga. Se leen las curvas antes de decidir qué cambiar.

## Pruébate

### Pruébate

- **Un modelo da 0,99 de AUC en entrenamiento y 0,70 en validación. ¿Sesgo o varianza, y qué probarías?**
  Respuesta: Varianza: el hueco es enorme. Probaría regularizar más, simplificar el modelo o, si la curva de aprendizaje todavía sube, conseguir más datos.
- **La curva de aprendizaje de la logística está plana desde 6.000 clientes, con entrenamiento y validación en 0,80. ¿Sirve extraer los 150.000?**
  Respuesta: No para ese modelo: las curvas ya se juntaron y no se mueven, es sesgo. Sirve más agregar variables o usar un modelo más flexible.
- **¿Por qué con k = 1 el AUC de entrenamiento de k vecinos es 1,000?**
  Respuesta: Porque cada cliente de entrenamiento es su propio vecino más cercano: el modelo devuelve su propia etiqueta y acierta siempre. No dice nada de cómo le irá con clientes nuevos.
- **En la curva de validación del árbol, ¿por qué la profundidad 6 es mejor que la 20 aunque la 20 acierta todo en entrenamiento?**
  Respuesta: Porque lo que importa es la validación: con profundidad 6 es 0,753 y con 20, 0,589. El árbol de profundidad 20 memoriza a los clientes de entrenamiento y no generaliza.
- **¿Qué es el ruido irreducible en el problema de Retención y qué consecuencia tiene?**
  Respuesta: Es la parte de la cancelación que las variables no explican (una mudanza, una oferta de la competencia que nadie registró). Pone un techo: ningún modelo pasa de cerca de 0,81 de AUC, por más datos o complejidad que tenga.
- **¿Qué pasa en el umbral de interpolación del doble descenso?**
  Respuesta: El modelo tiene justo los parámetros para pasar por todos los ejemplos de entrenamiento y lo hace con una solución muy inestable: el error de prueba alcanza un pico. Con modelos mucho más grandes, vuelve a bajar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la dimensión de Vapnik-Chervonenkis (VC) y qué dice sobre cuántos datos necesita un modelo para generalizar?
   Pista: busca «VC dimension generalization bound».
2. ¿Cómo se descompone en sesgo y varianza el error de clasificación cuando se cuenta con aciertos y errores (pérdida 0-1) en vez de errores al cuadrado?
   Pista: busca «Domingos unified bias-variance decomposition».
3. ¿Qué es el *grokking*, el fenómeno en que una red generaliza de golpe mucho después de haber memorizado el entrenamiento?
   Pista: busca el artículo de Power y otros (2022).
4. ¿Qué son las leyes de escala de los modelos de lenguaje y qué relación tienen con las curvas de aprendizaje?
   Pista: busca «Kaplan scaling laws 2020» y «Chinchilla».
5. ¿Qué es la regularización implícita del descenso de gradiente y por qué ayuda a explicar el segundo descenso?
   Pista: busca «implicit regularization gradient descent minimum norm».

## Para saber más

### Para saber más

- [scikit-learn: Validation curves](https://scikit-learn.org/stable/modules/learning_curve.html) · validation_curve y learning_curve, con ejemplos de sesgo y varianza, en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · el capítulo 2 explica el dilema sesgo y varianza con gráficas, en inglés
- [Reconciling modern machine learning practice and the bias-variance trade-off](https://arxiv.org/abs/1812.11118) · el artículo de Belkin y otros sobre el doble descenso, en inglés
- [Deep Double Descent](https://arxiv.org/abs/1912.02292) · Nakkiran y otros, el doble descenso en redes profundas, en inglés

---

# Árboles y ensambles: bosques y boosting

*Un árbol de decisión responde con preguntas de sí o no, y por eso cualquiera lo entiende; solo, sobreajusta con facilidad. Este capítulo arma con él dos ensambles: el bosque aleatorio, que hace votar a cientos de árboles distintos, y el boosting, que suma árboles chicos que corrigen los errores de los anteriores. Con los clientes que cancelan, el boosting es el mejor modelo del curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html.

## Árboles de decisión: preguntas que parten los datos

Marisol Cárdenas no sabe qué es una regresión logística, pero sabe a quién hay que llamar. Cuando Ximena Robles le mostró los coeficientes del capítulo 03, Marisol los miró un rato y preguntó: «¿No se puede escribir como lo pienso yo? Si es nuevo y la señal le llega mal, lo llamo. Si es antiguo y no reclama, no». Ximena tenía la respuesta a mano: eso es un árbol de decisión.

> **Imagínalo así.** En el juego de las veinte preguntas, alguien piensa en un animal y tú adivinas preguntando cosas de sí o no. Un buen jugador no pregunta «¿es un ornitorrinco?» al comienzo: pregunta «¿vive en el agua?», porque la respuesta parte las posibilidades por la mitad. Un árbol de decisión juega así con los clientes: busca la pregunta que mejor separa a los que cancelan de los que se quedan, y después repite el juego dentro de cada mitad.

Un **árbol de decisión** (*decision tree*) es un modelo que predice con una cadena de preguntas sobre las variables. Cada pregunta es un **nodo** (*node*) y compara una sola variable con un valor: «¿la antigüedad es de 13,5 meses o menos?». Según la respuesta, el cliente baja por la rama del sí o la del no hasta llegar a una **hoja** (*leaf*), donde ya no hay más preguntas. La primera pregunta se llama la **raíz** (*root*), y el número de preguntas que hay entre la raíz y la hoja más lejana, la **profundidad** (*depth*).

En clasificación, cada hoja guarda la proporción de clientes de entrenamiento que cancelaron entre los que cayeron en ella. Esa proporción es la probabilidad que entrega el árbol: un cliente nuevo que termina en una hoja donde canceló el 47,7 % recibe un riesgo de 0,477. En regresión, la hoja guarda el promedio de la variable que se predice.

Ximena entrenó un árbol de profundidad 2 con los 15.000 clientes de entrenamiento. Nadie le dijo qué preguntar: el algoritmo encontró solo los dos efectos más fuertes que tienen las variables numéricas de este problema.

*Diagrama: **Un árbol de profundidad 2 y el plano que dibuja.** A la izquierda, el árbol: la raíz pregunta por la antigüedad y cada rama pregunta después por la velocidad entregada. En cada caja, cuántos clientes llegan, qué porcentaje cancela y su Gini. Las hojas más rojas cancelan más: la hoja A, clientes nuevos con mala velocidad, cancela el 47,7 %. A la derecha, las mismas cuatro hojas como rectángulos del plano de antigüedad y velocidad. Léelo en paralelo: cada pregunta es una línea recta, paralela a un eje.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-diagrama-1))

El dibujo de la derecha muestra la forma de pensar de un árbol. Cada pregunta corta el espacio con una línea paralela a un eje, así que la frontera que dibuja siempre es una escalera de rectángulos. Eso tiene dos consecuencias. La buena: no hace falta escalar las variables, porque «¿consumo ≤ 300 GB?» funciona igual en GB que en MB; tampoco importa que la relación sea curva o tenga escalones, como el salto de la cancelación cuando la velocidad cae por debajo de 80 %. La mala: para seguir una frontera diagonal, el árbol necesita muchísimos escalones, y cada escalón se apoya en menos clientes.

> **Laboratorio interactivo: Un árbol que crece: mueve la profundidad y mira las particiones del plano**
>
> Cuatrocientos clientes de contrato mensual con dos variables: antigüedad y velocidad entregada. Sube la profundidad de 1 a 10 y mira cómo el plano se llena de rectángulos y cómo se separan las dos curvas de AUC. Después deja la profundidad en 10 y sube el mínimo de clientes por hoja. Pulsa «Ver los datos de prueba» para ver con qué clientes se mide.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-lab-1

## Impureza, ganancia y poda

¿Cómo elige el árbol la pregunta? Prueba todas: cada variable y cada valor de corte posible. Para cada candidata mira cuán mezcladas quedan las dos cajas que resultan y se queda con la que las deja más ordenadas. A esa mezcla se le llama **impureza** (*impurity*).

> **Imagínalo así.** Imagina dos cajones de calcetines revueltos, negros y blancos. Un cajón con todos negros está «puro»: sacas uno y sabes qué color te va a salir. Uno mitad y mitad es el peor: no puedes adivinar. Una buena pregunta para ordenar es la que, al separar los calcetines en dos cajones, deja a cada uno lo más cerca posible de un solo color.

La medida que usa scikit-learn por omisión es el **índice de Gini** (*Gini impurity*). Si en una caja una proporción $p$ de los clientes cancela, el Gini vale $2p(1-p)$: es 0 cuando todos hacen lo mismo y llega a su máximo, 0,5, cuando hay mitad y mitad. Con más de dos clases se escribe $1 - \sum_k p_k^2$. Se lee como la probabilidad de equivocarse si a un cliente de la caja se le asigna una clase al azar, en la proporción de la caja.

En la raíz, con 13,7 % de cancelación, el Gini es $2 \times 0{,}137 \times 0{,}863 = 0{,}237$. La pregunta por la antigüedad deja una caja de 5.607 clientes con Gini 0,348 y otra de 9.393 con Gini 0,156. La **ganancia** (*gain*) de la pregunta es cuánto baja la impureza, pesando cada caja por su tamaño:

$$
0{,}237 - \left(\tfrac{5.607}{15.000} \times 0{,}348 + \tfrac{9.393}{15.000} \times 0{,}156\right) = 0{,}237 - 0{,}228 = 0{,}009
$$

Parece poco, pero ninguna otra pregunta sobre ninguna variable baja más. La alternativa más conocida es la **entropía** (*entropy*), $-\sum_k p_k \log_2 p_k$, que viene de la teoría de la información y mide cuántas preguntas de sí o no harían falta para adivinar la clase. Con la entropía, la ganancia se llama **ganancia de información** (*information gain*). En la práctica, Gini y entropía eligen casi siempre las mismas preguntas: con profundidad 6, el árbol con entropía da AUC 0,760 en prueba, igual que con Gini.

El algoritmo que construye así los árboles, pregunta a pregunta y sin volver atrás, se llama **CART** (*Classification and Regression Trees*, árboles de clasificación y regresión), y lo publicaron Breiman, Friedman, Olshen y Stone en 1984. Es **voraz** (*greedy*): en cada paso elige la mejor pregunta para ese paso, sin mirar si otra peor ahora abriría mejores preguntas después.

Si nadie lo detiene, el árbol sigue preguntando hasta que cada hoja es pura, aunque tenga un solo cliente. Con los 15.000 clientes, el árbol sin límite tiene 2.091 hojas y acierta a todos en entrenamiento (AUC 1,000); en prueba cae a 0,585, peor que con dos preguntas. Es el sobreajuste del capítulo 06 llevado al extremo: un árbol profundo tiene sesgo bajo y varianza altísima. Para evitarlo se lo **poda** (*pruning*), de dos maneras:

- **Poda previa** (*pre-pruning*): ponerle límites mientras crece. Los hiperparámetros más usados en scikit-learn son `max_depth` (profundidad máxima), `min_samples_leaf` (mínimo de clientes por hoja) y `max_leaf_nodes` (máximo de hojas). Con `min_samples_leaf=100`, el árbol llega a 0,767 en prueba.
- **Poda posterior** (*post-pruning*): dejarlo crecer entero y después cortar las ramas que aportan menos de lo que cuestan. scikit-learn lo hace con la **poda por costo y complejidad** (*cost-complexity pruning*), el parámetro `ccp_alpha`: cada hoja extra tiene que bajar la impureza al menos en `ccp_alpha` para quedarse. Con `ccp_alpha=0,0005`, el árbol queda con 18 hojas y AUC 0,759.

| Árbol (15.000 clientes) | Hojas | AUC entrenamiento | AUC prueba |
|---|---|---|---|
| profundidad 2 | 4 | 0,678 | 0,668 |
| profundidad 3 | 8 | 0,722 | 0,717 |
| profundidad 6 | 63 | 0,793 | 0,760 |
| profundidad 10 | 455 | 0,886 | 0,707 |
| sin límite | 2.091 | 1,000 | 0,585 |
| logística (para comparar) | — | 0,803 | 0,798 |

Ningún árbol solo le gana a la logística. La mejor profundidad lo deja en 0,76, y cualquier árbol cambia bastante si se cambian unos pocos clientes del entrenamiento: es un modelo inestable. Esas dos debilidades son las que arreglan los ensambles.

## *Bagging* y bosques aleatorios

Un **ensamble** (*ensemble*) es un modelo hecho de muchos modelos, cuyas predicciones se combinan. La idea más antigua es el ***bagging***, abreviatura de *bootstrap aggregating* (agregación por remuestreo), que propuso Leo Breiman en 1996.

> **Imagínalo así.** En una feria de pueblo hay un concurso: adivinar cuánto pesa un buey. Cada persona se equivoca, unas por arriba y otras por abajo, pero el promedio de todas las apuestas cae sorprendentemente cerca del peso real. Funciona porque los errores son distintos y se cancelan. Si todos hubieran copiado la apuesta del carnicero, el promedio sería tan bueno o tan malo como el carnicero.

El *bagging* fabrica esa diversidad a partir de un solo conjunto de datos:

1. Saca una **muestra con reemplazo** (*bootstrap sample*) del entrenamiento, del mismo tamaño: 15.000 sorteos de entre los 15.000 clientes, donde un cliente puede salir dos o tres veces y otros ninguna. En promedio, cada muestra deja fuera a un 36,8 % de los clientes.
2. Entrena un árbol profundo con esa muestra.
3. Repite cientos de veces.
4. Para predecir, promedia las probabilidades de todos los árboles (o cuenta sus votos).

Cada árbol sobreajusta a su manera, porque vio otra muestra. Al promediar, el ruido de cada uno se diluye y queda lo que tienen en común. El *bagging* baja la varianza sin subir el sesgo. Con 300 árboles sin límite de profundidad, el AUC de prueba sube de 0,585 a 0,786.

Queda un problema: si hay una variable muy fuerte, casi todos los árboles la usan en la raíz y se parecen demasiado entre sí, como los que copian al carnicero. El **bosque aleatorio** (*random forest*), que Breiman publicó en 2001, agrega un segundo sorteo: en cada pregunta, el árbol solo puede elegir entre un subconjunto al azar de las variables. En scikit-learn ese tamaño es `max_features`, que en clasificación vale por omisión la raíz cuadrada del número de variables. Con 24 columnas, cada pregunta elige entre 4. Los árboles salen peores uno por uno y mucho más distintos entre sí, y el promedio mejora.

*Diagrama: **Bagging y boosting, en paralelo y en serie.** A la izquierda, el bagging y el bosque: muestras con reemplazo de los datos, un árbol profundo por muestra, todos a la vez, y un voto o promedio al final. A la derecha, el boosting: un árbol chico, los residuos que deja, otro árbol que aprende de esos residuos, y así cientos de veces; la predicción es la suma ponderada por la tasa de aprendizaje. Abajo de cada lado, qué error baja cada uno: el bagging baja la varianza; el boosting, el sesgo.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-diagrama-2))

El bosque tiene un regalo extra. Como cada árbol dejó fuera a un tercio de los clientes, se puede medir cada árbol con los clientes que no vio y promediar: es la **evaluación fuera de la bolsa** (*out-of-bag*, OOB), una validación que sale gratis, sin apartar datos. En scikit-learn se pide con `oob_score=True`.

Con los clientes de Retención, el bosque de 300 árboles con `min_samples_leaf=20` llega a AUC 0,805 en prueba, por primera vez por encima de la logística. Más árboles nunca lo empeoran: con 1 árbol da 0,725, con 10 ya 0,798, con 100 y con 300, 0,805. A partir de cierto número solo cuesta más tiempo. El número de árboles no es un hiperparámetro que sobreajuste; la profundidad y el tamaño de las hojas sí lo son.

> **Laboratorio interactivo: Un bosque que vota: mira la predicción de cada árbol y el voto final**
>
> Veinticinco árboles, cada uno entrenado con una muestra con reemplazo de los mismos 400 clientes y con una variable sorteada en cada pregunta. Elige un cliente en el plano y mira los votos. Compara los seis árboles de la derecha con el mapa del bosque y el AUC de un árbol solo con el del bosque. Prueba un bosque de 1 árbol y uno de 60.
>
> Los mismos 400 clientes de contrato mensual del laboratorio anterior: a lo ancho, la antigüedad (0 a 96 meses); a lo alto, la velocidad entregada (55 % a 100 %). Toca o haz clic en el plano grande para elegir un cliente y ver cómo vota cada árbol (con el teclado, las flechas lo mueven).
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-lab-2

Los bosques también ordenan las variables: cuánto bajó la impureza cada variable, sumado en todas las preguntas de todos los árboles. En el bosque de Ximena, las más usadas son la antigüedad (0,161), la velocidad entregada (0,146) y el fin de la promoción (0,091). Esa **importancia por impureza** (*impurity-based importance*), el atributo `feature_importances_`, es rápida pero engañosa: se calcula en entrenamiento y favorece a las variables con muchos valores distintos. El capítulo 11 la reemplaza por la importancia por permutación.

## *Boosting*: AdaBoost y *gradient boosting*

El *bagging* combina expertos independientes que trabajan a la vez. El ***boosting*** (*impulso*) hace lo contrario: entrena los modelos uno tras otro, y cada uno se concentra en lo que los anteriores hicieron mal.

> **Imagínalo así.** Un estudiante prepara un examen con una pila de ejercicios. Resuelve todos, revisa y separa los que le salieron mal. Al día siguiente practica sobre todo esos. Al otro, sobre los que todavía falla. Ninguna sesión lo convierte en experto, pero cada una corrige algo, y la suma de todas sí.

La primera versión exitosa fue **AdaBoost** (*Adaptive Boosting*, impulso adaptativo), de Freund y Schapire, en 1995. Usa árboles de una sola pregunta, los **tocones** (*stumps*), que solos son apenas mejores que adivinar. Después de cada tocón, sube el peso de los clientes que clasificó mal, y el siguiente tocón se entrena con esos pesos. Al final, todos votan, y cada voto pesa según qué tan bueno fue su tocón. Con 300 tocones, AdaBoost llega a 0,801 en prueba: trescientas preguntas sueltas que juntas valen más que un árbol de profundidad 10.

El ***gradient boosting*** (impulso por gradiente), que Jerome Friedman formuló en 1999, generaliza la idea y es el que domina hoy:

1. Empieza con una predicción constante para todos: la tasa promedio de cancelación.
2. Calcula los **residuos** (*residuals*): lo que le falta a la predicción actual para llegar a la etiqueta. En clasificación, para cada cliente, la etiqueta (0 o 1) menos la probabilidad que el modelo le da.
3. Entrena un árbol chico, de pocas hojas, para predecir esos residuos.
4. Suma ese árbol al modelo, multiplicado por la **tasa de aprendizaje** (*learning rate*), un número entre 0 y 1 que hace que cada árbol corrija solo una parte.
5. Repite desde el paso 2.

El nombre viene de que los residuos son, en términos matemáticos, la dirección en que hay que mover la predicción de cada cliente para bajar la pérdida: el **gradiente** (*gradient*) del capítulo 02, aplicado a las predicciones en vez de a los coeficientes. Cada árbol es un paso de descenso de gradiente.

> **Laboratorio interactivo: *Boosting* paso a paso: cada árbol nuevo corrige los residuos del anterior**
>
> Los clientes de contrato mensual, agrupados por mes de antigüedad: los puntos rojos son la proporción que cancela en cada mes. Suma árboles de uno en uno y mira cómo la curva morada se acerca a los puntos y qué corrige cada árbol en el panel de abajo. Busca el momento en que aparece el pico de los meses 11 a 13. Después prueba tasa 1 y profundidad 4, y lleva los árboles a 150.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-lab-3

En el laboratorio se ve lo que el boosting hace bien: con árboles de una sola pregunta y unas decenas de pasos, la curva descubre que el riesgo es alto los primeros meses, que vuelve a subir en el primer aniversario y que baja con los años. Nadie programó la forma. También se ve su riesgo: con tasa alta y árboles profundos, la pérdida de prueba empieza a subir después de pocos árboles. A diferencia del bosque, en el boosting **sí** pueden sobrar árboles. Por eso se usa la **parada temprana** (*early stopping*): apartar una parte del entrenamiento y detenerse cuando varios árboles seguidos no mejoran la pérdida en esa parte.

Los tres hiperparámetros que más importan se compensan entre sí: la tasa de aprendizaje, el número de árboles y el tamaño de cada árbol. Una tasa baja necesita más árboles y suele generalizar mejor. Con scikit-learn, `GradientBoostingClassifier` con sus valores por omisión ya da 0,812 en prueba, el mejor resultado del curso, igualado por la versión rápida que se ve en la próxima sección.

## XGBoost, LightGBM y CatBoost

El *gradient boosting* de libro tiene un costo: para cada pregunta de cada árbol, prueba todos los valores de corte de todas las variables. Con millones de filas y cientos de árboles, eso es lento. Entre 2014 y 2017 aparecieron tres bibliotecas de código abierto que lo hicieron mucho más rápido y lo llevaron a todas partes.

> **Imagínalo así.** Para repartir cajas en una bodega no hace falta medir cada caja al milímetro: basta con clasificarlas en estantes de «chicas», «medianas» y «grandes». Se pierde un poco de precisión y se gana muchísimo tiempo. Los histogramas del boosting moderno hacen eso con los valores de cada variable.

La idea compartida es el **histograma** (*histogram*): antes de entrenar, cada variable numérica se agrupa en un número fijo de intervalos (por omisión, 255), y los cortes candidatos son solo los bordes de esos intervalos. En vez de 15.000 cortes posibles para el consumo hay 255, y contar los residuos por intervalo es rapidísimo. Lo que cambia entre las bibliotecas es cómo crece cada árbol y qué agregan:

*Diagrama: **Tres formas de hacer crecer un árbol de boosting.** XGBoost crece por niveles: completa cada nivel antes de bajar al siguiente. LightGBM crece por hojas: siempre parte la hoja que más baja el error, y el árbol queda desbalanceado. CatBoost usa árboles simétricos: la misma pregunta para todo un nivel. Los números en los nodos dicen en qué orden se agregó cada pregunta. Debajo de cada uno, lo que esa biblioteca aporta además del histograma.* ([ver el diagrama](https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-diagrama-3))

- **XGBoost** (*eXtreme Gradient Boosting*), de Tianqi Chen y Carlos Guestrin, publicado en 2016: agrega a la pérdida un castigo por la complejidad de cada árbol (regularización, como en el capítulo 02), aprende hacia qué rama mandar los valores faltantes y entrena en paralelo y en tarjetas gráficas.
- **LightGBM** (*Light Gradient Boosting Machine*), de Microsoft, de 2017: crece por hojas, lo que llega más rápido a un buen error con menos hojas, pero sobreajusta si no se limita `num_leaves`. Acepta categorías sin convertirlas en *one-hot*.
- **CatBoost** (*Categorical Boosting*), de Yandex, de 2017: árboles simétricos, muy rápidos al predecir, y una forma de convertir las categorías en números con la etiqueta sin filtrar información del propio cliente.

scikit-learn tiene su propia versión con histogramas, `HistGradientBoostingClassifier`, inspirada en LightGBM: crece por hojas, acepta faltantes y categorías, y trae parada temprana por omisión cuando hay más de 10.000 filas. Para la mayoría de los proyectos es suficiente, y no agrega dependencias.

### Práctica (en la terminal): Árboles, bosque y boosting sobre los clientes de Retención

Vas a comparar tres árboles, un bosque y dos versiones de boosting, con su AUC en entrenamiento y en prueba y el tiempo que tarda cada uno. Entra a `datos-churn`, activa el entorno e instala LightGBM, que es opcional y pesa unos pocos MB (XGBoost también funciona, pero su instalación pesa más de 100 MB).

```
# Windows
cd $HOME\datos-churn
.venv\Scripts\activate
pip install lightgbm

# macOS y Linux
cd ~/datos-churn
source .venv/bin/activate
pip install lightgbm
```

1. Guarda este programa como `arboles.py` dentro de `datos-churn`:

```
"""Árboles y ensambles sobre los clientes que cancelan (capítulo 07)."""
import time

import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import HistGradientBoostingClassifier, RandomForestClassifier
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import OneHotEncoder
from sklearn.tree import DecisionTreeClassifier

NUM = ["antiguedad_meses", "precio_plan", "servicios_extra", "consumo_gb", "velocidad_pct",
       "caidas_90d", "reclamos_90d", "llamadas_soporte_90d", "facturas_tarde_12m",
       "uso_app_30d", "fin_promo_60d"]
CAT = ["tipo_cliente", "region", "contrato", "metodo_pago"]
df = pd.read_csv("datos/clientes.csv")
ent, pru = train_test_split(df, test_size=0.25, random_state=42, stratify=df.cancela)

def prep():
    # Los árboles no necesitan escalar: las numéricas pasan tal cual
    return ColumnTransformer([("num", "passthrough", NUM),
                              ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), CAT)],
                             verbose_feature_names_out=False)

modelos = {
    "árbol, profundidad 3": DecisionTreeClassifier(max_depth=3, random_state=42),
    "árbol, profundidad 6": DecisionTreeClassifier(max_depth=6, random_state=42),
    "árbol sin límite": DecisionTreeClassifier(random_state=42),
    "bosque, 300 árboles": RandomForestClassifier(300, min_samples_leaf=20, random_state=42, n_jobs=-1),
    "boosting (HistGradientBoosting)": HistGradientBoostingClassifier(
        learning_rate=0.05, max_leaf_nodes=8, min_samples_leaf=100, max_iter=180, random_state=42),
}
try:
    from lightgbm import LGBMClassifier
    modelos["LightGBM"] = LGBMClassifier(learning_rate=0.05, n_estimators=300, num_leaves=8,
                                         min_child_samples=100, random_state=42, verbose=-1)
except ImportError:
    print("(LightGBM no está instalado: se omite)")

filas = []
for nombre, modelo in modelos.items():
    t = time.time()
    m = make_pipeline(prep(), modelo).fit(ent, ent.cancela)
    filas.append({"modelo": nombre,
                  "AUC entrenamiento": roc_auc_score(ent.cancela, m.predict_proba(ent)[:, 1]),
                  "AUC prueba": roc_auc_score(pru.cancela, m.predict_proba(pru)[:, 1]),
                  "segundos": time.time() - t})
print(pd.DataFrame(filas).round(3).to_string(index=False))

bosque = make_pipeline(prep(), modelos["bosque, 300 árboles"]).fit(ent, ent.cancela)
imp = pd.Series(bosque[-1].feature_importances_, index=bosque[0].get_feature_names_out())
print("\nLas cinco variables que más usa el bosque:")
print(imp.sort_values(ascending=False).head(5).round(3).to_string())
```

2. Córrelo (tarda unos segundos):

```
# Windows
python arboles.py

# macOS y Linux
python3 arboles.py
```

3. Cambia `learning_rate=0.05` del boosting por `0.5` y `max_iter=180` por `500`, y vuelve a correrlo.

**Qué observar:** los árboles dan 0,717, 0,760 y 0,585 en prueba; el sin límite tiene 1,000 en entrenamiento. El bosque llega a 0,805 y el boosting a 0,812, con LightGBM muy cerca (0,810): las dos implementaciones del mismo método dan casi lo mismo. Las variables más usadas por el bosque son la antigüedad y la velocidad, las mismas de las dos primeras preguntas del árbol. Con tasa 0,5 y 500 árboles, el boosting llega casi a 1 en entrenamiento y baja a alrededor de 0,74 en prueba: sin freno, también memoriza. Los tiempos dependen de tu computadora, y con otras versiones las cifras pueden variar en el tercer decimal.

> **Laboratorio interactivo: Árboles, bosques y boosting con scikit-learn, en la página**
>
> El código de este capítulo corriendo en tu navegador sobre los 20.000 clientes. Elige un ejemplo: las preguntas de un árbol, la profundidad contra el sobreajuste, el bosque con su evaluación fuera de la bolsa, el boosting con parada temprana o la comparación de todos contra la línea base. Antes de cargar Python ves el resultado guardado; después puedes cambiar los hiperparámetros y volver a entrenar.
>
> Se usa en la página: https://aaramirez.github.io/aprendizaje-estadistico/07-arboles-y-ensambles.html#07-lab-4

## Por qué los ensambles de árboles ganan en datos tabulares

Ximena llevó a Fernando Aguilar una tabla con todos los modelos del curso hasta aquí. El boosting quedó primero con 0,812, seguido por el bosque (0,805) y la logística (0,798). La diferencia no es enorme, porque la logística ya es una línea base fuerte. Pero el boosting gana sin que nadie le haya dicho nada del aniversario, del escalón de la velocidad, ni de que el fin de la promoción pesa mucho más en los contratos mensuales: encuentra solo los escalones y las **interacciones** (*interactions*), los efectos de una variable que dependen del valor de otra. Para que la logística las viera, alguien tendría que crear esas variables a mano.

> **En la práctica.** **Lo que la tabla no decía.** Fernando preguntó si valía la pena cambiar de modelo por catorce milésimas de AUC. Ximena hizo la cuenta que importa: entre los 500 clientes con más riesgo de cada modelo en la prueba, la lista del boosting tenía 246 que de verdad cancelaron, y la de la logística, 237. Nueve clientes más por cada 500 llamadas, con el mismo equipo. Marisol, mirando la lista, notó otra cosa: el 15,6 % estaba entre los meses 11 y 13 de antigüedad, más del doble que en el total de clientes (7 %). «Eso lo sabemos desde siempre», dijo, «el aniversario es cuando comparan precios». El modelo lo había aprendido de los datos. Fernando aprobó el boosting con una condición: que Ximena pudiera explicar por qué cada cliente estaba en la lista. Eso queda para el capítulo 11.

No es un caso aislado. En datos como estos, una tabla con columnas de distinto tipo y significado, los ensambles de árboles son el método que gana más seguido. Las razones son las que se vieron en el capítulo:

- **Las columnas de una tabla no se parecen entre sí.** La antigüedad, el método de pago y los reclamos no comparten unidad ni escala. Los árboles preguntan por una variable a la vez y no necesitan que sean comparables; los modelos que suman o miden distancias, sí.
- **Los efectos tienen escalones.** Umbrales de velocidad, aniversarios, fines de promoción. Un árbol los toma con una sola pregunta; una recta o una red neuronal necesitan muchos datos para aproximar un salto brusco.
- **Hay variables que no sirven.** Un árbol simplemente no pregunta por ellas.
- **Funcionan bien sin mucho ajuste**, toleran faltantes y atípicos, y entrenan en segundos.

> **Un caso real.** En el artículo que presentó XGBoost, en 2016, sus autores contaron que de las 29 soluciones ganadoras de competencias de Kaggle publicadas en el blog de esa plataforma durante 2015, 17 usaban XGBoost. En 2022, un estudio de Léo Grinsztajn, Edouard Oyallon y Gaël Varoquaux comparó modelos basados en árboles con redes neuronales profundas en 45 conjuntos de datos tabulares de tamaño mediano, con el mismo presupuesto de ajuste para todos: los árboles ganaron en la mayoría, y explicaron por qué con argumentos parecidos a los de esta sección. Las redes neuronales dominan en imágenes, audio y texto, donde los datos sí tienen una estructura que se repite.

Las redes neuronales tienen su curso, [Aprendizaje profundo](https://aaramirez.github.io/aprendizaje-profundo/temario.html). El capítulo 12 combina el boosting con otros modelos en un *stacking*, y el curso [IA en producción (MLOps)](https://aaramirez.github.io/mlops/temario.html) muestra cómo se pone un modelo así a trabajar todos los meses.

## La idea clave

Un árbol de decisión predice con preguntas de sí o no, elegidas una a una para dejar las cajas lo más puras posible. Se entiende con facilidad, no necesita escalar las variables y toma escalones e interacciones, pero solo sobreajusta y es inestable: hay que podarlo. Los ensambles convierten esa debilidad en fuerza. El bosque aleatorio entrena cientos de árboles profundos y distintos, con muestras y variables sorteadas, y promedia: baja la varianza. El boosting suma árboles chicos, cada uno entrenado con los residuos de los anteriores y frenado por la tasa de aprendizaje: baja el sesgo, y necesita parada temprana. XGBoost, LightGBM, CatBoost y el `HistGradientBoosting` de scikit-learn hacen eso mismo con histogramas, rápido. Con datos tabulares, combinar muchos modelos débiles en uno fuerte suele ser lo mejor que hay.

## Pruébate

### Pruébate

- **¿Por qué un árbol de decisión no necesita que las variables estén escaladas?**
  Respuesta: Porque cada pregunta compara una sola variable con un valor de corte. Cambiar la unidad (GB por MB) mueve el valor de corte, pero no el orden de los clientes ni la pregunta elegida.
- **Una caja tiene 100 clientes y 20 cancelan. ¿Cuánto vale su Gini?**
  Respuesta: $2 \times 0{,}2 \times 0{,}8 = 0{,}32$.
- **¿Por qué el bosque aleatorio sortea las variables en cada pregunta, si eso hace peor a cada árbol?**
  Respuesta: Para que los árboles sean distintos entre sí. Si todos usaran las mismas variables fuertes, se equivocarían igual y el promedio no ganaría nada; con árboles distintos, los errores se cancelan al promediar.
- **¿En qué se diferencian el bagging y el boosting en cómo se entrenan los árboles y en qué error bajan?**
  Respuesta: El bagging entrena árboles profundos e independientes, a la vez, y baja la varianza. El boosting entrena árboles chicos uno tras otro, cada uno sobre los residuos de los anteriores, y baja el sesgo.
- **En un bosque, ¿agregar árboles puede causar sobreajuste? ¿Y en el boosting?**
  Respuesta: En el bosque no: más árboles estabilizan el promedio y solo cuestan tiempo. En el boosting sí: cada árbol corrige más, y llega un punto en que corrige ruido; por eso se usa la parada temprana.
- **¿Qué tienen en común XGBoost, LightGBM y `HistGradientBoostingClassifier`?**
  Respuesta: Son implementaciones de gradient boosting que agrupan los valores de cada variable en histogramas para probar pocos cortes, lo que las hace mucho más rápidas con muchos datos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los árboles extremadamente aleatorios (*Extra Trees*) y en qué se diferencian de un bosque aleatorio al elegir los cortes?
   Pista: busca `ExtraTreesClassifier` en la documentación de scikit-learn y el artículo de Geurts, Ernst y Wehenkel (2006).
2. ¿Por qué un bosque o un boosting no pueden predecir valores fuera del rango que vieron en el entrenamiento, y cuándo es un problema?
   Pista: busca «tree-based models extrapolation».
3. ¿Qué es GOSS (*Gradient-based One-Side Sampling*) y cómo ayuda a LightGBM a entrenar más rápido?
   Pista: busca el artículo de LightGBM de Ke y otros en NeurIPS 2017.
4. ¿Qué son las restricciones monótonas en un boosting y por qué le interesarían a un área de riesgo o de precios?
   Pista: busca `monotonic_cst` en la documentación de `HistGradientBoostingClassifier`.
5. ¿Por qué las probabilidades de un bosque aleatorio suelen quedar lejos de 0 y de 1, y cómo se corrigen?
   Pista: busca «random forest probability calibration» y `CalibratedClassifierCV`.

## Para saber más

### Para saber más

- [scikit-learn: Decision Trees](https://scikit-learn.org/stable/modules/tree.html) · CART, criterios de impureza y poda por costo y complejidad, en inglés
- [scikit-learn: Ensembles](https://scikit-learn.org/stable/modules/ensemble.html) · bagging, bosques, AdaBoost y gradient boosting con histogramas, en inglés
- [XGBoost: A Scalable Tree Boosting System](https://arxiv.org/abs/1603.02754) · el artículo de Chen y Guestrin (2016), en inglés
- [Why do tree-based models still outperform deep learning on tabular data?](https://arxiv.org/abs/2207.08815) · el estudio de Grinsztajn, Oyallon y Varoquaux (2022), en inglés
- [An Introduction to Statistical Learning](https://www.statlearning.com/) · el capítulo 8 trata árboles, bagging, bosques y boosting, con ediciones en R y en Python, en inglés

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
