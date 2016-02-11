
# PMVC Hello World

```
<?php
include_once('vendor/autoload.php');
PMVC\Load::mvc();

$build = new PMVC\MappingBuilder();
$build->addAction('index', function(){
    return 'Hello World!';
});

$mvc = new PMVC\ActionController();
$result = $mvc( $build );
var_dump($result);
```

# PMVC plugin hello world
   * https://github.com/pmvc/pmvc/wiki/Plugin-Hello-world