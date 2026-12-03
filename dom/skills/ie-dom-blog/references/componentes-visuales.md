# Sistema visual de componentes — IE DOM

Los artículos de República Dominicana usan los mismos **bloques estructurales ricos** que
IE Costa Rica, pero con la **paleta medida del blog DOM**. No se copia el CSS de CRI: sus
colores (`#123047`, `#009F95`, `#A8E62E`, `#00D6BC`) no aparecen en ninguno de los 101
artículos dominicanos de 2026 y delatarían el artículo como ajeno al sitio.

## Regla de forma

1. **Un componente = un bloque `wp:html`.**
2. Los estilos van **en línea**, atributo por atributo. El 80 % del blog DOM no declara
   `<style>`; el componente tiene que verse bien sin hoja compartida.
3. `data-ie="…"` es el marcador inerte que el QA usa para identificar el bloque.
4. El ancho se deja al contenedor del tema: **nunca** `width` fijo ni `position:absolute`.

## Paleta

| Uso | Hex |
|---|---|
| Navy — fondo de cabecera, CTA, fórmula | `#0d1f3c` |
| Teal — acento, borde de respuesta rápida, enlaces | `#00c9a7` |
| Menta — fondo de respuesta rápida y resumen | `#e0f7f4` |
| Crema — fondo de alerta | `#fffbe6` |
| Ámbar — borde de alerta / advertencia suave | `#ffc107` |
| Rojo — borde de advertencia grave | `#ef4444`, fondo `#fef2f2` |
| Verde profundo — CTA alternativo | `#007a63` |
| Slate — texto secundario | `#334155` |
| Línea — bordes | `#e2e8f0` |

## Los 11 componentes

| # | Componente | `data-ie` | Cuándo |
|---|---|---|---|
| 1 | Caja de respuesta rápida | `respuesta-rapida` | Primeros 300 palabras, siempre |
| 2 | Alerta | `alerta` | Dato clave que se puede pasar por alto |
| 3 | Advertencia | `advertencia` | Error con riesgo de multa o incumplimiento |
| 4 | Confirmación | `exito` | Cerrar una interpretación correcta |
| 5 | Fórmula | `formula` | Cálculo destacado con cifras |
| 6 | Pasos | `pasos` | Proceso secuencial de 3-8 pasos |
| 7 | Checklist | `checklist` | Verificación previa a un trámite |
| 8 | Tabla | — | Bloque nativo `wp:table` |
| 9 | CTA | `cta` | Cierre, un botón primario |
| 10 | Enlaces internos | `enlace-interno` | 4-6 interlinks antes de las fuentes |
| 11 | Resumen | `resumen` | «En resumen» antes del CTA |

---

## 1. Respuesta rápida — la caja con cabecera y tarjetas

Es el componente que más cambia el aspecto del artículo. Cabecera navy con etiqueta,
y debajo una rejilla de tarjetas con la cifra clave en grande.

```html
<!-- wp:html -->
<div data-ie="respuesta-rapida" style="margin:28px 0;border:1px solid #e2e8f0;border-radius:16px;overflow:hidden;background:#fff;box-shadow:0 8px 24px rgba(13,31,60,.06)">
  <div style="padding:22px 26px;background:linear-gradient(135deg,#0d1f3c,#16576c);color:#fff">
    <span style="display:inline-block;margin-bottom:10px;padding:5px 11px;border-radius:30px;background:#00c9a7;color:#0d1f3c;font-size:12px;font-weight:800;text-transform:uppercase">Respuesta rápida</span>
    <h3 style="margin:0 0 6px;color:#fff;font-size:22px;line-height:1.3">¿Cuánto se paga de ISR en 2026?</h3>
    <p style="margin:0;color:#fff;opacity:.93">Exento hasta RD$416.220 anuales; el excedente tributa 15 %, 20 % o 25 %.</p>
  </div>
  <div style="padding:24px 26px">
    <div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px">
      <div style="min-width:0;padding:18px 20px;border:1px solid #e2e8f0;border-radius:13px;background:#e0f7f4"><div style="margin-bottom:8px;color:#0d1f3c;font-size:14px;line-height:1.35;font-weight:700">Exención</div><div style="margin-bottom:5px;color:#007a63;font-size:clamp(19px,3.4vw,23px);line-height:1.2;font-weight:800;letter-spacing:-.2px;overflow-wrap:anywhere">RD$416.220</div><div style="color:#475569;font-size:13px;line-height:1.4">al año (RD$34.685 al mes)</div></div>
      <div style="min-width:0;padding:18px 20px;border:1px solid #e2e8f0;border-radius:13px;background:#e0f7f4"><div style="margin-bottom:8px;color:#0d1f3c;font-size:14px;line-height:1.35;font-weight:700">Tramo 1</div><div style="margin-bottom:5px;color:#007a63;font-size:clamp(19px,3.4vw,23px);line-height:1.2;font-weight:800;letter-spacing:-.2px;overflow-wrap:anywhere">15 %</div><div style="color:#475569;font-size:13px;line-height:1.4">sobre el excedente</div></div>
      <div style="min-width:0;padding:18px 20px;border:1px solid #e2e8f0;border-radius:13px;background:#e0f7f4"><div style="margin-bottom:8px;color:#0d1f3c;font-size:14px;line-height:1.35;font-weight:700">Tramo 2</div><div style="margin-bottom:5px;color:#007a63;font-size:clamp(19px,3.4vw,23px);line-height:1.2;font-weight:800;letter-spacing:-.2px;overflow-wrap:anywhere">20 %</div><div style="color:#475569;font-size:13px;line-height:1.4">con cuota fija de RD$31.216</div></div>
      <div style="min-width:0;padding:18px 20px;border:1px solid #e2e8f0;border-radius:13px;background:#e0f7f4"><div style="margin-bottom:8px;color:#0d1f3c;font-size:14px;line-height:1.35;font-weight:700">Tramo 3</div><div style="margin-bottom:5px;color:#007a63;font-size:clamp(19px,3.4vw,23px);line-height:1.2;font-weight:800;letter-spacing:-.2px;overflow-wrap:anywhere">25 %</div><div style="color:#475569;font-size:13px;line-height:1.4">con cuota fija de RD$79.776</div></div>
    </div>
  </div>
</div>
<!-- /wp:html -->
```

