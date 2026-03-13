# userService()
**Responsable:** Anderson Bonilla

| Método | Regla |
| :--- | :--- |
| `createUser()` | 1. No se puede crear un usuario sin nombre.<br>2. No se puede crear un usuario sin correo.<br>3. El correo debe ser único en el sistema.<br>4. No se puede crear un usuario sin contraseña. |
| `searchUser()` | 1. Solo se busca por el id del usuario.<br>2. El usuario debe existir. |
| `searchUsers()` | 1. Se listan todos los usuarios registrados.<br>2. Se puede filtrar por nombre.<br>3. Se puede filtrar por correo. |
| `updateUser()` | 1. Solo se puede actualizar un usuario si existe.<br>2. No se puede actualizar con un correo repetido.<br>3. Solo se actualizan datos válidos y no vacíos. |
| `deleteUser()` | 1. Solo se puede eliminar un usuario si existe.<br>2. No se puede eliminar si tiene asociaciones activas que afecten la integridad del sistema. |

# adopterService()
**Responsable:** Anderson Bonilla

| Método | Regla |
| :--- | :--- |
| `createAdopter()` | 1. No se puede crear un adoptante sin los datos básicos del usuario.<br>2. El correo del adoptante debe ser único en el sistema.<br>3. El adoptante debe tener información de contacto válida. |
| `searchAdopter()` | 1. Solo se busca por el id del adoptante.<br>2. El adoptante debe existir. |
| `searchAdopters()` | 1. Se listan todos los adoptantes registrados.<br>2. Se puede filtrar por nombre.<br>3. Se puede filtrar por correo.<br>4. Se puede filtrar por estado. |
| `updateAdopter()` | 1. Solo se puede actualizar un adoptante si existe.<br>2. No se puede actualizar con un correo repetido.<br>3. Solo se actualizan datos válidos y no vacíos. |
| `deleteAdopter()` | 1. Solo se puede eliminar un adoptante si existe.<br>2. No se puede eliminar si tiene solicitudes o procesos de adopción activos. |

# messageService()
**Responsable:** Anderson Bonilla

| Método | Regla |
| :--- | :--- |
| `createMessage()` | 1. No se puede crear un mensaje sin contenido.<br>2. Todo mensaje debe tener remitente y destinatario.<br>3. El remitente y el destinatario deben existir. |
| `searchMessage()` | 1. Solo se busca por el id del mensaje.<br>2. El mensaje debe existir. |
| `searchMessages()` | 1. Se listan todos los mensajes registrados.<br>2. Se puede filtrar por remitente.<br>3. Se puede filtrar por destinatario.<br>4. Se puede filtrar por fecha. |
| `updateMessage()` | 1. Solo se puede actualizar un mensaje si existe.<br>2. No se puede actualizar con contenido vacío.<br>3. Solo se actualizan campos permitidos, como el estado de lectura. |
| `deleteMessage()` | 1. Solo se puede eliminar un mensaje si existe.<br>2. Solo se elimina si no afecta la trazabilidad o las reglas de conservación del historial. |

# notificationService()
**Responsable:** Anderson Bonilla

| Método | Regla |
| :--- | :--- |
| `createNotification()` | 1. No se puede crear una notificación sin contenido.<br>2. Toda notificación debe estar asociada a un usuario.<br>3. El usuario destinatario debe existir. |
| `searchNotification()` | 1. Solo se busca por el id de la notificación.<br>2. La notificación debe existir. |
| `searchNotifications()` | 1. Se listan todas las notificaciones registradas.<br>2. Se puede filtrar por usuario.<br>3. Se puede filtrar por estado de lectura.<br>4. Se puede filtrar por fecha. |
| `updateNotification()` | 1. Solo se puede actualizar una notificación si existe.<br>2. No se puede actualizar con contenido vacío.<br>3. Solo se actualizan campos permitidos, como el estado de lectura. |
| `deleteNotification()` | 1. Solo se puede eliminar una notificación si existe.<br>2. Solo se elimina si no afecta la trazabilidad del sistema. |

