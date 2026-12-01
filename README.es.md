<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" alt="Quirón, un skill para humanizar textos de IA que mide su propio trabajo: un borrador escrito por IA da paso a su reescritura, y en el medidor cinco medidas del texto (palabras largas, longitud de palabra, nominalizaciones, listas de tres, palabras llanas) pasan del lado de la IA a la franja humana, de 13 de 23 a 23 de 23." width="100%">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<h1 align="center">Quirón: un skill para humanizar textos de IA que mide su propio trabajo</h1>

<p align="center"><b>Quita la paja de IA de un borrador y compáralo con escritura humana real.</b></p>

<p align="center">
  <img alt="Solo la biblioteca estándar de Python 3" src="https://img.shields.io/badge/python-3%20stdlib%20only-17191C?style=flat-square">
  <img alt="Registros: blog, ficción, español" src="https://img.shields.io/badge/registers-blog%20%C2%B7%20fiction%20%C2%B7%20es-C8401E?style=flat-square">
  <img alt="Skill de Claude Code" src="https://img.shields.io/badge/Claude%20Code-skill-F3F1EC?style=flat-square&labelColor=17191C">
  <a href="https://skills.sh/illien-dev/quiron/quiron"><img alt="Instalaciones en skills.sh" src="https://skills.sh/b/illien-dev/quiron"></a>
  <a href="https://quiron.illien.dev/"><img alt="Sitio web" src="https://img.shields.io/badge/website-quiron.illien.dev-C8401E?style=flat-square"></a>
</p>

<p align="center"><a href="#las-señales-de-un-texto-escrito-por-ia-que-detecta">Qué detecta</a> · <a href="#cómo-mide-la-nueva-versión">Cómo mide</a> · <a href="#para-que-no-parezca-ia-parte-de-tus-notas">Tus notas</a> · <a href="#instalación">Instalación</a> · <a href="#uso">Uso</a> · <a href="#preguntas-frecuentes">Preguntas</a></p>

---

**Un skill de Claude Code para humanizar textos de IA.** Quirón también funciona en Codex y
en Cursor. Busca las señales de IA en el borrador de un chatbot y reescribe el texto para
que no parezca IA, y te pide tus notas cuando le faltan datos. Después un script compara el
resultado con posts que escribieron personas antes de ChatGPT, y así sabes si el texto quedó
dentro de lo humano o se pasó.

<a id="qué-detecta"></a>
## Las señales de un texto escrito por IA que detecta

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/es/readme/catch-dark.svg">
  <img src="assets/es/readme/catch-light.svg" alt="Un borrador de cinco líneas escrito por un asistente. Un marcador baja por el margen y subraya por turnos tres señales de texto de IA, cada una con su etiqueta: raya, lista de tres, anuncia el texto." width="100%">
</picture></p>

El borrador del dibujo es un tutorial que escribió un asistente, sacado de las pruebas del
repo y traducido para la imagen. La lista de comprobación de `scripts/audit.py` subraya los
patrones de escritura con IA que se aprenden a reconocer, como una raya donde iría una coma
o un texto que anuncia lo que va a contar. Conoce 33, desde el "no es X: es Y" hasta el
cierre con "## Conclusión". La lista entera, con el origen de cada uno, está en
[`references/patterns.md`](references/patterns.md).

En ese borrador el medidor dejó 13 de sus 23 medidas dentro de la franja humana. La versión
hecha a partir de las notas del autor saca 23 de 23.

## Cómo mide la nueva versión

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/es/readme/measure-dark.svg">
  <img src="assets/es/readme/measure-light.svg" alt="Una medida, palabras largas por cada mil, sobre una escala. Los puntos son posts humanos y una franja sombreada recoge la mayoría. El marcador del borrador empieza en el lado de la IA, en 354, se pasa al otro lado de la franja y se queda dentro, en 196; el veredicto cambia a en la franja." width="100%">
