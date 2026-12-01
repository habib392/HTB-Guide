### Attacking Web Applications

Aaj kal har choti-bari company ke external perimeter mein aik ya aik se zyada **web applications** zaroor hoti hain. Yeh applications simple static websites se le kar **WordPress** jaise **Content Management Systems (CMS)** par chalne walay blogs tak, aur aisi complex applications tak ho sakti hain jin mein sign-up/login ho aur basic users se le kar super admins tak mukhtalif roles hon. Aaj ke dor mein yeh bohot aam nahi raha ke kisi externally facing host ko direct kisi known public exploit (jaise kisi vulnerable service ya Windows RCE flaw) se hack kar liya jaye — halanke aisa kabhi kabhi ho bhi jata hai. Web applications aik bara **attack surface** deti hain, aur un ke dynamic hone ki wajah se woh lagaataar badalti rehti hain (aur aksar nazar-andaaz bhi ho jati hain!). Aik choti si code change bhi koi bara vulnerability ya aisi vulnerabilities ki chain bana sakti hai jinhein jor kar webserver ya environment ke doosray hosts (jaise database servers) tak sensitive data ya **remote code execution (RCE)** mil sakti hai.

Aise flaws milna aam baat hai jo seedha code execution tak le jayen — misal ke taur par aisa **file upload form** jo malicious code upload karne de, ya aisi **file inclusion vulnerability** jise istemal kar ke RCE li ja sakay. Aik mashhoor kamzori jo mukhtalif web applications mein abhi bhi bohot aam hai, woh **SQL injection** hai. Yeh kamzori user ki di gayi input ko unsafe tareeqay se handle karne ki wajah se paida hoti hai. Is se sensitive data tak rasai, database server par files parhne/likhne, aur yahan tak ke remote code execution bhi mil sakti hai.

Humein aksar un web applications par SQL injection vulnerabilities milti hain jo authentication ke liye **Active Directory** istemal karti hain. Jabke hum aam taur par is ke zariye passwords nahi nikal saktay (kyunke Active Directory unhein manage karti hai), hum aksar Active Directory ke zyada tar ya tamam **user email addresses** nikal letay hain, jo aksar un ke usernames bhi hotay hain. Phir is data ko istemal kar ke un web portals par **password spraying attack** kiya ja sakta hai jo authentication ke liye Active Directory istemal karte hain — jaise **VPN** ya **Microsoft Outlook Web Access / Microsoft O365**. Kamyab password spray ke nateejay mein aksar email jaise sensitive data ya seedha corporate network environment ke andar aik foothold mil sakta hai.

---

### Pentester / Red Teamer Ke Lihaz Se Asli Takeaway

Yahan aakhir wala paragraph tumhare **Red Teaming** aur **SQLi** goal ke lihaz se behtareen hai: sirf database dump karne tak mat ruko — agar SQLi se **emails/usernames** mil jayen, toh woh aage **VPN / O365 / SSO portals** par password spraying ya phishing/access ke liye bhi kaam aa saktay hain.

Ab is module ka agla kaunsa hissa aaya hai?

