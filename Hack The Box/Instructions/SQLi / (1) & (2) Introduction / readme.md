Yeh **SQL Injection Fundamentals** module ka pehla hissa (**Section 1 / 17: Introduction**) hai aur aapke CWES goal aur web pentesting ki buniyad se bilkul mutabiq hai.
Screenshot ki tafseel Roman Urdu mein yeh rahi:
### Back-End Databases Aur Diagram Ka Matlab
 * **Dynamic Web Applications:** Zyada tar modern web applications back-end par database structure istemal karti hain taake web content, user information waghera store aur retrieve kiya ja sake. Application ko dynamic rakhne ke liye real-time mein database se interaction zaroori hota hai. Jab user se HTTP(S) requests aati hain, to back-end response banane ke liye database queries bhejta hai, jin mein request ya doosri relevant maloomat shaamil ho sakti hain.
 * **Diagram (User -> Client Application -> Application Server -> DBMS):** Diagram mein dikhaya gaya hai ke **User** browser/client application (Tier 1) ke zariye **Application server** (Tier 2) se rabta karta hai, aur application server aage **DBMS** (database management system) se queries ke zariye data leta/deta hai.
 * **SQL Injection vs NoSQL Injection:** Jab query banane mein user ki di gayi maloomat istemal hoti hai, to malicious user query ko trick karke programmer ke maqsad ke khilaf istemal kar sakta hai — is attack ko **SQL injection (SQLi)** kehte hain. SQL injection ka talluq **MySQL** jaise relational databases ke khilaf attacks se hai, jabke **MongoDB** jaise non-relational databases ke khilaf attacks ko **NoSQL injection** kehte hain. Yeh module MySQL par focus karega.
