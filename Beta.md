Welcome to the btrpsForms wiki!

First include the _forms_beta.php_ file.

Create class:

   `$form = new BtrpsForm($sendBtnText)`


Add fields:



    `$form->addField($name, $label, $type = "text", $defaultValue = "", $placeholder = "", $flags = 0);`

Available flags:
* BtrpsForm::REQUIRED
* BtrpsForm::AUTOCOMPLETE
