## Event Package
https://github.com/pmvc-plugin/dispatcher

## Sample for trigger by config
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
