---
name: tiktok-edition
description: "Pipeline end-to-end para producir TikToks/Reels de 60-90 segundos desde grabaciones crudas. Se activa cuando el usuario dice: procesar video, editar video, nuevo video, correr pipeline, o referencia Branding/raw-videos. Cubre: transcripcion AssemblyAI, correccion ASR con Perplexity, descarga de imagenes Google (Apify), B-roll video Pexels, thumbnail Gemini, edicion Remotion (layouts, jump cuts, zooms, subtitulos word-by-word, B-roll overlay IIIV), trends TikTok, generacion de caption, y publicacion Instagram. Idioma: espanol mexicano."
---

# TikTok Video Edition Pipeline — @pblcrmn

Canal: @pblcrmn — Branding personal
Idioma: Espanol mexicano
Duracion de videos: 60-90 segundos
Output: Video vertical 1080x1920 @ 30fps

---

## REQUISITOS PREVIOS

### PATH obligatorio

Siempre exportar PATH antes de cualquier comando del pipeline:

```bash
PATH="/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin:$PATH"
```

### Directorio del pipeline

```
/Users/pablocarmona/Desktop/Projects/Branding/video-pipeline/
```

### Videos crudos

```
/Users/pablocarmona/Desktop/Projects/Branding/raw-videos/
```

### Assets

```
/Users/pablocarmona/Desktop/Projects/Branding/assets/{numero}.-{nombre-kebab}/
```

---

## PASO 1 — Identificar y transcribir el video (comando `local`)

### Comportamiento del agente

1. Listar archivos en `raw-videos/` ordenados por fecha.
2. Identificar el video mas reciente (mayor numero de prefijo).
3. Ejecutar:

```bash
cd ~/Desktop/Projects/Branding/video-pipeline && PATH="/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin:$PATH" npx tsx src/index.ts local "<ruta-al-video>"
```

4. El comando: convierte a MP4, transcribe con AssemblyAI (word-level timestamps, espanol), y genera `analysis-context.json`.
5. Guardar el `videoDir` que imprime al final.

---

## PASO 2 — Escribir analysis.json

Leer `analysis-context.json` del videoDir. Contiene metadata del video y transcripcion completa con timestamps por palabra.

### Correcciones ASR

El ASR en espanol manglea nombres propios. Correcciones comunes:
- "Cloud" / "cloth" -> "Claude" (IA de Anthropic)
- "Cloud Code" -> "Claude Code"
- "Antropic" -> "Anthropic"
- "Chat GPT" -> "ChatGPT"
- "MSP" -> "MCP" (Model Context Protocol)
- Siempre investigar via Perplexity para confirmar nombres de productos/marcas

### Estructura del JSON

El archivo `analysis.json` sigue la estructura `VideoAnalysis` del codebase. Campos obligatorios:

```json
{
  "contentType": "news|educational|vlog|promo",
  "topics": ["tema1", "tema2"],
  "title": "Titulo del video para redes",
  "description": "Descripcion corta del contenido",
  "hookText": "TITULO THUMBNAIL EN MAYUSCULAS",
  "asrCorrections": [
    { "original": "Cloud", "corrected": "Claude", "reason": "ASR espanol..." }
  ],
  "subtitleStyle": {
    "fontFamily": "Montserrat",
    "fontSize": 72,
    "primaryColor": "#FFFFFF",
    "highlightColor": "#FFFFFF",
    "backgroundColor": "transparent",
    "position": "bottom",
    "animation": "word_by_word",
    "maxWordsPerLine": 1
  },
  "layoutSegments": [
    { "mode": "A|B|C|D", "startMs": 0, "endMs": 9000 }
  ],
  "editDecisions": [
    { "type": "b_roll|zoom|cut", "startMs": 0, "endMs": 3000, "params": { "index": 0 }, "description": "..." }
  ],
  "bRollQueries": ["query especifica con nombre propio"],
  "pexelsVideoQueries": ["query generica de escena/accion"],
  "klingPrompts": [],
  "needsKlingClips": false,
  "exolytKeywords": [],
  "moments": []
}
```

### Layout Modes

| Modo | Descripcion | B-Roll |
|------|-------------|--------|
| A | Main video top 70%, B-roll bottom 30% | Solo imagenes |
| B | B-roll top 30%, main video bottom 70% | Solo imagenes |
| C | Full main video, sin B-roll | Ninguno |
| D | Full B-roll foreground, main debajo 35% opacidad | Imagenes + videos portrait (IIIV) |

### Reglas de editDecisions

