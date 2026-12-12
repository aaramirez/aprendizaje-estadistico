---
titulo: "Tabla de contenido"
curso: "Aprendizaje automático"
url: https://aaramirez.github.io/aprendizaje-estadistico/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
