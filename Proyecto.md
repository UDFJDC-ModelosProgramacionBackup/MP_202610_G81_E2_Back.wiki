# DESARROLLO DEL PROYECTO

## Diagrama UML

<img alt="DiagramPetProjectG2" src="https://github.com/user-attachments/assets/485bba43-abe7-4d27-acfd-8b9a06d1c33c" />


### Glosario:
[Glorario.pdf](https://github.com/user-attachments/files/25172240/Glorario.pdf)

### Preguntas:
**Alcance general del sistema**

¿La plataforma es solo web o tambien movil?

¿Habrá distintos roles además de refugio, adoptante y veterinario?

**Demas alcances**

¿Habrá mas sedes o una mascota esta asociada a varios refugios?

¿Quien puede crear eventos medicos, solo veterinarios o tambien adoptante?

¿Se requiere adjuntar documentos como exámenes o recetas?

¿Las notificaciones seran solo dentro de la app o tambien por correo o SMS?

¿El chat debe guardar historial permanentemente?

¿Se permite compartir archivos por el sistema de mensajería?

¿Que nivel de privacidad requieren los datos medicos?


## Distribución de Responsabilidades por Entidad

### **Responsable:** Anderson Bonilla
| **Entidad** | **Descripción** |
| :--- | :--- |
| `UserEntity` | Gestión de usuarios base del sistema. |
| `AdopterEntity` | Perfiles específicos para adoptantes. |
| `MessageEntity` | Sistema de mensajería interna. |
| `NotificationEntity` | Gestión de alertas y notificaciones. |

---

### **Responsable:** Sergio Moreno
| **Entidad** | **Descripción** |
| :--- | :--- |
| `ShelterEntity` | Gestión de refugios y fundaciones. |
| `VeterinarianEntity` | Perfiles de médicos veterinarios. |
| `VetSpecialityEntity` | Catálogo de especialidades médicas. |
| `ShelterMedia` | Galería y recursos multimedia del refugio. |

---

### **Responsable:** Juan David Diaz
| **Entidad** | **Descripción** |
| :--- | :--- |
| `PetEntity` | Registro principal de mascotas. |
| `PetMediaEntity` | Fotos y videos de las mascotas. |
| `MedicalHistoryEntity` | Historias clínicas centralizadas. |
| `MedicalEventEntity` | Eventos, citas y chequeos médicos. |
| `VaccineEntryEntity` | Registro de esquema de vacunación. |

---

### **Responsable:** Karen Cabezas
| **Entidad** | **Descripción** |
| :--- | :--- |
| `AdoptionRequestEntity` | Solicitudes iniciales de adopción. |
| `AdoptionProcessEntity` | Seguimiento de las etapas de adopción. |
| `TrialCohabitationEntity` | Gestión del periodo de prueba en hogares. |

---

### **Responsable:** Sofia Rivera
| **Entidad** | **Descripción** |
| :--- | :--- |
| `AdoptionEntity` | Registro final de adopciones exitosas. |
| `ReturnCaseEntity` | Gestión de casos de devolución de mascotas. |
| `ReviewEntity` | Sistema de calificaciones y reseñas. |
