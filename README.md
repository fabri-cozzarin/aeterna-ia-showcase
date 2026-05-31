<div align="center">

# AETERNA IA

### Plataforma SaaS multi-tenant de agentes conversacionales con IA

*Atiende clientes por WhatsApp 24/7, gestiona reservas de punta a punta y deriva a un humano cuando hace falta — con aislamiento total entre clientes bajo un modelo Zero-Trust.*

`Python` · `Flask` · `DeepSeek` · `Supabase` · `n8n` · `Qdrant` · `WhatsApp Cloud API` · `Chatwoot`

</div>

---

> **Sobre este repositorio.** Esta es la **vidriera técnica** de AETERNA IA: documenta la arquitectura, las decisiones de diseño y las capacidades del producto. **No contiene el código fuente completo ni credenciales** — el producto es software propietario en producción. Ver [LICENSE](LICENSE).

---

## El problema

Los negocios de servicios (gastronomía, hotelería, turismo) pierden reservas porque **nadie puede responder WhatsApp al instante, todo el día, en varios idiomas, sin equivocarse**. Los chatbots de menú rígido frustran y no cierran ventas; contratar personal para eso no escala.

## La solución

Un **agente conversacional con IA real** que conversa de forma natural en el idioma del cliente, entiende la intención, responde dudas del negocio, **toma la reserva completa** y la registra en Google Sheets + Calendar — y deriva a un humano cuando conviene. Un solo despliegue sirve a **muchos negocios a la vez**, cada uno con sus datos y credenciales totalmente aislados.

---

## Arquitectura

El cambio de diseño clave fue **mover toda la lógica de negocio a un Core en Python**, dejando la orquestación visual (n8n) "fina": recibe el webhook, hace un ACK temprano (<50 ms) y reenvía el mensaje al Core. Esto eliminó una clase entera de fallos silenciosos de los flujos de ~115 nodos y dejó la lógica **testeable y versionada**.

```
WhatsApp / Meta
      │  webhook
      ▼
ORCHESTRATOR (n8n, fino) ── ACK temprano <50 ms ──┐
      │  HTTP POST /api/v1/ingest                  │
      ▼                                            │
┌──────────────── CORE (Python / Flask + waitress) ───────────────┐
│  1. parse        2. resolver tenant (+cache)   3. tenant activo   │
│  4. espejo → Chatwoot   5. IA (memoria + DeepSeek)                │
│  6. detectar reserva    7. Google Sheets + Calendar (OAuth)       │
│  8. responder → WhatsApp + espejo saliente   9. telemetría        │
└───────────────────────────┬──────────────────────────────────────┘
                            │ on error
                            ▼
                  ERRORHANDLER (n8n) → Telegram + log
```

Detalle completo en **[docs/ARQUITECTURA.md](docs/ARQUITECTURA.md)**.

---

## Capacidades

| Capacidad | Descripción |
|---|---|
| **Atención 24/7 por WhatsApp** | WhatsApp Cloud API de Meta (Graph v21). |
| **Conversación con IA** | Motor sobre DeepSeek, prompt agnóstico de rubro, contexto e historial. |
| **Multi-idioma** | Detección y *lock* de idioma por conversación. |
| **Memoria persistente** | Recuerda al cliente entre mensajes y reinicios (no re-saluda). |
| **Gestión de reservas** | Extrae fecha/hora/personas → Google Sheets + Calendar del tenant. |
| **Handoff humano** | Espejo bidireccional con Chatwoot. |
| **Multi-tenant aislado** | N clientes en un despliegue; datos nunca se cruzan (Zero-Trust). |
| **Agente de marketing** | Genera contenido de marca (texto + imagen) con aprobación humana. |

---

## Stack

| Capa | Tecnología |
|---|---|
| IA conversacional | DeepSeek (`deepseek-chat`) |
| Embeddings / RAG | OpenAI `text-embedding-3-large` (3072d) · Gemini |
| Vector DB | Qdrant Cloud · ChromaDB (fallback) |
| Backend | Python · Flask · waitress (WSGI prod) |
| Orquestación | n8n |
| Base de datos | Supabase (PostgreSQL + RLS) |
| Mensajería | WhatsApp Cloud API (Meta) |
| Atención humana | Chatwoot |
| Productividad | Google Calendar + Sheets (OAuth por-tenant) |
| Infra | DigitalOcean · PM2 · nginx (TLS) |

---

## Seguridad — Zero-Trust

- **`tenant_id` obligatorio en todas las queries**: ningún cliente ve datos de otro.
- **Row-Level Security** en PostgreSQL + credenciales por canal aisladas (JSONB).
- **Token interno** en todas las peticiones al Core; nginx con HSTS y headers de seguridad.
- Secretos fuera del control de versiones; superficie de API anónima auditada y cerrada.

---

## Rendimiento

Prueba de estrés (1050 peticiones), tras endurecer el Core (waitress + pool acotado con backpressure + cache de tenant):

| Métrica | Antes | Después |
|---|---|---|
| Throughput | 15 req/s | **110 req/s** (7.3×) |
| Latencia ACK p50 | 861 ms | **133 ms** |
| Errores / caídas | 0 | **0** |

---

## Decisiones técnicas destacadas

- **Lógica en el Core, no en n8n** → de un flujo visual de ~115 nodos a Python testeable.
- **Proceso único deliberado** (waitress + pool de hilos) en vez de forzar multi-worker y romper la memoria en RAM.
- **Diagnóstico de causa raíz**: el bug de "re-saludo" se rastreó hasta una base SQLite versionada que el deploy restauraba corrupta — se corrigió de raíz, no se tapó.
- **Seguridad auditada** con linter de Supabase + escaneo de secretos.

---

<div align="center">

**Software propietario.** Demostración de arquitectura para portafolio.
La operación en vivo está protegida por credenciales que no forman parte de este material.

</div>
