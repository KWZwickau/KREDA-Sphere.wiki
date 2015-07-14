# Styleguide

------------------------------------------------------------------------------------------------------------------------

## Application

Contains all Event related tools

1. Structure
	* File
	* Directory

### Service

- Contains all Database related tools
- MUST BE in a subdirectory called "Service"
- MUST extend the abstract class "AbstractService"

1. Structure
	* File
	* Directory

2. File
	* MUST CONTAIN Namespace: KREDA\Sphere\Application\{Application-Name}\Service
	* MUST CONTAIN Database Handler
	
Example:

```php
namespace KREDA\Sphere\Application\ExampleApplication\Service

class ExampleService extends AbstractService
{
    /** @var null|Handler $DatabaseHandler */
    protected static $DatabaseHandler = null;

    final public function __construct()
    {
        $this->setDatabaseHandler( 'ExampleApplication', 'ExampleService', $this->getConsumerSuffix() );
    }

    public function setupDatabaseContent()
    {

    }
}
```

### Module

Contains all Action/Routing related tools

1. Structure
	* File

### Frontend

Contains all Interactive/Display related tools

1. Structure
	* File
	* Directory

------------------------------------------------------------------------------------------------------------------------

## Client

------------------------------------------------------------------------------------------------------------------------

## Common
