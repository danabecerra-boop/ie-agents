---
name: alegra-blog-ie-cri
description: Produce, revisa y actualiza artículos del blog de Inteligencia Empresarial Costa Rica (blog.alegra.com/costa-rica) para empresarios y pymes costarricenses. Aplica la voz USTED obligatoria en TODO el artículo (nunca tuteo, nunca voseo, nunca "vos"), los parámetros fiscales CR 2026 verificados (TRIBU-CR, IVA 13%, CCSS 26.83%, salario base ₡462,200, factor 30.42), el sistema de diseño HTML rico con 11 componentes visuales reutilizables, los UTMs cri_tmd_content con URL "www" y la regla de slugs perennes (NUNCA años, NUNCA números en el slug del wrapper CSS ni en el slug de URL del post). Úsala SIEMPRE que escribas, redactes, revises, audites o actualices contenido para blog.alegra.com/costa-rica; se mencione "IE CRI", "blog Costa Rica Alegra", "artículo pyme CR", "empresario tico", "contenido Costa Rica", "blog IE CRI", o cualquier combinación de blog editorial + Costa Rica + empresarial. También actívala en Hermes para la Estación 3 (producción) de todo artículo IE CRI generado automáticamente.
---

# alegra-blog-ie-cri

Skill para producir contenido editorial de alta calidad para **blog.alegra.com/costa-rica** (IE CRI). Audiencia: empresarios, dueños y gerentes de pymes costarricenses. No contadores — para contador va otra skill (`redaccion-articulos-sad-cri`).

Esta skill extiende `alegra-blog-ie` con las reglas específicas del mercado costarricense. Si estás escribiendo para IE CRI, esta skill manda sobre cualquier regla general de IE que la contradiga.

---

## 1. La regla madre: USTED en todo el artículo

En Costa Rica, el "usted" es la forma neutral y profesional que todos usan — jefes, empleados, clientes, proveedores. Para el ICP empresario tico, el tuteo suena extranjero y el voseo (argentino/colombiano) es inaceptable. El "usted" tico transmite respeto sin distancia y es la única forma correcta.

### Qué significa en la práctica

Toda la narración del artículo se dirige al lector con **usted**, usando los verbos conjugados en tercera persona del singular. Esto aplica al cuerpo, los subtítulos, las notas, los checklists, los CTAs y las FAQs. No hay excepciones.

**Ejemplos correctos:**

- "Antes de presentar la declaración, usted debe verificar que todos los comprobantes estén en TRIBU-CR."
- "Si usted factura más de ₡5 millones mensuales, debe inscribirse en el régimen tradicional."
- "Para calcular la cesantía, utilice el factor 30.42 y la escala del artículo 29 del Código de Trabajo."
- "Descargue la plantilla y revise sus cifras antes de pagar."
- "Pruebe Alegra Contabilidad gratis por 15 días y automatice su declaración mensual."

**Ejemplos incorrectos (NUNCA):**

- "¿Querés saber cómo declarar?" ← VOSEO prohibido
- "¿Quieres saber cómo declarar?" ← TUTEO prohibido
- "Debés presentar el D-150 cada mes." ← VOSEO prohibido
- "Debes presentar el D-150 cada mes." ← TUTEO prohibido
- "Puedes descargar la guía gratis." ← TUTEO prohibido

### Infinitivos para instrucciones secuenciales

Cuando el artículo lista una serie de acciones (pasos, procedimientos, checklists), usa infinitivos para las acciones mismas, dentro de una oración dirigida al "usted":

- "Para presentar el D-150, usted debe: 1) ingresar a TRIBU-CR, 2) seleccionar el período, 3) completar los montos, 4) validar y enviar."
- "Para calcular la liquidación, es necesario: identificar la causa, confirmar fechas, cerrar la última nómina y calcular prestaciones."

Los infinitivos como títulos de pasos ("Ingresar a TRIBU-CR", "Validar los datos") también son correctos y recomendados.

---

## 2. Prohibiciones absolutas de vocabulario

Estas palabras y formas NUNCA aparecen en un artículo IE CRI:

| Prohibido | Por qué | Qué usar en su lugar |
|---|---|---|
| vos, tenés, podés, querés, tenés que | Voseo argentino/colombiano, suena extranjero en CR | usted, tiene, puede, quiere, tiene que |
| tú, tienes, puedes, quieres | Tuteo mexicano/español, no se usa en CR profesional | usted + conjugación 3ª persona |
| pyme / pymes (como sustantivo en cuerpo) | Suena a jerga de reporte, no a lenguaje del empresario | empresa pequeña, negocio, organización, su negocio |
| DIAN | Autoridad fiscal de Colombia | Hacienda, Ministerio de Hacienda |
| SAT | Autoridad fiscal de México | Hacienda |
| DGII | Autoridad fiscal de República Dominicana | Hacienda |
| AEAT | Autoridad fiscal de España | Hacienda |
| D-104 (sin corregir) | Formulario antiguo del ATV, ya reemplazado | D-150 |
| D-101 (sin corregir) | Formulario antiguo del ATV | Formulario 101 (PF), 102 (PJ) o 103 (PP) |
| D-151 (sin corregir) | Formulario antiguo del ATV | Formulario 270 |
| ATV | Portal antiguo reemplazado en octubre 2025 | TRIBU-CR / OVI |
| síndico, quiebra (en contexto actual) | Régimen pre-2021 reemplazado por Ley Concursal 9957 | proceso concursal, Ley 9957 |

