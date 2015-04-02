# Users
* POST /users/authenticate
Parameters:
```php
    email: string
    password: string
```
Return Value:
```php
    {
        status: 'success|fail',
        data: { user_data } 
    }
```