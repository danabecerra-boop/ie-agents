---
name: ie-cri-blog
description: "Produce content for IE CRI blog (Costa Rica). Runs the autonomous 5-station pipeline (radar, selección, producción, QA, publicación) for blog.alegra.com/costa-rica, with the CR visual system, TRIBU-CR nomenclature and verified 2026 figures."
version: 2.0.0
author: Dana Becerra · Content Manager, Alegra
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [alegra, ie-cri, costa-rica, blog, wordpress, contenido, seo, aeo, autonomo, tribu-cr]
    related_skills: [ie-estrategia-editorial, alegra-seo-aeo, alegra-base, alegra-core-features-intelligence, alegra-insights-usuarios]
---

# IE CRI — Pipeline autónomo de contenido

Producción editorial autónoma para **`blog.alegra.com/costa-rica`** (blog Inteligencia Empresarial,
Alegra Costa Rica). Define las 5 estaciones, los prompts, las reglas editoriales CR y las
no-negociables del pipeline.

Owner: Dana Becerra · Canal: **#ie-cri** (Google Chat) · Alcance: **solo Costa Rica**.

---

## 0. Invariantes

1. **Publicar es una decisión CONDICIONADA, no automática.** Se llega a `publish` solo si pasaron
   las **tres compuertas** (QA sin críticos, ninguna cifra sin fuente, verificación semántica
   CONFIRMADA en todo) **y** el semáforo está dentro del umbral `IE_CRI_AUTOPUBLICAR_HASTA` del
   `.env`. Cualquier otra combinación queda como `draft`. El umbral es el interruptor:
   `NUNCA` apaga la autopublicación y vuelve todo a borrador, sin tocar código.
   **Decisión de Dana (14-10-2026):** quería las piezas publicadas, no en borrador. Las compuertas
   no se relajan — lo que cambia es quién aprueba cuando el control ya pasó.
2. **NUNCA** auto-aprobar un semáforo 🔴 ROJO: se notifica y se detiene.
3. **NUNCA** mezclar terminología de otros países (DIAN, SAT, DGII, SUNAT, AEAT).
4. **NUNCA** "pyme/pymes" como sustantivo en el cuerpo.
5. **NUNCA** escribir el prefijo **"D-"** en un formulario TRIBU-CR (ni "D-150").
6. **NUNCA** publicar tabla de desglose por rubro de las cargas patronales.
7. **SIEMPRE** verificar cifras contra `data/regulatory-facts.md`.
8. **SIEMPRE** respetar anti-canibalización contra el sitemap.
9. **SIEMPRE** generar y subir la **imagen destacada**.
10. **NUNCA** una referencia a un **año** en el slug (wrapper CSS ni URL del post). Los números de
    formulario sí van. Excepción: `salario-minimo-<año>`.
11. De cada skill de Alegra se usa **solo la información de Costa Rica**.

### Decisión de autonomía (resuelta)

**No existe gate humano previo a la redacción.** El agente genera el brief SEO **y** el borrador en
una sola corrida; nadie espera aprobación intermedia. El humano aprueba una sola vez, al final,
viendo el `draft` en WordPress. Cualquier workflow que incluya "esperar sign-off antes de redactar"
queda **anulado**.

---

## 1. Archivos y estado

Directorio de trabajo: **`$IE_CRI_HOME`** (por defecto `~/ie-cri`).

```
$IE_CRI_HOME/
├── .env
├── prompts/
│   ├── sistema.md          # PROMPT MAESTRO v3 — se antepone a TODA generación
│   ├── radar.md            # criterios de priorización
│   └── qa.md               # criterio del checklist (el cálculo lo hace qa.py)
├── data/
│   ├── fuentes.yaml        # fuentes del radar CR
│   ├── regulatory-facts.md # ⭐ fuente de verdad fiscal/laboral CR
│   ├── productos_cr.json   # ⭐ landings que Alegra tiene REALMENTE en CR
│   ├── keywords_cr.json    # gaps de keyword medidos con Ahrefs
│   ├── taxonomias.json     # categorías y tags reales del blog (con IDs)
│   ├── radar_latest.json   # salida Estación 1
│   ├── plan_editorial.json # salida Estación 2
│   ├── drafts/             # salida Estación 3 (+ *_qa.json de la 4)
│   ├── articulos_actuales/ # copia del artículo vivo, para actualizaciones
│   └── estado.json         # registro de publicaciones
└── scripts/
    ├── pipeline.py         # ⭐ ORQUESTADOR — encadena las estaciones
    ├── decidir.py          # Estación 2: qué crear / actualizar / redirigir
    ├── cerrar_draft.py     # remates: bloque related + schema FAQPage
    ├── qa.py               # Estación 4: 20 críticos + 13 importantes
    ├── wp_publish.py       # Estación 5: WordPress + Rank Math completo
    ├── verificar.py        # verificación independiente contra WordPress
    └── notificar.py        # aviso a #ie-cri
```

### Cómo se corre

```bash
python3 scripts/pipeline.py --estado              # resumen del pipeline
python3 scripts/pipeline.py --decidir             # Estación 2
python3 scripts/pipeline.py --tarea task_001      # Estaciones 4 y 5 completas
python3 scripts/pipeline.py --tarea X --sin-publicar
python3 scripts/verificar.py --post 231158 --draft task_001
```

`pipeline.py` para en seco si el QA da **ROJO** y avisa por #ie-cri. Nunca publica algo que no
pasó el control.

### La verificación se hace CON RETARDO

En este sitio una escritura puede leerse correcta al instante y ser revertida ~15-45 s después
(el autoguardado del editor de WordPress abierto sobreescribe lo escrito por API). Por eso
`pipeline.py` **espera y verifica después** (`--espera`, 45 s por defecto). Verificar en el acto
no prueba nada.

**Antes de escribir en un post, cerrar su pestaña del editor.**

Formato de log: `[TIMESTAMP] [NIVEL] [ESTACIÓN] mensaje`.

---

## 2. Las 5 estaciones

### Estación 1 — Radar
Recorre `data/fuentes.yaml` (RSS o scraping), filtra novedades de las últimas **48 h** (lunes) o
**72 h** (jueves), descarta ruido según `prompts/radar.md` y escribe `data/radar_latest.json` con
`{fuente, titulo, url, fecha, contenido_corto, peso, es_normativa}`. Anexa a
`data/radar_history.jsonl`. Si una fuente falla, se registra y se continúa.

### Estación 2 — Selección (radar triple)
Construye 3 colas y las prioriza con §3:
- **Cola 1 Normativa** — novedades del radar por urgencia.
- **Cola 2 Actualización** — (a) artículos con caída ≥ 3 posiciones; (b) artículos que mencionen
  conceptos gatillados por la Cola 1; **(c) artículos con nomenclatura ATV o prefijo "D-"**.
- **Cola 3 Gaps** — keywords CR sin artículo + queries de GSC con impresiones sin top 10.

Salida: `data/plan_editorial.json` con 1-3 tareas. Capacidad: **máx. 6 piezas/semana**.

### Estación 3 — Producción
Carga `prompts/sistema.md` **completo** y antepone las skills en el orden de §5.
Genera el borrador con **todo** el HTML del estándar: wrapper CSS + componentes + FAQs + schema.
- `nuevo_articulo` → genera desde el brief.
- `actualizar` → lee el artículo actual y actualiza cifras, formularios y enlaces; preserva el slug
  salvo cambio de keyword.

Salida: `data/drafts/task_XXX.json` (formato JSON de §9 del PROMPT MAESTRO).

### Estación 4 — QA
`scripts/qa.py`, disparado por `pipeline.py`. Automatiza **20 pruebas críticas y 13 importantes**
(ver `prompts/qa.md`). El semáforo lo **calcula el código**, no lo declara el productor: el LLM se
autoevalúa de más y ya pasó (declaró VERDE con dos ítems importantes fallando).

- 🔴 crítico falla → **NO publica**, notifica y para.
- 🟡 importante falla → publica draft con el aviso.
- 🟢 todo limpio → publica draft.

Antes del QA, `scripts/cerrar_draft.py` aplica los dos remates que el productor suele olvidar:
el bloque `related` de interlinks y el schema FAQPage.

Salida: `data/drafts/task_XXX_qa.json`.

### Estación 5 — Publicación
`scripts/wp_publish.py`, disparado por `pipeline.py`.

