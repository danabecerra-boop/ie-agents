# Lecciones operativas de IE CRI

El *relato* de cada incidente: qué pasó, cuándo y por qué. **La regla operativa está
en `SKILL.md`; esto es el detalle para no volver a tropezar**, y vive acá porque el job
carga `SKILL.md` completo en cada corrida: cada párrafo de más encarece todas las
corridas siguientes.

### Nadie se entera si el pipeline no corre: el vigía
El pipeline sí avisa cuando deja un borrador (`notificar.py` en cada compuerta de `pipeline.py`).
Pero **ese aviso lo manda el propio pipeline**: si la corrida muere antes de llegar ahí, no hay
quien avise. Así estuvo el sistema **cuatro días sin producir** (09→13 de octubre de 2026) sin un
solo mensaje — el error quedó en el log del planificador y el único síntoma era la ausencia de
artículos, que es justo lo que nadie mira todos los días.

**Los jobs se crean con `--deliver local`**, así que su respuesta final —el reporte de 15 líneas que
pide cada prompt— se guarda en disco y no llega a ningún lado. Por eso:

- **`scripts/vigia.py`** (job `ie-cri-vigia`, L-V 09:00, **sin modelo**): revisa corridas fallidas en
  las últimas 26 h, días sin piezas nuevas, radar vacío y fuentes caídas. Imprime **solo si hay
  problema** y avisa por el webhook. Patrón vigía: sin salida no manda mensaje, así que cuando llega
  un aviso significa algo.
- **`scripts/avisar.py`**: manda un texto libre a #ie-cri. Todo job tiene que cerrar con
  `bin/py scripts/avisar.py --prefijo 'IE CRI · <job>' "<reporte>"`, o su reporte se pierde.

Un job que falla en silencio es peor que no tener el job: se cree que está trabajando.

### El job dice «ok» y no produjo nada: la corrida que se pierde explorando
El 13-10-2026 una corrida de **37 minutos terminó en `ok` sin escribir una sola línea**. Lo que hizo:
reclamó **tres tareas** a la vez, nunca se decidió por ninguna, se fue a buscar ejemplos en artículos
vivos (volcó un post de 109 KB a JSON, escribió 30 scripts de inspección sueltos en `data/`), y quedó
releyendo el mismo archivo hasta que el **guardián de bucles de Hermes la cortó**:

```
Blocked read_file: this read-only call returned the same result 5 times.
```

El agente entonces **pidió ayuda** y cerró. El job quedó registrado como `ok`, porque la corrida no
falló: terminó. **Es la falla más difícil de ver de todas** — mirar solo las corridas `failed` no la
detecta.

Tres contramedidas, las tres puestas:
- **Una tarea, un reclamo.** Reclamar tres «por si acaso» es no decidir.
- **Prohibido explorar.** El sistema visual está en `prompts/sistema.md` y se lee una vez. No se va a
  buscar ejemplos al blog publicado ni al HTML de artículos vivos, y los temporales van a `tmp/`.
- **El vigía cruza «corrió» contra «dejó algo»:** si el productor corrió después de la última pieza y
  pasaron más de 3 horas, avisa. Sin eso, el silencio vuelve a parecer normal.

La causa de fondo es de tamaño: el prompt pesa **67.000 caracteres** porque el job carga la skill
completa, y la corrida llegó a **~150.000 tokens** con una compresión de contexto en el medio. Un
modelo al que se le reescribe la historia a mitad de camino pierde el hilo y se pone a divagar. **Si
vuelve a pasar, el arreglo es partir la producción en etapas** (investigar / redactar / verificar),
cada una como corrida aparte, en vez de pedirle siete pasos en una sola.

### La portada no puede ser siempre la misma foto
La plantilla de imagen **fijaba el sujeto** —«un empresario o empresaria latinoamericano de mediana
edad, con camisa clara y expresión seria, trabajando en una oficina moderna y luminosa con
escritorio, documentos y una computadora portátil abierta»— así que el tema cambiaba y la escena no:
**todas las portadas del blog salieron siendo la misma foto**. Dana lo vio en «Lo más reciente»:
tres artículos distintos, tres veces el mismo hombre barbudo frente a una laptop. Medido con huella
perceptual, distancias de 0,25 a 0,35 entre todas: no eran idénticas, eran variaciones del mismo
arquetipo, que a la vista es lo mismo.

