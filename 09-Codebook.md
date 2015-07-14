# Styleguide

------------------------------------------------------------------------------------------------------------------------

## Application

Contains all Event related tools

1. Structure
	* File
	* Directory

Example:

```php
<?php
namespace KREDA\Sphere\Application\ExampleApplication;

class ExampleApplication extends ExampleModule
{
    /** @var Configuration $Config */
    private static $Configuration = null;

    /**
     * @param Configuration $Configuration
     */
    public static function registerApplication( Configuration $Configuration )
    {

        self::setupApplicationAccess( 'ExampleApplication' );
        self::$Configuration = $Configuration;
    }

    /**
     * @return Observer
     */
    public static function observerDestroyExampleEntity()
    {

        return Observer::initWire( new Plug( __CLASS__, __FUNCTION__ ) );
    }

    /**
     * @return Service\ExampleService
     */
    public static function serviceExampleService()
    {

        return Service\ExampleService::getApi();
    }
}
```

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

Example:

```php
namespace KREDA\Sphere\Application\ExampleApplication\Module;

class ExampleModule extends AbstractApplication
{
    /** @var Configuration $Config */
    private static $Configuration = null;

    public static function registerApplication( Configuration $Configuration )
    {
        self::$Configuration = $Configuration;
    }

    protected static function setupApplicationNavigation()
    {

    }
}
```

### Frontend

Contains all Interactive/Display related tools

1. Structure
	* File
	* Directory

------------------------------------------------------------------------------------------------------------------------

## Client

------------------------------------------------------------------------------------------------------------------------

## Common
