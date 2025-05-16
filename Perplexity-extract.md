<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" class="logo" width="120"/>

# Summarize everything important that I need to know to implement my own webserver which I have never done before

https://datatracker.ietf.org/doc/html/rfc2616

Implementing your own web server involves understanding the Hypertext Transfer Protocol (HTTP), particularly version 1.1 as detailed in RFC 2616. This document, while an older specification (later updated by RFC 7230-7235 and subsequently RFC 9110, RFC 9112 for HTTP/1.1), provides foundational knowledge[^1]. Here's a summary of key aspects from RFC 2616 to guide your implementation:

## Core Principles of HTTP/1.1

HTTP is an application-level protocol designed for distributed, collaborative, hypermedia information systems[^1]. It functions as a generic, stateless, request/response protocol[^1].

* **Request-Response Model**: A client (e.g., a web browser) sends a request message to a server. The server processes the request and returns a response message[^1].
* **Statelessness**: Each request from a client to a server is treated independently. The server does not retain information about previous requests from the same client by default[^1].


## Essential Terminology

Understanding these terms is crucial for grasping HTTP concepts:

* **Client**: A program that establishes connections to send HTTP requests (e.g., browsers, spiders)[^1].
* **Server**: An application program that accepts connections to service requests by sending back HTTP responses[^1].
* **Origin Server**: The server on which a given resource resides or is to be created[^1].
* **Resource**: A network data object or service identified by a URI. Resources can be static files (like HTML pages, images) or dynamically generated content[^1].
* **URI (Uniform Resource Identifier)**: A formatted string that identifies a resource, either by location (URL) or name (URN)[^1].
* **Connection**: A transport layer virtual circuit established between two programs for communication, typically over TCP/IP[^1].
* **Entity**: The information transferred as the payload of a request or response, consisting of entity-header fields and an entity-body[^1].


## HTTP Message Structure

HTTP messages, whether requests or responses, share a common structure:

1. **Start-Line**: The first line of a message.
    * For requests: `Request-Line`[^1].
    * For responses: `Status-Line`[^1].
2. **Message Headers**: Zero or more header fields, each on a new line, in `field-name: field-value` format. Field names are case-insensitive[^1].
3. **Empty Line**: A single CRLF (Carriage Return Line Feed) sequence, indicating the end of the header fields[^1].
4. **Message Body (Optional)**: The payload of the message, if any (e.g., HTML content, form data)[^1].

All protocol elements, except the entity-body, use CRLF as the end-of-line marker[^1].

## Building a Request Handler

When your server receives a connection, it needs to parse the incoming HTTP request.

**Parsing the Request-Line**
The Request-Line has three parts, separated by spaces (SP): `Method SP Request-URI SP HTTP-Version CRLF`[^1].

* **Method**: Indicates the action to be performed on the resource (e.g., `GET`, `POST`, `HEAD`). Methods are case-sensitive. All general-purpose servers MUST support `GET` and `HEAD` methods[^1].
* **Request-URI**: Identifies the resource. It can be:
    * An absolute URI (e.g., `http://www.example.com/path`) - required when the request is to a proxy[^1].
    * An absolute path (`abs_path`, e.g., `/path/to/resource.html`) - the most common form for requests to an origin server. If the path is empty, it MUST be `/` (the server root)[^1].
    * An asterisk (`*`) - for server-wide requests like `OPTIONS *`[^1].
    * An authority (e.g., `www.example.com:80`) - used only by the `CONNECT` method[^1].
* **HTTP-Version**: Specifies the version of HTTP being used by the client (e.g., `HTTP/1.1`)[^1]. Your server should be at least conditionally compliant with this specification if it uses `HTTP/1.1`[^1].

**Handling Request Headers**
Request headers provide additional information about the request or the client.

* **`Host` Header (Section 14.23)**: This header is mandatory in all HTTP/1.1 requests. It specifies the domain name of the server (and optionally the port number) and is crucial for servers hosting multiple websites on a single IP address (virtual hosting)[^1]. If a request lacks a Host header, an HTTP/1.1 server MUST respond with a 400 (Bad Request) status code[^1]. The server uses the `Host` header and the `Request-URI` to identify the exact resource[^1].

**Processing Request Methods**
Your server must implement logic for different HTTP methods.

* **`GET` (Section 9.3)**: Retrieves the information identified by the Request-URI. This usually means sending back the content of a file or the output of a script[^1].
* **`HEAD` (Section 9.4)**: Identical to `GET`, but the server MUST NOT return a message-body in the response. It's used to get metainformation (headers) about a resource without transferring the content itself[^1].
* **`POST` (Section 9.5)**: Used to request that the origin server accept the entity enclosed in the request as a new subordinate of the resource identified by the Request-URI. Common uses include submitting form data or uploading files[^1]. The presence of a message-body in a request is signaled by `Content-Length` or `Transfer-Encoding` headers[^1].


## Constructing a Response

After processing the request, the server sends an HTTP response.

**The Status-Line**
The first line of the response: `HTTP-Version SP Status-Code SP Reason-Phrase CRLF`[^1].

