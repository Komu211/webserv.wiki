# TODO

<details>
<summary>(Done)Parsing configuration file and setting configuration values for different contexts</summary>

Unlike NGINX, there is no `http` context for Webserv. `server` directives must be in the "global" context.

* Global context:
  * At least one server block is mandatory
  * Allowed directives inside global context: server (required), root, client_max_body_size, autoindex, error_page, index
* `server` context
  * The first server block defined for a given host:port combination becomes the default server for that host:port
  * If multiple servers have the same server_name, allow it but warn that they will be considered one server
  * Allowed directives inside server context:

| directive            | multiple allowed | duplicates allowed | optional | default             | num args                           |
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

| directive            | multiple allowed | duplicates allowed | optional | default                 | num args                |
| -------------------- | ------------ | ------------ | -------- | ----------------------- | ----------------------- |
| root                 | no           | no           | yes      | inherited or "html"     | 1                       |
| autoindex            | no           | no           | yes      | inheritied or off       | 1 (on/off)              |
| client_max_body_size | no           | no           | yes      | inherited or 1m         | 1                       |
| index                | yes          | yes          | yes      | inherited or index.html | no limit                |
| cgi_handler          | yes          | no           | yes      | inherited or none       | 2 (ext and interpreter) |
| limit_except         | no           | no           | yes      | GET POST DELETE         | no limit                |
| upload_store         | no           | no           | yes      | ./uploads               | 1                       |
| return               | no           | no           | yes      | -                       | 1 or 2 (code URL)       |

</details>

## HTTP messages

<details>
<summary>Info (click to expand)</summary>

* Should follow HTTP/1.1 syntax (use NGINX for comparison and benchmark)
* Follow [Anatomy of an HTTP message](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages#anatomy_of_an_http_message).
* Keep in mind things like case (in)sensitivity (e.g., header name is **case-insensitive**) and that line separator is CRLF.

### Parsing of incoming request messages
* We need to at least respond appropriately to requests with GET, POST, and DELETE methods
* We can define an appropriate response if some other method is requested

### Incoming request routing logic
* Determine which request refers to which `ServerConfig`. If no `ServerConfig` matches, use the default (first one) for that host:port/fd.
* Map currently active client fds to `server_name`s. It is valid for two or more `ServerConfig`s to have the same server name, as long as they are listening on different `host:port`. If they are listening on the same `host:port` and have the same server name, we just match the first `ServerConfig` and ignore the rest.
* Request routing also has to consider `LocationConfig`, which defines rules depending on the URI requested within each `ServerConfig`.


### Generating response messages
* Based on what the request asks for and the global/server/location config that applies, generate a corresponding response to send back to the client.
* This mostly involves sending back file contents (HTML) but we need to also handle client uploads and CGI.
* Upload storage location can be defined in the configuration file (default is `./uploads`).

</details>

### Current status

* Handling of GET requests is more or less done.
* Handling of POST and DELETE requests needs to be implemented.
  * First thing to check in handling of each of these methods (just like GET) is that these methods are allowed in the current context: `_effective_config->getLimitExcept()` set empty means all methods are allowed. If it's not empty, only the method names in the set are allowed (they are lowercase strings).
  * Second thing to ensure (just like GET) that if the requested URI is marked for redirection (`_effective_config->getReturn().first != -1`), the request cannot proceed and must be redirected similar to GET.
  * Ensure that body size of POST request (i.e., uploads in our case) is not greater than `client_max_body_size` set in the `_effective_config`.
  * For uploads, don't load entire body into memory - stream directly to disk.
  * `HTTPRequest::getMIMEtype` function will definitely come in handy.
  * Sanitize filename so that the user cannot e.g. send `filename="../../../etc/passwd"` (path traversal attack). Sanitization logic should at a minimum strip all directory information (slashes, backslashes, `..`, etc.), keeping only the base filename. 

## CGI

* This will require creating child processes to execute the requested file type
* Config file can have the `cgi_handler`directive (to be implemented) that will specify the extension and path to interpreter, e.g., `cgi_handler .php /usr/bin/php-cgi;` or `cgi_handler .py /usr/bin/python3;`
* Then our program will create a child process to execute the files with the interpreter
* (still need to better figure out how this part works)
