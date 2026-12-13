# A Comprehensive Primer on the HTTP Protocol

## Introduction

HTTP (Hypertext Transfer Protocol) is an application-layer communication
protocol that defines how clients and servers exchange information. It
specifies how clients make requests, how servers respond, and how
information is represented, transmitted, cached, authenticated, and
secured.

Understanding HTTP is foundational for backend development, REST APIs,
webhooks, distributed systems, and troubleshooting.

This primer approaches HTTP from the perspective of a backend developer
and systems engineer.

------------------------------------------------------------------------

# Part 1 --- Understanding HTTP

## 1. What exactly is HTTP?

HTTP is a communication protocol. It is not a programming language, web
server, or framework.

When a browser visits `https://www.example.com`, it acts as an HTTP
client. It sends a request to a server, and the server returns a
response.

The fundamental HTTP exchange is:

1.  A client creates and sends a request.
2.  A server receives and processes the request.
3.  The server sends a response.
4.  The client interprets the response.

Examples of HTTP clients include browsers, mobile applications, Python
scripts using `requests`, JavaScript applications using `fetch()`, and
API tools such as Postman and Insomnia.

Examples of servers include Apache, Nginx, Puma (often used with Rails),
Gunicorn (often used with Python), and Node.js HTTP servers.

Client and server are roles, not necessarily different kinds of
computers. A backend application can be an HTTP client when calling
another API and an HTTP server when receiving requests.

## 2. The client-server architecture

HTTP primarily follows a client-server model:

``` text
HTTP Client                         HTTP Server
(Browser, script, app)              (Web server / application)
       |                                      |
       |---------- HTTP Request ------------>|
       |                                      |
       |<--------- HTTP Response -------------|
       |                                      |
```

A request commonly contains a method, target URL, headers, and sometimes
a body. A response commonly contains a status code, headers, and
sometimes a body.

## 3. HTTP is an application-layer protocol

HTTP belongs to the application layer of the TCP/IP networking model. It
relies on lower layers to transport its information.

  TCP/IP layer     Responsibility                      Examples
  ---------------- ----------------------------------- -----------------
  Application      Defines application communication   HTTP, DNS, SMTP
  Transport        Communication between processes     TCP, UDP
  Internet         Addressing and routing packets      IP
  Network access   Transmission over network media     Ethernet, Wi-Fi

For traditional HTTP/1.1 over HTTPS, a typical sequence is:

1.  DNS resolves the hostname to an IP address.
2.  TCP establishes a connection.
3.  TLS establishes an encrypted session.
4.  HTTP communicates the request and response.

HTTP/3 is different: it uses QUIC over UDP rather than TCP.

HTTP defines application-level communication. It does not define how
electrical, radio, or network signals physically travel between
computers.

## 4. A brief history of HTTP

  ------------------------------------------------------------------------
  Version                               Introduction Important
                                                     characteristics
  --------------------- ---------------------------- ---------------------
  HTTP/0.9                                      1991 Extremely simple
                                                     document retrieval

  HTTP/1.0                                      1996 Headers, status
                                                     codes, multiple
                                                     methods

  HTTP/1.1                                      1997 Persistent
                                                     connections, improved
                                                     caching, Host header

  HTTP/2                                        2015 Binary framing,
                                                     multiplexing, header
                                                     compression

  HTTP/3                                        2022 QUIC transport,
                                                     improved connection
                                                     handling
  ------------------------------------------------------------------------

HTTP/1.1 introduced persistent connections, allowing multiple requests
and responses to use a reused TCP connection.

HTTP/2 introduced binary framing, multiplexing, and header compression.
Multiple HTTP streams can share one TCP connection.

HTTP/3 uses QUIC, a transport protocol over UDP. QUIC incorporates
encryption and connection-management mechanisms and avoids TCP-level
head-of-line blocking between independent HTTP streams.

HTTP/2 and HTTP/3 change how HTTP messages are transported, but the
fundamental semantics of HTTP requests and responses remain largely
consistent.

------------------------------------------------------------------------

# Part 2 --- The Anatomy of HTTP Communication

## 5. Understanding an HTTP request

An HTTP request is a message constructed by a client and transmitted to
a server.

In HTTP/1.1, a request has four principal components:

1.  Request line.
2.  Request headers.
3.  An empty line separating headers from the body.
4.  An optional message body.

### 5.1 The request line

Example:

``` http
GET /api/customers/123 HTTP/1.1
```

The request line contains three elements:

  Element          Value                Purpose
  ---------------- -------------------- ----------------------------------
  Method           GET                  Describes the intended operation
  Request target   /api/customers/123   Identifies the target resource
  HTTP version     HTTP/1.1             Identifies the protocol version

The method describes the intended operation. The request target
identifies the resource or endpoint. The version identifies the HTTP
version being used.

### 5.2 HTTP headers

Headers provide additional information about a request. They consist of
name-value pairs.

``` http
GET /api/customers/123 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer eyJhbGciOi...
User-Agent: MyApplication/1.0
X-Request-ID: 8f4a2d9c
```

  Header          Purpose
  --------------- -----------------------------------------------
  Host            Identifies the target host in HTTP/1.1
  Accept          Specifies acceptable response media types
  Authorization   Provides authentication credentials
  User-Agent      Identifies the client software
  X-Request-ID    An application-defined correlation identifier

