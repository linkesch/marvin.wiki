Available themes are located in ```/app/themes```. 

You can start by duplicating ```default``` theme and renaming it to your unique theme name. Then enable this theme in ```/app/config.php```:

```php
<?php
// /app/config.php

$config['theme'] = 'your-theme';
```

## Customizing admin theme

All administration templates are grouped under ```admin``` theme.

Maybe you don't like how ```/admin/pages``` looks like. You can copy original template from ```/vendor/marvin/pages/View/admin/pages/list.twig``` and paste it into ```/app/admin/pages/list.twig```. Here you can change it like you want.

--
[« Usage](https://github.com/orthes/marvin/wiki/Usage) | [Plugins »](https://github.com/orthes/marvin/wiki/Plugins)