# petService()
**Responsable:** Juan David Diaz
| Método | Regla |
| :--- | :--- |
| `createPet()` |1. Se crea cuando llega a un shelter.<br>2. No se puede crear una mascota dos veces.|
| `searchPet()` |Se busca solo por id.|
| `searchPets()` |1. Se puede buscar por id.<br>2. Se puede buscar por las caracteristicas de la mascota (raza, edad, fecha de ingreso, duracion en el refugio, etc.).|
| `updatePet()` |Solo se puede actualizar en caso de error al ingresar datos.|
| `deletePet()` |Solo se elimina cuando muere la mascota o es adoptada.|

# medicalHistoryService()
**Responsable:** Juan David Diaz
| Método | Regla |
| :--- | :--- |
| `createMedicalHistory()` | 1. Solo puede ser creado por un veterinario.<br>2. Se necesita una mascota y un evento medico para que se cree.|
| `searchMedicalHistory()` | Solo se busca por el Id de la mascota.|
| `searchMedicalHistories()` | 1. Solo pueden aparecen las mascotas sin adopcion.<br>2. Se puede buscar por fecha.<br>3. Se puede buscar por raza.<br>4. Se puede buscar por eded.|
| `updateMedicalHistory()` | 1. Solo lo puede actualizar un veterinario.<br>2. Solo se actualiza cuando hay eventos medicos|
| `deleteMedicalHistory()` | 1. Solo se puede borrar la historia medica cuando se adopta a la mascota<br>2. Antes de borrar, se envia una copia al adoptante.|


# PetMediaService()
**Responsable:** Juan David Diaz
| Método | Regla |
| :--- | :--- |
| `createPetMedia()` | 1. Cuando se crea una mascota se crea un petMedia.<br>2. El campo de imagenes es not null.<br>3. Maximo 5 imagene de 30kb.|
| `searchPetMedia()` |Se busca estos campos cuando se busca esta mascota en especifico. |
| `updatePetMedia()` |Cada cierta cantidad de tiempo se actualiza la media.|
| `deletePetMedia()` |Cuando se va una mascota, tambien se elimina la media.|


# MedicalEventService()
**Responsable:** Juan David Diaz
| Método | Regla |
| :--- | :--- |
| `createMedicalEvent()` | 1. Cada vez que tenga problemas medicos se crea.<br>2. Cada mascota que vaya a ser adoptada genera un medicalEvent.<br>3. Necesita un acudiente. |
| `searchMedicalEvent()` | 1. Se busca con el id de la mascota.<br>2. Se buscan por fecha.|
| `searchMedicalEvents()` |Se busca por intervalos de fechas |
| `updateMedicalEvent()` | Se actualiza en caso de cambios en las fechas. |
| `deleteMedicalEvent()` | Se elimina se cancela definitivamente.|


# VaccineEntryService()
**Responsable:** Juan David Diaz
| Método | Regla |
| :--- | :--- |
| `createVaccineEntry()` | Se crea cuando se vacuna a una mascota.|
| `searchVaccineEntry()` | Se busca por el id de la mascota.|
| `searchVaccineEntries()` |Se busca a las mascotas que les faltan las vacunas. |

# adoptionRequestService()
**Responsable:** Karen Cabezas
| Método | Regla |
| :--- | :--- |
| `createAdoptionRequest()` | Crea una nueva solicitud de adopción para una mascota específica. La solicitud se registra con la fecha actual y con el estado inicial PENDING. Solo puede crearse si la mascota está disponible para adopción. |
| `searchAdoptionRequest()` | Busca una solicitud de adopción utilizando su identificador (id) y retorna la información de la solicitud si existe.|
| `searchAdoptionRequests()` |Obtiene todas las solicitudes de adopción registradas en el sistema. También pueden filtrarse por adoptante o por mascota.|
| `updateAdoptionRequest()` | Permite actualizar la informacion de una solicitud de adopción, como el estado(APROVED Ó REJECTED) o datos relacionados con la solicitud.|
| `deleteAdoptionRequest()` | Elimina una solicitud de adopcion del sistema unicamnete si aun no ha sido aprovada ni asociada a un proceso de adopción.|

