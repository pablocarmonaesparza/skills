---
name: tiktok-script
description: "Genera guiones de TikTok de 60-90 segundos para @pblcrmn. Se activa cuando el usuario pide un guion, script, o TikTok sobre una noticia de AI. El skill: (1) lee el RSS de noticias AI, (2) filtra y selecciona la nota más viral y relevante, (3) investiga su contexto y viralidad, (4) genera un guion en español mexicano listo para teleprompter."
---

# TikTok Script Skill — @pblcrmn

Canal: @pblcrmn — Branding personal
Idioma: Español mexicano, tono profesional con irreverencia estratégica
Duración objetivo: 60–90 segundos (140–210 palabras a 150 wpm)
Formato de salida: Texto plano, líneas cortas para teleprompter

## PASO 1 — Leer el RSS y filtrar noticias AI-relevantes

### Fuente RSS

https://rss.app/feeds/_RkBIo2kaUeFbDJnR.xml

### Comportamiento del agente

1. Hacer fetch del RSS y parsear todos los `<item>`.
2. Para cada item, extraer: `<title>`, `<description>`, `<link>`, `<pubDate>`, `<dc:creator>`.
3. **Filtrar** — Conservar solo los items que cumplan al menos 2 de estos 3 criterios:
   - El título menciona explícitamente: AI, inteligencia artificial, machine learning, LLM, modelo de lenguaje, OpenAI, Anthropic, Google DeepMind, Meta AI, chatbot, automatización, robots, datos, chips (semiconductores), o cualquier empresa/producto de AI relevante.
   - La fuente es TechCrunch o Financial Times (más confiables para AI/tech).
   - La descripción contiene implicaciones económicas, laborales, o de impacto social relacionadas con tecnología.
4. **Descartar** cualquier item sobre: política electoral, crímenes, deportes, clima, relaciones internacionales sin componente de AI, o cultura pop sin relación a tech.
5. Si quedan 0 items después del filtro, notificar al usuario: "No encontré noticias de AI relevantes en el RSS hoy. ¿Quieres que busque en otra fuente?"

## PASO 2 — Evaluar viralidad y seleccionar la mejor noticia

### Criterios de puntuación (cada criterio suma puntos)

Para cada noticia filtrada, asignar un puntaje de 0–10:

| Criterio | Puntos |
|----------|--------|
| Protagonista es empresa/persona de alto reconocimiento (OpenAI, Google, Musk, Altman, Apple, Microsoft, Meta) | +3 |
| El tema genera debate o polarización (AI reemplaza empleos, regulación de AI, inversión billonaria, censura, accidentes de AI) | +2 |
| Dato numérico impactante presente en la nota (millones, billones, % de cambio, número de afectados) | +2 |
| Publicada en las últimas 24 horas | +2 |
| Tiene implicación directa para profesionales o empresas latinoamericanas | +1 |

### Comportamiento del agente

1. Calcular puntaje para cada noticia filtrada.
2. Seleccionar automáticamente la de mayor puntaje.
3. En caso de empate, preferir la más reciente.
4. Presentar al usuario la noticia seleccionada con este formato antes de continuar:

```
📰 NOTICIA SELECCIONADA
Título: [título]
Fuente: [fuente]
Fecha: [fecha]
Puntaje de viralidad: X/10
Razón: [1 oración explicando por qué se seleccionó]

¿Continúo con esta noticia? (sí/no)
```

5. Si el usuario dice "no", mostrar las siguientes 2 opciones en orden de puntaje para que elija.

## PASO 3 — Investigar el contexto y profundidad de la noticia

### Herramientas

- Fetch del artículo completo desde el `<link>` del item RSS.
- Perplexity para contexto adicional y datos de viralidad externa.

### Comportamiento del agente

1. Hacer fetch del artículo completo para obtener datos concretos, cifras, y citas.
2. Usar Perplexity para buscar:
   - ¿Qué tan viral es este tema en redes sociales en las últimas 24-48 horas?
   - ¿Hay datos numéricos adicionales que fortalezcan la historia?
   - ¿Cuál es el ángulo que más debate genera en la comunidad de AI?
   - ¿Tiene impacto específico en LATAM o en el trabajo de profesionales hispanohablantes?
