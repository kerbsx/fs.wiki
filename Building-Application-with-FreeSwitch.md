There are 3 ways you can build application with Freeswitch:-

* Implementing freeswitch module - using C.
* Use mod_xxx - mod_lua, mod_python, mod_perl etc.
  - mod_lua seem to be better supported in freeswitch.
* ESL - Event Socket Layer - this allow you to use any programming language as long as you can write program that connect to tcp port (inbound socket) or listen for incoming tcp connection (outbound socket).

Here we will use ESL to build freeswitch application.

## ESL Basic
For inbound socket, you just need to connect to freeswitch esl port (default 8021). Freeswitch use simple text protocol to send/receive data over the socket connection. This mean you can even use telnet to test the inbound socket:-

telnet 127.0.0.1 8021

You'll get a telnet prompt:-

```
Trying 127.0.0.1...
Connected to 127.0.0.1.
Escape character is '^]'.
Content-Type: auth/request
```

Above, we can see freeswitch asking for authentication. We can send the auth using `auth` command:-

```
auth OV8PWDbiNM
```
Type enter to send back the command freeswitch and it will reply:-

```
Content-Type: command/reply
Reply-Text: +OK accepted
```
For now we're not receiving any data from freeswitch yet. We have to tell it what kind of `event` we want to receive:-

```
event plain all
```

```
Content-Type: command/reply
Reply-Text: +OK event listener enabled plain
```