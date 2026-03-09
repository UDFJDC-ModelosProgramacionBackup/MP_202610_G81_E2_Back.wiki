# userService()
**Responsable:** Anderson Bonilla
| Método | Regla |
| :---  | :--- |
| `createUser()`   | |
| `searchUser()`   | |
| `searchUsers()`  | |
| `updateUser()`   | |
| `deleteUser()`   | |

# adopterService()
**Responsable:** Anderson Bonilla
| Método | Regla |
| :--- | :--- |
| `createAdopter()`  | |
| `searchAdopter()`  | |
| `searchAdopters()` | |
| `updateAdopter()`  | |
| `deleteAdopter()`  | |

# shelterService()
**Responsable:** Sergio Moreno

| Método | Regla |
| :--- | :--- |
| `createShelter()` | El NIT/Identificación y el nombre del refugio deben ser únicos. El teléfono y la dirección son obligatorios (no nulos ni vacíos). |
| `searchShelter()` | Se debe verificar la existencia por ID. En búsquedas por nombre, si no hay coincidencias, retornar una lista vacía en lugar de un valor nulo. |
| `updateShelter()` | No se permite la modificación del NIT una vez creado. El refugio debe estar en estado "Activo" para recibir actualizaciones. |
| `deleteShelter()` | Restricción: No se puede eliminar un refugio que tenga mascotas (`PetEntity`) registradas o procesos de adopción activos. |

# veterinarianService()
**Responsable:** Sergio Moreno

| Método | Regla |
| :--- | :--- |
| `createVeterinarian()` | Es obligatorio contar con un número de matrícula profesional válido. Debe estar vinculado a un `UserEntity` ya existente en el sistema. |
| `searchVeterinarian()` | Permitir filtros por especialidad. Si se busca por ID y no existe, lanzar una excepción controlada. |
| `updateVeterinarian()` | Se puede actualizar la información de contacto y especialidades, pero no se puede desvincular del `UserEntity` original. |
| `deleteVeterinarian()` | Restricción: No se puede eliminar si es el médico responsable de una historia clínica (`MedicalHistoryEntity`) o tiene eventos médicos pendientes. |

# specialityService()
**Responsable:** Sergio Moreno

| Método | Regla |
| :--- | :--- |
| `createSpeciality()` | El nombre de la especialidad no debe estar duplicado (no pueden existir dos "Cardiología"). |
| `searchSpeciality()` | Búsqueda por nombre o ID. Debe ser eficiente para cargar listas desplegables en el registro de veterinarios. |
| `updateSpeciality()` | La actualización del nombre no debe afectar la integridad de los veterinarios que ya poseen dicha especialidad. |
| `deleteSpeciality()` | Restricción: No se puede eliminar una especialidad si hay veterinarios vinculados a ella actualmente. |

# shelterMediaService()
**Responsable:** Sergio Moreno

| Método | Regla |
| :--- | :--- |
| `uploadMedia()` | Validar que el archivo sea una imagen o video (formatos permitidos: jpg, png, mp4). El tamaño no debe exceder el límite definido (5MB). |
| `searchMedia()` | Recuperar únicamente los archivos asociados al ID del refugio especificado. |
| `updateMedia()` | Permitir el cambio de descripción o etiquetas del recurso multimedia. |
| `deleteMedia()` | Si el recurso está marcado como "Foto de Perfil" del refugio, debe existir una imagen de respaldo antes de permitir la eliminación. |
