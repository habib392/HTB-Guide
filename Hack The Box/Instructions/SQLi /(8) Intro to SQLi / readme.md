Ab hum **asli web pentesting aur SQL injection** wale hissay (**Section 8 / 17: Intro to SQL Injections**) par aa gaye hain. Is section mein jo PHP code aur SQLi types samjhayi gayi hain, wo bilkul waise hi hain jaise tumne apni local XAMPP lab mein banayi thi.

### 1. Web Applications Mein SQL Kaise Chalti Hai? (PHP Misaal)
 * **Database Connection Aur Query:** PHP mein web application pehle new mysqli("localhost", "root", "password", "users") se database se connect hoti hai aur SELECT * FROM logins jaisi query chala kar data screen par print karti hai.
 * **Vulnerable User Input:** Jab user search box mein kuch likhta hai (maslan $_POST['findUser']), to PHP code us input ko baghair check kiye seedha query mein jor deta hai:
   $query = "select * from logins where username like '%$searchInput'";
 * **Khatra:** Agar user input ko securely code/sanitize na kiya jaye to yahin se **SQL injection** paida hoti hai.
### 2. Injection Kya Hai Aur Single Quote (') Se Query Kaise Tootti Hai?
 * **Sanitization:** User input mein se special characters (jaise ') hatane ko sanitization kehte hain taake injection ki koshish nakam ho.
 * **Normal Input vs Malicious Input:**
   * Agar tum admin likho to query banti hai like '%admin', yani sirf admin search hota hai.
   * Agar tum seedha SHOW DATABASES; likh do to bhi wo quotes ke andar reh kar sirf aik text string ('%SHOW DATABASES;') samjha jayega aur SQL command ke taur par nahi chalega.
   * Lekin agar tum input mein **1'; DROP TABLE users;--** daalo, to pehle wala **'** string ki had ko tor deta hai aur us ke baad likha hua SQL code asli command ban kar chal sakta hai.
 * **Ahem Note (Stacked Queries):** Note mein bataya gaya hai ke misaal ko aasan rakhne ke liye semicolon (;) ke baad doosri query dikhayi gayi hai, lekin **MySQL** mein aam taur par semicolon se doosri query chalana mumkin nahi hota (jabke **MSSQL** aur **PostgreSQL** mein mumkin hota hai).
### 3. Syntax Errors Aur Comments Ka Kirdar
 * **Trailing Quote Error:** Upar wali misaal mein aakhir mein asal query ka aik akela single quote (') bach jata hai (... DROP TABLE users;'), jis ki wajah se Error: near line 1: near "'": syntax error aata hai.
 * **Query Ko Valid Rakhna:** Kamyaab SQLi ke liye zaroori hai ke hamari injection ke baad poori SQL query syntax ke lihaz se bilkul valid rahe — khaas taur par jab hamare paas website ka source code na ho.
 * **Do Hal:** Is bache hue aakhri hissay ko khatam karne ya sambhalne ke liye ya to **SQL comments** (jaise -- ya #) istemal hotay hain (jo agle sections mein aayenge), ya phir multiple single quotes (') ke zariye syntax balance kiya jata hai.
### 4. SQL Injections Ki Teen Bari Qismein (Chart)
SQL injection ko is buniyad par baanta jata hai ke hamain us ka output/nateeja kaise aur kahan milta hai:
 * **1. In-band SQLi (Seedha Screen Par Output):**
   * Jab asal query aur hamari nayi query dono ka nateeja seedha web page (front-end) par print ho kar nazar aaye. Is ki do qismein hain:
     * **Union Based:** Jab hum UNION laga kar kisi khaas column ki jagah par apna data front-end par print karwatay hain. (Is module mein isi par focus hoga.)
     * **Error Based:** Jab front-end par PHP ya SQL ke errors nazar aa rahe hon, to hum jaan boojh kar aisa SQL error paida kartay hain jis ke message mein hamara required data likha aa jaye.
 * **2. Blind SQLi (Screen Par Data Nazar Nahi Aata):**
   * Jab page par query ka output print nahi hota, to hum SQL logic laga kar aik-aik character karke data nikaaltay hain. Is ki bhi do qismein hain:
     * **Boolean Based:** Hum true/false wali condition lagatay hain aur page ke normal response ya badle hue response se andaza lagatay hain ke shart sach hui ya ghalat.
     * **Time Based:** Hum Sleep() function lagatay hain — agar shart sach ho to page kuch seconds ruk kar load hota hai, jis se pata chal jata hai ke hamara guess sahi tha.
 * **3. Out-of-band SQLi (OOB):**
   * Jab front-end par bilkul koi output ya delay ka farq bhi nazar na aaye, to hum database ko majboor kartay hain ke wo data kisi bahar ke remote server (jaise DNS request) par bheje aur hum wahan se usay utha lein.