1. **Genera la imagen destacada** por el **Gateway de IA de Alegra** con
   `bin/py scripts/imagen.py --tema "<tema real del artículo>" --escena "<qué se ve>" --salida data/img-<slug>.png`.
   El script **arma el prompt obligatorio solo** (plantilla de §8.1), así que la regla se cumple
   por construcción en vez de depender de que alguien se acuerde. `--comprobar` verifica la
   configuración. **La llave ya está resuelta**: el agente habla con el mismo gateway para sus
   modelos, así que vive en `custom_providers` del `config.yaml` de Hermes y `scripts/imagen.py`
   la lee de ahí como respaldo. Orden de búsqueda: **`.env` del proyecto** (portable, es el que
   viaja al VPS) → variable de entorno → `config.yaml` de Hermes. En el VPS hay que ponerla en el
   `.env`, porque ese respaldo no existe allá.
   El gateway da 3:2 (1536×1024) y el script **recorta al centro a 16:9 y reduce a 1024×576** en
   Python puro, sin Pillow, para que corra en el VPS. Recorte, no estirado: estirar deforma a las
   personas. **Mírala antes de subirla** — subir sin mirar fue el error que dejó una imagen de
   estilo ilustración en el artículo de incapacidades; si no pasa, se corrige editándola
   (`--editar-de … --cambio …`), no generando otra desde cero.
2. **Sube la imagen** a `/wp/v2/media` y asigna el **alt con la keyword**.
3. Crea el post con el estado que decida el pipeline: **`draft`** por defecto, **`publish`** solo
   si pasaron las tres compuertas y el semáforo está dentro de `IE_CRI_AUTOPUBLICAR_HASTA`.
4. **Lee de vuelta**: status, slug y `featured_media`.
5. **Escribe Rank Math completo** por su propia ruta (`/rankmath/v1/updateMeta`): título SEO,
   meta descripción, focus keyword, robots, OG, Twitter, canonical, breadcrumb y el **schema
   dual** (BlogPosting primario + FAQPage). Nada queda para pegado manual.
6. Re-sincroniza el extracto con la meta descripción.
7. Registra en `data/estado.json`.
8. **Espera 45 s y verifica de verdad** (`scripts/verificar.py`) — una escritura puede revertirse.
9. Notifica a #ie-cri.

### Estación 6 — Verificación de HECHOS
`scripts/hechos.py`, disparado por `pipeline.py` **antes** de publicar.

`qa.py` valida la **forma** (keyword, voz, orden de cierre, enlaces). Esto valida el **dato**, que
es otra cosa: un artículo puede pasar 23/23 en verde con una cifra inventada.

Extrae del artículo toda afirmación comprobable —porcentajes, montos en ₡, decretos, leyes,
artículos y factores— y la busca en los archivos que son fuente de verdad:
`data/regulatory-facts.md`, `data/fuentes.yaml` y `data/investigacion/<tema>.md`. Lo que no
aparece, se marca. **Compuerta**: una sola afirmación sin respaldo **detiene la publicación** y
avisa a #ie-cri. La única salida es autorizarla con `excepcion_hechos` y su motivo.

Reglas aprendidas al construirlo, porque cada una producía falsas alarmas y un verificador que
grita en falso termina ignorándose:

- **Exigir dígito detrás de «Decreto»/«Ley»/«Resolución».** Si no, captura la prosa («el decreto
  contempla», «el decreto antes») y el informe se llena de basura.
- **Unificar el separador decimal y de miles** (`26,83 %` = `26.83%`; `₡462.200` = `₡462 200`).
- **Quitar «N.°»/«N°»/«No.»** para que «Decreto N.° 45303» empareje con «Decreto 45303».
- **Singularizar** los términos legales: el artículo dice «artículos 79 y 236» y la fuente
  «artículo 79».
- **Separar los cierres de bloque (`</td>`, `</p>`, `<br>`) con un marcador** antes de quitar las
  etiquetas. Sin eso las celdas de una tabla quedan pegadas y el encabezado «2026» se reporta
  como la cifra «2026 %», que no existe en ninguna parte.

**La consecuencia más importante**: lo que este verificador destapa no es que una cifra esté mal,
sino que **no se puede comprobar**. Su primera corrida sobre el artículo de salario mínimo reveló
44 de 69 afirmaciones sin fuente en los archivos del proyecto. Para cerrarlo, cada artículo debe
`data/investigacion/` con **todas** las cifras que usa y la URL oficial de cada
una; y el artículo se escribe **desde** ese archivo, no al revés.

### Estación 6b — Verificación semántica (adversaria, la hace el agente)
`prompts/verificacion-hechos.md`. Corre **después** de `hechos.py` y **antes** de publicar, y la
produce el agente, no un script: necesita criterio y salir a la web.

Cubre lo que la capa determinista no puede ver: **la cifra correcta con la conclusión equivocada**
—el caso real de «la CCSS paga el otro 50 %», donde el 50 % estaba bien y la lectura estaba mal—.
Ningún control por substring detecta eso.

La regla que la gobierna: **verificar es refutar.** El verificador no confirma, intenta tumbar; y
**nunca es quien escribió el artículo**. «No encontré nada en contra» no es «está confirmado»: es
`NO_VERIFICABLE`, y también detiene la publicación. Escribe
`data/drafts/<tarea>_verificacion.json` con un veredicto por afirmación —`CONFIRMADO`, `MATIZADO`,
`CONTRADICHO`, `NO_VERIFICABLE`— y la cita textual con su URL. **Solo `CONFIRMADO` publica.**

**Compuerta 3**: si ese archivo no existe, el pipeline **no publica**. El corte entre lo
determinista y lo semántico es explícito con `pipeline.py --tarea X --hasta-qa`: corre cerrar + QA
+ hechos, se detiene y le dice al agente qué falta. Después, `pipeline.py --tarea X` publica.

**Toda afirmación confirmada se agrega al archivo de investigación** con su URL: el artículo
siguiente sobre el mismo tema nace con fuente y la verificación se vuelve más barata cada vez.

#### Primera corrida real (2026-10-08) — y lo que encontró

Se estrenó sobre el refresh de `pago-de-liquidacion-costa-rica`: **24 afirmaciones, 24 CONFIRMADO,
las 24 con fuente_url y cita textual.** La capa determinista, por su lado: 22 afirmaciones, 22 con
respaldo, 0 sin respaldo. La compuerta deja pasar lo bueno y **eso también hay que medirlo**: una
compuerta que nunca deja pasar nada no es una compuerta, es un muro.

Pero el valor real no salió del borrador nuevo: salió del artículo **ya publicado**, donde el
verificador encontró **siete problemas de dato** que llevaban meses en vivo. Los tres peores:

| En el artículo vivo | Qué pasaba |
|---|---|
| «el MTSS y la Sala Segunda aceptan hasta 6 a 8 días hábiles» | No existe un voto de la Sala Segunda que fije ese plazo. Se atribuía a una fuente judicial una cifra sin respaldo. |
| «el trabajador tiene hasta 3 años para reclamar» | **Contradicho**: la prescripción de los derechos laborales es de **un año** (art. 602 CT). |
| Tabla de multas «por tamaño de empresa» (₡506.000–₡120.152.000) | No verificable contra el art. 398. Se reemplazó por el rango real (1–23 salarios base). |

Más: el porcentaje del FCL, el «factor oficial 30,42» presentado como norma, el aguinaldo exento, y
una mención a **Alegra Nómina** —producto que **no existe en Costa Rica**—. Y el artículo usaba
**voseo** («si tenés un negocio… debés saber»), que la línea editorial prohíbe.

**La lección**: el contenido que más necesita verificación es el que **ya está publicado**. Un
artículo vivo con una cifra falsa hace daño todos los días y nadie lo revisa porque «ya está
hecho». Verificar solo lo nuevo deja el pasivo intacto.

**⚠️ Formato de números: las comas y los puntos conviven.** `regulatory-facts.md` escribe
`₡462.200` (formato CR) y los artículos vivos escriben `₡506,000` (anglosajón). Cualquier
comparación tiene que normalizar los dos, o reporta como «no encontrado» algo que sí está — el
verificador se equivoca y la cifra mala sobrevive.

### GSC: NO estaba «sin conectar» — estaba mal diagnosticado

Durante toda la sesión se dijo que «GSC no está conectado» porque Rank Math devolvía
`connected: false` y Ahrefs `No GSC data available`. **Eso solo probaba que ninguno de los dos
tenía activada SU integración.** El acceso directo a la API existía desde antes:

- **Service account** `gsc-ga4-joan-bocanegra@seo-growth-automations-claude.iam.gserviceaccount.com`
  (el mismo JSON que GA4, `~/ga4-credentials.json`), con permiso `siteRestrictedUser` sobre
  `blog.alegra.com`, `sc-domain:alegra.com` y `sc-domain:siemprealdia.co`.
- La **Search Console API ya estaba habilitada**. No hubo que habilitar nada ni cambiar permisos.
- `scripts/gsc.py` la consume **sin OAuth interactivo y sin navegador**, firmando el JWT con
  `openssl` (no hacen falta `google-auth` ni `cryptography`) — o sea, sirve tal cual en el VPS.
- El token se cachea en `data/.gsc_token.json` hasta que expira.

