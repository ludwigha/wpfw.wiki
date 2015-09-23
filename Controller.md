##Controller


### Load view
The controller view
```
class myController extends WPController{
	
	public function index(){
		
		$data = array('email'=>'some@email.com');
		
		$this->load->view('theView',$data);
	}

}
```
The view should be located in the views folder or the base folder. 
```
<p>Hello, you email is <?php echo $email; ?></p> 
```
### Load model

### Load library