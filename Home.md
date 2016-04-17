
# PMVC Hello World

```
<?php
include_once('vendor/autoload.php');
\PMVC\Load::plug(['controller'=>null]);

$build = new \PMVC\MappingBuilder();
$build->addAction('index', function($m, $f){
    return 'Hello World!';
});

$result = \PMVC\plug('controller')->process( $build );
var_dump($result);
```

# Plugin hello world
```
<?php
include('vendor/autoload.php');
PMVC\Load::plug();
PMVC\plug('hello_world')->say('hello, World!');
```
   * https://github.com/pmvc-plugin/hello_world
