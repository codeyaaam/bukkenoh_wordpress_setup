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
1. Visit the page from the notepm provided and follow step number 2.
2. (This is optional) If you don't have any idea how to import database, you can follow step 3.
3. If you have an error with you Laragon, please see this.
   ```
    Step-by-step Fix for Laragon: “Don’t have permission” on localhost/phpmyadmin
   
    1️⃣ Open Laragon’s Apache configuration file
    In Laragon
    
    Click the Menu button → Apache → httpd.conf
    (Or open manually from: C:\laragon\bin\apache\httpd.conf)
    
    Inside httpd.conf, find this line:
    IncludeOptional "C:/laragon/etc/apache2/sites-enabled/*.conf"
    That’s where your virtual host configs are loaded from — we’ll check phpMyAdmin’s config next.
    
    2️⃣ Check phpMyAdmin folder and permissions
    Make sure phpMyAdmin actually exists here:
    C:\laragon\etc\apps\phpMyAdmin
    If it doesn’t, open Laragon → Menu → Tools → Quick add → phpMyAdmin
    
    and Laragon will install it automatically.
    
    3️⃣ Create or check Apache config for phpMyAdmin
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
