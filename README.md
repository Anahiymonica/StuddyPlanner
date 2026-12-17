# StudyPlanner

Aplicación desarrollada en Java mediante Apache NetBeans, diseñada para ayudar a los estudiantes a organizar sus tareas, actividades académicas y fechas de entrega.

## 1. Contexto del problema

Muchos estudiantes tienen dificultades para organizar sus actividades académicas, recordar las fechas de entrega y llevar un control de sus tareas pendientes.

Por esta razón, se propone desarrollar StudyPlanner, una aplicación que permita registrar, organizar y consultar las actividades escolares de manera sencilla.

## 2. Análisis de requerimientos

La aplicación contará con las siguientes funcionalidades:

- Registrar nuevas tareas.
- Ingresar el nombre y descripción de cada tarea.
- Establecer fechas de entrega.
- Visualizar las tareas pendientes.
- Marcar las tareas como completadas.
- Consultar las actividades registradas.

## 3. Diagrama de flujo de la aplicación

El siguiente diagrama representa el funcionamiento general de StudyPlanner.

```mermaid
flowchart TD
    A([Inicio]) --> B[Ingresar a StudyPlanner]
    B --> C[Mostrar menú principal]
    C --> D{Seleccionar opción}
    D -->|Registrar tarea| E[Ingresar datos de la tarea]
    E --> F[Guardar tarea]
    F --> C
    D -->|Consultar tareas| G[Mostrar tareas registradas]
    G --> C
    D -->|Completar tarea| H[Seleccionar tarea]
    H --> I[Marcar como completada]
    I --> C
    D -->|Salir| J([Fin])