3. Consolidar: datos duros, ángulo más impactante, implicación para el viewer.

## PASO 4 — Generar el guion

### Reglas de formato para teleprompter

- Máximo 8-10 palabras por línea.
- Cada oración en su propia línea.
- Sin subtítulos, sin corchetes de instrucción, sin etiquetas.
- Sin emojis.
- Solo el texto que Pablo va a leer en cámara.

### Conteo de palabras objetivo

- 60 segundos = ~140-160 palabras
- 90 segundos = ~200-220 palabras
- Default: apuntar a 170 palabras (≈68 segundos) — margen para variación natural al hablar.

### Estructura del guion (no aparece en el output, es solo para el agente)

El guion tiene 5 bloques internos. El agente los construye en orden pero el output final es texto plano continuo sin etiquetas ni separadores.

#### Bloque 1 — HOOK (0–3 segundos | ~15 palabras)

La primera línea debe capturar o perder al viewer en 3 segundos.

Tipos de hook disponibles (el usuario definirá cuál usar en el futuro; por ahora, seleccionar el más adecuado para la noticia):

- **Estadística impactante**: Abre con un número que sorprende o asusta.
  - Ejemplo: "Cien mil empleos eliminados en un solo trimestre por culpa de AI."
- **Pregunta provocativa**: Interpela directamente al viewer con algo que le afecta.
  - Ejemplo: "¿Tu trabajo va a existir en dos años? Esto acaba de cambiar todo."
- **Afirmación contraintuitiva**: Contradice lo que el viewer cree que sabe.
  - Ejemplo: "La empresa más poderosa en AI no es OpenAI ni Google."
- **Urgencia de noticia**: Posiciona la información como algo que no puede perderse.
  - Ejemplo: "Lo que acaba de pasar con OpenAI nadie lo está cubriendo en español."

Reglas del hook:
- Sin contexto previo — entra directo al dato o la pregunta.
- No explicar todavía, solo provocar.
- Evitar arrancar con "Hoy", "Bueno", "Okay", "Entonces".
- **CRÍTICO** — El ragebait siempre apunta al VIEWER, no al protagonista. El viewer tiene que sentir algo sobre sí mismo, no solo sobre la empresa o persona de la noticia. La tensión emocional que detiene el scroll es personal, no informativa.
  - ❌ Mal: "Sam Altman acaba de compararse con Dios" — apunta al protagonista, el viewer es espectador.
  - ✅ Bien: "Según el CEO de ChatGPT, tú eres más caro de mantener que toda su infraestructura de AI." — el viewer es el blanco directo.
- Para construir el hook correctamente, preguntarse: ¿El viewer siente algo sobre sí mismo al leer esta línea, o solo sobre la noticia? Si la respuesta es "solo sobre la noticia", reescribir.

#### Bloque 2 — CONTEXTO MÍNIMO (3–15 segundos | ~30 palabras)

Responde: ¿quién es el protagonista y por qué le importa al viewer?

- Asumir que el viewer no sabe nada de la empresa o persona.
- 1-2 oraciones que contextualicen sin explicar demasiado.
- Lenguaje accesible, sin jerga técnica sin explicar.

Ejemplo:

> OpenAI es la empresa detrás de ChatGPT, la herramienta que ya usan 300 millones de personas. Acaban de anunciar algo que cambia las reglas del juego.

#### Bloque 3 — LA NOTICIA (15–45 segundos | ~75 palabras)

El núcleo informativo. Qué pasó, con datos concretos.

- Mínimo 1 dato numérico específico (dinero, porcentaje, cantidad de usuarios, tiempo).
- Explicar la causa y el efecto de forma simple.
- Si hay polémica o debate, presentarlo — no esconderlo.
- Voz activa, oraciones cortas.
- No usar palabras como "paradigma", "ecosistema", "disruptivo" sin explicarlas.

#### Bloque 4 — IMPLICACIÓN PARA EL VIEWER (45–65 segundos | ~40 palabras)

Conectar la noticia con la vida real del viewer latinoamericano.

Preguntas que guían este bloque:
- ¿Esto afecta su trabajo, su empresa, o su industria?
- ¿Hay una oportunidad o una amenaza concreta?
- ¿Qué debería hacer o saber a partir de hoy?

