## 测试环境

* MAC OS X 10.7.3
* JDK参数：-Xmx1024m -Xms1024m -Xss1m -XX:NewSize?=256m -XX:MaxNewSize?=256m -XX:PermSize?=64m -XX:MaxPermSize?=64m -XX:+UseConcMarkSweepGC -XX:+UseCompressedOops? -XX:+DisableExplicitGC
* JDK版本: 1.6.0_29
* CPU: Intel Core i5 2.3GHz
* 内存：8G
* 测试工具：Apache ab

## 简单动态页面测试

* 测试参数：10W请求，100并发。

```
 ./ab -k -n100000 -c100 $URL
```

<table>
<tr><th>框架</th><th>吞吐量</th><th>错误率</th></tr>
<tr><td>firefly_1.2</td><td>31412.81/秒</td><td>0%</td></tr>
<tr><td>spring_3.0.5 + tomcat_6.0.26</td><td>12748.44/秒</td><td>0%</td></tr>
</table>

### 测试报告详情

#### firefly_1.2

```
Server Software:        firefly-server/1.0
Server Hostname:        127.0.0.1
Server Port:            6655

Document Path:          /app/index
Document Length:        2714 bytes

Concurrency Level:      100
Time taken for tests:   3.183 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      288414420 bytes
HTML transferred:       271413570 bytes
Requests per second:    31412.81 [#/sec] (mean)
Time per request:       3.183 [ms] (mean)
Time per request:       0.032 [ms] (mean, across all concurrent requests)
Transfer rate:          88475.65 [Kbytes/sec] received
```

#### spring_3.0.5 + tomcat_6.0.26

```
Server Software:        Apache-Coyote/1.1
Server Hostname:        127.0.0.1
Server Port:            7777

Document Path:          /mvc-basic/account/index2
Document Length:        2756 bytes

Concurrency Level:      100
Time taken for tests:   7.844 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      302439058 bytes
HTML transferred:       275726776 bytes
Requests per second:    12748.44 [#/sec] (mean)
Time per request:       7.844 [ms] (mean)
Time per request:       0.078 [ms] (mean, across all concurrent requests)
Transfer rate:          37652.59 [Kbytes/sec] received
```

## 简单静态页面测试

* 测试参数：10W请求，100并发。

```
 ./ab -k -n100000 -c100 $URL
```

<table>
<tr><th>框架</th><th>吞吐量</th><th>错误率</th></tr>
<tr><td>firefly_1.2</td><td>16564.66/秒</td><td>0%</td></tr>
</table>

### 测试报告详情

#### firefly_1.2

```
Server Software:        firefly-server/1.0
Server Hostname:        127.0.0.1
Server Port:            6655

Document Path:          /index.html
Document Length:        90 bytes

Concurrency Level:      100
Time taken for tests:   6.037 seconds
Complete requests:      100000
Failed requests:        0
Write errors:           0
Keep-Alive requests:    100000
Total transferred:      25803096 bytes
HTML transferred:       9001080 bytes
Requests per second:    16564.66 [#/sec] (mean)
Time per request:       6.037 [ms] (mean)
Time per request:       0.060 [ms] (mean, across all concurrent requests)
Transfer rate:          4174.02 [Kbytes/sec] received
```
