# Actividad Bono – Implementación de Notificaciones con Patrón Observer

En esta actividad se extendió en la rama `Actividad4/strategy-factory-desde-nico` del proyecto **PREVENTIX** con una nueva funcionalidad:  
**envío automático de notificaciones por correo electrónico** para recordar a los usuarios sobre sus citas médicas.

---

## Descripción de la funcionalidad
La aplicación ahora permite enviar un **recordatorio por email** cuando una cita médica está próxima a realizarse.  

- El sistema identifica citas que ocurrirán en la siguiente hora.  
- Se genera un evento de tipo `appointment.reminder_due`.  
- Los observadores registrados (en este caso, el módulo de email) reciben el evento y envían el recordatorio al usuario.

---

## Uso
Para ejecutar manualmente el envío de recordatorios, se agregó un **management command**:

```bash
py manage.py send_due_reminders
