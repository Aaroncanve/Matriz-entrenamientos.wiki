Esta guía explica cómo cualquier usuario puede contribuir al proyecto siguiendo un flujo de trabajo ordenado en GitHub. Los pasos permiten mantener el repositorio limpio, trazable y con cambios controlados.

**Clonar el repositorio**

Para obtener una copia del proyecto en tu equipo, ejecuta:

git clone https://github.com/Aaroncanve/Matriz-entrenamientos.git

Después de clonar, entra al proyecto:

cd Matriz-entrenamientos

**Crear un nuevo branch**

Antes de realizar cualquier cambio, es necesario crear una rama independiente para esa funcionalidad o corrección:

git checkout -b feature/nueva-funcionalidad


Esta rama permitirá trabajar sin afectar el código principal.

**Realizar cambios y registrar commits**

Modifica los archivos necesarios y registra tus cambios de manera clara:

git add .
git commit -m "Descripción breve y clara del cambio realizado"

**Subir la rama al repositorio remoto**

Para enviar tus cambios a GitHub:

git push origin feature/nueva-funcionalidad

**Crear el Pull Request (PR)**

Ir al repositorio en GitHub.

Seleccionar la rama que creaste.

Dar clic en “Compare & Pull Request”.

Describir los cambios realizados.

Enviar el Pull Request hacia la rama develop o la rama indicada por el proyecto.

**Esperar la revisión y el merge**

Una vez enviado el PR:

El administrador del repositorio revisará tu aporte.

Se discutirán ajustes si es necesario.

Finalmente, el PR será aprobado y fusionado (merge) en la rama principal correspondiente.

Con este proceso se garantiza que todas las contribuciones pasen por revisión y mantengan la calidad del proyecto.