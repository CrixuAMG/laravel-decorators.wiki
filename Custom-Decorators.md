## Custom Decorators
Within a custom decorator (`php artisan make:decorator`) you can put any code you want to execute before or after the nested decorators.
For example:  
* Firing off events/emails/notifications
* Security checks

Just make sure any custom decorator extends `CrixuAMG\Decorators\AbstractDecorator`, that allows you to easily implement logic for the basic REST routes.
Within any method, just call `$this->next-><METHOD_NAME>(ARGUMENTS)`.