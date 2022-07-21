## Sessions:
points: tracking that this request belongs to a user that send us previous one.

### Simple Usage:
#### Adding Data:
```php
session()->put('Key', 'Value');
// or Shortly:
session(['Key1' => 'Value1','Key2' => 'Value2']);
```
#### Retrieve it:
```php
session()->get('Key');
// or Shortly:
session('Key');
```
### sessions()->all();
it contains:
* _token => User Unique Identifier
* _previous => Prev. Page that user visited
* _flash => has old and new child, its for flash keys
* any key that you saved in session...

### Exists vs Has:
if for example we have a Key with **null** value,\
the **session()->exists('Key')** says **true** But **session()->has('Key')** says **false**\
BECAUSE exists checks Key and has checks Value.

### Remove a Key:
```php
session()->forget('Key');
 ```

### Delete whole session:
```php
session()->flush();
```
it makes session() = [ ]

### FLASH:
it make a session key that only available on next request and after that it vanish.\
good for status messages

```php
 session()->flash('Key','Value');
//there is no ['key'=>'val'] form on flash
```

### reflash:
makes flashed key available on the next-er request
```php
session()->reflash()
```

### keep:
makes flashed key Eternal!
```php
session()->keep(['Key']);
```