Cuando revise un borrador o actualice un artículo existente, busque estos términos y corríjalos sistemáticamente.

---

## 3. Datos verificados obligatorios para 2026

Toda cifra fiscal, laboral o normativa debe corresponder a esta tabla. Si una fuente dice otra cosa, prevalece esta skill (está verificada contra el `regulatory-facts.md` del Proyecto IE CRI).

### Impuestos

- **IVA estándar:** 13%
- **Formulario IVA:** D-150 (mensual) — reemplazó al D-104 del antiguo ATV
- **Formulario Renta Persona Física:** 101 (anual)
- **Formulario Renta Persona Jurídica:** 102 (anual)
- **Formulario Renta Patrimonios:** 103 (anual)
- **Formulario Régimen Simplificado:** 104, 105 o 153 (trimestral) — reemplazaron al D-105
- **Formulario Información Anual:** 270 (anual, con prórroga a junio 2026) — reemplazó al D-151
- **Formularios de Retenciones:** 131-147 (variable) — reemplazaron al D-103
- **Portal fiscal vigente:** TRIBU-CR / OVI (reemplazó ATV en octubre 2025)
- **Fuente de verdad para formularios:** siemprealdia.co/costa-rica/impuestos/cambios-en-declaraciones-tributarias-con-tribu-cr/

### Nómina y laboral

- **CCSS cargas patronales 2026:** 26.83%
- **Factor días/mes para cesantía:** 30.42 (NUNCA use 30 redondeado)
- **Factor días laborales:** 23.83
- **Escala cesantía (art. 29 Código de Trabajo):** 19.5 / 20 / 20.5 / 21 / 21.24 / 21.5 / 22 / 22 días por año de servicio
- **Salario base para multas 2026:** ₡462,200 (según Circular N.° 246-2025)
- **Moneda:** ₡ (CRC), siempre con el símbolo
- **Impuesto sobre la renta de salarios:** se aplica directo al salario BRUTO según el Decreto Ejecutivo N° 45333-H. NO deduzca la cotización CCSS del trabajador antes de aplicar los tramos.

### Marco legal relevante

- **Ley Concursal:** Ley N° 9957, vigente desde el 1 de diciembre de 2021. Reemplazó el régimen de quiebra/síndico. Toda referencia al marco anterior es un error.
- **Facturador gratuito del gobierno:** TicoFactura (competidor de referencia cuando se comparan opciones)

### Fuentes oficiales permitidas para citar

- Ministerio de Hacienda: hacienda.go.cr
- CCSS: ccss.sa.cr
- MTSS: mtss.go.cr
- Procuraduría General de la República: pgrweb.go.cr
- Consejo Nacional de Salarios (CNS)
- SICOP (para contratación pública)
- Siempre Al Día Costa Rica (interpretativa, uso para verificación cruzada): siemprealdia.co/costa-rica/

NO cite medios colombianos, mexicanos ni dominicanos como fuente para contenido CR.

---

## 4. UTMs obligatorias en TODO CTA

Todo enlace a un producto o lead magnet lleva este bloque UTM sin excepción:

```
utm_source=blog_alegra
utm_medium=referral
utm_campaign=cri_tmd_content
utm_content=articulo   (o cta-final, o lead-magnet-<nombre>)
utm_term=<keyword-principal-en-kebab-case>
```

**La URL base siempre incluye "www":**

```
https://www.alegra.com/costarica/<producto>/?utm_source=blog_alegra&utm_medium=referral&utm_campaign=cri_tmd_content&utm_content=cta-final&utm_term=tribu-cr
```

**Landings comerciales por producto — SOLO las que Alegra tiene en Costa Rica:**

| Landing | ¿Existe en CR? |
|---|---|
| Alegra Contabilidad: `www.alegra.com/costarica/contabilidad/` | ✅ 200 |
| Alegra Facturación: `www.alegra.com/costarica/facturacion-electronica/` | ✅ 200 |
| Alegra ERP: `www.alegra.com/costarica/erp/` | ✅ 200 |
| Alegra POS: `www.alegra.com/costarica/pos/` | ✅ 200 |
| Alegra IA: `www.alegra.com/costarica/ia/` | ✅ 200 |
| ~~Alegra Nómina: `www.alegra.com/costarica/nomina/`~~ | ❌ **404 — no existe en CR** |
| ~~Alegra POS: `www.alegra.com/costarica/punto-de-venta/`~~ | ❌ **404 — usar `/pos/`** |

