Los enumeradores (`Enum`) son listados usados para definir tipos de informacion. (Ejemplo: tipo de pago, tipo de entidad, tipo de unidad de medida, entre otros).

## Listado

Todos los siguientes enumeradores estan bajo el namespace `ComprobanteElectronico\Enums`:

* `CodeType`: Tipo de codigo de producto o servicio.
* `EntityType`: Tipo de entidad (por ejemplo persona individual, persona foranea o juridica).
* `MeasureUnitType`: Tipo de unidad de medida (por ejemplo kilogramos, gramos, onzas u otro).
* `PaymentType`: Tipo de pago (por ejemplo en efectivo, con tarjeta u otro).
* `SaleType`: Tipo de venta (por ejemplo a contado, a credito, consignacion u otro).
* `TaxType`: Tipo de impuesto (por iva, servicios u otro).

## Uso

Ejemplo:

```php
use ComprobanteElectronico\Enums\TaxType;

// Imprime el codigo de impuesto para IVA.
echo TaxType::IVA;
```

Revisar cada enumerador para ver las constantes y valores que se pueden utilizar.

### Obtener todo

User el siguiente ejemplo para obtener todos los valores del Enum y su descripcion, esto es util cuando se desea mostrar los valores un un `select` (dropdown).

```php
use ComprobanteElectronico\Enums\TaxType;

$types = new TaxType;

// Loop de valores
foreach ($types->toArray() as $type => $description) {

    // Imprime el codigo del tipo
    echo $type;

    // Imprime la descripcion
    echo $description;
}
```

#### JSON

Se puede obtener todos los valores y descripciones en formato JSON al castearlo a string, ejemplo:

```php
use ComprobanteElectronico\Enums\TaxType;

$types = new TaxType;

echo (string)$types;
```