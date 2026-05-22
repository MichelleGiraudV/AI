# Resumen Automático de Emails en Slack con IA (100% Automatizado)

Esta guía detalla paso a paso cómo configurar un flujo de trabajo en **n8n** para leer correos entrantes, procesarlos con Inteligencia Artificial (usando **Ollama** de forma local o **OpenAI/Anthropic** en la nube), generar un resumen estructurado y enviarlo directamente a un canal de **Slack**.

---

## 🏗️ Estructura del Flujo en n8n

El flujo requiere 3 componentes principales conectados visualmente:

```mermaid
graph LR
    Trigger[📧 Trigger: Email/Gmail] --> Chain[🧠 Basic LLM Chain]
    Model[🤖 Model: Ollama / OpenAI] --> Chain
    Chain --> Slack[💬 Action: Slack Send Message]
    
    style Trigger fill:#ff9900,stroke:#333,stroke-width:2px,color:#fff
    style Chain fill:#6c5ce7,stroke:#333,stroke-width:2px,color:#fff
    style Model fill:#a29bfe,stroke:#333,stroke-width:2px,color:#fff
    style Slack fill:#2eb67d,stroke:#333,stroke-width:2px,color:#fff
```

---

## 🛠️ Configuración Paso a Paso de los Nodos

### Paso 1: El Disparador (Trigger)
Este nodo inicia el flujo cada vez que llega un nuevo correo electrónico.

* **Opción A (Gmail)**: Usa el nodo **Gmail Trigger**.
  * **Event**: `Email Received`.
  * **Filters**: Puedes filtrar por etiquetas (ej. `Inbox`) o remitentes específicos.
* **Opción B (Cualquier correo - IMAP)**: Usa el nodo **Email Read (IMAP) Trigger**.
  * Configura las credenciales de tu proveedor (Outlook, Yahoo, dominio propio).

> [!TIP]
> Asegúrate de seleccionar el formato **Text** o **HTML** para el cuerpo del correo en la salida del nodo, ya que esto será lo que procese la IA.

---

### Paso 2: La Inteligencia Artificial (Procesamiento y Resumen)
Para realizar el resumen de forma profesional y con soporte nativo de agentes, usaremos el nodo **Basic LLM Chain** (o **Advanced AI** en n8n).

1. **Agregar nodo `Basic LLM Chain`**:
   Este nodo unirá la entrada del correo, las instrucciones (Prompt) y el modelo de IA.

2. **Conectar un Modelo (Model)**:
   Arrastra un subnodo de modelo y conéctalo al puerto de entrada del modelo en la cadena:
   * **Para IA Local (Ollama)**: Conecta el nodo **Ollama Model**.
     * **Model Name**: Selecciona tu modelo local (ej. `llama3` o `mistral`).
     * **Base URL**: `http://localhost:11434` (si n8n y Ollama corren en la misma máquina) o `http://host.docker.internal:11434` (si usas n8n en Docker).
   * **Para IA en la Nube (OpenAI / Anthropic)**: Conecta **OpenAI Chat Model** (ej. `gpt-4o-mini`) o **Anthropic Chat Model** (ej. `claude-3-5-sonnet`).

3. **Configurar el Prompt (Instrucciones para la IA)**:
   En el campo **Prompt / Text** de la cadena, define cómo quieres que se comporte el modelo. Usa variables dinámicas (expresiones de n8n) para inyectar los datos del correo:

   ```text
   Eres un asistente ejecutivo altamente eficiente. Tu tarea es analizar el siguiente correo electrónico y generar un resumen conciso y estructurado para Slack.

   ---
   REMITENTE: {{ $json.from.text }}
   ASUNTO: {{ $json.subject }}
   CONTENIDO: {{ $json.text }}
   ---

   Por favor, responde formateando la salida exactamente de la siguiente manera, utilizando Markdown de Slack:

   *📩 NUEVO CORREO RECIBIDO*
   *De:* [Inserta remitente aquí]
   *Asunto:* [Inserta asunto aquí]

   *📝 RESUMEN EJECUTIVO*
   [Escribe un resumen de 2 o 3 frases máximo con lo más importante]

   *⚡ ACCIONES REQUERIDAS*
   • [Acción 1 o "Ninguna"]
   • [Acción 2]

   *🔴 URGENCIA:* [Alta / Media / Baja] (Elige una basándote en el contenido)
   ```

---

### Paso 3: El Envío (Slack)
Este nodo recibe el texto formateado por la IA y lo publica en tu Slack corporativo o personal.

1. Agrega el nodo **Slack**.
2. **Resource**: `Message`.
3. **Operation**: `Post`.
4. **Channel**: Selecciona tu canal (ej. `#notificaciones-email` o `#general`).
5. **Text**: Usa una expresión para tomar el output directo de la IA:
   ```javascript
   {{ $json.text }}
   ```

---

## 🚀 Ventajas de este Flujo 100% Local (n8n + Ollama)
1. **Privacidad Absoluta**: Al usar Ollama y n8n localmente, ningún correo ni dato sensible sale de tu máquina a servidores de terceros.
2. **Coste $0**: Cero suscripciones a plataformas de automatización ni costes de API por token de LLM.
3. **Escalabilidad**: Puedes procesar miles de correos al día sin preocuparte por límites de cuotas.

---

## 💡 Consejos Pro para Optimizar el Flujo

* **Filtrado previo**: Si recibes mucho spam o correos automáticos (notificaciones del sistema), añade un nodo **Filter** o **If** después del disparador para ignorar correos que no necesiten resumen.
* **Adjuntos**: Si tus correos suelen llevar PDFs con facturas o contratos, puedes añadir un nodo de **PDF parser** conectado a la IA para que también resuma el contenido de los archivos adjuntos.
* **Botones de Acción en Slack**: Puedes enriquecer el mensaje de Slack añadiendo botones interactivos (ej. *"Marcar como Leído"*, *"Responder Plantilla Estándar"*) para que puedas gestionar tu bandeja de entrada sin salir de Slack.