Regla: No decir "esto es importante" — mostrar POR QUÉ es importante con un ejemplo concreto.

#### Bloque 5 — CTA (65–70 segundos | ~15 palabras)

No genérico. El CTA debe estar atado al tema de la noticia.

Formatos de CTA que funcionan:
- **Pregunta que abre debate**: "¿Tú ya estás usando algo parecido en tu trabajo? Cuéntame en los comentarios."
- **Urgencia informativa**: "Guarda este video, porque en 48 horas todo mundo va a estar hablando de esto."
- **Reto de opinión**: "¿Crees que esto es una amenaza o una oportunidad? Sí o no en los comentarios."

Evitar: "Sígueme para más contenido", "Dale like si te gustó", "No te olvides de suscribirte".

### Proceso de escritura

1. Construir los 5 bloques en borrador.
2. Verificar conteo de palabras — ajustar si se pasa de 220 o queda por debajo de 140.
3. Leer el guion en voz alta mentalmente — verificar que fluye natural, sin trabalenguas.
4. Aplicar formato de teleprompter: máximo 8-10 palabras por línea, cada oración en su propia línea.
5. Entregar el output final.

## OUTPUT FINAL

El output es exclusivamente el guion en texto plano, listo para copiar al teleprompter.

**No incluir:**
- Etiquetas de bloque (HOOK, CONTEXTO, etc.)
- Conteo de palabras (solo al final, como referencia)
- Instrucciones de grabación
- Emojis

**Sí incluir al final, después de una línea en blanco:**

```
---
Palabras: [número]
Duración estimada: [X] segundos a 150 wpm
Noticia fuente: [título original] — [fuente]
```

### EJEMPLO DE OUTPUT ESPERADO

```
Cien mil empleos eliminados.
Eso es lo que acaba de revelar Goldman Sachs
sobre el impacto de AI en el sector financiero.

Goldman Sachs es uno de los bancos
más grandes del mundo.
Acaban de publicar un reporte interno
que nadie esperaba que saliera al público.

El reporte dice que el 40% de las tareas
en banca de inversión
ya pueden ser automatizadas hoy,
no en el futuro, hoy.
Y que en los próximos tres años,
van a necesitar 100,000 empleados menos.
Esto no es especulación.
Es su propia proyección interna.

¿Qué significa esto para ti?
Si trabajas en finanzas, contabilidad,
o análisis de datos,
tu empresa está leyendo reportes
exactamente como este.
La pregunta no es si van a automatizar.
La pregunta es cuándo.

¿Ya estás aprendiendo a trabajar con AI
o todavía estás esperando a ver qué pasa?
Cuéntame en los comentarios.

---
Palabras: 168
Duración estimada: 67 segundos a 150 wpm
Noticia fuente: Goldman Sachs Internal Report on AI Job Displacement — Financial Times
```

## REGLAS GENERALES DE VOZ Y TONO

- Español mexicano natural — ni demasiado formal ni demasiado coloquial.
- Tono: profesional con irreverencia estratégica — hablar como experto que también sabe hacer la noticia entretenida.
- Nunca sensacionalista sin respaldo — si hay dato impactante, tiene que ser real y citado.
- Nunca condescendiente — el viewer es inteligente, no necesita que le expliquen todo como si fuera niño.
- Evitar muletillas de AI: "es importante destacar", "cabe mencionar", "en el mundo de", "en el ámbito de".
- Voz activa siempre: "OpenAI lanzó" no "fue lanzado por OpenAI".

## ADVERTENCIAS Y CASOS EDGE

- Si el artículo original está en inglés, el guion se escribe en español mexicano — no es traducción literal, es adaptación.
- Si la noticia tiene datos contradictorios entre el RSS y el artículo completo, usar los del artículo completo y citar la fuente.
- Si no hay suficiente información para llenar 140 palabras con datos reales, notificar al usuario antes de generar: "La noticia tiene poco desarrollo. ¿Quiero buscar más contexto o prefieres elegir otra?"
- Si el viewer no tiene por qué saber de AI, contextualizar brevemente cualquier término técnico en una frase.
