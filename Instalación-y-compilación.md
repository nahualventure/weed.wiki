# Uso

## Básico
Descarga la carpeta dist e incluye el CSS y el JS en el directorio de tu proyecto, luego inclúyelos en tu HTML. Si deseas customizar el comportamiento default, descarga el código fuente que se encuentra en la carpeta src.

## Avanzado (bower)
El paquete de Weed es sensible a [gulp-wiredep](https://www.npmjs.com/package/gulp-wiredep), es decir, al incluirlo en las dependencias de bower, tener instalado y configurado `gulp-wiredep` en conjunto con sus inyectores, Weed se incluye en el ciclo de producción y desarrollo de tu proyecto. Para customizar el comportamiento de Weed, puedes copiar y modificar cualquiera de las variables específicas que se encuentran al inicio de los archivos `.less` en la carpeta src del proyecto.

Recomendamos usarlo en conjunto con generadores como [angular-gulp](https://github.com/Swiip/generator-gulp-angular).

```
bower install edoo-project/weed --save
```

# Dependencias

## De desarrollo
* NPM
* Bower
* Gulp

## Librerías de terceros:
* [Hammer.JS](http://hammerjs.github.io/)
* [Font Awesome](https://fortawesome.github.io/Font-Awesome/)