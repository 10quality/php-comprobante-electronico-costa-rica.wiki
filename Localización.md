Se utiliza el paquete [php-i18n](https://github.com/Philipp15b/php-i18n) de **Philipp15b** para realizar las traducciones en tiempo de ejecución.

Para cambiar el lenguajee de los textos, simplemente se debe llamar a la siguiente linea de codigo antes de ejecutar cualquier logica programada:

```php
__i18nInit('es', __DIR__.'/cache/');
```

## Parámetros

| Parámetro | Tipo | Descripcion |
| --------- | ---- | ----------- |
| **locale** | `string` | El `locale` es el codigo de lenguaje de 2 caracteres que indica cual es el lenguaje que se desea usar. Las opciones son `es` (espanol) o `en` (ingles). |
| **cache path** | `string` | Se necesita indicar la ubicacion de cache, ya que dicho paquete necesita del mismo y esta sirve para mejorar los tiempos de respuesta. |

## Conflictos

Si estas utilizando este mismo paquete dentro de tu sistema para implementar localizacion, es probable que dicha funcionalidad cause conflictos con nuestro paquete de comprobante electronico.

Para resolver esto, define la siguiente constante global antes de llamar a la funcion `__i18nInit`:

```php
define('CECR_I18N', false);
```

Y copia el contenido de nuestras traducciones, ubicado en la carpeta `/i18n` de este paquete, y pegalo dentro las traducciones de tu sistema.