> ⚠️ **Alegra no vende los mismos productos en todos los mercados.** En Costa Rica
> **no hay Nómina**. Un artículo sobre planilla o salarios **no puede** ofrecer "Alegra
> Nómina", ni enlazarla: el enlace da 404 y la promesa es falsa. El ángulo honesto en
> esos temas es la contabilidad del costo laboral, no el cálculo de planilla.
> Verificado con HTTP real el 2026-10-07; `scripts/qa.py` bloquea cualquier enlace a
> una landing que no exista.

El link del bloque #TipAlegra **siempre** apunta a landing comercial, NUNCA a ayuda.alegra.com. El Help Center se cita solo para flujos muy específicos ("ver cómo hacer X paso a paso en Alegra") y va como botón secundario, no como CTA principal.

---

## 5. Estructura narrativa por artículo

Todo artículo IE CRI sigue esta arquitectura. Las excepciones deben justificarse en el brief previo.

1. **Intro (3 párrafos máx):** Contextualiza el tema con cifras verificadas 2026 y menciona qué va a encontrar el lector.
2. **Respuesta rápida:** Un bloque `box` con `grid-4` (ver sección 7) en los primeros 300 palabras. Optimiza para citación en LLMs y featured snippet.
3. **H2 "¿Qué es [concepto]?"**: Definición y aclaraciones de concepto. Incluye un `alert` con la distinción clave.
4. **H2 "¿Qué debe tener en cuenta?"**: Componentes, requisitos o condiciones. Usa `grid-3` de cards soft.
5. **H2 "Datos / cifras clave para 2026"**: Parámetros numéricos relevantes (SMMLV equivalente, CCSS, factores, formularios) en `grid-4`.
6. **H2 "Fórmulas / cálculos"**: Si aplica. Tabla estilizada con fórmula por concepto y un `warning` sobre errores comunes.
7. **H2 "Ejemplo práctico"**: Caso real con cifras CR en bloques `formula` destacados en gradiente navy.
8. **H2 "Casos especiales"**: Variantes (salario variable, por días, doméstico, contrato indefinido vs fijo).
9. **H2 "Paso a paso"**: Bloque `box` con `steps` numerados (3-8 pasos).
10. **H2 "Errores frecuentes"**: Tabla con 5-8 errores + por qué + cómo controlarlo. Opcional pero muy recomendado.
11. **H2 "Checklist antes de [acción]"**: Bloque `box` con lista de `check` items.
12. **H2 CTA al producto:** Bloque `cta` con botón primario `lime` + secundario outline. Mensaje desde el ángulo del empresario (automatización, tranquilidad, cumplimiento), no desde el ángulo técnico.
13. **H2 "Preguntas frecuentes":** 5-8 FAQs en formato `h3`. El contenido DEBE coincidir con el schema `FAQPage` que se publica. Máximo 8.
14. **H2 "Fuentes oficiales":** Lista de 5-8 enlaces oficiales con `target="_blank"` y `rel="noopener"`.
15. **Bloque "En resumen":** `box` con `grid-4` resumiendo los 4 puntos clave del artículo. Cierre antes de FAQs o relacionados.
16. **H2 "También puede interesarle en IE Costa Rica":** 4-6 enlaces internos en `related` grid-2.

### Reglas de headings

- Máximo **8 H2** en total.
- H3 solo dentro de FAQs y de Casos especiales.
- NUNCA emojis en H1, H2 o H3.

---

## 6. Sistema de diseño HTML — carga el CSS una vez

Cada artículo abre con un bloque `wp:html` que declara el CSS wrapper. El resto de componentes HTML del artículo quedan envueltos en `<div class="ie-cri-<slug>">...</div>` para que los estilos apliquen.

### Slug del wrapper

Patrón: `ie-cri-<slug-corto>`. Ejemplos correctos:
- `ie-cri-tribu-cr-cierre`
- `ie-cri-aguinaldo`
- `ie-cri-salario-minimo`
- `ie-cri-liquidacion-laboral`

El slug se genera a partir de la keyword principal del artículo.

### Regla crítica del slug: SIN años, SIN números

Los slugs — tanto el del wrapper CSS como el de la URL del artículo en WordPress — **nunca llevan años ni números**. Esta regla es innegociable y aplica a todo el pipeline IE CRI.

**Por qué:**

