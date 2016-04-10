
# PMVC Hello World

```
<?php
include_once('vendor/autoload.php');
PMVC\Load::mvc();

$build = new PMVC\MappingBuilder();
$build->addAction('index', function(){
    return 'Hello World!';
});

$mvc = PMVC\getC();
$result = $mvc( $build );
var_dump($result);
```

# PMVC plugin hello world
```
<?php
include('vendor/autoload.php');
PMVC\Load::plug();
PMVC\plug('hello_world')->say('hello, World!');
```
   * https://github.com/pmvc/pmvc/wiki/Plugin-Hello-world