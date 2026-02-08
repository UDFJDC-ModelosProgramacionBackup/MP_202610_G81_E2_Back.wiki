# DESARROLLO DEL PROYECTO

## Diagrama UML
### Glosario:
- **Shelter:** Representa al refugio como entidad administrativa. Almacena información básica del refugio y mantiene relaciones con mascotas, veterinarios, eventos y comunicaciones. No representa al sistema completo, solo al refugio como actor del dominio.
- **Pet:** Representa una mascota bajo cuidado del refugio. Centraliza información de estado, compatibilidad, historial médico, vacunación y reseñas. Participa en procesos de adopción, pero no los controla.
- **Veterinarian:** Representa al profesional veterinario asociado al refugio. Registra chequeos, administra disponibilidad y agrega entradas de vacunación para las mascotas.
- **VaccinationRecord:** Representa el historial de vacunación de una mascota. Agrupa múltiples entradas de vacunación y permite consultar próximas dosis pendientes.
- **VaccinationEntry:** Representa una aplicación específica de una vacuna. Registra tipo de vacuna, fecha aplicada y próxima fecha programada.
- **MedicalEvent:** Representa un evento médico no relacionado directamente con vacunación. Incluye consultas, tratamientos o procedimientos con descripción y severidad.
- **Review:** Representa una reseña escrita por un adoptante sobre una mascota. Permite modificar comentario y calificación.
- **Adopter:** Representa a la persona interesada en adoptar una mascota. Puede enviar solicitudes de adopción, actualizar su información y escribir reseñas.
- **AdoptionRequest:** Representa una solicitud inicial de adopción hecha por un adoptante. Puede ser aprobada, rechazada, cancelada o convertida en una adopción formal.
- **Adoption:** Representa el proceso formal de adopción de una mascota. Gestiona seguimiento, asignación de veterinario y cierre del proceso.
- **TrialCohabitation:** Representa el periodo de convivencia de prueba entre adoptante y mascota. Permite iniciar, extender y finalizar la evaluación.
- **ReturnCase:** Representa la devolución de una mascota luego de una adopción. Registra el motivo y permite procesar el retorno al refugio.
### Preguntas: 