The only changes that I have made to stock php in in:  
/etc/php/7.3/fpm/pool.d/www.conf
```
listen.backlog = 65535
```

and I'm not certain is has any effect, since I use sockets.