Custom headers can communicate application-specific information without
changing HTTP's fundamental semantics.

Header names are case-insensitive. For example, `Content-Type`,
`content-type`, and `CONTENT-TYPE` are equivalent.

### 5.3 The message body

A request can contain a body, generally used to transmit information to
a server.

Example:

``` http
POST /api/customers HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json

{
  "first_name": "William",
  "last_name": "Smith",
  "email": "william@example.com"
}
```

The `Content-Type` header tells the server how to interpret the body.
Headers describe the request and its contents; the body contains the
representation being transmitted.

## 6. Understanding URLs and URIs

URI means Uniform Resource Identifier. URL means Uniform Resource
Locator. A URL is a type of URI: it identifies a resource and provides
information about how to locate it.

Consider:

``` text
https://api.example.com:443/v1/customers/123?active=true#details
```

  Component      Example               Purpose
  -------------- --------------------- --------------------------------
  Scheme         `https`               URL scheme
  Host           `api.example.com`     Server hostname
  Port           `443`                 Destination network port
  Path           `/v1/customers/123`   Resource path
  Query string   `?active=true`        Additional request parameters
  Fragment       `#details`            Client-side resource reference

Common default ports:

  Scheme     Default port
  -------- --------------
  HTTP                 80
  HTTPS               443

A query string can contain parameters such as:

``` text
/api/customers?active=true&limit=20&page=2
```

The fragment is generally interpreted by the client and is not included
in the HTTP request target sent to the server.

## 7. HTTP methods

HTTP methods describe the intended operation being performed against a
resource.

  -----------------------------------------------------------------------
  Method                              Typical purpose
  ----------------------------------- -----------------------------------
  GET                                 Retrieve a resource

  POST                                Submit information, create a
                                      resource, or trigger an operation

  PUT                                 Replace a resource representation

  PATCH                               Apply partial modifications

  DELETE                              Request removal of a resource

  HEAD                                Retrieve response metadata without
                                      response content

  OPTIONS                             Discover communication options
                                      supported by a resource or server

  CONNECT                             Establish a tunnel, commonly
                                      through a proxy

  TRACE                               Request a loop-back of the received
                                      request; often disabled for
                                      security
  -----------------------------------------------------------------------

Examples:

``` http
GET /api/customers/123
POST /api/customers
PUT /api/customers/123
PATCH /api/customers/123
DELETE /api/customers/123
```

### 7.1 Safe methods

A safe method is intended to retrieve information without requesting a
change to the server's application state.

GET and HEAD are safe methods. This does not mean that absolutely
nothing happens on the server: it may log requests, update analytics, or
perform incidental operations.

### 7.2 Idempotent methods

A method is idempotent when repeating the same request has the same
intended effect on server state as performing it once.

For example, repeating a DELETE request should not cause additional
state changes after the resource has been deleted.

  Method    Safe?   Idempotent?
  --------- ------- -----------------
  GET       Yes     Yes
  HEAD      Yes     Yes
  OPTIONS   Yes     Yes
  TRACE     Yes     Yes
  POST      No      No
  PUT       No      Yes
  PATCH     No      Not necessarily
  DELETE    No      Yes

This distinction matters when retrying requests. If a POST request to a
payment API times out, the payment may have succeeded even though the
client did not receive the response. Blindly retrying could create a
duplicate transaction.

APIs often address this with application-level idempotency keys:

``` http
POST /api/payments
Idempotency-Key: 7f3b2a91-unique-operation-id
Content-Type: application/json
```

The server associates the key with the original operation and can return
the original result for a legitimate retry. Idempotency keys are an
application-level mechanism, not a guarantee built into POST.

## 8. HTTP response messages

An HTTP/1.1 response contains:

1.  A status line.
2.  Response headers.
3.  An empty line.
4.  An optional response body.

Example:

``` http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 85
Cache-Control: no-store

{
  "id": 123,
  "first_name": "William",
  "last_name": "Smith",
  "active": true
}
```

### 8.1 HTTP status codes

Status codes are grouped into five categories.

  -----------------------------------------------------------------------
  Range                   Category                Meaning
  ----------------------- ----------------------- -----------------------
  1xx                     Informational           Request received;
                                                  process continuing

  2xx                     Success                 Request successfully
                                                  received, understood,
                                                  and accepted

  3xx                     Redirection             Additional action is
                                                  required, often
                                                  involving another URL

  4xx                     Client error            Server cannot or will
                                                  not fulfill the request
                                                  due to a perceived
                                                  client-side problem

  5xx                     Server error            Server failed to
                                                  fulfill an apparently
                                                  valid request
  -----------------------------------------------------------------------

Common status codes:

    Code Meaning
  ------ ------------------------
     100 Continue
     200 OK
     201 Created
     202 Accepted
     204 No Content
     301 Moved Permanently
     302 Found
     303 See Other
     304 Not Modified
     307 Temporary Redirect
     308 Permanent Redirect
     400 Bad Request
     401 Unauthorized
     403 Forbidden
     404 Not Found
     405 Method Not Allowed
     408 Request Timeout
     409 Conflict
     413 Content Too Large
     415 Unsupported Media Type
     422 Unprocessable Content
     429 Too Many Requests
     500 Internal Server Error
     501 Not Implemented
     502 Bad Gateway
     503 Service Unavailable
     504 Gateway Timeout