- Un slug con año queda obsoleto el 1 de enero siguiente y requiere redirect 301 o pérdida de autoridad SEO.
- Los slugs perennes acumulan backlinks y señales de ranking sostenidas en el tiempo.
- Google interpreta números/años en slug como señal de contenido fechado, lo que reduce la relevancia percibida cuando el año queda atrás.
- Un artículo que se actualiza anualmente (aguinaldo, salario mínimo, cesantía) mantiene su URL perenne y solo cambia el contenido y el H1 visible — así preserva todo el link juice histórico.

**Ejemplos:**

| Correcto | Incorrecto |
|---|---|
| `ie-cri-aguinaldo` | `ie-cri-aguinaldo-2026` |
| `ie-cri-salario-minimo` | `ie-cri-salario-minimo-2026` |
| `ie-cri-declarar-iva-tribu-cr` | `ie-cri-declarar-iva-tribu-cr-2026` |
| `ie-cri-liquidacion-laboral` | `ie-cri-liquidacion-laboral-2026` |
| `ie-cri-reforma-laboral` | `ie-cri-ley-9957` |
| `ie-cri-renta-personas-juridicas` | `ie-cri-renta-pj-formulario-102` |

**Lo mismo aplica al slug de URL del artículo en WordPress:**

| Correcto (URL del post) | Incorrecto |
|---|---|
| `blog.alegra.com/costa-rica/calcular-aguinaldo/` | `blog.alegra.com/costa-rica/calcular-aguinaldo-2026/` |
| `blog.alegra.com/costa-rica/salario-minimo/` | `blog.alegra.com/costa-rica/salario-minimo-2026/` |
| `blog.alegra.com/costa-rica/declarar-d-150/` | `blog.alegra.com/costa-rica/declarar-d-150-formulario-150/` |

**Dónde SÍ puede aparecer el año o el número:**

- En el H1 visible del artículo ("Cómo calcular el aguinaldo en Costa Rica 2026")
- En el meta title ("Aguinaldo en Costa Rica: cálculo con cifras 2026")
- En el cuerpo del artículo cuando se cita una cifra, fecha o referencia normativa
- En la fecha de publicación / actualización del post
- En el UTM `utm_term` cuando la keyword principal lo requiere ocasionalmente

Lo que importa es que la URL del artículo y el slug del wrapper CSS permanezcan perennes. El año vive solo en el contenido mutable, no en el identificador permanente.

### CSS completo (pegar una sola vez en el PRIMER bloque wp:html)

