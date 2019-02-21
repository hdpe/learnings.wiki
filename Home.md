## AWS CLI ##

```sh
$ aws ec2 describe-instances --filters "Name=tag:Name,Values=blah"
$ aws ec2 start-instances --instance-ids i-0a032e...
$ aws ec2 describe-instances --filter "Name=tag:Name,Values=blah" \
  --query 'Reservations[0].Instances[0].InstanceId' \
  --output text | xargs aws ec2 stop-instances --instance-ids
```

Query paths have no leading `.` unlike jq.

## BASH

Return value of previous command: `$?` (e.g. `if [ $? -eq 0 ]; then...`) - though usually can just test command directly to implicitly test return value.

### Conditionals

* `-z` *z*ero-length string
* `-n` *n*on-zero-length string

### Functions

Seem to return status of last command or function.

### Heredocs

```sh
<<EOF
blah
EOF
```

Generally better to quote limit string (`<<'EOF'`) to prevent requiring escaping in the doc.

Note this is a redirection of stdin, *not* an equivalent of a quoted string, i.e:

```sh
ssh host.com sh <<'EOF'
uname -a
EOF
```

**NOT**

```sh
ssh host.com <<'EOF' # ffs
uname -a             # don't
EOF                  # do
                     # this
```

`<<<` is for "here strings" e.g. 

```sh
read var1 var2 <<< 'value1 value2'
```

- couldn't do this with echo and a pipe, as the `read` would then take place in a subshell.

### History

`HISTCONTROL=ignoreboth` (= `ignorespace` & `ignoredups`) - weirdly not default in OS X

### Parameter Expansions

`:` is no-op command - good for evaluating parameter expansions with side effects:

* `${VAR:?}` - display error if unset
* `${VAR:=blah}` - assign default value

### `read`

Always use `read -r` (don't allow \ to escape chars in input).

* `read x <<< $(echo x) ("here string")
* `read y < <(echo y) ("process substitution")

### Bashisms

* Arrays
* Useful `read` params like `-d`
* Here strings (`<<<`)

## Boolean Logic ##

XNOR = equality on booleans :)

## curl ##

Options you actually use:

* `-s`
* `-v`
* `-f` - fail - return non-zero exit code on non-2** response status
* `-k` - tolerate non-trusted certs
* `-g` - turn off weird globbing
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

### Dockerfile ###

* `COPY` copies the *contents* of any src directories - not the directory itself...

### CLI ###

* `ps` filters (`--filter`):
   * `ancestor=xxx` - image, image:tag...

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

## Git ##

Search whole repo history:

`git grep <regexp> $(git rev-list --all)`

## HTML ##

Scripts with `defer` are executed in document order.

## jq

* Paths start with `.`
* `.prop[]` - all items in array
* `.prop | length` - length of array (or str, or obj...)
* `// empty` - "alternative operator" - for defaults; here null (or false) to empty, which may be more appropriate for scripting

## Markdown ##

GitHub: Linguist determines [available languages](https://github.com/github/linguist/blob/master/lib/linguist/languages.yml) for code blocks:

* `ini` is good for `.properties`

## MySQL ##

Date funcs:

* `FROM_UNIXTIME(timestamp)` - date from UNIX timestamp
* `DATE_FORMAT(date, '%d/%m/%Y)`

Need to omit whitespace after `-p` if used -- presumably otherwise the password is assumed to be the db name...

Password env var: `MYSQL_PWD` -- don't specify `-p` -- also not recommended obvs, but useful on occasion.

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

## SSH ##

Jump proxying:

```
Host hostname
  ProxyJump jumphost
```

## systemd ##

Purge excessive `/var/log/journal`, e.g.:

```
$ journalctl --vacuum-size=50M
```

## Thymeleaf ##

Loop iteration status: `th:each="task, status : ${foo.tasks}"`; can then get `status.index` and `status.size`.

## UNIX Utilities ##

### Distribution version files ###

* `/etc/lsb-release` - Ubuntu
* `/etc/debian_version`?
* `/etc/redhat-release`

### Misc ###

* `host -a hdpe.me` - DNS record lookup - `-a` = any - (for exact DNS hostname - so won't find www. or dmarc/dkim TXT records this way...)
* `less -r` (= `--raw-control-chars` -- colour!), `-X` (don't clear screen after exit)
* `lscpu` / `free`
* `nc -n` - no DNS lookups, `-z` - test connection without send
* `paste -sd ','` - join lines
* `rsync`
   * a trailing slash on src *prevents* creating the directory named with that last path component on dest (unless src is `.`)
* `sar` - system monitoring
* `shutdown -h now` / `shutdown -r now` (halt / restart)

### Package Managers

#### yum

* `yum list installed BlahPackage`

## vi

* `"+y` - selection to OS X clipboard
* `%s/blah/blah/gc` - `%` is *range*
** search `\r` for newlines
* `g/^$/d` - do `d` for lines matching

~/.vimrc settings

* `autocmd Filetype yaml setlocal ts=2 sw=2 expandtab`
* `filetype indent plugin on`
