# Arquitectura — AETERNA IA

> Documento técnico de la vidriera. No incluye código fuente ni credenciales.

## 1. Principio rector: orquestación en el Core

El producto nació sobre flujos visuales de n8n de ~115 nodos. Esa arquitectura era difícil de depurar: los fallos eran silenciosos y el cableado entre nodos era frágil. La decisión de diseño central fue **invertir la responsabilidad**:

- **n8n queda "fino"**: webhook → ACK temprano (<50 ms) → POST del mensaje crudo al Core.
- **El Core (Python) hace TODA la lógica**: parseo, resolución de tenant, IA, reservas, envío, telemetría.

Resultado: lógica **testeable, versionada y depurable**, con una clase entera de bugs eliminada.

## 2. Flujo de un mensaje (ingest)

```
1. parse_inbound      Normaliza payload (Meta + Chatwoot); ignora status-callbacks.
2. fetch_tenant       Resuelve el cliente por phone_number_id real (+ entry.id/WABA),
                      con cache TTL (positiva y negativa) para no golpear la base.
3. is_active          Verifica tenant activo y cuota.
4. mirror entrante    Espeja el mensaje del cliente a Chatwoot.
5. process_messages   Construye el prompt (agnóstico de rubro) + memoria + DeepSeek.
6. extract_lead       Detecta reserva (tipo/fecha/hora/personas), multi-idioma.
7. handle_reservation Registra en Google Sheets + Google Calendar (OAuth por-tenant).
8. responder          Envía la respuesta a WhatsApp + espeja salida a Chatwoot.
9. telemetría         Registra el turno en Supabase.
```

Ante un error en cualquier paso, el flujo deriva al **ERRORHANDLER** (n8n), que alerta por Telegram y registra en Supabase, y el cliente recibe un mensaje de cortesía (no silencio).

## 3. Memoria conversacional de tres niveles

| Nivel | Soporte | Rol |
|---|---|---|
| **L1** | RAM (ventana reciente por cliente) | Contexto inmediato, ultrarrápido. |
| **L2** | SQLite (perfil + historial) | Persistencia. **Rehidrata L1 tras un reinicio.** |
| **L3** | CRM externo | Sincronización opcional por tenant. |

La rehidratación L1←L2 es lo que evita el "re-saludo": la conversación sobrevive a deploys y reinicios. Cada proceso usa su propia base SQLite (single-writer); las bases vivas están fuera del control de versiones.

## 4. Multi-tenant y Zero-Trust

- **`tenant_id` en todas las queries.** No hay acceso a datos sin filtro de tenant.
- **`tenants`** (identidad) + **`tenant_channels`** (credenciales por canal en JSONB:
  `whatsapp_meta` · `chatwoot` · `gsheets` · `gcalendar`).
- **RLS (Row-Level Security)** en PostgreSQL como segunda barrera a nivel de base.
- **Token interno** en peticiones al Core; **nginx** con TLS, HSTS y headers de seguridad.

## 5. Escalabilidad

- **waitress** (WSGI de producción) reemplaza el servidor de desarrollo de Flask.
- **Pool de hilos acotado** con **backpressure** (`503` al saturar) para el ingest.
- **Cache de tenant (TTL)** evita un round-trip por mensaje.

El Core corre como **proceso único** por la memoria L1 en RAM y el SQLite single-writer.
**Camino de escalado horizontal**: externalizar L1 a Redis y el ingest a una cola/broker,
para correr múltiples instancias del Core tras un balanceador.

## 6. Resiliencia

- ACK temprano: el proveedor recibe confirmación en ms; el trabajo pesado va asíncrono.
- Try/except con telemetría en el orquestador: un mensaje fallido no tumba el servicio.
- Self-healing de memoria: si la base de memoria se daña, el ingest sigue (solo pierde contexto).
