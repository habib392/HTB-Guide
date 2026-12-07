Ab **Section 15 (Common Web Vulnerabilities)** ke is hisse ko asaan aur seedhi **Roman Urdu** mein samajhte hain.
### 1. Shuruati Baat: Yeh Vulnerabilities Kahan Milti Hain?
Agar hum kisi internally developed web application par penetration test kar rahay hon ya kisi publicly available web application ke liye koi public exploit na mile, toh hum manually kai vulnerabilities dhoondh saktay hain. Publicly available web applications mein bhi misconfigurations ki wajah se vulnerabilities mil sakti hain, kyunke yeh public version ki wajah se nahi balkay developers ki misconfiguration ki wajah se hotin hain. Neeche kuch aisi hi aam aur **OWASP Top 10** mein shamil vulnerabilities di gayi hain.
### 2. Broken Authentication / Access Control
**Broken Authentication** aur **Broken Access Control** web applications ki sab se aam aur khatarnak vulnerabilities mein se hain:
 * **Broken Authentication:** Aisi vulnerabilities jin se attackers authentication functions bypass kar saktay hain — maslan valid credentials ke baghair login karna ya normal user ka baghair haq ke administrator ban jana.
 * **Broken Access Control:** Aisi vulnerabilities jin se attackers un pages aur features tak pohanch jatay hain jin ka unhein access nahi hona chahiye — maslan normal user ka admin panel tak pohanch jana.
 * **Misal:** *College Management System 1.2* mein aik simple Auth Bypass vulnerability thi jahan email field mein ' or 1=1 # (ya milta-julta payload) aur koi bhi password daal kar baghair account ke login kiya ja sakta tha.
### 3. Malicious File Upload
Web applications par control hasil karne ka aik aur aam tareeqa **malicious scripts** upload karna hai. Agar web app mein file upload feature ho aur uploaded files ko sahi tarah validate na kiya jaye, toh hum malicious script (jaise **PHP** script) upload kar ke remote server par commands execute kar saktay hain.
 * **Kyun Hota Hai?** Bohot se developers in khatron se waqif nahi hotay is liye checks nahi lagatay; aur kuch developers validation ki koshish kartay hain lekin woh checks aksar bypass ho jatay hain.
 * **Misal:** *WordPress Plugin Responsive Thumbnail Slider 1.0* ko exploit kar ke arbitrary files (jisme malicious scripts bhi shamil hain) double extension ke sath (jaise shell.php.jpg) upload ki ja sakti hain, aur is ke liye Metasploit module bhi maujood hai.
### 4. Command Injection
Bohot si web applications kuch processes chalane ke liye local Operating System commands execute kartin hain. Maslan koi web app hamari pasand ka plugin install karne ke liye OS command chalaye jo plugin name ke zariye usay download karti hai — agar input ko sahi filter aur sanitize na kiya jaye, toh attackers asli command ke sath apni command inject kar ke back-end server par direct commands chala saktay hain aur us par control hasil kar saktay hain.
 * **Kyun Hota Hai?** Developers aksar user input ko sahi sanitize nahi kartay ya kamzor tests lagatay hain, jis se filters bypass ho jatay hain.
 * **Misal:** *WordPress Plugin Plainview Activity Monitor 20161228* mein vulnerability thi jahan attacker IP value ke aage ; COMMAND... laga kar apni command inject kar sakta tha.
### 5. SQL Injection (SQLi)
Web applications mein aik aur bohot aam vulnerability **SQL Injection** hai. Command Injection ki tarah yeh tab hoti hai jab web app user-supplied input ko shamil kar ke SQL query execute karti hai.
 * **Misal:** Pehle database wale hisse mein dekhi gayi line:
   $query = "select * from users where name like '%$searchInput%'";
 * **Asar:** Agar user input sahi tarah filter aur validate na ho, toh hum is query ke sath aik aur SQL query chala saktay hain, jis se aakhirkar database aur hosting server tak control mil sakta hai. *College Management System 1.2* ki misal mein aisi SQL query chalai ja sakti thi jo hamesha true return kare, jis se authentication bypass ho kar login mil jata hai, aur usi vulnerability se database se data nikala ya hosting server par control liya ja sakta hai.
### 6. Aakhir Mein Kya Kaha Gaya Hai?
In vulnerabilities ko hum learning aur real-world assessments mein bar-bar dekhein ge. Har aik se kam-az-kam buniyadi waqfiyat hona kisi bhi info-sec field mein faida deti hai, aur aage ke modules inhein gehrai se cover karein ge.
### Pentester / Red Teamer Ke Lihaz Se Choti Si Baat
Jab kisi target par aao, toh yeh char cheezein mind mein rakho: **auth/access rules** (Broken Auth/Access), **file uploads/extensions**, **OS command execution points** (Command Injection), aur **user input se banne wali queries** (SQLi).

---

### Q

Plugin kya hota hai
Internally developed web application or publicly available web application konsi hoti hain?

### A

### 1. Plugin Kya Hota Hai?
**Plugin** aik chota sa add-on ya extension module hota hai jo kisi maujooda software ya platform (jaise WordPress) ke sath jor kar us mein **naya feature ya functionality** add karta hai — baghair asli software ka poora core code badlay.
 * Maslan WordPress mein slider, security/activity monitor, ya SEO ka feature chahiye toh us ka plugin install kar liya jata hai.
### 2. Internally Developed vs. Publicly Available Web Application
 * **Internally Developed Web Application:** Woh web application jo kisi company ya organization ne **apne andar ke kaam** ke liye khud banai ho (jaise internal admin panel, employee portal, ya company ka apna custom tool). Yeh aam internet par har aam bande ke liye open nahi hoti.
 * **Publicly Available Web Application:** Woh web application jo **aam logon ya internet users** ke liye khuli ho ya public use/software ke tor par available ho (jaise public websites, open apps, ya publicly available CMS/plugins).
