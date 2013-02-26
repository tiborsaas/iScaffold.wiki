This is the most important step, not just in iScaffold, but in many fields of web development. iScaffold works by analysing your database schema and creating the application based on that. Let’s see it:

**Turn mandatory validation ON / OFF**

Set a field to NULL if you want to skip validation and make it NOT required, otherwise it’s always mandatory to fill in all the forms.

**Validation lengths**

Watch the fields length. Form validation will not accept more characters, than you set in your schema.

**Table relationships**

If you want to create a one to many relationship between tables, you have to create a switch table. This will be discussed later in detail.

**Dropdown lists**

You are able to manage enum values in a HTML select list, so get use of this.

**Checkboxes**

If you want checkboxes on your application set the field to int(1) and NULL at the same time, because probably you don't want to set it to be mandatory checked. 

**File upload fields**

For file upload support, set the field to varchar(36), because the file names are MD5 hashed. You can turn this off in the uploader model. 

**Dates**

Date are automatically converted from human readable format to UNIX timestamp, so if you want dates to be handled, set your timestamp field to int(10) and the app converts the rest.

**General tip**

TIP: It’s a good idea to give your fields a prefix. Example: table name is “posts” than name the fields to p_id, p_title, p_desc, p_timestamp. This will help you recognise where a field belongs to. If you have a “products” table also than use the prefix “pr_” instead of “p_” again.