**El sujeto no se prescribe: se deriva del tema.** Ahora `imagen.py` recibe `--escena` (qué se ve,
leído del artículo) y arma el prompt con tres cosas: la plantilla obligatoria de la owner, las
reglas de estilo (hiperrealista, sin caricaturas, sin texto ni logos) y las **reglas de variedad**
—cinco enfoques posibles: una persona trabajando; dos personas revisando algo juntas; solo las manos
y el objeto; el lugar sin nadie; un detalle del objeto— variando también quién aparece y el lugar.

Además `data/imagenes_usadas.json` guarda las escenas ya publicadas y el prompt las **nombra como
prohibidas**. Un «no te repitas» genérico no alcanza: el modelo necesita saber qué no repetir.

**Sin `--escena` el script avisa** («esta portada puede parecerse a las anteriores») pero no falla:
generar una imagen genérica es mejor que no tener portada.

### El cliente de WordPress no lanza excepciones: hay que mirar el código
`WordPress._req` y `get_post` **nunca levantan excepción**: devuelven una tupla `(codigo, cuerpo)`, y
`_req` ya antepone `/wp-json/wp/v2` a la ruta. Dos formas de romperse en silencio, ambas vividas:

- Envolver la llamada en `try/except` **no protege nada**: el 404 no se levanta, así que el `except`
  nunca corre y el script informa «✓ actualizado» sin haber cambiado un solo campo. Pasó el
  13-10-2026 al cambiar la palabra clave del borrador 231184: el script dijo que había actualizado
  el slug, el título y el cuerpo, y en WordPress no había cambiado nada.
- Pasar la ruta completa (`/wp-json/wp/v2/posts/231184`) la duplica → 404 silencioso. Va `/posts/231184`.

**Regla: comprobar el código, y releer después.** Un `200` en la respuesta no prueba el cambio; la
prueba es volver a leer el campo desde el sitio y compararlo. Todo script que escriba en WordPress
tiene que terminar releyendo.

### El artículo NO cabe en una sola respuesta del modelo
Un borrador pesa entre 25.000 y 38.000 caracteres. Si el productor lo escribe de una sola vez, el
modelo **se corta a la mitad** y la corrida muere sin guardar nada:

```
Job 'ie-cri-producir' failed: The model's reply was cut off before it finished
(it hit its output length limit). Nothing was changed.
```

Pasó el 13-10-2026 y costó cuatro días sin artículos producidos, porque el error se ve recién en el
log del planificador: el job simplemente no deja borrador y nada avisa a Dana.

**Regla: escribir el borrador en tandas.** Primero el esqueleto del JSON con los primeros dos bloques,
y después dos o tres secciones por llamada, verificando que el archivo siga siendo JSON válido después
de cada una. Lo mismo vale para `task_XXX_verificacion.json`, que también pasa los 20.000 caracteres.

### Concurrencia: dos productores pueden escribir el mismo artículo
El planificador **recupera corridas perdidas** (`cron.catch_up_missed: true`), así que un job puede
arrancar a cualquier hora del día, no solo en su horario. Combinado con una corrida manual, eso
produce **dos borradores del mismo tema** en WordPress (vistos: posts 231182 y 231184, misma tarea
`cri-cola1-003`, 9 minutos de diferencia) — que después compiten entre sí en Google: canibalización.

**Regla: reclamar la tarea antes de escribirla.** `scripts/reclamar.py --ver <task_id>` devuelve 0 si
quedó reclamada por este proceso y 1 si ya la tiene otro; el productor debe elegir la siguiente del
plan. El reclamo vive en `data/reclamos/<task_id>.json` y **vence solo a las 6 horas**, para que un
productor que murió a mitad de camino no condele la tarea para siempre. Se libera con `--liberar`.

Marcar la tarea como hecha *después* de publicar no alcanza: entre que dos productores eligen la
misma tarea y el primero publica pasan 10-15 minutos, y en esa ventana el segundo también la elige.