**Lección de método**: «una herramienta dice que no hay datos» ≠ «no hay datos». Antes de declarar
un bloqueo, comprobar la fuente directa.

#### Lo que revelaron los datos (28 días, /costa-rica/)

| | Impresiones | Clics | CTR |
|---|---|---|---|
| URLs canónicas | 485.490 | 3.602 | **0,74 %** |
| URLs **con ancla** | 189.398 | 9 | **0,00 %** |
| **Total** | **674.888** | **3.611** | **0,54 %** |

Dos hallazgos que cambian la estrategia:

1. **El 28 % de las impresiones viene de URLs con ancla** (`#Preguntas_frecuentes...`,
   `#Tabla_de_salarios...`) y produce el 0,25 % de los clics. GSC devuelve la misma página una vez
   por ancla: **sin agrupar por URL canónica, cualquier informe de páginas suma mal.** El script
   agrupa y reporta las anclas aparte.
2. **El problema del blog no es producir más: es convertir las ~675.000 impresiones que ya tiene.**
   Todas las páginas principales están en posición 4-7 con CTR de 0,1-2,4 %. Casos extremos:
   `analisis-vertical-y-horizontal` con **48.755 impresiones en posición 1,8 y 0,10 % de CTR**, y
   `pasivos-corriente-y-no-corriente` con 22.570 impresiones en posición 4,1 y 0,19 %.

**Consecuencia para la priorización**: la Cola 2 (actualizar lo que ya rankea) vale mucho más que
la Cola 3 (artículos nuevos), y hasta ahora el plan las trataba como comparables.

#### Y casi todas las caídas son la misma cosa

En el período comparado, prácticamente **todas** las páginas perdieron clics con el mismo patrón:
**bajaron las impresiones, no el CTR, y la posición casi no se movió** (p. ej. salario mínimo:
pos 5,7→5,7, impresiones −12.686). Cuando todas las páginas caen a la vez sin moverse de posición,
el sospechoso no es el contenido de cada artículo: es un cambio en la SERP que se lleva las
impresiones. `declives()` ahora **distingue «perdió visibilidad» de «bajó el CTR»** en el informe,
porque son dos diagnósticos opuestos — y uno pide reescribir el título mientras el otro pide pelear
por posición.

Esa distinción quedó como **hipótesis**, no como conclusión: para confirmarla hay que mirar las
consultas de esas páginas y ver si perdieron consultas o solo impresiones por consulta.

### Cola 1 — novedades normativas (el radar, por fin conectado)

`decidir.py → cola1_normativa()`. Convierte las novedades del radar en tareas del plan.

**Sin esto el radar escribe `data/radar_latest.json` y nadie lo lee**: detecta la novedad, la deja
en un archivo y no pasa nada. Cubrir novedades era el objetivo declarado y no estaba conectado —
un flujo que produce un archivo que ningún consumidor lee no es un flujo, es un registro.

- Filtra `es_normativa` con peso ≥ 5 (una novedad de prensa vale menos que una de Hacienda).
- **Decide la acción:** si ya existe un artículo del blog del tema → `ACTUALIZAR`; si no → `CREAR`.
  Actualizar lo que ya rankea es además lo que pide el dato de GSC.
- **Urgencia por peso de la fuente:** ≥ 9 → `URGENTE`; 5-8 → `ALTA`. No es una corazonada.
- **Marca los plazos** (`con_plazo`): si la novedad menciona un vencimiento, la tarea avisa que hay
  que **verificar la fecha en la fuente oficial** antes de publicar. No se inventa la fecha.
- **Va PRIMERO en el orden** (peso `-2` en `cola_r`, antes de la Cola 0): una novedad normativa
  tiene ventana de vigencia y pierde valor al envejecer, mientras que una instrucción de SEO
  espera. Las dos importan; la que caduca va antes.

**⚠️ El emparejamiento por palabras es peligroso y hay que afinarlo.** Buscar si ya existe un
artículo del tema comparando palabras del título contra los slugs produce falsos positivos: la
novedad «impuesto de 15 % por ganancias» emparejó con `control-de-cuentas-por-pagar` solo por
«pagar». Eso convierte un artículo nuevo en una actualización **del artículo equivocado**, que es
peor que no emparejar. Regla: exigir **3 coincidencias, o 2 si una es un término específico
(≥ 7 letras)**.

**⚠️ Los slugs se generan transliterando primero.** Quitar todo lo que no sea `[a-z0-9]` convierte
«pública» en «p-blica». Hay que normalizar los acentos a ASCII antes de slugificar.

### Cola 0 — el plan de paretos del equipo de SEO

El equipo de SEO de Alegra entrega periódicamente un Excel —el **plan de paretos**— con las URLs
del blog que hay que abordar para recuperar contenido que está cayendo. **Es una instrucción del
equipo, no una sugerencia**, y entra al pipeline con la prioridad más alta.

**Cómo encaja sin desarmar nada.** El contrato entre estaciones es `data/plan_editorial.json`:
producción, QA, hechos, verificación y publicación leen ese archivo y no saben de dónde salió la
tarea. Así que el Excel es **un origen de tareas más**:

```
data/paretos/*.xlsx ──▶ scripts/paretos.py ──▶ data/plan_paretos.json
                                                      │
                                          decidir.py fusiona como Cola 0
                                                      ▼
                                          data/plan_editorial.json
                                                      │
                        (el resto de las estaciones no cambia: siguen leyendo el plan)
```

**Se suelta el archivo en `data/paretos/` y ya.** El job `ie-cri-plan` del lunes corre
`paretos.py` y toma el más reciente. Ver `data/paretos/LEEME.md`.

Lo que hay que respetar al tocar esto:

- **La prioridad del equipo manda.** `CRÍTICA` de SEO → `URGENTE` en el pipeline, y la Cola 0 se
  ordena **antes** que normativa, actualización y gaps (peso `-1` en `cola_r`).
- **El brief del equipo es una ENTRADA, no una orden que pise la línea editorial.** Se adjunta a
  la tarea y el productor lo respeta, pero el QA del pipeline sigue mandando: voz «Usted», keyword
  exacta en los 6 lugares, fuentes al final. Si el title propuesto por SEO rompe las reglas, gana
  la regla y se resuelve — no se publica algo que rompa la línea editorial.
- **Nada salta las compuertas.** Las tareas del Excel recorren el mismo camino: borrador → QA →
  hechos → verificación semántica → estado final. **No hay vía rápida por venir de SEO**: ninguna
  pieza se salta una compuerta por estar en el plan de paretos, y el umbral de autopublicación se
  aplica igual a todas.
- **Se lee por nombre de columna, nunca por posición.** Los equipos renombran pestañas y cada país
  cambia columnas; un lector que dependa del orden se rompe al primer archivo nuevo. Y las
  pestañas se buscan por nombre aproximado, sin tildes ni mayúsculas.
- **Un archivo incompleto no tumba la corrida**: si falta una pestaña, se sigue con las demás y se
  reporta.
- **Todo queda auditable**: la tarea guarda prioridad, urgencia, owner, timing, contexto y archivo
  de origen. Cuando alguien pregunte por qué se tocó una URL, la respuesta está en el plan.

**El workbook no es solo una lista de URLs, y cada país trae el suyo.** El de Costa Rica y el de
Colombia **no comparten ninguna pestaña** (9 vs 7): se detecta la estructura por los nombres de las
pestañas y se leen por **NOMBRE DE COLUMNA**, nunca por posición. Los equipos renombran y cada país
cambia de columnas; un lector que dependa del orden se rompe al primer archivo nuevo.

El de **Costa Rica** (`Plan-operativo-contenido-Costa-Rica-h2-*.xlsx`) trae 9 pestañas, y las que
importan son:

| Pestaña | Qué aporta |
|---|---|
| `Decision_editorial_H2_2026` | **El backlog ordenado**: `Orden de ejecución`, `Rol editorial`, `Mecanismo`, métricas |
| `Evergreen_defensa` | Acción de defensa y, sobre todo, **`Qué NO tocar`** |
| `Calendario_temporal` | Ventanas estacionales con `Fecha límite real` — **solo contexto, ver abajo** |
| `Canibalizacion` | URLs que se pelean la misma query → tareas de **`CONSOLIDAR`**, no de escribir |
| `Interlinking blog` | Enlaces internos con anchor sugerido |
| `Interlink-producto` | Puentes blog → landing, con el copy del CTA |
| `Datos GSC_GA4_priorizacion` | Métricas y el flag `Pareto 80` |

**El orden lo pone el equipo: no se recalcula.** `Orden de ejecución` se traduce a urgencia por
bandas (primer tercio → `URGENTE`, segundo → `ALTA`, resto → `MEDIA`) y nada más. Si SEO puso una
URL primera, es primera.

