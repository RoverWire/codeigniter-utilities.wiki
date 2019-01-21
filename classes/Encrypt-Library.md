Official Codeginiter documentation [encrypt library reference](https://codeigniter.com/user_guide/libraries/encrypt.html)

### Encode

_Trigger:_ `cicryptenc`

Results: `$this->encrypt->encode()`

### Decode 

_Trigger:_ `cicryptdec`

Results: `$this->encrypt->decode()`

### Set Cipher 

_Trigger:_ `cicryptcipher`

Results: `$this->encrypt->set_cipher(MCRYPT_RIJNDAEL_256)`

the MCRYPT_RIJNDAEL_256 cipher is the default option used in codeigniter, and is suggested by the snippet, 
but you can use other as you need.

### Set Mode

_Trigger:_ `cicryptmode`

Results: `$this->encrypt->set_mode(MCRYPT_MODE_CBC)`

the MCRYPT_MODE_CBC mode is default used and suggested, but you can use another one.