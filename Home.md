Welcome to the learnings wiki!

# learnings

## AWS CLI ##

```
$ aws ec2 describe-instances --filters "Name=tag:Name,Values=blah"
$ aws ec2 start-instances --instance-ids i-0a032e...
```

## Boolean Logic ##

XNOR = equality on booleans :)

## curl ##

Options you actually use:

* `-s`
* `-v`
* `-i` - output response headers
* `-I` - HEAD
* `-H` - request header line
* `-X` - method (e.g. POST)
* `-d` - POST data
* `--cookie` (`-b`) - either `key=value` or filename
* `--noproxy host1,...`

## Docker ##

Rm dangling images:

`$ docker images -q -f dangling=true | xargs docker rmi`

## fail2ban ##

### Unban IP ###

Get rules:

`$ iptables -L -n`

* `-L` - list
* `-n` - IPs, not DNS names

Get jails:

`$ fail2ban-client status`

Unban:

`$ fail2ban-client set <JAIL NAME> unbanip <IP>`

Ignore IP:

`$ fail2ban-client set <JAIL NAME> addignoreip <IP>`

## HTML ##

Scripts with `defer` are executed in document order.

## MySQL ##

Date funcs:

* `FROM_UNIXTIME(timestamp)` - date from UNIX timestamp
* `DATE_FORMAT(date, '%d/%m/%Y)`

## nginx Optimisation

Max concurrent requests is a function of `worker_connections` - a connection is required for e.g. each client, and each connection with proxied server.

```
events {
  worker_connections 2048;
}
```

System open file descriptors limit must well exceed this: each connection plus each open e.g. static resource needs an open file:

```
worker_rlimit_nofile 8192;
```

Note this lives in *main* (top-level) context (can't define in nginx/conf.d/... files).

SE Linux boolean reqd to support `worker_rlimit_nofile`:

```
setsebool -P httpd_setrlimit 1
```
## Node ##

`nodemon` is a great tool for adding watches to npm scripts:

* `-w` is working directory to watch
* `-e` is file extension to watch for and is *required* (at least in 1.14.11 on Ubuntu) for it to work
* `-x` is command to execute on fs change

## sed / grep  ##

Definitely use single quotes. *Basic* (BRE) expressions by default.

* `(`, `{`; (not technically POSIX BRE) `?`, `+` *need to be escaped*
* `.`, `*`, `[` *don't*

*Extended* (ERE) expressions are saner:

* `grep -E`
* `sed -r`
* character classes like `\s`
* don't escape `(`, `{`, `?`, `+` any more

## Spring Boot Actuator ##

* `GET /loggers/me.hdpe.logger` - `{"configuredLevel":null,"effectiveLevel":"INFO"}`
* `POST /loggers/me.hdpe.logger` `{"configuredLevel":"TRACE"}`

## Spring MVC ##

To 'globally' synchronise web requests on the HTTP session, use `RequestMappingHandlerAdapter.synchronizeOnSession` - available in Spring Boot via a `WebMvcRegistrationsAdapter`.

## Thymeleaf ##

Loop iteration status: `th:each="task, status : ${foo.tasks}"`; can then get `status.index` and `status.size`.

## UNIX Utilities ##

### Distribution version files ###

* `/etc/lsb-release` - Ubuntu
* `/etc/debian_version`?

### Misc ###

* `lscpu` / `free`
* `rsync`
   * a trailing slash on src *prevents* creating the directory named with that last path component on dest (unless src is `.`)
* `sar` - system monitoring
* `shutdown -h now` / `shutdown -r now` (halt / restart)
