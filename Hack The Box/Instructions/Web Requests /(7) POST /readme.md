Acha Sawal hai. Yeh **POST** ka section web penetration testing mein bohot ahem hai kyunki login forms, file uploads, aur sensitive/extra data aksar `POST` requests ke zariye bheje jaate hain. Roman Urdu mein isko saaf aur aasan tarike se dekhte hain.

### 1. GET Aur POST Mein Farq Aur POST Ke 3 Fayde

`GET` mein parameters URL ke andar jaate hain, jabke **`POST`** mein user parameters **HTTP Request body** mein bheje jaate hain. Iske 3 main fayde hain:

* **Lack of Logging:** Agar koi bari file upload ho rahi ho, to URL ke zariye aane par server logs mein poori file/path record hona efficient nahi hota; body mein jaane se yeh masla kam hota hai.
* **Less Encoding Requirements:** URLs share karne ke liye bane hote hain aur aise characters tak limited hote hain jo letters mein convert ho sakein. `POST` body binary data bhi accept kar sakti hai, isliye sirf parameter separators jaise characters ko encode karna parta hai.
* **More Data Can Be Sent:** Browsers (Chrome/Firefox/IE), servers (IIS/Apache/nginx), CDNs (Fastly/Cloudfront/Cloudflare), aur URL shorteners (bit.ly/amzn.to) sabki URL length limits mukhtalif hoti hain. Aam tor par URL ko `2,000` characters se kam rakha jata hai, jabke `POST` body se zyada data bheja ja sakta hai.

---

### 2. Login Forms Aur Network Tab Se Request Dekhna

* Is section ki exercise mein HTTP Basic Auth ke bajaye ek **PHP login form** diya gaya hai, jisme `admin:admin` se login karke pichle section jaisa search page khulta hai.
* DevTools ka **Network** tab clear karke dubara login karne par kaafi requests dikhti hain.
* External requests chhupane ke liye apne **server IP** se filter kiya ja sakta hai, jis se `POST` request nazar aa jaati hai.
* Request par click karke **Request** tab aur phir **Raw** button dabane se raw body data dikhta hai:
```text
username=admin&password=admin

```



---

### 3. `cURL` Se Manual POST Request Aur Redirects (`-X`, `-d`, `-L`)

`Copy > Copy as cURL` ke ilawa khud se `POST` request banana seekhna bohot zaroori hai:

* **`-X POST`:** Method ko `POST` set karne ke liye.
* **`-d 'username=admin&password=admin'`:** Request body mein `POST` data bhejne ke liye.

Example command:

```bash
curl -X POST -d 'username=admin&password=admin' http://<SERVER_IP>:<PORT>/

```

* Agar response HTML mein login form ke bajaye search page/function ka code aa jaye, to iska matlab login kamyab ho gaya.
* **Redirect Tip (`-L`):** Bohot se login forms successful login ke baad kisi doosre page (jaise `/dashboard.php`) par redirect karte hain. Agar `cURL` se redirect follow karna ho to `-L` flag lagaya jata hai.

---

### 1. Login Ke Baad `Set-Cookie` Hasil Karna

Jab `POST` login kamyab hota hai, to server response headers (`-i` ya `-v` ke saath) mein `Set-Cookie` header bhejta hai taake har request par username/password na dena pare:

```bash
curl -X POST -d 'username=admin&password=admin' http://<SERVER_IP>:<PORT>/ -i

```

Response mein aisi line aati hai:

```http
Set-Cookie: PHPSESSID=c1nsa6op7vtk7kdis7bcnbadf1; path=/

```

Yahan `PHPSESSID` cookie ka naam hai aur `c1nsa6op7vtk7kdis7bcnbadf1` uski value.

---

### 2. `cURL` Mein Cookie Bhejne Ke Do Tareeqe

Valid cookie milne ke baad hum baghair credentials ke authenticated pages (jaise search function) access kar sakte hain:

* **`-b` flag ke saath:**
```bash
curl -b 'PHPSESSID=c1nsa6op7vtk7kdis7bcnbadf1' http://<SERVER_IP>:<PORT>/

```


* **`-H` flag se `Cookie` header bhej kar:**
```bash
curl -H 'Cookie: PHPSESSID=c1nsa6op7vtk7kdis7bcnbadf1' http://<SERVER_IP>:<PORT>/

```



---

### 3. Browser DevTools Se Cookie Change Karke Session Lena

Browser mein bhi wahi cookie set karke baghair login ke access liya ja sakta hai:

* Pehle logout karke login page par aa jao (tab purani/unauthenticated cookie ki wajah se login form dikhega).
* DevTools mein **Storage** tab kholo (`SHIFT + F9`), left pane mein **Cookies** par click karo, aur apni target site select karo.
* Mojooda cookie ki value ko apni authenticated cookie value se badal do—ya right-click karke **Delete All** karo aur `+` icon se nayi cookie add karo:
* **Name:** `=` se pehle wala hissa (`PHPSESSID`)
* **Value:** `=` ke baad wala hissa (`c1nsa6op7vtk7kdis7bcnbadf1`)


* Page refresh (`F5` / `Ctrl + R`) karne par aap authenticated hokar andar pohnch jaoge.

> **Pentest Note:** Kyunki bohot si web applications mein sirf ek valid cookie hi account ka access de deti hai, isliye session cookies ko protect rakhna zaroori hota hai—warna **Cross-Site Scripting (XSS)** jaise attacks mein cookie steal ho sakti hai.
>

---

### 1. JSON POST Request Aur `Content-Type: application/json`

Jab City Search page par koi city search ki jaati hai, to DevTools ke **Network** tab (purani requests clear karne ke baad) mein dikhta hai ke `search.php` ko ek `POST` request ja rahi hai, jiski body JSON mein hoti hai:

```json
{"search":"london"}

```

Kyunki body JSON mein hai, isliye request headers mein `Content-Type: application/json` hota hai—jise request par right-click karke **Copy > Copy Request Headers** se verify kiya ja sakta hai.

---

### 2. `cURL` Se Direct JSON Request Bhejna

Baghair login form ya front-end ke, hum `cURL` se seedha `search.php` ko authenticated cookie (`-b`) aur `Content-Type` header (`-H`) ke saath request bhej sakte hain:

```bash
curl -X POST -d '{"search":"london"}' -b 'PHPSESSID=c1nsa6op7vtk7kdis7bcnbadf1' -H 'Content-Type: application/json' http://<SERVER_IP>:<PORT>/search.php

```

* Response mein `["London (UK)"]` jaisa result mil jata hai.
* Web assessment ya bug bounty mein is tarike se direct endpoint test karna front-end ke muqable kaafi fast hota hai.

---

### 3. Exercise Aur Fetch Ke Zariye Repeat Karna

* **Exercise:** Yahi `cURL` request bina cookie ke ya bina `Content-Type: application/json` header ke bhej kar dekho ke server ka behavior kaise badalta hai (maslan auth na hone ya body ko JSON na samajhne ki wajah se alag response aa sakta hai).
* **Copy as Fetch:** Network tab mein request par right-click karke **Copy > Copy as Fetch** karo, **Console** tab mein code paste karke run karo, aur JSON value badal kar mukhtalif cities search karke dekho.