```html
<!-- wp:html -->
<div class="ie-cri-<slug>">
<style>
.ie-cri-<slug>{
  --navy:#123047; --navy2:#0c2237;
  --teal:#009f95; --aqua:#00d6bc; --lime:#a8e62e;
  --light:#f5fbfb; --border:#d5ebe9;
  --text:#26384d; --muted:#667587;
  --yellow:#fff7e5; --red:#fff0ef;
  --redstrong:#e64150; --green:#f5fbe9;
  font-family:inherit; color:var(--text);
}
.ie-cri-<slug> *{box-sizing:border-box}
.ie-cri-<slug> .box{margin:28px 0; overflow:hidden; border:1px solid var(--border); border-radius:16px; background:#fff; box-shadow:0 8px 24px rgba(18,48,71,.06);}
.ie-cri-<slug> .head{padding:22px 26px; background:linear-gradient(135deg,var(--navy),#16576c); color:#fff;}
.ie-cri-<slug> .head h3{margin:0 0 6px; color:#fff; font-size:22px; line-height:1.3;}
.ie-cri-<slug> .head p{margin:0; color:#fff; opacity:.93;}
.ie-cri-<slug> .body{padding:24px 26px}
.ie-cri-<slug> .tag{display:inline-block; margin-bottom:10px; padding:5px 11px; border-radius:30px; background:var(--lime); color:var(--navy); font-size:12px; font-weight:800; text-transform:uppercase;}
.ie-cri-<slug> .grid-2,.ie-cri-<slug> .grid-3,.ie-cri-<slug> .grid-4{display:grid; gap:14px;}
.ie-cri-<slug> .grid-2{grid-template-columns:repeat(2,minmax(0,1fr))}
.ie-cri-<slug> .grid-3{grid-template-columns:repeat(3,minmax(0,1fr))}
.ie-cri-<slug> .grid-4{grid-template-columns:repeat(4,minmax(0,1fr))}
.ie-cri-<slug> .card{padding:18px; border:1px solid var(--border); border-radius:13px; background:#fff;}
.ie-cri-<slug> .card.soft{background:var(--light)}
.ie-cri-<slug> .card.lime{background:var(--green); border-color:#dceaa9;}
.ie-cri-<slug> .card.yellow{background:var(--yellow); border-color:#efdc94;}
.ie-cri-<slug> .card.red{background:var(--red); border-color:#f0c6c9;}
.ie-cri-<slug> .card strong{display:block; margin-bottom:6px; color:var(--navy);}
.ie-cri-<slug> .big{display:block; margin:4px 0; color:var(--teal); font-size:23px; line-height:1.15; font-weight:800;}
.ie-cri-<slug> .alert,.ie-cri-<slug> .warning,.ie-cri-<slug> .danger,.ie-cri-<slug> .success{margin:24px 0; padding:20px 22px; border-radius:0 12px 12px 0;}
.ie-cri-<slug> .alert{background:#effaf9; border-left:5px solid var(--teal);}
.ie-cri-<slug> .warning{background:var(--yellow); border-left:5px solid #f0b323;}
.ie-cri-<slug> .danger{background:var(--red); border-left:5px solid var(--redstrong);}
.ie-cri-<slug> .success{background:var(--green); border-left:5px solid var(--lime);}
.ie-cri-<slug> .table-wrap{margin:22px 0; overflow-x:auto; border:1px solid var(--border); border-radius:14px;}
.ie-cri-<slug> table{width:100%; min-width:760px; border-collapse:collapse; margin:0;}
.ie-cri-<slug> th{padding:13px 14px; background:var(--navy); color:#fff; text-align:left;}
.ie-cri-<slug> td{padding:13px 14px; border-bottom:1px solid #e4eeee; vertical-align:top;}
.ie-cri-<slug> tr:nth-child(even) td{background:#fafdfd;}
.ie-cri-<slug> tr:last-child td{border-bottom:0;}
.ie-cri-<slug> .formula{margin:18px 0; padding:21px; border-radius:14px; background:linear-gradient(135deg,var(--navy),#16576c); color:#fff; text-align:center; font-size:19px; line-height:1.5; font-weight:800;}
.ie-cri-<slug> .formula small{display:block; margin-top:7px; font-size:13px; font-weight:400; opacity:.9;}
.ie-cri-<slug> .step{display:flex; gap:14px; align-items:flex-start; margin-bottom:18px;}
.ie-cri-<slug> .step:last-child{margin-bottom:0}
.ie-cri-<slug> .num{width:42px; height:42px; flex:none; display:flex; align-items:center; justify-content:center; border-radius:50%; background:linear-gradient(135deg,var(--teal),var(--aqua)); color:#fff; font-weight:800;}
.ie-cri-<slug> .step h4{margin:1px 0 4px; color:var(--navy);}
.ie-cri-<slug> .step p{margin:0}
.ie-cri-<slug> .check{margin-bottom:10px; padding:15px 16px; border-radius:11px; border-left:4px solid var(--teal); background:#fff;}
.ie-cri-<slug> .check:last-child{margin-bottom:0}
.ie-cri-<slug> .cta{margin:32px 0; padding:29px; border-radius:17px; background:linear-gradient(135deg,var(--navy),#008f7a); color:#fff;}
.ie-cri-<slug> .cta h3{margin:0 0 9px; color:#fff; font-size:24px;}
.ie-cri-<slug> .cta p{margin:0 0 18px; color:#fff;}
.ie-cri-<slug> .cta a{display:inline-block; padding:12px 20px; border-radius:8px; background:var(--lime); color:var(--navy); font-weight:800; text-decoration:none;}
.ie-cri-<slug> .cta-secondary{display:inline-block; margin-left:8px; padding:11px 18px; border:1px solid rgba(255,255,255,.55); border-radius:8px; color:#fff; text-decoration:none; font-weight:700;}
.ie-cri-<slug> .related{display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:14px;}
.ie-cri-<slug> .related a{display:block; height:100%; padding:18px; border:1px solid var(--border); border-radius:13px; color:var(--navy); text-decoration:none; font-weight:800;}
.ie-cri-<slug> .related small{display:block; margin-top:6px; color:var(--muted); font-weight:400; line-height:1.45;}
@media(max-width:780px){
  .ie-cri-<slug> .grid-2,.ie-cri-<slug> .grid-3,.ie-cri-<slug> .grid-4,.ie-cri-<slug> .related{grid-template-columns:1fr;}
  .ie-cri-<slug> .head,.ie-cri-<slug> .body{padding:20px;}
  .ie-cri-<slug> .cta-secondary{display:block; margin:10px 0 0; text-align:center;}
}
</style>
</div>
<!-- /wp:html -->
```

Reemplace `<slug>` por el slug específico del artículo en TODAS las apariciones (son muchas — hágalo con buscar/reemplazar antes de pegar).

---

## 7. Los 11 componentes visuales

Cada componente va en su propio bloque `wp:html` envuelto en el `<div class="ie-cri-<slug>">`. Mezcle 3-6 componentes por artículo según el tipo de contenido.

### 7.1 box + head + body (contenedor principal)

Úselo para: respuesta rápida, caso práctico, checklist, resumen final, procesos.

