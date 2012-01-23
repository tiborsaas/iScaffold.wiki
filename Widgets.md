In the [configurator](Using-the-configurator) you can set the __Field type__ to a number of possible widgets. When you generate your source code iScaffold matches your table fields with the config table's settings. You can choose from the following options:

* **Default input**<br>
Nothing special, an input element is generated with the name attribute of the matching field.
* **Checkbox**<br>
A standard checkbox is displayed. The value of the checkbox is 1. If you uncheck it, then iScaffold stores a zero value.
* **Textarea**<br>
A simple textarea is generated, nothing special, like the default input.
* **WYSIWYG editor**<br>
The textarea will be powered by a [CLEditor](http://premiumsoftware.net/cleditor). You can switch to [MarkItUp](http://markitup.jaysalvat.com/home/) editor, it is a Wiki syntax editor, for painless text editing :) The MarkItUp is in the <code>iscaffold/editor/markitup</code> directory. You have to manually change the code to make it work. 
* **File upload** *<br>
A single file upload will be possible if you add this widget.
* **Date picker** *<br>
A [jQuery UI plugin](http://jqueryui.com/demos/datepicker/) that helps you to pick the date you want.
* **Dropdown from enum data set** *<br>
A 'select' html tag is generated with the available options of the enum set. 
* **Dropdown from a related table** *<br>
A 'select' html tag is generated with the actual values of an other table. This widget represents a one to one table relation. <br>Alternatively you can self join a table. For example you can have a <code>category</code> table where you select the field <code>parent_id</code> to be joined. 
* **Checkboxes from a related table** *<br>
Many checkboxes are generated from a related table. The checkbox's values are stored in a switch table. This widget represents a one to many table relation. 

\* See the [Database design guide](database-design-guide) to find out how to create a database field for this widget.