**⚠️ Las fechas del `Calendario_temporal` NO son vencimientos.** La columna se llama «Fecha límite
real» y trae fechas ya pasadas (junio y julio de 2026 sobre un archivo que hoy es de octubre),
pero **el equipo aclaró que no hay que considerarlas**: es **backlog que quedó pendiente de
ejecutar, no trabajo atrasado**. Por eso:

- Se leen y se guardan como **contexto** (`fecha_limite`, con `fecha_limite_es_vencimiento: False`).
- **Jamás entran en el cálculo de urgencia**, que sale del orden y de nada más.
- En el informe se etiquetan **«Ventana de referencia del plan original (no vinculante)»**.
- No se debe marcar ninguna tarea como vencida ni reportar el plan como atrasado por esas fechas.

Un plan que se lee como «atrasado» cuando en realidad es «pendiente» lleva a producir con prisa
lo que hay que producir con cuidado.

**`Qué NO tocar` es el campo más importante del anexo.** Sin él, un refresh agresivo tumba justo lo
que el equipo quiere proteger: una URL en posición 6 con 53.000 impresiones se empuja, no se
reconstruye. Viaja en la tarea y en las razones del plan para que el productor lo vea.

**Los enlaces y puentes del equipo se adjuntan a la tarea de su URL** (`enlaces_a_insertar`), no
como tareas sueltas: cuando se toca esa URL, se aplican. Así el refresh los inserta en el mismo
paso en vez de dejar trabajo huérfano.

**La canibalización es otra cosa.** No se resuelve escribiendo: se resuelve **decidiendo cuál URL
se queda**. Entra al plan con `accion: CONSOLIDAR` y `urgencia: URGENTE`, con la URL primaria, la
secundaria y la decisión del equipo.

### Que se entere si el pipeline no corre
El pipeline avisa cuando deja un borrador, pero **si la corrida muere antes no avisa nadie**.
Por eso existen `scripts/vigia.py` (job `ie-cri-vigia`, L-V 09:00, **sin modelo**) y
`scripts/avisar.py`. **Todo job cierra con**
`bin/py scripts/avisar.py --prefijo 'IE CRI · <job>' "<reporte>"`.
Un job que falla en silencio es peor que no tener el job: se cree que está trabajando.
### La corrida que se pierde explorando
Un job puede terminar en `ok` **sin haber producido nada** (y mirar solo las corridas
`failed` no lo detecta). El productor tiene que: **reclamar UNA sola tarea**, no ir a buscar
ejemplos al blog publicado ni al HTML de artículos vivos, y escribir los temporales en `tmp/`.
### La portada tiene que ser distinta en cada artículo
**El sujeto no se prescribe: se deriva del tema.** `imagen.py` recibe `--escena` con lo que
se ve, y `data/imagenes_usadas.json` guarda las escenas ya publicadas para prohibirlas en el
prompt siguiente. Sin `--escena` el script avisa, pero no falla.
### El cliente de WordPress no lanza excepciones
`_req` y `get_post` devuelven `(codigo, cuerpo)` y **nunca levantan excepción**; `_req` ya
antepone `/wp-json/wp/v2`. **Comprobar el código y releer para confirmar**: un `200` no
prueba el cambio, releerlo sí. Todo script que escriba en WordPress termina releyendo.
### Escribir el borrador en tandas
Un borrador pesa 25.000-38.000 caracteres. En una sola respuesta **el modelo se corta y la
corrida muere sin guardar nada**. Esqueleto primero, después tandas de 2-3 secciones,
validando el JSON después de cada una. Igual para `task_XXX_verificacion.json`.
### Una tarea, un reclamo
El planificador **recupera corridas perdidas**, así que un job arranca a cualquier hora y
puede cruzarse con otro productor. **Reclamar antes de escribir:**
`bin/py scripts/reclamar.py --ver <task_id>` (0 = es tuya, 1 = ya la tiene otro). El reclamo
vence solo a las 6 horas. Se libera con `--liberar`.
### La palabra clave se valida antes de escribir
Ahrefs (por el MCP) para el volumen y `scripts/gsc.py --consulta <texto>` para ver si el blog
ya rankea por algo parecido. **Si Ahrefs no devuelve la frase, la frase no existe** para el
buscador, por más correcta que suene.
### El peso de la fuente NO es el impacto en el negocio
La urgencia de la Cola 1 sale de un puntaje de **impacto**: suma si caduca y si toca el
bolsillo, y resta 4 si es proyecto o consulta pública (todavía no obliga a nadie).
### Radar y plan, los dos diarios
**07:00 radar → 07:30 plan → 08:00 producir.** Si el plan no se rearma el mismo día, las
novedades del radar no llegan a producción.
### Despliegue en el VPS
Guía completa en `deploy/DEPLOY.md`; `deploy/bootstrap.sh` es idempotente. **Antes de migrar,
correr `bin/py scripts/pre_vuelo.py`** — tiene que terminar en «PAQUETE LISTO PARA MIGRAR».
### Auditoría de autonomía
`scripts/auditoria.py` — responde una sola pregunta: **¿esto puede correr solo?**

Prueba cada conexión con una **llamada real** (no deduce de la configuración) y revisa cada flujo
contra la **evidencia en disco**. Un flujo que nunca corrió no está probado, y creer lo contrario
es la forma más fácil de dar por bueno algo que no funciona. Correrla antes de confiar en el
pipeline y después de cada cambio de credenciales.

Estado al 2026-10-08: **18/21**, con 3 bloqueantes (lector de paretos para CR, verificación
semántica sin estrenar, y que todo corre en la PC de Dana).

Reglas que salieron de esta auditoría:

- **Un solo token de Google para las dos APIs.** Se piden juntos los scopes de Search Console y de
  Analytics, porque el service account es el mismo. Con solo el de GSC, GA4 responde
  `403 Request had insufficient authentication scopes`. Al cambiar el scope hay que **borrar el
  token cacheado** (`data/.gsc_token.json`) o el viejo sigue usándose hasta expirar.
- **`not ruta` no significa «no existe»**: sobre una cadena no vacía siempre es `False`. Un
  informe de auditoría que se equivale así da «todo bien» con el componente roto — el peor error
  posible en un verificador. Se comprueba con `os.path.exists()`.
- **Un informe no puede caerse por el formato de un campo**: el radar guarda a veces listas y a
  veces contadores, y la auditoría tolera ambos en vez de romperse.

### Programación
`deploy/crontab.md` y `deploy/instalar_jobs.sh`. Cinco jobs, cada uno con **una** responsabilidad,
y el relevo entre ellos son **archivos**, no memoria del agente:

| Job | Cuándo | Estaciones |
|---|---|---|
| `ie-cri-radar` | L-V 07:00 | 1 |
| `ie-cri-plan` | lunes 07:30 | 2 |
| `ie-cri-producir` | martes y jueves 08:00 | 3, 4, 6, 6b |
| `ie-cri-fuentes` | viernes 15:00 | cierre de fuentes |
| `ie-cri-reporte` | lunes 08:30 | reporte |

Un job que no encuentra trabajo **no inventa trabajo**: termina y lo dice. Y los horarios se
interpretan en la **zona del host**, no en la del blog: al migrar al VPS hay que revisarlos con
`hermes cron list`.

**Actualizar un artículo vivo** (Cola 2) **crea un borrador aparte** con slug `<slug>-revision`.
Nunca se le pone `status=draft` al post publicado: **WordPress lo despublica** y el artículo
desaparece del sitio. El post vivo no se toca hasta que Dana apruebe el reemplazo.

Vía de publicación: **REST** (`scripts/wp_publish.py`) como principal. Las abilities del MCP
`ie-cri` —y las de cualquier plugin— **se ejecutan por REST con la Application Password**
(ver §4.4), así que no hay dependencia del MCP ni de aprobaciones de plugins.

---

## 3. Priorización (radar triple)

### Cola 1 · Normativa
| Condición | Urgencia | Plazo |
|---|---|---|
| Fecha límite ≤ 30 días | **URGENTE** | mismo día |
| 30-90 días | ALTA | 48 h |
| Norma nueva sin fecha | MEDIA | la semana |
| Interpretación de norma existente | BAJA | 2 semanas |

### Cola 2 · Actualización
| Condición | Urgencia |
|---|---|
| Datos obsoletos por cambio gatillado por Cola 1 | **URGENTE** (mismo día) |
| **Usa prefijo "D-" o nomenclatura ATV en formularios** | **URGENTE** |
| Cita el régimen de quiebra/síndico (anterior a Ley 9957) | ALTA |
| Tabla de desglose de cargas patronales que no suma 26,83 % | ALTA |
| Caída ≥ 3 posiciones + vol > 200/mes | ALTA |
| Caída 1-2 posiciones + vol > 500/mes | MEDIA |
| CTR bajo con posición top 5 | BAJA (solo meta) |