</picture></p>

1. **Primero te pide tu material.** Qué pasó, los nombres reales, las cifras que conoces,
   lo que opinas.
2. **Reescribe con la lista delante.** Solo puede usar datos de tu texto o de tus notas.
3. **Un script mide 23 tasas.** Cada una, como las palabras largas por cada mil, se compara
   con el rango en el que cae la mayoría de 167 posts escritos antes de ChatGPT.
4. **Pasarse también es fallar.** Si le pides a un modelo que escriba como una persona,
   suele quedarse más cortado y más simple que cualquier persona. El medidor avisa de eso
   con la misma fuerza que del lado de la IA.

Lo normal son dos o tres pasadas del medidor. Cómo se hicieron las bandas, y con qué textos
de Claude y GPT se probaron, está en [`eval/README.md`](eval/README.md).

## Para que no parezca IA: parte de tus notas

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/es/readme/judges-dark.svg">
  <img src="assets/es/readme/judges-light.svg" alt="Cuatro filas de doce posts leídos por jueces a ciegas. Originales humanos: ninguno juzgado IA. Una reescritura que solo cambió el estilo: doce de doce juzgados IA. Lo mismo con dos posts del autor: siguen doce. Con las notas del autor, nueve posts pasan a juzgados humanos y quedan tres de doce juzgados IA." width="100%">
</picture></p>

Retocar el estilo no engañó a los jueces, cuatro modelos Claude Opus que leían cada post
a ciegas. Una versión con todas las tasas dentro de la
franja humana siguió juzgada como IA 12 veces de 12, y darle dos posts reales del autor
como muestra de su voz no cambió nada.

Lo que sí cambió algo fueron las notas del autor. Con lo que pasó de verdad, los nombres y
enlaces reales y sus opiniones, solo 3 de 12 se juzgaron IA. En dos rondas posteriores
siguieron juzgados IA 7 de 12 y luego 8 de 8: las notas ayudan mucho y aun así no garantizan nada. La tabla completa
está en [`SKILL.md`](SKILL.md).

Así que empieza por algo real, tus notas o un borrador a medias, y di lo que piensas. Un
modelo no puede poner eso sin inventárselo.

## Instalación

```bash
npx skills add illien-dev/quiron
```

