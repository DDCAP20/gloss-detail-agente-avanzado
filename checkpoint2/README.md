# Checkpoint 2 – Orquestación multi-agente con sub-workflows

Partí del agente del Checkpoint 1 y lo convertí en una arquitectura **Manager-Worker** con 3 workflows independientes.

**Entregable:** [`preentrega_modulo2_monjo_santiago.pdf`](preentrega_modulo2_monjo_santiago.pdf)

**Flujos exportados:** [`manager_modulo2_monjo_santiago.json`](manager_modulo2_monjo_santiago.json) · [`worker1_modulo2_monjo_santiago.json`](worker1_modulo2_monjo_santiago.json) · [`worker2_modulo2_monjo_santiago.json`](worker2_modulo2_monjo_santiago.json)

![Manager](capturas/m-lienzo.png)

## Arquitectura

```
MANAGER:  Chat → Clasificar intención ─┬─ CONSULTA_SERVICIOS → Contrato Cotizador → Execute Workflow → Worker 1 ─┐
                                       ├─ DERIVAR_AL_DUENO   → Contrato Derivar   → Execute Workflow → Worker 2 ─┼→ Unificar respuesta → Log → Respuesta al chat
                                       └─ Other (dudoso)     → Respuesta de escape ─────────────────────────────┘

WORKER 1 "Cotizador":  {session_id, consulta} → AI Agent + Google Sheets → {status, worker, data}
WORKER 2 "Derivar":    {session_id, mensaje}  → Information Extractor → IF → Sheets (Consultas) → Gmail al dueño → {status, worker, data}
```

| Workflow | Rol | Entrada | Salida |
|---|---|---|---|
| Manager - Gloss Detail | Orquestador | Mensaje del chat | Respuesta al cliente + log |
| Worker 1 - Cotizador | Especialista en servicios y precios | `session_id`, `consulta` | `{status, worker, data: {respuesta, herramientas_usadas}}` |
| Worker 2 - Derivar al dueño | Especialista en derivación | `session_id`, `mensaje` | `{status, worker, data: {registrado, respuesta}}` |

## Decisiones clave
- **Enrutamiento:** Text Classifier con taxonomía cerrada (`CONSULTA_SERVICIOS`, `DERIVAR_AL_DUENO`) y rama `Other` como vía de escape a supervisión humana.
- **Contrato de datos:** un Set antes de cada Execute Workflow pasa solo los 2 campos que necesita el Worker; *Wait For Sub-Workflow Completion* está activado.
- **Fallos:** cada Worker devuelve un JSON con `"status": "error"` si falla su nodo crítico. Los Execute Workflow tienen *On Error → Continue*, los Workers tienen un timeout de 60 s y "Unificar respuesta" usa un mensaje de respaldo.
- **Mejora del M1 aplicada:** el AI Agent del Worker 1 ahora tiene el prompt definido explícitamente (`promptType: define`).

## Pruebas
| # | Mensaje | Ruta | Resultado |
|---|---|---|---|
| 1 | Hola, buenas! | Worker 1 | Saludo sin herramienta ✅ |
| 2 | Cuánto sale el tratamiento cerámico para una camioneta? | Worker 1 | Desde $1.200.000 ✅ |
| 3 | Quiero sacar turno para el sábado | Worker 2 | Pide nombre y WhatsApp ✅ |
| 4 | Soy Lucía, mi WhatsApp es 351 444 5566, tengo un Corolla | Worker 2 | Fila + mail + confirmación ✅ |
| 5 | Quién ganó el partido de ayer? | Other | Escape a humano ✅ |
| 6 | (Worker 1 con modelo roto a propósito) | Worker 1 → error | El Manager responde con mensaje de respaldo ✅ |

## Cómo importar los flujos
1. En n8n: **Import from File** con cada `.json`, empezando por los Workers.
2. Vinculá tus credenciales:
   - **Google Gemini (PaLM) API:** API key gratuita de [Google AI Studio](https://aistudio.google.com) → *Get API key*.
   - **Google Sheets OAuth2** y **Gmail OAuth2:** *Sign in with Google*. Si la app de Google Cloud está en modo prueba, el token vence cada 7 días: *Disconnect* → *Sign in with Google*.
3. En el Manager, volvé a elegir cada Worker en los nodos **Llamar Worker 1/2** (los IDs cambian entre instancias).
4. En Google Sheets, el documento tiene que tener las pestañas `Servicios` y `Consultas`.

Las credenciales no viajan en los `.json`: solo se referencian por nombre.