### Cola 3 · Gaps
| Condición | Urgencia |
|---|---|
| Keyword vol > 500/mes, dificultad < 40, sin artículo | ALTA |
| Faltante en clúster prioritario | ALTA |
| Keyword vol 100-500/mes, dificultad < 30 | MEDIA |
| Query GSC con impresiones > 100/mes sin top 10 | MEDIA |

**Orden global** — definido por `_pase()` en `scripts/decidir.py`, **a decisión de Dana (13-10-2026)**:

1. **Cola 1 que caduca o viene de fuente peso 9-10** (`al_frente: true`). Una condonación que vence
   no puede esperar a mañana.
2. **Cola 0 · el plan de paretos del equipo de SEO.** Son instrucciones del equipo, y el dato de GSC
   dice que ahí está el retorno: el blog no le falta cobertura, le falta CTR.
3. **El resto de la Cola 1.** Se cubre, pero no le roba el turno a lo que ya rankea.
4. Cola 2 · 5. Cola 3.

**Por qué cambió.** El orden anterior ponía TODA la Cola 1 por delante de la Cola 0, y como el radar
encuentra entre 4 y 9 novedades por día **siempre había una novedad «más urgente»**: después de una
semana, el plan de paretos del equipo de SEO iba **1 URL atendida de 136 (0,7 %)**. Los dos objetivos
de Dana importan igual; con este orden los dos avanzan. Medido: de 3 novedades pendientes, solo 1 le
gana el turno al pareto — así que el pareto sale casi todos los días.

**Y el plan no vuelve a ofrecer lo ya hecho.** `decidir.py` marca `ya_producida` cruzando
`estado.json` y `data/drafts/`, y esas tareas van al final. Sin esto, el plan rearma cada día y
vuelve a encabezar con lo que ya se produjo — que es lo que produjo los duplicados del 09-10-2026.
**El cruce tiene una sutileza que casi cuesta las 136 tareas:** un pareto es ACTUALIZAR una URL que
YA EXISTE, así que si se comparara contra los posts publicados **todos** los paretos aparecerían como
hechos. La regla es: `CREAR` → existe el slug pelado; `ACTUALIZAR` → existe `<slug>-revision`.

**Capacidad: máx. 6 piezas/semana.**

---

## 4. Conexiones

| Capa | Herramienta | Cómo |
|---|---|---|
| CMS | **WordPress REST** | `scripts/wp_publish.py`. Credencial: Application Password |
| CMS (alt) | MCP `ie-cri` | Bloqueado por Angie — ver §4.4 |
| LLM | Proxy LiteLLM Alegra | `https://alegra-litellm.alegra.com/v1` |
| Imágenes | **FAL / OpenAI** | Requiere `FAL_KEY` u `OPENAI_API_KEY` |
| SEO | Ahrefs (proyecto CR `3563249`) + GSC | keywords, posiciones, gaps |
| Analítica | GA4 property `337862810` | tráfico orgánico |
| Notificaciones | Google Chat → #ie-cri | `GCHAT_WEBHOOK_IECRI` |

### 4.1 Credencial de WordPress

- `WP_USER` / `WP_APP_PASSWORD` en `$IE_CRI_HOME/.env`. La Application Password son **24 caracteres
  + 5 espacios (29)**. Si viene ya codificada como `base64("usuario:clave")`, decodificarla.
- Usuario `danabecerra`, rol `administrator`, categoría base `15`.
- Diagnóstico: `python3 scripts/wp_publish.py --check`.

### 4.2 Cloudflare

El sitio **bloquea clientes sin User-Agent de navegador** (Error 1010). `wp_publish.py` ya lo
maneja. Cualquier cliente nuevo debe enviar un UA estándar.

### 4.3 Secuencia obligatoria de publicación

Crear → **leer de vuelta** → confirmar `status=draft` + slug + `featured_media`.
Un `post_id` sin lectura de vuelta **no es éxito**.

### 4.4 MCP `ie-cri` — FUNCIONA (corregido el 2026-10-07)

> ❌ **Lo que estaba escrito aquí era falso.** Decía que el plugin **Angie** bloqueaba las
> abilities y que había que dar un consentimiento de "external-scripts". No es cierto: se
> comprobó ejecutando. Hay **~130 abilities disponibles** y responden.

| Grupo | Ejemplos útiles |
|---|---|
| **Rank Math** (~40) | `get-post-seo-meta`, `get-post-schema`, `analyze-post-content`, `get-seo-scores`, **`get-top-keywords`** (GSC), `get-redirections`, `get-404-logs`, `audit-site-seo` |
| **ewpa** (editor) | `update-post`, `get-rankmath`, **`update-rankmath-schema`**, `search-replace`, `clear-cache`, `duplicate-post`, `get-active-plugins` |
| **ShortPixel** | optimización de imágenes |

**Para qué sirve cada vía:**

- **REST de WordPress + `/rankmath/v1/updateMeta`** → es la vía del pipeline (`wp_publish.py`).
  No depende de que el MCP esté conectado. **Es la principal.**
- **MCP `ie-cri`** → para leer y analizar: el desglose de las 22 pruebas de Rank Math
  (`analyze-post-content`), los schemas guardados, los plugins activos, los 404. Lo que el
  pipeline **no puede** obtener por REST.

⚠️ **Dos cosas que el MCP sí tiene y aún no usamos:**
`rank-math/get-top-keywords` lee **Search Console** — si se conecta GSC en Rank Math (WordPress),
la señal de caída de posiciones de la Cola 2 queda disponible sin tocar Ahrefs.
`rank-math/get-redirections` y `get-404-logs` permiten decidir redirecciones con datos reales.

**Antipatrón medido**: los blogs `ie-cri`, `ie-dom` e `ie-mex` usaban tokens **Bearer** y cayeron los
tres a la vez. **Preferir Application Password.**

---

## 5. Orquestación de skills

| Fase | Skill |
|---|---|
| **Redacción CR (la base)** | **`alegra-blog-ie-cri`** — voz, estructura de 16 secciones, componentes, calidad |
| Estrategia y ángulo | `ie-estrategia-editorial` |
| SEO / AEO | `alegra-seo-aeo` |
| Voz de marca | `alegra-base` |
| Datos de producto | `alegra-core-features-intelligence` |
| Dolores reales | `alegra-insights-usuarios` |
| Regulatorio (solo si hay norma nueva) | `regulatory-analysis` |
| Operación | `ie-cri-blog` (esta) |

**Filtro obligatorio**: de cada skill se toma **solo la sección de Costa Rica**. Se ignoran COL, MEX,
DOM, PER, PAN y ESP — incluidas sus tablas de terminología y ejemplos.

> ⚠️ `alegra-seo-aeo` trae terminología CR **desactualizada** (dice "Hacienda/D-104"). Para CR manda
> `regulatory-facts.md`, no esa tabla.

---

## 6. Nomenclatura TRIBU-CR (resuelto)

✅ `Formulario 150` (IVA) · `101/102/103` (Utilidades) · `153` (IVA simplificado) · `131-147`
(Retenciones) · `270` (**mensual**) · `272` (PJ inactivas).

❌ Nunca `D-150`, `D-104`, `D-101`, `D-105`, `D-151`, `D-103`, ni "ATV".

Verificación: Resolución **MH-DGT-RES-0033-2025** (crea los formularios) y avisos oficiales de
Hacienda. Cuando un documento interno contradiga a Hacienda, **manda Hacienda**.

### ⚠️ Regla de precedencia con `alegra-blog-ie-cri`

La skill `alegra-blog-ie-cri` (v1.1) es la autoridad **editorial** para IE CRI, pero en tres puntos
quedó por detrás de la fuente oficial. Se sigue este orden:

| Tema | Manda | Por qué |
|---|---|---|
| **Nombre de los formularios** | **`regulatory-facts.md`** → `Formulario 150` | Resolución MH-DGT-RES-0033-2025 y todos los avisos de Hacienda dicen `150`. La skill dice `D-150` |
| **Periodicidad del 270** | **`regulatory-facts.md`** → **mensual** | Res. MH-DGT-RES-0055-2025. La skill dice "anual con prórroga a junio 2026", válido solo para el período 2025 |
| **Slug sin números** | **Instrucción de la owner** → los números de formulario **sí** van; lo prohibido es el **año** | Corrección verbal posterior al changelog. Excepción: `salario-minimo-<año>` |
| Todo lo demás (voz, estructura, UTMs, componentes, calidad) | **`alegra-blog-ie-cri`** | Es su documento |

Estos tres puntos están reportados para corregir en el catálogo de la skill.

---

## 7. Slug perenne — SIN años (los números de formulario sí van)

Regla del update v1.1 de `alegra-blog-ie-cri`, **corregida por la owner**: lo prohibido en un slug es
una **referencia a un año**, no un número.

