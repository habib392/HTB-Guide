
### 1. Database Kya Hai Aur Kyun Zaroori Hai?
Web applications back-end **databases** ka istemal kartin hain taake web application se jora mukhtalif content aur information store ki ja sakay. Is mein core web application assets (jaise images aur files), posts/updates jaisa content, ya usernames aur passwords jaisa user data shamil ho sakta hai. Is se web applications data ko aasani aur jaldi store aur retrieve kar sakti hain, aur har user ke liye mukhtalif dynamic content mumkin hota hai.
Databases ki bohot si aqsam hain, aur har qisam kisi khas istemal ke mutabiq hoti hai. Zyada tar developers database mein kuch khas khasusiyat dekhtay hain, jaisa ke:
 * Data store aur retrieve karne ki **speed**
 * Zyada data store kartay waqt **size**
 * Web application barhne ke sath **scalability**
 * Aur **cost**
### 2. Relational (SQL) Databases
**Relational (SQL)** databases apna data **tables**, **rows**, aur **columns** mein store kartay hain. Har table mein unique keys ho sakti hain, jo tables ko aapas mein jor sakti hain aur un ke darmiyan relationships bana sakti hain.
 * **Misal (users aur posts):**
   Screenshot mein aik users table hai jis mein id, username, first_name, last_name jaisay columns hain, aur id ko table key ke tor par istemal kiya gaya hai. Doosra table posts hai jis mein users ki posts hain (id, user_id, date, content columns ke sath). users table ki id ko posts table ke user_id se jor kar har post ke liye user ki details aasani se nikali ja sakti hain — baghair is ke ke har post ke sath user ki poori details dobara store ki jayen.
 * **Multiple Keys Aur Schema:**
   Aik table mein aik se zyada keys ho sakti hain (jaise posts ki id se comments table ko jorna). Database ke andar tables ke darmiyan is relationship ko **Schema** kehte hain. Is tareeqay se aik hi query ke zariye kisi khas user ya element se jora tamam data jaldi aur aasani se nikala ja sakta hai, aur clear structure/design wale baray datasets ke liye yeh tezi aur reliability deta hai.
**Mashhoor Relational Databases:**
 * **MySQL:** Internet par sab se zyada istemal hone wala database; open-source hai aur bilkul free istemal ho sakta hai.
 * **MSSQL:** Microsoft ka relational database implementation, jo Windows Servers aur IIS web servers ke sath bohot istemal hota hai.
 * **Oracle:** Baray businesses ke liye aik bohot reliable database jo tezi aur reliability ke liye naye solutions ke sath update hota rehta hai, lekin baray businesses ke liye bhi mehanga ho sakta hai.
 * **PostgreSQL:** Aik aur free aur open-source relational database jo aasani se extensible banaya gaya hai taake shuruati database design mein bari tabdeeli ke baghair naye advanced features shamil kiye ja saken.
 * **Doosray SQL Databases:** **SQLite**, **MariaDB**, **Amazon Aurora**, aur **Azure SQL**.
### 3. Non-relational (NoSQL) Databases
**Non-relational (NoSQL)** database tables, rows, columns, primary keys, relationships, ya schemas ka istemal nahi karta. Is ke bajaye NoSQL database store kiye jane wale data ki qisam ke mutabiq mukhtalif **storage models** istemal kar ke data store karta hai.
Database ka koi pakka/defined structure na hone ki wajah se NoSQL databases bohot **scalable** aur **flexible** hotay hain. Jab aise datasets se kaam ho jo achay se defined aur structured na hon, toh data store karne ke liye NoSQL database behtareen choice hota hai.
**NoSQL Ke 4 Aam Storage Models:**
 * **Key-Value**
 * **Document-Based**
 * **Wide-Column**
 * **Graph**
 * **Key-Value Model:** Aam taur par data ko **JSON** ya **XML** mein store karta hai, aur har pair ke liye aik key hoti hai jis ki value mein us ka data rakha jata hai (misal mein 100001, 100002, 100003 keys hain aur un ke andar date aur content JSON ki shakal mein hain — bilkul Python/PHP ke dictionary/map/key-value pair jaisa).
 * **Document-Based Model:** Data ko complex **JSON** objects mein store karta hai, aur har object ke sath kuch meta-data hota hai jabke baqi data Key-Value model ki tarah store hota hai.
