# CoffeeScript Support

SilkJS now fully supports CoffeeScript as an alternative to or companion to JavaScript for server-side applications.

The include() (see lib/include.js) and require() (see lib/require.js) functions now look for files ending with .js or .coffee.  If .coffee extension is present, the file is loaded and compiled into JavaScript, then executed in the global context.

## Use Cases

main.js:
```javascript
include('lib/include.js');
include('lib/require.js');
```

coffee/main.coffee:
```coffeescript
include 'MyClass.coffee'
include 'main_action.coffee'
```

coffee/myClass.coffee:
```coffeescript
class Animal
  constructor: (@name) ->

  move: (meters) ->
    res.write @name + " moved #{meters}m.\n"

class Snake extends Animal
  move: ->
    res.write "Slithering...\n"
    super 5

class Horse extends Animal
  move: ->
    res.write "Galloping...\n"
    super 45
```

coffee/main_action.coffee
```coffeescript
global.main_action = () ->
    res.write '<pre>'
    sam = new Snake "Sammy the Python"
    tom = new Horse "Tommy the Palomino"

    sam.move()
    tom.move()
    res.stop()
```

From the SilkJS top directory:

./silkjs httpd/main.js coffee/main.coffee

Point your browser at http://localhost:9090/

```Slithering...
Sammy the Python moved 5m.
Galloping...
Tommy the Palomino moved 45m.
```

# It's FAST!

```
$ ab -t 30 -c 100 -k http://localhost:9090/

This is ApacheBench, Version 2.3 <$Revision: 655654 $>
Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
Licensed to The Apache Software Foundation, http://www.apache.org/

Benchmarking localhost (be patient)
Completed 5000 requests
Completed 10000 requests
Completed 15000 requests
Completed 20000 requests
Completed 25000 requests
Completed 30000 requests
Completed 35000 requests
Completed 40000 requests
Completed 45000 requests
Completed 50000 requests
Finished 50000 requests


Server Software:        SILK
Server Hostname:        localhost
Server Port:            9090

Document Path:          /
Document Length:        89 bytes

Concurrency Level:      100
Time taken for tests:   1.154 seconds
Complete requests:      50000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    50000
Total transferred:      13650000 bytes
HTML transferred:       4450000 bytes
Requests per second:    43329.06 [#/sec] (mean)
Time per request:       2.308 [ms] (mean)
Time per request:       0.023 [ms] (mean, across all concurrent requests)
Transfer rate:          11551.59 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        0    0   0.1      0       3
Processing:     0    1   1.2      1      44
Waiting:        0    1   1.2      1      44
Total:          0    1   1.3      1      44

Percentage of the requests served within a certain time (ms)
  50%      1
  66%      1
  75%      1
  80%      1
  90%      2
  95%      3
  98%      5
  99%      6
 100%     44 (longest request)
```
