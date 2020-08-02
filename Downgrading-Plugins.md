## Warning this could break your Moodle

Generally you cannot downgrade a Moodle plugin to an earlier version. If you install the code for an earlier version of a plugin you will receive a warning and the code will not install. However there may be times when a new version does not work and you really need to go to an older version. This should only be done when there are no other options and ideally with advice from the creator of the plugin. Take backups before attempting this. This was written from memory and experience and has not been directly tested for this document.

### Requirements

* Admin access to Moodle
* Shell or FTP access to your server
* Access to your database
* Source for the older version of the plugin

### Step 1
Backup everything you can, e.g. mysqldump of your entire database and Moodle backups of your courses. These are good things to have anyway.

### Step2
Move the source of your plugin out of your path, so if you are working on the wordselect question type and it was under
/var/www/html/question/type/wordselect
Move it to /var/www/wordselect

### Step 3
Replace with the older version of the code

### Step 4
Update the Moodle database so the database stores the version of the older version. This will require a command like the following 

`UPDATE mdl_config_plugins SET value = '2018120300' WHERE plugin = 'qtype_wordselect' and  name = 'version';`

Then go to the Admin interface and check if it asks you to upgrade (it may not), then check version number matches what you expect from 
yourmoodle/admin/qtypes.php.

Check the plugin works as you expect.


