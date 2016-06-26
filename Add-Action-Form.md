# Table of Contents
- [Introduction](#introduction)
- [Sample form](#sample-form)
- [Use with Form and Filter plugin](#use-with-form-and-filter)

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