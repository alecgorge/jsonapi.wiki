#General information about JSONAPI
JSONAPI is a plugin for Bukkit that allows you to access data and other information about your server and your players through a simple, yet secure, HTTP API.

The documentation here uses PHP and the [corresponding PHP SDK](https://github.com/alecgorge/jsonapi/raw/master/sdk/php/JSONAPI.php) for the examples. If you wish to access JSONAPI from another language, you can look at the PHP SDK to see how it is done. Alternatively, if you just wish to read the API specs, read this page: 
[Analyzing the JSONAPI request and response format](Analyzing-the-jsonapi-request-and-response-format).

##Tools
* [mc_jsonapi for Node.js](https://github.com/Benja-gipsy-king/mc_jsonapi)
* [PHP SDK](https://raw.github.com/alecgorge/jsonapi/master/sdk/php/JSONAPI.php)
* [Javascript SDK](https://raw.github.com/alecgorge/jsonapi/master/sdk/js/jsonapi.js)
* [Python SDK](https://raw.github.com/alecgorge/jsonapi/master/sdk/py/MinecraftApi.py)
* [.NET SDK](https://github.com/alecgorge/jsonapi/tree/master/sdk/DotNet%203.5)

##Guides
* [How to use the standard api over http](How-to-use-the-standard-api-over-http)
* [How to use the standard api over a socket connection](How-to-use-the-standard-api-over-a-socket-connection)
* [How to use the stream api over http](How-to-use-the-stream-api-over-http)
* [How to use the stream api over a socket connection](How-to-use-the-stream-api-over-a-socket-connection)
* [Creating custom API methods](How-to-create-custom-api-methods)

##Documentation
* [Stream sources](Stream-sources)
* [Analyzing the JSONAPI request and response format](Analyzing-the-jsonapi-request-and-response-format)
* [List of standard API methods](http://ramblingwood.com/minecraft/jsonapi/apidocs/)
* [Documentation for the PHP SDK](http://ramblingwood.com/minecraft/jsonapi/phpsdkdocs/)

##For other plugin developers
You can integrate your plugin with JSONAPI! You can provide new streams and new API methods if JSONAPI is installed!

* [[Integration-guide-for-streams]]
* [[Integration-guide-for-normal-api-methods]]