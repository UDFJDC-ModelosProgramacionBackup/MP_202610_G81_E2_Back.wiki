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


## Entidades
|**Entidad**            |**Responsable de implementación**|
|-----------------------|---------------------------------|
|UserEntity             |Anderson Bonilla                 |
|AdopterEntity          |Anderson Bonilla                 |
|MessageEntity          |Anderson Bonilla                 |
|NotificationEntity     |Anderson Bonilla                 |
|ShelterEntity          |Sergio Moreno                    |
|VeterinarianEntity     |Sergio Moreno                    |
|VetSpecialityEntity    |Sergio Moreno                    |
|ShelterEntity          |Sergio Moreno                    |
|ShelterMedia           |Sergio Moreno                    |
|PetEntity              |Juan David Diaz                  |
|PetMediaEntity         |Juan David Diaz                  |
|MedicalHistoryEntity   |Juan David Diaz                  |
|MedicalEnventEntity    |Juan David Diaz                  |
|VaccineEntryEntity     |Juan David Diaz                  |
|AdoptionProcessEntity  |Karen Cabezas                    |
|AdoptionRequestEntity  |Karen Cabezas                    |
|TrialCohabitationEntity|Karen Cabezas                    |
|AdoptionEntity         |Sofia Rivera                     |
|ReturnCaseEntity       |Sofia Rivera                     |
|ReviewEntity           |Sofia Rivera                     |

# Reglas de Negocio.

## **UserService**
|Metodo|Regla|
|-----|----|
|createUser()| |
|serchUser()| |
|serchUsers()| |
|updateUser()| |
|deleteUser()| |

## **AdopterService**
|Metodo|Regla|
|-----|----|
|createUser()| |
|serchUser()| |
|serchUsers()| |
|updateUser()| |
|deleteUser()| |
