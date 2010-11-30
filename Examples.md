# Code Examples
## Standard API
### PHP
Use the jsonAPI function to make quick and easy API calls.

Example variables:

$url = http://example.com

$port = 20059

$username = admin

$password = test

$method = player.getPlayerInfo

$args = ARRAY of args if needed

```php
     <?php
     function jsonAPI($url,$port,$username,$password,$method,$args) {
     urlencode($method);
     if(!isset($args)) {
     	$arguments = "";
     } else {
     $arguments = "";
     foreach($args as $arg) {
     	$arguments .= rawurlencode ('"'.$arg.'"');
     }
     }
     $content = file_get_contents($url.":".$port."/api/call?username=".$username."&password=".$password."&method=".$method."&args=%5B".$arguments."%5D");
     return json_decode($content,true);
     }
     $output = jsonAPI("http://example.com","20059","admin","test","player.getPlayerInfo",array("albill"));
     foreach($output['success'] as $key => $value) {
     	echo $key." is set to ".$value."<br />";
     } 
     ?>
```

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