- **b_roll**: Cada decision dura 3 segundos. `params.index` secuencial (0,1,2,3...). El pipeline los remapea al patron IIIV.
- **zoom**: Intensidad 0.03-0.05. Solo zoom in, nunca zoom out. Cumulative.
- **cut**: Jump cuts cada ~4 segundos. `params.frames_removed: 3`.
- Total b_roll decisions >= (duracion video / 3 segundos).

### Reglas de bRollQueries (Google Images via Apify)

**CADA query DEBE contener al menos UN nombre propio** (marca, producto, persona, publicacion).

| MAL (sin nombres propios) | BIEN (especificas) |
|---------------------------|-------------------|
| "money burning wasted budget" | "Procter Gamble advertising budget" |
| "ROI graph growth chart" | "Google Ads ROI dashboard 2026" |
| "business competition race" | "Nike vs Adidas marketing war" |

- Escribir queries en orden cronologico del transcript.
- 1 imagen por cada 3 segundos de video.
- Indice 0 = siempre hook image (cara, logo, producto reconocible).

### Reglas de pexelsVideoQueries (Pexels stock video)

**Queries GENERICAS de escenas/acciones/moods.** Pexels es stock — no tiene marcas.

| BIEN (Pexels) | MAL (Pexels) |
|---------------|-------------|
| "programming code screen laptop" | "Remotion" |
| "tech conference speaker stage" | "Jensen Huang NVIDIA" |
| "person scrolling phone" | "TikTok app interface" |

- 8-12 queries para tener suficientes videos portrait.
- NUNCA usar "TV commercial watching screen" — devuelve TVs literales.
- Queries deben ser UNICAS por video (no reutilizar queries de videos anteriores).

---

## PASO 3 — Descargar assets y renderizar (comando `continue`)

```bash
cd ~/Desktop/Projects/Branding/video-pipeline && PATH="/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin:$PATH" npx tsx src/index.ts continue "<videoDir>"
```

Este comando ejecuta automaticamente:
1. **Step 4a**: Descarga imagenes via Apify Google Images + validacion Gemini Vision
2. **Step 4b**: Descarga videos Pexels (landscape + portrait) + dedup registry
3. **Step 4c**: Genera thumbnail con Gemini
4. **Interleave**: Patron IIIV (image, image, image, video) por bloques de 12 segundos
5. **Step 6**: Edicion Remotion (2x render 2160x3840, downscale Lanczos a 1080x1920)
6. **Step 7**: Research trends TikTok via Apify

Output: `output/edited_{numero}__{nombre}.mp4`

### Patron IIIV — Distribucion de B-Roll

- Bloques de 12 segundos: 3 imagenes x 3s + 1 video x 3s
- Ratio: ~75% imagenes, ~25% videos
- Modo D: imagenes fullscreen + videos portrait
- Modo A/B: SOLO imagenes (videos se sustituyen automaticamente)
- Max 2 videos consecutivos (AutoEdit.tsx lo enforce)

### Cosas que NO deben pasar

- Black screens: causados por `return null` — el pipeline usa sustitucion inline
- White/blank frames: causados por paths absolutos no staged — filtra assets sin staging
- Green screens: causados por queries Pexels de "TV/commercial/screen"
- Assets repetidos: gap-filling usa `pickUnused()` para evitar duplicados
- Videos landscape en Mode D: se sustituyen por portrait automaticamente

---

## PASO 4 — Generar caption

Despues del render, generar caption siguiendo este proceso EN ORDEN:

### 4.1 Investigar

1. **AnswerThePublic via Apify** (actor `E0TlF7g98F9rRRAbE`): 3 keywords del tema. Language: `es`, Region: `mx`.
2. **Perplexity trending**: Que esta trending ESTA SEMANA relacionado al tema. Noticias concretas, stats, anuncios.
3. **Cruzar datos**: video transcript + AnswerThePublic + Perplexity trending -> 3 pain points o curiosidades.

### 4.2 Seleccionar estilo (por BEST FIT, no random)

| Estilo | Cuando usar |
|--------|-------------|
| Pregunta controversial (rage bait) | Cuando hay un misconception comun o comportamiento ironico |
| Dato sorprendente (hook de curiosidad) | Cuando hay stat impactante o contraste fuerte |
| Directa al beneficio | Cuando el value prop es claro y fuerte |

### 4.3 Escribir caption

- **Primera linea**: MAX 150 chars. NO repetir ninguna frase del transcript.
- **Cuerpo**: Agrega valor NUEVO no presente en el video (datos de AnswerThePublic, trending news, stats contrastantes).
- **CTA**: Especifico y visual ("Mandaselo a tu compa que..." NO "guarda esto").
- **Principio clave**: Caption != transcripcion. El caption COMPLEMENTA el video, nunca lo resume.

