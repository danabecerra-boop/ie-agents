# Estación 4 — Checklist QA pre-publicación (CR)

Se corre sobre cada borrador de `data/drafts/`. Fallo en **Críticos** = 🔴 **ROJO**.
Fallo en **Importantes** = 🟡 **AMARILLO**. Nice-to-have no afecta el semáforo.

> ⚙️ **La implementación que manda es `scripts/qa.py`.** Este documento explica el criterio;
> el código es el que calcula el semáforo. Se automatizaron a código las 20 pruebas críticas y
> 13 importantes, incluidas las que antes solo se revisaban a ojo:
>
> | Prueba automatizada | Por qué |
> |---|---|
> | **Keyword exacta en los 6 lugares** (con conectores) | "salario mínimo Costa Rica" **no** cuenta si la keyword es "salario mínimo en Costa Rica" |
> | **Densidad de keyword 1 %–1,5 %** | Rank Math da puntaje completo ahí; >2,5 % es señal de mala calidad |
> | **Desglose de cargas que sume 26,83 %** | leer la tabla del artículo, no una lista externa |
> | **El INS se declara referencial y variable** | sin ese aviso el desglose es impreciso |
> | **Guardián de enlaces**: ninguna landing de producto que no exista en CR | `/costarica/nomina/` da **404** — Alegra no tiene Nómina en Costa Rica |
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

- [ ] Cifras verificadas contra `regulatory-facts.md`: **IVA 13 %**, **CCSS patronal 26,83 %**,
      **factor días/mes 30,42**, **salario base ₡462.200**.
- [ ] Formularios en nomenclatura TRIBU-CR **sin prefijo D**: `Formulario 150`,
      `101/102/103`, `270`, `131-147`, `153`. ❌ Ningún `D-104`, `D-101`, `D-105`, `D-151`, `D-103`,
      **ni `D-150`**.
- [ ] El **Formulario 270** no se describe como anual (es mensual; anual solo el período 2025).
- [ ] No aparece **"ATV"** como plataforma vigente.
- [ ] Todo dato normativo cita fuente oficial: `hacienda.go.cr`, `ccss.sa.cr`, `mtss.go.cr`,
      `pgrweb.go.cr`.
- [ ] UTMs completas con `utm_campaign=cri_tmd_content` y **URL destino con `www`**.
- [ ] **Cero voseo** en todo el artículo (revisar incluso los CTAs).
- [ ] **Cero "pyme / pymes" como sustantivo** en el cuerpo.
- [ ] Cero terminología de otros países (DIAN, SAT, DGII, SUNAT, AEAT) ni plazos ajenos a CR.
- [ ] **No hay tabla de desglose por rubro** de las cargas patronales (los desgloses circulantes
      no suman 26,83 %).
- [ ] Union `TRIBU-CR` / `OVi` correcta; ninguna referencia a otro portal fiscal.
- [ ] Todas las URLs de interlink existen realmente en el sitemap.
- [ ] El artículo no canibaliza la keyword de un artículo ya publicado.
- [ ] **Slug del wrapper CSS sin referencia a un año** (los números de formulario sí van).
- [ ] **Slug de la URL del post sin referencia a un año** (excepción: `salario-minimo-<año>`).
- [ ] **Schema FAQPage** (`faq_schema_jsonld`) escrito con las mismas preguntas que las FAQ del artículo.
- [ ] **Imagen destacada** generada y asignada (`featured_media` con ID real) + **alt con keyword**.

## 🟡 Importantes (falla ⇒ AMARILLO)

- [ ] **"Usted" en TODO el artículo** (cuerpo, subtítulos, notas, checklists, CTAs y FAQs), con
      infinitivos para las acciones secuenciales. Ver el detalle en `prompts/sistema.md` §1.
- [ ] CTAs con **"Usted" + imperativo**.
- [ ] **Wrapper CSS declarado una sola vez**, en el primer bloque `wp:html`.
- [ ] Todos los componentes envueltos en `<div class="ie-cri-<slug>">`.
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
    "formularios_revisados": [{"mencion": "Formulario 150", "ok": true}],
    "correcciones_aplicadas": []
  },
  "razon_rojo": null,
  "acciones_sugeridas": [],
  "recomendacion": "publicar_draft | publicar_draft_con_flag | no_publicar"
}
```

### Reglas de decisión

- **VERDE** → pasa a Estación 5 (publicación como draft).
- **AMARILLO** → pasa a Estación 5 con flag + notificación detallada a Google Chat #ie-cri.
- **ROJO** → **NO publica**. Se notifica con la razón y se espera decisión humana.

> El agente **nunca** se auto-aprueba un ROJO. Es la única excepción a la autonomía total:
> el sistema produce y publica drafts solo, pero un borrador marcado ROJO se detiene.

### Nota sobre "D-150"

Si el borrador escribe "D-150", **no es crítico** (no se marca ROJO) pero sí es **AMARILLO**:
se registra en `acciones_sugeridas` como "corregir a Formulario 150". La forma oficial es
"Formulario 150" según la Resolución MH-DGT-RES-0033-2025.
