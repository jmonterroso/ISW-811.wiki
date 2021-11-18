# Creación de un CRUD en Nodo JS (server) y Angular (cliente)
Esta guía tiene como objetivo crear un CRUD con Node JS y Angular
## Requisitos
Para la presente guía de debe tener instalado y ejecutando en su sistema operativo Node JS y Mongo DB
* [Instalador de Node JS](https://nodejs.org/es/download/)
* [Instalador de Mongo DB](https://docs.mongodb.com/manual/installation/)
* [Instalador de Visual Studio Code](https://code.visualstudio.com/)
* [PostMan](https://www.postman.com/downloads/)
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

### Estructura inicial
Deberá crear el archivo "app.js" y la estructura de carpetas que se van a utilizar en ejemplo (rutas, modelos y controladores)

![](https://fyourd.co/utn/paso4.png)

### Instalación de librerías 
Para el ejemplo son requeridas unas serie de librerías:

* dotenv:  Libraría la cual nos permitirá leer estas variables desde un archivo llamado .env, para posteriormente cargar las variables de entorno en la variable process.env
* express: Se ha convertido en el marco de servidor estándar para node.js. Express es la parte de backend en lo conocido como MEAN stack.
* cors:  CORS es un paquete node.js para proporcionar un middleware Connect / Express que se puede usar para habilitar CORS con varias opciones
* morgan: Es otro middleware de registro de solicitudes HTTP para Node.js. Simplifica el proceso de registro de solicitudes en su aplicación. Puede pensar en Morgan como un ayudante que recopila registros de su servido
* chalk: Una libraría que nos ayude a dar un formato personalizado a los mensajes de Node.js
* mongoose:  Mongoose es una libraría de JavaScript que le permite definir esquemas con datos fuertemente tipados con MongoDB
* passport: Passport es un middleware de autenticación para Node.js
* passport-jwt: Este módulo le permite autenticar EndPoints utilizando un token web JSON. Está destinado a ser utilizado para proteger EndPoints RESTful sin sesiones.
* bcrypt-nodejs: Librearía utilizada para la encriptación de clases
* jsonwebtoken: Para el manejo de los JWT
* nodemon: Nodemon permite recargar la página cada vez que detecta un cambio en el editor sin necesidad de inicializar continuamente el proyecto

Las cuales se deben instalar en la misma carpeta del servidor (server) desde la terminal con el siguiente comando

```
npm install dotenv express cors morgan chalk mongoose nodemon passport passport-jwt bcrypt-nodejs jsonwebtoken --save
```

### Creación del modelo factura
Se deberá crea un archivo llamado "factura.js" en la carpeta de modelos (models) y con el siguiente código

```
//Uso de la libreía Mongoose
const { Schema, model } = require("mongoose");

//Creación del esquema de factura
const FacturaSchema = new Schema(
  {
    numFactura: {
      type: Number,
      unique: true,
      required: true,
    },
    nomCliente: String,
    dirCliente: String,
    telCliente: Number
  },
  { timestamps: true } //fechas de creación y modificación
);

//Creación del modelo, que sería el que une el esquema 
//con la colección de documentos en mongo
const FacturaModel = model("Facturas", FacturaSchema);

//Hace visible en modelo con el module.exports
module.exports = FacturaModel;
```
![](https://fyourd.co/utn/paso5.png)

### Creación del controlador de factura
Se deberá crea un archivo llamado "facturaController.js" en la carpeta de controladores (controllers) y con el siguiente código

```
//Utilización del modelo de factura
const FacturaModel = require("../models/factura");

//Método para obtener las facturas
module.exports.get = async (req, res, next) => {
  const facturas = await FacturaModel.find().exec();
  res.json(facturas);
};

//Método para obtener una facturas por ID
module.exports.getById = async (req, res, next) => {
  const id = req.params.id;
  const factura = await FacturaModel.findOne({ _id: id });
  res.json(factura);
};

//Método para crear las facturas
module.exports.create = (req, res, next) => {
  const facturaModel = new FacturaModel( req.body );
  facturaModel.save();
  res.json(facturaModel);
};

//Método para eliminar las facturas
module.exports.delete = async (req, res, next) => {
  const factura = await FacturaModel.findByIdAndRemove(req.params.id);
  // si factura es null significa que no existe el registro
  if (factura) {
    res.json({ result: "Factura borrada correctamente", factura });
  } else {
    res.json({ result: "ID de la factura no existe en los documentos de la BD", factura });
  }
};

//Método para modificar las facturas
module.exports.update = async (req, res, next) => {
  const factura = await FacturaModel.findOneAndUpdate(
    { _id: req.params.id },
    req.body,     // ==> {numFactura: numFactura, nomCliente: nomCliente, dirCliente:dirCliente, telCliente:telCliente}
    { new: true } // retornar el registro que hemos modificado con los nuevos valores
  );
  res.json(factura);
};


```
![](https://fyourd.co/utn/paso6.png)

### Creación de las rutas de factura
Se deberá crea un archivo llamado "facturaRoutes.js" en la carpeta de rutas (routes) y con el siguiente código

```
//Express para agregar las rutas
const express = require("express");
const router = express.Router();

//Factura controller para los métodos definidos
const facturaController = require("../controllers/facturaController");

//Definición de rutas para cada uno de los verbos para las facturas
router.get("/", facturaController.get);

router.get("/:id", facturaController.getById);

router.post("/", facturaController.create);

router.delete("/:id", facturaController.delete);

router.put("/:id", facturaController.update);

module.exports = router;

```

![](https://fyourd.co/utn/paso7.png)

### Creación del archivo de variables de entorno

Se debe crear el archivo de variables de entorno con datos iniciales como puerto del servidor, url de conexión de la base de datos 

```
PORT=8080
MONGODB_DATABASE=mongodb://127.0.0.1/facturacion
```
![](https://fyourd.co/utn/paso8.png)

### Codificación del archivo app.js

El archivo principal y en donde de deben configurar la conexión en la base de datos y configuración del express como el servidor 
```
const dotEnv = require("dotenv");
const express = require("express");
const cors = require("cors");
const logger = require("morgan");
const chalk = require("chalk");
const mongoose = require("mongoose");
const app = express();
const passport = require('passport');

// Routes

const facturasRouter = require("./routes/facturaRoutes");

// esta linea ayuda a leer la configuracion que tenemos en el archivo .env
dotEnv.config();

// definimos el uri de la base de datos definido en el archivo .env
const mongoDB = process.env.MONGODB_DATABASE;

// se conecta a la base de datos
mongoose.connect(mongoDB, { useNewUrlParser: true, useUnifiedTopology: true });

// esta es la conexión a la base de datos la cual usaremos para detectar errores o conexiones
const db = mongoose.connection;

//  reporta un error en la conexión
db.on("error", console.error.bind(console, "MongoDB connection error"));

//  cuando se conecta a la BD monstrara este mensaje
db.once("open", () => console.log("Connected Successfully to DB " + mongoDB));

// se define el puerto que va a escuchar basado en el archivo de configuración .env
const port = process.env.PORT || 3000;

// usamos el middleware cors para aceptar llamadas cors en nuestro servidor
app.use(cors());
// este middleware nos sirve para loggear las llamadas al servidor
app.use(logger("dev"));

// middleware para manejar requests y respuestas json
app.use(express.json());
app.use(
  express.urlencoded({
    extended: true,
  })
);

// todas las rutas las definimos aqui
app.use("/facturas/", facturasRouter);


// iniciamos nuestro servidor
app.listen(port, () => {
  console.log(
    `${chalk.green("✓")} App is running at ${chalk.bgGreen(
      `http://localhost:${port}`
    )}`
  );
  console.log("Press CTRL-C to stop\n");
});

```

![](https://fyourd.co/utn/paso9.png)

### Configuración de ejecución del proyecto con nodemon

Para ejecutar el proyecto de tal forma que se compile el proyecto y se ejecute cada vez que algún archivo sea modificado, por lo que se debe modificar el archivo **package.json**, agregando la siguiente línea de código para poder ejecutar el proyecto con **npm run develop**:
```
"develop": "nodemon app.js"
```
![](https://fyourd.co/utn/paso10.png)

### Ejecución del proyecto

Para ejecutar el proyecto se debe ejecutar el comando configurado en el  **package.json** con el comando **npm run develop** en la terminal 

![](https://fyourd.co/utn/paso11.png)

### Pruebas del proyecto con postman

Se deben probar los endPoint creados para el proyecto, para lo cual vamos a utilizar el software PostMan

**Insertar Factura**

![](https://fyourd.co/utn/paso12.png)

**Consultar Facturas**

![](https://fyourd.co/utn/paso13.png)

**Consulta Facturas por ID**

![](https://fyourd.co/utn/paso14.png)

**Modificar una factura por ID**

![](https://fyourd.co/utn/paso15.png)

**Eliminar una factura por ID**

![](https://fyourd.co/utn/paso16.png)


# Creación del FrontEnd (Proyecto en Angular)

Para la interfaz de usuario se utilizará el Angular y el proyecto quedará en la carpeta **client** 

## Instalación de Angular

Primero de debe instalar Angular CLI para la creación del proyecto (en la terminal como administrador)

```
npm install -g @angular/cli
```
## Creación del proyecto en Angular

Para la creación del proyecto en Angular debemos abrir otra terminar en Visual Studio Code (la terminal actual se esta usando para ejecutar el servidor en node)

```
ng new proyFacturaCliente
? Would you like to add Angular routing? Yes
? Which stylesheet format would you like to use? CSS
```

![](https://fyourd.co/utn/paso17.png)

### Generación de componentes y servicios

Se procede a la creación de los modelos, componentes y servicios desde la terminal y en la carpeta del proyecto proyFacturaCliente

**Modelos**
```
ng g class models/factura --type=model
```
**Compomentes**
```
ng g c components/add-factura
ng g c components/factura-details
ng g c components/factura-list
```
**Servicios**
```
ng g s services/factura
```
La estructura del proyecto debe quedar de la siguiente manera

![](https://fyourd.co/utn/paso18.png)

De tal forma que:
* factura.model.ts exporta el modelo de factura a la clase principal: Tutorial.
* Se crearon 3 componentes: factura-list, factual-details, add-factura.
* factura.service tiene los métodos para hacer las solicitudes (requests) por HTTP al API creado.
* app-routing.module.ts define las rutas para cada componente
* app component contiene el router view y la barra de navegación.
* app.module.ts contiene la declaración de los componentes y los imports de los módulos necesarios.


### Configurar el App Module

Abrir el archivo app.module.ts e importar FormsModule, HttpClientModule


```
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

import { AddFacturaComponent } from './components/add-factura/add-factura.component';
import { FacturaDetailsComponent } from './components/factura-details/factura-details.component';
import { FacturaListComponent } from './components/factura-list/factura-list.component';

import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';

@NgModule({
  declarations: [
    AppComponent,
    AddFacturaComponent,
    FacturaDetailsComponent,
    FacturaListComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
    HttpClientModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

```
![](https://fyourd.co/utn/paso19.png)

### Definición de las rutas en el AppRoutingModule

Las 3 rutas a definir son:

* /facturas para factura-list component
* /facturas/:id para factura-details component
* /factura/add para add-factura component

Por lo que se deberá modificar el archivo **app-routing.module.ts**
```
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

import { FacturaListComponent } from './components/factura-list/factura-list.component';
import { FacturaDetailsComponent } from './components/factura-details/factura-details.component';
import { AddFacturaComponent } from './components/add-factura/add-factura.component';

const routes: Routes = [
  {path: '', redirectTo: 'facturas', pathMatch:'full'},
  {path: 'facturas', component:FacturaListComponent},
  {path: 'facturas/:id', component:FacturaDetailsComponent},
  {path: 'add', component:AddFacturaComponent}  
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }

```

![](https://fyourd.co/utn/paso20.png)

### Uso de Bootstrap en nuestro proyecto de Angular

Para agregar la librería de boostrap en nuestro proyecto debemos agregar dos líneas (CSS y JS) de código para boostrap5 en el archivo **index.html**

**CSS**
```
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p" crossorigin="anonymous"></script>
```

**JS**
```
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3" crossorigin="anonymous">  
```

Y debe de quedar se la siguiente manera

```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>ProyFacturaCliente</title>
  <base href="/">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">

  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3" crossorigin="anonymous">  

</head>
<body>
  <app-root></app-root>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-ka7Sk0Gln4gmtz2MlQnikT1wXgYsOg+OMhuP+IlRH9sENBO0LRn5q+8nbTov4+1p" crossorigin="anonymous"></script>
</body>
</html>

```
![](https://fyourd.co/utn/paso21.png)


### Agregar la barra de navegación al proyecto

Vamos a abrir el archivo **src/app.component.html**, este archivo tiene el root container para nuestra aplicación, y va a contener la barra de navegación, por lo que deberá reemplazar el código por el siguiente (**Note que routerLink posee las rutas definidas**):

```

<div>
  <nav class="navbar navbar-expand navbar-dark bg-dark">
    <a href="#" class="navbar-brand">ISW-811</a>
    <div class="navbar-nav mr-auto">
      <li class="nav-item">
        <a routerLink="facturas" class="nav-link">Facturas</a>
      </li>
      <li class="nav-item">
        <a routerLink="facturas/add" class="nav-link">Agregar Factura</a>
      </li>
    </div>
  </nav>

  <div class="container mt-3">
    <!-- * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * -->
    <!-- * * * * * * * * * * * The content above * * * * * * * * * * * -->
    <!-- * * * * * * * * * * is only a placeholder * * * * * * * * * * -->
    <!-- * * * * * * * * * * and can be replaced. * * * * * * * * * * * -->
    <router-outlet></router-outlet>
    <!-- * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * -->
    <!-- * * * * * * * * * * End of Placeholder * * * * * * * * * * * -->
    <!-- * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * -->

  </div>
</div>

```
![](https://fyourd.co/utn/paso22.png)

### Definición de los modelos

Nuestra clase modelo principal será Factura y será exportada en factura.model.ts con 4 campos:

* numFactura
* nomCliente
* dirCliente
* telCliente


En el archivo models/factura.model.ts

```
export class Factura {
    id?: any;
    numFactura?: number;
    nomCliente?: string;
    dirCliente?: string;
    telCliente?: number;
}
```
![](https://fyourd.co/utn/paso23.png)


### Creación del servicio para consumir las funciones del API 

El servicio usara la librería Angular HTTPClient para enviar solicitudes (requests) HTTP, va a poder notar que son ls funciones incluidas en las operaciones básicas del CRUD.

El archivo a modificar es el **services/factura.service.ts**

```
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { Factura } from '../models/factura.model';

const baseUrl = 'http://localhost:8080/facturas/';

@Injectable({
  providedIn: 'root'
})
export class FacturaService {

  constructor(private http: HttpClient) { }

  getAll(): Observable<Factura[]> {
    return this.http.get<Factura[]>(baseUrl);
  }

  get(id: any): Observable<Factura> {
    return this.http.get(`${baseUrl}/${id}`);
  }

  create(data: any): Observable<any> {
    return this.http.post(baseUrl, data);
  }

  update(id: any, data: any): Observable<any> {
    return this.http.put(`${baseUrl}/${id}`, data);
  }

  delete(id: any): Observable<any> {
    return this.http.delete(`${baseUrl}/${id}`);
  }
}
```

### Creación de los componentes en Angular

Anteriormente habíamos creado 3 componentes que corresponden a las 3 rutas definidas en **AppRoutingModule**, por lo que vamos a proceder a desarrollar cada uno de los componentes 

**COMPONENTE PARA AGREGAR UNA FACTURA**

Este componentes va a tener un formulario para enviar una nueva factura con 4 campos: 
* numFactura
* nomCliente
* dirCliente
* telCliente

Y llamará al método de TutorialService.create(), por lo que debemos modificar el archivo **components/add-factura/add-factura.component.ts** con el siguiente código

```
import { Component, OnInit } from '@angular/core';
import { Factura } from 'src/app/models/factura.model';
import { FacturaService } from 'src/app/services/factura.service';

@Component({
  selector: 'app-add-factura',
  templateUrl: './add-factura.component.html',
  styleUrls: ['./add-factura.component.css']
})
export class AddFacturaComponent implements OnInit {

  factura: Factura = {
    numFactura: 1,
    nomCliente: '',
    dirCliente: '',
    telCliente: 0
  };
  submitted = false;

  constructor(private facturaService: FacturaService) { }

  ngOnInit(): void {
  }

  saveFactura(): void {
    const data = {
      numFactura: this.factura.numFactura,
      nomCliente: this.factura.nomCliente,
      dirCliente: this.factura.dirCliente,
      telCliente: this.factura.telCliente
    };

    this.facturaService.create(data)
      .subscribe({
        next: (res: any) => {
          console.log(res);
          this.submitted = true;
        },
        error: (e: any) => console.error(e)
      });
  }

  newFactura(): void {
    this.submitted = false;
    this.factura = {
      numFactura: 1,
      nomCliente: '',
      dirCliente: '',
      telCliente: 0
    };
  }

}
```
Y el archivo **components/add-factura/add-factura.component.html** debe contener el siguiente código
```
<div>
    <div class="submit-form">
      <div *ngIf="!submitted">


        <div class="form-group">
            <label for="numFactura">Número de factura</label>
            <input
              type="text"
              class="form-control"
              id="numFactura"
              required
              [(ngModel)]="factura.numFactura"
              name="numFactura"
            />
        </div>


        <div class="form-group">
            <label for="nomCliente">Nombre del cliente</label>
            <input
              type="text"
              class="form-control"
              id="nomCliente"
              required
              [(ngModel)]="factura.nomCliente"
              name="nomCliente"
            />
        </div>

        <div class="form-group">
            <label for="dirCliente">Dirección del cliente</label>
            <input
              type="text"
              class="form-control"
              id="dirCliente"
              required
              [(ngModel)]="factura.dirCliente"
              name="dirCliente"
            />
        </div>

        <div class="form-group">
            <label for="telCliente">Teléfono del cliente</label>
            <input
              type="text"
              class="form-control"
              id="telCliente"
              required
              [(ngModel)]="factura.telCliente"
              name="telCliente"
            />
        </div>
        <br>
        <button (click)="saveFactura()" class="btn btn-success">Guardar Factura</button>
      </div>
  
      <div *ngIf="submitted">
        <h4>Los datos de la factura fueron enviados correctamente!</h4>
        <button class="btn btn-success" (click)="newFactura()">Agregar nueva factura</button>
      </div>
    </div>
  </div>
```

y una pequeña modificación en el css de componente (**components/add-tutorial/add-tutorial.component.css**) para que el formulario no abarque toda la página

```
.submit-form {
  max-width: 400px;
  margin: auto;
}
```

**COMPONENTE PARA LISTAR TODAS LAS FACTURAS**

Este componente llamará el método del service creado methods:

* getAll()

y también contienen un componente hijo que se llamará factura-details que se creará posteriormente.

El primer archivo a crear será el **components/factura-list/factura-list.component.ts**

```
import { Component, OnInit } from '@angular/core';

import { Factura } from 'src/app/models/factura.model';
import { FacturaService } from 'src/app/services/factura.service';

@Component({
  selector: 'app-factura-list',
  templateUrl: './factura-list.component.html',
  styleUrls: ['./factura-list.component.css']
})
export class FacturaListComponent  implements OnInit {

  facturas?: Factura[];
  currentFactura: Factura = {};
  currentIndex = -1;
  title = '';

  constructor(private facturaService: FacturaService) { }

  ngOnInit(): void {
    this.retrieveFacturas();
  }

  retrieveFacturas(): void {
    this.facturaService.getAll()
      .subscribe({
        next: (data) => {
          this.facturas = data;
          console.log(data);
        },
        error: (e) => console.error(e)
      });
  }

  refreshList(): void {
    this.retrieveFacturas();
    this.currentFactura = {};
    this.currentIndex = -1;
  }

  setActiveFactura(factura: Factura, index: number): void {
    console.log("setActiveFactura, ",factura);
    this.currentFactura = factura;
    this.currentIndex = index;
  }


}
```

Luego debemos modificar el archivo **components/factura-list/factura-list.component.html**

```
<div class="list row">
  
    <div class="col-md-6">
      <h4>Lista de Facturas</h4>
      <ul class="list-group">
        <li
          class="list-group-item"
          *ngFor="let factura of facturas; let i = index"
          [class.active]="i == currentIndex"
          (click)="setActiveFactura(factura, i)"
        >
          Fac. núm. {{ factura.numFactura }}, {{ factura.nomCliente }} 
        </li>
      </ul>

    </div>
    <div class="col-md-6">
      <app-factura-details
        [viewMode]="false"
        [currentFactura]="currentFactura"
      ></app-factura-details>
    </div>
  </div>
```

**COMPONENTE CONSULTAR EL DETALLA DE UNA FACTURA**

Este componente llamará el método del service creado methods:

* get()
* delete()
* update()

Debemos modificar el **components/factura-details/factura-details.component.ts**

```
import { Component, Input, OnInit } from '@angular/core';
import { FacturaService } from 'src/app/services/factura.service';
import { ActivatedRoute, Router } from '@angular/router';
import { Factura } from 'src/app/models/factura.model';


@Component({
  selector: 'app-factura-details',
  templateUrl: './factura-details.component.html',
  styleUrls: ['./factura-details.component.css']
})
export class FacturaDetailsComponent implements  OnInit {

  @Input() viewMode = false;

  @Input() currentFactura: Factura = {
    numFactura: 1,
    nomCliente: '',
    dirCliente: '',
    telCliente: 0
  };
  
  message = '';

  constructor(
    private facturaService: FacturaService,
    private route: ActivatedRoute,
    private router: Router) { }

  ngOnInit(): void {
    console.log("Prueba");
    if (!this.viewMode) {
      this.message = '';
      this.getFactura(this.route.snapshot.params["id"]);
    }
  }

  getFactura(id: string): void {
    this.facturaService.get(id)
      .subscribe({
        next: (data: any) => {
          this.currentFactura = data;
          console.log(data);
        },
        error: (e: any) => console.error(e)
      });
  }


  updateFactura(): void {
    this.message = '';

    this.facturaService.update(this.currentFactura._id, this.currentFactura)
      .subscribe({
        next: (res) => {
          console.log(res);
          this.message = res.message ? res.message : 'La factura fue modificada correctamente!';
        },
        error: (e) => console.error(e)
      });
  }

  deleteFactura(): void {
    this.facturaService.delete(this.currentFactura._id)
      .subscribe({
        next: (res) => {
          console.log(res);
          this.router.navigate(['/facturas']);
        },
        error: (e) => console.error(e)
      });
      this.viewMode =true;
      this.currentFactura._id = false;
  }

}
```

y el archivo HTML  **components/factura-details/factura-details.component.html**

```
<div *ngIf="viewMode; else editable">
    <div *ngIf="currentFactura._id">
      <h4>Detalle de factura</h4>
      <div>
        <label><strong>Número Facturasss:</strong></label> 
        {{ currentFactura.numFactura }}
      </div>
      <div>
        <label><strong>Nombre del cliente:</strong></label>
        {{ currentFactura.nomCliente }}
      </div>
      <div>
        <label><strong>Dirección del cliente:</strong></label>
        {{ currentFactura.dirCliente }}
      </div>
      <div>
        <label><strong>Télefono del cliente:</strong></label>
        {{ currentFactura.telCliente }}
      </div>
  
      <a class="badge badge-warning" routerLink="/factura/{{ currentFactura._id }}">
        Modificar
      </a>
    </div>
  
    <div *ngIf="!currentFactura">
      <br />
      <p>Selecciones una factura de la lista...</p>
    </div>
  </div>

  <ng-template #editable>
    <div *ngIf="currentFactura._id" class="edit-form">
      <h4>Datos de las factura</h4>
      <form>
        <div class="form-group">
          <label for="numFactura">Número de Factura</label>
          <input
            type="text"
            class="form-control"
            id="numFactura"
            [(ngModel)]="currentFactura.numFactura"
            name="numFactura"
          />
        </div>

        <div class="form-group">
            <label for="nomCliente">Nombre del cliente</label>
            <input
              type="text"
              class="form-control"
              id="nomCliente"
              [(ngModel)]="currentFactura.nomCliente"
              name="nomCliente"
            />
        </div>

        <div class="form-group">
            <label for="dirCliente">Dirección del cliente</label>
            <input
              type="text"
              class="form-control"
              id="dirCliente"
              [(ngModel)]="currentFactura.dirCliente"
              name="dirCliente"
            />
        </div>

        <div class="form-group">
            <label for="telCliente">Teléfono del cliente</label>
            <input
              type="text"
              class="form-control"
              id="telCliente"
              [(ngModel)]="currentFactura.telCliente"
              name="telCliente"
            />
        </div>



      </form>
  
      
      <br>
      <button class="btn btn-danger" (click)="deleteFactura()">
        Eliminar Facutra
      </button>
      &nbsp;
      <button class="btn btn-success" (click)="updateFactura()">
        Modificar Factura
      </button>

      <br>
      <br>
      <div *ngIf="message">
        <div class="alert alert-success" role="alert">
            <p>{{message}}</p>
        </div>
      </div>  

    </div>
  
    <div *ngIf="!currentFactura._id">
      <p></p>
    </div>
  </ng-template>

```

## Ejecución del proyecto

Para ejecutar el proyecto se debe ejecutar el comando en la terminal **ng serve**

![](https://fyourd.co/utn/paso33.png)




















