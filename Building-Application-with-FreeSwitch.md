There are 3 ways you can build application with Freeswitch:-

* Implementing freeswitch module - using C.
* Use mod_xxx - mod_lua, mod_python, mod_perl etc.
  - mod_lua seem to be better supported in freeswitch.
* ESL - Event Socket Layer - this allow you to use any programming language as long as you can write program that connect to tcp port (inbound socket) or listen for incoming tcp connection (outbound socket).