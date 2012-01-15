After pressing the "Generate" link, take the code from the <code>[iscaffold_install_dir]/output/[database_name]</code> directory and copy it to a location of your choice. 

By default iScaffold uses [Smarty](http://www.smarty.net/) as a template engine so make the <code>application/compiled</code> directory writable.

Edit the basic config files: <code>/application/config.php</code> and <code>/application/database.php</code>.

Edit <code>/application/language/english/db_fields_lang.php</code> in your development environment to name your enum values if you wish to.

After successfully navigating your browser to the application diretory you should see a similar page to CodeIgniters. I've added a small message "...and also thanks for using iScaffold.". Click the link "here" to see the login page of your administration area. The default user/pass is root-root.

To change the user/pass edit the <code>application/controllers/login.php</code>.

As a final step, check the [Testing your application](Testing-your-application) page.