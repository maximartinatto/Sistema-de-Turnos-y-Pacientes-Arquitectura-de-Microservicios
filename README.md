Sistema de Turnos y Pacientes — Arquitectura de Microservicios
Sistema backend para gestión de turnos médicos y pacientes, desarrollado con una arquitectura de microservicios. Cada servicio es independiente, tiene su propia base de datos y se comunica con los demás a través de REST.

Arquitectura
┌─────────────────────────┐          REST (RestTemplate)         ┌─────────────────────────┐
│   Microservicio Turnos  │ ────────────────────────────────────► │ Microservicio Pacientes  │
│     Puerto: 8081        │                                       │     Puerto: 8080         │
│     BD: turnos_db       │                                       │     BD: pacientes_db     │
└─────────────────────────┘                                       └─────────────────────────┘
Cuando se crea o consulta un turno, el microservicio de Turnos consume la API del microservicio de Pacientes para obtener los datos del paciente asociado.

Repositorios
ServicioRepositorioPuertoPacientesMicroserviciosPacientes8080TurnosMicroservicioTurnos8081

Tecnologías

Java — Spring Boot
Spring Data JPA + Hibernate — persistencia
MySQL — base de datos (una por microservicio)
RestTemplate — comunicación entre servicios
Maven — gestión de dependencias


Cómo levantar el proyecto localmente
Requisitos previos

Java 17+
MySQL corriendo localmente
Maven

1. Crear las bases de datos
sqlCREATE DATABASE pacientes_db;
CREATE DATABASE turnos_db;
2. Levantar Microservicio Pacientes (primero)
bashgit clone https://github.com/maximartinatto/MicroserviciosPacientes.git
cd MicroserviciosPacientes/pacientes
# Configurar application.properties con tus credenciales de MySQL
mvn spring-boot:run
El servicio queda disponible en http://localhost:8080
3. Levantar Microservicio Turnos
bashgit clone https://github.com/maximartinatto/MicroservicioTurnos.git
cd MicroservicioTurnos/turnos
# Configurar application.properties con tus credenciales de MySQL
mvn spring-boot:run
El servicio queda disponible en http://localhost:8081

⚠️ Es importante levantar Pacientes antes que Turnos, ya que Turnos consume su API.


Endpoints principales
Microservicio Pacientes — http://localhost:8080
MétodoEndpointDescripciónGET/pacientesListar todos los pacientesGET/pacientes/{id}Obtener paciente por IDPOST/pacientesCrear nuevo pacientePUT/pacientes/{id}Actualizar pacienteDELETE/pacientes/{id}Eliminar paciente
Ejemplo — Crear paciente:
jsonPOST /pacientes
{
  "nombre": "Juan",
  "apellido": "Pérez",
  "dni": "30123456"
}
Respuesta:
json{
  "id": 1,
  "nombre": "Juan",
  "apellido": "Pérez",
  "dni": "30123456"
}

Microservicio Turnos — http://localhost:8081
MétodoEndpointDescripciónGET/turnosListar todos los turnosGET/turnos/{id}Obtener turno por IDPOST/turnosCrear nuevo turnoPUT/turnos/{id}Actualizar turnoDELETE/turnos/{id}Eliminar turno
Ejemplo — Crear turno:
jsonPOST /turnos
{
  "fecha": "2025-06-15",
  "hora": "10:00",
  "pacienteId": 1
}
Respuesta (incluye datos del paciente obtenidos del otro microservicio):
json{
  "id": 1,
  "fecha": "2025-06-15",
  "hora": "10:00",
  "paciente": {
    "id": 1,
    "nombre": "Juan",
    "apellido": "Pérez",
    "dni": "30123456"
  }
}

Comunicación entre servicios
El microservicio de Turnos utiliza RestTemplate para consultar los datos del paciente al momento de crear o consultar un turno:
java// Ejemplo de consumo interno
Paciente paciente = restTemplate.getForObject(
    "http://localhost:8080/pacientes/" + pacienteId,
    Paciente.class
);
Esto demuestra un patrón fundamental en arquitecturas de microservicios: cada servicio es responsable de su propio dominio y los datos se obtienen mediante llamadas HTTP entre servicios.

Autor
Maximiliano Martinatto
LinkedIn · GitHub
