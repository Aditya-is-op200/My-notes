### HTTP Status Code Categories

1. **Informational Responses** _(100–199)_  
    → Request received, processing continues.
    
2. **Successful Responses** _(200–299)_  
    → Request completed successfully.
    
3. **Redirection Messages** _(300–399)_  
    → Further action is needed (usually redirect to another URL).
    
4. **Client Error Responses** _(400–499)_  
    → Error caused by the client (invalid request, unauthorized, not found, etc.).
    
5. **Server Error Responses** _(500–599)_  
    → Error occurred on the server while processing the request.


## Important HTTP Status Codes

### ✅ 2xx — Success

|Code|Meaning|One-line Definition|
|---|---|---|
|**200 OK**|Success|Request completed successfully.|
|**201 Created**|Resource Created|New resource was successfully created. _(POST)_|
|**202 Accepted**|Accepted|Request accepted for processing, but not completed yet.|
|**203 Non-Authoritative Information**|Modified Info|Response metadata came from another source (proxy).|
|**204 No Content**|No Content|Request succeeded, but nothing is returned in the body.|
|**206 Partial Content**|Partial Response|Only part of the resource is returned (used for file downloads/streaming).|

---

### 🔀 3xx — Redirection

|Code|Meaning|One-line Definition|
|---|---|---|
|**301 Moved Permanently**|Permanent Redirect|Resource has permanently moved to a new URL.|
|**302 Found**|Temporary Redirect|Resource is temporarily at another URL.|
|**304 Not Modified**|Cached Version|Resource hasn't changed; browser uses cached copy.|
|**307 Temporary Redirect**|Preserve Method|Temporary redirect without changing HTTP method.|
|**308 Permanent Redirect**|Preserve Method|Permanent redirect without changing HTTP method.|

---

### ❌ 4xx — Client Errors

|Code|Meaning|One-line Definition|
|---|---|---|
|**400 Bad Request**|Invalid Request|Server cannot understand the request.|
|**401 Unauthorized**|Authentication Required|User must log in or provide valid credentials.|
|**402 Payment Required**|Reserved|Reserved for future use (rarely used).|
|**403 Forbidden**|Access Denied|User is authenticated but not allowed.|
|**404 Not Found**|Resource Missing|Requested resource doesn't exist.|
|**405 Method Not Allowed**|Invalid Method|HTTP method isn't allowed on this route.|
|**408 Request Timeout**|Timeout|Client took too long to send the request.|
|**409 Conflict**|Conflict|Request conflicts with the current resource state.|
|**410 Gone**|Permanently Removed|Resource has been permanently deleted.|
|**413 Payload Too Large**|Body Too Large|Request body exceeds server limit.|
|**415 Unsupported Media Type**|Invalid Format|Server doesn't support the request's content type.|
|**422 Unprocessable Content**|Validation Failed|Request format is correct, but data is invalid.|
|**429 Too Many Requests**|Rate Limited|Too many requests in a short time.|

---

### 💥 5xx — Server Errors

|Code|Meaning|One-line Definition|
|---|---|---|
|**500 Internal Server Error**|Generic Server Error|Unexpected error occurred on the server.|
|**501 Not Implemented**|Not Supported|Server doesn't support the requested functionality.|
|**502 Bad Gateway**|Invalid Upstream|Server received an invalid response from another server.|
|**503 Service Unavailable**|Server Busy|Server is temporarily unavailable or under maintenance.|
|**504 Gateway Timeout**|Upstream Timeout|Another server took too long to respond.|

---

## ⭐ Most Common (Must Know)

- **200** → OK
    
- **201** → Created
    
- **204** → No Content
    
- **301** → Moved Permanently
    
- **302** → Found (Temporary Redirect)
    
- **304** → Not Modified
    
- **400** → Bad Request
    
- **401** → Unauthorized
    
- **403** → Forbidden
    
- **404** → Not Found
    
- **409** → Conflict
    
- **422** → Unprocessable Content
    
- **429** → Too Many Requests
    
- **500** → Internal Server Error
    
- **501** → Not Implemented
    
- **502** → Bad Gateway
    
- **503** → Service Unavailable
    
- **504** → Gateway Timeout