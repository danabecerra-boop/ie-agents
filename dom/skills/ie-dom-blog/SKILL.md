---
name: ie-dom-blog
description: "Produce content for IE DOM blog (República Dominicana). Runs the autonomous 5-station pipeline (radar, selección, producción, QA, publicación) for blog.alegra.com/republica-dominicana, with the RD visual system, Oficina Virtual nomenclature and verified 2026 figures."
version: 2.0.0
author: Dana Becerra · Content Manager, Alegra
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [alegra, ie-dom, republica-dominicana, blog, wordpress, contenido, seo, aeo, autonomo, oficina virtual]
    related_skills: [ie-estrategia-editorial, alegra-seo-aeo, alegra-base, alegra-core-features-intelligence, alegra-insights-usuarios]
---

# IE DOM — Pipeline autónomo de contenido

Producción editorial autónoma para **`blog.alegra.com/republica-dominicana`** (blog Inteligencia Empresarial,
Alegra República Dominicana). Define las 5 estaciones, los prompts, las reglas editoriales RD y las
no-negociables del pipeline.

Owner: Dana Becerra · Canal: **#ie-dom** (Google Chat) · Alcance: **solo República Dominicana**.

---

## 0.1 Referencias estratégicas y SEO

Antes de producir una pieza que no venga completamente especificada por `data/plan_editorial.json`, leer según corresponda:

- `references/ie-multiformat-overlay.md`: ICP, sectores, funnel, briefing progresivo y formatos derivados de la skill general de IE, adaptados a DOM.
- `references/seo-audit-dom.md`: marco de auditoría técnica, on-page, calidad, schema e interlinking.
- `references/verificacion-wordpress.md`: qué ruta REST vive en qué base, cómo leer de vuelta Rank Math y cómo verificar enlaces. Cargar antes de verificar un borrador ya escrito.
- `references/las-5-estaciones.md`: detalle completo de cada una de las 5 estaciones (qué entra, qué sale, compuertas, comportamiento en `draft_only`). Cargar cuando toque ejecutar o depurar una estación concreta.
- `references/lecciones-operativas.md`: relato de los incidentes y las trampas ya pagadas. Cargar antes de tocar despliegue, cron o detección de señales.
- `references/imagen-destacada.md`: generar la imagen con el Gateway de IA (`alegra-image`), reglas del prompt para IE DOM, subirla y asignarla como destacada. Ningún artículo sale sin imagen.
- `prompts/sistema.md`: contrato editorial y visual completo.
- `data/regulatory-facts.md`: única fuente normativa del bundle.
- `data/productos_dom.json`: única autoridad de landings y productos.

La skill general `alegra-blog-ie` es una fuente estratégica, no una fuente normativa. Sus reglas de voz, cifras, formularios, productos y país se subordinan a esta skill y al perfil DOM. En particular, IE DOM tutea al empresario aunque una tabla general diga tercera persona.

No convertir en requisitos automáticos las recomendaciones de otras ediciones —por ejemplo, número fijo de tablas, embeds sociales, longitud, persona gramatical o producto— sin evidencia del tema, del corpus DOM o de una fuente oficial.


---

## 0. Invariantes

1. **Publicar es una decisión CONDICIONADA, no automática.** Se llega a `publish` solo si pasaron
   las **tres compuertas** (QA sin críticos, ninguna cifra sin fuente, verificación semántica
   CONFIRMADA en todo) **y** el semáforo está dentro del umbral `IE_DOM_AUTOPUBLICAR_HASTA` del
   `.env`. Cualquier otra combinación queda como `draft`. El umbral es el interruptor:
   `NUNCA` apaga la autopublicación y vuelve todo a borrador, sin tocar código.
   **Decisión de Dana (14-10-2026):** quería las piezas publicadas, no en borrador. Las compuertas
   no se relajan — lo que cambia es quién aprueba cuando el control ya pasó.
2. **NUNCA** auto-aprobar un semáforo 🔴 ROJO: se notifica y se detiene.
3. **NUNCA** mezclar terminología de otros países (DIAN, SAT, DGII, SUNAT, AEAT).
4. **NUNCA** «usted» ni imperativos formales: el artículo tutea al empresario.
5. **NUNCA** escribir el prefijo **"D-"** en un formulario Oficina Virtual (ni "IR-1").
6. **NUNCA** publicar tabla de desglose por rubro de las cargas patronales.
7. **SIEMPRE** verificar cifras contra `data/regulatory-facts.md`.
8. **SIEMPRE** respetar anti-canibalización contra el sitemap.
9. **SIEMPRE** generar y subir la **imagen destacada**.
10. **NUNCA** una referencia a un **año** en el slug (wrapper CSS ni URL del post). Los números de
    formulario sí van. Excepción: `salario-minimo-<año>`.
