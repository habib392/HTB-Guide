### Introduction (Web Applications)

**Web applications** aisi interactive applications hoti hain jo **web browsers** par chalti hain. Yeh aam taur par **client-server architecture** istemal karti hain taake chal saken aur user ki interactions ko handle kar saken. In mein aam taur par **front-end** hissay hotay hain (yani website ka interface ya *"jo user ko nazar aata hai"*) jo **client-side (browser)** par chaltay hain, aur **back-end** hissay hotay hain (web application ka source code) jo **server-side (back-end server/databases)** par chaltay hain.

Is se organizations ko yeh sahoolat milti hai ke woh taqatwar applications host kar saken, jin ke design aur functionality par un ka taqreeban mukammal **real-time control** hota hai, aur sath hi woh poori duniya mein accessible hoti hain. Aam web applications ki kuch misalon mein online email services jaise **Gmail**, online retailers jaise **Amazon**, aur online word processors jaise **Google Docs** shamil hain.

Web applications sirf **Google** ya **Microsoft** jaise baray providers tak mehdood nahi hain, balkay koi bhi web developer inhein bana sakta hai aur kisi bhi aam hosting service par online host kar sakta hai taake internet par koi bhi unhein istemal kar sakay. Isi wajah se aaj poore internet par **millions** web applications mojood hain, jin se rozana **billions** users interact karte hain.

---

### Pentester Ke Lihaz Se Choti Si Kaam Ki Baat

Jab bhi kisi web app ko dekho, toh hamesha **do hisson** mein socho: **Client-side** (browser mein HTML/JS — jahan XSS, client logic, hidden inputs/parameters nazar aatay hain) aur **Server-side** (backend code + database — jahan SQLi, auth, access control, business logic bugs hotay hain).

---

### Web Applications vs. Websites

Purane waqt mein hum aisi **websites** se interact karte thay jo **static** hoti thin aur **real-time** mein tabdeel nahi ho sakti thin. Is ka matlab hai ke purani/traditional websites khas maloomat dikhane ke liye statically banayi jati thin, aur hamare interact karne se woh maloomat nahi badalti thin. Page ka content badalne ke liye developers ko us page ko **manually edit** karna parta tha. Aise static pages mein functions nahi hotay, is liye real-time changes bhi nahi hotay. Is qisam ki website ko **Web 1.0** bhi kehte hain.

Is ke bar-aks, zyada tar websites ab **web applications** ya **Web 2.0** chalati hain, jo user ki interaction ke mutabiq **dynamic content** dikhati hain. Aik aur bara farq yeh hai ke web applications **fully functional** hoti hain aur end-user ke liye mukhtalif kaam/functionalities kar sakti hain, jabke aam websites mein is tarah ki functionality nahi hoti. Purani websites aur web applications ke darmiyan doosray aham farq yeh hain:

* **Modular** hona (hisson/modules mein bana hona)
* Har **display size** par chalna
* Baghair kisi khas optimization ke kisi bhi **platform** par chalna

(Image mein bhi yahi dikhaya gaya hai ke **Website** mein static pages aur sab ke liye aik jaisa view hota hai, jabke **Web App** mein dynamic pages, interactive behavior, login/functionality, aur har user ke liye alag view hota hai.)

Jo simple HTML text main page ya website hoo jis main koi changing na hoo bus sirf text dekhy woh static website hoti hai jabky woh website ya page jis main hum kuch activity jaisy search krna, login krna ya kuch send recieve kr sakein dynamic website hoti hai. Iski aik misal Gmail app hai jis main har user ko apni mails dekhti hain Page ka data database aur backend logic se user ki request/interaction ke mutabiq ban kar aata hai — har user ke liye aik hi static file nahi hoti.

---

### Web Applications vs. Native Operating System Applications

**Native operating system (native OS)** applications ke muqablay mein web applications **platform-independent** hoti hain aur kisi bhi operating system ke browser mein chal sakti hain. Inhein user ke system mein **install** karne ki zaroorat nahi hoti kyunke in ka code aur functionality **remote server** par run hoti hai, is liye user ki hard drive par koi jagah nahi gheerti.

Native OS applications par web applications ka aik aur faida **version unity** hai. Web application use karne walay tamam users aik hi version aur aik hi application istemal karte hain, jise har user ko alag se update bheje baghair lagaataar update aur modify kiya ja sakta hai. Web applications ko aik hi jagah (**webserver**) par update kiya ja sakta hai baghair har platform ke liye alag builds banaye, jis se maintenance aur support ka kharcha bohot kam ho jata hai aur har user ko alag se tabdeeliyan batane ki zaroorat nahi rehti.

