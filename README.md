# WebSockets
Practical WebSockets security study covering handshake analysis, message manipulation, authentication, origin validation, authorization, CSWSH, and secure implementation.
# 🔌 WebSockets Security

> A practical cybersecurity guide to understanding, testing, detecting, and preventing WebSocket vulnerabilities.

**Category:** Web Application Security
**Focus:** WebSockets, Real-Time Applications, API Security
**Tools:** Burp Suite, Browser DevTools, OWASP ZAP, Nmap
**Level:** Beginner → Intermediate

---

## 📌 Table of Contents

1. [What Are WebSockets?](#-what-are-websockets)
2. [Why WebSockets Are Used](#-why-websockets-are-used)
3. [How WebSockets Work](#-how-websockets-work)
4. [WebSocket Architecture](#-websocket-architecture)
5. [WebSocket Handshake](#-websocket-handshake)
6. [WebSocket Communication](#-websocket-communication)
7. [Common WebSocket Vulnerabilities](#-common-websocket-vulnerabilities)
8. [Cross-Site WebSocket Hijacking](#-cross-site-websocket-hijacking)
9. [WebSocket Injection](#-websocket-injection)
10. [Broken Access Control](#-broken-access-control)
11. [Authentication Problems](#-authentication-problems)
12. [Input Validation Problems](#-input-validation-problems)
13. [Sensitive Data Exposure](#-sensitive-data-exposure)
14. [DoS and Resource Exhaustion](#-dos-and-resource-exhaustion)
15. [How to Find WebSocket Vulnerabilities](#-how-to-find-websocket-vulnerabilities)
16. [Tools](#-tools)
17. [Burp Suite Testing Workflow](#-burp-suite-testing-workflow)
18. [Prevention](#-prevention)
19. [Impact](#-impact)
20. [Testing Checklist](#-testing-checklist)
21. [Secure WebSocket Architecture](#-secure-websocket-architecture)
22. [References](#-references)

---

# 🔌 What Are WebSockets?

WebSocket is a communication protocol that provides **persistent, two-way communication** between a client and server over a single connection.

Unlike traditional HTTP:

```text
HTTP

Client ───── Request ─────> Server
Client <──── Response ───── Server

Connection normally completes
```

WebSockets maintain a connection:

```text
WebSocket

Client <════════════════════> Server
       Persistent connection
       
       Client → Message
       Server → Message
       Client → Message
       Server → Message
```

This makes WebSockets useful for applications requiring real-time communication.

### Common examples

* Chat applications
* Online gaming
* Trading platforms
* Collaboration applications
* Notifications
* Live dashboards
* Customer support
* Real-time monitoring
* Multiplayer applications

---

# 🚀 Why WebSockets Are Used

Traditional HTTP generally follows a request/response model.

For example:

```text
Client
   │
   │ GET /messages
   ▼
Server
   │
   │ messages
   ▼
Client
```

If the client wants new information, it may need another request.

WebSockets allow the server to send information immediately:

```text
                 WebSocket
Client ═══════════════════════════ Server
  ▲              │                  │
  │              │                  │
  │              │ <── New Message ─┤
  │              │                  │
  ├── Message ──>│                  │
  │              │                  │
  ├── Request ──>│                  │
  │              │                  │
```

---

# ⚙️ How WebSockets Work

A WebSocket connection normally begins with an HTTP request called a **WebSocket handshake**.

### Basic flow

```text
┌──────────────┐
│    Browser   │
└──────┬───────┘
       │
       │ HTTP Upgrade Request
       ▼
┌──────────────┐
│ Web Server   │
└──────┬───────┘
       │
       │ 101 Switching Protocols
       ▼
┌──────────────┐
│ WebSocket    │
│ Connection   │
└──────┬───────┘
       │
       │ Persistent communication
       ▼
┌──────────────┐
│ Application  │
└──────────────┘
```

---

# 🔄 WebSocket Architecture

```text
                 INTERNET
                    │
                    ▼
             ┌─────────────┐
             │   Browser   │
             └──────┬──────┘
                    │
             WebSocket Handshake
                    │
                    ▼
             ┌─────────────┐
             │ Reverse     │
             │ Proxy / CDN │
             └──────┬──────┘
                    │
                    ▼
             ┌─────────────┐
             │ WebSocket   │
             │ Server      │
             └──────┬──────┘
                    │
              ┌─────┴─────┐
              ▼           ▼
         ┌─────────┐  ┌──────────┐
         │ Database│  │ Internal │
         │         │  │ Services │
         └─────────┘  └──────────┘
```

Every layer can introduce security risks.

---

# 🤝 WebSocket Handshake

A simplified handshake looks like:

```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: random-value
Sec-WebSocket-Version: 13
Origin: https://example.com
```

The server may respond:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: ...
```

The connection is then upgraded from HTTP to WebSocket communication.

---

# 🔁 WebSocket Communication

After the handshake:

```text
Browser
   │
   │ {"message":"Hello"}
   ▼
WebSocket Server
   │
   │ {"status":"received"}
   ▼
Browser
```

Messages can contain:

```json
{
  "action": "sendMessage",
  "userId": 123,
  "message": "Hello"
}
```

The security problem is that developers must **not trust these values simply because they arrive through a WebSocket connection**.

---

# ⚠️ Common WebSocket Vulnerabilities

Important vulnerability classes include:

| Vulnerability                  | Risk          |
| ------------------------------ | ------------- |
| Cross-Site WebSocket Hijacking | High          |
| Broken Access Control          | High          |
| Authentication weaknesses      | Critical/High |
| Authorization bypass           | High          |
| Injection                      | High          |
| XSS through WebSocket messages | High          |
| Sensitive data exposure        | High          |
| Missing origin validation      | High          |
| Missing TLS                    | High          |
| DoS/resource exhaustion        | High          |
| Insecure message handling      | Medium/High   |
| Session management problems    | High          |

---

# 🎯 Cross-Site WebSocket Hijacking

Cross-Site WebSocket Hijacking (CSWSH) can occur when a WebSocket server relies on browser credentials but does not properly validate the request's `Origin`.

### Concept

```text
Victim Browser
     │
     │ Authenticated session
     ▼
WebSocket Server
     ▲
     │
     │ malicious website
     │ attempts connection
     │
Attacker Site
```

If authentication cookies are automatically included and the server does not properly validate the origin, an attacker-controlled page may be able to interact with the victim's authenticated WebSocket connection.

### Security issue

```text
Attacker Website
       │
       │ WebSocket connection
       ▼
Target WebSocket Server
       │
       │ Victim's credentials/session
       ▼
Authenticated actions/data
```

### Prevention

Validate the `Origin` header against an allowlist.

Example concept:

```text
Allowed:
https://app.example.com

Rejected:
https://evil.example
```

Also use secure authentication and session controls.

---

# 🔐 Authentication Problems

A WebSocket server should verify authentication.

Bad design:

```text
Client ── WebSocket ──> Server

Server:
"Connection exists, therefore user is trusted."
```

Better:

```text
Client
  │
  │ WebSocket connection
  ▼
Server
  │
  ├── Authenticate
  │
  ├── Validate session/token
  │
  ├── Authorize requested action
  │
  ▼
Allow / Reject
```

### Testing questions

Ask:

* Can an unauthenticated user connect?
* Does authentication happen during the handshake?
* Are expired sessions rejected?
* What happens after logout?
* Can a WebSocket connection remain active after logout?
* Are tokens validated server-side?

---

# 🚪 Broken Access Control

WebSocket messages can contain identifiers:

```json
{
  "action": "getUserData",
  "userId": 1002
}
```

A vulnerable application might trust the supplied `userId`.

For example:

```text
User A
  │
  │ userId = 1002
  ▼
Server
  │
  │ "Is User A allowed to access 1002?"
  │
  │ NO authorization check
  ▼
User B's data
```

### Secure design

```text
Client
   │
   │ userId = 1002
   ▼
Server
   │
   ├── Authenticate user
   │
   ├── Check authorization
   │
   ├── Verify resource ownership
   │
   ▼
Allow / Deny
```

The server should determine authorization independently rather than trusting identifiers supplied by the client.

---

# 💉 WebSocket Injection

WebSocket messages are often JSON or text.

Example:

```json
{
  "message": "Hello"
}
```

If the application inserts this data into HTML without proper output encoding, it can create XSS.

### Vulnerable flow

```text
Attacker Input
     │
     ▼
WebSocket Message
     │
     ▼
Server
     │
     ▼
Database / Broadcast
     │
     ▼
Browser
     │
     ▼
Unsafe HTML Rendering
     │
     ▼
XSS
```

The exact impact depends on how the application processes the message.

### Prevention

* Validate input
* Encode output
* Avoid unsafe DOM APIs
* Use safe templating
* Apply Content Security Policy where appropriate
* Sanitize HTML when HTML is genuinely required

---

# 🧪 Input Validation Problems

Never assume WebSocket messages are trustworthy.

Example:

```json
{
  "action": "transfer",
  "amount": 100,
  "account": "12345"
}
```

The server should validate:

```text
Is action valid?
       ↓
Is amount valid?
       ↓
Is account valid?
       ↓
Is user authorized?
       ↓
Can this operation be performed?
       ↓
Execute
```

Not:

```text
Receive JSON
    ↓
Execute immediately
```

---

# 📡 Sensitive Data Exposure

WebSocket connections may transmit:

* Authentication information
* User information
* Messages
* Account information
* Notifications
* Internal application data
* API responses

Using insecure WebSockets:

```text
ws://example.com
```

can expose communication to network interception.

Use:

```text
wss://example.com
```

which provides WebSocket communication over TLS.

### Secure architecture

```text
Client
   │
   │ WSS / TLS
   ▼
Internet
   │
   │ encrypted
   ▼
WebSocket Server
```

---

# 💥 DoS / Resource Exhaustion

WebSocket connections can remain open for long periods.

An application that allows unlimited connections or unlimited message rates may consume:

* CPU
* Memory
* Network bandwidth
* Connection slots
* Application resources

Conceptually:

```text
Many connections
      │
      ▼
┌───────────────┐
│ WebSocket     │
│ Server        │
└───────┬───────┘
        │
        ▼
 CPU / Memory / Connections
        │
        ▼
 Service degradation
```

### Prevention

Use:

* Connection limits
* Message-size limits
* Rate limiting
* Idle timeouts
* Authentication
* Resource quotas
* Monitoring
* Backpressure
* Infrastructure-level protections

---

# 🔎 How to Find WebSocket Vulnerabilities

A professional testing workflow:

```text
RECON
  ↓
Identify WebSocket endpoints
  ↓
Capture handshake
  ↓
Understand message format
  ↓
Map actions/functions
  ↓
Test authentication
  ↓
Test authorization
  ↓
Test input validation
  ↓
Test origin handling
  ↓
Test data exposure
  ↓
Test rate/resource controls
  ↓
Validate findings
  ↓
Document evidence
```

---

# 🕵️ Step 1 — Identify WebSocket Endpoints

Look for:

```text
ws://
wss://
```

Common places:

* JavaScript source
* Browser DevTools
* Network requests
* Burp Suite
* Application documentation
* API specifications

Example:

```text
wss://example.com/socket
```

---

# 🧰 Tools

## 1. Burp Suite

One of the most useful tools for WebSocket security testing.

Useful capabilities include:

* Capture WebSocket handshake
* Inspect messages
* Modify messages
* Replay messages
* Compare responses
* Observe application behavior

Typical workflow:

```text
Browser
   │
   ▼
Burp Proxy
   │
   ├── HTTP
   └── WebSocket
          │
          ▼
       Server
```

---

## 2. Browser DevTools

Chrome/Firefox DevTools can help identify WebSocket traffic.

Typical location:

```text
Developer Tools
   ↓
Network
   ↓
WS
```

You can inspect:

* Connection URL
* Handshake
* Frames/messages
* Server responses
* Timing

---

## 3. OWASP ZAP

OWASP ZAP can also be used for web application security testing and WebSocket traffic inspection depending on the testing scenario and configuration.

---

## 4. Nmap

Nmap is useful for **service discovery and reconnaissance**.

Example:

```bash
nmap -sV target.example.com
```

It can help identify exposed services, but it does not replace application-level WebSocket testing.

---

# 🧪 Burp Suite Testing Workflow

### Step 1

Configure the browser to proxy traffic through Burp Suite.

### Step 2

Open the target application.

### Step 3

Perform an action that uses WebSockets.

For example:

```text
Open Chat
    ↓
Send Message
    ↓
WebSocket connection created
```

### Step 4

Look for the WebSocket handshake.

```http
GET /socket HTTP/1.1
Upgrade: websocket
Connection: Upgrade
Origin: https://target.example
```

### Step 5

Inspect WebSocket messages.

Example:

```json
{
  "action": "message",
  "room": "general",
  "message": "Hello"
}
```

### Step 6

Understand each parameter.

```text
action
room
message
user ID
object ID
permissions
```

### Step 7

Test authorization.

Ask:

```text
Can User A access User B's resource?
```

### Step 8

Test validation.

Ask:

```text
What happens when the application receives
unexpected, malformed, oversized, or unauthorized data?
```

Only test systems you own or are explicitly authorized to assess.

---

# 🧩 WebSocket Vulnerability Testing Matrix

| Test           | What to Check                                    |
| -------------- | ------------------------------------------------ |
| Authentication | Can unauthenticated clients connect?             |
| Session        | Are expired sessions rejected?                   |
| Authorization  | Can users access other users' resources?         |
| Origin         | Is `Origin` validated?                           |
| Input          | Is user input validated?                         |
| Output         | Is data safely rendered?                         |
| TLS            | Is `wss://` used?                                |
| Rate limit     | Are excessive messages controlled?               |
| Message size   | Are large messages rejected?                     |
| Errors         | Do errors leak sensitive information?            |
| Logging        | Are security events recorded?                    |
| Logout         | Does the connection become invalid after logout? |

---

# 🛡️ How to Prevent WebSocket Vulnerabilities

## 1. Use WSS

Prefer:

```text
wss://
```

instead of:

```text
ws://
```

Use TLS throughout the connection.

---

## 2. Validate Origin

Maintain an explicit allowlist.

```text
Allowed Origins
       │
       ▼
┌─────────────────────┐
│ https://app.example │
│ https://admin.example│
└─────────────────────┘
```

Reject unexpected origins where origin validation is part of the application's security model.

---

## 3. Authenticate Connections

Verify:

```text
Session
Token
Identity
Expiration
```

Do not assume that establishing a WebSocket connection means the user is authorized to perform every operation.

---

## 4. Authorize Every Sensitive Action

Authentication:

```text
Who are you?
```

Authorization:

```text
What are you allowed to do?
```

Both matter.

```text
User
 │
 ▼
Authentication
 │
 ▼
Authorization
 │
 ▼
Action
```

---

## 5. Validate Input

Use:

* Allowlisted actions
* Schema validation
* Type validation
* Length limits
* Range limits
* Business-rule validation

Example:

```json
{
  "action": "sendMessage",
  "message": "Hello"
}
```

Server should verify the expected schema before processing it.

---

## 6. Encode Output

If WebSocket data reaches a browser:

```text
WebSocket
    ↓
JavaScript
    ↓
DOM
```

Use safe DOM APIs and proper output encoding.

Avoid inserting untrusted data directly into HTML.

---

## 7. Rate Limit

Example policy:

```text
User
 │
 ├── Connection limit
 ├── Message limit
 ├── Message size limit
 └── Request/action limits
```

This helps reduce abuse and resource exhaustion.

---

## 8. Limit Message Size

Reject messages that exceed an appropriate application-defined size.

```text
Normal message
      ↓
Accept

Oversized message
      ↓
Reject
```

---

## 9. Handle Logout Correctly

When a user's authentication becomes invalid:

```text
Logout
   ↓
Invalidate session/token
   ↓
Terminate or revalidate WebSocket
   ↓
Reject future protected actions
```

---

# 💥 Impact of WebSocket Vulnerabilities

The impact depends on the vulnerable functionality.

### Confidentiality

Attackers may access:

* Private messages
* Account information
* Internal data
* Other users' information

### Integrity

Attackers may:

* Modify data
* Perform unauthorized actions
* Send messages as another user
* Manipulate application state

### Availability

Attackers may:

* Exhaust connections
* Consume server resources
* Send excessive messages
* Disrupt real-time functionality

### Business impact

Potential consequences include:

```text
WebSocket Vulnerability
        │
        ├── Data Exposure
        ├── Account Abuse
        ├── Unauthorized Actions
        ├── XSS
        ├── Service Disruption
        └── Privacy / Compliance Impact
```

---

# 🧠 Example Vulnerability Investigation

Suppose a chat application sends:

```json
{
  "action": "getMessages",
  "roomId": 15
}
```

### Investigation

First identify:

```text
Who can access roomId 15?
```

Then determine whether the server performs authorization.

```text
Client
  │
  │ roomId=15
  ▼
Server
  │
  ├── Authenticate user
  │
  ├── Check room membership
  │
  └── Return messages
```

If the server only checks:

```text
roomId exists?
```

instead of:

```text
Is this user allowed to access roomId?
```

there may be an access-control vulnerability.

The finding should be validated carefully and documented with minimal necessary evidence.

---

# 📊 Complete WebSocket Security Diagram

```text
                         ┌─────────────────┐
                         │     Browser     │
                         └────────┬────────┘
                                  │
                                  │ WSS
                                  ▼
                       ┌────────────────────┐
                       │ Reverse Proxy /    │
                       │ Load Balancer      │
                       └─────────┬──────────┘
                                 │
                                 ▼
                       ┌────────────────────┐
                       │ WebSocket Server   │
                       └─────────┬──────────┘
                                 │
                 ┌───────────────┼───────────────┐
                 │               │               │
                 ▼               ▼               ▼
           Authentication   Authorization   Validation
                 │               │               │
                 └───────────────┼───────────────┘
                                 │
                                 ▼
                         ┌───────────────┐
                         │ Application   │
                         │ Logic         │
                         └───────┬───────┘
                                 │
                         ┌───────┴───────┐
                         ▼               ▼
                    ┌─────────┐     ┌─────────┐
                    │Database │     │ Services│
                    └─────────┘     └─────────┘
```

---

# 🔴 Vulnerable Architecture

```text
Client
  │
  │ WebSocket Message
  ▼
┌──────────────────────┐
│ WebSocket Server     │
│                      │
│ ❌ No Origin Check   │
│ ❌ Weak Auth         │
│ ❌ No Authorization   │
│ ❌ No Validation     │
│ ❌ No Rate Limit     │
│ ❌ Unsafe Rendering  │
└──────────┬───────────┘
           │
           ▼
       Application
```

---

# 🟢 Secure Architecture

```text
Client
  │
  │ WSS
  ▼
┌──────────────────────────┐
│ WebSocket Gateway        │
│                          │
│ ✓ TLS                    │
│ ✓ Origin validation      │
│ ✓ Authentication         │
│ ✓ Rate limiting          │
│ ✓ Message-size limits    │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Application              │
│                          │
│ ✓ Authorization          │
│ ✓ Input validation       │
│ ✓ Output encoding        │
│ ✓ Business rules         │
└────────────┬─────────────┘
             │
             ▼
       ┌───────────┐
       │ Database  │
       └───────────┘
```

---

# 🧪 Practical Testing Checklist

```text
[ ] Identify ws:// and wss:// endpoints
[ ] Capture WebSocket handshake
[ ] Understand connection authentication
[ ] Check session handling
[ ] Check Origin validation
[ ] Map WebSocket actions
[ ] Identify user/resource identifiers
[ ] Test authorization boundaries
[ ] Test input validation
[ ] Check unsafe output rendering
[ ] Check sensitive information exposure
[ ] Check TLS configuration
[ ] Check message-size restrictions
[ ] Check rate limiting
[ ] Check connection limits
[ ] Check logout/session invalidation
[ ] Review error messages
[ ] Document evidence
[ ] Assess business impact
[ ] Recommend remediation
```

---

# 📝 Reporting a WebSocket Vulnerability

A professional vulnerability report should contain:

```text
Title
  ↓
Affected Endpoint
  ↓
Severity
  ↓
Description
  ↓
Prerequisites
  ↓
Reproduction Steps
  ↓
Evidence
  ↓
Impact
  ↓
Root Cause
  ↓
Remediation
  ↓
References
```

### Example title

```text
Broken Access Control in WebSocket Message Handler
```

### Example structure

```text
Endpoint:
wss://target.example/socket

Issue:
The server does not properly authorize access to
resources referenced by WebSocket messages.

Impact:
An authenticated low-privileged user may access
resources outside their authorization boundary.

Root Cause:
Authorization is not enforced server-side for the
requested resource.

Remediation:
Perform server-side authorization checks for every
sensitive WebSocket operation.
```

---

# 🧰 Recommended Toolkit

| Tool                 | Purpose                                    |
| -------------------- | ------------------------------------------ |
| **Burp Suite**       | Intercept and manipulate WebSocket traffic |
| **Browser DevTools** | Inspect WebSocket connections and frames   |
| **OWASP ZAP**        | Web application and WebSocket testing      |
| **Nmap**             | Service discovery and reconnaissance       |
| **Wireshark**        | Network traffic analysis                   |
| **Python**           | Build controlled testing scripts           |
| **CyberChef**        | Data encoding/decoding during analysis     |

---

# 🎯 Key Security Principle

A WebSocket message is **untrusted input**.

Do not assume:

```text
Connected = Trusted
```

Instead:

```text
Connection
    ↓
Authenticate
    ↓
Authorize
    ↓
Validate
    ↓
Process
    ↓
Securely return data
```

---

# 🏁 Final Takeaway

WebSockets provide powerful real-time communication, but their persistent and bidirectional nature introduces additional security considerations.

The most important areas to test are:

```text
             WebSocket Security
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
 Authentication  Authorization  Validation
       │            │            │
       └────────────┼────────────┘
                    ▼
             Origin Checking
                    │
                    ▼
             Secure Transport
                    │
                    ▼
          Rate / Resource Limits
                    │
                    ▼
             Secure Rendering
```

For a cybersecurity/VAPT workflow, focus on **how the application authenticates the WebSocket connection, how it authorizes each message/action, how it validates untrusted data, and how it handles the connection lifecycle**.

> **Rule:** Don't just prove that a WebSocket message can be modified. Prove whether modifying it crosses a security boundary and what impact that creates.

---

## 📚 References

* OWASP WebSocket Security guidance
* OWASP Web Security Testing Guide
* PortSwigger Web Security Academy — WebSockets
* MDN WebSocket API documentation
* RFC 6455 — The WebSocket Protocol

---

## 🧑‍💻 Portfolio / GitHub Learning Note

This repository demonstrates practical learning around:

```text
RECON
  ↓
ENUMERATION
  ↓
WEBSOCKET ANALYSIS
  ↓
AUTHENTICATION TESTING
  ↓
AUTHORIZATION TESTING
  ↓
INPUT VALIDATION
  ↓
SECURITY VALIDATION
  ↓
IMPACT ASSESSMENT
  ↓
REPORTING
```

**Principle:**

```text
CLAIM → EVIDENCE → PROCESS
```

Only test WebSocket systems that you own or have explicit authorization to assess.
