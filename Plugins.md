The main idea behind Marvin is that everything is a plugin. Even a basic functionality like [Pages](https://github.com/orthes/marvin-pages) and [Users](https://github.com/orthes/marvin-users) is handled by separate plugins. Plugins are modules which encapsulate functionalities.

## Custom plugin

To create a custom plugin, create a folder in ```/app``` named as a plugin. For example: ```/app/events``` to create events plugin.

Now initialize the plugin in ```/app/config.php```:

```php
<?php
// /app/config.php

$config['plugins'] = array(
    // ...    
    'events',
);
```

Your plugin is ready to be used. Create a ```bootstrap.php``` file in the plugin's folder which will be an entry point for the plugin.

To see, what is a common structure for a plugin, go see [Pages plugin](https://github.com/orthes/marvin-pages).

--
[« Themes](https://github.com/orthes/marvin/wiki/Themes)