Doosri taraf, native OS applications ke web applications par kuch faiday hain — khas kar un ki **operation speed** aur **native OS libraries** aur **local hardware** ko istemal karne ki salahiyat. Kyunke native applications native OS libraries ko use karne ke liye banayi jati hain, is liye woh load aur interact karne mein bohot tez hoti hain. Is ke ilawa native applications aam taur par web applications se zyada capable hoti hain kyunke un ka operating system se gehra integration hota hai yani jaisy photoshop hai woh sirf computer ky OS ky liye yani windows ky liye bnayi gyi hai or windows ky hi hissab sy ius main cheezein add ki gyi hai iss liye unka gehra integration hota hai, woh sirf browser ki capabilities tak mehdood nahi hotin.

Taham, haal hi mein **hybrid** aur **progressive web applications** zyada aam ho rahi hain. Yeh modern frameworks ka istemal kar ke native OS capabilities aur resources ke sath web applications chalati hain, jis se woh aam web applications ke muqablay mein tez aur zyada capable ban jati hain.

---

### Pentester Ke Lihaz Se Choti Si Kaam Ki Baat

Jab bhi kisi **Web 2.0 / Web App** ko dekho, toh samajh lo ke jahan **user interaction + dynamic response** hai, wahan **input** ja raha hai — aur jahan input ja raha hai, wahan validation ya logic ki ghalti ho sakti hai.

---


### 1. Native Operating System Application Kya Hai?

**Native OS application** woh program ya software hota hai jo **khas kisi operating system** (jaise Windows, Linux, Android, ya iOS) ke liye banaya jata hai aur **seedha us OS par install ho kar** chalta hai.

* Misal ke taur par: PC par **VLC Media Player** ya **Photoshop**, ya mobile par **WhatsApp / Free Fire** ka installable app — yeh native OS applications hain.
* Is ke muqablay mein **Gmail** ya **Google Docs** browser mein khultay hain, unhein PC par install nahi karna parta.

### 2. Platform-Independent Kya Hai?

**Platform-independent** ka matlab hai ke koi cheez **kisi aik OS ya device ki qaid mein nahi hai** — jahan bhi browser ho, wahan chal sakti hai.

* Aik hi web app **Windows PC**, **Linux**, **Mac**, ya **Android phone** ke browser mein chal sakti hai.
* Is ke bar-aks, Windows ki `.exe` file seedha Android ya Linux par native tor par nahi chalti — is liye native apps aksar **platform-dependent** hoti hain (har platform ke liye alag build chahiye hota hai).

### 3. Libraries / Native OS Libraries Kya Hain?

Programming mein **library** ka matlab hota hai **pehle se banay-banaye code ka dabba/collection** (jaise graphics draw karne, files handle karne, sound chalane, ya network connect karne ke ready-made functions), taake developer ko har choti cheez shuru se na likhni paray.

* **Native OS libraries** woh ready-made system functions hain jo **operating system khud** apne andar rakhta hai.
* Jab koi native app un OS libraries ko direct istemal karti hai, toh woh fast chalti hai — jabke browser wali web app un libraries ko direct nahi chala sakti, balkay browser ke zariye kaam karti hai.

### 4. Gehra Integration Kya Hai?

**Gehra integration** ka matlab hai ke software ka **system ke andaruni hisson aur hardware se seedha aur qareebi rabta** hona.

* Misal ke taur par: Koi native app aasani se system ki **file system**, **camera**, **GPU/hardware**, **background services**, ya **OS settings** ke sath mil kar kaam kar sakti hai.
* Browser wali web app ke liye yeh sab ziada mehdood hota hai kyunke security aur browser rules ki wajah se browser har cheez tak seedhi rasai nahi deta.

---

### Web Application Distribution

Duniya bhar mein organizations do tarah ki web applications istemal karti hain:

* **Open-Source Web Applications:**
In ka source code khula/available hota hai aur koi bhi organization apni zaroorat ke mutabiq isay customize kar sakti hai. Aam misalon mein **WordPress**, **OpenCart**, aur **Joomla** shamil hain.
*(Pentester ke liye is ka aik faida yeh hota hai ke aksar in ka code aur purani known vulnerabilities/plugins publicly samajhne ya check karne ko mil jati hain, lekin custom code aur plugins mein bhi flaws hotay hain.)*
* **Closed-Source / Proprietary Web Applications:**
Inhein aam taur par koi khas company banati hai aur phir doosri organizations ko bechti hai ya **subscription model** par deti hai. Aam misalon mein **Wix**, **Shopify**, aur **DotNetNuke** shamil hain.

---

### 1. Open Source Kya Hai?

**Open source** ka matlab hai ke software ka **source code (asli code)** aam taur par khula/public hota hai. Koi bhi us code ko dekh sakta hai, samajh sakta hai, us mein behtari ya changes kar sakta hai, aur apne hisab se istemal kar sakta hai (us ke license ke rules ke mutabiq).

* **Real-Life Examples:**
* **Linux (jaise Kali Linux / Ubuntu):** Is ka kernel/code open source hai. Isi wajah se duniya bhar ke developers aur security researchers isay apni zaroorat ke mutabiq dhal saktay hain.
* **WordPress:** Bohat saari websites WordPress par banti hain, aur is ka core code open hai — koi bhi theme ya plugin bana kar apni site customize kar sakta hai.
* **VLC Media Player / Python / Nmap:** Yeh bhi open-source duniya ki mashhoor misalein hain.