| Identificador | ✅ | ❌ |
|---|---|---|
| Wrapper CSS | `ie-cri-formulario-150`, `ie-cri-aguinaldo` | `ie-cri-formulario-150-2026`, `ie-cri-aguinaldo-2026` |
| URL del post | `/costa-rica/declarar-iva-tribu-cr/` | `/costa-rica/declarar-iva-2026/` |

**Excepción única — salario mínimo**: ahí el año **sí va en el slug** (`salario-minimo-2026`), porque
cada año es una tabla y un decreto distintos y el usuario busca el año explícitamente.

Un artículo anual (aguinaldo, cesantía) **conserva su URL perenne** para siempre y solo cambia
contenido y H1. El año vive en el H1, el meta title, el cuerpo, la fecha del post y el `utm_term` —
**nunca en el slug** (salvo salario mínimo).

En la Estación 2, un artículo publicado con **año** en el slug entra a la **Cola 2** para migración a
slug perenne (con redirect 301 coordinado — no automático).

---

## 7.1 SEO: qué se automatiza (todo)

Medido contra la API real del sitio. **Corregido el 2026-10-07**: el pipeline antes
entregaba los textos de Rank Math para pegado manual. Eso era un error — los campos
`rank_math_*` no están en `show_in_rest`, así que la API **estándar** de WordPress los
ignora en silencio, pero **Rank Math sí expone su propia ruta**:

```
POST /wp-json/rankmath/v1/updateMeta
     {"objectType": "post", "objectID": <id>, "meta": {...}}
```

| Campo | Cómo |
|---|---|
| `slug`, `excerpt`, `categories`, `tags` | ✅ REST de WordPress |
| `featured_media` + alt | ✅ REST de WordPress |
| Rank Math **título SEO**, **meta descripción**, **focus keyword** | ✅ `rankmath/v1/updateMeta` |
| Rank Math **robots**, **robots avanzados**, **OG**, **Twitter**, **categoría primaria**, **breadcrumb** | ✅ `rankmath/v1/updateMeta` |
| Rank Math **canonical** | ✅ `rankmath/v1/updateMeta` |
| Schema **BlogPosting (primario) + FAQPage** | ✅ `rankmath/v1/updateMeta` con la clave `rank_math_schema_<Tipo>` |
| **Puntuación SEO de Rank Math** | ⏳ la calcula el navegador al abrir el editor; no es escribible |

**Nada queda para pegado manual.** El borrador llega con el SEO completo.

### Reglas aprendidas a golpes (no repetir)

- **El schema necesita `@type` DENTRO del objeto.** La clave `rank_math_schema_FAQPage` no basta:
  sin `"@type": "FAQPage"` en el valor, Rank Math lo emite en el `@graph` **sin tipo** y Google no
  lo reconoce. Se detectó leyendo la página pública, no la API.
- **`isPrimary` va como texto `"1"` / `"0"`, no como booleano.** Un `False` de Python se serializa
  como `""` y Rank Math lo interpreta como no definido.
- **Un objeto `meta` vacío devuelve HTTP 400** ("no se permiten campos vacíos"): filtrar
  las claves sin valor antes de enviar.
- **Borrar un schema** se hace enviando `null` en su clave (`rank_math_schema_Article: None`).
- La ruta devuelve `{"slug":true,"schemas":{…}}`, **no** los campos escritos: hay que
  **leer de vuelta aparte** para verificar.
- Escribir meta por esta ruta **no dispara `save_post`**: purgar caché o el HTML servido
  queda viejo. Con un CDN por delante (Cloudflare) hay que purgarlo aparte.