### 8.2 401 versus 403

These status codes are frequently confused.

-   **401 Unauthorized:** The request lacks valid authentication
    credentials for the target resource. Examples include a missing
    token, invalid access token, or expired credentials.
-   **403 Forbidden:** The server understands the request but refuses to
    fulfill it. The user may be authenticated but lack permission to
    perform the operation.

A useful shorthand: 401 concerns successful authentication; 403 concerns
permission.

### 8.3 502 versus 504

These are especially important in distributed systems.

-   **502 Bad Gateway:** A server acting as a gateway or proxy received
    an invalid response from an upstream server.
-   **504 Gateway Timeout:** A gateway or proxy did not receive a timely
    response from an upstream server.

For example, Nginx might return a 502 if its upstream application
returns an invalid response, or a 504 if the application takes too long
to respond.

------------------------------------------------------------------------

# Part 3 --- HTTP Headers and Data Representation

## 9. Important HTTP headers

Headers allow clients and servers to exchange metadata about requests,
responses, content, authentication, caching, and connection behavior.

### 9.1 Content-Type

Specifies the media type of the message body.

``` http
Content-Type: application/json
```

Common media types:

  Media type                 Description
  -------------------------- ---------------------------
  application/json           JSON data
  application/xml            XML data
  text/html                  HTML document
  text/plain                 Plain text
  text/css                   CSS document
  application/javascript     JavaScript
  application/octet-stream   Arbitrary binary data
  multipart/form-data        Multipart form submission

### 9.2 Accept

Specifies which media types the client is willing to receive.

``` http
Accept: application/json
```

A client can support multiple formats:

``` http
Accept: application/json, application/xml
```

Remember:

-   `Content-Type` describes what is being sent.
-   `Accept` describes what the client can receive.

### 9.3 Authorization

Carries authentication credentials. A common example is Bearer token
authentication:

``` http
Authorization: Bearer eyJhbGciOi...
```

The server validates the token and determines whether the request is
authorized.

Other authentication schemes include Basic, Digest, and Bearer
authentication. Mutual TLS can authenticate clients at the
transport/security layer.

OAuth 2.0 is an authorization framework, rather than an HTTP
authentication scheme itself, although it is commonly used with Bearer
tokens.

### 9.4 Host

In HTTP/1.1:

``` http
Host: api.example.com
```

This identifies the intended host. Multiple websites and applications
can share one IP address, so the web server uses host information to
select the appropriate virtual host or application.

### 9.5 User-Agent

Identifies the software making the request:

``` http
User-Agent: Mozilla/5.0
```

Servers may use this for diagnostics, analytics, or compatibility
decisions. It is not reliable proof of a client's identity because it
can be modified or spoofed.

### 9.6 Content-Length

Specifies the length of the message body in bytes:

``` http
Content-Length: 1250
```

This matters when diagnosing request parsing and transmission problems.
HTTP/1.1 also supports other message-framing mechanisms, including
chunked transfer coding.

### 9.7 Location

Used in redirection responses and other operations that identify a
resource's location:

``` http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-location
```

### 9.8 Set-Cookie and Cookie

The server can send a cookie:

``` http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

The browser stores it according to its attributes and policies. On
subsequent applicable requests, it sends:

``` http
Cookie: session_id=abc123
```

## 10. Request and response bodies

HTTP can transport many different types of information. The body is not
inherently JSON, HTML, or plain text. Its interpretation depends on
metadata and application context.

JSON example:

``` json
{
  "username": "william",
  "active": true
}
```

HTML example:

``` html
<html>
  <body>
    <h1>Hello World</h1>
  </body>
</html>
```

XML example:

``` xml
<customer>
  <name>William</name>
  <active>true</active>
