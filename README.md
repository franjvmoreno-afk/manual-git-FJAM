## Manual de Comandos Esenciales de Git: Una Guía Práctica y Detallada

**Autor:** Francisco Javier Arroyo Moreno

---

### El Flujo Básico de Git

Git organiza el trabajo en tres estados principales: el Directorio de Trabajo (donde modificas los archivos), el Área de Preparación (*Staging Area*) y el Repositorio Local (donde se guardan los commits). Los siguientes comandos te permiten gestionar y sincronizar el código a través de estos estados.

---

### Comandos Fundamentales de Git

#### 1. git init

* **Propósito:** **Inicializar Repositorio**.
* **Función y Explicación:** Crea un nuevo repositorio de Git en el directorio actual. Este proceso añade la carpeta oculta .git/, esencial para que Git pueda rastrear el historial de cambios del proyecto. Es el punto de partida de cualquier proyecto que desee usar control de versiones localmente.
* **Ejemplo de Uso:** git init

#### 2. git clone

* **Propósito:** **Clonar Repositorio Remoto**.
* **Función y Explicación:** Descarga una copia completa del repositorio (incluyendo todas las ramas y el historial de *commits*) desde una fuente remota (como GitHub) a una carpeta local en tu máquina. Es la forma estándar de empezar a trabajar en un proyecto colaborativo ya existente.
* **Ejemplo de Uso:** git clone https://aws.amazon.com/es/what-is/repo/

#### 3. git add

* **Propósito:** **Añadir al Área de Preparación (Staging)**.
* **Función y Explicación:** Mueve los archivos modificados o nuevos desde el Directorio de Trabajo al **Área de Preparación** (*Staging Area*). Este paso es crucial para seleccionar *exactamente* qué cambios formarán parte del próximo commit, permitiendo agrupar cambios lógicos.
* **Ejemplo de Uso:** git add index.html (archivo específico) o git add . (todos los cambios)

#### 4. git commit

* **Propósito:** **Guardar Cambios Localmente**.
* **Función y Explicación:** Registra permanentemente una instantánea de los archivos que están en el Área de Preparación en el historial del repositorio local. Cada *commit* actúa como un punto de restauración seguro. El mensaje (-m) debe describir de forma concisa la finalidad del cambio.
* **Ejemplo de Uso:** git commit -m "feat: Implementación de la validación del formulario"

#### 5. git log

* **Propósito:** **Ver Historial de Commits**.
* **Función y Explicación:** Muestra un listado cronológico detallado de todos los *commits* realizados, incluyendo el identificador único (hash), el autor, la fecha y el mensaje asociado a cada cambio. Es esencial para auditar el proyecto y encontrar un punto específico en el tiempo.
* **Ejemplo de Uso:** git log o git log --oneline (formato compacto)

#### 6. git checkout

* **Propósito:** **Cambiar Contexto/Ramas**.
* **Función y Explicación:** Permite mover el puntero HEAD (la referencia a la rama o commit actual) a diferentes ramas o a un *commit* específico en el historial. Es la herramienta principal para navegar entre los estados del proyecto o cambiar a una rama de desarrollo.
* **Ejemplo de Uso:** git checkout nombre-de-la-rama

#### 7. git branch

* **Propósito:** **Manejo de Ramas**.
* **Función y Explicación:** Sin argumentos, lista las ramas existentes. Con un nombre, crea una nueva rama. Las ramas permiten aislar el desarrollo de nuevas características o correcciones de *bugs*, manteniendo la rama principal (p. ej., `main`) estable y limpia.
* **Ejemplo de Uso:** git branch (listar) o git branch nueva-funcionalidad (crear)

#### 8. git push

* **Propósito:** **Subir Cambios a Remoto**.
* **Función y Explicación:** Envía los *commits* que se han guardado localmente (mediante git commit) a la versión remota del repositorio (ej. GitHub). Sincroniza el trabajo local con el servidor para que esté disponible para el resto del equipo.
* **Ejemplo de Uso:** git push origin main

#### 9. git pull

* **Propósito:** **Actualizar y Fusionar (Fetch + Merge)**.
* **Función y Explicación:** Es una combinación de git fetch (descargar cambios remotos) y git merge (fusionarlos localmente). Es el comando rutinario para asegurarse de que la copia local del repositorio está totalmente actualizada con los últimos cambios del equipo.
* **Ejemplo de Uso:** git pull origin main

#### 10. git merge

* **Propósito:** **Integrar Ramas**.
* **Función y Explicación:** Combina el historial de cambios de una rama secundaria (la que contiene el trabajo finalizado) en la rama de destino (generalmente main). Es el paso final para incorporar una característica o corrección al código base principal. Puede generar conflictos si hay ediciones concurrentes en las mismas líneas.
* **Ejemplo de Uso:** (Estando en main): git merge feature/login
