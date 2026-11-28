# Rúbrica del proyecto final

**Econometría I · Facultad de Ciencias, UNAM · Semestre 2027-I**
Equipos de 2 a 3 personas · **40 % de la calificación del curso** ·
Entrega: **domingo 20 de diciembre de 2026, 23:59 h**

El proyecto se resuelve con los métodos vistos en el semestre, **hasta truncamiento, censura
y selección de muestra** (Notas de Clase, caps. 1 a 8, con Heckman; ver el alcance en la
[guía](README.md)). Se
califica sobre **100 puntos** en cinco rubros. Los requisitos de la
[guía del proyecto](README.md) que no aparecen como rubro (ficha de especificación,
lista de reproducibilidad, declaración del uso de IA) se exigen como **requisitos de
entrega**: si faltan, se descuentan puntos, aunque no los suman.

## Resumen

| Rubro | Puntos | La pregunta que responde |
|---|:--:|---|
| 1. Pregunta e identificación | 30 | ¿Qué se quiere saber, y por qué los datos permiten contestarlo? |
| 2. Ejecución econométrica | 25 | ¿El estimador, los errores estándar y los efectos reportados corresponden al problema? |
| 3. Verificación | 20 | ¿Cómo sabemos que los números son correctos? |
| 4. Reproducibilidad | 15 | ¿Otra persona obtiene los mismos números sin pedir ayuda? |
| 5. Comunicación | 10 | ¿Se pasa de la tabla de regresión a una afirmación empírica con su incertidumbre? |
| **Total** | **100** | |

Cada rubro se califica en cuatro niveles. Los puntos de cada nivel son un rango: dentro
de él, se ubica el trabajo según qué tanto de la descripción cumple.

---

## 1. Pregunta e identificación (30 puntos)

| Nivel | Puntos | Descripción |
|---|:--:|---|
| Sobresaliente | 26–30 | Una pregunta concreta y contestable con los datos. El supuesto de identificación está **enunciado en términos de las variables del problema** (no «suponemos exogeneidad»), se explica qué lo violaría en este contexto y se ofrece evidencia a favor: una prueba de primera etapa, una comparación de efectos fijos contra aleatorios, una prueba de sobreidentificación, un DAG con las rutas cerradas. Las limitaciones se reconocen sin restar claridad a la conclusión. |
| Suficiente | 18–25 | La pregunta es clara y el supuesto está enunciado, pero la discusión es genérica o no se ofrece evidencia que lo respalde; o la amenaza principal se menciona sin discutirse. |
| Insuficiente | 8–17 | Hay un tema más que una pregunta, o el supuesto de identificación se da por hecho. Se usa lenguaje causal que el diseño no sostiene. |
| Ausente | 0–7 | No hay pregunta empírica identificable, o la estrategia de identificación no aparece. |

Un trabajo **descriptivo bien declarado** puede alcanzar el nivel sobresaliente: lo que
se evalúa es que la afirmación coincida con lo que el diseño permite, no que sea causal.

## 2. Ejecución econométrica (25 puntos)

| Nivel | Puntos | Descripción |
|---|:--:|---|
| Sobresaliente | 22–25 | El estimador corresponde a la naturaleza de la variable dependiente y al problema de identificación (VI si hay endogeneidad, panel si hay heterogeneidad no observada, logit/probit si es binaria, multinomial u ordenado si es categórica, Poisson si es de conteo, Tobit o regresión truncada si está censurada o truncada, Heckman si sólo se observa para una submuestra seleccionada, con una restricción de exclusión defendida) y se justifica frente a la alternativa obvia. Los errores estándar están al nivel correcto (robustos, agrupados al nivel de la asignación) y se dice por qué. En modelos no lineales se reportan efectos marginales bien definidos (AME o MEM, y cuál). Se incluyen las pruebas pertinentes: F de instrumentos excluidos, Hausman, sobredispersión, sobreidentificación, ρ = 0 en Heckman, según el caso. |
| Suficiente | 15–21 | El estimador es adecuado, pero falta una pieza: errores estándar clásicos donde corresponden robustos o agrupados, coeficientes de un modelo no lineal interpretados como efectos marginales, o una prueba de diagnóstico que el problema pedía. |
| Insuficiente | 6–14 | El estimador no corresponde al problema (MCO sobre una variable endógena sin discutirlo, modelo lineal de probabilidad sin reconocer sus limitaciones), o hay errores de especificación que cambian la conclusión: constante omitida, variables categóricas tratadas como continuas, faltantes recodificados. |
| Ausente | 0–5 | No hay estimación, o los resultados no salen del código entregado. |

## 3. Verificación (20 puntos)

Se pide **al menos una** de las tres verificaciones de `Clase_15/04_Verificar_resultados`:
contraste con un número publicado, dos implementaciones independientes que deben
coincidir, o una identidad matemática comprobada numéricamente.