</customer>
```

A body can also contain binary data such as an image, PDF, or audio
file.

Not every API endpoint communicates using JSON. A file-upload endpoint
might expect `multipart/form-data`, while another endpoint might accept
raw binary content.

### 10.1 Content-Type versus Content-Encoding

These headers have different purposes:

``` http
Content-Type: application/json
Content-Encoding: gzip
```

`Content-Type` describes the representation's media type.
`Content-Encoding` indicates that the representation has been compressed
using gzip. The client decompresses the content before interpreting it
as JSON.

------------------------------------------------------------------------

# Part 4 --- Important HTTP Concepts

## 11. HTTP is stateless

HTTP is fundamentally a stateless protocol. An individual HTTP request
does not inherently depend on previous requests.

For example:

``` http
GET /account HTTP/1.1
Host: example.com
```

Later, the client might send:

``` http
GET /account/settings HTTP/1.1
Host: example.com
```

HTTP itself does not automatically know that the requests originated
from the same user or browser session. Each request is evaluated using
the information available to the server, including application-managed
state.

### 11.1 Cookies and sessions

Applications commonly use cookies to maintain sessions across otherwise
independent requests.

A simplified session flow:

1.  The browser submits login credentials.

2.  The server authenticates the user and establishes a session.

3.  The server sends a cookie:

    ``` http
    Set-Cookie: session_id=abc123; HttpOnly; Secure
    ```

4.  The browser stores the cookie.

5.  The browser sends the cookie with subsequent applicable requests:

    ``` http
    Cookie: session_id=abc123
    ```

6.  The server uses the cookie value to identify the session and
    associated user.

HTTP remains stateless; the session-management mechanism lets the
application maintain state across requests.

### 11.2 Important cookie attributes

  -----------------------------------------------------------------------
  Attribute                           Purpose
  ----------------------------------- -----------------------------------
  Secure                              Restricts cookie transmission to
                                      secure connections

  HttpOnly                            Prevents JavaScript from accessing
                                      the cookie through browser cookie
                                      APIs

  SameSite                            Controls cross-site cookie sending
                                      behavior

  Domain                              Specifies the cookie's domain scope

  Path                                Specifies the cookie's URL path
                                      scope

  Max-Age                             Specifies how long the cookie
                                      should persist
  -----------------------------------------------------------------------

For security-sensitive applications, `Secure`, `HttpOnly`, and an
appropriate `SameSite` policy are particularly important.

## 12. HTTP authentication and authorization

Authentication establishes who or what is making the request.
Authorization determines what that authenticated entity is allowed to
do.

For example, a user might be authenticated but only authorized to
retrieve their own profile. An administrator might be authorized to
delete other users.

HTTP provides mechanisms for carrying credentials, but application
authorization rules are generally implemented by the application.

### 12.1 Basic authentication

Basic authentication sends a username and password encoded using Base64:

``` http
Authorization: Basic dXNlcjpwYXNzd29yZA==
```

Base64 is encoding, not encryption. Basic authentication must be
protected by HTTPS when used across an untrusted network.

### 12.2 Bearer token authentication

A common mechanism in modern APIs:

``` http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The server validates the token and determines what access it grants.

### 12.3 API keys

Some APIs use a header such as:

``` http
X-API-Key: your-api-key
```

Others use:

``` http
Authorization: ApiKey your-api-key
```

The exact format depends on the provider. API keys generally identify an
application or account, although some systems also use them as part of
authorization. An API key should not automatically be treated as
equivalent to user authentication.

## 13. HTTP and HTTPS

HTTPS is HTTP communication protected by TLS (Transport Layer Security).
HTTP itself does not provide encryption.

TLS provides three important security properties:

1.  **Confidentiality:** Protects transmitted information from being
    read by unauthorized parties.
2.  **Integrity:** Helps detect unauthorized modification of transmitted
    information.
3.  **Authentication:** Allows the client to verify the server's
    identity through its certificate and the certificate-validation
    process.

### 13.1 A simplified TLS 1.3 handshake

1.  The client initiates a TLS handshake.
2.  Client and server negotiate supported cryptographic parameters.
3.  The server provides its certificate.
4.  The client validates the certificate and hostname.
5.  The parties establish shared session keys.
6.  Encrypted application data can be exchanged.

HTTPS does not change the basic semantics of HTTP. A GET request still
means GET, and a 404 response still means Not Found. TLS protects the
communication channel over which HTTP messages travel.

### 13.2 Common TLS-related problems

-   Expired certificates.
-   Certificate hostname mismatches.
-   Untrusted certificate authorities.
-   Incomplete certificate chains.
-   Unsupported TLS versions.
-   Cipher suite incompatibilities.
-   Incorrect system clocks.

These problems can prevent HTTP communication from being established.
You might never receive an HTTP response because the failure happens
during TLS negotiation.

## 14. CORS --- Cross-Origin Resource Sharing

CORS is important when JavaScript applications communicate with APIs.

Imagine a frontend at:

``` text
https://frontend.example.com
```

and an API at:

``` text
https://api.example.com
```

These are different origins. An origin is defined by the combination of
scheme, host, and port.

Browsers enforce the same-origin policy, which restricts how JavaScript
running on one origin can interact with resources on another. CORS lets
servers explicitly permit cross-origin browser requests.

### 14.1 How CORS works

A server can return:

``` http
Access-Control-Allow-Origin: https://frontend.example.com
```

Some requests require a preliminary OPTIONS request called a preflight
request:

``` http
OPTIONS /api/customers HTTP/1.1
Host: api.example.com
Origin: https://frontend.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type, authorization
```

The server might respond:

