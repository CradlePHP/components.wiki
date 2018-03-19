Rest makes it easier to call external APIs following a magical style like `cradlephp/storm`

### Usage

```
use Cradle\Curl\Rest;

Rest::i('http://foobar.com')
    ->friends()
    ->setUserAgent('Mozilla')
    ->setRequestFormat('query')
    ->setResponseFormat('json')
    ->addHeader('Expect')
    ->addQuery('foo', 'bar')
    ->setBar('zoo')
    ->getCommentsLike(1, 2);
```

This will translate to

```
Expect

POST http://foobar.com/friends/comments/like/1/2?foo=bar

bar=zoo
```

In terms of actions like `createCommentsLike`, `create` can be substituted with any of the following.

 - get - GET
 - create - POST
 - post - POST
 - update - PUT
 - put - PUT
 - remove - DELETE
 - delete - DELETE