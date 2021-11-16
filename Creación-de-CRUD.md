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

# Creación del BackEnd (Proyecto en Node)
**Nota: debe cumplir con los requisitos mencionados anteriormente**
## Creación de la estructura de carpetas inicial
Deberá crear una carpeta llamada **proyectoFacturacion** y en esta carpeta crear dos carpetas (proyectos individuales) server (backend en Node) y el client (frontend en angular). Al abrir la carpeta **proyectoFacturacion** en visual studio debe visualizar lo siguiente:

![](https://fyourd.co/utn/paso2.png)

## Creación del proyecto Node (servidor)
**Nota:** si desea cambiar el estilo (colores) de la terminal, [seguir los pasos en este link](https://glitchbone.github.io/vscode-base16-term/#/)

Para iniciar el proyecto desde la terminal vamos a proceder a crear el proyecto en la carpeta **server**, con el siguiente comando "npm init" para crear el proyecto de Node e indicar la información de:
* package name
* version
* description
* entry point 
* test command
* git repository
* keywords
* author
* license

![](https://fyourd.co/utn/paso3.png)



