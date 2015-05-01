Create YAML config file:

```yaml
database1:
  collection1:
    alias: col1
    lock: OPTIMISTIC
    documentClass: \Vendor\Entity\Document1
  collection2:
    documentClass: \Vendor\Entity\Document2
```

Now you can configure client:
```php
use Sokil\Mongo\Client;
$client = new Client();
$client->map(yaml_parse_file('/path/to/config.yaml'));
```