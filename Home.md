Welcome to the JetokHtml wiki!
---
htacces netbeans ve wampserver geliştirme ortamında benim bilgisayarimda
şu sekilde yerine
RewriteEngine On
RewriteBase /
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond  !^(index\.php|images|robots\.txt) 
RewriteRule ^(.*)$ /index.php/ [L]
bu yazım stili ile çalıştı.
Options +FollowSymLinks
Options -Indexes
DirectoryIndex index.php
RewriteEngine on
RewriteCond  !^(index\.php|images|robots\.txt)
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php/ [L,QSA]