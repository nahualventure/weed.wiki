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

# Tab con ícono en posición vertical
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

# Tab sin título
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