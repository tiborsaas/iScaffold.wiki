After successfully installing iScaffold you can pick any of your existing database to build your next project upon. Just select it from the dropdown menu and hit the "Configure table data" link.

The configurator uses a unique table (sf_config) to store the meta data that you will set up for each field. If you want to configure the database for the first time, it will tell you to create it in the first place.

If the _sf_config_ table exists then you have two options:

* Manage the sf_config table
 * **Reset config table** delete all settings you made, but keep the config table's fields.
 * **Regenerate config table** truncates config table and refills it from your database schema.
 * **Update config table** scans your schema, if you made changes, like a new table or field, it will be added to the config table.
* Set up the table's fields.
 * **Label** This will be used as a human readable representation of your field. For example your file is named _c_user_sec_question_ then you can name it to _User security question_ and when you list the table in the administration area, you will see this label as the column header. For ID fields simple type "ID"
 * **Field type** this is what I refer as widgets. Pick that best suits your needs. Read more about widgets at the widgets section.
 * **Description** if you want to give your users a hint about the filed they are about to fill, then type it here. The description will appear on the administration area, under the input widget.
 * **Hide in listing** this is very simple. If you do not wish a certain table field to be appear in the list view, then you should check this. For example you probably don't want to list a blog's full description  where you list the blog posts. 

As a next step, check out the [widgets description](Widgets). 