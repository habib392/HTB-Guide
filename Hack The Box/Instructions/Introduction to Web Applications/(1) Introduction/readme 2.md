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

### Attack Chaining Aur Real-World Impact

Yeh misal dikhati hai ke aik hi web application vulnerability se kitna nuqsan ho sakta hai — khas kar jab usay **"chain"** kiya jaye, yani aik application se data nikal kar company ke external infrastructure ke doosray hisson par attack karne ke liye istemal kiya jaye. Aik acha aur mukammal infosec professional woh hai jo web applications ko achi tarah samjhta ho aur web apps par attack karne mein utna hi comfortable ho jitna network pentesting aur Active Directory attacks mein. Jis pentester ki web applications mein buniyad mazboot hoti hai, woh aksar doosron se aage nikal jata hai aur aise flaws pakar leta hai jo baqi log nazar-andaaz kar dete hain.

Web application attacks aur un ke asraat ki kuch aur real-world misalein neeche di gayi hain:

| Flaw (Kamzori) | Real-World Scenario (Asli Misal) |
| --- | --- |
| **SQL Injection** | Active Directory ke usernames nikal kar VPN ya email portal par password spraying attack karna. |
| **File Inclusion** | Source code parh kar koi chupa hua page ya directory dhoondhna jo aisi extra functionality khol de jis se remote code execution mil sakay. |
| **Unrestricted File Upload** | Aisi web app jahan user profile picture upload kar sakay, lekin sirf images ke bajaye koi bhi file type upload karne ki ijazat ho. Malicious code upload kar ke poore web app server ka control liya ja sakta hai. |
| **Insecure Direct Object Referencing (IDOR)** | Jab broken access control jaisi kamzori ke sath mil jaye, toh kisi doosre user ki files ya functionality tak rasai de sakti hai. Maslan apni profile edit karne ke liye `/user/701/edit-profile` khulta ho — agar `701` badal kar `702` kar dein toh shayad kisi doosre user ki profile edit ho jaye! |
| **Broken Access Control** | Aisi app jahan naya account banaya ja sakay. Agar registration ka design kamzor ho toh user register karte waqt hi **privilege escalation** kar sakta hai. Maslan POST request mein `username=bjones&password=Welcome1&email=bjones@inlanefreight.local&roleid=3` ja raha ho — agar `roleid` badal kar `0` ya `1` kar diya jaye toh shayad direct **admin user** ban jaye aur app ke bohot se unintended features khul jayen. |

In aam web application attacks aur un ke asraat se aahista-aahista waqfiyat paida karo. Agar abhi koi term ajnabi ya nayi lagay toh pareshan na ho — jaise jaise tum aage barho ge aur step-by-step seekho ge, yeh sab cheezein clear hoti jayengi.

---

### Aakhir Ki Kaam Ki Baat

Web applications ko gehrai se samajhna aur mukhtalif application stacks se waqif hona bohot zaroori hai. Hum in attacks ko apni Academy journey mein, main HTB platform par, aur real-life assessments mein baar baar dekhenge. Chalo aage barhte hain aur web applications ke structure aur function ko seekhte hain taake hum behtar samajh walay attacker banen, apni pehchan banayen, aur woh kamzoriyan pakar saken jo doosre miss kar dete hain.

---

### Pentester Ke Lihaz Se Choti Si Tip

Jab bhi kisi form, URL, ya `POST` request mein koi **ID** (`701`) ya **role/permission parameter** (`roleid=3`) dekho, toh hamesha socho: *"Kya main is value ko change kar ke kisi doosre user ka data ya higher access le sakta hoon?"* — yahi **IDOR** aur **Broken Access Control** ki asli soch hai.

---

Pichle module text mein yeh bataya gaya tha ke **Active Directory ke andar se** website ke users nahi nikalte, balkay jab kisi **website (`example.com`) ke andar SQL Injection hoti hai** — aur `example.com` ka authentication/user system **Active Directory** se jura hota hai — tab attacker `example.com` ki **SQL injection** ke zariye wahan store/linked **Active Directory users ke usernames ya emails** nikal sakta hai (jabke passwords AD manage karta hai is liye direct nahi nikalte).

---

### `example.com` Ke Sath Scenario Kaise Banta Hai?

Socho `example.com` aik employee portal, HR directory, ya support app hai jo company ke internal **Active Directory** users ki info/emails use karti hai.

1. **Vulnerable Input Milna (`example.com`):**
Attacker dekhta hai ke `example.com` par aik search ya profile lookup endpoint hai, jahan user input direct backend database query mein ja raha hai (jaise `[https://example.com/lookup?user=habib](https://example.com/lookup?user=habib)`).
2. **SQL Injection Se Database / Linked AD User Data Nikalna:**
Agar `user` parameter sanitize nahi hua, toh attacker SQL injection payload test kar ke database table ya query structure samajhta hai (maslan `UNION` ya error/boolean/time-based techniques se).
Agar us application ke database ya connected directory records mein employees ke usernames/emails maujood hain — jaise:
* `habib.khan@example.com`
* `usman.ali@example.com`
* `bilal.ahmed@example.com`
toh attacker wahan se valid usernames/emails ki list collect kar leta hai.


3. **Agla Qadam — Password Spraying (`example.com` Ke AD Portals Par):**
Ab jab attacker ke pas `example.com` ke valid employee usernames/emails aa gaye, toh woh unhein **Active Directory se authenticate hone walay portals** (jaise `vpn.example.com` ya `mail.example.com` / O365) par **password spraying** ke liye use kar sakta hai — yani sab usernames par aik hi common password (jaise `Example@2026`) try karna.

---

### Aik Zaroori Clarification

* **Direct Active Directory se** attacker internet se baith kar aise hi usernames nahi nikal leta jab tak AD exposed ya misconfigured na ho; asli entry point aksar **web app (`example.com`) ki SQL injection** (ya misconfiguration / exposed info) hoti hai jo phir AD ke usernames deti hai.
* Authorized pentest ya lab mein yeh test **sirf scope aur permission ke andar** hi kiya jata hai.
