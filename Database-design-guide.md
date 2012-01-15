This is the most important part of the process, not just in iScaffold, but in many fileds of web development. iScaffold works by analyzing your database schema and creating the application based on that. Designing a good database is a challenging task and with iScaffold you can afford to spend more time on it.

## Validation
By default all the generated form fields are required. Set any field to <code>NULL</code> if you want to skip validation.

## Validation length
Watch the field lengths. Form validation will not accept more characters, than you set in your schema.

## Table relationships
iScaffold supports two types of common relationships: 

* **One => one relationship**<br>
If a table record can only refer to a single record in an other table then you should pick this option. Although it is not necessary, help yourself with adding an <code>_id</code> postfix to the referrer field. <br>For example you have a __books__ table and an __authors__ table, then you should name the referring author's field <code>author_id</code> in the __books__ table.
* **One => many relationship**<br>
If a table record can refer to many other in an other table, then you should set up this kind of relationship. An example would be a cocktail database. You would have two tables: __cocktails__ and __ingredients__. A cocktail consists of many ingredients. iScaffold supports this by managing a __switch table__ that stores the related id-s. This table isn't created automatically, you have to create it yourself. 

## Creating a switch table
The configurator will help you with this, but the basic rule is to create a <code>one-entity_many-entity</code> table with the columns: <code>one-entity_id</code>, <code>many-entity_id</code> where the app will store the relations.

Sticking with the cocktail database example, the switch table would be named <code>cocktails_ingredients</code> and it would have two fields: <code>cocktails_id</code>, <code>ingredients_id</code>. iScaffold will generate a model/view/controller for this table as well, but you probably won't use the view part of it, so just remove it from the menu in the <code>application/views/frame_admin.tpl</code>.

## Enum types
If you do not wish to create a separate table with possible values for a given field, then consider using an enum type. A typical use case would be to store 'yes', 'no', 'maybe' values as enum instead of 0,1,2 as int(1). iScaffold generates a drop-down menu for enum fields. You can also name your enum fields to whatever you like in the <code>application/language/english/db_fields_lang.php</code> file. The possible values will be pre-generated. 

## Checkboxes
If you want checkboxes on your application set the field to int(1).

## File upload
iScaffold supports file uploads. The system stores the file names as MD5 hashes plus the extension, so it would be safe to set it to varchar(38):<br>
MD5 hash(32) . (ext)<br>
In most cases the extensions are no longer than 4 characters. (jpeg, docx, etc.) However in special cases there could be longer extenstion, like .project, .reason, .bmml, so keep the hases in mind. 

If you want to keep the original name as well, then simply create an <code>f_original_name</code> field and modify the controller to store the correct value.

## Timestamps
Dates are automatically converted back and forth from human readable format to UNIX timestamps, so if you want dates to be handled by iScaffold, set your field to <code>unsigned int(10)</code> and the app converts the rest.

## Prefixing
It’s a good idea to give your fields a prefix. Example: your table name is “posts” than name the fields to p_id, p_title, p_desc, p_timestamp. This will help you recognise where a field belongs to. If you have a “products” table also than use the prefix “pr_” instead of “p_” again.
