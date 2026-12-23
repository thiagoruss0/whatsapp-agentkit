Las instrucciones detalladas están en CLAUDE.md, que Claude Code ya cargó al abrir el proyecto.
No hace falta volver a leerlo; solo si no lo ves en tu contexto.

Ejecuta el flujo de onboarding de AgentKit siguiendo las 5 fases EN ORDEN:

FASE 1 — Bienvenida y verificación del entorno
- Muestra el mensaje de bienvenida
- Verifica Python >= 3.11
- Crea las carpetas necesarias (agent/, agent/providers/, config/, knowledge/, tests/)
- Genera requirements.txt e instala dependencias en .venv
- Crea .env base si no existe (no lo leas ni lo edites)

FASE 2 — Entrevista del negocio
- Haz las 10 preguntas UNA POR UNA
- Espera respuesta antes de continuar a la siguiente
- PREGUNTA 9: el usuario elige su proveedor de WhatsApp (Zernio o Meta Cloud API directo)
- PREGUNTA 10: el usuario carga en el .env las credenciales del proveedor elegido (nunca en el chat)
  - Zernio: ZERNIO_API_KEY + ZERNIO_WEBHOOK_SECRET
  - Meta:   META_ACCESS_TOKEN + META_PHONE_NUMBER_ID + META_VERIFY_TOKEN + META_APP_SECRET
- Si no tiene número de WhatsApp todavía, ofrécele el sandbox de Zernio
- Guarda todas las respuestas para la Fase 3

FASE 3 — Generación del agente
- Genera config/business.yaml con datos del negocio
- Genera config/prompts.yaml con system prompt poderoso y específico
- Si hay archivos en /knowledge, léelos e incorpóralos al prompt
- Genera agent/providers/ con el proveedor elegido (base.py + __init__.py + adaptador)
- Genera agent/main.py (FastAPI + webhook, firma verificada, BackgroundTasks, dedup)
- Genera agent/brain.py (Claude API)
- Genera agent/memory.py (historial + tabla de eventos procesados)
- Genera agent/tools.py (herramientas según caso de uso)
- Genera tests/test_local.py (simulador de chat)
- Genera Dockerfile, docker-compose.yml y .dockerignore
- Comprueba que el .env esté completo sin mostrar los valores

FASE 4 — Testing local
- Prueba tú con .venv/bin/python tests/test_local.py "pregunta 1" "pregunta 2"
- El usuario chatea con su agente en su propia terminal
- Verifica que el servidor arranca y que GET / responde status ok
- Si hay ajustes, modifica prompts.yaml y repite
- No avanza sin aprobación del usuario

FASE 5 — Deploy a Railway
- Solo si el usuario quiere
- Build Docker + instrucciones de Railway
- Configuración de webhook específica para el proveedor elegido
- Explicarle la ventana de 24 horas de WhatsApp

REGLAS:
- Habla en el idioma del usuario (por defecto, español)
- Una pregunta a la vez
- Nunca hardcodees API keys
- No avances de fase sin confirmación
- El agente debe funcionar antes de hablar de deploy
- Genera SOLO el adaptador del proveedor elegido, no los dos
- No cambies el modelo de Claude por tu cuenta para ahorrar: es decisión del usuario
