# PMVC Hello World

```
<?php
include_once('vendor/autoload.php');
PMVC\Load::mvc();

$b = new PMVC\MappingBuilder();
$b->addAction('index', array(
    _FUNCTION=>function(){
        return 'Hello World!';
    }   
));

$result = (new PMVC\ActionController())->process( $build->getMappings() );
var_dump($result);
```