### La palabra clave se elige con datos, no por lo que suena bien
`condonación de cargas sociales` suena más correcto —es el término que usa la CCSS— pero en Costa
Rica **no tiene volumen de búsqueda**. Lo que la gente escribe es `condonación de deudas CCSS`
(10/mes, y 30/mes la variante con año). Escribir 2.500 palabras detrás de una frase que nadie busca
es trabajo perdido, y no se nota hasta meses después.

**Antes de escribir, validar la frase**: Ahrefs (por el MCP, 484 unidades por consulta de términos)
para el volumen, y GSC (`scripts/gsc.py --consulta <texto>`) para ver si el blog ya rankea por algo
parecido. Si Ahrefs no devuelve la frase, la frase no existe para el buscador.

### El peso de la fuente NO es el impacto en el negocio
Una consulta pública de Hacienda pesa 10/10 como fuente y **no cambia ninguna obligación**: es un
borrador que quizá nunca salga. Una condonación de la CCSS pesa 9/10 y es plata que el lector puede
ahorrar con fecha límite. Ordenar por peso ponía las consultas públicas por encima de la condonación
—el peor orden posible—. Ahora la urgencia de la Cola 1 sale de un puntaje de **impacto**: suma si
caduca (`con_plazo`) y si toca el bolsillo (condonación, multas, intereses, salarios, impuestos), y
**resta 4 si es proyecto o consulta** porque todavía no obliga a nadie.

### El radar es diario; el plan tiene que serlo también
El radar corre L-V 07:00 y escribe `data/radar_latest.json`, pero el plan se regeneraba **solo los
lunes**. Medido: de 5 novedades frescas del radar, **0 habían llegado al plan**. Una norma detectada
un martes esperaba una semana, y las que tienen plazo se enfriaban. `ie-cri-plan` ahora es **L-V
07:30**, media hora después del radar: **07:00 radar → 07:30 plan → 08:00 producir**.

### Despliegue en el VPS
`deploy/DEPLOY.md` (guía completa) y `deploy/bootstrap.sh` (idempotente). El pipeline es **Python
stdlib puro**: no hay nada que instalar con `pip`. Solo necesita `curl`, `openssl`, `git` y Hermes.

**Antes de migrar, correr `bin/py scripts/pre_vuelo.py`.** Verifica lo que rompe una migración y no
se nota hasta que falla allá: que ningún script importe algo que haya que instalar con `pip`, que no
queden rutas de Windows clavadas, que el kit de despliegue esté completo y que los **6** jobs estén
definidos. Tiene que terminar en «PAQUETE LISTO PARA MIGRAR».

Trampas que costaron tiempo y que hay que respetar al portar:

- **`bin/py` existe porque `python` y `python3` no son lo mismo en cada sistema.** Linux suele traer
  solo `python3`; Windows solo `python`. Los prompts invocan `bin/py` y no el binario directo.
  **Y no alcanza con `command -v`**: en Windows `python3` existe como alias falso de la Microsoft
  Store —está en el PATH y falla al ejecutarse—, así que hay que **probarlo** (`-c "import sys"`).
- **Nunca `source` del `.env`.** Las Application Passwords de WordPress vienen como 6 grupos de 4
  caracteres **separados por espacios**: `source` intenta ejecutar el segundo grupo como comando y
  el script muere con «command not found». Se lee clave por clave con `sed`.
- **No exportar `IE_CRI_HOME` desde el shell.** En Windows/MSYS `pwd` devuelve `/c/Users/...` y el
  Python nativo no traduce esa ruta. Cada script resuelve su ruta desde su propio archivo, que es
  más confiable. La variable es solo una anulación manual, y en Linux sí sirve.
- **Los horarios se mueven con la zona del host.** Al migrar hay que fijar la zona
  (`timedatectl set-timezone`) **y revisar cada `Next run`** con `hermes cron list`. Es el error más
  silencioso del despliegue: nada se toca y todo cambia de hora.
- **No dejar los jobs activos en los dos lados.** PC y VPS corriendo el mismo cron producen dos
  borradores del mismo tema. Al migrar, `hermes cron pause <job_id>` en la PC.
- **`MCP_IE_CRI_*` ya no es un requisito.** El `bootstrap.sh` viejo lo exigía por error: el pipeline
  entra por REST y las abilities se ejecutan por REST con la Application Password.

