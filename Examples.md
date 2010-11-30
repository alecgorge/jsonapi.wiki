# Code Examples

## Streaming API
### PHP
```php
     <?php
     error_reporting(E_ALL);
     $f = fopen("http://example.com:20059/api/subscribe?source=chat&username=admin&password=test","r"); 
     while(!feof($f)) {
       $output = fread($f,8192);
       $arr = json_decode($output,true);
       echo $arr['data']['player']." said ".$arr['data']['message']." in ".$arr['source']."\n";
     }
     fclose($f);
     ?>
```