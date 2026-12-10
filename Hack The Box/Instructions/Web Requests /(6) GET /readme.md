### 1. GET Requests Aur Browser Behavior

* Jab hum kisi URL par jaate hain to browser by default **`GET`** request bhejta hai taake wahan host resources mil sakein.


* Pehla page milne ke baad browser mukhtalif HTTP methods ke zariye aur requests bhi bhej sakta hai, jinhe browser DevTools ke **Network** tab mein dekha ja sakta hai.


* **Practice Tip:** Kisi bhi website par ja kar Network tab monitor karne se samajh aata hai ke page backend se kaise baat karta hai—jo web assessment aur bug bounty mein bohot kaam aata hai.



---

### 2. HTTP Basic Auth Kya Hai?

* Section ke aakhir mein aane wali exercise mein username aur password ka prompt aata hai.


* Normal login forms se hat kar (jo `POST` parameters waghera se web app mein validate hote hain), **Basic HTTP Authentication** ko web server khud handle karta hai taake kisi khaas page ya directory ko protect kiya ja sake bina web app se direct interact kiye.


* Is example mein valid credentials `admin:admin` diye gaye hain.



---

### 3. `cURL` Ke Zariye Basic Auth Ka Tariqa

Agar hum bina credentials ke headers (`-i`) ke saath request bhejte hain:

```bash
curl -i http://<SERVER_IP>:<PORT>/

```

* Server `401 Authorization Required` status aur `WWW-Authenticate: Basic realm="Access denied"` header bhejta hai, saath body mein `Access denied` aata hai—is se confirm hota hai ke **Basic HTTP Auth** chal rahi hai.



Credentials bhejne ke do tareeqe hain:

1. **`-u` flag ke saath:**
```bash
curl -u admin:admin http://<SERVER_IP>:<PORT>/

```


Is se authenticated page/HTML response mil jata hai.


2. **URL ke andar `username:password@` format ke saath:**
```bash
curl http://admin:admin@<SERVER_IP>:<PORT>/

```


Yeh wahi *User Info* wala URL hissa hai jo pehle section mein aaya tha; isko `cURL` ya browser dono mein use karke access liya ja sakta hai.



* **Exercise Note:** Agar aap upar wali request mein `-i` laga kar dekhein, to aapko maloom ho jayega ke authenticated response aur unauthenticated (`401`) response mein headers aur status ke lihaz se kya farq aata hai.

* ---

### 1. HTTP Authorization Header Aur Base64

Jab hum `curl -v` ke saath Basic Auth use karte hain:

```bash
curl -v http://admin:admin@<SERVER_IP>:<PORT>/

```

To outgoing request (`>`) mein yeh header bheja jata hai:

```http
Authorization: Basic YWRtaW46YWRtaW4=

```

* `YWRtaW46YWRtaW4=` asal mein `admin:admin` ki **Base64 encoded** value hai (encoding hai, encryption nahi).
* Agar modern auth (jaise JWT) ho to aam tor par `Authorization: Bearer <token>` aata hai.

### 2. `-H` Flag Se Manually Header Bhejna

Credentials URL ya `-u` mein dene ke bajaye hum `-H` flag se seedha `Authorization` header bhi set kar sakte hain:

```bash
curl -H 'Authorization: Basic YWRtaW46YWRtaW4=' http://<SERVER_IP>:<PORT>/

```

* Ek se zyada headers bhejne hon to `-H` flag ko multiple baar use kiya ja sakta hai.
* Aaj kal zyada tar web apps PHP ya kisi backend login form ke zariye `POST` request se auth karti hain aur session maintain karne ke liye cookie deti hain.

### 3. GET Parameters Aur City Search

Authenticated hone ke baad City Search page par koi term likhne par backend ko request jaati hai, jaise `search.php?search=le`—jisme `search=le` ek **GET parameter** hai.

* **Network Tab Shortcut:** `CTRL + SHIFT + E` se Network tab khul jata hai.
* **Purani Requests Clear Karna:** Upar left side wale trash icon par click karke purani requests saaf ki ja sakti hain taake naye search ki requests aasani se dikhein.
* Backend endpoint (`search.php`) ko direct call karne par aksar HTML layout ke bajaye raw data ya JSON format mein result milta hai.

### 4. DevTools Se `Copy as cURL` Aur `Copy as Fetch`

Network tab mein kisi request par right-click karke hum aasani se do kaam kar sakte hain:

* **Copy > Copy as cURL:** Poori command copy hokar terminal mein chalai ja sakti hai (jaise `curl 'http://<SERVER_IP>:<PORT>/search.php?search=le' -H 'Authorization: Basic YWRtaW46YWRtaW4='`). Zaroorat na ho to extra headers hata kar sirf zaroori auth header rakha ja sakta hai.
* **Copy > Copy as Fetch:** JavaScript `Fetch` command copy hoti hai. Browser mein `CTRL + SHIFT + K` daba kar **Console** tab kholo, command paste karke Enter dabao, aur response par click karke uski details parhi ja sakti hain.
