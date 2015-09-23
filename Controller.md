##Controller


### Load view
```
class myController extends WPController{
	
	public function index(){
		
		$data = array('email'	=> 'some@email.com');
		
		$this->load->view('theView',$data);
	}

}
```
### Load model

### Load library