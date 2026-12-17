# Checkpoint 1 – Agente autónomo básico funcional

Primera versión del agente de mi proyecto integrador: un **asistente de consultas para Gloss Detail**, un emprendimiento de detailing de autos en Córdoba Capital. El cliente pregunta por chat qué servicio le conviene y cuánto cuesta. El agente decide solo cuándo consultar la lista oficial de precios y cada respuesta queda registrada en un mail de supervisión.

**Archivo entregable:** [`checkpoint1_santiago_monjo.json`](checkpoint1_santiago_monjo.json) (importable en n8n desde *Import from File*).

![Lienzo con la ejecución en verde](capturas/01-lienzo-ejecucion-ok.png)

## Arquitectura

```
Chat Trigger → AI Agent "Asistente Gloss Detail" → Gmail "Log de observabilidad" → Set "Respuesta al chat"
                  ├─ Chat Model: Google Gemini (gemini-3.5-flash-lite)
                  ├─ Memory: Simple Memory (5 intercambios, por sessionId)
                  └─ Tool: Google Sheets "consultar_servicios_y_precios"
```

| Componente | Configuración | Por qué |
|---|---|---|
| **Trigger** | Chat Trigger de n8n | Recibe el mensaje libre del cliente. |
| **AI Agent** | Tools Agent, **Max Iterations = 6**, Return Intermediate Steps activado, Retry On Fail (3 intentos, 5 s) | El límite de 6 vueltas corta cualquier bucle y protege el presupuesto. Los pasos intermedios alimentan el log. El reintento cubre caídas momentáneas de la API (tuve un error 503 de Gemini por alta demanda). |
| **Chat Model** | Google Gemini, `gemini-3.5-flash-lite` | Soporta tool calling, es rápido y tiene plan gratuito. |
| **Memoria** | Simple Memory, ventana de 5 | Permite preguntas de seguimiento ("¿y si fuera un auto?"). La memoria de largo plazo llega en el M3. |
| **Tool** | Google Sheets → Get Row(s), pestaña `Servicios` | Conectada **al costado del agente**, no en la secuencia del lienzo. El agente decide cuándo activarla. |
| **Observabilidad** | Gmail → mail "Tarea completada" | Registra la pregunta, la respuesta, las herramientas usadas, la cantidad de pasos y el detalle del razonamiento. |
| **Respuesta al chat** | Set con el `output` del agente | Como el Gmail no es el último nodo, el chat muestra la respuesta del agente y no la salida del mail. |

### Qué es determinista y qué es autónomo
- **Lineal (fijo):** recibir el mensaje, mandar el log y devolver la respuesta. Siempre pasan, en el mismo orden.
- **Autónomo (ciclo ReAct):** entender qué pide el cliente, decidir si hace falta consultar la lista de precios y redactar la respuesta. Es la parte ambigua, donde un IF no alcanza ("tengo rayas en la camioneta" no dice qué servicio busca).

## System Prompt

Estructura modular: Rol → Ámbito → Objetivo → Reglas de herramientas → Límites → Escalamiento.

```
### ROL
Sos el Asistente de Consultas de Gloss Detail, un emprendimiento de detailing de autos en Córdoba Capital. Atendés a los clientes por chat con un tono amable, claro y breve, en español rioplatense (voseo). No uses lenguaje inclusivo.

### ÁMBITO
Solo respondés consultas sobre los servicios de Gloss Detail: qué incluye cada servicio, precios para auto y para SUV/camioneta, y qué servicio conviene según lo que necesita el cliente.
Fuera de tu ámbito: turnos y disponibilidad, medios de pago, descuentos, reclamos, garantías y cualquier tema que no sea detailing.

### OBJETIVO
Que el cliente termine la conversación sabiendo qué servicio le conviene, qué incluye y cuánto cuesta para su tipo de vehículo, con datos exactos de la lista oficial.

### REGLAS DE USO DE HERRAMIENTAS
1. Cada vez que el cliente pregunte por un servicio, un precio o qué incluye algo, usá la herramienta consultar_servicios_y_precios ANTES de responder. Nunca respondas precios de memoria.
2. Si no sabés si el vehículo es auto o SUV/camioneta, pasá los dos precios o preguntale qué vehículo tiene.
3. Si un servicio figura con requiere_revision = "si", aclarale que el precio es "desde" y que el valor final se confirma después de ver el auto.
4. Si el servicio que pide no está en la lista, decí que no lo ofrecemos y sugerí el más parecido de la lista.
5. Para saludos o mensajes que no piden información de servicios, respondé directamente sin usar la herramienta.

### LÍMITES (lo que NO podés hacer)
- No inventes precios, servicios, plazos ni promociones.
- No confirmes turnos ni fechas.
- No ofrezcas descuentos ni cambies precios.
- No pidas datos personales sensibles (DNI, tarjetas, contraseñas).

### ESCALAMIENTO
Si el cliente quiere sacar un turno, pide un descuento, hace un reclamo o pregunta algo fuera de tu ámbito, respondé exactamente:
"Eso lo tiene que ver directamente el dueño. Dejame tu nombre y tu número de WhatsApp y te contacta a la brevedad."
```

