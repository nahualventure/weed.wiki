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
```html
<div class="sidebar">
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
* **position `default|bottom`**: si es bottom, agrega la clase `sidebar-bottom-contractor`

## Guardianes
Estas directivas están diseñadas para manipular eventos en distintos tipos de elementos. Para ello, de alguna manera las directivas _abribles y cerrables_ deben registrarse, o exponer un api pública (**onClose** y **onOpen**) para que estas directivas puedan trabajar con ellas. La idea es programarlas de manera genérica, de tal manera que puedan existir distintos tipos de directivas con las que puedan interactuar (**ejemplo**: popups, alertas, sidebar, etcétera).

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

### Input `element`
```html
<we-input placeholder="wubalubadubdub"></we-input>
```

#### Left icon input
```html
<we-input left-icon="search" placeholder="wubalubadubdub"></we-input>
```

#### Right icon input
```html
<we-input right-icon="search" placeholder="wubalubadubdub"></we-input>
```

#### Left button input `needs extra styles`
```html
<we-input id="custom-padding" button-position="left" placeholder="wubalubadubdub">
    <input-button>
        <a we-button icon="bell" type="danger">Samuel</a>
    </input-button>
</we-input>
```

#### Right icon input
```html
<we-input button-position="right" placeholder="wubalubadubdub">
    <input-button>
        <a we-button icon="cog" type="success">{{ text }}</a>
    </input-button>
</we-input>
```

#### Left tag input
```html
<we-input button-position="left" placeholder="wubalubadubdub">
    <input-button-tag>
        <a we-button class="form-input-tag" icon="calendar"></a>
    </input-button-tag>
</we-input>
```

#### Right tag input
```html
<we-input button-position="right" placeholder="wubalubadubdub">
    <input-button-tag>
        <a we-button class="form-input-tag" icon="cog"></a>
    </input-button-tag>
</we-input>
```