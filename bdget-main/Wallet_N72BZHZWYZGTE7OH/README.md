# Evaluación Parcial 1:

**Asignatura:** DOY0101 Ingeniería DevOps
**Sección:** 
**Estudiante:** Benjamin Jaña

Este repositorio contiene la base de un microservicio Spring Boot (API REST para la gestión de entidad `Student`) estructurado para la implementación de un flujo de trabajo DevOps, incluyendo control de versiones y automatización CI/CD.

---

## 1.

Para este proyecto he implementado el modelo **GitFlow**. 

**Justificación técnica:** Aunque el proyecto se desarrolla de manera individual, elegí este modelo para simular un entorno colaborativo real y mantener las mejores prácticas de la industria. Permite mantener una rama `main` estrictamente reservada para código estable y listo para producción, mientras que la rama `develop` actúa como el entorno de integración. El uso de ramas satélite permite trabajar en distintas funcionalidades y correcciones de forma aislada sin romper el código base.

---

## 2.

### Naming de Ramas (Branch Naming)
* **main**: Contiene el código estable y funcional.
* **develop**: Rama principal de integración y pruebas.
* **feature/nombre-funcionalidad**: Para el desarrollo de nuevas características (ejemplo: `feature/agregar-tests-mockito`).
* **hotfix/nombre-correccion**: Para arreglos urgentes derivados directamente de producción (ejemplo: `hotfix/reparar-dependencia-maven`).

### Mensajes de Commit (Conventional Commits)
* **feat:** Agrega una nueva funcionalidad.
* **fix:** Corrige un error o bug en el código.
* **test:** Agrega o modifica pruebas unitarias.
* **docs:** Cambios exclusivos en la documentación.
* **chore:** Tareas de mantenimiento o configuración técnica.

### Flujo de Integración y Revisiones
1. Todo desarrollo se realiza en una rama `feature` derivada de `develop`.
2. Al finalizar, se abre un Pull Request (PR) hacia `develop` para dejar registro de la trazabilidad.
3. El PR debe superar exitosamente la validación del pipeline automatizado antes de realizar el *Merge*.

---

## 3.

Se ha configurado un pipeline básico de Integración Continua (CI) mediante GitHub Actions.

**Rol en el proceso CI/CD:**
El archivo de flujo de trabajo (`ci.yml`) está configurado para interceptar eventos críticos: cada `push` hacia la rama `develop` y cada Pull Request hacia `main`. Al dispararse, levanta un entorno cloud simulado basado en Ubuntu, configura la versión correspondiente de Java y ejecuta de forma automatizada la suite de pruebas unitarias mediante Maven (`mvn clean test`). Esto asegura la trazabilidad y garantiza que el código nuevo no rompa las funcionalidades existentes.

---

## 4.

Durante la construcción de este repositorio, ejecuté el siguiente flujo para evidenciar la trazabilidad mediante Pull Requests:
* **Feature 1 (`feature/configuracion-inicial-springboot`):** Creación de la estructura base del proyecto, controladores y repositorios. Integrado a `develop` vía PR.
* **Feature 2 (`feature/agregar-pruebas-unitarias`):** Implementación de los tests con JUnit y Mockito para asegurar la cobertura del microservicio. Integrado a `develop` vía PR.
* **Hotfix 1 (`hotfix/corregir-configuracion-cors`):** Solución rápida simulada sobre una configuración de red. Fusionado directamente a `main` y reflejado en `develop` vía PR.

---

## 5. Declaración de Uso de IA

**Herramienta utilizada:** Gemini 3.1 Pro.
**Uso aplicado:** Se utilizó la herramienta como asistente técnico para formatear este archivo README en sintaxis Markdown y generar la plantilla estructural del archivo YAML para GitHub Actions. Todas las estrategias de control de versiones y el código fuente del microservicio son de autoría y validación propia.

---

## 6. 

A través de este encargo logré comprender la importancia crítica de mantener un flujo de trabajo estandarizado, incluso cuando se trabaja de forma individual. Implementar GitFlow me demostró cómo una correcta separación de ramas protege la estabilidad del proyecto y facilita la trazabilidad del código. Además, configurar GitHub Actions para automatizar la ejecución de pruebas fue un paso fundamental; me hizo entender el verdadero valor de la Integración Continua al actuar como una barrera de seguridad indispensable que reduce errores humanos antes de llevar cualquier pieza de código a producción.