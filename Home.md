
# PMVC Hello World

```
<?php
include_once('vendor/autoload.php');
PMVC\Load::mvc();

$build = new PMVC\MappingBuilder();
$build->addAction('index', array(
    _FUNCTION=>function(){
        return 'Hello World!';
    }   
));

$result = (new PMVC\ActionController())->process( $build->getMappings() );
var_dump($result);
```

# PMVC plugin hello world
   * https://github.com/pmvc/pmvc/wiki/Plugin-Hello-world