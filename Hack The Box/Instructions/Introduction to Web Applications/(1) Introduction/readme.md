### Introduction (Web Applications)

**Web applications** aisi interactive applications hoti hain jo **web browsers** par chalti hain. Yeh aam taur par **client-server architecture** istemal karti hain taake chal saken aur user ki interactions ko handle kar saken. In mein aam taur par **front-end** hissay hotay hain (yani website ka interface ya *"jo user ko nazar aata hai"*) jo **client-side (browser)** par chaltay hain, aur **back-end** hissay hotay hain (web application ka source code) jo **server-side (back-end server/databases)** par chaltay hain.

Is se organizations ko yeh sahoolat milti hai ke woh taqatwar applications host kar saken, jin ke design aur functionality par un ka taqreeban mukammal **real-time control** hota hai, aur sath hi woh poori duniya mein accessible hoti hain. Aam web applications ki kuch misalon mein online email services jaise **Gmail**, online retailers jaise **Amazon**, aur online word processors jaise **Google Docs** shamil hain.

Web applications sirf **Google** ya **Microsoft** jaise baray providers tak mehdood nahi hain, balkay koi bhi web developer inhein bana sakta hai aur kisi bhi aam hosting service par online host kar sakta hai taake internet par koi bhi unhein istemal kar sakay. Isi wajah se aaj poore internet par **millions** web applications mojood hain, jin se rozana **billions** users interact karte hain.

---

### Pentester Ke Lihaz Se Choti Si Kaam Ki Baat

Jab bhi kisi web app ko dekho, toh hamesha **do hisson** mein socho: **Client-side** (browser mein HTML/JS — jahan XSS, client logic, hidden inputs/parameters nazar aatay hain) aur **Server-side** (backend code + database — jahan SQLi, auth, access control, business logic bugs hotay hain).

---

Acha Sawal hai — ab is hisse ka asaan aur mukammal matlab **Roman Urdu** mein neeche diya gaya hai:

---

### Web Applications vs. Websites

Purane waqt mein hum aisi **websites** se interact karte thay jo **static** hoti thin aur **real-time** mein tabdeel nahi ho sakti thin. Is ka matlab hai ke purani/traditional websites khas maloomat dikhane ke liye statically banayi jati thin, aur hamare interact karne se woh maloomat nahi badalti thin. Page ka content badalne ke liye developers ko us page ko **manually edit** karna parta tha. Aise static pages mein functions nahi hotay, is liye real-time changes bhi nahi hotay. Is qisam ki website ko **Web 1.0** bhi kehte hain.

Is ke bar-aks, zyada tar websites ab **web applications** ya **Web 2.0** chalati hain, jo user ki interaction ke mutabiq **dynamic content** dikhati hain. Aik aur bara farq yeh hai ke web applications **fully functional** hoti hain aur end-user ke liye mukhtalif kaam/functionalities kar sakti hain, jabke aam websites mein is tarah ki functionality nahi hoti. Purani websites aur web applications ke darmiyan doosray aham farq yeh hain:

* **Modular** hona (hisson/modules mein bana hona)
* Har **display size** par chalna
* Baghair kisi khas optimization ke kisi bhi **platform** par chalna

(Image mein bhi yahi dikhaya gaya hai ke **Website** mein static pages aur sab ke liye aik jaisa view hota hai, jabke **Web App** mein dynamic pages, interactive behavior, login/functionality, aur har user ke liye alag view hota hai.)

---

### Web Applications vs. Native Operating System Applications

**Native operating system (native OS)** applications ke muqablay mein web applications **platform-independent** hoti hain aur kisi bhi operating system ke browser mein chal sakti hain. Inhein user ke system mein **install** karne ki zaroorat nahi hoti kyunke in ka code aur functionality **remote server** par run hoti hai, is liye user ki hard drive par koi jagah nahi gheerti.

Native OS applications par web applications ka aik aur faida **version unity** hai. Web application use karne walay tamam users aik hi version aur aik hi application istemal karte hain, jise har user ko alag se update bheje baghair lagaataar update aur modify kiya ja sakta hai. Web applications ko aik hi jagah (**webserver**) par update kiya ja sakta hai baghair har platform ke liye alag builds banaye, jis se maintenance aur support ka kharcha bohot kam ho jata hai aur har user ko alag se tabdeeliyan batane ki zaroorat nahi rehti.

Doosri taraf, native OS applications ke web applications par kuch faiday hain — khas kar un ki **operation speed** aur **native OS libraries** aur **local hardware** ko istemal karne ki salahiyat. Kyunke native applications native OS libraries ko use karne ke liye banayi jati hain, is liye woh load aur interact karne mein bohot tez hoti hain. Is ke ilawa native applications aam taur par web applications se zyada capable hoti hain kyunke un ka operating system se gehra integration hota hai aur woh sirf browser ki capabilities tak mehdood nahi hotin.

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

