# Motto
* Los scripts siempre se corren en **strict mode**
* Si todo lo demás es igual, preferimos directivas restringidas 'A'

## ¿Directivas o Parciales?
**Directiva** si el fragmento tiene lógica, manipulación del DOM o si necesitamos que sea _customizable_ (que se renderice de manera distinta según el caso). **Parciales** si el código es estático y no tiene lógica, pero se va a reutilizar. **Aún así** si estás en duda, usa una directiva

# Instalación
Descarga la carpeta dist e incluye el CSS y el JS en el directorio de tu proyecto, luego inclúyelos en tu HTML. Si deseas customizar el comportamiento default, descarga el código fuente que se encuentra en la carpeta src.

## Dependencias
TODO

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

##### Logo Element
DDO **sin reemplazo**

```html
<a we-navbar-element type="logo" logo="/static/images/logo.png" isotype="/static/images/isotype.png"></a>
```

##### Search Form Element
```html
<div we-navbar-element type="search-form" placeholder="Ejemplo"></div>
```

##### Link Element
DDO **sin reemplazo**

```html
<a we-navbar-element type="link" icon="cog">{{ text }}</a>
```

##### Navbar separator Element
```html
<div we-navbar-element type="separator"></div>
```

#### Navbar main action
DDO **sin reemplazo**

```html
<div class="navbar-main-action-container">
  <a we-navbar-main-action icon="plus"></a>
</div>
```