### Proxy
El patrón proxy tiene como objetivo el diseño de un objeto que sustituye a otro objeto (el sujeto) y controla el acceso.
El objeto que realiza la sustitución posee la misma interfaz que el sujeto, volviendo la sustitución transparente de cara a los clientes.

Este patrón es ampliamente utilizado en frameworks cómo Hibernate o Spring AOP, permitiendo capturar las llamadas a objetos POJO y permitiendo insertar en ellas capacidades de persistencia para el caso de Hibernate, u otro tipo de aspectos como gestión de seguridad o transacciones para Spring AOP.

###  diagrama de clases del patrón Proxy:
![](http://3.bp.blogspot.com/_WQMxntNMWT0/TNgGaP0QdoI/AAAAAAAALCQ/Dao6oOrGdQU/s400/Proxy.jpg)

En este patrón se identifica una interfaz Subject, un objeto RealSubject que es el objeto al que se accede a través del Proxy. El objeto Proxy mantiene una referencia al objeto RealSubject y controla el acceso a sus métodos, intruciendo las capacidades adicionales que fuesen necesarias. Tanto la clase RealSubject como la clase Proxy implementan la interfaz Subject.

