# Arquitectura del sistema

El sistema utiliza una arquitectura cliente-servidor, separando la interfaz de usuario, la lógica del sistema y el almacenamiento de datos.

## Componentes principales

### Frontend

Corresponde a la interfaz web con la que interactúa el usuario. En esta capa se encuentran las pantallas de inicio de sesión, página principal y agendamiento de citas.

### Backend

Representa la lógica de negocio del sistema. En una versión completa, esta capa se encarga de procesar solicitudes, validar datos, gestionar usuarios y administrar las citas médicas.

### Base de datos

Permite almacenar información relacionada con usuarios, médicos, citas, especialidades y disponibilidad.

## Beneficios de la arquitectura

- Separación de responsabilidades.
- Mayor facilidad de mantenimiento.
- Posibilidad de escalar el sistema.
- Mejor organización del código.