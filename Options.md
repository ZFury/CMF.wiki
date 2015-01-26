## Description
 
Using for work with global options. Available management using dashboard crud.

## Entity

* namespace - unique namespace
* key - option name
* value - option value
* description - option description
* created - created timestamp
* updated - last updated timestamp

## Usage
```PHP
/** @var \Options\Service\Options $optionService */
$optionService = $this->getServiceLocator()->get('Options\Service\Options');

// save option 'key' with value 'value' in the 'default' namespace
$optionService->setOption('key', 'value');

// get option 'key' from 'default' namespace
$optionService->getOption('key');

// get options array from default namespace
$optionService->getNamespace(\Options\Entity\Options::NAMESPACE_DEFAULT);
```