### 4.4 Hashtags

5-7 total:
- 2 alto volumen (>1M views)
- 3 nicho (<100K)
- 2 trending (de Perplexity/noticias de esta semana)

### Guardar

```
assets/{numero}.-{nombre-kebab}/caption.txt
```

---

## PASO 5 — Publicar en Instagram (cuando token este activo)

### Prerequisito

Token en `.env` como `INSTAGRAM_ACCESS_TOKEN` (Page token, no user token).
- **IG Business Account ID**: `17841480196053317`
- **Page ID**: `991207170744166`
- **Cuenta**: @pblcrmn.ai

### Proceso

1. **Subir video + thumbnail a catbox.moe**:
```bash
curl -s -F "reqtype=fileupload" -F "fileToUpload=@file.mp4" https://catbox.moe/user/api.php
```

2. **Crear container Reel**:
```
POST https://graph.facebook.com/v21.0/{IG_USER_ID}/media
Params: media_type=REELS, video_url, cover_url, caption, share_to_feed=true, access_token
```

3. **Poll**: `GET /{container_id}?fields=status_code,status` cada 10s hasta `FINISHED`.

4. **Publicar**: `POST /media_publish` con `creation_id`.

### Notas

- Google Drive URLs NO funcionan con Instagram API (bloqueados desde 2024).
- Token expira periodicamente — verificar antes de publicar.

---

## PASO 6 — Actualizar MEMORY.md

Despues de procesar cada video, actualizar:

```
~/.claude/projects/-Users-pablocarmona/memory/MEMORY.md
```

1. Agregar el video a la seccion "Videos Processed" con numero, nombre, y descripcion corta.
2. Agregar ASR corrections nuevas a la seccion correspondiente.

---

## REGLAS CRITICAS DE EDICION (Remotion)

### Zoom

- SOLO zoom in. Escala SIEMPRE aumenta (1.0 -> 1.04 -> 1.08...).
- NUNCA zoom out. NUNCA resetear a 1.0.
- Zooms son CUMULATIVOS. Max escala final: 1.25.
- Easing: `Easing.out(Easing.ease)`. Transform origin: `center 40%`.

### Subtitulos

- OBLIGATORIOS. Usa `@remotion/captions` con `createTikTokStyleCaptions()`.
- Montserrat 900, 72px, UPPERCASE, blanco con outline negro.
- Una palabra a la vez. Swap instantaneo (sin fade).

### B-Roll

- Cada asset aparece UNA sola vez en todo el video.
- Assets deben coincidir con lo que el speaker dice en ESE momento.
- Ken Burns solo en zonas 30% (Mode A/B). Mode D = imagenes estaticas.
- Videos DEBEN estar en `<Sequence>` para que `OffthreadVideo` empiece desde frame 0.

### Hook (primeros 3 segundos)

- Frame 1: algo visual inmediatamente. Cero frames negros.
- Audio empieza en frame 0. Sin silencio.
- Al menos un pattern interrupt (zoom, cut, o B-roll swap) en los primeros 3 segundos.
- Hook text overlay: REMOVIDO. No se muestra titulo al inicio del video.

### Audio

- Sin musica. Solo audio del speaker.
- Jump cuts: sin pops audibles. Micro-crossfade si es necesario.

---

## RESUMEN DEL PIPELINE

| Paso | Comando | Input | Output |
|------|---------|-------|--------|
| 1 | `local "<ruta>"` | Video crudo (.mov/.mp4) | videoDir + analysis-context.json |
| 2 | (manual) | analysis-context.json | analysis.json |
| 3 | `continue "<videoDir>"` | analysis.json | Video editado + assets + trends |
| 4 | (manual) | Transcript + Perplexity + AnswerThePublic | caption.txt |
| 5 | (manual) | Video + caption + thumbnail | Reel publicado en Instagram |
| 6 | (manual) | Datos del video | MEMORY.md actualizado |

---

## ADVERTENCIAS

- Si el `continue` se corta por timeout, re-ejecutarlo — el pipeline retoma assets faltantes.
- Pexels dedup registry esta en `assets/pexels-used-ids.json` — previene clips repetidos entre videos.
- Gemini Vision valida relevancia de cada imagen descargada — rechaza imagenes irrelevantes.
- Render es 2x (2160x3840) y luego downscale Lanczos — da calidad superior.
- Si hay mas de 1 video para procesar, ir uno por uno ("ve por partes").
