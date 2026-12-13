# Mapa de Procesos y Modelo de Ciclo de Vida

> Generado con el workflow de flujo único. La definición formal del
> modelo de ciclo de vida (justificación, orden, relación entre
> procesos) se documenta en la wiki, página `04c-Modelo-Ciclo-Vida`,
> no en este archivo.

## Proceso: Definición de necesidades y requisitos de los interesados

- **Entradas:** Enunciado, extensiones [EXT-A] y [EXT-B]
- **Actividades:** Identificar actores, relevar necesidades de negocio y de interesados, y definir interfaces
- **Salidas:** Páginas 02b a 02e, necesidades aprobadas
- **Recursos:** Wiki, docente como cliente hipotético

## Proceso: Análisis de requisitos del software

- **Entradas:** Necesidades de negocio y de interesados
- **Actividades:** Redactar RF y RNF, agruparlos por módulo y revisar su consistencia
- **Salidas:** Línea base de requisitos (issues y vista Registro de Requisitos)
- **Recursos:** Issues, Project, formularios de requisitos

## Proceso: Diseño de la arquitectura

- **Entradas:** Línea base de requisitos, RNF
- **Actividades:** Definir componentes, estrategia de datos geoespaciales, seguridad, capacidad y sincronización
- **Salidas:** Documento de arquitectura, decisiones de diseño
- **Recursos:** Herramienta de diagramación, equipo de desarrollo

## Proceso: Construcción del software

- **Entradas:** Arquitectura, requisitos del incremento
- **Actividades:** Implementar los módulos, revisar el código y hacer pruebas unitarias
- **Salidas:** Incremento de software
- **Recursos:** IDE, repositorio, integración continua

## Proceso: Integración del software

- **Entradas:** Incrementos construidos, interfaces definidas en 02e-Requisitos-Interfaz
- **Actividades:** Integrar módulos y conectar con sistemas externos
- **Salidas:** Sistema integrado
- **Recursos:** Entorno de integración, simuladores de sistemas externos

## Proceso: Pruebas de calificación del software

- **Entradas:** Sistema integrado, RNF con umbrales
- **Actividades:** Probar funciones, carga, seguridad, usabilidad (SUS) y sincronización sin conexión
- **Salidas:** Informe de pruebas, defectos
- **Recursos:** Entorno de pruebas, herramientas de pruebas de carga

## Proceso: Transición

- **Entradas:** Sistema calificado
- **Actividades:** Desplegar, capacitar a operadores, administradores y auditores, y entregar la documentación
- **Salidas:** Sistema en operación, manuales
- **Recursos:** Entorno de producción, material de capacitación

