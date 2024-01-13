                                                             **Patrón Observer**
El patrón de diseño Observer permite observar los cambios producidos por un objeto, de esta forma, cada cambio que afecte el estado del objeto observado lanzará una notificación a los observadores; a esto se le conoce como Publicador-Suscriptor. Observer es uno de los principales patrones de diseño utilizados en interfaces gráficas de usuario (GUI), ya que permite desacoplar al componente gráfico de la acción a realizar.

Los componentes del patrón se explican a continuación:

***IObservable:*** Interface que deben de implementar todos los objetos que quieren ser observados, en ella se definen los métodos mínimos que se deben implementar.

***ConcreteObservable:*** Clase que desea ser observada, ésta implementa IObservable y debe implementar sus métodos.

***IObserver:*** Interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable.

***ConcreteObserver:*** Clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.

![image](https://github.com/raul8005/Consulta-Programacion-Reactiva/assets/115649621/37bf0f00-2c9f-4f04-b406-7084472a5ed4)

El patrón del observable es un patrón de diseño de software, en el que podemos identificar dos elementos principales, el sujeto y los observadores. Este patrón es principalmente usado en sistemas basados en eventos, como las interfaces gráficas.

El patrón se explica de la siguiente manera, tenemos el sujeto, cuya responsabilidad es mantener una lista de suscriptores y notificarles de alguna actualización, los observadores o suscriptores se suscriben y desuscriben de la información que tenga que actualizar el sujeto, luego, actualizan información basados en lo que el sujeto les haya dicho.

Este patrón es especialmente útil cuando muchos elementos dependen de los datos y las actualizaciones que otro les envíe, a esto lo conocemos como una dependencia de uno a muchos. 