**Mashhoor NoSQL Databases:**
 * **MongoDB:** Sab se aam NoSQL database; free aur open-source hai, Document-Based model istemal karta hai, aur JSON objects mein data store karta hai.
 * **ElasticSearch:** Aik aur free aur open-source NoSQL database jo baray datasets ko store aur analyze karne ke liye optimized hai, aur is mein data search karna bohot tez aur efficient hota hai.
 * **Apache Cassandra:** Yeh bhi free aur open-source hai, bohot scalable hai, aur faulty values ko achay se handle karne ke liye optimized hai.
 * **Doosray NoSQL Databases:** **Redis**, **Neo4j**, **CouchDB**, aur **Amazon DynamoDB**.
### Pentester / Red Teamer Ke Lihaz Se Kaam Ki Baat
 * Jab kisi web app ka back-end database **SQL** (jaise MySQL, MSSQL, PostgreSQL, SQLite) ya **NoSQL** (jaise MongoDB, Redis, etc.) ho, toh us ki query/data structure ko samajhne se injection/data-handling flaws aur unauthorized data access ke scenarios ko parakhna ziada asaan ho jata hai.

---

### Q

Lekin images too shahid web server ya ftp server pr store hoti hain, database pr nhi?


Aik or baat yeh ky aj mostly duniya main websites SQL databases use krti hain ya phir NOSQL.


Or NOSQL jo tumny btaya iska matlab hai yeh aisy databases hoty hain jinka defined structure nhi hota yani web developers apni marzi si kisi tarah bhi data store kr skty hain.

Or yeh bhi btao ky SQL database hoo ya NOSQL store wahi data hota hai jaisy images aur files, posts/updates jaisa content, ya usernames aur passwords jaisa user data waghaira

### A

### 1. Images Aur Files: Database Mein Ya File/Web/Object Storage Mein?
 * **HTB Ki Baat:** Section 13 mein general example ke tor par bataya gaya hai ke web applications back-end databases mein images/files, posts/updates, ya usernames/passwords jaisa mukhtalif data store kar sakti hain.
 * **Asal Practice Mein Kya Hota Hai?**
   * Aksar bari ya modern websites **actual image/media files** ko seedha SQL database ke andar store karne ke bajaye **file system / web server / dedicated media or object storage** (ya CDN/storage bucket) mein rakhti hain, aur database mein sirf us file ka **path / URL / filename** save karti hain (misal ke tor par /uploads/avatar.png).
   * Lekin chotay systems, kuch special apps, ya binary fields/blobs mein kabhi kabhi files database ke andar bhi store ki ja sakti hain.
### 2. Aaj Mostly Websites SQL Use Karti Hain Ya NoSQL?
 * **SQL (Relational) Aaj Bhi Bohot Common Hai:** Zyada tar traditional aur structured web applications — jahan clear relationships, users, orders, accounts, aur structured data hota hai — wahan **SQL databases** (jaise MySQL, PostgreSQL, MSSQL, SQLite) bohot zyada istemal hotay hain.
 * **NoSQL Bhi Bohot Istemaal Hota Hai:** Jahan unstructured/flexible data, high scalability, JSON documents, ya tezi se badalne wale models hon, wahan **NoSQL** (jaise MongoDB, Redis, ElasticSearch, Cassandra) bhi khoob chalta hai — aur aksar bari apps dono ko mil kar (**SQL + NoSQL**) istemal kartin hain.