Eso lo instala en Claude Code y en los demás agentes que soporta la CLI de
[skills](https://skills.sh). No hace falta ninguna API key, porque corre sobre el modelo que
ya usas, y los scripts no piden nada fuera de Python 3.

<details><summary><b>Como plugin de Claude Code</b></summary>

Ejecuta estos dos comandos dentro de Claude Code y luego llama al skill con `/quiron:quiron`:

```text
/plugin marketplace add illien-dev/quiron
/plugin install quiron@quiron
```

</details>

## Uso

Pídeselo a tu agente con tus palabras, o llama a `/quiron`:

```text
Humaniza este post: [pega el texto]
Haz que docs/lanzamiento.md suene menos a IA. Estas son mis notas: [notas]
Revisa si este correo tiene señales de IA, todavía no lo reescribas.
```

Además de posts de blog tiene bandas humanas para ficción, español, descripciones de pull
requests, mensajes de commit, READMEs, correo de trabajo y la narración de guiones de vídeo.
Con qué se midió cada una, y lo que no quedó probado en guiones, está en
[`references/numbers.md`](references/numbers.md). Los demás idiomas reciben la lista de
comprobación como mejor esfuerzo.

> [!IMPORTANT]
> **Úsalo con responsabilidad.** Está pensado para lo que escribes para ti o para tu equipo,
> para que se lea cercano y fácil, no para hacer pasar texto de IA por humano donde quien
> lee tiene derecho a saber quién lo escribió: artículos publicados, tareas de clase,
> reseñas, solicitudes de empleo. Nunca lo uses para engañar a nadie.

<details><summary><b>Usar los scripts solos</b></summary>

Desde un clon del repositorio, con las bandas en español:

```bash
QUIRON_BANDS=scripts/bands-es.json python3 scripts/aimeter.py ARCHIVO   # 23 tasas
QUIRON_BANDS=scripts/bands-es.json python3 scripts/audit.py --brief ARCHIVO
QUIRON_BANDS=scripts/bands-es.json scripts/check.sh ARCHIVO             # una pasada
```

Los textos de menos de unas 120 palabras no reciben medición.

</details>

<a id="en-qué-se-diferencia-de-otros-humanizadores"></a>
## En qué se diferencia de otros skills humanizadores

Los skills más conocidos para humanizar texto, [humanizer](https://github.com/blader/humanizer)
y [stop-slop](https://github.com/hardikpandya/stop-slop), le dan al modelo una lista de
patrones de escritura con IA para quitar, y funcionan. [no-ai-slop](https://github.com/petergyang/no-ai-slop)
hace lo mismo. Stop-slop además le pide al modelo que califique su propio borrador del 1 al 10.

Quirón también tiene su lista, pero el modelo no se pone nota a sí mismo. Un script compara
el texto con escritura humana, y eso atrapa un fallo que una lista no ve: la versión que se
pasa de la raya.

## Preguntas frecuentes

<details><summary><b>¿Sirve para pasar GPTZero, Turnitin u otros detectores de IA?</b></summary>

No. Esas herramientas leen probabilidades de tokens, y Quirón no las toca. Trabaja solo
sobre lo que nota alguien al leer.

</details>

<details><summary><b>¿Con qué modelos funciona?</b></summary>

Con cualquier modelo detrás de un agente que cargue skills. Se probó con texto de diez
modelos de Claude y GPT, cuatro de septiembre de 2026 y seis de noviembre.

</details>

<details><summary><b>¿Se inventa cosas para sonar humano?</b></summary>

Sus instrucciones se lo prohíben. Una versión nueva solo puede usar datos de tu texto o de
tus notas, y `scripts/factdiff.py` lista los números y enlaces que no están en el original.
Cuando le falta un detalle, lo pregunta.

</details>

<details><summary><b>¿Siguen delatando a la IA "cabe destacar" o "es importante señalar"?</b></summary>

Ya no. En la prueba de este repo aparecieron en 2 de 32 posts de IA, y en un 4 a 10% de los
humanos. Lo que delata a un modelo hoy es más sutil, y también lo que falta: casi no escribe
palabras que la gente usa todo el tiempo, como *muy*, *hay* o *porque*.

</details>

<details><summary><b>¿Es gratis?</b></summary>

Sí. El skill y sus scripts son de código abierto bajo la AGPL v3, y corren sobre el modelo
que ya pagas.

</details>

## El nombre

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/es/readme/name-dark.svg">
  <img src="assets/es/readme/name-light.svg" alt="La marca de Quirón, una Q mayúscula trazada con plumilla. Su cola es la aguja de un medidor que se pasa de una escala corta y se queda sobre ella. Unas etiquetas nombran el cuenco, la aguja y la escala de escritura humana." width="100%">
</picture></p>

Quirón era el centauro sabio de la mitología griega, el que fue maestro de Aquiles,
Asclepio y Jasón. Este skill le enseña a un modelo cómo escriben las personas. El logo es
una Q cuya cola es la aguja de un medidor, apoyada en una escala corta que representa la
escritura humana. Los archivos de la marca están en [`assets/brand`](assets/brand/README.md).

## Licencia

Puedes usarlo y modificarlo libremente bajo la [GNU AGPL v3](LICENSE), con un término
añadido en [`NOTICE`](NOTICE). Cualquier trabajo basado en Quirón tiene que seguir abierto
bajo la misma licencia, también una versión modificada que se ofrezca como servicio en
red, y tiene que dar crédito al original: "Based on Quirón by illien", con un enlace a este
repositorio.
