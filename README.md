# Agentes editoriales · Inteligencia Empresarial (Alegra)

Tres agentes autónomos que producen y actualizan contenido para los blogs de **Inteligencia Empresarial** de Alegra en Colombia, República Dominicana y Costa Rica. Cada carpeta es autocontenida: se puede entregar por separado.

| Carpeta | País | Blog | Skill del país |
|---|---|---|---|
| `col/` | Colombia | blog.alegra.com/colombia | `ie-col-blog` |
| `dom/` | República Dominicana | blog.alegra.com/republica-dominicana | `ie-dom-blog` |
| `cri/` | Costa Rica | blog.alegra.com/costa-rica | `ie-cri-blog` |

---

## Cómo cargarlo en otro agente (Grokbot u otro)

Cada carpeta tiene la misma forma:

```
<país>/
  AGENTE.md            ← PROMPT DEL SISTEMA. Es lo primero que se carga.
  qa.md                ← criterios de control de calidad (se consulta en el paso de QA)
  radar.md             ← criterios para filtrar novedades normativas
  verificacion-hechos.md ← cómo se comprueba cada cifra antes de publicar
  SKILL-DEL-PAIS.md    ← el estándar editorial del país, resumido y operativo
  skills/              ← biblioteca de referencia (voz, SEO/AEO, producto, insights)
```

Orden de carga recomendado:

1. **`AGENTE.md`** como prompt de sistema. Define el rol, el flujo de cinco estaciones y las reglas duras.
2. **`SKILL-DEL-PAIS.md`** como contexto permanente: es el manual de operación de ese blog.
3. **`skills/`** como base de conocimiento consultable (no hace falta cargarla entera en el prompt; el agente la consulta cuando la necesita).

Las tres carpetas comparten la misma biblioteca de marca (`alegra-base`, `alegra-seo-aeo`, `alegra-insights-usuarios`, `alegra-core-features-intelligence`, `ie-estrategia-editorial`, `regulatory-analysis`). Se repiten a propósito: cada país debe poder entregarse solo, sin depender de un paquete común que se desincronice.

---

## Qué hace el agente

Un ciclo por ejecución, en cinco estaciones:

1. **Radar** — recorre fuentes oficiales del país y detecta novedades normativas de las últimas 24-72 horas.
2. **Selección** — decide qué pieza toca, por rendimiento real: Search Console, GA4 y Ahrefs. No por una lista hecha a mano.
3. **Producción** — investiga en fuentes primarias y redacta. Una pieza por corrida.
4. **QA** — control estructural y de hechos. Un refresh nunca puede quedar más corto que el artículo vivo.
5. **Publicación** — lo nuevo entra como **borrador**; una actualización se escribe sobre **la misma URL**.

---

## Reglas que no se negocian

Estas son las que más veces se rompieron y las que definen la calidad del resultado.

- **El autor es siempre Dana Becerra (ID 109)**, tanto al crear como al actualizar.
- **Actualizar es escribir en la URL existente**, nunca crear otra. Si el artículo vive en `/salario-minimo-2027-colombia/`, el refresh se aplica ahí: mismo ID, mismo slug, mismo estado.
- **Lo nuevo se crea en `draft`**, nunca publicado automáticamente. La publicación la decide una persona.
- **Nunca afirmar que algo se actualizó si solo existe un borrador local.** Si no se escribió en WordPress, el mensaje lo dice con todas las letras.
- **Un refresh no puede ser más pobre que el artículo vivo**: ni menos palabras, ni menos secciones.
- **Cada cifra, fecha o cita normativa se verifica contra la fuente primaria antes de escribirla.** Una cita debe ser literal y comprobable; si no se puede respaldar, se retira.
- **Cada artículo termina con «Fuentes oficiales»**: enlaces a la norma o al documento oficial, verificados con HTTP real. Nunca a un medio, un blog de terceros o una firma de asesoría.
- **Cada artículo enlaza a herramientas y contenido relacionado**: el hub de herramientas del país más dos calculadoras pertinentes, y tres artículos vivos del mismo tema. Un solo bloque de cada tipo, sin duplicar.
- **Si el tema es un proyecto de ley o un decreto sin expedir, el artículo lo dice en la primera línea** y lo repite en cada mención a una tarifa o una fecha.
- **El canal editorial recibe solo piezas listas.** Los errores operativos no se avisan por ahí.

---

## Estilo visual

Los artículos llevan componentes HTML propios (`ie-num`): bloque de dato clave, tablas con desplazamiento, avisos de advertencia, pasos numerados, checklist, CTA y bloque de relacionados. La hoja de estilos va **una sola vez** por artículo y todo cuelga de un namespace propio para no romper el tema del blog.

Las portadas son **fotografía comercial hiperrealista** —personas reales, luz natural, ambiente de pyme del país—, no ilustración.

---

## Qué necesita para funcionar

| Recurso | Para qué |
|---|---|
| WordPress REST con contraseña de aplicación | Leer y escribir. Es el único acceso imprescindible. |
| Google Search Console | Saber qué páginas tienen impresiones y en qué posición. |
| GA4 | Valor de negocio de cada página. |
| Ahrefs | Volumen y dificultad de las keywords. |
| Generador de imágenes | Portadas. |
| Webhook de Google Chat | Avisar al equipo editorial. |

Sin Search Console y GA4 el agente sigue funcionando, pero elige qué actualizar a ciegas: ordena por impresiones y no por clics recuperables.

---

## Qué **no** incluye este paquete

- **Credenciales de ningún tipo.** Ni `.env`, ni contraseñas de aplicación, ni claves de API, ni webhooks. Viajan por el canal cifrado que ya se usa para administrar el servidor.
- **Estado operativo**: qué tareas están reclamadas, qué se publicó, qué está pendiente. Eso describe una instalación, no el proyecto, y copiarlo hace que un clon crea que ya hizo trabajo que nunca hizo.
- **Los scripts del pipeline.** Este paquete es el criterio editorial y el prompt. La implementación (publicación, QA automático, medición) vive en los repositorios técnicos:

  - `https://github.com/danabecerra-boop/ie-col`
  - `https://github.com/danabecerra-boop/ie-dom`
  - `https://github.com/danabecerra-boop/ie-cri`

---

## Estado y mantenimiento

Paquete generado el **1 de diciembre de 2026** desde los tres repositorios técnicos, con la infraestructura interna sustituida por marcadores (`[VPS_HOST]`, `[VPS_KEY]`, `[VPS_PROJECT]`).

Cuando cambie el estándar editorial de un país, el cambio se hace primero en su repositorio técnico y después se regenera esta carpeta. Los `.md` de aquí no se editan a mano: se copian.