# adoptionProcess()
**Responsable:** Karen Cabezas
| Método | Regla |
| :--- | :--- | 
| `createAdoptionProcess()` | Crea un proceso de adopción cuando una solicitud de adopción es aprobada. Se registra la fecha de creación y el estado inicial del proceso.|
| `searchAdoptionProcess()` | Busca un proceso de adopción utilizando su identificador y retorna su información.|
| `searchAdoptionProcess()`| Obtiene todos los procesos de adopción registrados en el sistema.|
| `updateAdoptionProcess()` | Permita actualizar el estado del proceso de adopción,por ejemplo IN_TRIAL, COMPLETED o CANCELLED.|
| `deleteAdoptionProcess()` | Elimina el proceso de adopción so0lo si el periodo de prueba no ha iniciado o si la adopción no ha sido finalizada.|

# TrialCohabitation()
**Responsable:** Karen Cabezas
| Metodo | Regla |
| :--- | :--- |
| `createTrialCohabitation()` | Crea un nuevo periodo de convivencia de prueba entre el adoptante y la mascota. Se registra la fecha de inicio del periodo de prueba.|
| `searchTrialCohabitation()` | Busca un periodo de convivencia utilizando su identificador (ID) y retorna su información si existe.|
| `searchTrialCohabitation()`| Obtiene todos los periodos de convivencia registrados en el sistema.|
| `updateTrialCohabitation()` | Permite actualizar información del periodo de prueba, como notas.  periódicas o el estado del periodo mientras este activo. |
| `deleteTrialCohabitation()` | Elimina un periodo de convivencia del sistema solo si el proceso de adopción asociado no ha sido finalizado. |



# adoptionService()
**Responsable:** Sofia Rivera
| Método | Regla |
| :--- | :--- |
| `createAdoption()` |1. La adopción no puede ser `null`.<br>2. La solicitud de adopción debe existir.<br>3. La mascota asociada debe existir.<br>4.El adoptante debe existir.<br>5. La adopcion se guarda en el sistema.|
| `searchAdoption()` |1. El id no puede ser `null`.<br>2. La adopción con ese id debe de existir.<br>3. Si no existe, lanza excepción. |
| `searchAdoptions()` |1. Retorna la lista de adopciones registradas.<br>2. Si no hay adopciones, retorna una lista vacía. |
| `updateAdoption()` |1. El id no puede ser `null`.<br>2. La adopción debe exisitir antes de actualizar.<br>3. Los datos nuevos no pueden ser `null`<br>4. Se actualiza la información de adopción. |
| `deleteAdoption()` |1. El id no puede ser `null`<br>2. La adopción debe existir para poder eliminarla.<br>3. Si existe, se elimina del sistema. |

# ReturnCaseService()
**Responsable:** Sofia Rivera
| Método | Regla |
| :----  | :---- |
| createReturnCase()| 1. El objeto no puede ser ˋnullˋ<br>2. Debe existir un AdoptionProcess asociado.<br>3.La fecha de retorno no puede ser ˋnullˋ.<br>4. Se guarda el caso de retorno en la base de datos.|
|searchReturnCase()|1. El ID no puede ser ˋnullˋ<br>2. Debe existir un ReturnCase con ese id.<br>3. Si no existe se lanza una excepción.|
|searchReturnCases()|1. Se obtienen todos los registros de ReturnCase.<br>2. Si no existen registros se retorna una lista vacia.|
|updateReturnCase()|1. El id no puede ser ˋnullˋ.<br>2. Debe existir un ReturnCase con ese id.<br>3. El bjeto ReturnCase recibido no puede ser null.<br>4. Solo se actualizan los atributos propios de retorno como fecha, razón o detalles.<br>5. Se guarda la actualización en la base de datos.|
|deleteReturnCase()|1.El id no puede ser ˋnullˋ<br>2. Debe existir un ReturnCase con ese id<br>3. Si el ReturnCase tiene relaciones dependientes no se puede eliminar.<br>4. Si no tiene dependencias se elimina el registro de la base de datos.|