11. De cada skill de Alegra se usa **solo la información de República Dominicana**.

### Decisión de autonomía (resuelta)

**No existe gate humano previo a la redacción.** El agente genera el brief SEO **y** el borrador en
una sola corrida; nadie espera aprobación intermedia. El humano aprueba una sola vez, al final,
viendo el `draft` en WordPress. Cualquier workflow que incluya "esperar sign-off antes de redactar"
queda **anulado**.

---

## 1. Archivos y estado

Directorio de trabajo: **`$IE_DOM_HOME`** (por defecto `~/ie-dom`).

```
$IE_DOM_HOME/
├── .env
├── prompts/
│   ├── sistema.md          # PROMPT MAESTRO v3 — se antepone a TODA generación
│   ├── radar.md            # criterios de priorización
│   └── qa.md               # criterio del checklist (el cálculo lo hace qa.py)
├── data/
│   ├── fuentes.yaml        # fuentes del radar RD
│   ├── regulatory-facts.md # ⭐ fuente de verdad fiscal/laboral RD
│   ├── productos_dom.json   # ⭐ landings que Alegra tiene REALMENTE en RD
│   ├── keywords_dom.json    # gaps de keyword medidos con Ahrefs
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
    └── notificar.py        # aviso a #ie-dom
```

### Cómo se corre

```bash
python3 scripts/pipeline.py --estado              # resumen del pipeline
python3 scripts/pipeline.py --decidir             # Estación 2
python3 scripts/pipeline.py --tarea task_001      # Estaciones 4 y 5 completas
python3 scripts/pipeline.py --tarea X --sin-publicar
python3 scripts/verificar.py --post 231158 --draft task_001
```

`pipeline.py` para en seco si el QA da **ROJO** y avisa por #ie-dom. Nunca publica algo que no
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

El detalle de cada estación —qué entra, qué sale, qué compuerta la cierra y cómo se comporta en
modo `draft_only`— está en **`references/las-5-estaciones.md`**. Resumen:

| # | Estación | Qué hace | Compuerta de salida |
|---|---|---|---|
| 1 | **Radar** | Mide el universo (GSC, catálogo, competencia) y detecta qué publicar | `radar` deja las señales en `data/radar.json` |
| 2 | **Plan** | Convierte señales en tareas priorizadas (Cola 1 nueva · Cola 2 actualización) | `decidir.py` escribe `data/plan_editorial.json` |
| 3 | **Produce** | Investiga, escribe, genera HTML Gutenberg, imagen y metadatos | `pipeline.py` corre las compuertas `qa.py`, `hechos.py` y la semántica |
| 4 | **Publica** | Crea el borrador (o la revisión) por REST y escribe Rank Math | `wp_publish.py` + `cerrar_draft.py` |
| 5 | **Avisa** | Manda el aviso a Google Chat y registra el estado | `notificar.py --send` + `data/estado.json` |

**Regla que cruza las cinco:** ninguna avanza con un semáforo que no sea VERDE, y en `draft_only`
nada sale de `draft` — la publicación la decide la owner.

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
| **Usa prefijo "D-" o nomenclatura Oficina Virtual en formularios** | **URGENTE** |
| Cita el régimen de quiebra/síndico (anterior a Ley 9957) | ALTA |
| Tabla de desglose de cargas patronales que no suma 14,19 % (solo AFP + SFS patronales; no total) | ALTA |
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
| CMS (alt) | MCP `ie-dom` | Bloqueado por Angie — ver §4.4 |
| LLM | Proxy LiteLLM Alegra | `https://alegra-litellm.alegra.com/v1` |
| Imágenes | **FAL / OpenAI** | Requiere `FAL_KEY` u `OPENAI_API_KEY` |
| SEO | Ahrefs (proyecto RD `3563249`) + GSC | keywords, posiciones, gaps |
| Analítica | GA4 property `337862810` | tráfico orgánico |
| Notificaciones | Google Chat → #ie-dom | `GCHAT_WEBHOOK_IEDOM` |

### 4.1 Credencial de WordPress

- `WP_USER` / `WP_APP_PASSWORD` en `$IE_DOM_HOME/.env`. La Application Password son **24 caracteres
  + 5 espacios (29)**. Si viene ya codificada como `base64("usuario:clave")`, decodificarla.
- Usuario `danabecerra`, rol `administrator`, categoría base `15`.
- Diagnóstico: `python3 scripts/wp_publish.py --check`.

