### HTTP Headers Kya Hain?

HTTP headers client aur server ke darmiyan extra information bhejne ke kaam aate hain. Har header mein `Header-Name: value` ki form hoti hai (naam ke baad colon `:` aur phir ek ya zyada values aati hain).

Module mein headers ko 5 categories mein baanta gaya hai:

1. **General Headers**


2. **Entity Headers**


3. **Request Headers**


4. **Response Headers**


5. **Security Headers**



> **RFC Note:** Yeh 5-way division purani HTTP/1.1 specification (**RFC 2616**) se aayi hai. Baad mein RFC 7230–7235 aur 2022 mein **RFC 9110** ne isko update karke function ke hisaab se group kiya, lekin seekhne aur samajhne ke liye yeh categories abhi bhi bohot kaam aati hain.
> 
> 

---

### 1. General Headers

Yeh headers requests aur responses dono mein aate hain aur message ke context (waqt, connection, caching) ke baare mein batate hain, na ke uske andar ke content ke baare mein:

| Header | Example | Kaam / Matlab |
| --- | --- | --- |
| **Date** | `Date: Wed, 16 Feb 2022 10:38:44 GMT` | Batata hai message kab bana; behtar hai ke time **UTC** mein ho.

 |
| **Connection** | `Connection: close` | Batata hai ke request ke baad connection open rahe ya band ho: `close` se connection khatam hota hai, `keep-alive` se aage data/input ke liye khula rehta hai.

 |
| **Cache-Control** | `Cache-Control: no-store` | Batata hai browser ya proxy response ko cache kare ya nahi; tokens ya personal data ke liye `no-store` zaroori hai taake disk ya shared cache mein save na ho.

 |

---

### 2. Entity Headers

Yeh headers transfer hone wale data/content ki description dete hain—aksar responses aur `POST` / `PUT` requests mein milte hain. RFC 9110 inhe *representation header fields* kehta hai, lekin practical mein purana naam bhi kaafi chalta hai:

| Header | Example | Kaam / Matlab |
| --- | --- | --- |
| **Content-Type** | `Content-Type: text/html` | Data ka media type batata hai (jaise `text/html`, `application/json`, `application/octet-stream`) aur saath encoding (`charset=UTF-8`) bhi aa sakti hai.

 |
| **Content-Length** | `Content-Length: 345` | Body/entity ka size bytes mein batata hai; server is se samajhta hai ke body se kitna data parhna hai.

 |
| **Content-Encoding** | `Content-Encoding: gzip` | Batata hai ke size kam karne ya transform karne ke liye kaunsi compression/encoding (jaise `gzip`) apply hui hai.

 |
| **Transfer-Encoding** | `Transfer-Encoding: chunked` | HTTP/1.1 mein body bhejne ka transfer method batata hai; `chunked` se data tukron mein stream hota hai bina pehle se total length jaane. **Pentest tip:** Proxy aur server ke darmiyan `Transfer-Encoding` aur `Content-Length` ki galat handling **HTTP Request Smuggling** ki badi wajah banti hai.

 |
| **Boundary** | `Content-Type: multipart/form-data; boundary=64e47b8540` | Jab ek message mein multiple parts hon (jaise file/form upload), to yeh marker/separator batata hai ke har part kahan se alag ho raha hai.

 |

---

### 1. Request Headers

Yeh headers client (browser, cURL, ya app) request ke saath server ko bhejta hai. RFC 9110 inhe alag-alag jagah define karta hai (jaise `Host` RFC 9110 §7.2, `Accept` content negotiation mein, `Authorization` HTTP Authentication mein, `Cookie` RFC 6265 mein, aur `Referer` / `User-Agent` Request Context Fields mein).

| Header | Example | Kaam Aur Pentest Note |
| --- | --- | --- |
| **Host** | `Host: [www.inlanefreight.com](https://www.inlanefreight.com)` | Batata hai kis domain ya IP par resource maanga ja raha hai. Ek hi server par multiple sites host ho sakti hain, isliye enumeration aur **Host Header Injection** ke liye yeh bohot ahem hai.

 |
| **User-Agent** | `User-Agent: curl/7.72.0` | Client ki detail (browser, version, OS) batata hai.

 |
| **Referer** | `Referer: [http://www.google.com/](http://www.google.com/)` | Batata hai user kis page/link se aaya hai. Is par blind bharosa khatarnak ho sakta hai kyunki yeh aasani se spoof/manipulate ho jata hai.

 |
| **Accept** | `Accept: */*` | Batata hai client kaunse media types accept kar sakta hai (comma se separated); `*/*` ka matlab har type allowed hai.

 |
| **Cookie** | `Cookie: PHPSESSID=u948s4f8a...` | Client aur server par stored `name=value` pairs bhejta hai taake session/identity barkarar rahe. Ek header mein multiple cookies semicolon (`;`) se alag hoti hain.

 |
| **Authorization** | `Authorization: Basic dXNlcjpwYXNz` | Client identification ka tareeqa (jaise `Basic`, `Bearer` API tokens, `Digest`). Cookie ki tarah browser khud attach nahi karta balkay har request par generate/send kiya jata hai.

 |
| **X-Forwarded-For** | `X-Forwarded-For: 203.0.113.5` | Proxies ya load balancers lagate hain taake asli client IP record ho sake. Kyunki yeh client-controlled ho sakta hai, aksar IP-based access control, rate limiting, ya blacklist bypass karne mein kaam aata hai.

 |

