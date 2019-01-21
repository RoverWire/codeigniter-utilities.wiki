Official Codeginiter documentation [form validation library reference](https://codeigniter.com/user_guide/libraries/form_validation.html)

### Configuration

Creates a base array for the form validation configuration

_Trigger:_ `ciformvalconf`

Results:

```
$conf = array(
        array(
          'field' => '',
          'label' => '',
          'rules' => ''
        )
      );

$this->form_validation->set_rules($conf);
```

### Configuration Rule

Creates a key array to be used within configuration array

_Trigger:_ `ciformvalrule`

Results:

```
array(
  'field' => '',
  'label' => '',
  'rules' => ''
)
```

### Form error

Calls a helper for the field error. You can customize the delimiters.

_Trigger:_ `ciformerr`

Results: `form_error('field', '<div class="error">', '</div>');`

### Run validation

_Trigger:_ `ciformvalrun`

Results `$this->form_validation->run();`

### Set error delimiters

_Trigger:_ `ciformvaldel`

Results: `$this->form_validation->set_error_delimiters('<div class="error">', '</div>');`

### Set message

_Trigger:_ `ciformvalmes`

Results: `$this->form_validation->set_message('field', 'message');`

### Set rules

_Trigger:_ `ciformvalset`

Results: `$this->form_validation->set_rules('field', 'label', 'required|trim');`

### Validation errors

This calls a helper to display form validation errors. The delimeters suggested can be modified or discarded.

_Trigger:_ `civalerr`

Results: `validation_errors('<div class="error">', '</div>');`
