### Benchmark of [hey](https://github.com/rakyll/hey) default setting.

Run hello example
* Code: https://github.com/syumai/workers/tree/v0.2.1/examples/hello
* URL: https://hello.syumai.workers.dev/

```
~  hey https://hello.syumai.workers.dev/

Summary:
  Total:	0.2415 secs
  Slowest:	0.1540 secs
  Fastest:	0.0142 secs
  Average:	0.0464 secs
  Requests/sec:	828.0532


Response time histogram:
  0.014 [1]	|■
  0.028 [72]	|■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.042 [68]	|■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■
  0.056 [7]	|■■■■
  0.070 [3]	|■■
  0.084 [8]	|■■■■
  0.098 [17]	|■■■■■■■■■
  0.112 [8]	|■■■■
  0.126 [14]	|■■■■■■■■
  0.140 [0]	|
  0.154 [2]	|■


Latency distribution:
  10% in 0.0179 secs
  25% in 0.0243 secs
  50% in 0.0314 secs
  75% in 0.0666 secs
  90% in 0.1085 secs
  95% in 0.1142 secs
  99% in 0.1539 secs

Details (average, fastest, slowest):
  DNS+dialup:	0.0125 secs, 0.0142 secs, 0.1540 secs
  DNS-lookup:	0.0004 secs, 0.0000 secs, 0.0025 secs
  req write:	0.0000 secs, 0.0000 secs, 0.0004 secs
  resp wait:	0.0297 secs, 0.0142 secs, 0.0947 secs
  resp read:	0.0020 secs, 0.0000 secs, 0.0213 secs

Status code distribution:
  [200]	200 responses
```