### SQL Injection (SQLi) Kaise Kaam Karta Hai
 * **Aam Injection Vulnerability:** Web applications mein HTTP injection, code injection aur command injection jaisi vulnerabilities ho sakti hain, lekin sab se aam **SQL injection** hai. Yeh tab hoti hai jab malicious user aisa input deta hai jo database ko bheji jaane wali aakhri SQL query ko badal de, jis se user direct unintended SQL queries chala sakta hai.
 * **Teen Buniyadi Marahil:**
   1. **Escape & Inject:** Pehle attacker ko expected user input ki had se bahar nikal kar SQL code inject karna hota hai taake wo sirf normal text/input ke taur par na parha jaye. Sab se buniyadi tareeqa **single quote (')** ya **double quote (")** inject karna hai taake input ki limit toot jaye aur data seedha SQL query mein daakhil ho jaye.
   2. **Execute Different Query:** Jab injection mumkin ho jaye, to attacker aisa SQL code banata hai jis se aik kaam karne wali query bane jo asal aur nayi dono SQL queries chalaye. Is ke liye **stacked queries** ya **Union queries** jaise tareeqay istemal hote hain.
   3. **Retrieve Output:** Aakhir mein nayi query ka nateeja haasil karne ke liye usay front-end par interpret ya capture karna hota hai.
### Use Cases, Impact Aur Prevention
 * **Sensitive Data Chori:** Agar back-end server aur database ke privileges bohat narm (lax) hon, to impact bohat bara ho sakta hai. Attacker user logins, passwords ya credit card info jaisi khufiya maloomat nikaal sakta hai, jo baad mein account takeover ya doosre hamlo ke liye istemal hoti hai.
 * **Logic Bypass Aur Server Control:** Doosra istemal application logic ko torna hai — jaise bina sahi username aur password ke login bypass karna, ya admin panels jaisi sirf khaas users wali cheezon tak pohanch jana. Attackers back-end server par files parh aur likh bhi sakte hain, jis se web doors/backdoors rakh kar server aur poori website par direct control mil sakta hai.
 * **Prevention:** SQL injections aam taur par kamzor coding ya kamzor back-end server aur database privileges ki wajah se hotay hain. Aage chal kar secure coding tareeqay bataye jayenge, jaise **user input sanitization aur validation** aur back-end user privileges aur control ko durust rakhna.

---

Yeh **SQL Injection Fundamentals** ka doosra hissa (**Section 2 / 17: Intro to Databases**) hai aur aapke CWES goal aur web pentesting ki buniyad ke bilkul mutabiq hai.

### Databases Aur DBMS Ka Taaruf
 * **Back-End Storage:** SQL injections samajhne se pehle databases aur Structured Query Language (SQL) ko jaanna zaroori hai, jin ke zariye databases zaroori queries chalatay hain. Web applications images aur files jaise core assets, posts aur updates jaise content, ya usernames aur passwords jaise user data store karne ke liye back-end databases istemal karti hain.
 * **File-Based Se DBMS Tak:** Har database type kisi khaas istemal ke mutabiq hoti hai. Pehle applications file-based databases istemal karti thin, jo size barhne ke saath bohat slow ho jaati thin — isi wajah se **Database Management Systems (DBMS)** apnaye gaye.
 * **DBMS Kya Hai:** DBMS databases banane, define karne, host karne aur manage karne mein madad deta hai. Waqt ke saath file-based, Relational DBMS (RDBMS), NoSQL, Graph based, aur Key/Value stores jaise mukhtalif DBMS banaye gaye.
 * **Interacting Aur Sectors:** DBMS se command-line tools, graphical interfaces, ya APIs ke zariye rabta kiya ja sakta hai. Yeh banking, finance aur education mein bara data record karne ke liye istemal hota hai.
### DBMS Ki Ahem Khususiyaat (Table)
 * **Concurrency:** Real-world application mein aik saath kayi users interact kar sakte hain. DBMS yeh yaqeeni banata hai ke yeh saath honay wale interactions data corrupt ya loss kiye baghair kamyab hon.
 * **Consistency:** Itne saath honay wale interactions ke bawajood DBMS ko yeh dekhna hota hai ke pooray database mein data consistent aur valid rahe.
 * **Security:** DBMS user authentication aur permissions ke zariye fine-grained security controls deta hai. Is se sensitive data ko unauthorized tareeqay se dekhne ya edit karne se roka ja sakta hai.
 * **Reliability:** Databases ka backup lena aur data loss ya breach ki soorat mein unhe pehle wali state par wapas laana aasan hota hai.
 * **Structured Query Language:** SQL aik aasan/intuitive syntax ke zariye user ka database se interaction aasan banati hai aur mukhtalif operations ko support karti hai.
### Two-Tiered Architecture Aur Hosting
 * **Diagram Ka Matlab:** Diagram two-tiered architecture dikhata hai jis mein aik taraf User se Tier 1 (Client Application) aur Tier 2 (Application Server) se DBMS tak ka flow hai, aur doosri taraf DBMS ke ird-gird Users aur Database Administrator dikhaye gaye hain.
 * **Tier 1 (Client Side):** Is mein aam taur par websites ya GUI programs aatay hain, jahan login ya commenting jaise high-level interactions hotay hain. In interactions ka data API calls ya doosri requests ke zariye Tier 2 ko bheja jata hai.
 * **Tier 2 (Middleware) Aur DBMS:** Second tier middleware hota hai jo in events ko samajh kar DBMS ke zaroori roop mein dhalti hai. Aakhir mein application layer DBMS ki qisam ke mutabiq libraries aur drivers istemal karti hai. DBMS queries lekar insertion, retrieval, deletion ya updating jaise kaam karta hai aur processing ke baad requested data ya invalid query hone par error codes wapas bhejta hai.
 * **Hosting Aur Scalability:** Application server aur DBMS ko aik hi host par rakhna mumkin hai, lekin zyada users aur baray data wale databases ko scalability aur performance behtar karne ke liye aam taur par alag host kiya jata hai.

---

### Q

Ab aaty hain asal baat pr or woh yeh hai ky mujy dono section bilkul samj nhi aye or bhot mushkil words bhi beech main use hue jaisy scalability, insertion, retrieval, queries waghaira or hosting or application server mujy kuch bhi samj nhi ayi ky yahan kya btany ki koshish ki jaa rhi hai or DBMS kya hai yeh bhi

### A

Yeh bilkul sahi waqt par pocha gaya sawal hai — jab buniyad hi saaf na ho to aage barhne ka koi faida nahi, aur yeh tumhare CWES goal aur web pentesting ki buniyad se bilkul juda hua hai.
Ab hum bilkul seedhi aur aasan zuban mein, begair kisi mushkil jumlay ke, in dono sections ki asal baat samajhte hain — bilkul waise jaise tumne apnay XAMPP aur phpMyAdmin setup mein dekha hai.
### 1. DBMS Kya Hai? (Database Management System)
 * **Aasan Matlab:** Socho tumhare paas hazaron logon ke naam, email aur passwords aik register mein likhay hain. Agar tumhe kisi aik bande ka password dhoondhna ho to pooray register ke safhay palatne parenge — aur galti se do log aik hi waqt mein likhne lagay to safha phat ya kharab ho sakta hai. **DBMS** aik aisa software system hai jo is data ko sahih tareeqay se sambhalta, mehfooz rakhta aur jaldi nikaal kar deta hai.
 * **Tumhari Misaal:** Jab tum phpMyAdmin kholtay ho, to wo us database ko dekhne aur manage karne ka aik zariya hai.
### 2. Queries, Insertion Aur Retrieval Kya Hain?
 * **Query:** Query ka seedha matlab hai **sawal ya hukum** jo hum database ko dete hain. Jaise: *"Mujhe wo user dikhao jiska username ali hai"* ya *"Is naye user ka record save karo"*. Yeh hukum SQL ki zuban mein likha jata hai.
 * **Insertion:** Kisi naye data ko database ke andar **daakhil karna** ya **save karna** insertion kehlata hai. Jaise jab koi naya account banata hai to uska naam aur email table mein insert hota hai.
 * **Retrieval:** Database ke andar pehle se maujood data ko **waapis nikaalna ya parhna** retrieval kehlata hai. Jaise jab tum login kartay ho to system database se check karta hai ke yeh user maujood hai ya nahi.
### 3. Application Server Aur Hosting Kya Hain?
 * **Application Server:** Browser (jaise Chrome) seedha database se baat nahi karta. Beech mein aik "mediator" ya kaam karne wala hissa hota hai jo browser ki request leta hai, zaroori logic chalata hai, database se data mangwata hai, aur phir browser ko jawab bhejta hai. Isi kaam ko sambhalne wala hissa/server **Application Server** kehlata hai.
 * **Tumhari Misaal:** Jab tum XAMPP mein Apache chalatay ho aur PHP file chalti hai, to wo yahi beech ka kaam kar rahi hoti hai.
 * **Hosting:** Kisi website, application ya database ko kisi computer/server par **chalana aur online/network par rakhna** hosting kehlata hai. Jab log barh jaayen to database aur application server ko aik hi machine par rakhne ke bajaye alag-alag machines par bhi host kiya jata hai taake load barabar rahe.
### 4. Scalability Kya Hai?
 * **Aasan Matlab:** Scalability ka matlab hai **bojh barhne par system ka aasani se handle ho jana** — chahe wo system ko bara karke ho ya kaam ko baant kar.
 * **Aasan Misaal:** Shuru mein aik choti dukaan par 10 gahak aatay hain to aik hi counter kaafi hai. Jab 10,000 gahak aane lagayen to ya to counter bara karna parayga ya alag counters banane parenge taake line na ruke. Website aur database mein yahi baat scalability kehlati hai.
### 5. In Dono Sections Ki Asal Baat Kya Thi?
 * **Pehle Section Ki Asal Baat:** Website aur database ke darmiyan jo sawal-jawab (queries) hotay hain, agar un mein user ka input baghair check kiye jor diya jaye to attacker apna SQL code ghusa kar data chura sakta hai, login bypass kar sakta hai, ya server ko nuqsan pohancha sakta hai.
 * **Doosre Section Ki Asal Baat:** Database ko sambhalne ke liye DBMS kyun zaroori hai, wo data ko kaise mehfooz/consistent rakhta hai, aur browser, application server aur database aapas mein kaise juray hotay hain.

---

### Q

Yani DBMS ius system ko kehty hain jis main MYSQL, MicrosoftSQL or all databases use hoty hain siwaye NOSQL ky

### A

Yeh bilkul normal/buniyadi samajh wala sawal hai, lekin is mein aik choti si ghalti hai jo clear karna zaroori hai.
Seedhi baat yeh hai ke **NoSQL bhi DBMS hi ki aik qisam hai**, sirf un databases se alag hai jinhe **Relational DBMS (RDBMS)** kehte hain.

### Asal Farq Kya Hai?
 * **DBMS (Database Management System):** Yeh aik aam term hai har us system ke liye jo databases banata aur manage karta hai. Screenshot mein bhi likha hai ke DBMS ki mukhtalif qismein hoti hain, jin mein **Relational DBMS (RDBMS)** aur **NoSQL** dono shaamil hain.
 * **RDBMS (Relational Database Management System):** Is mein data rows aur columns (tables) ki shakal mein hota hai aur un mein aapas mein talluq (relation) hota hai. **MySQL** aur **Microsoft SQL Server** isi RDBMS ki misalein hain, aur in mein **SQL** istemal hoti hai.
 * **NoSQL DBMS:** Yeh bhi database manage karne ka system hai, lekin is ka data rakhne ka tareeqa traditional tables/relations se mukhtalif hota hai (jaise documents ya key-value/graph waghera). Is ke attacks ko **NoSQL injection** kehte hain, jabke MySQL jaise relational databases ke attacks ko **SQL injection** kehte hain.
### Mukhtasar Khulasa
 * **DBMS** = Bari chhat (har qisam ke database management system ke liye).
 * **RDBMS** = Tables aur relations wala hissa (jaise MySQL, Microsoft SQL Server).
 * **NoSQL** = Non-relational database system (wo bhi DBMS hi ki aik type hai, sirf "SQL/Relational" wali category se bahar hai).
