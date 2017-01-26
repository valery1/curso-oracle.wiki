2. Normalización
Juan Carlos Campos edited this page 6 hours ago · 1 revision
 Pages 3
Home
1. Introduccion
2. Normalización
Clone this wiki locally


https://github.com/daton/curso-oracle.wiki.git
 Clone in Desktop
Normalización

El primer paso del proceso incluye eliminar todos los grupos repetitivos e identificar la clave primaria. Para ello,la relación necesita descomponerse en dos o más relaciones. En este punto, las relaciones tal vez ya estén en la tercera forma normal, depende del problema en cuestión.

El segundo paso asegura que todos los atributos que no sean claves dependan por completo de la clave primaria. Se eliminan todas las dependencias parciales y se colocan en otra relación.

El tercer paso elimina las dependencias transitivas. En una dependencia transitiva los atributos que no son claves dependen de otros atributos que tampoco son claves.

Normalziacion

Un ejemplo de los datos son: Normalziacion ejemplo