### 3. Kya NoSQL Ka Matlab Hai Ke Defined Structure Nahi Hota Aur Developer Apni Marzi Se Store Kar Sakta Hai?
 * **Haan, Bilkul Sahi Pakra:** NoSQL database tables, rows, columns, fixed schemas, aur relationships ka paband nahi hota — balkay apna data storage models (jaise Key-Value, Document-Based JSON, Wide-Column, Graph) ke zariye store karta hai.
 * Is wajah se jab data ka structure pehle se bilkul fix na ho ya badalta rahay, toh developers ko zyada **flexibility** aur **scalability** milti hai.
### 4. Kya SQL Ho Ya NoSQL, Store Wahi Data Hota Hai?
 * **Haan, Data Ki Qisam Wahi Hoti Hai:** Chahe SQL ho ya NoSQL, maqsad web application ka data store aur retrieve karna hi hota hai — jaisa ke posts/updates, user profiles/credentials, ya application data.
 * **Farq Data Mein Nahi, Rakhne Ke Tareeqay Mein Hai:** SQL usay **tables, rows, columns, aur keys/schema** mein jor kar rakhta hai, jabke NoSQL usay **flexible models** (jaise JSON documents ya key-value pairs) mein store karta hai.
### Pentester / Red Teamer Ke Lihaz Se Choti Si Baat
 * Jab kisi site par file upload ya profile/media dekho, toh check karo ke file kahan ja rahi hai aur database/API usay kaise refer kar rahi hai — aur back-end ke mutabiq **SQL injection** ya **NoSQL injection / data exposure** ke angles mind mein rakho.

### Q

Kuch examples dy skty hoo jis famius websites ki jo SQL or NoSQL py based hon

### A

Duniya ki mashhoor websites mein se bohot si aisi hain jo **SQL** aur **NoSQL** (ya aksar dono ko mil kar **hybrid** tareeqay se) istemal kartin hain.
### 1. Mashhoor Websites / Platforms Jo SQL Istemaal Kartay Hain
 * **Stack Overflow:** Structured data (questions, answers, users, votes, tags) aur strong relational integrity ke liye **SQL Server (MSSQL)** istemal karne ke liye kaafi mashhoor hai.
 * **GitHub:** Repositories, users, pull requests, aur structured metadata ke liye **MySQL** ko apne core relational database systems mein shamil rakhta hai.
 * **Wikipedia:** Articles, revisions, users, aur structured tables ke liye **MariaDB / MySQL** istemal karta hai.
 * **WordPress (Aur Millions Of WordPress Sites):** Posts, pages, users, aur comments ke liye **MySQL / MariaDB** par mabni hoti hain.
### 2. Mashhoor Websites / Platforms Jo NoSQL Istemaal Kartay Hain
 * **Netflix:** High-scale streaming metadata, viewing history, aur massive distributed workloads ke liye **Apache Cassandra** aur **Amazon DynamoDB** jaisay NoSQL databases istemal karta hai.
 * **Uber:** High-frequency location/dispatch aur scalable operational data ke liye **Apache Cassandra** aur **Schemaless / NoSQL-style** stores ka bara istemal karta hai.
 * **eBay:** Large-scale item listings, search/indexing, aur distributed data needs ke liye **MongoDB** / **Cassandra** / **Couchbase** jaisay NoSQL systems ke sath kaam karta hai.
 * **Twitter / X:** High-speed timelines, caching, aur real-time data ke liye **Redis** aur distributed NoSQL/storage systems ka istemal karta hai.
### 3. Asal Duniya Ki Aam Haqeeqat: Hybrid (SQL + NoSQL Dono)
Bari websites aksar **sirf ek database** par nahi chaltin — balkay:
 * **SQL** wahan rakhti hain jahan pakka structure, accounts, transactions, ya relationships zaroori hon.
 * **NoSQL** (jaise **Redis** caching/sessions ke liye ya **MongoDB/Elasticsearch/Cassandra** documents/logs/search ke liye) wahan rakhti hain jahan speed, flexibility, ya heavy scale chahiye ho.
