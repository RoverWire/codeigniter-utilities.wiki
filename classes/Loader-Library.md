Official Codeginiter documentation [loader library reference](https://codeigniter.com/user_guide/libraries/loader.html)

### Add package

_Trigger:_ `ciloadadd`

Results: `$this->load->add_package_path('path');`

### Config

_Trigger:_ `ciloadconf`

Results: `$this->load->config('file_name');`


### Database

_Trigger:_ `ciloaddb`

Results: `$this->load->database();`

### File

_Trigger:_ `ciloadfile`

Results: `$this->load->file('file_name');`

### Get var

_Trigger:_ `ciloadgetvar`

Results: `$this->load->get_var($key);`

### Helper

_Trigger:_ `ciloadhel`

Results: `$this->load->helper('file_name');`

### Language

_Trigger:_ `ciloadlang`

Results: `$this->load->language('file_name');`

### Model

_Trigger:_ `ciloadmod`

Results: `$this->load->model('model_name', 'model_alias');`

### Remove package

_Trigger:_ `ciloadrem`

Results: `$this->load->remove_package_path('path');`

### Vars

_Trigger:_ `ciloadvars`

Results: `$this->load->vars($array);`

### View

_Trigger:_ `ciloadview`

Results: `$this->load->view('view_name', $data, TRUE);`

