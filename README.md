# FinBot: AI Agent de WhatsApp para consultas financieras

**Tu analista, en WhatsApp.** Un agente de IA que responde preguntas financieras por WhatsApp con cifras exactas, calculadas en vivo con los datos de la empresa.

> **Pregunta:** *"¿Cuánto vendimos en CDMX en octubre vs presupuesto?"*
> **Respuesta del agente:** *"Octubre · CDMX: $1,765,000 vs $1,813,000 de presupuesto: −$48,000 (−2.6%)."*

### 👉 [Pruébalo aquí: demo interactiva](https://alainmauricio.github.io/finbot-ai-agent-whatsapp/)

Haz una pregunta y mira la respuesta en el teléfono y el cambio en la hoja de cálculo. La demo recrea cómo responde el agente, con datos ficticios.

[![Demo interactiva de FinBot](docs/demo.png)](https://alainmauricio.github.io/finbot-ai-agent-whatsapp/)

## El problema

En la mayoría de las empresas medianas las cifras viven en hojas de cálculo, y quienes las necesitan (dirección, gerencias, ventas) están en juntas o en la calle. Cada duda se vuelve un mensaje a finanzas y una espera.

## Qué hace el agente

- Responde en lenguaje natural sobre ventas, gastos, utilidad, margen, variación contra presupuesto y comparativo contra el año anterior, por mes, trimestre, unidad de negocio o concepto.
- Lee los datos en el momento de cada pregunta: la respuesta siempre refleja la cifra más reciente.
- Controla el acceso por número de teléfono y rol (consulta o edición). Un número no autorizado nunca llega a la IA.
- Para modificar una cifra pide confirmación explícita y registra quién la cambió y cuándo.
- Registra cada pregunta y respuesta en una bitácora de auditoría.
- Mide las horas de trabajo manual ahorradas.

## Cómo funciona

![Arquitectura](docs/arquitectura.png)

1. El usuario escribe por WhatsApp (API oficial de Meta).
2. Un flujo en n8n valida el número y su rol antes de que la pregunta llegue al modelo.
3. Un agente de IA (Google Gemini) interpreta la pregunta y elige los filtros.
4. **Un módulo de cálculo con código** obtiene las cifras: sumas, variaciones, utilidad, margen y comparativos. La IA no hace aritmética.
5. El agente redacta la respuesta y la envía por el mismo chat.

## Decisiones de diseño

| Decisión | Por qué |
| --- | --- |
| Los cálculos los hace código, no el modelo de lenguaje | Un LLM se equivoca al sumar cientos de filas; el código no. El cálculo se validó en 15 casos contra un cálculo independiente |
| Los permisos se deciden con reglas antes de la IA | El rol de consulta ni siquiera tiene acceso a la herramienta de escritura |
| Datos en formato largo (una fila por periodo, unidad y concepto) | Filtrado y cálculo precisos sobre cualquier combinación |
| API oficial de WhatsApp | Apto para operación empresarial, no solo para una demo |

## Stack

n8n (AI Agent, memoria por conversación, herramientas y sub-workflows) · WhatsApp Cloud API · Google Gemini · Google Sheets · Docker

## Más allá de finanzas

El mismo patrón responde preguntas recurrentes de cualquier área: estatus de pedidos e inventario, facturas por cobrar o por pagar, avance de ventas contra meta, vencimiento de derechos de contenido, vacaciones del personal.

## Sobre este repositorio

Este es un repositorio de presentación del proyecto. La implementación (workflows, código de cálculo y pruebas) es privada. Si quieres verla funcionando o implementarla en tu empresa, escríbeme.

## Autor

**Alain Mauricio Hernández** · AM Automation AI
[LinkedIn](https://www.linkedin.com/in/amhernandez1986) · [alainmauricioh@gmail.com](mailto:alainmauricioh@gmail.com)

© 2026 Alain Mauricio Hernández. Todos los derechos reservados.
