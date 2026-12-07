### 1. Web Server Kya Hai?
**Web server** back-end server par chalne wali aik application hoti hai jo client-side browser se aane wali tamam **HTTP** traffic ko handle karti hai, unhein matlooba pages par route karti hai, aur aakhir mein client-side browser ko response bhejti hai. Web servers aam taur par **TCP ports 80 ya 443** par chalte hain, aur web users ko web application ke mukhtalif hisson se jorne ke sath-sath un ke mukhtalif responses handle karne ke zimmedar hotay hain.
### 2. Workflow Aur Aam HTTP Response Codes
Aik aam web server client-side se HTTP requests accept karta hai aur mukhtalif HTTP responses aur codes ke sath jawab deta hai — jaise successful request ke liye 200 OK, na milne walay pages ki request par 404 NOT FOUND, restricted pages tak access mangne par 403 FORBIDDEN, waghera.
Screenshot mein dikhaye gaye aam **HTTP response codes**:
 * **Successful responses:**
   * **200 OK:** Request kamyab ho gayi.
 * **Redirection messages:**
   * **301 Moved Permanently:** Mangay gaye resource ka URL hamesha ke liye badal diya gaya hai.
   * **302 Found:** Mangay gaye resource ka URL aarzi tor par badla gaya hai.
 * **Client error responses:**
   * **400 Bad Request:** Invalid syntax ki wajah se server request samajh nahi saka.
   * **401 Unauthorized:** Page tak access karne ki unauthenticated koshish.
   * **403 Forbidden:** Client ke paas is content tak access ke rights nahi hain.
   * **404 Not Found:** Server ko mangaya gaya resource nahi mil saka.
   * **405 Method Not Allowed:** Request method server ko maloom hai lekin disable hai aur istemal nahi ho sakta.
   * **408 Request Timeout:** Kuch servers idle connection par yeh response bhejtay hain, chahe client ki pehle koi request na bhi ho.
 * **Server error responses:**
   * **500 Internal Server Error:** Server kisi aisi situation se dochar hua hai jisay handle karna usay nahi aata.
   * **502 Bad Gateway:** Request handle karne ke liye zaroori response hasil karne ke waqt server (gateway ke tor par kaam kartay huay) ko invalid response mila.
   * **504 Gateway Timeout:** Server gateway ke tor par kaam kar raha hai aur waqt par response hasil nahi kar saka.
