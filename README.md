# Sistema de Gestión de Puntos y Canjes

## Contexto
Proyecto académico desarrollado en la asignatura
**Taller de Ingeniería de Software**.

El sistema permite gestionar usuarios, acumulación de puntos y canje de productos mediante una aplicación web. Ademas de realizar un control de
acceso a los clientes que vayan al local mediante lectura de codigo QR y ofrecer una mejor experiencia al usuario mediante un sistema de recomendacion
basado en usuarios similares y en productos similares.

## Objetivo del proyecto
Diseñar e implementar un sistema completo aplicando las principales etapas de un proyecto de software
desde la planificacion hasta el despliegue y sin pasar por mantenimiento ya que al ser un proyecto academico
no sera puesto en produccion, usando una metodologia de desarrollo de proyectos definida, que en nuestro caso fue la metodologia iterativa con 4 iteraciones.
- Iteracion 1: Gestion de puntos de canjeo y gestion de usuarios.
- Iteracion 2: Gestion de accesos con QR.
- Iteracion 3: Sistema de recomendacion en base a productos similares con Algolia Recommend.
- Iteracion 4: Sistema de recomendacion en base a usuarios similares con libreria recommend via npm.

## Mi rol en el proyecto
- Apoyo en la etapa de planificacion del proyecto usando el estandar IEEE 1058.
- Levantamiento y redacción de documento de analisis de requisitos con estandar IEEE 830 para la iteracion 1, 3 y 4.
- Diseño de diagramas del sistema (Diagramas de secuencia, de clases y Modelo Entidad-Relacion).
- Implementación backend en Node.js.
- Documentación técnica del sistema.

> Proyecto desarrollado en equipo. Este repositorio corresponde
> a la versión final del proyecto y refleja mi aporte técnico.

## Arquitectura
- Arquitectura MVC
- Separación de capas (controladores, modelos, vistas, servicios y repositorios)
- Control de versiones con Git

## Tecnologías
- Node.js
- JavaScript
- HTML
- CSS
- PostgreSQL
- Git / GitHub

## Aprendizajes
- Importancia de la coherencia entre requisitos, diseño y código.
- Trabajo colaborativo con control de versiones.
- Aplicación de principios básicos de diseño de software, especificamente Alta Cohesion/Bajo Acoplamiento.
- Aplicacion de principios y programacion orientados a objetos.

## Ejecución del proyecto
```bash
npm install
npm run dev
