## Event Package
https://github.com/pmvc-plugin/dispatcher

## Example for trigger by config
### Define handle function
```
class SomeObject extends \PMVC\PlugIn
{
    public function init()
    {
        \PMVC\callPlugin(
            'dispatcher',
            'attach',
            [
                \PMVC\callPlugin(
                    'dispatcher',
                    'getOptionKey',
                    ['myVar']
                )
            ]
        );
   }

   public function onSetConfig_myVar()
   {
       /*your code ...*/
   }
}
```
### Trigger
```
\PMVC\plug('controller')['myVar'] = 'someValue';
```

