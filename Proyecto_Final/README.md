# Proyecto final

Equipos de 2 a 3 personas · **40 % de la calificación** ·
Entrega: **domingo 20 de diciembre de 2026, 23:59 h** ·
[Rúbrica detallada](RUBRICA.md) ·
[Página del proyecto](https://benjov.github.io/Econometria-I-2026/proyecto.html)

El proyecto es donde se juntan las dos mitades del curso: una pregunta econométrica
que exige elegir un estimador y defender una identificación, y un producto de código
que otra persona debe poder ejecutar y verificar.

## Alcance: lo que se vio en el semestre

Por el ajuste de calendario de noviembre, el curso llega **hasta truncamiento, censura y
selección de muestra** (Notas de Clase, caps. 1 a 8, con la corrección de Heckman). El
proyecto debe resolverse con alguno de estos métodos, o con una combinación de ellos:

| Bloque | Métodos | Notas | Cuadernos |
|---|---|:--:|---|
| Modelo lineal | MCO, MCG, errores robustos y agrupados | caps. 1–2, 4 | `Clase_01` |
| Endogeneidad | Variables instrumentales, 2SLS, pruebas de primera etapa, Hausman, Sargan | cap. 3 | `Clase_02` |
| Sistemas | SUR, 2SLS y 3SLS de sistemas | cap. 4 | `Clase_03` |
| Datos panel | Pool, intragrupos, primeras diferencias, efectos aleatorios, Hausman | cap. 5 | `Clase_04` |
| Máxima verosimilitud | Elección binaria, multinomial, ordenada; modelos de conteo | caps. 6–7 | `Clase_05` a `Clase_08` |
| Truncamiento y censura | Regresión truncada, Tobit (tres esperanzas, McDonald-Moffitt), modelo de dos partes | cap. 8 | `Clase_10` |
| Selección de muestra | Heckman en dos etapas y por MV, restricción de exclusión, prueba de ρ = 0 | cap. 8 | `Clase_09` |

Los temas que el temario incluye y no alcanzaremos a ver —duración, diferencia en
diferencias y control sintético— **no son necesarios para el proyecto**. Si un equipo
quiere usar alguno, puede hacerlo con el material de las notas y los cuadernos
(`Clase_11`, `12` y `13`), pero se le evaluará con el mismo rigor que a los temas vistos.

## Qué se entrega

Un **repositorio** —no un archivo suelto— con esta estructura, que está lista para
copiar en [`plantilla/`](plantilla/):

```
proyecto-nombre-del-equipo/
├── README.md            qué se pregunta, qué datos, cómo reproducirlo
├── requirements.txt      versiones EXACTAS (con ==, no >=)
├── .gitignore
├── datos/                los datos, o el código que los descarga
├── codigo/               cuadernos y módulos
└── resultados/           cuadros y figuras que el código genera
```

Para empezar:

```bash
cp -r Proyecto_Final/plantilla ~/proyecto-mi-equipo
cd ~/proyecto-mi-equipo && git init
```

## Requisitos de contenido

1. **Una pregunta empírica**, no un tema. «¿Afecta la escolaridad materna la
   probabilidad de asistencia escolar de los hijos?» es una pregunta; «educación en
   México» no lo es.
2. **Una ficha de especificación** como la de [`01_Escribir_con_especificacion`](../Clase_15_CodigoAsistidoPorIA/01_Escribir_con_especificacion/):
   datos, unidad de observación, modelo, estimador, errores estándar y qué se reporta.
   Se entrega junto con el trabajo. Escribirla antes de programar es el punto.
3. **Una estrategia de identificación defendida explícitamente.** Qué supuesto hace
   creíble la interpretación causal, y qué lo pondría en duda. Si el trabajo es
   descriptivo, decirlo y no usar lenguaje causal.
4. **Al menos una verificación independiente** de las tres que se enseñaron en
   [`04_Verificar_resultados`](../Clase_15_CodigoAsistidoPorIA/04_Verificar_resultados/): contraste con un número publicado, dos implementaciones
   que deban coincidir, o una identidad matemática comprobada. Decir en el texto cuál
   se hizo.
5. **La [lista de verificación](../Clase_15_CodigoAsistidoPorIA/05_Reproducibilidad/lista_de_verificacion.md) de `05_Reproducibilidad` recorrida.** Se entrega marcada.
6. **Declaración del uso de IA**: en qué se usó, y la confirmación de que toda
   referencia bibliográfica fue verificada contra la fuente real.

## Cómo se evalúa

| Componente | Peso | Qué se mira |
|---|:--:|---|
| Pregunta e identificación | 30 % | La pregunta es contestable; el supuesto de identificación está enunciado y discutido, no dado por hecho |
| Ejecución econométrica | 25 % | El estimador corresponde al problema; errores estándar al nivel correcto; efectos marginales bien definidos e interpretados |
| Verificación | 20 % | Existe y está documentada. Un trabajo sin verificación no aprueba este rubro, por bueno que sea el resto |
| Reproducibilidad | 15 % | El repositorio se clona y corre de principio a fin en otra máquina, sin ajustes |
| Comunicación | 10 % | De la tabla de regresión a la afirmación empírica, con su margen de error y sus supuestos declarados |

Los niveles de cada rubro, los descuentos por requisitos faltantes y la forma de
entrega están en la **[rúbrica](RUBRICA.md)**.

**El rubro de verificación es el que distingue a este curso.** Un resultado correcto
sin verificación vale menos que un resultado modesto que se comprobó y se acotó,
porque el primero no da manera de saber que es correcto.

## Sobre el uso de IA en el proyecto

Está permitido y se espera. Las condiciones son tres:

1. **Se declara.** En qué se usó: escribir código, depurar, redactar, buscar
   referencias.
2. **Cada integrante puede explicar cada línea** del código que entrega. Los
   profesores podrán pedir a cualquier integrante, por correo o en una llamada breve,
   que explique una línea concreta elegida al azar. Si no se puede explicar, no se entrega.
3. **Ningún número sale de un modelo generativo.** Los números salen de correr código
   sobre datos. Ninguna referencia se cita sin haberla abierto.

Lo que no está permitido es entregar como propio un trabajo cuyo razonamiento
econométrico —la elección del estimador, la defensa de la identificación, la
interpretación— no sea del equipo. Ahí está el contenido del curso; el código es el
vehículo.

## Ideas de punto de partida

Extensiones de los cuadernos del curso, todas dentro de lo visto:

| Idea | Base | Notas |
|---|---|:--:|
| Economías de escala con otros datos de costos; MCG con otra forma de heterocedasticidad | `Clase_01` | caps. 2, 4 |
| Rendimientos de la escolaridad con un instrumento distinto; diagnóstico de instrumentos débiles | `Clase_02` | cap. 3 |
| SUR con regresores distintos por ecuación (demanda de varios bienes, inversión por sector) | `Clase_03` | cap. 4 |
| Premio salarial (sindical, por matrimonio, por sector) con efectos fijos y Hausman | `Clase_04` | cap. 5 |
| Participación laboral u otra decisión binaria; comparación de AME entre logit y probit | `Clase_05` | cap. 7 |
| Elección de ocupación, de modo de transporte o de nivel educativo con logit multinomial u ordenado | `Clase_06`, `07` | cap. 7 |
| Conteos (visitas al médico, patentes, hijos) con Poisson y diagnóstico de sobredispersión | `Clase_08` | cap. 7 |
| Gasto con masa en cero: Tobit frente al modelo de dos partes; regresión truncada | `Clase_10` | cap. 8 |
| Muestra truncada por diseño (sólo hogares con ingreso sobre un umbral, sólo empresas que reportan): regresión truncada frente a MCO | `Clase_10` | cap. 8 |
| Salario de quien trabaja (mujeres, jóvenes, migrantes) con Heckman; defensa de la restricción de exclusión y comparación con MCO | `Clase_09` | cap. 8 |

Las encuestas mexicanas (ENIGH, ENOE, ENADID, ENCOVI) dan datos con estas
estructuras; un buen proyecto puede incorporarse al material del curso.

---
Parte del curso de Econometría I, Facultad de Ciencias, UNAM.
Ver la [rúbrica](RUBRICA.md), la [plantilla](plantilla/) y las actividades de
[código asistido por IA](../Clase_15_CodigoAsistidoPorIA/), que preparan los requisitos del proyecto.
