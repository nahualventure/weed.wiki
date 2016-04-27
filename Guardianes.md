Estas directivas están diseñadas para manipular eventos en distintos tipos de elementos. Para ello, de alguna manera las directivas _abribles y cerrables_ deben registrarse, para que estas directivas puedan trabajar con ellas. La idea es programarlas de manera genérica, de tal manera que puedan existir distintos tipos de directivas con las que puedan interactuar (**ejemplo**: popups, alertas, sidebar, etcétera).

# Open
```html
<a we-open="#identificador">Abrir elemento</a>
```

# Close
```html
<a we-close="#identificador">Cierra elemento</a>
<a we-close>Cierra todos</a>
```

# Toggle
```html
<a we-toggle="#identificador">Cierra / abre elemento</a>
```

# Close all
```html
<a we-close-all="#identificador">Cierra todos los elementos abiertos</a>
```