Este paquete sirve para generar comprobantes electronicos y enviarlos a hacienda (Costa Rica).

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
