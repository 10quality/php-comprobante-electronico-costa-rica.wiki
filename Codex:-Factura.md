Una factura (`Invoice`) actua como recibo o factura de una orden de compra.

## Modelo (clase)

### Inicializacion

```php
use ComprobanteElectronico\Data\Invoice;
```

### Nueva variable

Existen 2 formas de inicializar una nueva variable, la primera es inicializando una clase vacia y luego asignar los valores por cada propiedad:
```php
$invoice= new Invoice;
$invoice->currency = 'USD';
$invoice->paymentType = PaymentType::CASH;
```

La segunda forma es mandando las propiedades como `array` a la hora de inicializar la clase:
```php
$invoice = new Invoice(['currency' => 'USD', 'paymentType' => PaymentType::CASH]);
```

### Propiedades

| Propiedad | Tipo | Descripcion |
| --------- | ---- | ----------- |
| **key** | `string` | Clave. |
| **id** | `string` | Numero consecutivo de factura. |
| **date** | `string` | Fecha de factura. |
| **saleType** | `string` | Tipo de venta. Utilizar enumerador `SaleType`. |
| **paymentType** | `string` | Tipo de pago. Utilizar enumerador `PaymentType`. |
| **issuer** | [`Entity`](https://github.com/10quality/php-comprobante-electronico-costa-rica/wiki/Codex:-Entidad) | Emisor de la factura. Debe ser un objeto de clase `Entity`. |
| **receiver** | [`Entity`](https://github.com/10quality/php-comprobante-electronico-costa-rica/wiki/Codex:-Entidad) | Receptor de la factura. Debe ser un objeto de clase `Entity`. |
| **creditTerms** | `string` | Plazo de credito. Llenar solo si el tipo de venta es credito. |
| **currency** | `string` | Codigo de moneda. |
| **exchangeRate** | `float` | Tipo de cambio. |
| **totalTaxedServices** | `float` | Monto total de impuestos sobre servicios. |
| **totalExemptServices** | `float` | Monto total exempto sobre servicios. |
| **totalTaxedGoods** | `float` | Monto total de impuestos sobre bienes. |
| **totalExemptGoods** | `float` | Monto total exempto sobre bienes. |
| **totalTaxed** | `float` | Monto total gravado. |
| **totalExempt** | `float` | Monto total exempto. |
| **totalSales** | `float` | Monto total de venta. |
| **totalDiscount** | `float` | Monto total de descuento. |
| **totalNetSales** | `float` | Monto total neto de venta. |
| **totalTaxes** | `float` | Monto total de impuestos. |
| **total** | `float` | Monto total. |
| **items** | [`Collection`](https://github.com/10quality/wpmvc-mvc/blob/v2.0/src/Collection.php) | Coleccion de [items](https://github.com/10quality/php-comprobante-electronico-costa-rica/wiki/Codex:-Item) (o articulos). |

### Metodos

| Metodo | Parametros | Retorna | Descripcion |
| ------ | ---------- | ------- | ----------- |
| **add(Item $item)** | `$item`: Item a agregar. | `void` | Metodo utilizado para agregar items (articulos) a la factura. |
| **toXml()** | | [`SimpleXMLElement`](http://php.net/manual/en/class.simplexmlelement.php) | Convierte la factura en el formato XML requerido por hacienda. |

### Conversiones

#### Array

```php
var_dump( $invoice->toArray() );
```

#### String (JSON)

```php
echo (string)$invoice;
```