```html
<div class="ie-cri-<slug>">
<div class="box">
  <div class="head">
    <span class="tag">Respuesta rápida</span>
    <h3>¿Qué cambia con TRIBU-CR en 2026?</h3>
    <p>Formularios nuevos, nuevo portal y nuevas obligaciones de reporte.</p>
  </div>
  <div class="body">
    <!-- contenido: grid, steps, checks, etc. -->
  </div>
</div>
</div>
```

### 7.2 grid-2 / grid-3 / grid-4 con cards

4 variantes de card: `soft` (fondo gris claro, uso general), `lime` (verde, énfasis positivo), `yellow` (amarillo, atención), `red` (rojo, error o riesgo).

```html
<div class="ie-cri-<slug>">
<div class="grid-4">
  <div class="card soft"><strong>Portal</strong><span class="big">TRIBU-CR</span>Reemplazó al ATV en octubre 2025.</div>
  <div class="card soft"><strong>IVA</strong><span class="big">D-150</span>Mensual; antes era D-104.</div>
  <div class="card soft"><strong>Renta jurídica</strong><span class="big">Form. 102</span>Anual; antes era D-101.</div>
  <div class="card lime"><strong>Información anual</strong><span class="big">Form. 270</span>Reemplaza D-151, con prórroga a junio.</div>
</div>
</div>
```

### 7.3 alert (concepto clave)

Fondo cian claro, borde teal. Para aclaraciones conceptuales importantes.

```html
<div class="ie-cri-<slug>">
<div class="alert">
  <strong>TRIBU-CR ≠ ATV.</strong> TRIBU-CR es el nuevo portal operativo de Hacienda. Toda referencia a formularios D-104, D-101, D-105, D-151 o D-103 en artículos existentes es un error que usted debe corregir.
</div>
</div>
```

### 7.4 warning (advertencia operativa)

Fondo amarillo, borde naranja. Para errores comunes o cifras fáciles de confundir.

```html
<div class="ie-cri-<slug>">
<div class="warning">
  <strong>No confunda cesantía con auxilio de cesantía.</strong> La cesantía en Costa Rica se calcula con la escala año-por-año del artículo 29 del Código de Trabajo (19.5, 20, 20.5, 21, 21.24, 21.5, 22, 22 días) y el factor de días es 30.42, no 30.
</div>
</div>
```

### 7.5 danger (error grave con riesgo de multa)

Fondo rojo claro, borde rojo fuerte. Para errores estructurales que pueden costar multas.

```html
<div class="ie-cri-<slug>">
<div class="danger">
  <strong>Corrección importante:</strong> el impuesto sobre la renta se aplica directo al salario bruto según el Decreto 45333-H. No deduzca la cotización CCSS del trabajador antes de aplicar los tramos.
</div>
</div>
```

### 7.6 success (confirmación de buena práctica)

Fondo verde claro, borde lima. Para confirmar interpretación correcta.

```html
<div class="ie-cri-<slug>">
<div class="success">
  <strong>Correcto:</strong> la Ley Concursal 9957 (vigente desde el 1 de diciembre de 2021) reemplazó el régimen de quiebra/síndico. En 2026, los procesos concursales se rigen por este marco.
</div>
</div>
```

### 7.7 formula (cálculo destacado)

Gradiente navy, texto blanco centrado. Para fórmulas aplicadas al caso CR.

```html
<div class="ie-cri-<slug>">
<div class="formula">
(₡850.000 × 270 días) ÷ 360 = ₡637.500
<small>Cesantía proporcional de un empleado con 9 meses de servicio</small>
</div>
</div>
```

### 7.8 step (procesos numerados)

Círculo con número en gradiente teal→aqua. Para procesos de 3-8 pasos.

```html
<div class="ie-cri-<slug>">
<div class="box">
  <div class="head"><span class="tag">Proceso recomendado</span><h3>Declarar IVA en TRIBU-CR</h3></div>
  <div class="body">
    <div class="step"><div class="num">1</div><div><h4>Ingresar a TRIBU-CR</h4><p>Use su cuenta OVI con autenticación de segundo factor.</p></div></div>
    <div class="step"><div class="num">2</div><div><h4>Seleccionar Formulario D-150</h4><p>Elija el período fiscal correspondiente al mes a declarar.</p></div></div>
    <div class="step"><div class="num">3</div><div><h4>Completar los montos</h4><p>Ventas gravadas al 13%, exentas, créditos fiscales y notas de crédito.</p></div></div>
    <div class="step"><div class="num">4</div><div><h4>Validar y presentar</h4><p>Revise el detalle antes de confirmar. El sistema genera la constancia.</p></div></div>
  </div>
</div>
</div>
```

### 7.9 check (checklist de verificación)

Borde izquierdo teal, fondo blanco. Para listas de verificación previa.

