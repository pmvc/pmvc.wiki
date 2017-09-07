# 1. Hello world with plug-in.
   * Hello world plugin
```
<?php
namespace PMVC\PlugIn\hello_world;
${_INIT_CONFIG}[_CLASS] = __NAMESPACE__.'\hello_world';
class hello_world extends \PMVC\PlugIn
{
    public function init()
    {
        echo "I'm init\n";
    }
    public function say()
    {
        echo $this[0]."\n";
    }
}
```
   * Run Hello world plugin
```
<?php
include('vendor/autoload.php');
PMVC\Load::plug();
PMVC\plug('hello_world')->say('hello, World!');
```
   * All hello world code
      * https://github.com/pmvc-plugin/hello_world

# 2. Hello world with controller.
```
<?php
include_once('vendor/autoload.php');
\PMVC\Load::plug(['controller'=>null]);

$build = new \PMVC\MappingBuilder();
$build->addAction('index', function($m, $f){
    return 'Hello World!';
});

$result = \PMVC\plug('controller')->process( $build );
var_dump($result);
```

# 3. Hello world with micro framework (REST)
```
include_once('vendor/autoload.php');
\PMVC\Load::plug();

$yo = \PMVC\plug('yo');
$yo->get('/hello/{name}',function($m,$f) use ($yo){
    $yo['test_name']=$f['name'];
});
$result = $yo->process();
var_dump($result);
```
* https://github.com/pmvc-plugin/yo

# Other Hello World
   * Create a site with react + pmvc
      * https://github.com/pmvc/react-pmvc
   * APP Hello World
      * https://github.com/pmvc-app/hello_app
   * Theme Hello World (with React.js)
      * https://github.com/pmvc-theme/hello_react
