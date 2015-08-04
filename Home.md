# PMVC Hello World

```
<?php
include_once('../vendor/autoload.php');
PMVC\Load::mvc();

$b = new PMVC\MappingBuilder();
$b->addAction('index', array(
    _FUNCTION=>function(){
        return 'Hello World!';
    }   
));

$controller = new PMVC\ActionController();
if( $controller->setMapping($b->getMappings()) ){
    $a = $controller->process();
    var_dump($a);
}
```