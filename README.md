# Matrícula Escolar

Matrícula escolar en Chile por colegio, comuna y red de sostenedor, **2004–2026**: quién llega,
quién se va y adónde, desde los datos abiertos del Ministerio de Educación.

Se usa conversando con Claude. No hay planillas que descargar ni consultas que escribir: se
pregunta en palabras y la respuesta vuelve con sus cifras, sus fuentes y sus límites dichos.

---

## Qué responde

**Un colegio.** Cuántos alumnos tiene por grado y año, cómo ha evolucionado su matrícula, cuántos
alumnos prioritarios atiende, quién llegó y quién se fue este año y adónde, de qué colegios vienen
sus alumnos de 1° medio, y cuánto faltan a clases.

**Un territorio.** El panorama de una comuna, de una región o de Chile entero: matrícula por
grado, por dependencia y por año, cuántos colegios hay abiertos, cómo se reparte la educación
especial.

**Una red.** Todos los colegios de un mismo sostenedor, juntos, con el balance de la red.

**Un mercado.** Cómo se mueven los alumnos entre los colegios de una comuna: la matriz de
traslados, los corredores entre colegios concretos, qué comunas captan alumnos de otras.

**Los resultados de los egresados.** NEM, PAES (Competencia Lectora y Matemática 1) e ingreso a la
educación superior: cuántos entran, a qué institución y a qué carrera. También el tramo alto —
cuántos egresados quedan en el 10 % o el 20 % superior de su promoción — y el ingreso cruzado por
sexo, por alumno prioritario y por dependencia.

**Qué pasó después de 8° básico.** Si una cohorte que salió de 8° licenció la media como joven o
como adulto, y si llegó a la educación superior.

**La matrícula futura estimada**, de 1° básico a 4° medio, 2026–2050, sólo del país.

### La cobertura, en cifras

| | |
|---|---|
| Años de matrícula | 2004–2026 |
| Comunas | 346, en 16 regiones |
| Colegios en la serie | 14.167 · 10.427 con matrícula en el último año |
| Asistencia | 2015–2019 y 2022–2025 (2020 y 2021 no existen en la fuente) |
| NEM | promociones 2005–2025 |
| PAES | promociones 2022–2025 |
| Ingreso a la educación superior | promociones 2006–2025 |
| Trayectoria desde 8° básico | cohortes 2004–2017 |
| Datos tomados al | 10 de noviembre de 2026 |

El servicio responde su cobertura en vivo: pregúntale «¿qué cubres?» y la dice con las cifras del
día, no con las de este documento.

---

## Cómo se usa

Hay dos formas de conectarlo, y se pueden tener las dos a la vez.

### El conector

El servidor MCP, al que Claude se conecta directamente:

```
https://matricula-escolar.mcp.mindthecontext.ai/mcp
```

Se añade desde el directorio de Claude, o como conector personalizado pegando esa URL. Al
conectarlo, Claude abre el inicio de sesión: es OAuth 2.0 y la sesión la gestiona nuestro proveedor
de identidad, así que **nunca escribes una contraseña dentro de Claude**.

### El plugin

El paquete que acompaña al conector. Trae ocho guías que le enseñan a Claude cómo leer estos
datos — en qué orden mirar, qué no concluir, cómo presentar una cifra con divulgación aplicada — y
apunta al mismo servidor. Con las dos cosas instaladas ves un solo conjunto de herramientas, no
dos.

| Guía | Para qué |
|---|---|
| `empezar-aqui` | orienta a quien acaba de instalarlo y no sabe qué pedir |
| `leer-un-colegio` | la matrícula y los movimientos de uno o varios colegios |
| `leer-un-territorio` | una comuna, una región o Chile entero |
| `leer-una-red` | todos los colegios de un sostenedor |
| `leer-un-mercado` | cómo se mueven los alumnos entre colegios y entre comunas |
| `leer-los-resultados` | NEM, PAES e ingreso a la educación superior |
| `radiografia-de-mi-colegio` | el diagnóstico de un colegio frente a su comuna, para un consejo |
| `graficar-y-reportar` | gráficos y reportes con las fuentes y el método a la vista |

