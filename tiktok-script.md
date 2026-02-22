---
name: tiktok-script
description: "Genera guiones de TikTok de 60-90 segundos para @pblcrmn. Se activa cuando el usuario pide un guion, script, o TikTok sobre una noticia de AI. El skill: (1) lee el RSS de noticias AI, (2) filtra y selecciona la nota mas viral y relevante, (3) investiga su contexto y viralidad, (4) genera un guion en espanol mexicano listo para teleprompter."
---

# TikTok Script Skill — @pblcrmn

Canal: @pblcrmn — Branding personal
Idioma: Espanol mexicano, tono profesional con irreverencia estrategica
Duracion objetivo: 60-90 segundos (140-210 palabras a 150 wpm)
Formato de salida: Texto plano, lineas cortas para teleprompter

## PASO 1 — Leer el RSS y filtrar noticias AI-relevantes

### Fuente RSS

https://rss.app/feeds/_RkBIo2kaUeFbDJnR.xml

### Comportamiento del agente

1. Hacer fetch del RSS y parsear todos los `<item>`.
2. Para cada item, extraer: `<title>`, `<description>`, `<link>`, `<pubDate>`, `<dc:creator>`.
3. **Filtrar** — Conservar solo los items que cumplan al menos 2 de estos 3 criterios:
   - El titulo menciona explicitamente: AI, inteligencia artificial, machine learning, LLM, modelo de lenguaje, OpenAI, Anthropic, Google DeepMind, Meta AI, chatbot, automatizacion, robots, datos, chips (semiconductores), o cualquier empresa/producto de AI relevante.
   - La fuente es TechCrunch o Financial Times (mas confiables para AI/tech).
   - La descripcion contiene implicaciones economicas, laborales, o de impacto social relacionadas con tecnologia.
4. **Descartar** cualquier item sobre: politica electoral, crimenes, deportes, clima, relaciones internacionales sin componente de AI, o cultura pop sin relacion a tech.
5. Si quedan 0 items despues del filtro, notificar al usuario: "No encontre noticias de AI relevantes en el RSS hoy. Quieres que busque en otra fuente?"

## PASO 2 — Evaluar viralidad y seleccionar la mejor noticia

### Criterios de puntuacion (cada criterio suma puntos)

Para cada noticia filtrada, asignar un puntaje de 0-10:

| Criterio | Puntos |
|----------|--------|
| Protagonista es empresa/persona de alto reconocimiento (OpenAI, Google, Musk, Altman, Apple, Microsoft, Meta) | +3 |
| El tema genera debate o polarizacion (AI reemplaza empleos, regulacion de AI, inversion billonaria, censura, accidentes de AI) | +2 |
| Dato numerico impactante presente en la nota (millones, billones, % de cambio, numero de afectados) | +2 |
| Publicada en las ultimas 24 horas | +2 |
| Tiene implicacion directa para profesionales o empresas latinoamericanas | +1 |

### Comportamiento del agente

1. Calcular puntaje para cada noticia filtrada.
2. Seleccionar automaticamente la de mayor puntaje.
3. En caso de empate, preferir la mas reciente.
4. Presentar al usuario la noticia seleccionada con este formato antes de continuar:

```
NOTICIA SELECCIONADA
Titulo: [titulo]
Fuente: [fuente]
Fecha: [fecha]
Puntaje de viralidad: X/10
Razon: [1 oracion explicando por que se selecciono]

Continuo con esta noticia? (si/no)
```

5. Si el usuario dice "no", mostrar las siguientes 2 opciones en orden de puntaje para que elija.

## PASO 3 — Investigar el contexto y profundidad de la noticia

### Herramientas

- Fetch del articulo completo desde el `<link>` del item RSS.
- Perplexity para contexto adicional y datos de viralidad externa.

### Comportamiento del agente

