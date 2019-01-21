Official Codeginiter documentation [file upload library reference](https://codeigniter.com/user_guide/libraries/file_uploading.html)

### Configuration

Creates a base config array for file uploading.

_Trigger:_ `ciupconf`

Results: 

```
 $conf['upload_path']   = '/uploads/';
 $conf['allowed_types'] = 'gif|jpg|png';
 $conf['file_name']     = '';
 $conf['overwrite']     = FALSE;
 $conf['max_size']      = 0;
 $conf['max_width']     = 0;
 $conf['max_height']    = 0;
 $conf['encrypt_name']  = FALSE;
 ```

### Upload data

_Trigger:_ `ciupdata`

Results: `$var = $this->upload->data();`

### Display errors

_Trigger:_ `ciupdisplay`

Results: `$this->upload->display_errors('<p>', '</p>');`

### Do upload

_Trigger:_ `ciupdo`

Results: `$this->upload->do_upload($field_name);`