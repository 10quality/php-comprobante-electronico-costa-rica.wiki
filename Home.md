Este paquete sirve para generar comprobantes electronicos y enviarlos a hacienda (Costa Rica).

**NOTA:** La codificacion esta realizada en ingles para mantener un estandar global.

## Instalacion

Este paquete de PHP fue diseñado para ser implementado como dependecia utilizando [composer](https://getcomposer.org/). Sin embargo es posible descargarlo y referenciarlo de manera manual.

### Usando Composer

```bash
composer install 10quality/php-comprobante-electronico-costa-rica
```

### Sin Composer

Descargar la ultima version oficial, descomprimir el Zip y pagar el contenido dentro de su proyecto PHP. Luego utiliza la funcion `require_once()` para cargar las clases que requiera a su proyecto. Por ejemplo:

```php
require_once('[carpeta-proyecto]/php-comprobante-electronico-costa-rica/src/Api.php');
```

## Utilizacion

### Localización

Este paquete soporta español e inglés. Por defecto, todos los textos se encuentran en inglés para estandarizar los mismos con el lenguaje de programacion (PHP).

Sin embargo es posible indicarle al paquete que se desea utilizar las traducciones al español, simplemente corre la siguiente linea despues de haberlo cargado en tiempo de ejecución. Para mas informacion lee el siguiente [articulo](https://github.com/10quality/php-comprobante-electronico-costa-rica/wiki/Localizaci%C3%B3n).

```php
__i18nInit('es', __DIR__.'/cache/');
```

### Generar XML

Antes de proceder con la generacion, es importante entender los componenetes y la informacion requerida para generar una factura electronica.

* [**Enumeradores**](https://github.com/10quality/php-comprobante-electronico-costa-rica/wiki/Codex:-Enumerador): Los enumeradores (`Enum`) son listados usados para definir tipos de informacion. (Ejemplo: tipo de pago, tipo de entidad, tipo de unidad de medida, entre otros).
* [**Entidades**](https://github.com/10quality/php-comprobante-electronico-costa-rica/wiki/Codex:-Entidad): Una entidad (`Entity`) representa al receptor o al emisor de una factura. La entidad puede ser una persona individual, persona foranea o persona juridica (empresa).
* [**Items**](https://github.com/10quality/php-comprobante-electronico-costa-rica/wiki/Codex:-Item): Un item (`Item`), o articulo de compra, representa una linea de detalle dentro de una factura electronica.
* [**Factura**](https://github.com/10quality/php-comprobante-electronico-costa-rica/wiki/Codex:-Factura): Una factura (`Invoice`) actua como recibo o factura de una orden de compra.