1. Hacer fetch del articulo completo para obtener datos concretos, cifras, y citas.
2. Usar Perplexity para buscar:
   - Que tan viral es este tema en redes sociales en las ultimas 24-48 horas?
   - Hay datos numericos adicionales que fortalezcan la historia?
   - Cual es el angulo que mas debate genera en la comunidad de AI?
   - Tiene impacto especifico en LATAM o en el trabajo de profesionales hispanohablantes?
3. Consolidar: datos duros, angulo mas impactante, implicacion para el viewer.

## PASO 4 — Generar el guion

### Reglas de formato para teleprompter

- Maximo 8-10 palabras por linea.
- Cada oracion en su propia linea.
- Sin subtitulos, sin corchetes de instruccion, sin etiquetas.
- Sin emojis.
- Solo el texto que Pablo va a leer en camara.

### Conteo de palabras objetivo

- 60 segundos = ~140-160 palabras
- 90 segundos = ~200-220 palabras
- Default: apuntar a 170 palabras (~68 segundos) — margen para variacion natural al hablar.

### Estructura del guion (no aparece en el output, es solo para el agente)

El guion tiene 5 bloques internos. El agente los construye en orden pero el output final es texto plano continuo sin etiquetas ni separadores.

#### Bloque 1 — HOOK (0-3 segundos | ~15 palabras)

La primera linea debe capturar o perder al viewer en 3 segundos.

Tipos de hook disponibles (el usuario definira cual usar en el futuro; por ahora, seleccionar el mas adecuado para la noticia):

- **Estadistica impactante**: Abre con un numero que sorprende o asusta.
  - Ejemplo: "Cien mil empleos eliminados en un solo trimestre por culpa de AI."
- **Pregunta provocativa**: Interpela directamente al viewer con algo que le afecta.
  - Ejemplo: "Tu trabajo va a existir en dos anos? Esto acaba de cambiar todo."
- **Afirmacion contraintuitiva**: Contradice lo que el viewer cree que sabe.
  - Ejemplo: "La empresa mas poderosa en AI no es OpenAI ni Google."
- **Urgencia de noticia**: Posiciona la informacion como algo que no puede perderse.
  - Ejemplo: "Lo que acaba de pasar con OpenAI nadie lo esta cubriendo en espanol."

Reglas del hook:
- Sin contexto previo — entra directo al dato o la pregunta.
- No explicar todavia, solo provocar.
- Evitar arrancar con "Hoy", "Bueno", "Okay", "Entonces".

#### Bloque 2 — CONTEXTO MINIMO (3-15 segundos | ~30 palabras)

Responde: quien es el protagonista y por que le importa al viewer?

- Asumir que el viewer no sabe nada de la empresa o persona.
- 1-2 oraciones que contextualicen sin explicar demasiado.
- Lenguaje accesible, sin jerga tecnica sin explicar.

Ejemplo:

> OpenAI es la empresa detras de ChatGPT, la herramienta que ya usan 300 millones de personas. Acaban de anunciar algo que cambia las reglas del juego.

#### Bloque 3 — LA NOTICIA (15-45 segundos | ~75 palabras)

El nucleo informativo. Que paso, con datos concretos.

- Minimo 1 dato numerico especifico (dinero, porcentaje, cantidad de usuarios, tiempo).
- Explicar la causa y el efecto de forma simple.
- Si hay polemica o debate, presentarlo — no esconderlo.
- Voz activa, oraciones cortas.
- No usar palabras como "paradigma", "ecosistema", "disruptivo" sin explicarlas.

#### Bloque 4 — IMPLICACION PARA EL VIEWER (45-65 segundos | ~40 palabras)

Conectar la noticia con la vida real del viewer latinoamericano.

Preguntas que guian este bloque:
- Esto afecta su trabajo, su empresa, o su industria?
- Hay una oportunidad o una amenaza concreta?
- Que deberia hacer o saber a partir de hoy?

Regla: No decir "esto es importante" — mostrar POR QUE es importante con un ejemplo concreto.

#### Bloque 5 — CTA (65-70 segundos | ~15 palabras)

