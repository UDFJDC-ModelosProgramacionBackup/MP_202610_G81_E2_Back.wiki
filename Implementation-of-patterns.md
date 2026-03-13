# Implementación de Patrones de Diseño
## Sistema de Adopción de Mascotas

Este documento describe la aplicación conceptual de varios patrones de diseño dentro del sistema de adopción de mascotas: **Chain of Responsibility**, **Strategy**, **Observer**, **Builder** y **Singleton**.

El objetivo de estos patrones es mejorar la arquitectura del sistema, facilitar el mantenimiento del código y permitir que el proyecto pueda extenderse con nuevas funcionalidades sin modificar componentes existentes.

---

# Chain of Responsibility

## Problema identificado

En varios servicios del sistema existen procesos de validación que se ejecutan antes de crear o modificar una entidad. Por ejemplo, al registrar un refugio se deben validar múltiples datos como el NIT, el nombre del refugio, el número de contacto o la dirección.

Cuando estas validaciones se implementan directamente dentro del servicio mediante múltiples estructuras condicionales, el método tiende a crecer demasiado. Esto genera código difícil de mantener y complica la incorporación de nuevas reglas de validación en el futuro.

## Aplicación del patrón

El patrón **Chain of Responsibility** permite dividir cada validación en un componente independiente que forma parte de una cadena. Cada componente valida una condición específica y luego delega el proceso al siguiente elemento de la cadena.

De esta manera, el servicio principal no contiene todas las reglas de validación. En cambio, inicia la cadena de validación y cada componente se encarga de verificar una regla concreta.

## Objetivo de implementación

Aplicar este patrón permite:

- Reducir la complejidad de los servicios.
- Separar cada regla de validación en componentes independientes.
- Facilitar la reutilización de validaciones.
- Permitir la adición de nuevas reglas sin modificar el código existente.

Esto mejora la organización del código y promueve el principio de **responsabilidad única**.

---

# Strategy

## Problema identificado

El proceso de adopción de una mascota puede encontrarse en diferentes estados, como solicitud pendiente, solicitud aprobada o solicitud rechazada. Cada estado del proceso implica reglas de negocio diferentes.

Cuando esta lógica se implementa mediante múltiples estructuras condicionales que dependen del estado del proceso, el código se vuelve difícil de mantener y extender.

A medida que el sistema crece, es común que aparezcan nuevos estados o nuevas reglas asociadas a cada estado, lo que provoca que los métodos aumenten en complejidad.

## Aplicación del patrón

El patrón **Strategy** permite encapsular cada comportamiento asociado a un estado dentro de una estrategia independiente.

En lugar de tener un único servicio que contiene toda la lógica condicional, cada estado tiene su propia estrategia que define cómo debe validarse o procesarse el proceso de adopción.

El sistema selecciona la estrategia adecuada dependiendo del estado actual del proceso.

## Objetivo de implementación

La implementación de este patrón busca:

- Reducir el uso de estructuras condicionales complejas.
- Encapsular la lógica específica de cada estado.
- Facilitar la extensión del sistema cuando se agregan nuevos estados.
- Mejorar la claridad y organización del código.

Esto permite que la lógica del proceso de adopción sea más modular y fácil de mantener.

---

# Observer

## Problema identificado

El sistema incluye una entidad de notificaciones asociada a los usuarios. Sin embargo, diversas acciones importantes dentro del sistema deberían generar notificaciones automáticamente.

Por ejemplo:

- Cuando una solicitud de adopción es aprobada.
- Cuando una solicitud de adopción es rechazada.
- Cuando se crea una reseña sobre un refugio.
- Cuando se reporta un retorno de mascota.

Si los servicios responsables de estas operaciones crean directamente las notificaciones, se genera un alto acoplamiento entre la lógica principal del sistema y la gestión de notificaciones.

## Aplicación del patrón

El patrón **Observer** permite que distintos componentes del sistema reaccionen a eventos sin que el componente que genera el evento tenga conocimiento de ellos.

Cuando ocurre una acción importante en el sistema, se genera un evento. Los observadores registrados escuchan este evento y ejecutan acciones específicas, como generar notificaciones o registrar información adicional.

