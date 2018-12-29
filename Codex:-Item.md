Un item (`Item`), o articulo de compra, representa una linea de detalle dentro de una factura electronica.

## Modelo (clase)

### Inicializacion

```php
use ComprobanteElectronico\Data\Item
```

### Nueva variable

Existen 2 formas de inicializar una nueva variable, la primera es inicializando una clase vacia y luego asignar los valores por cada propiedad:
```php
$item = new Item;
$item->quantity = 4;
$item->codeType = CodeType::VENDOR;
```

La segunda forma es mandando las propiedades como `array` a la hora de inicializar la clase:
```php
$item = new Item(['quantity' => 4, 'codeType ' => CodeType::VENDOR]);
```

### Propiedades

| Propiedad | Tipo | Descripcion |
| --------- | ---- | ----------- |
| **quantity** | `float` | Cantidad del articulo o numero de unidades en factura. |
| **codeType** | `string` | Tipo de codigo de articulo. Utilizar enumerador `CodeType`. |
| **measureUnitType** | `string` | Tipo de unidad de medicion. Utilizar enumerador `MeasureUnitType`. |
| **taxType** | `string` | Tipo de impuesto ligado al articulo. Utilizar enumerador `TaxType`. |
| **comercialMeasureUnit** | `string` | Unidad de medicion comercial. |
| **description** | `string` | Descripcion del produto. Si es mayor a 160 caracteres, la clase recortara la descripcion y agregara puntos suspensivos al final. |
| **price** | `float` | Precio por unidad. |
| **totalPrice** | `float` | Precio total, la sumatoria de todas las unidades en el item. |
| **discount** | `float` | Monto descontado (en caso de existir descuento). |
| **discountDescription** | `string` | Motivo del descuento, no debe ser mayor a 80 caracteres. |
| **subtotal** | `float` | Subtotal del item. |
| **total** | `float` | Monto total del item. |

### Conversiones

#### Array

```php
var_dump( $item->toArray() );
```

#### String (JSON)

```php
echo (string)$item;
```