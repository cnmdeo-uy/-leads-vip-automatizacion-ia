# Ecosistema de Automatización IA Autónomo — Triage de Leads VIP (versión simplificada, sin Slack, 100% gratuita)

Proyecto final del curso. Sistema que clasifica leads comerciales usando IA (Claude, vía Anthropic API) y solo contacta a los leads de mayor valor (VIP) tras una aprobación humana explícita, hecha directamente en Airtable. Todo el stack se puede montar sin pagar nada: n8n self-hosted, Airtable en su plan gratuito, Claude con el crédito de bienvenida, y correo por SMTP con contraseña de aplicación (sin Google Cloud ni OAuth).

**Video demo (3 min):** https://drive.google.com/file/d/1FD1SZuBNf94_yKuQtwMnAB_Ys8GdsrJj/view?usp=sharing
**Base de Airtable (solo lectura):** https://airtable.com/appAbIVAFv12IvoO2/shrbihD7tH6gzrb9G

## Índice del repositorio

| Archivo | Contenido |
|---|---|
| `Diagrama_Arquitectura.pdf` | Diagrama completo, esquema de la base de datos, lógica de orquestación, plan de pruebas y checklist de seguridad. |
| `Workflow_1_Clasificacion.json` | Blueprint principal: clasifica leads y decide su ruta. |
| `Workflow_2_Envio_Aprobado.json` | Blueprint corto: envía la propuesta a los leads VIP una vez aprobados en Airtable. |
| `arquitectura.png` | Imagen del diagrama de arquitectura (incluida también dentro del PDF). |
| `evidencias/` | Carpeta destinada a las capturas de pantalla de las ejecuciones. |

## 1. Caso de uso

**Clasificación y triage de leads VIP, con aprobación humana dentro de Airtable (sin Slack).** Un lead se carga en Airtable. El sistema:

1. Normaliza los datos recibidos.
2. Verifica que el lead no haya sido procesado ya (anti-loop).
3. Verifica que Email y Mensaje estén completos.
4. Envía el lead a Claude con un prompt estructurado que devuelve `categoria` (`VIP` / `Estandar` / `Descartar`), `score` (0-100) y `justificacion`, en JSON.
5. Si la llamada a la IA falla o el JSON es inválido, registra el error en la tabla `Errores` y marca el lead como `Error IA`, sin detener el resto del sistema.
6. Enruta según la categoría:
   - **Estándar** → envía Gmail automáticamente y marca `Enviado`.
   - **Descartar** → solo actualiza el estado a `Descartado`.
   - **VIP** → marca el estado como `Esperando Aprobación` y **se detiene**. No hay notificación externa: el lead queda visible en la base para revisión manual.
7. Un humano revisa los leads en estado `Esperando Aprobación` directamente en Airtable y marca el casillero **Aprobado**.
8. Ese cambio dispara el **segundo flujo** (más corto), que envía la propuesta por Gmail y actualiza el estado final a `Enviado`.

## 2. Tecnologías utilizadas (4/4 requeridas) — costo $0

- **Orquestador:** n8n, corriendo local (self-hosted vía `npx n8n` o Docker). Gratis, open source, no requiere n8n Cloud.
- **Base de datos:** Airtable en su plan gratuito (tablas `Leads` y `Errores`, relacionadas). También funciona como mecanismo de aprobación humana.
- **Procesamiento IA:** Anthropic Claude, vía HTTP Request a `api.anthropic.com/v1/messages`, con `max_tokens` limitado y prompt dinámico. Las cuentas nuevas reciben ~$5 de crédito gratuito (sin tarjeta, solo verificación telefónica), suficiente para todo el volumen de pruebas de este proyecto.
- **Canal de salida:** correo por **SMTP** (nodo nativo "Send Email" de n8n) contra `smtp.gmail.com`, autenticado con una **contraseña de aplicación** de Gmail. Esto evita crear un proyecto en Google Cloud Console y pasar por el flujo de OAuth 2.0 (que a veces pide asociar una tarjeta, aunque no cobre).

> Ninguno de los pasos de este proyecto requiere ingresar una tarjeta de crédito.

