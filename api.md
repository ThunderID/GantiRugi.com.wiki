# Users
* POST /users/authenticate
```php
    parameters:
        email: string
        password: string
    return: jsend       
        {
            status: 'success|fail',
            data: { user_data } 
        }
```