### Pentester / Red Teamer Ke Lihaz Se Choti Si Baat
Jab kisi target ko dekho, toh yeh na socho ke "yeh pakka SQL hi hoga" ya "pakka NoSQL" — balkay dekho ke **kis endpoint par kaisa data ja raha hai** (jaise IDs/filters/search/JSON bodies), kyunke ek hi app ke andar alag features alag databases se juray ho saktay hain.

---

Ab **Section 13 (Databases)** ke is aakhri hisse (**Use in Web Applications** aur neeche diye gaye **Question 1**) ko asaan aur seedhi **Roman Urdu** mein samajhte hain.
### 1. Web Applications Mein Database Ka Istemal
Zyada tar modern web development languages aur frameworks mukhtalif database types se data integrate, store, aur retrieve karna aasan bana detay hain. Lekin pehle database ko back-end server par install aur set up karna hota hai, aur jab woh up and running ho jaye toh web applications data store aur retrieve karne ke liye us ka istemal shuru kar sakti hain.
### 2. PHP + MySQL Ki Misal (Step-by-Step)
Screenshot mein aik **PHP** web application ki misal di gayi hai jahan **MySQL** chal raha hai:
 1. **Database Server Se Connect Karna:**
   $conn = new mysqli("localhost", "user", "pass"); — is se localhost par chalne wale MySQL server se connection banaya jata hai.
 2. **Naya Database Banana:**
   $sql = "CREATE DATABASE database1";
   $conn->query($sql) — is se database1 naam ka naya database banaya jata hai.
 3. **Database Se Connect Kar Ke Query Chalana:**
   $conn = new mysqli("localhost", "user", "pass", "database1");
   $query = "select * from table_1";
   $result = $conn->query($query); — ab naye database se connect ho kar MySQL syntax ke zariye table_1 se data nikala ja raha hai.
 4. **User Input Se Search Karna:**
   Web applications data nikalte waqt aksar user-input istemal kartin hain — jaise jab user doosray users ko search karne ke liye search function use kare, toh us ka search input web application ko diya jata hai jo database(s) mein search karne ke liye us input ka istemal karti hai:
   $searchInput = $_POST['findUser'];
   $query = "select * from users where name like '%$searchInput%'";
   $result = $conn->query($query);
 5. **Result User Ko Bhejna:**
   Aakhir mein web application result user ko wapas bhejti hai:
   while($row = $result->fetch_assoc() ){
     echo $row["name"]."<br>";
   }
 * **Security Warning:** Yeh buniyadi misal dikhati hai ke databases ka istemal karna kitna aasan hai, lekin agar database code securely coded na ho toh is se **SQL Injection** vulnerabilities jaisay mukhtalif maslay paida ho saktay hain.
### 3. Screenshot Ke Neeche Diye Gaye Question 1 Ka Jawab
Sawal poochta hai: *"What type of database is Google's Firebase Database?"*
Google's Firebase Database (Firestore / Realtime Database) aik **NoSQL** (ya **Non-relational**) database hai. HTB ke is section ke mutabiq is ki type hai:
NoSQL
### Pentester / Red Teamer Ke Lihaz Se Kaam Ki Baat
 * Jab PHP/SQL code mein user input ($_POST ya $_GET) ko **direct string concatenation** (jaise like '%$searchInput%') ke zariye query ke andar jora jata hai aur prepared statements/parameterization nahi hoti, toh yahin se **SQL Injection** ka rasta khulta hai.

---

### Q

Khair chalo yeh baatein too ius tarah meray kaam ki nhi hain bus yeh pata hona chahie ky database ko chahie ky wo paramerized queries use kare SQLi sy bachny ky liye or waisy bhi mujy SQL language seekhna chahie yani iun ky payloads na ky yeh database creating payloads

### A

YES