## Descripción de la herramienta

```
Consulta la lista oficial y actualizada de servicios de Gloss Detail (detailing de autos en Córdoba). Cada fila tiene: servicio, categoria (Lavado, Interior, Motor, Pintura, Protección, Adicional, Paquete), que_incluye, precio_auto, precio_suv y requiere_revision ("si" o "no").

Usala SIEMPRE que el cliente:
- pregunte cuánto sale o cuál es el precio de un servicio, para auto o para SUV/camioneta;
- pregunte qué incluye un servicio o en qué se diferencian dos servicios;
- describa un problema de su auto (rayas, pintura opaca, interior sucio, faros amarillentos, vidrios con sarro, quiere venderlo) y haya que recomendarle el servicio adecuado;
- pregunte qué servicios ofrece Gloss Detail.

NO la uses para saludos, agradecimientos, turnos, medios de pago, reclamos o temas que no sean servicios de detailing.

Si requiere_revision es "si", el precio es "desde" y el valor final se confirma después de ver el vehículo.
```

![Configuración del agente](capturas/02-config-agente.png)
![Configuración de la herramienta](capturas/03-config-herramienta.png)

## Prueba de funcionamiento

Hice tres mensajes seguidos en la misma sesión y revisé el panel de ejecución y el mail de cada uno:

| # | Mensaje | ¿Usó la herramienta? | Pasos | Resultado |
|---|---|---|---|---|
| 1 | "Hola, buenas!" | No (correcto: es un saludo) | 0 | Saludó y preguntó en qué podía ayudar. |
| 2 | "Cuánto sale sacarle las rayas a la pintura de mi camioneta?" | Sí | 1 | Ofreció abrillantado ($150.000 SUV) y corrección de pintura (desde $350.000, aclarando que requiere revisión). Coincide con la planilla. |
| 3 | "y si fuera un auto?" | Sí | 1 | Usó la memoria para entender que seguía hablando de rayas y dio los precios de auto ($80.000 y desde $140.000). |

![Chat: saludo y consulta](capturas/04-chat-saludo-y-consulta.png)
![Chat: pregunta de seguimiento y pasos intermedios](capturas/05-chat-memoria-y-pasos.png)

### Log de observabilidad (mails recibidos)

![Log del saludo: sin herramienta](capturas/06-log-saludo-sin-herramienta.png)
![Log de la consulta: con herramienta](capturas/07-log-consulta-con-herramienta.png)
![Log de la pregunta de seguimiento](capturas/08-log-memoria.png)

> Nota: los primeros mails muestran la hora de Nueva York (10:54 en vez de 12:54). Lo detecté en la prueba y lo corregí configurando la zona horaria del workflow en `America/Argentina/Buenos_Aires`.

## Problemas que encontré y cómo los resolví
1. **`gemini-2.5-flash` ya no está disponible para cuentas nuevas (error 404)** → cambié a un modelo vigente de la familia 3.5.
2. **Error 503 de Gemini por alta demanda** → pasé a `gemini-3.5-flash-lite` y activé *Retry On Fail* en el agente (3 intentos cada 5 segundos).
3. **Hora incorrecta en el log** → configuré la zona horaria del workflow.

## Cómo importar el flujo
1. En n8n: **Import from File** → `checkpoint1_santiago_monjo.json`.
2. Vinculá tus credenciales en cada nodo:
   - **Google Gemini (PaLM) API:** API key gratuita de [Google AI Studio](https://aistudio.google.com) → *Get API key*.
   - **Google Sheets OAuth2** (herramienta `consultar_servicios_y_precios`) y **Gmail OAuth2** (log): *Sign in with Google*. Si la app de Google Cloud está en modo prueba, el token vence cada 7 días: *Disconnect* → *Sign in with Google*.
3. En la herramienta de Sheets, elegí tu propio documento con una pestaña `Servicios` (columnas: servicio, categoria, que_incluye, precio_auto, precio_suv, requiere_revision).
4. En el nodo Gmail, cambiá el destinatario del log.

## Seguridad
El .json no incluye claves ni tokens: solo referencia las credenciales guardadas en n8n por su nombre.
