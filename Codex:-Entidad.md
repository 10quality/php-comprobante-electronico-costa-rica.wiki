Una entidad (Entity) representa al receptor o al emisor de una factura. La entidad puede ser una persona individual, persona foranea o persona juridica (empresa).

## Modelo (clase)

### Inicializacion

```php
use ComprobanteElectronico\Data\Entity
```

### Nueva variable

Existen 2 formas de inicializar una nueva variable, la primera es inicializando una clase vacia y luego asignar los valores por cada propiedad:
```php
$entity = new Entity;
$entity->id = '1-1687-5438';
$entity->type = EntityType::INDIVIDUAL;
```

La segunda forma es mandando las propiedades como `array` a la hora de inicializar la clase:
```php
$entity = new Entity(['rawId' => '1-1687-5438', 'type' => EntityType::INDIVIDUAL]);
```

### Propiedades

| Propiedad | Tipo | Descripcion |
| --------- | ---- | ----------- |
| **id** | `string` | ID de la entidad (La cedula de indentidad o cedula juridica). **NOTA:** Utilizar `rawId` si se va a inicializar con `array`. |
| **type** | `string` | Tipo de la entidad. Utilizar enumerador `EntityType`. |

### Conversiones

#### Array

```php
var_dump( $entity->toArray() );
```

#### String (JSON)

```php
echo (string)$entity;
```