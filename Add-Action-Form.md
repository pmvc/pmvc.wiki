# Table of Contents
- [Introduction](#introduction)
- [Sample form](#sample-form)
- [Base Class](#base-class)
- [Use with Form and Filter plugin](#use-with-form-and-filter)
- [Add as a alias class](#add-form-by-alias-class)

# Introduction

# Sample form
   * https://github.com/pmvc-app/hello_app/blob/master/index.php#L43
```
class HelloVerify extends PMVC\ActionForm 
{
    function validate(){
        return true;
    }
}
```

# Base Class
https://github.com/pmvc-plugin/controller/blob/master/src/ActionForm.php
```
namespace PMVC;
class ActionForm extends HashMap
{
}
```

# Use with FORM and FILTER
```
class HelloVerify extends PMVC\ActionForm 
{
    function validate(){
        $form = \PMVC\plug('form');
        $filter = \PMVC\plug('filter');
        $form->add($filter->toEmail($this->email),1004);
        return $form;
    }
}
```
# Add Form By Alias Class
   * Add a file **src/_verify_some_thing.php**
```
<?php
use PMVC\ActionForm;

${_INIT_CONFIG}[_CLASS] = __NAMESPACE__.'\VerifySomeThing';

class VerifySomeThing extends ActionForm
{
    /** 
     * Validate.
     *
     * @return mixed
     */
    public function validate()
    {
         $form = \PMVC\plug('form');
         $filter = \PMVC\plug('filter');
         $form->add($filter->toString($this->someField,['min'=>1]),0000);
         return $form;
    }
}
```
   * For builder (Inside Action)
```
<?php
$b = new PMVC\MappingBuilder();
$b->addAction('tail', [ 
    _FUNCTION=>[${_INIT_CONFIG}[_CLASS],'someAction'],
    _FORM=>'verify_some_thing'
]);
```
