# Componentes
Listado de componentes del toolkit.

## Directivas
El DDO de cada directiva, por defecto, deberá estar restringido a atributo `restrict: 'A'`. Si no se indica lo contrario, también incluya `replace: true`.

### Navbar
```html
<div we-navbar>
  <div we-navbar-element></div>
  <div we-navbar-element></div>
  ...
</div>
```

#### Elements
```html
<div we-navbar-element></div>
<div we-navbar-element position="left"></div>
<div we-navbar-element position="right"></div>
```

##### Logo Element `replace:false`
```html
<a we-navbar-element type="logo" logo="/static/images/logo.png" isotype="/static/images/isotype.png"></a>
```

##### Search Form Element
```html
<div we-navbar-element type="search-form" placeholder="Ejemplo"></div>
```

##### Link Element `replace:false`
```html
<a we-navbar-element type="link" icon="cog">{{ text }}</a>
```

##### Navbar separator Element
```html
<div we-navbar-element type="separator"></div>
```

#### Navbar main action `replace:false`
```html
<div class="navbar-main-action-container">
  <a we-navbar-main-action icon="plus"></a>
</div>
```