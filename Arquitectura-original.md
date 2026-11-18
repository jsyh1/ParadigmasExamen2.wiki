# Arquitectura original

La versión inicial estaba organizada alrededor de JavaFX. `App` cargaba la vista FXML y el controlador recibía directamente los eventos y los controles de interfaz. No había casos de uso ni puertos que separaran la interfaz del dominio o de la persistencia.

![Diagrama de la arquitectura original](https://raw.githubusercontent.com/jsyh1/ParadigmasExamen2.wiki/master/attachments/arquitectura-original.svg)

La vista declaraba los campos y las acciones para guardar, limpiar, serializar, deserializar y listar. El controlador estaba enlazado a esos controles mediante `@FXML`; la lógica de las operaciones no estaba aislada en componentes de aplicación.
