# Creación de CRUD
Esta guía tiene como objetivo crear un CRUD con Node JS y Angular
## Requisitos
Para la presente guía de debe tener instalado en su sistema operativo Node JS y Mongo DB
* [Instalador de Node JS](https://nodejs.org/es/download/)
* [Instalador de Mongo DB](https://docs.mongodb.com/manual/installation/)
* [Instalador de Visual Studio Code](https://code.visualstudio.com/)
## Nota aclaratoria
Para este tutorial se realizarán dos proyectos, el backend (servidor - proyecto Node) y el frontend (cliente - proyecto de angular) por lo que ambos proyecto son individuales y en carpetas separadas. Ambas carpetas pueden estar contenidas en una carpeta superior, pero es importante aclarar que son dos proyectos completamente independientes.
# Explicación del ejercicio
Para este ejercicio se utilizarán dos estructuras de documentos con el objetivo de la creación de facturas:
* Factura
  * Número de factura
  * Nombre cliente
  * Dirección del cliente
  * Teléfono del cliente
  * Fecha de creación
* Detalle
  * Identificador de factura (referencia con el documento factura)
  * Artículo
  * Precio Unitario
  * Cantidad de artículos 

# Creación de BackEnd (Proyecto en Node)
**Nota: debe cumplir con los requisitos mencionados anteriormente**


