### Web Application Layout

Koi bhi do web applications bilkul aik jaisi nahi hotin. Businesses mukhtalif maqasid aur audiences ke liye web apps banatay hain. In ka design aur programming alag hoti hai, aur back-end infrastructure bhi kai tareeqon se set kiya ja sakta hai. Is liye yeh samajhna zaroori hai ke web apps behind the scenes kaise chalti hain, in ka structure aur components kya hain, aur company ke infrastructure mein inhein kaise set kiya jata hai.

Web application layout mein mukhtalif layers hoti hain, jin ka khulasa **teen main categories** mein kiya ja sakta hai:

| Category | Matlab / Description |
| --- | --- |
| **Web Application Infrastructure** | Un zaroori components (jaise database, servers) ka structure batati hai jo web app ko sahi tareeqay se chalane ke liye chahiye hotay hain. Kyunke web app alag server par bhi chal sakti hai, is liye yeh janna zaroori hai ke usay kis database server ko access karna hai. |
| **Web Application Components** | Un tamam hisson ki numaindagi karte hain jin se web app interact karti hai. Inhein **UI/UX**, **Client**, aur **Server** components mein taqseem kiya jata hai. |
| **Web Application Architecture** | Web app ke mukhtalif components ke darmiyan mojood tamam **relationships (aapasi talluqat)** par mushtamil hoti hai. |

---

### Web Application Infrastructure (4 Aam Models)

Web applications mukhtalif infrastructure setups ya **models** istemal kar sakti hain. Sab se aam setups ko **chaar types** mein rakha ja sakta hai:

* **Client-Server**
* **One Server**
* **Many Servers - One Database**
* **Many Servers - Many Databases**

---

### Client-Server Model

Web applications aksar **client-server model** apnati hain. Is model mein aik server web application ko host karta hai aur un tamam clients ko distribute/faraham karta hai jo usay access karne ki koshish karte hain.

Is model mein web applications ke **do tarah ke components** hotay hain:

* **Front-end components:** Jo aam taur par **client-side (browser)** par interpret aur execute hotay hain.
* **Back-end components:** Jo aam taur par **hosting server** par compile, interpret, aur execute hotay hain.

#### Kaam Karne Ka Tareeqa (Step-by-Step Flow)

* Jab koi client web application ke **URL** (web address, jaise `[https://www.acme.local](https://www.acme.local)`) par jata hai, toh server web app ka main interface (**UI**) istemal karta hai.
* Jab user kisi button par click karta hai ya kisi khas function ki request karta hai, toh browser server ko aik **HTTP web request** bhejta hai.
* Server is request ko samajhta hai aur usay poora karne ke liye zaroori kaam karta hai — jaise user ko login karna, shopping cart mein item dalna, ya kisi doosray page par le jana.
* Jab server ke pas zaroori data aa jata hai, toh woh result wapas client ke browser ko bhejta hai, jo us result ko insaan ke parhne/samajhne layak shakal mein dikhata hai.

Hum jis website (**Hack The Box**) ke sath abhi interact kar rahe hain, woh bhi aik web application hai — jise Hack The Box (webserver) ne develop aur host kiya hai, aur hum apne web browser (client) ke zariye usay access aur use kar rahe hain.

Taham, bawajood is ke ke zyada tar web applications **client-server front-back end architecture** istemal karti hain, in ke design implementations mein bohot tanawwu (variety) hoti hai.

---

### Pentester Ke Lihaz Se Choti Si Kaam Ki Baat

Jab browser se **HTTP web request** server ke pas jaati hai, toh wohi request hamara main playground hoti hai — jahan hum parameters, headers, tokens, aur user inputs ko dekh aur test kar saktay hain.

---

### 1. One Server Model

Is architecture mein poori web application — ya phir kai web applications aur un ke tamam components, **database samet** — sirf **aik hi server** par host kiye jatay hain. Halanke yeh design seedha aur implement karne mein aasan hota hai, lekin security ke lihaz se sab se **risky** design hai.

* Agar is server par host kisi aik bhi web application ko compromise kar liya jaye, toh tamam web applications ka data compromise ho jayega. Yeh design *"all eggs in one basket"* wali misal hai — kyunke agar koi aik app bhi vulnerable nikli, toh poora webserver hi vulnerable ho jata hai.
* Is ke ilawa, agar kisi bhi wajah se webserver down ho jaye, toh masla hal hone tak tamam host shuda web applications bilkul **inaccessible** ho jati hain.

---

### 2. Many Servers - One Database Model

Is model mein database ko us ke apne alag **database server** par rakh diya jata hai, aur web applications ka hosting server data store aur retrieve karne ke liye us database server ko access karta hai. Jab tak database apne alag database server par ho, isay *many-servers to one-database* ya *one-server to one-database* ke tor par dekha ja sakta hai.

* Is model ke zariye kai web applications aik hi database ko access kar ke **baghair data sync kiye** aik hi data istemal kar sakti hain. Yeh web apps aik hi main application ki replications (primary/backup) ho sakti hain, ya alag web apps ho sakti hain jo common data share karti hain.
* Security ke point of view se is model ka sab se bara faida **segmentation** hai — jahan har main component alag-alag host hota hai. Agar aik webserver compromise ho jaye toh doosray webservers direct mutasir nahi hotay. Isi tarah agar database compromise ho jaye (maslan SQL injection ke zariye), toh web application khud direct mutasir nahi hoti. Taham segmentation ke baad bhi **access control** zaroori hota hai — maslan web app ko sirf utne hi data ki rasai dena jitna us ke normal kaam ke liye zaroori hai.

---

### 3. Many Servers - Many Databases Model

Yeh model **Many Servers, One Database** ke upar hi banta hai. Farq yeh hai ke database server ke andar **har web application ka data alag database** mein host hota hai. Web application sirf apna private data aur woh common data access kar sakti hai jo web apps ke darmiyan shared ho. Is mein har web app ka database us ke apne alag database server par bhi rakha ja sakta hai.

* Yeh design **redundancy** (backup/continuity) ke liye bhi khoob istemal hota hai — agar koi webserver ya database offline jaye, toh backup us ki jagah chal paray taake downtime kam se kam rahay. Halanke isay implement karna zyada mushkil ho sakta hai aur isay sahi chalane ke liye **load balancers** jaise tools ki zaroorat par sakti hai, lekin proper access control aur asset segmentation ki wajah se yeh **security ke lihaz se behtareen choices** mein se aik hai.

In models ke ilawa doosray web application models bhi mojood hain — jaise **serverless web applications** ya **microservices** istemal karne wali web applications.

---

### Pentester Ke Lihaz Se Kaam Ki Baat

* **One Server** mein aik jagah kamzor kari (jaise arbitrary file read/write ya RCE) poori duniya ke liye bara khatra ban sakti hai.
* **Many Servers - Many Databases** mein agar tumhein aik app mein flaw mil bhi jaye, toh doosri app ya doosray database tak pohnchne ke liye **lateral movement / privilege / access control bypass** samajhna paray ga kyunke assets segmented hotay hain.
