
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

# Plugin hello world
```
<?php
include('vendor/autoload.php');
PMVC\Load::plug();
PMVC\plug('hello_world')->say('hello, World!');
```
   * https://github.com/pmvc-plugin/hello_world
   * https://github.com/pmvc/pmvc/wiki/Plugin-Hello-world