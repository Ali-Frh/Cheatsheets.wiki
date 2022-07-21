## Sessions:
points: tracking that this request belongs to a user that send us previous one.

### Simple Usage:
#### Adding Data:
```php
session()->put('Key', 'Value');
// or Shortly:
session(['Key' => 'Value']);
```
#### Get:
```php
session()->get('Key');
// or Shortly:
session('Key');
```