``` http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://frontend.example.com
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

The browser can proceed with the actual request if the preflight checks
pass.

CORS is primarily a browser-enforced security mechanism, not a general
restriction on all HTTP clients. A Python script using `requests` does
not normally enforce browser CORS policies. This explains why an API
call may work in Postman or Python but fail in a browser.

------------------------------------------------------------------------

# Part 5 --- HTTP Infrastructure and Performance

## 15. HTTP caching

Caching reduces network traffic, improves performance, and decreases the
work performed by servers.

A browser can store a representation and reuse it when appropriate
rather than downloading it every time.

### 15.1 Cache-Control

The Cache-Control header defines caching directives.

``` http
Cache-Control: max-age=3600
```

This indicates that the response can be considered fresh for 3600
seconds.

  -----------------------------------------------------------------------
  Directive                           Meaning
  ----------------------------------- -----------------------------------
  public                              May be stored by shared caches

  private                             Intended for private caches

  no-cache                            Requires validation before reuse

  no-store                            Must not be stored

  max-age                             Maximum freshness lifetime

  must-revalidate                     Requires validation once stale

  immutable                           Indicates the representation will
                                      not change during its freshness
                                      lifetime
  -----------------------------------------------------------------------

Important distinction:

-   `no-cache`: The response may be stored, but must be validated before
    reuse.
-   `no-store`: The response must not be stored.

### 15.2 Conditional requests

HTTP supports conditional requests, allowing clients to determine
whether a resource has changed.

A server might return:

``` http
HTTP/1.1 200 OK
ETag: "abc123"
Cache-Control: max-age=0
```

The client can later send:

``` http
GET /api/customers/123 HTTP/1.1
Host: api.example.com
If-None-Match: "abc123"
```

If the representation has not changed, the server can respond:

``` http
HTTP/1.1 304 Not Modified
```

The client can reuse its cached representation instead of downloading it
again.

Other conditional headers include `If-Match`, `If-None-Match`,
`If-Modified-Since`, and `If-Unmodified-Since`. They are useful for
performance and for preventing unintended overwrites when multiple
clients interact with the same resource.

## 16. Proxies, reverse proxies, and gateways

HTTP communication frequently passes through intermediary systems. These
systems can inspect, forward, modify, or otherwise process HTTP traffic.

### 16.1 Forward proxy

A forward proxy acts on behalf of clients:

``` text
Client → Forward Proxy → Internet Server
```

A company might configure employees' computers to use a corporate proxy.
A proxy can provide access control, traffic filtering, logging, content
inspection, and network policy enforcement.

### 16.2 Reverse proxy

A reverse proxy acts on behalf of one or more backend servers:

``` text
HTTP Client
     |
     v
Nginx Reverse Proxy
     |
     +----------+----------+
     |                     |
  Rails app             Python app
  Port 3000             Port 8000