## 3. Estructura de Airtable

### Tabla `Leads`
| Campo | Tipo | Notas |
|---|---|---|
| Nombre | Texto | |
| Email | Email | |
| Empresa | Texto | Opcional |
| Mensaje | Texto largo | |
| Estado | Single select | `Pendiente`, `Procesado por IA`, `Esperando Aprobación`, `Enviado`, `Descartado`, `Error IA`, `Error - Datos Incompletos` |
| Score_IA | Número (0-100) | Comparado siempre como número, nunca como texto |
| Categoria | Single select | `VIP`, `Estandar`, `Descartar` |
| Justificacion_IA | Texto largo | |
| **Aprobado** | **Checkbox** | Lo marca un humano manualmente; dispara el Flujo 2 |
| Errores_Link | Link to another record | Relación con `Errores` |

### Tabla `Errores`
| Campo | Tipo | Notas |
|---|---|---|
| Fecha | Fecha/Hora | |
| Nodo | Texto | Nombre del nodo que falló |
| Detalle_Error | Texto largo | Mensaje crudo del error |
| Lead_ID | Link to another record | Relación con `Leads` |

### Vistas necesarias en Airtable
- **Pendientes:** filtro `Estado = Pendiente` → dispara el Flujo 1.
- **Para Enviar:** filtro `Aprobado = true AND Estado = Esperando Aprobación` → dispara el Flujo 2.

**Link de solo lectura a la base de Airtable:** https://airtable.com/appAbIVAFv12IvoO2/shrbihD7tH6gzrb9G

## 4. Cómo importar los flujos en n8n

1. Abrí tu instancia de n8n.
2. **Workflows → Import from File** y seleccioná `Workflow_1_Clasificacion.json`. Repetí con `Workflow_2_Envio_Aprobado.json`.
3. Configurá las credenciales (no incluidas en los JSON por seguridad):
   - **Anthropic API** (API key propia, con el crédito gratuito de bienvenida).
   - **Airtable** (Personal Access Token) y reemplazá `AIRTABLE_BASE_ID` por el ID real de tu base.
   - **SMTP** (ver sección 5 más abajo — reemplaza a Gmail OAuth, es 100% gratis).
4. Creá las vistas `Pendientes` y `Para Enviar` en Airtable (ver arriba).
5. Activá ambos flujos y probá con un registro de ejemplo.

## 5. Configurar el envío de correo sin costo (SMTP en vez de OAuth)

Para evitar crear un proyecto en Google Cloud Console (que en algunos casos pide asociar una tarjeta), el envío de correo usa el nodo nativo **Send Email** de n8n contra el servidor SMTP de Gmail:

1. En tu cuenta de Gmail, activá la verificación en dos pasos (Cuenta de Google → Seguridad → Verificación en dos pasos). Es un requisito de Google para poder generar contraseñas de aplicación, y es gratis.
2. Andá a Cuenta de Google → Seguridad → Contraseñas de aplicaciones. Generá una nueva, elegí "Otra (nombre personalizado)" y ponele por ejemplo "n8n-leads".
3. Copiá la contraseña de 16 caracteres que te genera (no es tu contraseña normal de Gmail).
4. En n8n, creá una credencial de tipo **SMTP** con estos datos:
   - Host: `smtp.gmail.com`
   - Port: `465` (SSL) o `587` (STARTTLS)
   - User: tu dirección de Gmail completa
   - Password: la contraseña de aplicación de 16 caracteres
5. Asigná esa credencial a los nodos `Enviar Propuesta (Estandar) - SMTP` y `Enviar Propuesta VIP - SMTP` en ambos workflows, y completá el campo `fromEmail` con tu dirección de Gmail.

Este método no requiere Google Cloud Console, no requiere OAuth, y no pide tarjeta en ningún paso.

## 6. Manejo de errores y resiliencia