| Nivel | Puntos | Descripción |
|---|:--:|---|
| Sobresaliente | 17–20 | La verificación está hecha, documentada en el README y en el código, y **dice algo**: se reporta qué tan cerca quedó (cifra publicada contra cifra obtenida, tolerancia de la coincidencia) y qué se concluye si no coincide exactamente. Idealmente se combinan dos tipos de verificación. |
| Suficiente | 11–16 | Hay una verificación válida, pero sólo se afirma («coincide con el artículo») sin mostrar las cifras, o se verifica una parte secundaria del análisis y no el resultado principal. |
| Insuficiente | 4–10 | La «verificación» no es independiente: se corre el mismo código dos veces, o se compara el resultado consigo mismo con otra presentación. |
| Ausente | 0–3 | No hay verificación. |

**Un proyecto sin verificación no puede obtener más de 3 puntos en este rubro, por bueno
que sea el resto.** Un resultado modesto que se comprobó vale más que uno espectacular
que no se puede comprobar.

## 4. Reproducibilidad (15 puntos)

Los profesores clonarán el repositorio en una máquina limpia, instalarán
`requirements.txt` y ejecutarán los cuadernos en el orden que indique el README.

| Nivel | Puntos | Descripción |
|---|:--:|---|
| Sobresaliente | 13–15 | Corre de principio a fin sin ajustes (*Restart & Run All*). `requirements.txt` con versiones exactas (`==`). Los datos están en el repositorio o un script los descarga. Semilla fija donde hay aleatoriedad. Los cuadros y figuras del texto se regeneran en `resultados/`. Rutas relativas. |
| Suficiente | 9–12 | Corre con un ajuste menor y evidente (una ruta, un paquete sin versión), o alguna cifra del texto no se regenera desde el código. |
| Insuficiente | 4–8 | Requiere varias intervenciones para correr, o depende de archivos que no están en el repositorio ni se descargan. |
| Ausente | 0–3 | No corre, o no se entregó repositorio. |

## 5. Comunicación (10 puntos)

| Nivel | Puntos | Descripción |
|---|:--:|---|
| Sobresaliente | 9–10 | Dos o tres afirmaciones empíricas, cada una con su magnitud, sus unidades y su margen de error, traducidas del coeficiente al lenguaje del problema (un log-punto como porcentaje, un índice como probabilidad). Cuadros y figuras legibles, con títulos y unidades. Se distingue lo que el análisis muestra de lo que el equipo cree. |
| Suficiente | 6–8 | Las conclusiones son correctas, pero se queda en la tabla de regresión («el coeficiente es 0.08 y significativo») sin traducir la magnitud, o las figuras no se explican. |
| Insuficiente | 3–5 | Las conclusiones no se siguen de las salidas, o se confunde significancia estadística con importancia económica. |
| Ausente | 0–2 | No hay conclusiones, o contradicen los resultados. |

---

## Requisitos de entrega (descuentos)

| Falta | Descuento |
|---|:--:|
| Ficha de especificación (la de `Clase_15/01_Escribir_con_especificacion`) | −5 |
| Lista de verificación de `Clase_15/05_Reproducibilidad`, recorrida y adjunta | −5 |
| Declaración del uso de IA en el README | −5 |
| Sección de contribuciones: qué hizo cada integrante | −5 |
| Cada referencia que no existe o cada cifra del texto que no sale del código | −5 |

El último descuento es por cada caso. Una referencia inventada o un número que no se
puede rastrear hasta una salida del código es exactamente el error que este curso
enseña a evitar.

## Uso de IA

Está permitido y se espera, en las tres condiciones de la [guía](README.md): **se declara**,
**cada integrante puede explicar cada línea** del código entregado y **ningún número ni
referencia sale de un modelo generativo**. Los profesores podrán pedir a cualquier
integrante, por correo o en una llamada breve, que explique una parte concreta del código
o de la interpretación. Usar IA no resta puntos; no poder explicar lo entregado, sí.

## Calificación del equipo

La calificación es la misma para todos los integrantes, salvo que la sección de
contribuciones o la explicación solicitada muestren que alguien no participó; en ese
caso se ajusta la calificación individual.

## Cómo entregar

Un solo correo **por equipo**, dirigido a los tres profesores:

- `benjov@ciencias.unam.mx`
- `jesicatapia@gmail.com`
- `omarxalpha@gmail.com`

| | |
|---|---|
| Asunto | `Proyecto final Econometría I – Apellido1, Apellido2, Apellido3` |
| Contenido | Nombres y números de cuenta de los integrantes, y la **liga al repositorio público** en GitHub |
| Si no se puede usar GitHub | un `.zip` del repositorio con la misma estructura |
| Fecha límite | **domingo 20 de diciembre de 2026, 23:59 h** |

Antes de enviar, clone su propio repositorio en otra carpeta y córralo desde cero: es la
misma prueba que haremos nosotros.

---
Parte del curso de Econometría I, Facultad de Ciencias, UNAM.
Ver la [guía del proyecto](README.md) y la [plantilla de repositorio](plantilla/).
