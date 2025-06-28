# TODO

<details>
<summary>Parsing configuration file and setting configuration values for different contexts</summary>

Unlike NGINX, there is no `http` context for Webserv. `server` directives must be in the "global" context.

* Global context:
  * At least one server block is mandatory
  * Allowed directives inside global context: server (required), root, client_max_body_size, autoindex, error_page, index
* `server` context
  * The first server block defined for a given host:port combination becomes the default server for that host:port
  * If multiple servers have the same server_name, allow it but warn that they will be considered one server
  * Allowed directives inside server context:

| directive            | mult allowed | dups allowed | optional | default             | num args                           |
| -------------------- | ------------ | ------------ | -------- | ------------------- | ---------------------------------- |
| listen               | yes          | no           | yes      | INADDR_ANY:http     | 1                                  |
| server_name          | yes          | no           | yes      | ""                  | no limit                           |
| root                 | no           | no           | yes      | inherited or "html" | 1                                  |
| index                | yes          | yes          | yes      | index.html          | no limit                           |
| error_page           | yes          | yes          | yes      | inherited or none   | no limit (at least 2, last is URI) |
| location             | yes          | no           | yes      | / {}                | block (see below)                  |
| autoindex            | no           | no           | yes      | inherited or off    | 1 (on/off)                         |
| client_max_body_size | no           | no           | yes      | inherited or 1m     | 1                                  |
| cgi_handler          | yes          | no           | yes      | -                   | 2 (ext and interpreter)            |

* `location` context
  * Allowed directives inside location context:

| directive            | mult allowed | dups allowed | optional | default                 | num args                |
| -------------------- | ------------ | ------------ | -------- | ----------------------- | ----------------------- |
| root                 | no           | no           | yes      | inherited or "html"     | 1                       |
| autoindex            | no           | no           | yes      | inheritied or off       | 1 (on/off)              |
| client_max_body_size | no           | no           | yes      | inherited or 1m         | 1                       |
| index                | yes          | yes          | yes      | inherited or index.html | no limit                |
| cgi_handler          | yes          | no           | yes      | inherited or none       | 2 (ext and interpreter) |
| limit_except         | no           | no           | yes      | GET POST DELETE         | no limit                |
| upload_store         | no           | no           | yes      | -                       | 1                       |
| return               | no           | no           | yes      | -                       | 1 or 2 (code URL)       |

</details>

<details>
<summary>Parsing request messages and generating response messages</summary>

* Follow [Anatomy of an HTTP message](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages#anatomy_of_an_http_message).
* Keep in mind things like case (in)sensitivity (e.g., header name is **case-insensitive**) and that line separator is CRLF.
</details>
