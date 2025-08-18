# TODO

## Overall before finalizing

* Stress test the server with [Siege](https://github.com/JoeDog/siege), etc.
* Ensure no fds are leaking (`valgrind --track-fds=yes`), and no memory is leaking
* Ensure no forbidden functions are used
* Remove unnecessary print statements during the server operation
* Search for any comments with "TODO" or "// !"
* Test whether internal redirections are working as expected, also if their are coming from CGI

## To discuss

* The subject says that using `fcntl()` is allowed (only on macOS), but "only with the following flags `F_SETFL`, `O_NONBLOCK` and, `FD_CLOEXEC`. Any other flag is forbidden."
  * **But we are using `F_GETFL`, in `Socket.cpp`, `utils.cpp`, and `CGISubprocess.cpp`.**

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

### Todo

* GET:
  * (Done)Parse/remove query string before determining file/directory to serve
  * (Done?)Sanitize file names and paths

### Current status

* Handling of GET requests is more or less done.
* Handling of POST and DELETE requests needs to be implemented.
  * First thing to check in handling of each of these methods (just like GET) is that these methods are allowed in the current context: `_effective_config->getLimitExcept()` set empty means all methods are allowed. If it's not empty, only the method names in the set are allowed (they are lowercase strings).
  * Second thing to ensure (just like GET) that if the requested URI is marked for redirection (`_effective_config->getReturn().first != -1`), the request cannot proceed and must be redirected similar to GET.
  * Ensure that body size of POST request (i.e., uploads in our case) is not greater than `client_max_body_size` set in the `_effective_config`.
  * For uploads, don't load entire body into memory - stream directly to disk.
  * `HTTPRequest::getMIMEtype` function will definitely come in handy.
  * Sanitize filename so that the user cannot e.g. send `filename="../../../etc/passwd"` (path traversal attack). Sanitization logic should at a minimum strip all directory information (slashes, backslashes, `..`, etc.), keeping only the base filename. 

<details>
<summary>Relevant quotes from RFC (click to expand)</summary>

[7.2.1](https://datatracker.ietf.org/doc/html/rfc2616#section-7.2.1) Type

>   When an entity-body is included with a message, the data type of that
>   body is determined via the header fields Content-Type and Content-
>   Encoding. These define a two-layer, ordered encoding model:
>
>       entity-body := Content-Encoding( Content-Type( data ) )
>
>   Content-Type specifies the media type of the underlying data.
>   Content-Encoding may be used to indicate any additional content
>   codings applied to the data, usually for the purpose of data
>   compression, that are a property of the requested resource. There is
>   no default encoding.
>
>   Any HTTP/1.1 message containing an entity-body SHOULD include a
>   Content-Type header field defining the media type of that body. If
>   and only if the media type is not given by a Content-Type field, the
>   recipient MAY attempt to guess the media type via inspection of its
>   content and/or the name extension(s) of the URI used to identify the
>   resource. If the media type remains unknown, the recipient SHOULD
>   treat it as type "application/octet-stream".

Also see [Form-based File Upload in HTML](https://datatracker.ietf.org/doc/html/rfc1867) and [Returning Values from Forms: multipart/form-data](https://datatracker.ietf.org/doc/html/rfc7578).

</details>

## CGI

<details>
<summary>Info (click to expand)</summary>

Config file allows the `cgi_handler` directive that specifies the extension and path to interpreter, e.g., `cgi_handler .php /usr/bin/php-cgi;` or `cgi_handler .py /usr/bin/python3;`. No `cgi_handler` directive means server will not execute any CGI.

When CGI is enabled, the server does this:

1.  **Receives a request** for a resource it knows is a CGI script (e.g., `/scripts/hello.py`).
2.  **Prepares an environment** for the script, packing all the request details (method, headers, query string, etc.) into environment variables.
3.  **Executes the script** using the configured interpreter (e.g., `/usr/bin/python3`).
4.  **Pipes the request body** (if any, like from a POST) to the script's standard input (`stdin`).
5.  **Reads the script's standard output** (`stdout`). This output contains the response headers and body that the server should send back to the client.
6.  **Waits for the script to terminate** and cleans up.

</details>

### Todo
* For handling of POST, DELETE, and ERROR requests, implement **non-blocking read/writes** and **CGI** (similar to GET)
  * Also complete their `continuePrevious` function like GET
  * If query parsing is needed, `splitUriIntoPathAndQuery` is available in utils
* For POST:
  * For uploads, our code is currently saving the entire request body as file contents, which is the wrong default behavior.
  * Saving to file directly should only be done if the `Content-Type` is `application/octet-stream` (non very common).
  * The most common `Content-Type` for POST requests is `multipart/form-data` which has a special format that needs to be parsed, to get file data, file name, description, etc.
  * Also, unlike GET, the URI represents an **endpoint that will process the data client is sending**. `POST /submit-form HTTP/1.1` doesn't mean there's a file or directory named `submit-form`. It means there is a piece of logic on the server, associated with the `/submit-form` path, that knows what to do with the incoming form data.
    * POST requests should only be allowed for certain URIs. Currently, our server is accepting on any URI.
* For DELETE:
  * The URI represent the path to resource that needs to be deleted.
  * We can for example allow deleting only for files that are in the directory set as `upload_store`.
  * So `DELETE /uploads/photo123.jpg HTTP/1.1` is a valid request (if the file exists), but `DELETE / HTTP/1.1` or `DELETE /uploads HTTP/1.1` should get error.

### Current status

* CGI for GET is now complete.
* It uses non-blocking reads and writes.
* Similar logic can be used for POST, DELETE, and ERROR requests.
* A python script `hello.py` has been included in the the demo website and can be tested in the browser.
