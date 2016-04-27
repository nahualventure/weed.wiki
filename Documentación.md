# Componentes
Listado de componentes del toolkit.

## Componentes
El DDO de cada directiva, por defecto, deberá estar restringido a atributo `restrict: 'A'`. Si no se indica lo contrario, también incluya `replace: true`.

### Íconos `directive`
```html
<we-icon icon="cog"></i>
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
