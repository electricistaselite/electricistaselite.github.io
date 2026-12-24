# Reglas del bot de agendamiento de visitas

Este documento especifica el comportamiento esperado del bot de atención (Messenger/Instagram/WhatsApp) para la coordinación de visitas técnicas. Sirve como referencia para quien configure la automatización (Meta Business Suite, plataforma de chatbot, integración con Google Calendar/Drive), ya que ese flujo no vive en este repositorio.

## Condición previa para usar servicios externos

Antes de activar el flujo, el responsable debe documentar qué política de privacidad cubre al bot y qué proveedores, datos, ubicaciones de almacenamiento y destinatarios admite. La sección 3 de [la política de la aplicación](../privacidad.html) declara almacenamiento en servidores propios en Chile y limita la comunicación a terceros. Si esa política cubre al bot, el flujo debe respetar esas condiciones.

Mientras el alcance esté pendiente o el uso previsto sea incompatible, no enviar datos a Google Calendar, Drive ni a otros proveedores sin autorización documentada. Mantener la atención en los canales autorizados y derivar la coordinación al titular. Guardar archivos únicamente en almacenamiento autorizado. Si no existe, no solicitar ni copiar adjuntos y avisar al cliente de que no se han guardado. No confirmar una reserva automática pendiente.

## 1. Disponibilidad de respuesta

El bot debe responder en Messenger/Instagram de la **misma forma y con la misma disponibilidad 24/7** con la que responde por WhatsApp, sin importar la hora del día.

## 2. Verificación de identidad y datos previos al agendamiento

Antes de que el usuario apruebe una visita, el bot debe verificar la identidad del contacto y recolectar todos los datos necesarios:

- Nombre completo
- Correo electrónico
- Número de teléfono
- Dirección — idealmente con link de Google Maps o coordenadas GPS

Para comprobar que el cliente tiene acceso al correo, enviar a esa dirección un código de un solo uso, sin incluir datos de la visita. El cliente debe introducirlo en la conversación de origen. Vincular el código al contacto y a la dirección indicada. Invalidarlo al usarlo, al cambiar el correo o al emitir otro código. El código caduca a los **10 minutos** de su emisión o tras **3 intentos fallidos**, lo que ocurra primero.

Permitir un envío inicial y hasta **2 reenvíos por contacto en cualquier período de 30 minutos**. Cada reenvío genera un código nuevo. Cambiar de correo no reinicia el límite. Si se agotan los envíos y ya no hay un código válido, indicar cuándo se podrá solicitar otro y ofrecer atención del titular.

Solo se puede crear la cita cuando se hayan confirmado los datos, validado el código y obtenido la aprobación explícita del cliente. Si la verificación falla, permitir corregir el correo o derivar la atención al titular sin enviar invitaciones ni archivos.

## 3. Creación del evento en Google Calendar

- Las citas se agendan como evento de Google Calendar con **invitados**.
- Invitar al cliente solo mediante su correo verificado. Si cambia, repetir la verificación antes de enviar invitaciones o archivos a la nueva dirección. El único invitado adicional permitido es el técnico autorizado que haya quedado asignado a la visita según la sección 4.
- Se debe completar la **descripción** del evento con el detalle de la solicitud.
- Adjuntar todos los archivos de la visita que cada invitado esté autorizado a consultar. Si un archivo no puede compartirse con todos, mantenerlo fuera del evento y dar acceso individual solo a las personas autorizadas. No compartir la carpeta completa del contacto.

## 4. Caso: técnico acepta la visita en lugar del titular

Si el titular no está disponible, identificar la visita y comprobar que quien acepta por WhatsApp es un técnico autorizado para esa solicitud.

1. Registrar al técnico solo si la visita sigue pendiente y sin asignar. Comprobar el estado y guardar la asignación en una única operación indivisible. Si llegan dos aceptaciones simultáneas, gana la primera que se registra.
2. Informar a los demás técnicos de que la visita ya está asignada, sin añadirlos al evento. Si el mismo técnico repite la aceptación, conservar la asignación original.
3. Antes de añadir al técnico, revisar la descripción y los adjuntos según la sección 3. Agregar al técnico asignado como **invitado** al evento existente y cambiar el color a **Grafito**. Si falla la actualización, conservar la asignación y reintentar sobre el mismo evento sin duplicar invitados. Avisar al titular si el fallo persiste.

## 5. Gestión de archivos por contacto

Al recibir el primer archivo, buscar la carpeta por el identificador interno estable del contacto. Si existe, reutilizarla. Si no existe, crearla de inmediato en el almacenamiento autorizado y guardar su identificador. Procesar de uno en uno los archivos de un mismo contacto durante esta operación para que dos envíos simultáneos no creen dos carpetas. Si la creación queda sin confirmar, comprobar su resultado antes de repetirla.

Reutilizar la carpeta en conversaciones posteriores y distinguir los archivos de cada solicitud. Si se repite una entrega, reconocerla por el canal y los identificadores del mensaje y del adjunto para evitar copias. No unir contactos de distintos canales solo porque coincidan sus nombres. Verificar que se trata de la misma persona antes de vincularlos.