### Qué hace falta antes de conectar

Una cuenta y un **asiento** en un contrato vigente del servicio.

Sin asiento la sesión se abre igual —el inicio de sesión funciona— y la primera pregunta se
responde con «no tienes habilitado este servicio». Es un servicio contratado, no una demostración
abierta: si te interesa usarlo, escríbenos antes de conectarlo.

---

## Las herramientas

Veintitrés, **todas de lectura**. Ninguna escribe, modifica ni borra nada, y todas lo declaran con
la anotación `readOnlyHint` del protocolo MCP.

| Herramienta | Qué hace |
|---|---|
| `listar_cobertura` | Qué cubre este saber |
| `buscar_colegio` | Buscar un colegio |
| `buscar_comuna` | Buscar una comuna |
| `ficha_colegio` | Ficha de un colegio |
| `colegios_comuna` | Los colegios de una comuna |
| `colegios_del_sostenedor` | La red de un sostenedor |
| `panorama_comuna` | Panorama de una comuna |
| `panorama_region` | Panorama de una región |
| `panorama_pais` | Panorama de Chile |
| `flujos_colegio` | Quién llega y quién se va de un colegio |
| `corredores_colegio` | Corredores entre colegios |
| `matriz_comuna` | Matriz de traslados de una comuna |
| `captacion_comuna` | Captación de una comuna |
| `asistencia` | Asistencia y ausentismo |
| `despues_de_octavo` | Qué pasó después de 8° básico |
| `resultados_colegio` | Resultados de un colegio |
| `resultados_territorio` | Resultados de un territorio |
| `proyeccion_matricula` | Matrícula futura estimada |
| `obtener_criterios` | Criterios de interpretación |
| `guia_de_analisis` | Guía de análisis |
| `plantilla_de_laminas` | Plantilla de láminas |
| `preguntas_abiertas` | Preguntas abiertas del saber |
| `ver_cambios` | Qué cambió en este saber |

---

## Las reglas que cumple cada respuesta

Esto no es letra pequeña: es la razón de que estas cifras se puedan llevar a un consejo.

**La matrícula regular va exacta.** Son los mismos conteos que el Mineduc publica alumno por
alumno.

**Lo que puede identificar a una persona va agrupado, y se dice.** En la ficha de un colegio, la
educación especial, los alumnos que llegan, se van o egresan y los prioritarios se publican sólo
desde cinco alumnos. Las cifras menores aparecen como **«menos de 5», que no es cero**. Y
**«otros» es un grupo de colegios, nunca un colegio**.

**Los totales de comuna, región y país son exactos** e incluyen a todos los alumnos, también los
de colegios donde la cifra iba agrupada. El umbral de cinco rige en la ficha de cada colegio, no
en los totales territoriales.

**Describe, no califica.** Ninguna herramienta ordena colegios por resultado, por asistencia ni
por la institución a la que entran sus egresados. Los resultados describen a los alumnos que
rindieron, no la calidad del colegio.

**Un traslado no es siempre una elección.** Los traslados del año en que un colegio cierra o se
fusiona con otro se cuentan aparte: los decidió el cierre, no las familias. Un corredor entre dos
colegios puede ser eso, y la respuesta lo dice.

**Lo que no se puede derivar se nombra así.** No se estima ni se completa con conocimiento
general. Si una cifra no está, la respuesta dice que no está y por qué.

**Cada respuesta cierra citando sus fuentes**, con la institución, el conjunto de datos, el
período y la fecha en que se tomaron, para que se pueda mostrar tal cual a cualquier lector.

---

## Qué NO cubre

Dicho desde el principio, porque son las preguntas que más llegan:

- **No hay SIMCE.** Ni PSU, ni percentil, ni puntaje Ranking.
- **La matrícula no va por sexo**, en ningún colegio ni territorio. El sexo sí está en el ingreso
  de los egresados a la educación superior.
- **La media no se separa** en científico-humanista y técnico-profesional en la matrícula. La PAES
  sí va por rama.
- **La parvularia es parcial:** no incluye los jardines de JUNJI ni de Integra, que están en otra
  base del Mineduc. Las escuelas de lenguaje sí están, en la educación especial.
- **La educación de adultos no está.** Aparece sólo como destino u origen de un traslado.
- **No hay tasa de desvinculación** derivada de estos datos: con esta base no replica la cifra
  oficial desde 2022, así que se cita la del Mineduc con su fuente en vez de calcular otra.
- **No hay territorios SLEP.** Cada colegio dice a qué SLEP pertenece hoy, pero una serie por SLEP
  quedaría incompleta y no se arma sumando colegios.
- **No hay coordenadas** de los establecimientos, por diseño.
- **No hay rankings de colegios**, por ninguna variable.
- **Nada de esto es asesoría.** Entrega cifras con su fuente y su método para que un equipo
  decida.

El servicio tiene una herramienta para esto: pregúntale qué no cubre y lo enumera con el motivo de
cada ausencia.

---

## Los datos y de dónde vienen

Este paquete **no incluye datos**. Las cifras las entrega el servicio, y se calculan desde fuentes
públicas:

| Institución | Conjunto |
|---|---|
| Ministerio de Educación (Mineduc) | Matrícula Escolar, registros por estudiante, 2004–2026 |
| Ministerio de Educación (Mineduc) | Alumnos prioritarios (Subvención Escolar Preferencial) |
| Ministerio de Educación (Mineduc) | Directorio Oficial de Establecimientos |
| Ministerio de Educación (Mineduc) | Asistencia Anual y Rendimiento |
| DEMRE | Resultados PAES |
| SIES | Matrícula de Educación Superior |

Portal de origen: <https://datosabiertos.mineduc.cl>. Los datos son de su fuente; lo que aporta
este saber es el cálculo, la divulgación aplicada y el método con que se leen.

---

## Privacidad

Los identificadores de los estudiantes vienen ya enmascarados en la fuente, y sobre ellos se
aplica además el umbral de cinco descrito arriba: el servicio no entrega ningún conteo que
permita señalar a un alumno.

Del lado de quien usa el servicio: **ninguna de las veintitrés herramientas escribe nada.** No se
guardan las preguntas que haces. Lo que sí se registra, como en cualquier servicio con sesión, son
los registros técnicos de cada petición.

Política completa: <https://mindthecontext.ai/privacidad>

---

## Soporte

- **Problemas, errores o una cifra que no cuadra:** abre un issue en este repositorio.
- **Contratación, accesos y todo lo demás:** <contact@mindthecontext.ai>

Si vas a reportar una cifra, incluye la pregunta que hiciste y la versión que te responde
`ver_cambios`: con eso se reproduce.

---

## Licencia

Apache-2.0. Ver `LICENSE` y `NOTICE`.

«Matrícula Escolar» y «MindTheContext» son nombres de MindTheContext SpA: la licencia no da derecho
a usarlos para presentar una versión modificada como si fuera la original.

---

**Este README lo genera la fábrica. No se edita aquí.**

Lo genera y lo empuja la fábrica privada <https://github.com/mindthecontext/saber-matricula-escolar> al etiquetar una versión. Cualquier cambio hecho a mano en este repositorio lo pisa la siguiente publicación, y la protección de rama debería impedirlo antes.

Los catálogos lo referencian por `git-subdir` apuntando a una de sus carpetas —`claude/`, `claude-staging/`, `codex/`, `codex-staging/`, `universal/`, `universal-staging/`— y fijando un `ref`. Las que terminan en `-staging` son el canal de staging (ADR 0006).

Publicado: `v0.29.1`
