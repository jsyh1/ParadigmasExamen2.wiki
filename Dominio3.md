# Dominio 3 — Modelo con patrones GoF

El diagrama actualizado incorpora el dominio y los componentes que participan en la solución. Muestra los tres patrones GoF implementados:

- **Factory Method (creacional):** `ExamenFactory` y `FabricaExamenSangre` centralizan la validación y creación de entidades.
- **Adapter (estructural):** `CsvExamenArchivoAdapter` adapta el archivo CSV al puerto `ArchivoExamenPort`.
- **Observer (comportamiento):** `PublicadorExamenes` notifica cambios a `ExamenObserver` sin acoplar los casos de uso a JavaFX.

![Diagrama actualizado de dominio y aplicación](https://raw.githubusercontent.com/jsyh1/ParadigmasExamen2.wiki/master/attachments/dominio3.svg)

El diseño conserva `ExamenSangre` como entidad inmutable y mantiene las dependencias de persistencia detrás de puertos.