**Reglas**: exactamente **2 columnas** (`repeat(2,minmax(0,1fr))`) y 2 a 4 tarjetas.
Nunca `repeat(4,…)`: la columna del blog deja ~115 px útiles por tarjeta y un importe
como `RD$16,993.20` a 23 px necesita ~166 px, así que el `overflow:hidden` del contenedor
recorta el último dígito (`RD$16,993.2`, `RD$29,988.0`) y las tarjetas quedan
desalineadas. La cifra usa `clamp(19px,3.4vw,23px)` y cada tarjeta lleva `min-width:0`;
la etiqueta va en un `div` de 14 px (no `strong`) para que la tarjeta mida igual con
título de una o de dos líneas. La etiqueta de la cabecera es literalmente «Respuesta rápida».

## 2. Alerta

```html
<!-- wp:html -->
<div data-ie="alerta" style="margin:24px 0;padding:20px 22px;border-radius:0 12px 12px 0;background:#fffbe6;border-left:5px solid #ffc107">
  <p style="margin:0"><strong>Ojo con esto:</strong> el plazo del 15 de noviembre de 2026 aplica solo a micro, pequeñas y no clasificadas. Grandes y medianas ya están obligadas desde el 1 de noviembre.</p>
</div>
<!-- /wp:html -->
```

## 3. Advertencia

```html
<!-- wp:html -->
<div data-ie="advertencia" style="margin:24px 0;padding:20px 22px;border-radius:0 12px 12px 0;background:#fef2f2;border-left:5px solid #ef4444">
  <p style="margin:0"><strong>Error frecuente:</strong> el IR-13 no es la declaración de arrendamiento; es la anual del agente de retención de asalariados.</p>
</div>
<!-- /wp:html -->
```

## 4. Confirmación

```html
<!-- wp:html -->
<div data-ie="exito" style="margin:24px 0;padding:20px 22px;border-radius:0 12px 12px 0;background:#e0f7f4;border-left:5px solid #00c9a7">
  <p style="margin:0"><strong>Bien interpretado:</strong> la retención del 5 % en honorarios es computable: se acredita en el IR-2 del proveedor.</p>
</div>
<!-- /wp:html -->
```

## 5. Fórmula

```html
<!-- wp:html -->
<div data-ie="formula" style="margin:26px 0;padding:24px;border-radius:14px;background:linear-gradient(135deg,#0d1f3c,#16576c);color:#fff;text-align:center">
  <div style="font-size:21px;line-height:1.5;font-weight:800">(Salario mensual × 12) ÷ 12 = Regalía pascual</div>
  <div style="margin-top:9px;font-size:13px;font-weight:400;opacity:.9">Si el empleado no trabajó el año completo, se paga proporcional a los meses trabajados</div>
</div>
<!-- /wp:html -->
```

## 6. Pasos