- El nodo **HTTP Request - Claude API** tiene `continueOnFail` habilitado para no cortar la ejecución ante un fallo de red o de la API.
- El **Code - Parsear y Validar JSON** valida que la respuesta tenga los campos esperados (`categoria`, `score`) antes de continuar.
- El **IF - Error de IA** deriva a una rama de registro (tabla `Errores`) + marca `Error IA` en el lead, replicando el patrón Resume/Break.
- El **IF - Datos Completos** filtra leads con Email o Mensaje vacíos antes de gastar tokens de IA.
- El **IF - Evitar Bucle Infinito** compara el campo `Estado` (string vs string) para no reprocesar un lead ya marcado.
- En el Flujo 2, el envío de Gmail tiene `continueOnFail`, y un IF posterior registra cualquier error de envío en la tabla `Errores` antes de marcar el estado final.

## 7. Punto de validación humana (HITL) — sin Slack

Este es el cambio principal respecto a la versión anterior del proyecto: **no hay ninguna integración de mensajería externa**. La aprobación ocurre dentro de la misma base de datos:

1. El Flujo 1 detiene la ejecución del lead VIP actualizando su Estado a `Esperando Aprobación`.
2. Un humano abre Airtable, revisa el lead (nombre, empresa, mensaje, score y justificación de la IA quedan visibles en el mismo registro) y marca el checkbox **Aprobado**.
3. Ese cambio de valor hace que el registro entre en la vista `Para Enviar`, la cual dispara el Flujo 2.
4. El Flujo 2 envía el correo y marca el estado final como `Enviado`.

Esto cumple el requisito de "el sistema espere aprobación antes de ejecutar una acción crítica" sin agregar una integración adicional.

## 8. Plan de pruebas (6 ejecuciones mínimas)

| # | Escenario | Resultado esperado |
|---|---|---|
| 1 | Lead completo, sin señales de alto valor | Categoria `Estandar`, Gmail enviado automáticamente |
| 2 | Lead con cargo directivo/alto presupuesto mencionado | Categoria `VIP`, Estado = `Esperando Aprobación`, sin envío |
| 3 | Se marca manualmente `Aprobado = true` en el lead VIP anterior | Flujo 2 se dispara, Gmail enviado, Estado = `Enviado` |
| 4 (camino infeliz) | Email o Mensaje vacío | Se detiene antes de llamar a la IA, Estado = `Error - Datos Incompletos` |
| 5 (camino infeliz) | Simulación de error 5xx en la API de Claude | Se registra en tabla `Errores`, Estado = `Error IA`, no rompe el flujo |
| 6 | Mismo lead reenviado dos veces | El segundo envío es bloqueado por el filtro anti-loop |

## 9. Checklist de seguridad

- [x] Filtro anti-loop basado en `Estado`.
- [x] Comparaciones de tipo correctas (`Score_IA` numérico vs numérico).
- [x] Prompt de IA 100% dinámico, sin datos hardcodeados.
- [x] Credenciales gestionadas por el sistema de Credentials de n8n — nunca en el JSON exportado.
- [x] Rutas de error ante datos faltantes y fallos de API/envío.

## 10. Evidencias

Esta carpeta (`evidencias/`) debe incluir, antes de la entrega final:

- Captura del trigger disparándose (Flujo 1).
- Captura de la ejecución completa del Flujo 1 en n8n (todos los nodos en verde).
- Captura del registro en Airtable en estado `Esperando Aprobación`, con el checkbox `Aprobado` sin marcar.
- Captura del mismo registro luego de marcar `Aprobado`, y de la ejecución del Flujo 2.
- Captura del correo final recibido en Gmail.
- Captura de al menos un registro en la tabla `Errores` generado durante el test de estrés.
- Video demo de 3 minutos, con las API Keys ocultas — ver link arriba, en la introducción de este documento.

## 11. Estado de la entrega

Este sistema fue construido, conectado y probado de punta a punta en una instancia real de n8n, con las 3 credenciales activas (Anthropic, Airtable, SMTP). Las 6 ejecuciones del plan de pruebas (Estándar, VIP, Descartar, Datos Incompletos, Error de API, Anti-loop) fueron corridas y documentadas con capturas en la carpeta `evidencias/`. El video demo muestra el flujo funcionando en vivo.
