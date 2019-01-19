The only changes that I have made to stock php in in:  
/etc/php/7.[2|3]/fpm/pool.d/www.conf
```
listen.backlog = 65535 # I'm not certain is has any effect, since I use sockets.
pm = static
pm.max_children = 50
```