- **La keyword principal debe estar en los 6 lugares estratégicos**, exacta y con sus
  conectores: H1, primeros párrafos, al menos un H2, meta título, meta descripción y slug.
  `scripts/qa.py` lo verifica. Si la owner aprueba una excepción (p. ej. conservar una URL que
  rankea #1), se registra en `excepciones_aprobadas` con su motivo — nunca se salta en silencio.

### ⚠️ Limitación medida: el sitio emite UN schema por artículo

Comprobado en la página pública del artículo de salario mínimo (2026-10-07): el `@graph` incluye
`Place`, `Organization`, `WebSite`, `ImageObject`, `BreadcrumbList`, `WebPage` y **`BlogPosting`**
— pero **no el FAQPage**, aunque esté guardado correctamente en `rank_math_schema_FAQPage` y
`rank-math/get-post-schema` lo devuelva.

Descartado: no es caché (probado con cache-buster y `?p=`), no es formato (el `@type` está bien),
no es el campo `faq_schema_jsonld` del sitio (actualizado y tampoco se emite).

**Conclusión honesta**: con la configuración actual de Rank Math en este sitio, el schema del
post que se emite es el **primario** (`BlogPosting`). Para obtener además el FAQPage hay que
investigar la configuración de schema del sitio o usar el bloque FAQ propio de Rank Math en el
contenido. **Pendiente de resolver** — no dar por hecho que el schema dual está funcionando solo
porque la API dice que está guardado: **verificarlo en el HTML público**.

### ✅ Las abilities de WordPress se ejecutan por REST (sin MCP)

Descubrimiento que simplifica todo el pipeline y lo desbloquea para el VPS:

```
GET /wp-json/wp-abilities/v1/abilities/<nombre>/run?input[param]=valor
```

Con la **Application Password** basta. No hace falta el MCP ni ningún plugin intermediario.
Dos reglas que cuestan tiempo si no se saben, medidas a golpes:

- **Las abilities de solo lectura exigen GET.** Con POST devuelven HTTP 405 con el mensaje
  «las capacidades de solo lectura requieren el método GET».
- **El input va ANIDADO bajo `input[...]`.** Pasado suelto (`?post_id=123`) devuelve HTTP 400
  «post_id es una propiedad necesaria de input». En `urlencode`:
  `{"input[post_id]": 123}`.

Rutas útiles ya verificadas: `/wp-abilities/v1/abilities` (lista las ~130 abilities con su
`input_schema`, ideal para descubrir sin MCP) y `/wp-abilities/v1` (el índice del namespace).

### La puntuación de Rank Math SÍ es legible por API (y no siempre)

`rank-math/get-post-seo-meta` devuelve **`seo_score`**. Pero el número lo calcula el navegador
al abrir el editor, así que:

- **Artículo ya abierto alguna vez en el editor** → devuelve la puntuación real. Medido: el
  artículo de salario mínimo está en **87**.
- **Borrador recién creado por el pipeline y nunca abierto** → devuelve **0**. En ese caso la
  regla «>80» **no se puede confirmar por API** y hay que decirlo así, en vez de darla por buena.

Para cerrar ese hueco de forma autónoma existe `rank-math/analyze-post-content`, que devuelve el
contenido, los metadatos y la lista de pruebas on-page con el enlace a la rúbrica, para que el
agente las evalúe él mismo. **Es el camino para verificar el >80 sin depender de que Dana abra
el editor.**

### La canónica se escribe explícita, nunca se deja por defecto

`rank-math_canonical_url` se escribe **siempre** en `wp_publish.py`: para una revisión apunta a la
URL viva y para un artículo nuevo al permalink limpio derivado del slug
(`{sitio}/{slug}/`). No se deja al valor por defecto del plugin: **en un borrador ese valor es
`?p=<ID>`**, y depender de que Rank Math lo corrija al publicar es un riesgo innecesario.

> ⚠️ **Cuidado con el año en la keyword.** Si la keyword lleva año (`salario mínimo Costa
> Rica 2026`) y el slug es perenne, el par se contradice: la keyword no podrá estar en el
> slug. Usar la keyword **perenne** (`salario mínimo Costa Rica`) y dejar el año en el H1
> y el meta título.

---

## 7.2 Ilustración del cuerpo: infografías HTML, no imágenes decorativas

**Regla de la owner (2026-10-07)**: dentro del cuerpo del artículo se usan
**infografías construidas en HTML**, no imágenes generadas.

Por qué: una imagen generada aporta decoración, no datos — y puesta junto a un
encabezado que promete un desglose ("se desglosa así:") compite con la tabla y estorba.
Una infografía HTML muestra **el dato real** del artículo, se renderiza nítida en móvil,
hereda la tipografía del sitio, es indexable como texto y se puede corregir con un
`search-replace` cuando la cifra cambie (una imagen habría que regenerarla).

**Cómo construirla**: componentes del sistema visual + estilos en línea, todo dentro de
**un solo bloque `wp:html`** envuelto en el wrapper. Nunca una segunda etiqueta `<style>`
(el QA lo bloquea) y nunca una clase de wrapper nueva.

Patrón que funciona (barra apilada + leyenda + lectura):

```html
<!-- wp:html -->
<div class="ie-cri-<slug>">
<div class="box">
  <div class="head"><span class="tag">Infografía</span><h3>…</h3><p>…</p></div>
  <div class="body">
    <div style="display:flex;height:52px;border-radius:12px;overflow:hidden">
      <div style="width:34.48%;background:#123047"></div>   <!-- un tramo por rubro -->
      …
    </div>
    <div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:0 26px">
      <!-- fila por rubro: cuadrito de color + nombre + % -->
    </div>
    <div class="alert"><strong>Se lee así:</strong> … el dato en una frase</div>
  </div>
</div>
</div>
<!-- /wp:html -->
```

La imagen **destacada** del post sigue siendo una imagen generada: es la que aparece en
el listado, en las redes y en los resultados. La regla aplica al **cuerpo**.

---

## 8. Cron jobs (Hermes)

| Job | Horario (hora CR) | Acción |
|---|---|---|
| `ie-cri-radar` | L-V 05:30 | Estación 1 — radar de normativa |
| `ie-cri-plan` | L-V 06:00 | `decidir.py` — elige las tareas del día |
| `ie-cri-producir` | L-V **06:30** y **14:30** | Estaciones 3 → 6b → publica (2 piezas/día) |
| `ie-cri-vigia` | L-V 08:00 y 15:00 | Vigilancia (`no_agent`) — avisa solo si algo falla |
| `ie-cri-fuentes` | Vie 15:00 | Cierra las plantillas de fuentes pendientes |
| `ie-cri-reporte` | Lun 08:30 | Resumen semanal |

Todos con `--skill ie-cri-blog`, `--workdir [VPS_PROJECT]` y `--continuity` en producción.

### Por qué la mañana arranca a las 05:30

**Una corrida de producción tarda entre 30 y 40 minutos** — el agente escribe el artículo en tandas
y después pasa por las tres compuertas. Dana pidió que **a las 09:00 la pieza ya esté publicada**, y
con la ventana vieja (radar 07:00 → plan 07:30 → producir 08:00) salía **09:02 y 09:20**.

Moviendo la cadena a 05:30 → 06:00 → 06:30, la pieza queda publicada **alrededor de las 07:15**,
con más de hora y media de margen. El margen es a propósito: si una corrida se demora o falla y
reintenta, igual llega antes de las 9.

**Lo que no hay que tocar sin pensarlo:** el orden radar → plan → producir. El plan necesita el
radar del mismo día, y el productor necesita el plan. Si se los corre en paralelo, el productor
trabaja con el plan de ayer.

### Los tres requisitos antes de confiar en el cron

1. **El modelo por defecto tiene que funcionar.** Si está mal, *todos* los jobs fallan en silencio.
   Verificar con `hermes chat -q "decí OK"`.
2. **Nadie con el editor de WordPress abierto** sobre la pieza que el pipeline va a escribir: el
   autoguardado sobreescribe lo que escribe la API.
3. **`GCHAT_WEBHOOK_IECRI` en `.env`.** Sin eso el aviso se imprime pero no sale a #ie-cri.

---

## 9. Errores

- Excepción → notificación inmediata a #ie-cri con tipo `error`.
- Fallo de red en una fuente del radar → registrar y continuar.
- Fallo al publicar → reintentar una vez; si falla, dejar el draft con flag `publicacion_fallida`.
- Un draft nunca se pierde: `data/drafts/` es la fuente de verdad hasta que entra en `estado.json`.
---

## 10. Dónde corre: el servidor

Desde el **15-10-2026** el pipeline vive en un VPS de Hetzner, no en la PC de Dana.

| | |
|---|---|
| **Acceso** | `ssh -i [VPS_KEY] root@[VPS_HOST]` |
| **Proyecto** | `[VPS_PROJECT]` (clonado de GitHub) |
| **Hermes** | `[HERMES_HOME]` · secretos en `[HERMES_HOME]/.env` |
| **Credencial Google** | `/root/ga4-credentials.json` |
| **Servicio** | `hermes-gateway` (systemd: `enabled` + `active`) |

**Lo que lo hace autónomo de verdad:** el ticker de cron vive **dentro del proceso de Hermes**, no
en el sistema operativo. Sin un servicio que lo mantenga vivo, un reinicio lo apaga y los jobs
dejan de dispararse **en silencio**. Por eso Hermes corre como servicio del sistema:

```bash
hermes gateway install --system --run-as-user root   # --run-as-user porque se niega como root
systemctl is-enabled hermes-gateway && systemctl is-active hermes-gateway
```

**Las cuatro trampas que costaron tiempo en la migración:**

1. **La zona horaria.** El servidor viene en UTC y Hermes evalúa los cron ahí: `0 7 * * 1-5` corría
   a la 01:00 de Costa Rica. Se arregla con `hermes config set timezone America/Costa_Rica` (o
   `HERMES_TIMEZONE`). **Con un valor inválido cae en silencio a la hora del servidor.** Y los jobs
   ya creados **no recalculan** su próximo disparo: hay que reaplicarles el horario
   (`hermes cron edit <id> --schedule "<el mismo>"`) y verificar que muestren `-06:00`.
2. **La PC y el servidor no pueden estar activos a la vez.** Los jobs de la PC quedaron pausados
   (`hermes cron pause <id>`); reactivarlos produce dos piezas del mismo tema.
3. **`git pull` en el servidor falla** si el clonador cambió permisos. Los ejecutables se marcan
   **en el repositorio** (`git update-index --chmod=+x`), no con `chmod` en cada máquina.
4. **`~/.local/bin` no está en el PATH** cuando un script corre sin shell de login: cualquier
   llamada a `hermes` a secas falla con «No such file or directory», que parece del pipeline y no
   lo es. Resolver el binario una vez (`shutil.which` + rutas conocidas).

## 11. El repositorio (GitHub)

`git@github.com:danabecerra-boop/ie-cri.git`, **privado**. Nace del pedido de Karen: el agente vive
en el servidor y el código tiene que estar versionado y respaldado aparte.

**Qué entra:** scripts, prompts, skills, kit de despliegue y datos de trabajo (`data/`). **Qué NO
entra jamás:** `.env`, `ga4-credentials.json`, `data/.gsc_token.json`.

**El candado:** `scripts/revisar_secretos.py` corre como hook de pre-commit (`core.hooksPath`),
revisa nombres **y contenido**, y corta el commit si encuentra algo. Se instala una vez por clon:

```bash
cd <proyecto> && git config core.hooksPath .githooks
```

**Tres trampas que ya nos costaron:**

1. **En `.gitignore`, un comentario al final del renglón NO es un comentario** — se lee como parte
   del nombre, así que el patrón deja de coincidir y el archivo se sube. Casi sube el token de
   Google. Los comentarios van en su propia línea.
2. **En una expresión regular, `\s` incluye el salto de línea.** `^\s*CLAVE\s*=\s*\S+` cruza de
   renglón y matchea el contenido de la línea **siguiente**: por eso marcaba como secreto un
   `.env.example` con los valores vacíos. Usar `[ \t]` cuando el patrón no debe salir de su renglón.
3. **La skill vive en dos lugares:** el repositorio (`skills/ie-cri-blog/SKILL.md`, que es la fuente
   de verdad y sí se versiona) y la copia instalada (`$HERMES_HOME/skills/alegra/ie-cri-blog/`).
   **Se edita la del repositorio y se copia hacia la instalada**, nunca al revés: hacerlo al revés
   borra lo editado sin avisar.

---

## 12. Dos reglas que un incidente dejó (15-10-2026)

### Una tarea de ACTUALIZAR refresca la URL que existe, nunca crea otra

El 15-10-2026 la tarea `cri-pareto-003` pedía refrescar `/regimen-simplificado/` (3.248 clics,
posición 5.14). El borrador lo declaraba bien —`accion: actualizar`, `wp_post_id: 227331`— pero el
paso de publicación **siempre creaba un post nuevo**, así que quedaron **dos URLs vivas** con el
mismo tema: canibalización, y la original sin defender. El duplicado se sacó de circulación
(`scripts/sacar_duplicado_231214.py`, reversible desde WordPress).

`pipeline.py` ahora lo resuelve: si el borrador dice `actualizar` y trae `wp_post_id`, el contenido
va a ESE post con `--aplicar`, que **conserva slug, URL, estado y antigüedad**. Un post nuevo solo
cuando la tarea CREA.

**Y un refresh no puede ser más corto que la URL viva.** Ese mismo borrador tenía 1.693 palabras
contra 2.949 de la original: aplicarlo habría borrado 1.250 palabras que ya posicionan, justo lo
que la tarea pedía no tocar. Por eso el prompt exige ahora leer primero el artículo vivo, respetar
`que_no_tocar` y tomar como piso lo que mide hoy la URL. **Cuando el piso de 1.200
palabras choca con esto, gana el piso.**

### El estado de trabajo NO se versiona

`git` versiona el **código** y los **datos de referencia** (`regulatory-facts.md`, `fuentes.yaml`,
keywords, productos, taxonomías, investigaciones, el Excel de paretos). El **estado de trabajo** que
produce cada corrida —`estado.json`, `plan_editorial.json`, `radar_latest.json`, `drafts/`,
`reclamos/`, `plan_paretos.json`, `imagenes_usadas.json`— vive en el servidor y está en
`.gitignore`.

**Por qué:** con esos archivos versionados, un despliegue con `git checkout -- .` (o un pull con el
árbol sucio) **revertía el registro de publicaciones a la versión del repositorio**. Pasó de verdad:
desapareció el registro de la corrida de esa mañana.

**Regla para desplegar en el servidor:** `git pull` y nada más. **Nunca `git checkout -- .`** — si
git se queja de cambios locales, mirar qué cambió antes de descartarlo. Y el respaldo de los datos
del servidor se hace aparte (`/root/respaldos/`), no con git.

---

## Enlaces a producto con ancla no de marca (obligatorio)

El cuerpo lleva **2 enlaces a landings de producto de Alegra dentro de los dos primeros apartados** —
en el bloque que sigue al resumen, no al final. Van en el texto, como enlace natural; nunca como botón
ni como bloque CTA.

**El ancla describe el producto, no la empresa**: `software de contabilidad`, `programa de facturación
electrónica`, `sistema de facturación`, `sistema de punto de venta`. **Nunca** `Alegra Contabilidad`,
`Alegra`, `Conocer Contabilidad`, `Probar Alegra gratis`, `nuestra plataforma`, `haz clic aquí`. Quien
busca «Alegra» ya conoce la marca; quien busca «software de contabilidad» está decidiendo.

**Solo landings que existan en Costa Rica**: `contabilidad`, `facturacion-electronica`, `erp`, `pos`,
`ia`. **No existe Nómina** (`/costarica/nomina/` = 404) **ni** `punto-de-venta/` (es `/pos/`).

`qa.py` lo hace compuerta crítica, así que la pieza **no se publica** si falta:
comprueba que haya 2 antes del tercer H2, que ninguna ancla diga «Alegra» y que no se enlace un
producto inexistente en el país.

Antes de esta regla el único enlace a producto era el botón del final del artículo.

## 13. Producción continua y garantías diarias (15-10-2026)

Tres pedidos de Dana que cambiaron la cadencia. Los tres son restricciones duras, no preferencias.

### Un duplicado se corrige en el acto

`scripts/guardian_duplicados.py` (job `ie-cri-guardian`, **cada 30 minutos**, sin modelo) detecta
y corrige sin esperar la corrida siguiente. Dos firmas:

1. Un slug `-revision` vivo al lado de la URL que hay que defender.
2. **El mismo título vivo dos veces** — el caso general, que detecta el duplicado aunque el slug no
   delate nada. Gana el más antiguo, que es el que acumuló enlaces e historial.

Mueve el contenido del duplicado a la URL buena (conservando slug, estado y antigüedad), saca el
otro de circulación y **avisa a #ie-cri**, con un aviso aparte si el contenido que entró es **más
corto** que el que salió — así una pérdida de secciones no pasa inadvertida.

### Por tardar a las 8:30, una pieza — y qué pasa los días sin novedad

`scripts/guardia_830.py` (job `ie-cri-guardia-830`, 08:30 L-V) verifica que el día se haya atendido:
un artículo **publicado hoy** o uno **actualizado hoy**. Si no hubo nada, **dispara al productor en
el acto**. Normalmente ya está: el productor arranca 06:30 y publica ~07:15.

**La regla que ordena el día (Dana, 15-10-2026):** con novedad → sale un artículo nuevo; sin
novedad → **el turno es de los paretos del equipo de SEO**. Y por eso:

**Un refresco NO cambia la fecha del post.** Actualizar `/regimen-simplificado/` lo deja fechado en
julio. Un artículo nuevo con la fecha de hoy solo sale cuando hubo novedad (o cuando se aborda un
hueco de keyword de Cola 3). La guardia cuenta las dos cosas justamente para no confundir "no hubo
trabajo" con "hubo trabajo que no cambió una fecha".

### Alternar, no apilar

El orden por cola se **intercala** al final de `decidir.py`:

```
0. Novedad que caduca o fuente peso 9-10  → primero, sin discusión
   … de ahí en adelante alternan: novedad, pareto, novedad, pareto …
   … y cuando se acaban las novedades, siguen los paretos
```

**Por qué no un orden estricto:** los dos objetivos importan igual, y con un orden fijo uno le tapa
el turno al otro. Pasó en las dos direcciones — con las novedades primero, un día de 4-9 novedades
dejó a los paretos en 1 atendida de 136; con los paretos primero, las novedades se atrasaban.
Alternando, con dos turnos por día sale una novedad y un pareto; sin novedades, los dos paretos.

**Las ya producidas van al final siempre** (no se borran: quedan como registro), y el intercalado no
las mueve.

### El radar corre cada hora y escala en el acto

`ie-cri-radar` pasó de una vez al día a **cada hora (05:00–22:00 L-V)**, porque las fuentes
oficiales (Hacienda, CCSS, MTSS) **solo se leen por la vía del agente** —devuelven 403 a un cliente
directo—, así que no se puede hacer un vigilante barato con un script.

Su prompt (`deploy/prompt-radar.txt`, ahora versionado) agrega el **escalado inmediato**: si
encuentra una novedad nueva y relevante (peso ≥ 7, normativa, o con plazo que vence), corre en el
acto `decidir.py` + `hermes cron run <productor>`, sin esperar las 06:30 o 14:30. Con guardas: una
vez por corrida, solo si es nueva, y no si ya hay un productor corriendo.

### Actualizar un artículo le pone la fecha de hoy

Decisión de Dana (15-10-2026): **«la actualización sí debe cambiar la fecha, a los paretos se les
deja la fecha del día que se actualiza»**. En el portal un artículo refrescado aparece con la fecha
del día, no con la original.

Se implementa en `cmd_aplicar` de `wp_publish.py`, mandando `date_gmt` en el mismo update del
contenido. Se manda **`date_gmt` y no `date`** porque WordPress convierte solo el GMT a la zona del
sitio; con `date` habría que acertarle a la zona configurada, que no siempre es la de Costa Rica.

**Lo que NO cambia, y es lo que hace que sea seguro:**

- **El slug y la URL.** Sin redirecciones ni enlaces rotos. Verificado con el caso real: aplicar en
  `/regimen-simplificado/` cambió la fecha de julio a hoy y dejó el slug igual.
- **El `status`.** Sigue publicado; no vuelve a borrador.
- **La antigüedad real de la página.** La autoridad, los enlaces y el historial cuelgan de la URL,
  no del campo de fecha. Lo único que cambia es lo que ve el lector.
- **La versión anterior**, que queda en el historial de revisiones de WordPress.

Con esto, la guardia de las 8:30 se cumple **todos los días**, tenga o no haya novedad: un día sin
noticia se atiende con un pareto, y ese pareto queda fechado hoy.

## 14. El caché del sitio (Cloudways Varnish)

**Guardar un post NO purga el caché.** Medido el 15-10-2026: se calentó el caché (la cabecera `Age`
subiendo de 35 a 56), se guardó el post y la edad **siguió subiendo hasta 69** en vez de reiniciarse.
Un artículo actualizado tarda en verse, y eso se confunde con «no se actualizó» — pasó justo así.

**Qué cachea y qué no:**

| Capa | Estado |
|---|---|
| **Cloudways Varnish** | **está cacheando** (`cache-provider: CLOUDWAYS-CACHE-DE`, `x-cache: HIT`) |
| Cloudflare | **no** cachea el HTML (`CF-Cache-Status: DYNAMIC`) — purgarlo no serviría |

**El purgador:** `scripts/purgar_cache.py`, llamado desde `wp_publish.py` al terminar de crear o de
aplicar (así cubre el pipeline, el guardián de duplicados y las corridas a mano).

**Sin credenciales no hace nada y no se queja** — a propósito: el pipeline tiene que funcionar
igual, solo con la demora del caché. Las credenciales van en el `.env`, nunca en el código ni en el
chat:

```
CLOUDWAYS_EMAIL=tu-correo-de-cloudways
CLOUDWAYS_API_KEY=la-llave-de-la-api
```

Opcionales si no querés que los busque por dominio en cada corrida:

```
CLOUDWAYS_SERVER_ID=123456
CLOUDWAYS_APP_ID=789012
```

API: `POST /oauth/access_token` (email + api_key) → `POST /app/cache/purge` con `{server_id, app_id}`.
También existe `POST /service/varnish` con `{server_id, action: purge}` (purga todo el servidor).

**Para verificar a mano que una página está fresca**, sin pelear con el caché:

```
https://blog.alegra.com/costa-rica/<slug>/?v=1     ← el caché no aplica con querystring nueva
```
