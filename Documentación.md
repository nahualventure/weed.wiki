# Componentes
Listado de componentes del toolkit.

## Componentes
El DDO de cada directiva, por defecto, deberá estar restringido a atributo `restrict: 'A'`. Si no se indica lo contrario, también incluya `replace: true`.

### Botones `directive`
```html
<a we-button icon="cog">{{ text }}</a>
```

#### Atributos y opciones
* **icon**: adjunta un ícono al botón. Si no hay elementos para transcluír, entonces se agrega al template la clase `only-icon` ([detectar si hay transclude](http://stackoverflow.com/questions/21547781/detect-if-a-transclude-content-has-been-given-for-a-angularjs-directive))
* **type `primary|success|warning|danger|info|gray|inverse`**: cambia los estilos del botón.
* **to-load**: incluye este atributo para agregar un cargador al botón, luego de haber hecho click en él.
* **size `large|small|tiny`**: cambia el tamaño del botón.
* **state `disabled|selected|active|hover`**: cambia el estado default del botón.

#### Otras clases
* **no-cursor**: no muestra cursor.
* **no-paddings**: no incluye paddings verticales ni horizontales.
* **no-x-paddings**: no incluye paddings horizontales.
* **animated**: agrega animación sobre todos los atributos del botón.
* **underline**: decora el texto del botón con subrayado.
* **block**: hace que el botón ocupe el 100% de su contenedor.


### Íconos `directive`
```html
<i we-icon="cog"></i>
```

### Navbar
```html
<div class="navbar">
  <div we-navbar-element></div>
  <div we-navbar-element></div>
  ...
</div>
```

#### Elements `directive`
```html
<div we-navbar-element></div>
<div we-navbar-element position="left"></div>
<div we-navbar-element position="right"></div>
```

##### Logo Element `directive`
```html
<a we-navbar-element type="logo" logo="/static/images/logo.png" isotype="/static/images/isotype.png"></a>
```

##### Search Form Element `directive`
```html
<div we-navbar-element type="search-form" placeholder="Ejemplo"></div>
```

##### Link Element `directive`
```html
<a we-navbar-element type="link" icon="cog">{{ text }}</a>
```

##### Navbar separator Element `directive`
```html
<div we-navbar-element type="separator"></div>
```

#### Navbar main action `directive`
```html
<div class="navbar-main-action-container">
  <a we-navbar-main-action icon="plus"></a>
</div>
```

### Sidebar
Se registra para abrirse, cerrarse o togglearse usando guardianes.

```html
<div we-sidebar id="sidebar">
  ...
</div>
```

##### Header `directive`
```html
<a we-sidebar-header logo="/static/images/logo.png" isotype="/static/images/isotype.png"></a>
```

### Sidebar list
```html
<ul class="sidebar-list">
  <li><a we-sidebar-link icon="cog">{{ text }}</a></li>
  <li><a we-sidebar-link icon="cog">{{ text }}</a></li>
  ..
</div>
```

### Sidebar link
```html
<a we-sidebar-link icon="cog">{{ text }}</a></li>
```

#### Opciones y atributos
* **icon**: incluye un ícono en el link, este atributo es obligatorio.
* **position `default|bottom`**: si es bottom, agrega la clase `sidebar-bottom-action`

## Guardianes
Estas directivas están diseñadas para manipular eventos en distintos tipos de elementos. Para ello, de alguna manera las directivas _abribles y cerrables_ deben registrarse, para que estas directivas puedan trabajar con ellas. La idea es programarlas de manera genérica, de tal manera que puedan existir distintos tipos de directivas con las que puedan interactuar (**ejemplo**: popups, alertas, sidebar, etcétera).

### Open
```html
<a we-open=”#identificador”>Abrir elemento</a>
```

### Close
```html
<a we-close=”#identificador”>Cierra elemento</a>
<a we-close>Cierra todos</a>
```

### Toggle
```html
<a we-toggle=”#identificador”>Cierra / abre elemento</a>
```

### Close all
```html
<a we-close-all=”#identificador”>Cierra todos los elementos abiertos</a>
```

## Popup
Popup genérico. Actualmente definiremos su comportamiento para inline html, pero luego lo extenderemos para que funcione con ajax. Esta directiva debe registrar sus eventos **onOopen** y **onClose**, o exponerlos públicamente para ser consumido por las directivas _guardianes_.

```html
<div we-popup id=”#identificador”>
  <div we-popup-title type="simple">{{ text }}</div>
  <div we-popup-content paddings="true">Algún contenido</div>
  <div we-popup-actions position="center">
    <a we-button>{{ text }}</a>
    <a we-button>{{ text }}</a>
  </div>
</div>
```

### Popup title
```html
<div we-popup-title type="simple">{{ text }}</div>
```

#### Atributos
* **type `simple|dual`**: este atributo cambia el despliegue de una a dos líneas.

### Popup content
```html
<div we-popup-content paddings="true">{{ text }}</div>
```

#### Atributos
* **paddings `true|false`**: este atributo cambia agrega o elimina el padding del contenido del popup.

### Popup actions
```html
<div we-popup-actions position="right">
  <a we-button>{{ text }}</a>
  <a we-button>{{ text }}</a>
</div>
```

#### Atributos
* **position `left|center|right`**: este atributo modifica la alineación de los botones que contiene.

## Forms
Distintos componentes para crear formularios.

### Input
```html
<input type="text" placeholder="Simple input">
```

### Input sizes
```html
<input type="text" placeholder="Standard size">
<input type="text" class="input-small" placeholder="Small size">
<input type="text" class="input-tiny" placeholder="Tiny size">
```

## Input Wrapper
Esta directiva permite agregar componentes complejos a un input

### Inputs with icons
```html
<div we-input-wrapper component-position="left">
  <we-icon icon="search" class="input-mark"></we-icon>
  <input type="text" placeholder="With left icon">
</div>
```

### Inputs with buttons
Los botones y los inputs tienen tamaños, ambos descritos por las mismas sizing classes (tiny, small, default). Si colocas un botón con la misma sizing class, se comporta como un tag:

```html
<div we-input-wrapper component-position="left">
  <a we-button icon="bell" type="danger">Example</a>
  <input type="text" placeholder="With left icon">
</div>

<div we-input-wrapper size="small" component-position="right">
  <a we-button icon="bell" size="small" type="danger">Example</a>
  <input type="text" placeholder="With right icon">
</div>

<div we-input-wrapper size="tiny" component-position="left">
  <a we-button icon="bell" tiny="small" type="danger">Example</a>
  <input type="text" placeholder="With right icon">
</div>
```

Si colocas un botón con un sizing class menor que su input contenedor, el botón flotará dentro del contenedor:

```html
<div we-input-wrapper component-position="left">
  <a we-button icon="bell" size="small" type="danger">Example</a>
  <input type="text" placeholder="With left icon">
</div>

<div we-input-wrapper size="small" component-position="right">
  <a we-button icon="bell" size="tiny" type="danger">Example</a>
  <input type="text" placeholder="With left icon">
</div>
```

## Labels
Se elige la notación de labels como wrappers:

```html
<label>
  {{ text }}
  <input type="text" placeholder="Nice">
</label>
```

## Checkbox y radio buttons

```html
<label>
  {{ text }}
  <input type="checkbox" placeholder="Nice">
</label>

<label>
  {{ text }}
  <input type="radio" placeholder="Nice">
</label>

<label>
  <input type="checkbox" placeholder="Nice">
  {{ text }}
</label>

<label>
  <input type="radio" placeholder="Nice">
  {{ text }}
</label>
```

## Tabs
Incluye una directiva wrapper (tabset) que contendrá una o más tabs. El comportamiento por defecto incluye título e ícono en el tab.

```html
<div we-tabset>
  <div we-tab icon="cog" heading="Título tab 1">
    Contenido 1
  </div>

  <div we-tab icon="bell" heading="Título tab 2">
    Contenido 2
  </div>
</div>
```

### Tab con ícono en posición vertical
```html
<div we-tabset icon-position="above">
  <div we-tab icon="cog" heading="Título tab 1">
    Contenido 1
  </div>

  <div we-tab icon="bell" heading="Título tab 2">
    Contenido 2
  </div>
</div>
```

### Tab sin título
```html
<div we-tabset>
  <div we-tab icon="cog">
    Contenido 1
  </div>

  <div we-tab icon="bell">
    Contenido 2
  </div>
</div>
```

## The Greed
Sistema de rejillas para maquetar. Para la documentación completa visita [FlexBox Grid](http://flexboxgrid.com/). La sintaxis varía levemente, para definir columnas se utiliza:

```html
<div class="col xs-12 m-6 l-4"></div>
```

Es decir, el prefijo ``col-``  se eliminó de las clases responsivas.

# Services 

## JWT Auth
JWT Auth, es un servicio para facilitar la autentificacion a un _endpoint_ basado en _JSON_ _WEB_ _TOKENS_ [JWT Doc]
(https://jwt.io/).  

### Set Up
```javascript
(function(angular){
  'use strict';
  angular
    .module('testModule', ['weed.auth'])
    .controller('testController', testCtrl);
    
    // El propósito de esta función es que habilitar al interceptor, para que pueda capturar los request HTTP.
    // No es necesario que haga ni un cambio en esta función.   
    function weedConfig($httpProvider){
      $httpProvider.interceptors.push('weedJWTInterceptor');
    }
    

    // Esta función es la que hace la configuración inicial de la API con el paquete. 
    function weedRun(weedJWTAuthService){
      weedJWTAuthService.addNewApi({
                id: 'finance',
                url: 'http://127.0.0.1:8000',
                autoRefresh: {
                enabled: true,
                timeDelta: 290
                }
      });
    }


})(angular);
```
##### Objeto:
* **id:** id es el nombre que uno le quiere asignar a la API. Este valo tiene que ser **UNICO**.
* **url** Es el url a la API.
* **AuthoRefresh.enable** es para habilitar que el token se refresque de forma autmatica es importante recordar que si el usuario no manda request el token no se refresca (default true).
* **AutoRefresh.timeDelta** es el tiempo en el cual siempre se va a expirar el token.


### Login
Autentica a un usuario contra el API configurado usando el protocolo JWT.

```javascript

login = function(){
  var r = weedJWTAuthService.login(
               'finance',
               {
                 username: 'root',
                 password: 'root'
               }
          );

  r.error(function(d){
    //Code if error or bad request or invalid username and password goes here.    
  }).success(function(d){
      // If login is a success code goes here.
});
```
#### Pramaetros:
* **strRoute:** Recibe ruta del endpoint donde se encuentra el servicio de login en el REST API.
* **objectData:** Es un objeto con keys que el endpoint requiera.



### Logout
Elimena el JWT causando que el usuario pierda la autenticacion.

```javascript

weedAuthService.logout();

``` 

### isAuth
Revisa si usuario esta autenticado. 

```javascript

weedAuthService.isAuthenticated();

```

### getUser
Obtiene los Datos devueltos por el servicio de Login( Se esperan los datos basicos de usario).
```javascript

weedAuthService.getUser();

```
