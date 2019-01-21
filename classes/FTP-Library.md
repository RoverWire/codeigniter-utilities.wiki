Official Codeginiter documentation [ftp library reference](https://codeigniter.com/user_guide/libraries/ftp.html)

### Change file mod

_Trigger:_ `ciftpchmod`

Results: `$this->ftp->chmod($file, 0775);`

### Connection close

_Triger:_ `ciftpclose`

Results: `$this->ftp->close();`

### Connect

Creates a base array configuration and ftp connect function.

_Trigger:_ `ciftpcon`

Results:

```
$config['hostname'] = '';
$config['username'] = '';
$config['password'] = '';
$config['port']     = 21;
$config['passive']  = FALSE;
$config['debug']    = TRUE;

$this->ftp->connect($config);
```

### Change directory 

_Triger:_ `ciftpcd`

Results: `$this->ftp->changedir($path);`


### Delete directory

_Trigger:_ `ciftpdeldir`

Results: `$this->ftp->delete_dir($path);`

### Delete file

_Trigger:_ `ciftpdelfile`

Results: `$this->ftp->delete_file($file);`

### Download

_Trigger:_ `ciftpdown`

Results: `$this->ftp->download($remote, $local, 'auto');`

### List files

_Trigger:_ `ciftpls`

Results: `$files = $this->ftp->list_files($path);`

### Mirror

_Trigger:_ `ciftpmir`

Results: `$this->ftp->mirror($local, 0775);`

### Make directory

_Trigger:_ `ciftpmkdir`

Results: `$this->ftp->mkdir($local, 0775);`

#### Move file

_Trigger:_ `ciftpmv`

Results: `$this->ftp->move($from, $to);`

### Rename 

_Trigger:_ `ciftprn`

Results: `$this->ftp->rename($from, $to);`

### Upload

_Trigger:_ `ciftpup`

Results: `$this->ftp->upload($local, $remote, 'auto', 0775);`
