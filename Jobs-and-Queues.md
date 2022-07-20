## Jobs and Queues:
### Make Job:
```bash
php artisan make:job JobName
```

### Job Types (Drivers):
it could be **sync** for running imidiately (in RAM), or save in **database**, or any kind of 3rd party utilities like redis...
#### Tips for database driver:
```bash
php artisan job:work --queue=default
```

### Dispatching (add to queue):
first of all **use App\Jobs\JobName**
```php
JobName::dispatch($params)->onQueue('QueueName')->delay(now()->addSeconds(20));
```
this will add our job on 'QueueName' and run it after 20 seconds.
#### Dispatching Imediately:
```php
JobName::dispatchNow($params);
```
Note: in dispatchNow onQueue() is'nt Available because dispatchNow runs the job imediately (without any queue or delay, ...).