# userService()
**Responsable:** Anderson Bonilla
| Método | Regla |
| :--- | :--- |
| `createUser()` | |
| `searchUser()` | |
| `searchUsers()` | |
| `updateUser()` | |
| `deleteUser()` | |

# adopterService()
**Responsable:** Anderson Bonilla
| Método | Regla |
| :--- | :--- |
| `createAdopter()` | |
| `searchAdopter()` | |
| `searchAdopters()` | |
| `updateAdopter()` | |
| `deleteAdopter()` | |

# messageService()
**Responsable:** Anderson Bonilla
| Método | Regla |
| :--- | :--- |
| `createMessage()` | |
| `searchMessage()` | |
| `searchMessages()` | |
| `updateMessage()` | |
| `deleteMessage()` | |

# notificationService()
**Responsable:** Anderson Bonilla
| Método | Regla |
| :--- | :--- |
| `createNotification()` | |
| `searchNotification()` | |
| `searchNotifications()` | |
| `updateNotification()` | |
| `deleteNotification()` | |

# petService()
**Responsable:** Juan David Diaz
| Método | Regla |
| :--- | :--- |
| `createPet()` | |
| `searchPet()` | |
| `searchPets()` | |
| `updatePet()` | |
| `deletePet()` | |

# medicalHistoryService()
**Responsable:** Juan David Diaz
| Método | Regla |
| :--- | :--- |
| `createMedicalHistory()` | |
| `searchMedicalHistory()` | |
| `searchMedicalHistories()` | |
| `updateMedicalHistory()` | |
| `deleteMedicalHistory()` | |

# adoptionRequestService()
**Responsable:** Karen Cabezas
| Método | Regla |
| :--- | :--- |
| `createAdoptionRequest()` | |
| `searchAdoptionRequest()` | |
| `searchAdoptionRequests()` | |
| `updateAdoptionRequest()` | |
| `deleteAdoptionRequest()` | |

# adoptionService()
**Responsable:** Sofia Rivera
| Método | Regla |
| :--- | :--- |
| `createAdoption()` | |
| `searchAdoption()` | |
| `searchAdoptions()` | |
| `updateAdoption()` | |
| `deleteAdoption()` | |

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