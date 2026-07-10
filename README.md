# Tibu Agents — Playground de asistente embebido (Open WebUI)

Demo **100% local**: una app "host" simulada que embebe **Open WebUI** en un `<iframe>`
(como una burbuja de chatbot) y le pasa contexto mediante `postMessage`. Datos ficticios.

Sirve para entender cómo se integra un asistente de IA embebido dentro de otra app.

## Qué incluye
- `playground.html` — la app host simulada (dashboard + burbuja de asistente).
- `docker-compose.yml` — levanta **Open WebUI + Ollama (modelo local) + el playground**.

## Requisitos
- **Docker Desktop** (corriendo). Nada más.

## Levantarlo (1 comando)
```bash
docker compose up -d
```
Esto expone:
- **Open WebUI** → http://localhost:3000
- **Playground** → http://localhost:8000
- **Ollama** (modelo local, sin API key)

## Configuración inicial (una sola vez)
1. Abre **http://localhost:3000** y **regístrate** — el **primer usuario queda como admin**.
2. Baja un modelo local:
   ```bash
   docker compose exec ollama ollama pull llama3.2
   ```
   *(alternativa: conecta tu API key de OpenAI en Admin → Settings → Connections)*
3. **Clave para el `postMessage`:** en Open WebUI → tu avatar → **Settings → Interface** →
   activa **"iframe Sandbox Allow Same Origin"**. Sin esto, el host no puede inyectar prompts
   (host e iframe son orígenes distintos y Open WebUI los descarta por seguridad).

## Usar el playground
Abre **http://localhost:8000** → dashboard "Panel ICEST" con un botón **💬** abajo a la derecha.
- Clic en **💬** → se abre el asistente (Open WebUI embebido).
- Clic en una **tarjeta de proyecto** → abre el asistente **y le inyecta el contexto** del proyecto
  vía `postMessage` (verás el prompt precargado en el chat).

## Cómo funciona (breve)
- El host (`:8000`) embebe Open WebUI (`:3000`) en un `<iframe>`.
- Open WebUI **soporta embed de forma nativa**: escucha `postMessage({ type, text })` con tipos
  `input:prompt`, `input:prompt:submit`, `action:submit`.
- Por ser cross-origin, requiere el toggle **"iframe Sandbox Allow Same Origin"** (paso 3).

## Apagar / limpiar
```bash
docker compose down       # detiene todo (conserva datos)
docker compose down -v    # detiene y BORRA los datos (usuarios, chats, modelo)
```

---
*Ejercicio de aprendizaje. Los datos del dashboard son ficticios.*