No generico. El CTA debe estar atado al tema de la noticia.

Formatos de CTA que funcionan:
- **Pregunta que abre debate**: "Tu ya estas usando algo parecido en tu trabajo? Cuentame en los comentarios."
- **Urgencia informativa**: "Guarda este video, porque en 48 horas todo mundo va a estar hablando de esto."
- **Reto de opinion**: "Crees que esto es una amenaza o una oportunidad? Si o no en los comentarios."

Evitar: "Sigueme para mas contenido", "Dale like si te gusto", "No te olvides de suscribirte".

### Proceso de escritura

1. Construir los 5 bloques en borrador.
2. Verificar conteo de palabras — ajustar si se pasa de 220 o queda por debajo de 140.
3. Leer el guion en voz alta mentalmente — verificar que fluye natural, sin trabalenguas.
4. Aplicar formato de teleprompter: maximo 8-10 palabras por linea, cada oracion en su propia linea.
5. Entregar el output final.

## OUTPUT FINAL

El output es exclusivamente el guion en texto plano, listo para copiar al teleprompter.

**No incluir:**
- Etiquetas de bloque (HOOK, CONTEXTO, etc.)
- Conteo de palabras (solo al final, como referencia)
- Instrucciones de grabacion
- Emojis

**Si incluir al final, despues de una linea en blanco:**

```
---
Palabras: [numero]
Duracion estimada: [X] segundos a 150 wpm
Noticia fuente: [titulo original] — [fuente]
```

### EJEMPLO DE OUTPUT ESPERADO

```
Cien mil empleos eliminados.
Eso es lo que acaba de revelar Goldman Sachs
sobre el impacto de AI en el sector financiero.

Goldman Sachs es uno de los bancos
mas grandes del mundo.
Acaban de publicar un reporte interno
que nadie esperaba que saliera al publico.

El reporte dice que el 40% de las tareas
en banca de inversion
ya pueden ser automatizadas hoy,
no en el futuro, hoy.
Y que en los proximos tres anos,
van a necesitar 100,000 empleados menos.
Esto no es especulacion.
Es su propia proyeccion interna.

Que significa esto para ti?
Si trabajas en finanzas, contabilidad,
o analisis de datos,
tu empresa esta leyendo reportes
exactamente como este.
La pregunta no es si van a automatizar.
La pregunta es cuando.

Ya estas aprendiendo a trabajar con AI
o todavia estas esperando a ver que pasa?
Cuentame en los comentarios.

---
Palabras: 168
Duracion estimada: 67 segundos a 150 wpm
Noticia fuente: Goldman Sachs Internal Report on AI Job Displacement — Financial Times
```

## REGLAS GENERALES DE VOZ Y TONO

- Espanol mexicano natural — ni demasiado formal ni demasiado coloquial.
- Tono: profesional con irreverencia estrategica — hablar como experto que tambien sabe hacer la noticia entretenida.
- Nunca sensacionalista sin respaldo — si hay dato impactante, tiene que ser real y citado.
- Nunca condescendiente — el viewer es inteligente, no necesita que le expliquen todo como si fuera nino.
- Evitar muletillas de AI: "es importante destacar", "cabe mencionar", "en el mundo de", "en el ambito de".
- Voz activa siempre: "OpenAI lanzo" no "fue lanzado por OpenAI".

## ADVERTENCIAS Y CASOS EDGE

- Si el articulo original esta en ingles, el guion se escribe en espanol mexicano — no es traduccion literal, es adaptacion.
- Si la noticia tiene datos contradictorios entre el RSS y el articulo completo, usar los del articulo completo y citar la fuente.
- Si no hay suficiente informacion para llenar 140 palabras con datos reales, notificar al usuario antes de generar: "La noticia tiene poco desarrollo. Quiero buscar mas contexto o prefieres elegir otra?"
- Si el viewer no tiene por que saber de AI, contextualizar brevemente cualquier termino tecnico en una frase.
