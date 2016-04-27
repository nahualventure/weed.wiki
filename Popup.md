Popup genérico. Actualmente definiremos su comportamiento para inline html, pero luego lo extenderemos para que funcione con ajax. Esta directiva debe registrar sus eventos **onOopen** y **onClose**, o exponerlos públicamente para ser consumido por las directivas _guardianes_.

```html
<div we-popup id="#identificador">
  <div class="popup-title-bar">
    {{ text }}
    <button class="popup-close" we-close></button>
  </div>

  <div class="popup-content">Algún contenido</div>

  <div class="popup-actions">
    <a we-button>{{ text }}</a>
    <a we-button>{{ text }}</a>
  </div>
</div>
```