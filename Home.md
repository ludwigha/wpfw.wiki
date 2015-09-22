Welcome to the wpfw wiki!


## admin_menu
| Key           |               |    $1 |
| ------------- |-------------| -----:|
| label         | The on-screen name text for the menu | Required |
| controller    | The name of the controller for this page. The file with the same controller should be located in the controllers folder or in the base folder.      |   Required |
| order         | The position in the menu order this menu should appear. (Se list below)       | Required |
| icon          | The menu icon. [ All available icons ](https://developer.wordpress.org/resource/dashicons/#editor-kitchensink)      |    Optional |
| badge         | Notification number in the menu      |    Optional |
| children      | Array with subpages      |   Optional  |
|      |  **label** - On screen text for the subpage, **controller** - The controller for the page      |    |

##### Example
```
$app->admin_menu(array(
			array
			(
			'label'			=> 'Your Plugin',
			'controller'	=> 'testCtrl',
			'order'			=> 44,
			'icon'			=> 'dashicons-palmtree',
			'children'		=> array
							(
							array
							(
							'label'		=>'Subpage1',
							'controller'	=>'child2Controller',
							)
						)
					)
				));
```

##### order 
* 2 - Dashboard
* 4 - Separator
* 5 - Posts
* 10 - Media
* 15 - Links
* 20 - Pages
* 25 - Comments
* 59 - Separator
* 60 - Appearance
* 65 - Plugins
* 70 - Users
* 75 - Tools
* 80 - Settings
* 99 - Separator