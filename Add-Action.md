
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
            ,_SCOPE    => 'request'
```

# Add Default Class
   * Purpose
      * Share tool lib or assign action function 
   * Share Library
      * You could call default class by following sample code.
```
\PMVC\plug(_RUN_ACTION)->xxxfunction();
```