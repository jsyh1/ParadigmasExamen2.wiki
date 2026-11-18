# Arquitectura 2 — Ports and Adapters

La propuesta separa la aplicación del framework de interfaz y de los mecanismos de persistencia. El controlador JavaFX es un adaptador de entrada; `ExamenUseCase` define el puerto de entrada implementado por `ExamenService`. Los puertos de salida abstraen el catálogo y el almacenamiento. Sus adaptadores concretos mantienen los datos en memoria y los serializan en CSV.

![Diagrama de arquitectura hexagonal](https://raw.githubusercontent.com/jsyh1/ParadigmasExamen2.wiki/master/attachments/arquitectura2.svg)

Las dependencias apuntan hacia el núcleo: el servicio depende de interfaces y del dominio, no de JavaFX ni de los detalles del archivo CSV. `App` ensambla las implementaciones al iniciar la aplicación.
