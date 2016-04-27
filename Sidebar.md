Se registra para abrirse, cerrarse o togglearse usando guardianes.

```html
<div we-sidebar id="sidebar">
  ...
</div>
```

# Header `directive`
```html
<a we-sidebar-header logo="/static/images/logo.png" isotype="/static/images/isotype.png"></a>
```

# Sidebar list
```html
<ul class="sidebar-list">
  <li><a we-sidebar-link icon="cog">{{ text }}</a></li>
  <li><a we-sidebar-link icon="cog">{{ text }}</a></li>
  ..
</div>
```

# Sidebar link
```html
<a we-sidebar-link icon="cog">{{ text }}</a></li>
```

## Opciones y atributos
* **icon**: incluye un ícono en el link, este atributo es obligatorio.
* **position `default|bottom`**: si es bottom, agrega la clase `sidebar-bottom-action`