### 3. Input, Routing, Aur curl Ki Misalein
Web servers HTTP requests ke andar mukhtalif qisam ka user input bhi accept kartay hain — jin mein text, **JSON**, aur binary data (jaise file uploads ke liye) shamil hain. Jab web server ko web request milti hai, toh woh usay us ki destination par route karne, us request ke liye zaroori processes chalane, aur response client-side par user ko wapas bhejne ka zimmedar hota hai. Woh pages aur files jinhein web server process karta hai aur jin par traffic route hoti hai, woh web application core files hoti hain.
 * **Headers Dekhna (curl -I):**
   Linux terminal mein curl utility ke sath -I flag (jo headers dikhata hai) istemal kar ke page request karne ki misal:
   curl -I [https://academy.hackthebox.com](https://academy.hackthebox.com) -> HTTP/2 200, date: Tue, 15 Dec 2020 19:54:29 GMT, content-type: text/html; charset=utf-8 waghera.
 * **Source Code Dekhna (curl):**
   Jabke curl [https://academy.hackthebox.com](https://academy.hackthebox.com) ki command webpage ka source code (<!doctype html>...) dikhati hai.
### 4. Web Server Ki Aqsam Aur Custom/Popular Options
Web applications chalane ke liye bohot si web server types istemal ho sakti hain. Un mein se zyada tar complex HTTP requests handle kar sakti hain aur aam taur par free hoti hain. Hum **Python**, **JavaScript**, aur **PHP** jaisi languages istemal kar ke apna basic web server bhi khud bana saktay hain, lekin har language ke liye aik mashhoor web application hoti hai jo bari web traffic handle karne ke liye optimized hoti hai — jis se apna web server banane mein waqt bachta hai.
### Pentester / Red Teamer Ke Lihaz Se Kaam Ki Baat
 * Jab kisi target par test karo toh HTTP status codes (200, 301/302, 401/403, 404, 405, 500) aur response headers par nazar rakho — aksar 403 vs. 200, 405 allowed methods, ya 500 errors se hidden paths, methods, ya server behavior ke ahem isharay mil jatay hain.

---

### Q

400 or 404 response aik jaisy hain jo taab aaty hain jab user ny koi aisi cheez ki request ki hoo jo server pr exist hi nhi krti, phir 401 or 403 aik jaisy hain jis main users ko permission nhi hoti woh content dekhny ki, 405 Method not allowed wala response kabhi dekha too nhi hai magar jab ajye too Burpsuite ky zariye method change kr lein gy GET sy POST. Phir aati hai 500 jis sy pata chalta hai ky hamari request ny kuch server main garbar ki (yeh response as a hacker or pentester faida mand hoo skta hai) or 502 or 504 sy yeh pata chal jata hai ky server gateway ky toor pr kaam kr rha hai. Isky ilawa jo tumny 301 or 302 ki misal di woh kuch samj nhi ayi woh zara example ky sath samjao

### A

Tumne in codes ko apne andaz mein bohot acha pakra hai, lekin in mein **do-teen choti-choti aur ahem corrections** hain jinhein clear kar lena behtar hai taake testing mein dhoka na khayo.

### 1. Tumhari Samajh Ki Choti Si Tuning
 * **400 Bad Request vs. 404 Not Found:**
   Yeh dono aik jaisay nahi hain. **404 Not Found** tab aata hai jab requested resource server par milta/exist nahi karta, jabke **400 Bad Request** tab aata hai jab request ki syntax ya format hi kharab/invalid ho (misal ke tor par malformed JSON, invalid parameter format, ya request jo server samajh na sakay).
 * **401 Unauthorized vs. 403 Forbidden:**
   In ka vibe milta-julta zaroor hai ke access nahi mila, lekin farq yeh hai ke **401 Unauthorized** aksar tab aata hai jab authentication/login hi na hua ho (unauthenticated attempt), jabke **403 Forbidden** tab aata hai jab client ke paas us content tak access ke rights/permission na hon.
 * **405 Method Not Allowed Aur Burp Suite:**
   Bilkul sahi pakra — jab 405 aaye ke yeh method disabled/allowed nahi hai, toh Burp Suite Repeater mein request method badal kar (GET ko POST, PUT, PATCH, DELETE, waghera kar ke) check karna aik zabardast practical move hai.
 * **500 Internal Server Error:**
   Bilkul! Jab server kisi aisi situation mein phans jaye jisay handle karna usay nahi aata, toh pentester ke liye yeh bohot kaam ka signal ho sakta hai ke hamari input/request ne back-end logic ya query/parser ko hila diya hai — wahan se injection, edge-case bug, ya error behavior ke clues mil saktay hain.
 * **502 Bad Gateway vs. 504 Gateway Timeout:**
   Dono mein gateway/proxy/upstream ka zikar aata hai: **502** tab aata hai jab gateway ko upstream/backend se invalid response milay, aur **504** tab aata hai jab gateway ko waqt par response na milay (timeout ho jaye).
### 2. 301 Moved Permanently Aur 302 Found Ki Misal
In dono ka matlab hai **redirect** — yani server kehta hai ke *"jo page/address tumne manga hai, woh yahan nahi balkay kisi aur URL par bheja ja raha hai"*.
#### 301 Moved Permanently (Hamesha Ke Liye Badal Jana)
 * **Matlab:** Us URL ka pata **permanently (hamesha ke liye)** change ho chuka hai.
 * **Misal:** Socho pehle kisi website ka purana address [http://example.com/old-page](http://example.com/old-page) tha, aur ab company ne hamesha ke liye usay [https://example.com/new-page](https://example.com/new-page) kar diya.
 * Jab user purane URL par jata hai, toh server **301** deta hai aur Location header mein naya URL deta hai; browser khud-ba-khud naye URL par chala jata hai, aur search engines/browsers bhi aage ke liye naye URL ko main address maante hain.
#### 302 Found (Aarzi / Temporary Taur Par Badal Jana)
 * **Matlab:** Us URL ka pata **temporarily (aarzi tor par)** badla gaya hai.
 * **Misal:** Socho kisi website par [http://example.com/dashboard](http://example.com/dashboard) hai, lekin tum abhi login nahi ho. Server tumhe aarzi tor par [http://example.com/login](http://example.com/login) par bhej deta hai — kyunkay login ke baad tum wapas dashboard par aa sako ge, is liye yeh redirection **permanent** nahi balkay **temporary** (302) hai.
### Pentester / Red Teamer Ke Lihaz Se Choti Si Baat
Jab Burp Suite mein **301 ya 302** dikhay, toh hamesha response ke **Location header** par nazar rakho — wahan se pata chalta hai ke request kis naye path/page/subdomain par redirect ho rahi hai, aur kabhi kabhi wahi redirect hidden routes ya auth flows ka rasta dikha deta hai.

---

### 1. Apache
**Apache** (ya httpd) internet par sab se aam web server hai, jo tamam internet websites mein se **40% se zyada** ko host karta hai. Yeh aam taur par zyada tar **Linux** distributions mein pehle se installed aata hai aur **Windows** aur **macOS** servers par bhi install kiya ja sakta hai.
 * **Languages Aur Modules:** Apache aam taur par web application development ke liye **PHP** ke sath istemal hota hai, lekin yeh .NET, Python, Perl jaisi languages aur **CGI** ke zariye Bash jaisi OS languages ko bhi support karta hai. Users functionality barhane aur mazeed languages support karne ke liye mukhtalif Apache modules install kar saktay hain — maslan PHP serve karne ke liye back-end server par PHP install karne ke sath-sath Apache ke liye mod_php module bhi install karna hoga.
 * **Open-Source Aur Istemal:** Apache aik **open-source** project hai, jis ke source code tak community users access kar ke issues fix kar saktay hain aur vulnerabilities dhoondh saktay hain. Isay exploitation se mehfooz rakhne ke liye achi tarah maintain aur baqaedgi se patch kiya jata hai. Is ki documentation bhi bohot achi hai, jis se web server ke mukhtalif hisson ka istemal aur configuration aasan hoti hai. Apache aam taur par startups aur choti companies istemal karti hain kyunke is par develop karna seedha/straightforward hai, phir bhi kuch bari companies — jaise **Apple**, **Adobe**, aur **Baidu** — bhi isay istemal karti hain.
### 2. NGINX
**NGINX** internet par doosra sab se aam web server hai, jo tamam internet websites mein se taqreeban **32%** ko host karta hai. NGINX kam memory aur CPU load ke sath bohot si concurrent web requests serve karne par focus karta hai, jis ke liye yeh **async architecture** istemal karta hai. Is se NGINX duniya bhar ki mashhoor web applications aur top businesses ke liye aik bohot reliable web server ban jata hai — isi wajah se high-traffic websites mein yeh sab se mashhoor web server hai, jahan taqreeban **66%** top 100,000 websites NGINX istemal karti hain.
 * **Open-Source Aur Misalein:** NGINX bhi free aur open-source hai, jis se pehle bayan kiye gaye tamam faiday (security aur reliability waghera) miltay hain. Kuch mashhoor websites jo NGINX istemal karti hain: **Google**, **Facebook**, **Twitter**, **Cisco**, **Intel**, **Netflix**, **HackTheBox**.
### 3. IIS
**IIS (Internet Information Services)** internet par teesra sab se aam web server hai, jo tamam internet websites mein se taqreeban **15%** ko host karta hai. IIS ko Microsoft ne banaya aur maintain karta hai, aur yeh mostly **Microsoft Windows Servers** par chalta hai. IIS aam taur par **.NET** framework mein bani web applications ko host karne ke liye istemal hota hai, lekin PHP jaisi doosri languages mein bani web apps ya FTP jaisi doosri services ko host karne ke liye bhi istemal ho sakta hai. Is ke ilawa IIS **Active Directory** integration ke liye bohot achay se optimized hai aur is mein **Windows Auth** jaise features shamil hain jo Active Directory ke zariye users ko authenticate kar ke unhein web applications mein khud-ba-khud sign in karne ki sahoolat dete hain.
 * **Enterprise Istemal Aur Misalein:** Agarche yeh sab se zyada mashhoor web server nahi hai, lekin bohot si bari organizations IIS ko apna web server banati hain. Un mein se bohot si ke back-end par **Windows Server** hota hai aur woh apni organization ke andar **Active Directory** par bohot depend kartin hain. Kuch mashhoor websites jo IIS istemal karti hain: **Microsoft**, **Office365**, **Skype**, **Stack Overflow**, **Dell**.
In 3 web servers ke ilawa aur bhi bohot se aam istemal hone wale web servers hain — jaise **Java** web applications ke liye **Apache Tomcat**, aur back-end par **JavaScript** se bani web applications ke liye **NodeJS**.
### 4. Screenshot Ke Neeche Diye Gaye Question 1 Ka Jawab
Sawal poochta hai: *"If a web server returns an HTTP code 201, what does it stand for?"*
HTTP mein 201 status code ka matlab **Created** hota hai (yani request kamyab hui aur is ke nateeje mein koi naya resource create/ban gaya):
Created
### Pentester / Red Teamer Ke Lihaz Se Kaam Ki Baat
 * Jab response headers ya behavior se pata chale ke target **Apache**, **NGINX**, ya **IIS** par chal raha hai, toh tumhe OS (Linux vs. Windows Server), default behaviors, configuration/module quirks, aur auth/routing patterns ka aik behtar andaza mil jata hai.

Agle section mein jane se pehle sirf yeh 2 baatein mind mein rakho:
 1. Agar kisi endpoint par GET ke bajaye POST bhejne par 405 ke bajaye 200/201 ya naya response aaye, toh wahan attack surface khul sakta hai.
 2. Headers aur behavior se agar IIS nazar aaye toh Windows/Active Directory context zehen mein rakho, aur Apache/NGINX dikhay toh Linux/web-app context rakho.
