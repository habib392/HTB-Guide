### Attacking Web Applications

Aaj kal har choti-bari company ke external perimeter mein aik ya aik se zyada **web applications** zaroor hoti hain. Yeh applications simple static websites se le kar **WordPress** jaise **Content Management Systems (CMS)** par chalne walay blogs tak, aur aisi complex applications tak ho sakti hain jin mein sign-up/login ho aur basic users se le kar super admins tak mukhtalif roles hon. Aaj ke dor mein yeh bohot aam nahi raha ke kisi externally facing host ko direct kisi known public exploit (jaise kisi vulnerable service ya Windows RCE flaw) se hack kar liya jaye — halanke aisa kabhi kabhi ho bhi jata hai. Web applications aik bara **attack surface** deti hain, aur un ke dynamic hone ki wajah se woh lagaataar badalti rehti hain (aur aksar nazar-andaaz bhi ho jati hain!). Aik choti si code change bhi koi bara vulnerability ya aisi vulnerabilities ki chain bana sakti hai jinhein jor kar webserver ya environment ke doosray hosts (jaise database servers) tak sensitive data ya **remote code execution (RCE)** mil sakti hai.

Aise flaws milna aam baat hai jo seedha code execution tak le jayen — misal ke taur par aisa **file upload form** jo malicious code upload karne de, ya aisi **file inclusion vulnerability** jise istemal kar ke RCE li ja sakay. Aik mashhoor kamzori jo mukhtalif web applications mein abhi bhi bohot aam hai, woh **SQL injection** hai. Yeh kamzori user ki di gayi input ko unsafe tareeqay se handle karne ki wajah se paida hoti hai. Is se sensitive data tak rasai, database server par files parhne/likhne, aur yahan tak ke remote code execution bhi mil sakti hai.

Humein aksar un web applications par SQL injection vulnerabilities milti hain jo authentication ke liye **Active Directory** istemal karti hain. Jabke hum aam taur par is ke zariye passwords nahi nikal saktay (kyunke Active Directory unhein manage karti hai), hum aksar Active Directory ke zyada tar ya tamam **user email addresses** nikal letay hain, jo aksar un ke usernames bhi hotay hain. Phir is data ko istemal kar ke un web portals par **password spraying attack** kiya ja sakta hai jo authentication ke liye Active Directory istemal karte hain — jaise **VPN** ya **Microsoft Outlook Web Access / Microsoft O365**. Kamyab password spray ke nateejay mein aksar email jaise sensitive data ya seedha corporate network environment ke andar aik foothold mil sakta hai.

---

### Pentester / Red Teamer Ke Lihaz Se Asli Takeaway

Yahan aakhir wala paragraph tumhare **Red Teaming** aur **SQLi** goal ke lihaz se behtareen hai: sirf database dump karne tak mat ruko — agar SQLi se **emails/usernames** mil jayen, toh woh aage **VPN / O365 / SSO portals** par password spraying ya phishing/access ke liye bhi kaam aa saktay hain.

---

### 1. Active Directory (AD) Kya Hai?

**Active Directory** Microsoft ka aik centralized system hai jo baray offices ya companies ke andar **users, computers, passwords, permissions, aur network resources** ko aik hi jagah se control aur manage karta hai.

* **Aam Zindagi Ki Misal:**
Socho aik company mein 200 employees, 150 laptops, printers, aur internal servers hain. Agar har laptop aur server par alag-alag accounts aur passwords banane paren toh sambhalna mushkil ho jayega. **Active Directory** aik central register/manager ki tarah kaam karta hai — aik employee ka aik username/password hota hai, aur usi se woh apna PC login karta hai, email/portal kholta hai, aur jis folder ya server ki usay ijazat hoti hai wahan ja pata hai.
* **Red Team / Pentesting Mein Kyun Aham Hai?**
Companies ke andaruni network aur aksar corporate login portals (VPN, Outlook/O365, internal apps) ka bharosa AD par hota hai. Agar attacker ko valid usernames/emails mil jayen ya AD ke andar access mil jaye, toh woh poori company ke internal network aur data tak pohnchne ki koshish kar sakta hai.

---

### 2. Password Spraying Attack Kya Hai?

**Password spraying** aik aisa tareeqa hai jis mein attacker **bohot saaray usernames/emails** par **sirf aik ya do aam passwords** (jaise `Company@2026`, `Welcome123`, `Pakistan@123`) try karta hai — **aik hi user par hazaron passwords nahi lagata**.

* **Brute Force vs. Password Spraying:**
* **Brute Force:** Aik user `ali@company.com` par 5,000 passwords try karna. Is mein aksar account **lock** ho jata hai ya security alert baj jata hai.
* **Password Spraying:** 500 employees (`ali@`, `usman@`, `bilal@`, waghera) par **sirf 1 password** (`Company2026!`) try karna, phir thora waqt ruk kar doosra aam password try karna. Is tarah har account par sirf 1–2 koshishein hoti hain, is liye account lock out ka khatra kam rehta hai.


* **SQL Injection Ke Sath Kaise Jurta Hai?**
Jaise pichle paragraph mein bataya gaya: agar kisi web app mein SQLi mil jaye aur us se employees ke **emails/usernames** nikal aayen, toh attacker un emails ko le kar company ke **VPN** ya **Microsoft O365 / Outlook Web Access** login page par password spraying kar sakta hai. Agar kisi aik employee ne bhi kamzor ya predictable password rakha ho, toh wahan se entry mil sakti hai.

---

### Aik Line Mein Khulasa

* **Active Directory** = Company ke users, logins, aur access ko central tor par sambhalne wala system.
* **Password Spraying** = Bohat se users par kuch aam passwords aahista-aahista try karna taake account lock na ho.

---




