# DESARROLLO DEL PROYECTO

## Diagrama UML
<img alt="DiagramPetProjectG2" src="https://github.com/user-attachments/assets/485bba43-abe7-4d27-acfd-8b9a06d1c33c" />

### Recursos y Documentación
* [Glosario de Términos (PDF)](https://github.com/user-attachments/files/25172240/Glorario.pdf)

---

## Definición de Alcance y Preguntas Clave

* **(Respecto de la plataforma):** ¿La aplicación será exclusivamente web o contará con una versión móvil nativa/híbrida?
* **(Respecto de los roles):** ¿Existen roles administrativos o de auditoría adicionales a los perfiles de Refugio, Adoptante y Veterinario?

* **(Respecto de las sedes):** ¿El sistema debe soportar múltiples sedes por refugio o la relación Mascota-Refugio es estricta de 1:1?
* **(Respecto de la documentación):** ¿Es necesario el almacenamiento de archivos binarios (PDF/Imágenes) para exámenes médicos y recetas?

* **(Respecto de los permisos):** ¿Quiénes están autorizados para crear eventos en la historia clínica? (¿Solo Veterinarios o también Adoptantes en casos específicos?)
* **(Respecto de la seguridad y privacidad):** ¿Qué niveles de acceso se definirán para la consulta de datos médicos sensibles?

* **(Respecto de las notificaciones):** ¿La arquitectura soportará integración con servicios externos de mensajería (SMTP/Email, SMS) o se limitará a notificaciones internas (Push/In-app)?
* **(Respecto de la persistencia de la App):** ¿Se requiere un historial de mensajería permanente o una purga periódica de datos?
* **(Respecto de los archivos):** ¿El sistema de chat debe permitir la transferencia de archivos adjuntos?

---

## Distribución de Responsabilidades por Entidad

### Responsable: Anderson Bonilla
| Entidad | Descripción |
| :--- | :--- |
| `UserEntity` | Gestión de cuentas de usuario y credenciales. |
| `AdopterEntity` | Datos demográficos y perfiles de adoptantes. |
| `MessageEntity` | Registro de intercambio de mensajes entre usuarios. |
| `NotificationEntity` | Gestión de alertas y logs de notificaciones. |

---

### Responsable: Sergio Moreno
| Entidad | Descripción |
| :--- | :--- |
| `ShelterEntity` | Datos administrativos y de localización de refugios. |
| `VeterinarianEntity` | Registro profesional y vinculación de veterinarios. |
| `VetSpecialityEntity` | Maestro de especialidades del sector veterinario. |
| `ShelterMedia` | Almacenamiento de recursos multimedia institucionales. |

---

### Responsable: Juan David Diaz
| Entidad | Descripción |
| :--- | :--- |
| `PetEntity` | Registro biográfico y estado de mascotas. |
| `PetMediaEntity` | Repositorio de imágenes y videos de mascotas. |
| `MedicalHistoryEntity` | Expediente clínico único por mascota. |
| `MedicalEventEntity` | Registro de consultas y procedimientos médicos. |
| `VaccineEntryEntity` | Seguimiento del protocolo de vacunación. |

---

### Responsable: Karen Cabezas
| Entidad | Descripción |
| :--- | :--- |
| `AdoptionRequestEntity` | Gestión de formularios y solicitudes de adopción. |
| `AdoptionProcessEntity` | Orquestación de estados del proceso de adopción. |
| `TrialCohabitationEntity` | Registro y seguimiento del periodo de convivencia temporal. |

---

### Responsable: Sofia Rivera
| Entidad | Descripción |
| :--- | :--- |
| `AdoptionEntity` | Registro formal de finalización de adopción. |
| `ReturnCaseEntity` | Documentación y motivos de devolución de mascotas. |
| `ReviewEntity` | Gestión de retroalimentación y calificaciones del servicio. |