# Installation & Setup
1. add dependency into your project
```json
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
# Usage
* Scaffolding for new migration file:
```bash
php console migrate:make create_table_entity_XXXX
```
* Once you define your migration SQL statement, run migrate up
```bash
php console migrate` or `php console migrate up
```
* To migrate down, simply:
```bash
php console migrate down
```
* options & parameters:


| option  | description  |  default |  example |
|---|---|---|---|
| --env | environment  |  dev | dev/test/prod  |
| --path  | path to migration files directory  | PROJECT_ROOT/var/migrations  |   |
| --db  | Doctrine DBAL Connection name  | 'db' (retrieve internally as $app['db'])  |   |

* define options through your injected $app
```php
$app['db.options'] = [
    'driver'    => 'pdo_mysql',
    'host'      => 'localhost',
    'dbname'    => 'leia', // 'smartship',
    'user'      => 'root',
    'password'  => '',
    'charset'   => 'utf8',
];

$app['migrations.path'] = '/PATH/TO/MIGRATIONS';
```