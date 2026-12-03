# Estación 4 — Checklist QA pre-publicación (RD)

Se corre sobre cada borrador de `data/drafts/`. Fallo en **Críticos** = 🔴 **ROJO**.
Fallo en **Importantes** = 🟡 **AMARILLO**. Nice-to-have no afecta el semáforo.

> ⚙️ **La implementación que manda es `scripts/qa.py`.** Este documento explica el criterio;
> el código es el que calcula el semáforo. Se automatizaron a código las 20 pruebas críticas y
> 13 importantes, incluidas las que antes solo se revisaban a ojo:
>
> | Prueba automatizada | Por qué |
> |---|---|
> | **Keyword exacta en los 6 lugares** (con conectores) | "salario mínimo República Dominicana" **no** cuenta si la keyword es "salario mínimo en República Dominicana" |
> | **Densidad de keyword escalada según su longitud** | Rank Math da puntaje completo ahí; >2,5 % es señal de mala calidad |
> | **Desglose de cargas sin presentar un total patronal único** | leer la tabla del artículo, no una lista externa |
> | **El SRL/IDOPPRIL se declara variable según actividad** | sin ese aviso el desglose es impreciso |
> | **Guardián de enlaces**: ninguna landing de producto que no exista en RD | `/rdominicana/nomina/` da **404** — Alegra no tiene Nómina en República Dominicana |
> | **Desglose de cargas leído del artículo** | evita que el QA valide contra una constante equivocada |
>
> Un semáforo **declarado por el productor no vale**: el LLM se autoevalúa de más. Se calcula.

**Dos pasadas obligatorias:**

- **Pasada A — editorial**: audita el HTML completo contra los checklists.
- **Pasada B — factual**: contrasta cada cifra, formulario y fecha contra `regulatory-facts.md`
  y las fuentes oficiales citadas.

> **Sin gate humano previo.** El agente produce el brief y el borrador en la misma corrida. El
> humano aprueba **al final**, en el draft de WordPress. No existe un paso de "esperar sign-off".

---

## 🔴 Críticos (falla ⇒ ROJO)

- [ ] Cifras verificadas contra `regulatory-facts.md`: **ITBIS general 18 %**, **TSS/AFP con topes y porcentajes separados**,
      **topes de cotización y porcentajes vigentes**, con fuente oficial.
- [ ] Formularios oficiales de DGII: `IR-1`, `IR-2`, `IR-17`, `IT-1`, `IT-2`. ❌ No trasladar formularios de otros países como `D-101`, `D-150` o `Formulario 270`.
- [ ] Los formularios dominicanos se nombran como **IR-1, IR-2, IR-17, IT-1 e IT-2**; no importar nomenclaturas extranjeras.
- [ ] La **Oficina Virtual (OFV)** aparece como portal vigente cuando el tema requiere un trámite.
- [ ] Todo dato normativo cita fuente oficial: `dgii.gov.do`, `tss.gob.do`, `mt.gob.do`,
      `consultoria.gov.do`.
- [ ] UTMs completas con `utm_campaign=dom_tmd_content` y **URL destino con `www`**.
- [ ] **Cero voseo** en todo el artículo (revisar incluso los CTAs).
- [ ] **Cero «usted»** y cero imperativos formales: el cuerpo tutea.
- [ ] Cero terminología de otros países (DIAN, SAT, DGII, SUNAT, AEAT) ni plazos ajenos a RD.
- [ ] **No hay tabla de desglose por rubro** de las cargas patronales (los desgloses circulantes
      no deben presentarse como un total patronal único).
- [ ] Usar **Oficina Virtual (OFV)** y no ATV/TRIBU; ninguna referencia a otro portal fiscal.
- [ ] Todas las URLs de interlink existen realmente en el sitemap.
- [ ] El artículo no canibaliza la keyword de un artículo ya publicado.
- [ ] **Slug de la URL sin referencia a un año**, salvo contenido anual como salario mínimo. No exigir wrapper CSS.
- [ ] La URL no lleva año, salvo contenido anual como `salario-minimo-<año>`.
- [ ] **FAQ**: si corresponde al tema, bloque Rank Math con las mismas preguntas y respuestas del artículo.
- [ ] **Imagen destacada** generada y asignada (`featured_media` con ID real) + **alt con keyword**.

## 🟡 Importantes (falla ⇒ AMARILLO)

- [ ] **"Tú" en TODO el artículo** (cuerpo, subtítulos, notas, checklists, CTAs y FAQs), con
      infinitivos para las acciones secuenciales. Ver el detalle en `prompts/sistema.md` §1.
- [ ] CTAs con **"Tú" + imperativo**.
- [ ] **Wrapper CSS declarado una sola vez**, en el primer bloque `wp:html`.
- [ ] Todos los componentes envueltos en `<div class="ie-dom-<slug>">`.
- [ ] **Mínimo 3 componentes visuales ricos** usados (box, grid, card, alert, warning, danger,
      success, formula, step, check, table, cta, related).
- [ ] **Respuesta rápida** (`.box` + `.grid-4`) dentro de los primeros 300 palabras.
- [ ] **5-8 FAQs en H3**, con contenido coincidente con el schema FAQPage.
- [ ] **Máximo 8 H2** en total.
- [ ] **1-2 Warning o Alert** con dato verificado.
- [ ] Sección **"Fuentes oficiales"** con **5-8 enlaces**.
- [ ] Bloque **"En resumen"** al cierre.
- [ ] **CTA final** con el producto Alegra correcto.
- [ ] **Related** con 4-6 enlaces al cierre.
- [ ] Emojis **solo** en Nota importante, Le puede interesar y #TipAlegra.
- [ ] `meta_description` ≤ 155 caracteres.
- [ ] Slug en kebab-case, sin tildes, máx. 6 palabras, con la keyword.
- [ ] H1 con keyword y sin emojis.

## ⚪ Nice-to-have (no afecta semáforo)

- [ ] Lead magnet con popup si el tema aplica.
- [ ] Interlinks internos en el cuerpo (3-5) además del bloque Related.
- [ ] Fórmula destacada si el tema incluye cálculos.
- [ ] Resumen ≤ 300 caracteres para newsletter.

---

## Salida del QA

`data/drafts/task_XXX_qa.json`:

```json
{
  "tarea_id": "task_001",
  "semaforo": "VERDE | AMARILLO | ROJO",
  "pasada_a_editorial": {
    "criticos_fallidos": [],
    "importantes_fallidos": [],
    "nice_to_have_fallidos": []
  },
  "pasada_b_factual": {
    "cifras_verificadas": [{"dato": "IVA 13%", "fuente": "regulatory-facts.md §1", "ok": true}],
    "formularios_revisados": [{"mencion": "IR-1", "ok": true}],
    "correcciones_aplicadas": []
  },
  "razon_rojo": null,
  "acciones_sugeridas": [],
  "recomendacion": "publicar_draft | publicar_draft_con_flag | no_publicar"
}
```

### Reglas de decisión

- **VERDE** → pasa a Estación 5 (publicación como draft).
- **AMARILLO** → pasa a Estación 5 con flag + notificación detallada a Google Chat #ie-dom.
- **ROJO** → **NO publica**. Se notifica con la razón y se espera decisión humana.

> El agente **nunca** se auto-aprueba un ROJO. Es la única excepción a la autonomía total:
> el sistema produce y publica drafts solo, pero un borrador marcado ROJO se detiene.

### Nota sobre "IR-1"

`IR-1` es la denominación oficial vigente de la declaración anual de personas físicas según la DGII. No marcarla como nomenclatura obsoleta.