```html
<div class="ie-cri-<slug>">
<div class="box">
  <div class="head"><span class="tag">Checklist previo</span><h3>Antes de presentar el D-150</h3></div>
  <div class="body">
    <div class="check"><strong>☐ Facturación electrónica:</strong> todas las facturas del mes están emitidas y aceptadas.</div>
    <div class="check"><strong>☐ Notas de crédito:</strong> contabilizadas en el período correcto.</div>
    <div class="check"><strong>☐ Créditos fiscales:</strong> comprobantes de compra con derecho a crédito identificados.</div>
    <div class="check"><strong>☐ Exentas y no sujetas:</strong> clasificadas correctamente según la normativa.</div>
  </div>
</div>
</div>
```

### 7.10 table-wrap (tabla estilizada)

Header navy, filas alternadas, scroll horizontal en móvil.

```html
<div class="ie-cri-<slug>">
<div class="table-wrap">
<table>
<thead><tr><th>Antiguo (ATV)</th><th>Nuevo (TRIBU-CR)</th><th>Concepto</th><th>Frecuencia</th></tr></thead>
<tbody>
<tr><td><strong>D-104</strong></td><td>D-150</td><td>IVA</td><td>Mensual</td></tr>
<tr><td><strong>D-101</strong></td><td>Form. 101 (PF) / 102 (PJ) / 103 (PP)</td><td>Renta</td><td>Anual</td></tr>
<tr><td><strong>D-151</strong></td><td>Form. 270</td><td>Información anual</td><td>Anual (prórroga jun 2026)</td></tr>
</tbody>
</table>
</div>
</div>
```

### 7.11 cta (bloque de conversión)

Gradiente navy→verde teal. Botón primario lime + secundario outline. Un solo CTA por artículo (al final).

```html
<div class="ie-cri-<slug>">
<div class="cta">
  <h3>Automatice su declaración de IVA en TRIBU-CR</h3>
  <p>Con <strong>Alegra Contabilidad</strong> usted emite facturas, lleva sus libros y prepara el D-150 desde una sola plataforma.</p>
  <a href="https://www.alegra.com/costarica/contabilidad/?utm_source=blog_alegra&utm_medium=referral&utm_campaign=cri_tmd_content&utm_content=cta-final&utm_term=tribu-cr">Pruebe Alegra Contabilidad gratis 15 días</a>
  <a class="cta-secondary" href="https://ayuda.alegra.com/">Ver cómo declarar IVA en Alegra</a>
</div>
</div>
```

### Bonus: related (interlinks al cierre)

```html
<div class="ie-cri-<slug>">
<div class="related">
  <a href="https://blog.alegra.com/costa-rica/calcular-aguinaldo/">Cómo calcular el aguinaldo en Costa Rica<small>Fórmula, ejemplo con cifras 2026 y controles antes de pagar.</small></a>
  <a href="https://blog.alegra.com/costa-rica/salario-minimo/">Salario mínimo 2026 en Costa Rica<small>Tabla por categoría CNS y vigencia.</small></a>
  <a href="https://blog.alegra.com/costa-rica/liquidacion-laboral/">Liquidación laboral en Costa Rica<small>Factores 30.42 y 23.83, cesantía por escala y ejemplo.</small></a>
</div>
</div>
```

---

## 8. Calidad del contenido

Un artículo IE CRI aprobado cumple estas 5 pruebas:

### Profundidad real

El artículo no se limita a repetir la definición. Explica el "por qué", el "cómo cambia según el caso", los errores comunes y las implicaciones prácticas para el negocio del lector. Mide profundidad por la cantidad de preguntas que resuelve, no por el conteo de palabras.

### Datos verificados

Cada cifra tiene fuente oficial. Cada formulario está en versión TRIBU-CR vigente. Cada norma citada tiene número y año. Si una afirmación no se puede respaldar con una fuente oficial de la sección 3, se omite o se marca con lenguaje hedge ("según el proyecto de reforma", "a la fecha de publicación").

### Utilidad accionable

El lector termina el artículo sabiendo qué hacer. Si el tema es un trámite, hay pasos. Si es un cálculo, hay fórmula y ejemplo con cifras. Si es una decisión, hay criterios claros. Un artículo que termina en "consulte a un profesional" sin dar herramientas es un fracaso.

### Experiencia visual rica

Mínimo 3 componentes visuales ricos (no solo párrafos). Para un artículo técnico, apunte a 6-8 componentes. Esto rompe la monotonía del texto plano, mejora la legibilidad en móvil y aumenta el tiempo de permanencia (señal SEO).

### Ángulo empresario, no contador

El artículo habla al dueño del negocio sobre cumplimiento, ahorro de tiempo, tranquilidad y evitar riesgos — NO al contador sobre la técnica fiscal pura. Ejemplos sectoriales (restaurante, consultorio, taller, retail) ayudan a aterrizar.

---

## 9. Workflow de 8 gates (no-negociable)

