#Controller


## Views

###Loading a View
To load a particular view file you will use the following function
```
$this->load->view('name');
```
Where name is the name of your view file (should be located in the views folder or the base folder). Note: The .php file extension does not need to be specified unless you use something other than .php.

### Storing Views within Sub-folders
Your view files can also be stored within sub-folders if you prefer that type of organization. When doing so you will need to include the folder name loading the view. Example:
```
$this->load->view('folder_name/file_name');
```

### Adding Dynamic Data to the View
Data is passed from the controller to the view by way of an array or an object in the second parameter of the view loading function. Here is an example using an array:

```
$data = array(
               'title' => 'My Title',
               'heading' => 'My Heading',
               'message' => 'My Message'
          );

$this->load->view('blogview', $data);
```

Let's try it with your controller file. Open it add this code:
```
<?php
class YouController extends WPController {

	function index()
	{
		$data['title'] = "My Real Title";
		$data['paragraph'] = "My Real Heading";

		$this->load->view('youView', $data);
	}
}
?>
```
Now open your view file and change the text to variables that correspond to the array keys in your data:
```
<div class="wrap">
	<h1><?php echo $heading;?></h1>
	<p><?php echo $paragraph; ?>
</div>
```

## Model
### What is a Model?
Models are PHP classes that are designed to work with information in your database. For example, let's say you use Wordpress to manage a webshop. You might have a model class that contains functions to insert, update, and retrieve your product data. Here is an example of what such a model class might look like:

```
class Product_model extends WPModel {

    function __construct()
    {
        // Call the Model constructor
        parent::__construct();
    }
    
    function insert_entry()
    {
        $data['product_name'] = $_POST['product_name']; 
        $data['product_desc'] = $_POST['product_desc'];
 
        $this->wpdb->insert($this->dbprefix.'products', $data);
        return $wpdb->insert_id;
    }

    function update_entry()
    {
        $data['product_name'] = $_POST['product_name']; 
        $data['product_desc'] = $_POST['product_desc'];

        $this->wpdb->update($this->dbprefix.'products', $data, array('product_id' => $_POST['id']));
    }

}
```
The wpdb refer to wordpress native [WPDB-class](https://codex.wordpress.org/Class_Reference/wpdb)
### Anatomy of a Model
Model classes are stored in your models/ folder or in the base folder for your plugin. They can be nested within sub-folders if you want this type of organization.

The basic prototype for a model class is this:
```
class Model_name extends CI_Model {

    function __construct()
    {
        parent::__construct();
    }
}
```

### Loading a Model
Your models will typically be loaded and called from within your controller functions. To load a model you will use the following function:
```
$this->load->model('Model_name');
``
Once loaded, you will access your model functions using an object with the same name as your class:
```
$this->load->model('Model_name');

$this->Model_name->function();
```
Here is an example of a controller, that loads a model, then serves a view:

```
<?php
class YouController extends WPController {

	function index()
	{
		$this->load->model('Product_model');
		$data['products'] = $this->Product_model->getProducts();

		$this->load->view('youView', $data);
	}
}
?>
```


### Load library