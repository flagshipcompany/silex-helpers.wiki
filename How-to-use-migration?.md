1. add dependency into your project
```
"flagshipcompany/silex-helpers": "@dev",
```
2. run composer update
3. create a console file within your project's directory
4. your console file may contain statements like the following:
```php
#!/usr/bin/env php
<?php

require_once __DIR__.'/vendor/autoload.php';

set_time_limit(0);

use Symfony\Component\Console\Input\ArgvInput;
use Symfony\Component\Console\Application;
use Flagship\Components\Helpers\Database\Migrations\Commands\MigrateCommand;
use Flagship\Components\Helpers\Database\Migrations\Commands\MigrateMakeCommand;

$input = new ArgvInput();
$env = $input->getParameterOption(array('--env', '-e'), getenv('SYMFONY_ENV') ?: 'dev');

// including your $app and configs
// arbitrary for your own
$app = require __DIR__.'/../src/app.php';
require __DIR__.'/../config/'.$env.'.php';

// start console app
$cli = new Application($env);

// register commands
$cli->add(new MigrateCommand($app));
$cli->add(new MigrateMakeCommand($app));

// ... add other commands

$cli->run();

```
