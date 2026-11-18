# Dominio 2

El modelo de dominio representa un examen de sangre mediante sus datos validados y normalizados. `ExamenSangre` reúne el código, el paciente, el costo, el tipo de sangre y el factor RH. Los tipos sanguíneos y el factor RH se expresan como enumeraciones; `ErrorDominio` representa entradas que incumplen reglas del negocio.

![Diagrama del dominio 2](https://raw.githubusercontent.com/jsyh1/ParadigmasExamen2.wiki/master/attachments/dominio2.svg)

La entidad es inmutable. La fábrica concreta y las reglas de validación se incorporan en el diseño actualizado mostrado en [Dominio 3](Dominio3).