### 4.2 Cloudflare

El sitio **bloquea clientes sin User-Agent de navegador** (Error 1010). `wp_publish.py` ya lo
maneja. Cualquier cliente nuevo debe enviar un UA estándar.

### 4.3 Secuencia obligatoria de publicación

Crear → **leer de vuelta** → confirmar `status=draft` + slug + `featured_media`.
Un `post_id` sin lectura de vuelta **no es éxito**.

### 4.4 MCP `ie-dom` — FUNCIONA (corregido el 2026-10-07)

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
- **MCP `ie-dom`** → para leer y analizar: el desglose de las 22 pruebas de Rank Math
  (`analyze-post-content`), los schemas guardados, los plugins activos, los 404. Lo que el
  pipeline **no puede** obtener por REST.

⚠️ **Dos cosas que el MCP sí tiene y aún no usamos:**
`rank-math/get-top-keywords` lee **Search Console** — si se conecta GSC en Rank Math (WordPress),
la señal de caída de posiciones de la Cola 2 queda disponible sin tocar Ahrefs.
`rank-math/get-redirections` y `get-404-logs` permiten decidir redirecciones con datos reales.

**Antipatrón medido**: los blogs `ie-dom`, `ie-dom` e `ie-mex` usaban tokens **Bearer** y cayeron los
tres a la vez. **Preferir Application Password.**

---

## 5. Orquestación de skills

| Fase | Skill |
|---|---|
| **Redacción RD (la base)** | **`alegra-blog-ie-dom`** — voz, estructura de 16 secciones, componentes, calidad |
| Estrategia y ángulo | `ie-estrategia-editorial` |
| SEO / AEO | `alegra-seo-aeo` |
| Voz de marca | `alegra-base` |
| Datos de producto | `alegra-core-features-intelligence` |
| Dolores reales | `alegra-insights-usuarios` |
| Regulatorio (solo si hay norma nueva) | `regulatory-analysis` |
| Operación | `ie-dom-blog` (esta) |

**Filtro obligatorio**: de cada skill se toma **solo la sección de República Dominicana**. Se ignoran COL, MEX,
DOM, PER, PAN y ESP — incluidas sus tablas de terminología y ejemplos.

> ⚠️ `alegra-seo-aeo` trae terminología RD **desactualizada** (dice "DGII/IR-2"). Para RD manda
> `regulatory-facts.md`, no esa tabla.

---

## 6. Nomenclatura de formularios DGII (resuelto)

Los formularios y portales **vigentes** de la DGII son: `IR-1` (declaración anual de personas
físicas), `IR-2` (anual de sociedades), `IR-3` (mensual de retenciones a asalariados), `IR-4`
(archivo de verificación, NO se presenta), `IR-13` (anual del agente de retención de asalariados),
`IR-17` (mensual de otras retenciones y retribuciones complementarias), `IT-1` (mensual de ITBIS).
El portal es la **Oficina Virtual (OFV)** de la DGII. Todos son correctos: **no marcarlos como
obsoletos** y **no importar nomenclatura extranjera** (`D-101`, `D-150`, `ATV`, `TRIBU-CR`).

Verificación: páginas oficiales de DGII
(`declaracionesJuradasPFyPJ/Paginas/default.aspx`, `herramientas/formularios/.../ISR.aspx`) y el
Código Tributario 11-92. Cuando un documento interno contradiga a la DGII, **manda la DGII**.

### ⚠️ Bug corregido (2026-10-22): señal falsa `nomenclatura_obsoleta`

`scripts/decidir.py` listaba `IR-1`, `IT-1` e `IR-2` en `PATRONES_NOMBRE` como nomenclatura
obsoleta, lo que fabricó tareas URGENTE de actualización sobre una premisa falsa (la tarea
`dom-cola2-005` acusaba de obsoleto justo lo que está vigente). Ya solo quedan los nombres
extranjeros (`D-###`, `ATV`). El aviso a Google Chat que `notificar.py` arma a partir de
`razones` heredó ese texto falso; tras la corrección, las razones salen de la evidencia real.

---

## 7. Slug perenne — SIN años (los números de formulario sí van)

Regla del update v1.1 de `alegra-blog-ie-dom`, **corregida por la owner**: lo prohibido en un slug es
una **referencia a un año**, no un número.

| Identificador | ✅ | ❌ |
|---|---|---|
| Wrapper CSS | `ie-dom-ir-1`, `ie-dom-isr` | `ie-dom-ir-1-2026`, `ie-dom-isr-2026` |
| URL del post | `/republica-dominicana/impuesto-sobre-la-renta-isr/` | `/republica-dominicana/isr-2026/` |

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
> slug. Usar la keyword **perenne** (`salario mínimo República Dominicana`) y dejar el año en el H1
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
<div class="ie-dom-<slug>">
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

