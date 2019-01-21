Official Codeginiter documentation [email library reference](https://codeigniter.com/user_guide/libraries/email.html)

Note: Some of the methods listed here can be chained, so `$this->email` could be discarded if needed.

### Initialize email 

_Trigger:_ `cimailinit`

Results: `$this->email->initialize('')`

### Attach file to message

_Trigger:_ `cimailatt`

Results: `$this->email->attach('path/to/file')`

### Set BCC to email 

_Trigger:_ `cimailbcc`

Results: `$this->email->bcc('')`

### Set CC to email 

_Trigger:_ `cimailcc`

Results: `$this->email->cc('')`

### Clear attachments

_Trigger:_ `cimailclear`

Results: `$this->email->clear()`

### Set FROM to email 

_Trigger:_ `cimailfrom`

Results: `$this->email->from('')`

### Set Message to email 

_Trigger:_ `cimailmsg`

Results: `$this->email->message('')`

### Print debugger results

_Trigger:_ `cimailprint`

Results: `$this->email->print_debugger()`

### Print reply to

_Trigger:_ `cimailreply`

Results: `$this->email->reply_to()`

### Send email

_Trigger:_ `cimailsend`

Results: `$this->email->send()`

### Set alternative message

_Trigger:_ `cimailaltmsg`

Results: `$this->email->set_alt_message('')`

### Set email subject

_Trigger:_ `cimailsub`

Results: `$this->email->subject('mail subject')`

### Set email recipient

_Trigger:_ `cimailto`

Results: `$this->email->to('')`
