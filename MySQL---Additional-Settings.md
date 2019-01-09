These are some of the settings that I add to my mysql.cnf file:

```
innodb_lru_scan_depth = 256
innodb_buffer_pool_instances = 4
innodb_buffer_pool_size = 4G
innodb_read_io_threads = 64
innodb_write_io_threads = 64
innodb_flush_method = O_DIRECT
innodb_doublewrite = 0
innodb_support_xa = 0 
innodb_checksums = 0
innodb_tmpdir = /dev/shm
tmpdir = /dev/shm/
```