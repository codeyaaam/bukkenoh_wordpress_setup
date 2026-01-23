# bukkenoh_wordpress_setup

## Guide & Example
https://bukkenking.notepm.jp/page/0c7088512a <br>
https://bukkenoh.backlog.com/view/U0175-415

## Sites
https://ja.wordpress.org/download/ <br>
http://staging.cloverhouse.co.jp/modelhouse/wp-admin/admin.php?page=WPvivid

## Local 
http://new.cloverhouse.co.jp.test/modelhouse/ <br>
http://localhost/phpmyadmin/ <br>
http://new.cloverhouse.co.jp.test/modelhouse/wp-admin/

## Instructions
1. Visit the page from the notePM provided and follow step number 2.
2. (This is optional) If you don't have any idea how to import a database, you can follow step 3.
   ```
    Additional Instructions based on the example.
   1️⃣ Ask for the ".sql.gz" file from your manager or administrator.
   2️⃣ Import the file into the database you created in phpMyAdmin.
      Edit the following in your database:
   
      define('WP_HOME', 'http://new.cloverhouse.co.jp.test/modelhouse');
      define('WP_SITEURL', 'http://new.cloverhouse.co.jp.test/modelhouse');

      servmask_prefix_capabilities
      servmask_prefix_user_level
      $table_prefix = 'servmask_prefix_';

   3️⃣ To log in with WP Staging and WP Local, you need a username and a password provided by your
       administrator or in the production environment.
       Example:
       http://staging.cloverhouse.co.jp/modelhouse/wp-admin/
       ユーザー名：u-cloverhouse.co.jp
       パスワード：jEHjRaKeL7On3*NfrQT#O^pm
   
   ```
3. If you have an error with your Laragon, please see this.
   ```
    Step-by-step Fix for Laragon: “Don’t have permission” on localhost/phpmyadmin
   
    1️⃣ Open Laragon’s Apache configuration file
    In Laragon
    
    Click the Menu button → Apache → httpd.conf
    (Or open manually from: C:\laragon\bin\apache\httpd.conf)
    
    Inside httpd.conf, find this line:
    IncludeOptional "C:/laragon/etc/apache2/sites-enabled/*.conf"
    That’s where your virtual host configs are loaded from — we’ll check phpMyAdmin’s config next.
    
    2️⃣ Check the phpMyAdmin folder and permissions
    Make sure phpMyAdmin actually exists here:
    C:\laragon\etc\apps\phpMyAdmin
    If it doesn’t, open Laragon → Menu → Tools → Quick add → phpMyAdmin
    
    and Laragon will install it automatically.
    
    3️⃣ Create or check the Apache config for phpMyAdmin
    Sometimes Laragon doesn’t create the alias automatically.
    
    Open this file (or create it if missing):
    C:\laragon\etc\apache2\sites-enabled\00-default.conf
    
    Add or verify this block:
    Alias /phpmyadmin "C:/laragon/etc/apps/phpMyAdmin/"
    
    <Directory "C:/laragon/etc/apps/phpMyAdmin/">
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
    </Directory>
   
    ✅ Make sure:
    The folder path matches your actual phpMyAdmin location.
    You use forward slashes (/) instead of backslashes (\).
```
