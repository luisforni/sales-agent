# sales-agent

Asistente de ventas inteligente en tiempo real. Pulsá el botón de grabación mientras el cliente habla, soltalo y el agente responde. También podés escribir directamente desde la interfaz.

```
micrófono / texto → Whisper STT → asyncio.Queue → LLM → tarjeta con respuesta
```

Cada mensaje (hablado o escrito) aparece como una tarjeta independiente. El estado evoluciona de forma asincrónica: **en cola → procesando → respuesta**.

---

## Arquitectura

```
sales-agent/
├── docker-compose.yml          # backend + Ollama con un comando
├── .env.example                # variables de entorno
├── services/
│   └── backend/                # FastAPI + faster-whisper + Ollama/OpenAI
│       ├── main.py
│       ├── prompt.txt          # prompt del agente vendedor (editable)
│       ├── requirements.txt
│       └── Dockerfile
└── apps/
    ├── mobile/                 # Expo React Native (web / iOS / Android)
    │   ├── app/index.tsx       # UI principal
    │   ├── hooks/
    │   │   ├── useAudioRecorder.ts   # captura de audio completa por sesión
    │   │   └── useVoiceSocket.ts     # WebSocket con reconexión automática
    │   └── config.ts           # HOST y PORT del backend
    └── web/
        └── index.html          # cliente web standalone (sin dependencias)
```

### Pipeline

1. **Grabación manual** — el usuario pulsa ● para grabar y ■ para detener. Se captura el audio completo de la sesión como un único blob WebM.
2. **Envío de audio** — el blob se envía como frame binario WebSocket + `"flush"` para señalizar fin de mensaje.
3. **Envío de texto** — el usuario puede escribir directamente; se envía como `{"type":"text_input","text":"..."}` sin pasar por Whisper.
4. **Transcripción** — el backend transcribe el audio con Whisper (`vad_filter=True`).
5. **Cola LLM** — el texto se encola. Un worker asíncrono lo envía al LLM y devuelve la respuesta.
6. **UI** — cada pregunta/frase aparece como tarjeta; el estado se actualiza en tiempo real vía WebSocket.

### Mensajes WebSocket

| Dirección | Tipo | Campos | Descripción |
|-----------|------|--------|-------------|
| cliente → servidor | binario | — | Blob de audio WebM |
| cliente → servidor | texto | `"flush"` | Señal de fin de mensaje de voz |
| cliente → servidor | JSON | `{type:"text_input", text}` | Texto escrito por el usuario |
| servidor → cliente | `transcription` | `text` | Texto transcripto |
| servidor → cliente | `queued` | `text`, `position` | Mensaje encolado |
| servidor → cliente | `processing` | `text` | LLM procesando |
| servidor → cliente | `response` | `input`, `output` | Respuesta del agente |
| servidor → cliente | `status` | `queue_size` | Profundidad de cola |
| servidor → cliente | `error` | `msg` | Error |

---

## Inicio rápido con Docker

### Requisitos

- [Docker](https://docs.docker.com/get-docker/) ≥ 24 con Compose v2

### 1. Variables de entorno

```bash
cp .env.example .env
# editar .env si querés cambiar modelo, puerto, idioma, etc.
```

### 2. Levantar backend + Ollama

```bash
docker compose up --build
```

| Servicio | Puerto | Descripción |
|----------|--------|-------------|
| `ollama` | 11434 (interno) | LLM local |
| `ollama-init` | — | descarga el modelo al primer arranque |
| `backend` | `BACKEND_PORT` (default 8000) | FastAPI + Whisper |

El primer arranque descarga los pesos de Whisper (~150 MB para `base`) y el modelo de Ollama (~2 GB para `llama3.2:3b`). Los arranques siguientes son instantáneos gracias a los volúmenes Docker.

Verificar que el backend esté listo:

```bash
curl http://localhost:${BACKEND_PORT:-8000}/config
```

### 3. Configurar la app

Editá `apps/mobile/config.ts` con la IP de tu máquina en la red local:

```ts
const HOST = '192.168.0.x'   // IP de la máquina donde corre Docker
const PORT = 8000             // debe coincidir con BACKEND_PORT en .env
```

Para obtener la IP:

```bash
ip route get 1.1.1.1 | awk '{print $7}'
```

### 4. Levantar la app

**App mobile/web (Expo):**

```bash
cd apps/mobile
npm install
npx expo start --web   # abre en navegador
# o escaneá el QR con Expo Go para iOS/Android
```

**Cliente web standalone:**

```bash
# Abrí apps/web/index.html directamente en el navegador
# o servilo con cualquier servidor estático:
cd apps/web && npx serve .
```

El cliente web standalone se conecta por defecto a `ws://localhost:8009/ws/voice`. Podés cambiar la URL directamente desde el campo en la interfaz.

### 5. Parar

```bash
docker compose down
```

---

## Ejecución sin Docker (desarrollo)

### Backend

```bash
sudo apt install ffmpeg

cd services/backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

LLM_PROVIDER=ollama \
OLLAMA_URL=http://localhost:11434 \
OLLAMA_MODEL=llama3.2:3b \
WHISPER_MODEL=base \
LANGUAGE=es \
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### Ollama local

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2:3b
ollama serve
```

---

## Personalizar el agente

El comportamiento del agente vendedor se controla en `services/backend/prompt.txt`. Editá ese archivo para:
- Cambiar el nombre del agente
- Especificar el producto o servicio que vende
- Ajustar el tono (formal, amigable, técnico, etc.)
- Agregar información de precios, catálogo o políticas

El archivo se carga al iniciar el backend sin necesidad de recompilar.

---

## Variables de entorno

| Variable | Default | Descripción |
|----------|---------|-------------|
| `BACKEND_PORT` | `8000` | Puerto expuesto del backend |
| `LLM_PROVIDER` | `ollama` | `ollama` o `openai` |
| `OLLAMA_URL` | `http://ollama:11434` | URL de Ollama |
| `OLLAMA_MODEL` | `llama3.2:3b` | Cualquier modelo disponible en Ollama |
| `OPENAI_API_KEY` | — | Requerido si `LLM_PROVIDER=openai` |
| `OPENAI_MODEL` | `gpt-4o-mini` | Modelo de OpenAI |
| `WHISPER_MODEL` | `base` | `tiny` \| `base` \| `small` \| `medium` |
| `LANGUAGE` | `es` | `es` \| `en` \| `auto` |
| `SILENCE_TIMEOUT` | `2.5` | Segundos de silencio antes de forzar flush (VAD servidor) |
| `SILENCE_DB` | `-35` | Umbral de volumen VAD servidor (dB) |

---

## GPU NVIDIA (opcional)

Descomenta las líneas `deploy:` en el servicio `ollama` dentro de `docker-compose.yml`:

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```

---

## Usar OpenAI en lugar de Ollama

```bash
# en .env
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4o-mini
```

```bash
docker compose up --build backend
```

---

## Stack

| Capa | Tecnología |
|------|-----------|
| App | Expo / React Native (web + iOS + Android) |
| Web standalone | HTML + JS vanilla |
| Audio | Web Audio API, MediaRecorder |
| WebSocket | nativo del navegador / React Native |
| Backend | FastAPI + Uvicorn |
| STT | faster-whisper (CPU int8) |
| LLM | Ollama (`llama3.2:3b`) o OpenAI |
| VAD audio | ffmpeg `volumedetect` (servidor) |
| Infraestructura | Docker Compose |