* **Pentester Ke Lihaz Se Faida:**
Agar koi website kisi open-source software ya plugin par chal rahi ho, toh tum code inspect kar ke ya known vulnerabilities/CVE history dekh kar samajh saktay ho ke kahan ghalti ho sakti hai — halanke custom modifications mein bhi bugs mil saktay hain.

---

### 2. Closed Source (Proprietary) Kya Hai?

**Closed source** ka matlab hai ke software ka **asli source code company apne pas band/secret rakhti hai**. Users ko sirf compiled/ready-to-use software, dashboard, ya service milti hai — andar ka code nahi dikhaya jata. Aam taur par is ka control, updates, aur licensing/subscription company ke haath mein hoti hai.

* **Real-Life Examples:**
* **Windows OS / Adobe Photoshop:** In ka andaruni source code public nahi hai; company khud build aur update karti hai.
* **Wix / Shopify:** Jaise module mein bhi zikr aaya hai — yeh hosted/proprietary platforms hain jahan tum apni site ya store banatay ho, lekin in ka poora backend engine company ke pas band hota hai.
* **Burp Suite Professional / GTA V:** Yeh bhi closed-source commercial products ki misalein hain.


* **Pentester Ke Lihaz Se Farq:**
Yahan tumhare pas andar ka source code khula nahi hota, is liye tum **black-box testing** ke style mein kaam karte ho — requests bhejte ho, responses dekhte ho, behavior analyze karte ho, aur client-side (jaise browser mein aane wali JS) ya input handling mein kamzoriyan dhoondhte ho.

---

### Aik Line Mein Khulasa

* **Open Source** = andar ka code khula hai, koi bhi dekh/badal sakta hai.
* **Closed Source** = andar ka code band/secret hai, sirf istemal karne ke liye milta hai.

---
### Security Risks of Web Applications

Web application attacks aaj kal bohot aam hain aur har choti-bari organization ke liye aik bara challenge hain. Kyunke yeh applications aam taur par har us shakhs ke liye accessible hoti hain jis ke pas internet aur browser ho, is liye in ka **attack surface** bohot bara hota hai. Internet par scanning aur attack karne walay bohot se automated tools mojood hain, jo ghalat haathon mein ja kar bara nuqsan pohancha saktay hain. Jaise jaise web applications zyada complex aur advanced hoti jati hain, un ke design mein critical vulnerabilities aane ka khatra bhi barhta jata hai.

Aik kamyab web application attack se bara maali nuqsan aur karobari kaam ka rukna (**business interruption**) ho sakta hai. Kyunke web applications aise servers par chalti hain jahan doosra sensitive data bhi ho sakta hai, aur aksar **databases** se juri hoti hain jin mein users ya company ka sensitive data hota hai — is liye agar website hack ho jaye toh yeh saara data compromise ho sakta hai. Isi wajah se zaroori hai ke businesses apni web applications ki vulnerabilities check karen, jaldi patch lagayen, aur patch lagane ke baad yeh bhi verify karen ke flaw fix hua ya nahi aur koi naya flaw toh nahi ban gaya.

**Web application penetration testing** seekhna aaj ke waqt mein aik nihayat aham skill hai. Har organization ko jo apni internet-facing ya internal web applications mehfooz rakhna chahti hai, baqaida testing karwani chahiye aur development ke har stage par **secure coding** apnani chahiye. Achi pentesting ke liye humein yeh samajhna zaroori hai ke app kaise kaam karti hai, kaise banti hai, aur technology ke hisab se kis layer ya component mein kya risk ho sakta hai.

Humein har jagah alag alag tarah se bani aur configure hui web applications milengi. Web apps test karne ke sab se mashhoor aur jadeed tareeqon mein se aik **OWASP Web Security Testing Guide** hai.

Aik aam tareeqa yeh hai ke pehle **front-end components** — yani **HTML, CSS, aur JavaScript** (jise **front-end trinity** bhi kehte hain) — ka jaiza liya jaye aur **Sensitive Data Exposure** aur **Cross-Site Scripting (XSS)** jaise flaws dhoonde jayen. Jab front-end achi tarah check ho jaye, toh aam taur par **core functionality** aur **browser aur webserver ke darmiyan interaction** ko dekha jata hai taake webserver ki technologies pehchani jayen aur exploit karne layak kamzoriyan nikali jayen. Poori coverage aur har possible attack scenario dekhne ke liye aam taur par app ko **unauthenticated** (bina login) aur **authenticated** (login ke sath) dono angles se test kiya jata hai.

---

### Pentester Ke Lihaz Se Asli Takeaway

Is poore paragraph ki sab se kaam ki line aakhir wali hai: **Unauthenticated vs. Authenticated testing** aur **Front-end (XSS / data exposure) se Core Functionality & Server interaction (SQLi, auth, logic bugs)** ki taraf barhna.
