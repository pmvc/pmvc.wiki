
# Add a Action Builder
```
$b = new PMVC\MappingBuilder();
${_INIT_CONFIG}[_INIT_BUILDER] = $b;  
```

# Action Option
   * https://github.com/pmvc/pmvc/blob/master/src/MappingBuilder.php#L102
```
            _FUNCTION  => null
            ,_FORM     => null
            ,_VALIDATE => true
            ,_INPUT    => null
            ,_SCOPE    => 'request'
            ,_CLEAN    => null
```

# Add Default Class
   * Purpose
      * Share tool lib or assign action function 
   * Share Tool
      * You could call default class by Action \PMVC\plug(_RUN_ACTION)->xxxfunction();