```

Nginx might route requests as follows:

``` text
/api/users/*     → Rails application
/api/analytics/* → Python application
/static/*        → Static file server
```

Reverse proxies are frequently used to:

-   Terminate TLS connections.
-   Route incoming requests.
-   Load balance application servers.
-   Compress responses.
-   Serve static files.
-   Apply request-size limits.
-   Manage connection timeouts.

### 16.3 Load balancing

A reverse proxy can distribute requests across multiple application
instances:

``` text
                   Nginx
                     |
          +----------+----------+
          |          |          |
        Rails 1    Rails 2    Rails 3
```

This helps applications handle greater traffic and provides additional
resilience. It also introduces troubleshooting complexity: a request
might work when routed to one instance but fail when routed to another.

Consistent logging and request correlation identifiers are valuable in
distributed systems.

### 16.4 Important proxy headers

Commonly encountered headers include:

``` http
X-Forwarded-For: 203.0.113.10
X-Forwarded-Proto: https
X-Forwarded-Host: example.com
```

These communicate information about the original client request. The
standardized `Forwarded` header can also provide this information.

Forwarded headers can be spoofed unless supplied or sanitized by trusted
proxies. This matters when applications use client IP addresses for
security or access control.

## 17. HTTP/1.1 versus HTTP/2 versus HTTP/3

### HTTP/1.1

HTTP/1.1 uses a textual message format:

``` http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
```

It supports persistent connections, so a TCP connection can be reused
for multiple requests. However, HTTP/1.1 has limitations when handling
many concurrent requests. Browsers traditionally worked around these
limitations by opening multiple connections to the same server.

### HTTP/2

HTTP/2 introduced:

-   **Binary framing:** HTTP messages are divided into binary frames
    rather than using HTTP/1.1's textual framing.
-   **Multiplexing:** Multiple independent streams can share one TCP
    connection.
-   **Header compression:** HPACK reduces overhead from repeatedly
    transmitting headers.

An important limitation remains: HTTP/2 streams share a TCP connection,
so TCP packet loss can delay delivery across multiple streams.

### HTTP/3

HTTP/3 uses QUIC instead of TCP. QUIC is a transport protocol built over
UDP.

It provides:

-   Multiplexed streams.
-   Integrated TLS 1.3 security.
-   Improved connection establishment.
-   Reduced transport-level head-of-line blocking between streams.
-   Connection migration capabilities.

HTTP/3 uses QPACK for header compression.

  -----------------------------------------------------------------------
  Feature           HTTP/1.1          HTTP/2            HTTP/3
  ----------------- ----------------- ----------------- -----------------
  Transport         TCP               TCP               QUIC/UDP

  Message framing   Text-based        Binary            Binary

  Multiplexing      No                Yes               Yes

  Header            No standard       HPACK             QPACK
  compression       compression                         

  TLS integration   Separate layer    Separate layer    Integrated into
                                                        QUIC

  TCP-level         Yes               Yes               No TCP transport
  head-of-line                                          
  blocking                                              
  -----------------------------------------------------------------------

Developers generally do not need to construct HTTP/2 or HTTP/3 frames
manually. Libraries, browsers, and servers handle these details.
Understanding the differences helps with performance and
troubleshooting.

------------------------------------------------------------------------

# Part 6 --- Practical HTTP Troubleshooting

## 18. Inspecting HTTP traffic with curl

`curl` is a command-line utility for transferring data using URL-based
protocols, including HTTP and HTTPS. It is an excellent tool for
inspecting real HTTP communication on Linux.

### 18.1 Basic GET request

``` bash
curl https://httpbin.org/get
```

Sends a GET request and displays the response body.

### 18.2 Inspecting response headers

``` bash
curl -I https://httpbin.org/get
```

The `-I` option sends a HEAD request and displays response headers.

### 18.3 Displaying request and response details

``` bash
curl -v https://httpbin.org/get
```

Verbose output can show:

-   DNS resolution.
-   TCP connection establishment.
-   TLS negotiation.
-   Request headers.
-   Response headers.
-   Connection details.

Be careful when sharing verbose logs because they may contain
authentication credentials, cookies, or other sensitive information.

### 18.4 Sending a POST request

``` bash
curl -X POST https://httpbin.org/post \
  -H "Content-Type: application/json" \
  -d '{"name":"William","active":true}'
```

-   `-X POST` specifies the method.
-   `-H` adds a request header.
-   `-d` supplies the request body.

### 18.5 Sending an Authorization header

``` bash
curl https://api.example.com/users \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### 18.6 Following redirects

``` bash
curl -L https://example.com
```

The `-L` option instructs curl to follow HTTP redirects.

### 18.7 Inspecting response headers and body together

``` bash
curl -i https://httpbin.org/get
```

### 18.8 Timing a request

``` bash
curl -o /dev/null -s \
  -w "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nFirst byte: %{time_starttransfer}s\nTotal: %{time_total}s\n" \
  https://example.com
```

This helps identify performance bottlenecks:

-   Slow DNS resolution.
-   Slow TCP connection establishment.
-   Slow TLS negotiation.
-   Slow server response.

## 19. Common HTTP troubleshooting scenarios

  Problem                      Possible explanation
  ---------------------------- -----------------------------------------
  400 Bad Request              Malformed request or invalid parameters
  401 Unauthorized             Missing or invalid authentication
  403 Forbidden                Insufficient permissions
  404 Not Found                Incorrect endpoint or missing resource
  405 Method Not Allowed       Incorrect HTTP method
  415 Unsupported Media Type   Unsupported Content-Type
  422 Unprocessable Content    Application validation failure
  429 Too Many Requests        Rate limit exceeded
  500 Internal Server Error    Application exception
  502 Bad Gateway              Invalid upstream response
  503 Service Unavailable      Server temporarily unavailable
  504 Gateway Timeout          Upstream server timed out

A good engineer does not stop at identifying the status code; they
investigate the underlying cause.

For a 502, a sensible troubleshooting process is:

1.  Identify which component generated the 502.
2.  Determine whether the request reached the reverse proxy.
3.  Check whether the reverse proxy could reach the upstream
    application.
4.  Inspect application logs.
5.  Check whether the upstream application was running.
6.  Investigate connection failures, invalid responses, and timeouts.

This is the difference between recognizing an HTTP error and actually
troubleshooting it.

------------------------------------------------------------------------

# Part 7 --- Applying HTTP Knowledge to APIs and Webhooks

## 20. HTTP and REST APIs

REST stands for Representational State Transfer. It is an architectural
style for designing distributed systems. REST APIs commonly use HTTP as
their communication protocol.

Consider an API that manages customers:

  Operation               HTTP method   Endpoint
  ----------------------- ------------- ----------------------
  Retrieve customers      GET           `/api/customers`
  Retrieve one customer   GET           `/api/customers/123`
  Create customer         POST          `/api/customers`
  Replace customer        PUT           `/api/customers/123`
  Modify customer         PATCH         `/api/customers/123`
  Delete customer         DELETE        `/api/customers/123`

An API is not automatically RESTful simply because it uses HTTP and
JSON. REST has additional architectural constraints, including
resource-oriented interfaces, stateless communication, and a uniform
interface.

### 20.1 How a Rails application handles HTTP requests

A simplified Rails request lifecycle:

``` text
Incoming HTTP request
        |
        v
Web server / application server
(Nginx / Puma)
        |
        v
Rack middleware
        |
        v
Rails router
        |
        v
Controller
        |
        v
Model / Database
        |
        v
HTTP response
```

The web server and application server receive the request. Rack
middleware performs request processing. The Rails router matches the
HTTP method and URL to a route. The controller processes parameters and
invokes application logic. Models and the database retrieve or modify
data, and the application generates a response.

HTTP defines how the request and response are communicated. Rails
defines how the application processes the request. The same HTTP request
could be handled by Rails, Django, Flask, Express, or a custom
application.

## 21. Understanding webhooks

Webhooks are interesting because they reverse the direction of
communication commonly associated with an API.

A conventional API integration:

``` text
Your application → Third-party API
```

Your application initiates a request to retrieve or modify information.

With a webhook:

``` text
Third-party service → Your application
```

The third-party service initiates an HTTP request to your application
when a particular event occurs.

For example, a messaging platform detects that a user has sent a message
and sends an HTTP POST request to your webhook endpoint:

``` http
POST /webhooks/messages HTTP/1.1
Host: yourapp.example.com
Content-Type: application/json
```

The body might contain:

``` json
{
  "event": "message.received",
  "message": {
    "id": "msg_123",
    "from": "123456789",
    "text": "Hello!"
  }
}
```

Your application receives the request, validates it, processes the
event, and returns an HTTP response.

### 21.1 Important webhook concepts

-   **Endpoint availability:** The provider must be able to reach your
    endpoint over the network.
-   **HTTP methods:** Webhook providers commonly send POST requests.
-   **Request headers:** May contain event identifiers, content types,
    timestamps, or authentication signatures.
-   **Request body:** Usually contains the event payload, often encoded
    as JSON.
-   **HTTP status codes:** Your application must return an appropriate
    response indicating whether it successfully received the event.
-   **Timeouts:** If your application takes too long to respond, the
    provider may consider delivery unsuccessful.
-   **Retries:** Many providers retry failed deliveries. This can cause
    duplicate events.
-   **Idempotency:** Your application should recognize duplicate
    deliveries and avoid processing the same event multiple times.
-   **Signature verification:** Some providers sign webhook requests
    using cryptographic mechanisms such as HMAC. Your application
    verifies the signature to establish that the request originated from
    a trusted provider and that its contents have not been modified.

### 21.2 Webhook verification versus webhook delivery

A webhook integration can involve two separate communication processes:

1.  **Initial endpoint verification:** The provider checks that you
    control the configured endpoint.
2.  **Ongoing event delivery:** The provider sends HTTP POST requests
    containing actual event notifications.

These processes can use different HTTP methods and parameters.
Understanding request methods, headers, query parameters, response
codes, and request bodies makes both easier to troubleshoot.

------------------------------------------------------------------------

# Part 8 --- Security Considerations

## 22. Common HTTP-related security vulnerabilities

A competent backend engineer should understand not only how HTTP works,
but also how it can be exploited.

  -----------------------------------------------------------------------
  Vulnerability                       Description
  ----------------------------------- -----------------------------------
  HTTP Request Smuggling              Exploits inconsistencies in how
                                      intermediaries interpret HTTP
                                      message boundaries

  Cross-Site Scripting (XSS)          Injects malicious scripts into web
                                      content

  Cross-Site Request Forgery (CSRF)   Tricks an authenticated browser
                                      into making unwanted requests

  Server-Side Request Forgery (SSRF)  Tricks a server into making
                                      unintended requests to other
                                      resources

  Broken Access Control               Allows unauthorized access to
                                      resources or operations

  Insecure Transport                  Exposes information through
                                      insufficient transport security

  Authentication weaknesses           Exploits inadequate credential or
                                      token handling
  -----------------------------------------------------------------------

### 22.1 HTTP request smuggling

Request smuggling can occur when two HTTP-processing components disagree
about where one request ends and another begins.

For example, a reverse proxy might interpret message boundaries
differently from the backend server. This can potentially allow an
attacker to manipulate how subsequent requests are interpreted.

Understanding HTTP message framing, `Content-Length`, and
`Transfer-Encoding` is essential to understanding this vulnerability.

### 22.2 CSRF

Imagine that you are logged into an online banking application. Your
browser has an authenticated session cookie.

An attacker creates a malicious website that attempts to make your
browser submit an unwanted request to the banking application. Because
browsers may automatically attach applicable cookies to requests, the
banking application could mistakenly interpret the request as
originating from the legitimate user.

CSRF protections include:

-   Anti-CSRF tokens.
-   Appropriate SameSite cookie settings.
-   Origin and Referer validation.
-   Appropriate request authorization controls.

### 22.3 SSRF

Imagine your application provides an endpoint that retrieves information
from a URL supplied by the user.

An attacker might submit a URL pointing to an internal network resource
rather than a publicly accessible website. If your server retrieves that
URL without sufficient validation, the attacker may gain access to
internal services.

This is particularly important in cloud environments and microservice
architectures.

------------------------------------------------------------------------

# Part 9 --- Putting Everything Together

## 23. Following a complete HTTP request

Imagine you have a Python application running inside Docker and want to
retrieve customer information from a third-party API.

Your Python application sends:

``` http
GET /v1/customers/123 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
User-Agent: CustomerApp/1.0
```

Conceptually, the following happens:

1.  **DNS resolution:** The client resolves `api.example.com` to an IP
    address.
2.  **Connection establishment:** The client establishes a connection
    using the appropriate transport protocol.
3.  **TLS negotiation:** If HTTPS is being used, the client establishes
    a secure communication channel.
4.  **HTTP request transmission:** The client sends the method, request
    target, headers, and any applicable body.
5.  **Server request processing:** The server validates the request,
    checks authentication, routes it to the appropriate application
    handler, and retrieves the customer record.
6.  **HTTP response generation:** The server constructs a response
    containing a status code, headers, and possibly a response body.
7.  **Client response processing:** The Python application receives the
    response, checks the status code, and processes the JSON data.

A successful response might look like this:

``` http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "id": 123,
  "name": "William Smith",
  "active": true
}
```

Your Python application can deserialize the JSON and use the returned
information.

The entire exchange is governed by HTTP semantics, HTTP message framing,
and the underlying network protocols.

------------------------------------------------------------------------

# Part 10 --- Recommended Learning Path

## 24. HTTP learning curriculum

Rather than trying to memorize everything immediately, progress through
the topics in order.

### Stage 1: HTTP fundamentals

-   Client-server architecture.
-   TCP/IP and network layers.
-   HTTP request and response structure.
-   URLs, URIs, and endpoints.
-   HTTP methods and status codes.

**Practical exercise:** Construct and inspect HTTP requests using curl.

### Stage 2: HTTP headers and representations

-   Request and response headers.
-   Content-Type and Accept.
-   Content-Length and message framing.
-   JSON, XML, multipart, and binary data.
-   Content negotiation.

**Practical exercise:** Construct requests with different content types
and inspect server responses.

### Stage 3: Networking and transport

-   DNS.
-   IP addressing.
-   TCP connections and ports.
-   UDP.
-   TLS and HTTPS.
-   HTTP/1.1, HTTP/2, and HTTP/3.

**Practical exercise:** Diagnose DNS, connection, and TLS problems using
Linux networking tools.

### Stage 4: HTTP state and authentication

-   Cookies and sessions.
-   Basic and Bearer authentication.
-   API keys.
-   OAuth 2.0.
-   JWT.
-   CORS and CSRF.

**Practical exercise:** Build a small authenticated API using Python and
FastAPI.

### Stage 5: HTTP infrastructure

-   Reverse proxies.
-   Nginx.
-   Load balancing.
-   HTTP caching.
-   Conditional requests.
-   Connection management and timeouts.

**Practical exercise:** Deploy an API behind Nginx using Docker.

### Stage 6: Advanced HTTP troubleshooting

-   HTTP message framing.
-   Request smuggling.
-   Packet captures using Wireshark and tcpdump.
-   Proxy troubleshooting.
-   Performance analysis.
-   Distributed tracing and request correlation.

**Practical exercise:** Diagnose deliberately introduced HTTP failures.

### Stage 7: Webhooks and third-party APIs

-   Webhook architecture.
-   Webhook verification.
-   Signature validation.
-   Retry mechanisms.
-   Idempotency.
-   Rate limiting.
-   API error handling.
-   Meta Graph API integration.

**Practical exercise:** Build and troubleshoot a webhook receiver.

------------------------------------------------------------------------

# Part 11 --- Recommended Reference Materials

These resources provide authoritative technical documentation and useful
practical explanations.

1.  **RFC 9110 --- HTTP Semantics**\
    The specification for HTTP methods, status codes, headers, and
    fundamental protocol behavior.\
    https://www.rfc-editor.org/rfc/rfc9110

2.  **MDN --- HTTP Documentation**\
    Excellent explanations, practical examples, and references for
    developers.\
    https://developer.mozilla.org/en-US/docs/Web/HTTP

3.  **RFC 9112 --- HTTP/1.1**\
    Particularly useful for understanding HTTP message structure,
    parsing, and connection management.\
    https://www.rfc-editor.org/rfc/rfc9112

4.  **HTTP Working Group Specifications**\
    A central reference for HTTP standards, including HTTP/2, HTTP/3,
    and caching.\
    https://httpwg.org/specs/

Important standards to know:

  RFC        Subject
  ---------- ----------------
  RFC 9110   HTTP Semantics
  RFC 9111   HTTP Caching
  RFC 9112   HTTP/1.1
  RFC 9113   HTTP/2
  RFC 9114   HTTP/3
  RFC 6265   HTTP Cookies

These specifications separate the fundamental meaning of HTTP from the
way individual HTTP versions transmit messages.

------------------------------------------------------------------------

# Part 12 --- Suggested Practical Approach

A productive way to study HTTP is to combine theory with practical work:

1.  **Concise theoretical explanations:** Understand the underlying
    concepts and terminology.
2.  **Detailed technical explanations:** Understand what happens
    internally and why.
3.  **Practical Linux exercises:** Use curl, Python, Bash, Nginx, and
    networking utilities.
4.  **Troubleshooting scenarios:** Investigate realistic problems and
    identify their underlying causes.
5.  **Small programming projects:** Implement concepts yourself rather
    than relying exclusively on frameworks.

A useful eventual project is to build a simple HTTP server using
Python's standard library. Inspect its requests, construct responses
manually, and progressively introduce routing, headers, authentication,
and error handling.

One particularly important principle is to distinguish between problems
occurring at the DNS, transport, TLS, HTTP, and application layers. This
is one of the most valuable troubleshooting skills you can develop.

## Suggested first lesson: The anatomy of an HTTP transaction

Use curl on a Linux system to:

-   Send GET and POST requests.
-   Inspect actual HTTP request and response headers.
-   Examine status codes.
-   Experiment with request bodies.
-   Observe how servers respond to malformed requests.
-   Understand the difference between an HTTP error and a network-level
    failure.

Build on that foundation progressively, without skipping important
concepts.

The goal is to be able to look at an HTTP request or response and
understand not just what it says, but what happened technically to
produce it.
