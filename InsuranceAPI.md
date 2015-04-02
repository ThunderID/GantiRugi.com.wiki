# GET /insurance/search
Parameters:
```php
   q : query for insurance name
   skip: offset
   take: number of rows
```
Returns: Jsend
```php
   {
      status: 'success|fail',
      data: { 
               insurance: { query_results },
               count: total_data,
            }
   }
```