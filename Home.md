# Introduccion a mysql

Como lo muestra la isguiente imagen, mysql  funciona en un ambiente servidor,  en donde la maquina cliente normalmente accede remotamente a l base de datos mysql, la cual esta instalada en otra maquina, se accede  la ip y un puerto donde escucha la base de datos, este puerto normamente para el caso de mysql es por defecto el puerto 3306, a menos que se cambie al instalar y configurar el servidor de mysql.

![image](https://github.com/user-attachments/assets/bda807d6-84e2-4ab8-9fe4-5ab2592773f5)

Este sistema cliente -servidor puede ser en una servidor local (LAN) y en un servidor global (Wide , WAN).

![image](https://github.com/user-attachments/assets/08be000f-ac86-40bc-affb-5ae9dc8ceaff)

El  acceso a la base de datos para obtener informacion normalmente se hace a traves de software o a traves de una consola por linea de comandos, en este caso lo haremos a traves de mysql workbench.

# Modelo de Base de Datos Relacional
 Desarrollado en 1970 por Codd, el cual ayuda a disminuir la redundancia de datos. En este modelo los datos son organizados en **tablas** , organizadas  su vez en filas y columnas, siendo las columnas donde va el tipo de dato y ls filas el valor de esos datos. En algunas ocaciones una PRIMARY KEY puede consistir de una o mas columnas y se le denomina una PRIMARY KEY COMPUESTA.
E

En general una tabla representa una **entidad** del mundo real. Para identificar cada fila se asigna lo que denominamos **PRIMARY KEY**, la cual garantiza la unicidad de una fila.
En algunas ocaciones puede suceder que una tabla puede contener una columna cuyo dato sea unico, ademas de la PRIMARY KEY, a estos datos se les denomina UNIQUE KEY.
Los INDICES son necesarios para encontrar mas facilmente los valores de una fila en una tabla.

# Relacion entre Tablas

Una relacion entre tablas se da mediante una PRIMARY KEY en una tabla y una FOREGIN KEY dentro de la otra tabla a relacionar.
Puede haber relaciones de tipo
* Uno a muchos
* Muchos a muchos.

La mas comun es la de Uno a Muchos, y cuando se da una de Muchos a Muchos e debe agregar una relacion intemedia para que se tenga una a muchos. Es decir cuando tenemos una relacion Muchos a Muchos, tenemos que descomponer dicha relacion con ayuda de una tabla intermedia en dos relciones de tipo Uno a Muchos.
 Si se da una relacion Uno a Uno, quiere decir que los datos de ambas tablas pueden guardarse en una sola tabla.

# Definicion de Columnas.