# ReviewService()
**Responsable:** Sofia Rivera.
| Método | Regla |
| :----- | :---- |
| createReview() | 1. El objeto Review no puede ser ˋnullˋ.<br>2. Debe existir un AdoptionProcess asociado a la Review. <br>3. La calificación o evaluación debe tener un valor válido.<br>4. Se guarda la review en la base de datos. |
|searchReviews()|1. Se obtiene todas las reviews almacenadas.<br>2. Si no existen se retorna una lista vacía.|
|searchReview()|1. El ID no puede ser ˋnullˋ.<br>2. Debe existir una Review con ese id.<br>3. Si no existe se lanza una excepción.|
|updateReview()|1. El ID no puede ser ˋnullˋ.<br>2. Debe existir una Review con ese id.<br>3. El objeto Review recibido no puede ser ˋnullˋ.<br>4. Solo se actualizan los atributos propios de la Review como comentario o calificación.<br>5. Se guarda la actualización en la base de datos.|
|deleteReview()|1. El ID no puede ser ˋnullˋ.<br>2. Debe existir una Review con ese id.<br>3. El objeto Review recibido no puede ser ˋnullˋ.<br>4. Solo se actualizan los atributos propios de la Review como comentario o calificación.<br>Se guarda la actualización en la base de datos.|

# shelterService()
**Responsable:** Sergio Moreno
| Método | Regla |
| :--- | :--- |
| `createShelter()` | El NIT/Identificación y el nombre del refugio deben ser únicos. El teléfono y la dirección son obligatorios (no nulos ni vacíos). |
| `searchShelter()` | Se debe verificar la existencia por ID. En búsquedas por nombre, si no hay coincidencias, retornar una lista vacía en lugar de un valor nulo. |
| `searchShelters()` | Retornar todos los refugios registrados. |
| `updateShelter()` | No se permite la modificación del NIT una vez creado. El refugio debe estar en estado "Activo" para recibir actualizaciones. |
| `deleteShelter()` | Restricción: No se puede eliminar un refugio que tenga mascotas (`PetEntity`) registradas o procesos de adopción activos. |

# veterinarianService()
**Responsable:** Sergio Moreno
| Método | Regla |
| :--- | :--- |
| `createVeterinarian()` | Es obligatorio contar con un número de matrícula profesional válido. Debe estar vinculado a un `UserEntity` ya existente en el sistema. |
| `searchVeterinarian()` | Si se busca por ID y no existe, lanzar una excepción controlada. |
| `searchVeterinarians()` | Permitir filtros por especialidad o refugio asociado. |
| `updateVeterinarian()` | Se puede actualizar la información de contacto y especialidades, pero no se puede desvincular del `UserEntity` original. |
| `deleteVeterinarian()` | Restricción: No se puede eliminar si es el médico responsable de una historia clínica (`MedicalHistoryEntity`) o tiene eventos médicos pendientes. |

# specialityService()
**Responsable:** Sergio Moreno
| Método | Regla |
| :--- | :--- |
| `createSpeciality()` | El nombre de la especialidad no debe estar duplicado (no pueden existir dos "Cardiología"). |
| `searchSpeciality()` | Búsqueda por ID. |
| `searchSpecialities()` | Búsqueda por nombre o listado total. Debe ser eficiente para cargar listas desplegables. |
| `updateSpeciality()` | La actualización del nombre no debe afectar la integridad de los veterinarios que ya poseen dicha especialidad. |
| `deleteSpeciality()` | Restricción: No se puede eliminar una especialidad si hay veterinarios vinculados a ella actualmente. |

# shelterMediaService()
**Responsable:** Sergio Moreno
| Método | Regla |
| :--- | :--- |
| `createShelterMedia()` | Validar que el archivo sea una imagen o video (formatos permitidos: jpg, png, mp4). El tamaño no debe exceder los 5MB. |
| `searchShelterMedia()` | Recuperar un recurso específico por ID. |
| `searchShelterMedias()` | Recuperar únicamente los archivos asociados al ID de un refugio especificado. |
| `updateShelterMedia()` | Permitir el cambio de descripción o etiquetas del recurso multimedia. |
| `deleteShelterMedia()` | Si el recurso está marcado como "Foto de Perfil", debe existir una imagen de respaldo antes de permitir la eliminación. |