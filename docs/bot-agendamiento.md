# Reglas del bot de agendamiento de visitas

Este documento especifica el comportamiento esperado del bot de atención (Messenger/Instagram/WhatsApp) para la coordinación de visitas técnicas. Sirve como referencia para quien configure la automatización (Meta Business Suite, plataforma de chatbot, integración con Google Calendar/Drive), ya que ese flujo no vive en este repositorio.

## 1. Disponibilidad de respuesta

El bot debe responder en Messenger/Instagram de la **misma forma y con la misma disponibilidad 24/7** con la que responde por WhatsApp, sin importar la hora del día.

## 2. Verificación de identidad y datos previos al agendamiento

Antes de que el usuario apruebe una visita, el bot debe rectificar la identidad del contacto y recolectar todos los datos necesarios:

- Nombre completo
- Correo electrónico
- Número de teléfono
- Dirección — idealmente con link de Google Maps o coordenadas GPS

Solo con estos datos confirmados se procede a agendar.

## 3. Creación del evento en Google Calendar

- Las citas se agendan como evento de Google Calendar con **invitados**.
- Se invita usando el **correo del cliente** tal como éste lo indique (ver imagen de referencia del flujo de "Agregar personas").
- Se debe completar la **descripción** del evento con el detalle de la solicitud.
- Se deben **adjuntar todos los archivos** que el cliente haya enviado durante la conversación (fotos, documentos, etc.).

## 4. Caso: técnico acepta la visita en lugar del titular

Si el titular no está disponible y un técnico acepta la cita a través de WhatsApp:

- Se agrega al técnico como **invitado** del evento.
- El **color del evento** se cambia a **Grafito** (en vez del color predeterminado), para distinguir visualmente estas citas asumidas por un técnico.

## 5. Gestión de archivos por contacto

Si el cliente envía cualquier documento (foto, PDF, etc.), se debe **crear de inmediato una carpeta de archivos** para ese contacto, donde se almacenarán todos los adjuntos que otorgue durante la conversación.
