![Laboratorio de IA local](docs/capturas/banner.png)

# Laboratorio de IA local

**Seis sistemas construidos por una IA, dirigida por una persona, sobre una
tarjeta gráfica de 8 GB.**

Un DAW en el navegador que compone música. Una plataforma de trading que te avisa
cuando te estás engañando. Una fábrica de vídeos narrados. Un estudio de
clonación de voz. Una aplicación de generación de imagen. Un sistema de agentes
con memoria vectorial.

Todo corre en un contenedor LXC dentro de un Proxmox doméstico, con una **NVIDIA
RTX 4060 de 8 GB**. Ni una llamada a una API de pago. Unos 100.000 renglones de
código.

**No escribí ni una línea.** La escribió Claude, y yo la dirigí.

📄 **[Ver la página del laboratorio →](https://femogo.github.io/laboratorio-ia-local/)**

---

## Los seis proyectos

<table>
<tr>
<td width="50%">

### 🎹 [Estudio musical](https://github.com/femogo/estudio-musical-ia)

Un DAW de verdad en el navegador: pistas, clips, piano roll, sintetizadores,
mezclador con envíos y medición LUFS. Le pides una canción hablando y devuelve
audio real, que luego editas.

**Un solo motor de mezcla**, en JavaScript: el navegador reproduce con
`AudioContext` y exporta con `OfflineAudioContext`. Mismo grafo, mismo código.

`ACE-Step` · `Demucs` · `Web Audio API` · `FastAPI`

</td>
<td width="50%">

<a href="https://github.com/femogo/estudio-musical-ia">
<img src="docs/capturas/musical.png" alt="El DAW en marcha">
</a>

</td>
</tr>
<tr>
<td width="50%">

<a href="https://github.com/femogo/trading-algoritmico">
<img src="docs/capturas/trading.png" alt="Informe walk-forward">
</a>

</td>
<td width="50%">

### 📈 [Trading algorítmico](https://github.com/femogo/trading-algoritmico)

No se construyó para ganar dinero. Se construyó para **detectar el autoengaño**:
cuenta cuántas configuraciones has probado, calcula el Sharpe esperable por puro
azar y te lo dice en rojo en la cabecera del informe.

Ninguna estrategia del repositorio supera el umbral. El sistema lo dice. Eso es
el resultado.

`vectorbt` · `Optuna` · `Polars` · 169 tests

</td>
</tr>
<tr>
<td width="50%">

### 🎬 [Fábrica de vídeo narrado](https://github.com/femogo/fabrica-video-narrado)

De un texto en prosa a un vídeo montado: voz, imágenes generadas, subtítulos
sincronizados palabra a palabra. Once fases, cada una reanudable.

Los subtítulos muestran **el guion, no la transcripción**: Whisper sólo aporta el
*cuándo*. Un error de voz se oye pero nunca se escribe.

`XTTS v2` · `Whisper` · `SDXL` · `FFmpeg` · `React`

</td>
<td width="50%">

<a href="https://github.com/femogo/fabrica-video-narrado">
<img src="docs/capturas/video.png" alt="Panel del pipeline">
</a>

</td>
</tr>
<tr>
<td width="50%">

<a href="https://github.com/femogo/estudio-voz-ia">
<img src="docs/capturas/voz.png" alt="Clonación de voz">
</a>

</td>
<td width="50%">

### 🎙️ [Estudio de voz](https://github.com/femogo/estudio-voz-ia)

Clona una voz desde unas grabaciones y le hace leer un texto. O separa una
canción, pasa la voz por un modelo entrenado con la tuya y vuelve a mezclar.

Todos los modelos elegidos **permiten uso comercial**. Esa restricción descartó
a los tres candidatos que mejor sonaban.

`Chatterbox` · `RVC / Applio` · `Demucs` · `PyTorch`

</td>
</tr>
<tr>
<td width="50%">

### 🖼️ [Estudio de imagen y vídeo](https://github.com/femogo/estudio-imagen-video-ia)

ComfyUI es un editor de grafos. Esto es la aplicación que le pusimos encima:
escribes qué quieres ver y el grafo se construye solo. Crear, editar, animar.

**Cero dependencias**: backend con la librería estándar de Python, frontend en
JavaScript vanilla sin bundler.

`ComfyUI` · `SDXL` · `Wan 2.2` · `Ollama`

</td>
<td width="50%">

<a href="https://github.com/femogo/estudio-imagen-video-ia">
<img src="docs/capturas/imagen.png" alt="Galería de plantillas">
</a>

</td>
</tr>
<tr>
<td width="50%">

<a href="https://github.com/femogo/agentes-rag-debate">
<img src="docs/capturas/rag.png" alt="Debate Marx vs Smith">
</a>

</td>
<td width="50%">

### 🧠 [Agentes RAG](https://github.com/femogo/agentes-rag-debate)

Dos agentes, cada uno con su propio índice vectorial, debaten sin repetirse.
Marx recupera de *El Capital*; Smith, de *La Riqueza de las Naciones*.

Incluye la historia de cómo se **retiraron cuatro tandas de benchmarks** al
descubrir que el juez automático que los producía acertaba 3 de 6.

`ChromaDB` · `Ollama` · `SSE` · `FastAPI`

</td>
</tr>
</table>

---

## Y una herramienta para la propia IA

Los seis de arriba son cosas construidas **con** una IA. Este es lo contrario: una
herramienta construida **para** ella, sobre el problema que atraviesa los seis.

### 🔎 [ahorro-tokens](https://github.com/femogo/ahorro-tokens-marketplace)

Plugin de Claude Code que audita cuánto contexto se está comiendo un proyecto: el
coste en tokens de su `CLAUDE.md`, los servidores MCP conectados, y hasta tres
recortes concretos.

El plugin **no añade consumo permanente**: es un comando que se invoca, no una
skill autocargada. Entra en el contexto sólo cuando lo llamas — que es
exactamente lo que audita.

```
claude plugin marketplace add femogo/ahorro-tokens-marketplace
claude plugin install ahorro-tokens@ahorro-tokens-marketplace
```

`Claude Code` · `Bash` · `MIT`

---

## De qué va esto en realidad

De que dirigir bien a una IA es un trabajo, y tiene técnica.

Yo no sé escribir un vocoder, ni un walk-forward con purge y embargo, ni un grafo
de Web Audio. La IA sí. Lo que hice yo fue lo otro: decidir qué se construía,
poner las restricciones que no se negocian, y decir que no cuando lo que me
enseñaba funcionaba pero no servía.

Tres ejemplos, de los seis proyectos:

> **«Si al final no se puede cortar un clip, dibujar una nota y subir un fader,
> el proyecto ha fallado aunque la IA suene bien.»**
> La primera propuesta era un formulario con un botón. Eso convirtió un fin de
> semana en nueve fases, y el proyecto en algo que merece la pena enseñar.

> **«¿Qué licencia tiene?»**
> Cuatro palabras que tiraron el modelo de voz elegido —y los dos siguientes—.
> El código puede ser MIT y los pesos no serlo. Costó una sesión rehacerlo;
> preguntarlo antes habría costado un minuto.

> **«No los re-juzgues con otro juez automático.»**
> Cuando el juez que evaluaba el texto generado falló la calibración, el instinto
> de la IA fue anotar el problema y seguir. La instrucción fue retirar las
> conclusiones. Cuatro tandas de benchmarks a la basura, y es lo mejor que hay en
> ese repositorio.

Cada repo tiene su **[crónica narrada por la propia IA](https://github.com/femogo/estudio-musical-ia/blob/main/docs/COMO-SE-CONSTRUYO.md)**,
con lo que se equivocó y lo que hubo que tirar. Son la parte más interesante de
todo esto.

---

## El método

Nada sofisticado, pero es lo que evita que un proyecto de veinte sesiones se
desmorone. Cada repositorio lleva cuatro ficheros:

| Fichero | Para qué |
|---|---|
| `CLAUDE.md` | Las reglas que no se negocian. Se lee en cada sesión. Aquí van las restricciones de hardware, las decisiones cerradas y el «qué NO hacer». |
| `PLAN.md` | Las fases y sus criterios de terminado. Una fase acaba cuando **todos** sus puntos pasan de verdad, ejecutados y no supuestos. |
| `ESTADO.md` | Dónde estamos y cuál es la siguiente acción concreta. Si no coincide con el disco, se arregla antes de trabajar. |
| `BITACORA.md` | Qué se hizo, qué se **midió** y qué se aprendió, por sesión. Es lo que permite retomar sin releerlo todo. |

Y una regla que aparece en los seis: **lo que no se ha ejecutado, no se afirma**.
Si dice que genera dos minutos de audio en cuarenta segundos, es porque alguien
lo cronometró y el fichero existe en el disco.

---

## La máquina

```
Proxmox VE · Debian 13
└── LXC «ia-gpu» · 20 GB RAM · 6 núcleos · 250 GB
    ├── NVIDIA RTX 4060 · 8 GB VRAM  ← el techo de todo
    ├── Ollama          modelos de lenguaje locales
    ├── ComfyUI         imagen y vídeo
    └── 6 servicios systemd, arrancando con el contenedor
```

Los 8 GB son el personaje principal de las seis historias. No caben dos modelos a
la vez, así que todos los proyectos acaban teniendo lo mismo: una cola con un
solo worker, descarga explícita de VRAM entre fases, y una comprobación de
memoria **antes** de encolar que rechaza el trabajo con un mensaje útil en vez de
morir con un error de memoria.

Una restricción dura obliga a decidir. Con una tarjeta de 80 GB, la mitad de las
decisiones interesantes de estos repositorios no habrían existido.

---

## Qué sé hacer, según esto

Ni más ni menos que lo que se ve:

- **Llevar un proyecto de veinte sesiones sin que se desmorone**, con la
  documentación como memoria externa.
- **Poner restricciones que mejoran el diseño** en lugar de limitarlo: cero
  dependencias, un solo motor de mezcla, editar sin cargar otro modelo.
- **Distinguir «funciona» de «sirve»**, que es lo que la IA no hace sola. Tres de
  los seis proyectos tienen una fase entera dedicada a rehacer algo que ya
  funcionaba.
- **Exigir medidas en vez de adjetivos.** Cuatro modelos de vídeo comparados
  generando el mismo clip. Un bug de FFmpeg cazado midiendo el brillo de los
  fotogramas. Una interfaz declarada inservible porque medía 8.639 píxeles.
- **Saber cuándo un resultado no vale**, y retirarlo aunque sea tuyo.

Con más experiencia y mejores medios, esto escala. La restricción aquí no ha sido
la ambición: han sido 8 GB y las tardes libres.

---

## Contacto

Si estás montando algo con IA y esto te suena útil, escríbeme.

[GitHub](https://github.com/femogo)

---

<sub>Todo el código de estos repositorios lo escribió Claude (Anthropic).
Esta página también. Yo dirigí, medí, corregí y decidí qué se tiraba.</sub>