Esto permite que múltiples componentes reaccionen al mismo evento sin modificar el servicio que lo produce.

## Objetivo de implementación

La implementación de este patrón tiene como objetivo:

- Desacoplar la lógica principal del sistema de las notificaciones.
- Permitir que múltiples componentes reaccionen a un mismo evento.
- Facilitar la incorporación de nuevas funcionalidades sin modificar los servicios existentes.
- Mejorar la escalabilidad del sistema.

---

# Builder

## Problema identificado

Algunas entidades del sistema contienen una gran cantidad de atributos opcionales. Un ejemplo claro es la entidad de mascotas, que puede incluir información como nombre, especie, raza, edad, tamaño, temperamento, necesidades especiales, estado de rescate y refugio asociado.

Cuando una clase tiene muchos atributos, crear objetos mediante constructores tradicionales puede resultar confuso y difícil de leer, especialmente cuando algunos parámetros son opcionales.

Además, el uso de constructores con muchos parámetros aumenta el riesgo de errores al instanciar objetos, ya que el orden de los parámetros puede provocar inconsistencias.

## Aplicación del patrón

El patrón **Builder** permite construir objetos complejos paso a paso mediante un proceso controlado. En lugar de utilizar un único constructor con numerosos parámetros, el objeto se construye gradualmente especificando solo los atributos necesarios.

Este enfoque mejora la legibilidad del código y facilita la creación de objetos que contienen muchos atributos opcionales.

## Objetivo de implementación

La implementación de este patrón busca:

- Simplificar la creación de objetos complejos.
- Mejorar la claridad del código al instanciar entidades.
- Reducir errores asociados al uso de constructores con muchos parámetros.
- Permitir la construcción flexible de entidades con múltiples atributos opcionales.

Esto resulta especialmente útil en entidades que contienen numerosos campos y configuraciones posibles.

---

# Singleton

## Problema identificado

En algunos casos del sistema es necesario centralizar información o configuraciones que deben ser únicas durante la ejecución de la aplicación. Un ejemplo de esto es la gestión de las transiciones válidas entre estados dentro del proceso de adopción o el estado de una mascota.

Si estas reglas se distribuyen entre múltiples servicios, se corre el riesgo de generar inconsistencias en la lógica del sistema.

## Aplicación del patrón

El patrón **Singleton** garantiza que una clase tenga una única instancia en toda la aplicación y proporciona un punto de acceso global a dicha instancia.

En el contexto del sistema de adopción, este patrón puede utilizarse para centralizar información compartida como reglas de transición entre estados o configuraciones globales del sistema.

De esta forma, todos los componentes que necesiten acceder a esta información lo hacen a través de una única instancia controlada.

## Objetivo de implementación

La implementación de este patrón busca:

- Centralizar reglas o configuraciones globales del sistema.
- Evitar la creación de múltiples instancias innecesarias.
- Garantizar consistencia en el acceso a información compartida.
- Proporcionar un punto de acceso único para componentes que dependen de estos datos.

En aplicaciones desarrolladas con frameworks como Spring, muchos servicios ya funcionan bajo un modelo similar al Singleton, lo que facilita la aplicación de este patrón.

---

# Conclusión

La aplicación de los patrones **Chain of Responsibility**, **Strategy**, **Observer**, **Builder** y **Singleton** responde a necesidades reales dentro del sistema de adopción de mascotas.

Cada patrón permite abordar diferentes aspectos del diseño del sistema:

- **Chain of Responsibility** mejora la organización de las validaciones.
- **Strategy** permite gestionar comportamientos que dependen del estado de un proceso.
- **Observer** facilita la reacción automática a eventos importantes dentro del sistema.
- **Builder** simplifica la creación de objetos complejos con múltiples atributos.
- **Singleton** centraliza configuraciones o reglas globales del sistema.

En conjunto, estos patrones contribuyen a una arquitectura más modular, extensible y fácil de mantener, reduciendo el acoplamiento entre componentes y promoviendo una mejor separación de responsabilidades dentro del proyecto.