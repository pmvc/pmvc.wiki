# Where could find more forward parmaters?
   * https://github.com/pmvc-plugin/controller/blob/master/src/MappingBuilder.php#L138

# Forward options (key=>default value)

   * _PATH => '&#95;DEFAULT&#95;'
   * _TYPE => 'redirect'
   * _HEADER => null
   * _ACTION => null
      * lazy actions

## Types
   * https://github.com/pmvc-plugin/controller/blob/master/src/ActionForward.php#L301
   * view
   * redirect
   * action

# Forward examples
   * https://github.com/pmvc-app/hello_app/blob/master/index.php#L16
```
$b = new PMVC\MappingBuilder();
${_INIT_CONFIG}[_INIT_BUILDER] = $b;

$b->addForward('home', array(
    _PATH =>'hello'
    ,_TYPE =>'view'
    ,_ACTION =>'lazy-index'
));
```