* **HTTP-Version**: The HTTP version the server is using (e.g., `HTTP/1.1`)[^1].
* **Status-Code**: A 3-digit integer indicating the result of the request.
    * `1xx` (Informational): Request received, continuing process (e.g., `100 Continue`)[^1].
    * `2xx` (Success): The action was successfully received, understood, and accepted (e.g., `200 OK`, `201 Created`, `204 No Content`)[^1].
    * `3xx` (Redirection): Further action must be taken to complete the request (e.g., `301 Moved Permanently`, `304 Not Modified`)[^1].
    * `4xx` (Client Error): The request contains bad syntax or cannot be fulfilled (e.g., `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`)[^1].
    * `5xx` (Server Error): The server failed to fulfill an apparently valid request (e.g., `500 Internal Server Error`, `501 Not Implemented`, `503 Service Unavailable`)[^1].
* **Reason-Phrase**: A short textual description of the Status-Code (e.g., "OK", "Not Found"). It's for human users; clients are not required to examine it[^1].

**Essential Response Headers**
Response headers provide more information about the response or the server.

* **`Date` (Section 14.18)**: The date and time at which the message was originated. Servers (except clockless ones or in specific error cases) SHOULD include a `Date` header in all responses, formatted according to HTTP-date rules (RFC 1123 preferred)[^1].
* **`Server` (Section 14.38)**: Information about the software used by the origin server to handle the request (e.g., `Server: MyWebServer/1.0`)[^1]. This can be a configurable option for security reasons[^1].
* **`Content-Type` (Section 14.17)**: Specifies the media type of the entity-body (e.g., `text/html; charset=UTF-8`, `image/jpeg`). This is crucial for the client to correctly interpret the response body[^1].
* **`Content-Length` (Section 14.13)**: The size of the entity-body in octets (bytes). For responses, this header is required if a message-body is present and its length is known, unless `Transfer-Encoding: chunked` is used[^1]. Responses to `HEAD` requests and `1xx`, `204`, `304` responses MUST NOT include a message-body[^1].


## Managing Connections

* **TCP/IP and Port**: HTTP usually takes place over TCP/IP connections. The default port for HTTP is TCP 80[^1]. Your server will need to listen for incoming TCP connections on a specific port.
* **Persistent Connections (Section 8.1)**: HTTP/1.1 allows connections to be reused for multiple request/response exchanges (persistent connections), reducing latency. By default, connections are persistent unless a `Connection: close` header is sent[^1]. Servers should be prepared to handle multiple requests on a single connection.


## Handling Data

**Media Types and Character Sets**

* **Media Types (Section 3.7)**: Indicated by the `Content-Type` header, e.g., `text/html`, `application/json`. These define the format of the data[^1].
* **Character Sets (Section 3.4)**: For text media types, the `charset` parameter of the `Content-Type` header specifies the character encoding (e.g., `UTF-8`). If not specified for `text/*` types, the default is `ISO-8859-1`[^1]. HTTP applications MUST accept CRLF, bare CR, and bare LF as line breaks in received text media[^1].

**Content and Transfer Codings**

* **Content Codings (Section 3.5)**: Transformations applied to the entity itself, typically for compression (e.g., `gzip`, `deflate`). Indicated by the `Content-Encoding` header[^1].
* **Transfer Codings (Section 3.6)**: Transformations applied to the message-body for safe and proper transfer through the network. The most important is `chunked`[^1].
    * **`Chunked` Transfer Coding (Section 3.6.1)**: Allows the server to send the message-body in a series of chunks, each prefixed with its size in hexadecimal. This is useful when the total content length is unknown beforehand (e.g., dynamically generated content). A zero-length chunk signals the end of the body. All HTTP/1.1 applications MUST be able to receive and decode the `chunked` transfer-coding[^1]. If `Transfer-Encoding` is present (and not "identity"), `Content-Length` MUST be ignored[^1].


## Critical Details

* **Date/Time Formats (Section 3.3)**: HTTP/1.1 defines three date formats for compatibility, but servers MUST generate dates in the RFC 1123 format (e.g., `Sun, 06 Nov 1994 08:49:37 GMT`). All HTTP date/time stamps MUST be in GMT (Greenwich Mean Time)[^1].
* **URI Handling and Comparison (Section 3.2)**: Servers MUST be able to handle the URI of any resource they serve. URI comparison should generally be case-sensitive, except for scheme and host components. An empty `abs_path` is equivalent to `/`[^1].


## Security Notes (Section 15)

While implementing, be mindful of security:

* **Server Information**: Revealing specific software versions via the `Server` header can be a security risk[^1].
* **Log Information**: Server logs can contain personal data; handle them responsibly[^1].
* **Input Validation**: Be cautious with data received from clients (e.g., in URIs or POST bodies) to prevent common vulnerabilities (though this is beyond the scope of RFC 2616 itself, it's a practical concern).
* **DNS Spoofing**: Clients (and servers acting as clients) should be cautious about DNS lookups[^1].

Implementing a web server from scratch is a complex task. RFC 2616 provides the HTTP/1.1 protocol specification, which is the foundation for your server's communication logic. Start with basic `GET` requests for static files, and gradually add support for more methods, headers, and features. Thoroughly understanding message parsing and formatting is key.

<div style="text-align: center">⁂</div>

[^1]: https://datatracker.ietf.org/doc/html/rfc2616

[^2]: https://datatracker.ietf.org/doc/html/rfc2616