> **IANA Note:** Sab registered HTTP headers ki official aur updated list **IANA HTTP Field Name Registry** mein milti hai.
> 
> 

---

### 2. Response Headers

Yeh headers server response ke saath client ko bhejta hai. RFC 9110 mein `Location`, `Server`, `Allow`, `Retry-After` Response Context Fields mein aate hain, jabke `Set-Cookie` RFC 6265 aur `WWW-Authenticate` HTTP Authentication mein defined hain.

| Header | Example | Kaam Aur Pentest Note |
| --- | --- | --- |
| **Server** | `Server: Apache/2.4.41 (Ubuntu)` | Web server aur uske version/OS ki information deta hai. Information disclosure kam karne ke liye hardening mein isko hide ya generic rakha jata hai.

 |
| **Location** | `Location: [https://www.inlanefreight.com/login](https://www.inlanefreight.com/login)` | Redirect status codes (jaise `302`) ke saath aata hai aur batata hai resource kahan milega. Agar target unvalidated user input se bane, to **Open Redirect** vulnerability ho sakti hai.

 |
| **Set-Cookie** | `Set-Cookie: PHPSESSID=...; Secure; HttpOnly; SameSite=Strict` | Server client ko cookie set karne ke liye bhejta hai (format `Cookie` header jaisa hi hota hai). Security flags: `Secure` (sirf HTTPS), `HttpOnly` (JS se access nahi, XSS se cookie theft kam hoti hai), aur `SameSite` (`Strict`, `Lax`, `None` — cross-site requests ko limit karke **CSRF** defense mein madad deta hai).

 |
| **WWW-Authenticate** | `WWW-Authenticate: Basic realm="localhost"` | Batata hai resource ke liye kaunsi authentication required hai; aksar `401 Unauthorized` status code ke saath aata hai.

 |

---

### 1. Security Headers

Yeh response headers browser ko extra security rules aur policies dete hain (jaise **OWASP Secure Headers Project** mein bataya jata hai).

| Header | Example | Kaam Aur Pentest Note |
| --- | --- | --- |
| **Content-Security-Policy (CSP)** | `Content-Security-Policy: script-src 'self'` | Batata hai browser kaunse external sources/scripts load kar sakta hai (jaise `'self'` se sirf apni domain). Is se **XSS** attacks rokne mein madad milti hai.

 |
| **Strict-Transport-Security (HSTS)** | `Strict-Transport-Security: max-age=31536000` | Browser ko majboor karta hai ke woh HTTP ke bajaye hamesha **HTTPS** use kare. Is se network sniffing aur sensitive data/passwords ke leak ka khatra kam hota hai.

 |
| **X-Content-Type-Options** | `X-Content-Type-Options: nosniff` | Browser ko kehta hai ke `Content-Type` ko strictly follow kare aur khud se MIME type guess (sniff) na kare. Purane browsers mein MIME sniffing file upload aur stored XSS ki wajah banti rahi hai.

 |
| **X-Frame-Options** | `X-Frame-Options: DENY` | Batata hai page `<frame>`, `<iframe>`, ya `<object>` ke andar load ho sakta hai ya nahi, taake **Clickjacking** se bacha ja sake. Ab iski jagah `frame-ancestors` (CSP mein) zyada modern hai, lekin purane browsers ke liye abhi bhi kaam aata hai.

 |
| **Access-Control-Allow-Origin** | `Access-Control-Allow-Origin: [https://www.inlanefreight.com](https://www.inlanefreight.com)` | **CORS** (Cross-Origin Resource Sharing) ka hissa hai; batata hai kaunsi origins cross-origin response parh sakti hain. Galat config (jaise user `Origin` ko blind reflect karna ya `*` ke saath credentials) **CORS** vulnerabilities banati hai.

 |
| **Referrer-Policy** | `Referrer-Policy: origin` | Batata hai browser `Referer` header mein kitni detail bheje (jaise `origin`). Is se browsing ke dauran sensitive URLs/info leak hone se bachaya ja sakta hai.

 |

> **Note:** Yeh sirf common headers ki chhoti si list hai; custom headers bhi ho sakte hain, aur mukammal list **IANA** registry mein milti hai.
> 
> 

---

### 2. `cURL` Mein Headers Aur Flags (`-v`, `-I`, `-i`, `-H`, `-A`)

* **`-v` (verbose):** Poori request aur response details (headers + info) dikhata hai.


* **`-I` (HEAD request):** Sirf `HEAD` request bhejta hai aur response headers dikhata hai (body nahi aati).


* **`-i` (include):** Normal request bhejta hai aur output mein response headers **aur** response body (HTML/code) dono dikhata hai.


* **`-H` (header):** Request mein koi bhi custom header bhejne ke liye use hota hai (jaise `curl -H "X-Custom: 123" ...`).


* **`-A` (user-agent):** `User-Agent` badalne ke liye short flag hai, jaise:
```bash
curl https://www.inlanefreight.com -A "Mozilla/5.0"

```


(Note: `User-Agent` ya `Cookie` ke liye apne dedicated flags bhi hote hain, jo aage sections mein aayenge.)



---

### 3. Browser DevTools

* Browser mein DevTools khol kar **Network** tab mein jaane se page ki mukhtalif requests aur unki details nazar aati hain.


* Kisi request par click karke **Headers** tab mein request aur response headers organized form mein milte hain, aur **Raw** button se raw format bhi dekha ja sakta hai.


* **Cookies** tab mein request/response ki cookies dekhi ja sakti hain (jinki mazeed tafseel aage aane wale section mein hai).
