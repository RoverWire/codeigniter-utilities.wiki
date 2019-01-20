This snippets are for general purppose and not related to any class or package inside codeigniter.

### Create a Controller

_Trigger:_ `cicontroller`

It creates a base code for a controller. If the file was previously saved, it will take the file name for the path in the final comment at the end of the controller.

### Create a Model

_Trigger:_ `cimodel`

Creates a base code for a basic model.

### Create a Helper

_Trigger:_ `cihelper`

Creates a base code for a custom helper. You can specify the name and the params on the base documentation generated.

### Create a .gitignore file

_Trigger:_ `cigitignore`

This is a snippets that creates a gitignore file with some default contents:

```
*/config/development
*/logs/log-*.php
*/logs/!index.html
*/cache/*
*/cache/!index.html
```

### Create a .htaccess

_Trigger:_ `cihtaccess`

For apache users, this helps to create a default .htaccess file to use friendly urls.

### Codeigniter PHP tag

_Trigger:_ `ciphp`

This adds the first line tag used on the php files to avoid execution.
`<?php if ( ! defined('BASEPATH')) exit('No direct script access allowed');`