| Job | Horario (hora RD) | Acción |
|---|---|---|
| `ie-dom-radar` | L-V 05:30 | Estación 1 — radar de normativa |
| `ie-dom-plan` | L-V 06:00 | `decidir.py` — elige las tareas del día |
| `ie-dom-producir` | L-V **06:30** y **14:30** | Estaciones 3 → 6b → publica (2 piezas/día) |
| `ie-dom-vigia` | L-V 08:00 y 15:00 | Vigilancia (`no_agent`) — avisa solo si algo falla |
| `ie-dom-fuentes` | Vie 15:00 | Cierra las plantillas de fuentes pendientes |
| `ie-dom-reporte` | Lun 08:30 | Resumen semanal |

Todos con `--skill ie-dom-blog`, `--workdir [VPS_PROJECT]` y `--continuity` en producción.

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
3. **`GCHAT_WEBHOOK_IEDOM` en `.env`.** Sin eso el aviso se imprime pero no sale a #ie-dom.

---

## 9. Errores

- Excepción → notificación inmediata a #ie-dom con tipo `error`.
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
   a la 01:00 de República Dominicana. Se arregla con `hermes config set timezone America/Costa_Rica` (o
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

`git@github.com:danabecerra-boop/ie-dom.git`, **privado**. Nace del pedido de Karen: el agente vive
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
3. **La skill vive en dos lugares:** el repositorio (`skills/ie-dom-blog/SKILL.md`, que es la fuente
   de verdad y sí se versiona) y la copia instalada (`$HERMES_HOME/skills/alegra/ie-dom-blog/`).
   **Se edita la del repositorio y se copia hacia la instalada**, nunca al revés: hacerlo al revés
   borra lo editado sin avisar.

---

## 12. Dos reglas que un incidente dejó (15-10-2026)

### Una tarea de ACTUALIZAR refresca la URL que existe, nunca crea otra

El 15-10-2026 la tarea `dom-pareto-003` pedía refrescar `/regimen-simplificado/` (3.248 clics,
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
`que_no_tocar` y tomar como piso lo que mide hoy la URL. **Cuando el estándar de 1.200-2.000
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

**Solo landings que existan en República Dominicana**: `contabilidad`, `facturacion-electronica`, `erp`, `pos`,
`ia`. **No existe Nómina** (`/rdominicana/nomina/` = 404) **ni** `punto-de-venta/` (es `/pos/`).

`qa.py` lo hace compuerta crítica, así que la pieza **no se publica** si falta:
comprueba que haya 2 antes del tercer H2, que ninguna ancla diga «Alegra» y que no se enlace un
producto inexistente en el país.

Antes de esta regla el único enlace a producto era el botón del final del artículo.

## 13. Producción continua y garantías diarias (15-10-2026)

Tres pedidos de Dana que cambiaron la cadencia. Los tres son restricciones duras, no preferencias.

### Un duplicado se corrige en el acto

`scripts/guardian_duplicados.py` (job `ie-dom-guardian`, **cada 30 minutos**, sin modelo) detecta
y corrige sin esperar la corrida siguiente. Dos firmas:

1. Un slug `-revision` vivo al lado de la URL que hay que defender.
2. **El mismo título vivo dos veces** — el caso general, que detecta el duplicado aunque el slug no
   delate nada. Gana el más antiguo, que es el que acumuló enlaces e historial.

Mueve el contenido del duplicado a la URL buena (conservando slug, estado y antigüedad), saca el
otro de circulación y **avisa a #ie-dom**, con un aviso aparte si el contenido que entró es **más
corto** que el que salió — así una pérdida de secciones no pasa inadvertida.

### Por tardar a las 8:30, una pieza — y qué pasa los días sin novedad

`scripts/guardia_830.py` (job `ie-dom-guardia-830`, 08:30 L-V) verifica que el día se haya atendido:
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

`ie-dom-radar` pasó de una vez al día a **cada hora (05:00–22:00 L-V)**, porque las fuentes
oficiales (DGII, TSS, Ministerio de Trabajo) **solo se leen por la vía del agente** —devuelven 403 a un cliente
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
sitio; con `date` habría que acertarle a la zona configurada, que no siempre es la de República Dominicana.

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
https://blog.alegra.com/republica-dominicana/<slug>/?v=1     ← el caché no aplica con querystring nueva
```
