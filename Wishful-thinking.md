Algunas ideas sacadas del desarrollo de ZBNoid:

* CustomVectorBouncerActuator. Antes de plantearse llevarse esta lógica a ZBE, es necesario revisar como reacciona el sistema de físicas a los cambios de dirección instantaneos.

* PositionableTimerSprite
En un futuro se requerirá una funcionalidad parecida, pero se resolverá mediante un "Value" de texto y una implementación que saque su valor de un timer.

* Resource loader, Level/Game loader/reset dameons.
En un futuro deberán crearse herramientas que realicen estos trabajos de forma genérica y automática. Aun no sabemos como.

* BallMultiplierItem
Encontraremos más casos en los que, desde una entidad, se creen varias versiones modificadas.
Actualmente eso se hace creando entidades "virtuales" y con estas se llama a un builder.
Esperaremos a que aparacezcan para poder sacar un factor común.

* Adaptors (Todos)
Servirán para crear una herramienta genérica en el futuro, pero aún no sabemos como.
