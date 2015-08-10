I was doing work on PHP and after I installed XAMPP on my Debian developmenet environment (couldn't say it more proudly).  After a while I got to a part where I needed sessions.** $_POST** and **$_Get** were working perfectly, for some reason $_SESSION was not giving me any errors but it always was empty no matter what I put in it and it would not persist from page to page.

After some digging I found this very obvious and important link

https://www.apachefriends.org/faq_linux.html

I was advised to run this command, for those who don't have time to open the link :)
`sudo /opt/lampp/lampp oci8`

I also reccomend making sure the all your PHP code looks like this

`<?php`
`session_start();`
`include 'db-connection.php';`
`?>`

**NO SPACES BEFORE "session_start();" I cannot warn you enough. You will get no error and then nothing will work.**

