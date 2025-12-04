Este documento explica el flujo de trabajo para contribuir al proyecto Matriz de Entrenamientos utilizando buenas prácticas de GitHub.

Reglas básicas

Toda nueva funcionalidad debe desarrollarse en un branch separado.

No se realizan cambios directamente en main.

Todo cambio debe pasar por un Pull Request.

Flujo de contribución
1. Crear una rama nueva
git checkout -b feature/nueva-funcionalidad

2. Realizar los cambios necesarios

Editar archivos, corregir errores o agregar funciones.

3. Hacer commits claros
git add .
git commit -m "Descripción breve del cambio realizado"

4. Subir la rama
git push origin feature/nueva-funcionalidad

5. Crear un Pull Request

Seleccionar develop como rama destino.

Agregar descripción del cambio.

Enviar para revisión.

6. Esperar la aprobación

Una vez aprobado, se realiza el merge y la funcionalidad pasa a formar parte del proyecto.

Issues y discusión

Puedes crear un Issue para reportar errores, solicitar nuevas funciones o comentar sobre alguna parte del sistema.

Versionado

El repositorio utiliza etiquetas (tags) y releases para llevar control del historial del proyecto.