Antes de publicar, el artículo pasa por estos 8 gates en orden. Esto está en el `workflow-and-standards.md` del Proyecto IE CRI.

1. **Lectura de skills aplicables** (esta skill + skills secundarias según tema).
2. **Chequeo de canibalización** con múltiples búsquedas `ewpa/get-posts` usando variantes de la keyword principal.
3. **Keyword research + análisis de SERP vacancy** vía Ahrefs y `serp-overview`.
4. **Brief SEO/aprobación — ESPERAR sign-off humano antes de redactar.** Este gate es crítico; evita horas de retrabajo si la dirección estratégica es incorrecta.
5. **Draft a WordPress** con `ewpa/create-post` en status `draft`. NUNCA directo a `publish` sin revisión Liz.
6. **RankMath metadata + schema dual.** Dos calls separados: BlogPosting (`isPrimary: true` dentro de `metadata`) + FAQPage (`isPrimary: false`). La `mainEntity` del FAQPage requiere el array completo en cada update.
7. **Cache purge** coordinado con Dana post-publicación.
8. **Entregar tags + RankMath focus keyword como plain text** para entrada manual.

---

## 10. Checklist pre-publicación

Verifique todos estos puntos antes de pasar el artículo del status "borrador IA" al status "listo para revisión Liz". Fallo en los puntos críticos = NO publicar.

### Críticos (si falla alguno, NO publicar)

- [ ] Cero voseo, cero tuteo. USTED en TODO el artículo (cuerpo, CTAs, FAQs, notas).
- [ ] Cero "pyme/pymes" como sustantivo en cuerpo.
- [ ] Toda cifra tributaria verificada contra la sección 3 de esta skill.
- [ ] Formularios en versión TRIBU-CR vigente (D-150, Form. 101/102/103, Form. 270), NO en versión antigua ATV.
- [ ] UTMs completas con `utm_campaign=cri_tmd_content` y URL destino con "www".
- [ ] Cero mención a DIAN, SAT, DGII o AEAT.
- [ ] Schema dual configurado (BlogPosting primary + FAQPage secondary, dos calls).
- [ ] Fuente oficial citada en TODO dato normativo.
- [ ] Slug del wrapper CSS SIN años ni números (perenne).
- [ ] Slug de URL del post en WordPress SIN años ni números (perenne).

### Importantes (si falla, puede publicar pero marcar en el QA)

- [ ] CSS wrapper declarado una sola vez en el PRIMER `wp:html` del artículo.
- [ ] Mínimo 3 componentes visuales ricos usados.
- [ ] Respuesta rápida (`box` con `grid-4`) en los primeros 300 palabras.
- [ ] 5-8 FAQs en `h3`, con contenido coincidente con `FAQPage` schema.
- [ ] Máximo 8 H2 en total.
- [ ] 1-2 bloques `warning` o `alert` con dato verificado.
- [ ] Sección "Fuentes oficiales" con 5-8 enlaces.
- [ ] Bloque "En resumen" al cierre.
- [ ] CTA final con producto Alegra y UTMs correctas.
- [ ] `related` con 4-6 enlaces al cierre.

### Nice-to-have

- [ ] Lead magnet con `popup-leadmagnet-alegra` si el tema aplica.
- [ ] Alt text con keyword en la imagen destacada placeholder.
- [ ] Interlinks internos durante el cuerpo (3-5) además del bloque `related` final.
- [ ] Fórmula destacada si el tema incluye cálculos.

---

## 11. Lo que esta skill NO hace

Para evitar que la skill se infle o pise otras, delega estas tareas:

- **Carruseles IG/LinkedIn derivados:** usa `alegra-carrusel-cri`
- **Lead magnet / popup HubSpot:** usa `popup-leadmagnet-alegra`
- **Widget interactivo de prompt IA:** usa `estrategia-de-prompt-dentro-contenido`
- **Calculadoras interactivas gateadas:** usa `ie-calculadora`
- **Audit SEO on-page profunda:** usa `on-page-seo-auditor`
- **Validación fiscal profunda:** usa `alegra-audit-fiscal`
- **Dolores reales de usuarios para respaldar afirmaciones:** usa `alegra-insights-usuarios`
- **Datos de producto Alegra (ROI, adopción):** usa `alegra-core-features-intelligence`
- **Análisis regulatorio profundo de una norma nueva:** usa `regulatory-analysis`
- **Contenido para SAD CRI (contador tico):** usa `redaccion-articulos-sad-cri`
- **Contenido para otros países IE (COL, MEX, DOM, VEN):** usa la skill del país correspondiente

Esta skill asume que `alegra-base` (voz general Alegra) y `alegra-blog-ie` (reglas generales IE) ya fueron cargadas antes. Las reglas CR de esta skill sobrescriben cualquier conflicto con esas skills generales.
