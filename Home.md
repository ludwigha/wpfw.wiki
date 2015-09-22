Welcome to the wpfw wiki!

### Setup
#### File-structure
```
├── index.php
├── controllers/
├── assets/
    ├── css/
    ├── img/
    ├── js/
    └── fonts/
├── models/
├── libraries/
     └── WPFW/
└── views/
```


##### With init-class
```
include_once('libraries/WPFW/WPFW.php');

class myPlugin extends wpfw{
	function __construct($setup){
		parent::__construct($setup);
	
		// Add you code here 

		$this->run();
	}
}

$config['environment'] = 'development'; // development,testing or production
$myPlugin = new myPlugin($config);
```

##### Without init-class
```
include_once('libraries/WPFW/WPFW.php');

$config['environment'] = 'development'; // development,testing or production
$myPlugin = new WPFW($config);

// Your code here

$myPlugin->run();

```

***

### shortcode
| Key           |               |     |
| ------------- |-------------| -----:|
| name         | Shortcode tag to be searched in post content | Required |
| controller         | The name of the controller to run when shortcode is found. The file with the same controller should be located in the controllers folder or in the base folder.  | Required |

##### Example
```
$myPlugin->shortcode(array
			(
			'name'			=>'testPlugin',
			'controller'	=>'startController',
			)
		);

```


***

### admin_menu
Creates a custom menu-item in the admin menu sidebar and registers a hook to callback your controller for outputting the page content when the linked menu page is requested. 

| Key           |               |     |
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
$myPlugin->admin_menu(array(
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

***


### style

#### admin_style()
This style is loaded on the admin dashboard only.
```
$myPlugin->admin_style(array('asset/css/admin.css','asset/css/admin2.css'));
// or
$myPlugin->admin_style('asset/css/admin.css');

```

#### front_style()
This style is loaded on the front page of the site only.
```
$myPlugin->front_style(array('asset/css/front.css','asset/css/front2.css'));
// or
$myPlugin->front_style('asset/css/front.css');

```