```html
<!-- wp:html -->
<div data-ie="pasos" style="margin:26px 0">
  <div style="display:flex;gap:14px;align-items:flex-start;margin-bottom:18px">
    <div style="width:42px;height:42px;flex:none;display:flex;align-items:center;justify-content:center;border-radius:50%;background:linear-gradient(135deg,#00c9a7,#007a63);color:#fff;font-weight:800">1</div>
    <div><h4 style="margin:1px 0 4px;color:#0d1f3c">Reúne los comprobantes</h4><p style="margin:0">...</p></div>
  </div>
  <div style="display:flex;gap:14px;align-items:flex-start">
    <div style="width:42px;height:42px;flex:none;display:flex;align-items:center;justify-content:center;border-radius:50%;background:linear-gradient(135deg,#00c9a7,#007a63);color:#fff;font-weight:800">2</div>
    <div><h4 style="margin:1px 0 4px;color:#0d1f3c">Presenta el formulario</h4><p style="margin:0">...</p></div>
  </div>
</div>
<!-- /wp:html -->
```

## 7. Checklist

```html
<!-- wp:html -->
<div data-ie="checklist" style="margin:26px 0">
  <div style="margin-bottom:10px;padding:15px 16px;border-radius:11px;border-left:4px solid #00c9a7;background:#f8fafc">☑ El RNC está activo y sin suspensiones</div>
  <div style="padding:15px 16px;border-radius:11px;border-left:4px solid #00c9a7;background:#f8fafc">☑ La factura lleva el e-CF vigente</div>
</div>
<!-- /wp:html -->
```

## 8. Tabla

Bloque nativo. El estilo de cabecera navy va en la primera fila del `thead`:

```html
<!-- wp:table -->
<figure class="wp-block-table"><table><thead><tr><th>Tramo</th><th>Tasa</th><th>Cuota fija</th></tr></thead><tbody><tr><td>Hasta 416.220</td><td>0 %</td><td>—</td></tr><tr><td>416.220,01 – 624.329</td><td>15 %</td><td>—</td></tr></tbody></table></figure>
<!-- /wp:table -->
```

## 9. CTA

```html
<!-- wp:html -->
<div data-ie="cta" style="margin:32px 0;padding:29px;border-radius:17px;background:linear-gradient(135deg,#0d1f3c,#007a63);color:#fff">
  <h3 style="margin:0 0 9px;color:#fff;font-size:24px">Calcula el ISR de tu equipo sin hacer cuentas a mano</h3>
  <p style="margin:0 0 18px;color:#fff;opacity:.92">Alegra Contabilidad organiza tus operaciones y mantiene la información al día.</p>
  <a href="https://www.alegra.com/rdominicana/contabilidad/?utm_source=blog&amp;utm_medium=content&amp;utm_campaign=dom_tmd_content" style="display:inline-block;padding:12px 22px;border-radius:8px;background:#00c9a7;color:#0d1f3c;font-weight:800;text-decoration:none">Conoce Alegra Contabilidad</a>
</div>
<!-- /wp:html -->
```

## 10. Enlaces internos

```html
<!-- wp:html -->
<div data-ie="enlace-interno" style="margin:30px 0;padding:26px;border-radius:14px;background:#0d1f3c">
  <p style="margin:0 0 14px;color:#fff;font-weight:800;font-size:17px">También puede interesarte</p>
  <div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px">
    <a href="URL" style="display:block;padding:16px;border-radius:12px;background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.14);color:#00c9a7;text-decoration:none;font-weight:700">Título del artículo</a>
    <a href="URL" style="display:block;padding:16px;border-radius:12px;background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.14);color:#00c9a7;text-decoration:none;font-weight:700">Título del artículo</a>
  </div>
</div>
<!-- /wp:html -->
```

## 11. Resumen

```html
<!-- wp:html -->
<div data-ie="resumen" style="margin:30px 0;padding:24px;border-radius:14px;background:#e0f7f4;border:1px solid #b9ece2">
  <p style="margin:0 0 12px;color:#0d1f3c;font-weight:800;font-size:18px">En resumen</p>
  <ul style="margin:0;padding-left:20px">
    <li style="margin-bottom:8px">Exento hasta RD$416.220 anuales en 2026.</li>
    <li style="margin-bottom:8px">Desde 2027 el mínimo sube a RD$480.000 por la Ley 30-26.</li>
    <li>El recargo por mora bajó de 10 % a 3 % mensual.</li>
  </ul>
</div>
<!-- /wp:html -->
```

---

## Orden de cierre obligatorio

`resumen` → `cta` → `enlace-interno` → **fuentes oficiales**. Nada va después de las
fuentes. `scripts/qa.py` lo bloquea como crítico si se rompe.

## Qué mira el QA

`componentes_presentes()` en `scripts/qa.py` detecta cada bloque por `data-ie` o por su
firma de estilo, así que el marcador debe estar. Un artículo necesita como mínimo:
respuesta rápida (en las primeras 300 palabras), tabla, CTA, un bloque de alerta o
advertencia y enlaces internos.
