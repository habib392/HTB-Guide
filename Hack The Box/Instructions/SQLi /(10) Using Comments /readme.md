### Using Comments (Comments Ka Istemal)

Is section mein hum seekhenge ke kaise comments ka istemal karke zyada advanced SQL queries ki logic ko badla (subvert) jata hai aur aakhir mein aik aisi SQL query banayi jati hai jo sahi kaam kare aur login authentication ke process ko bypass kar de.

---

### Comments

Bilkul kisi bhi doosri programming language ki tarah, SQL bhi comments istemal karne ki ijazat deta hai. Comments queries ko document karne (samjhane ke liye likhne) ya query ke kisi khaas hissay ko ignore karwane ke liye istemal hotay hain. Hum MySQL ke saath do qism ke line comments `--` aur `#` istemal kar saktay hain, aur is ke ilawa aik in-line comment `/**/` bhi hota hai (agarche yeh aam taur par basic SQL injections mein istemal nahi hota). `--` ko is tarah istemal kiya ja sakta hai:

```sql
mysql> SELECT username FROM logins; -- Selects usernames from the logins table 

+---------------+
| username      |
+---------------+
| admin         |
| administrator |
| john          |
| tom           |
+---------------+
4 rows in set (0.00 sec)

```

**Note:** SQL mein sirf do dashes (`--`) lagana comment shuru karne ke liye kaafi nahi hota. Is liye un ke baad aik khaali space hona zaroori hai, taake comment `(-- )` se shuru ho, jis ke aakhir mein space ho. Isay kabhi-kabhar URL mein `(--+)` ke taur par encode kiya jata hai, kyunkay URLs mein spaces ko `(+)` se encode kiya jata hai. Baat ko bilkul saaf dikhane ke liye, hum aakhir mein aik aur `(-)` laga denge `(-- -)`, taake space character ka istemal nazar aa sake.

`#` symbol bhi bilkul isi tarah istemal kiya ja sakta hai:

```sql
mysql> SELECT * FROM logins WHERE username = 'admin'; # You can place anything here AND password = 'something'

+----+----------+----------+---------------------+
| id | username | password | date_of_joining     |
+----+----------+----------+---------------------+
|  1 | admin    | p@ssw0rd | 2020-07-02 00:00:00 |
+----+----------+----------+---------------------+
1 row in set (0.00 sec)

```

**Tip:** Agar tum browser ke andar URL mein apna payload daal rahe ho, to `(#)` symbol ko aam taur par aik tag/fragment samjha jata hai, aur yeh URL ke hissay ke taur par server ko pass nahi hoga. Browser ke andar `(#)` ko comment ke taur par istemal karne ke liye, hum `'%23'` istemal kar saktay hain, jo `(#)` symbol ki URL encoded shakal hai.

Server query ke evaluation ke dauran `AND password = 'something'` wale hissay ko ignore kar dega.

---

### Auth Bypass with Comments (Comments Ke Saath Auth Bypass)

Aao apni pichli misaal par wapas chalte hain aur username ke taur par `admin'-- ` inject karte hain. Aakhri (final) query yeh banegi:

```sql
SELECT * FROM logins WHERE username='admin'-- ' AND password = 'something';

```

Jaisa ke hum syntax highlighting se dekh saktay hain, username ab `admin` hai, aur query ka baqi bacha hua hissa ab aik comment ke taur par ignore ho raha hai. Saath hi, is tareeqay se hum yeh bhi yaqeeni bana saktay hain ke query mein kisi qism ka syntax issue na aaye.

Aao inhein login page par istemal karke dekhte hain, aur username `admin'-- ` aur password mein kuch bhi likh kar login karte hain:

Jaisa ke hum dekhte hain, hum authentication ko bypass karne mein kamyaab ho gaye, kyunkay nayi tabdeel shuda query sirf username check karti hai, aur koi doosri shart (condition) baqi nahi rehti.

---

### Another Example (Aik Aur Misaal)

SQL parentheses `(...)` ke istemal ko support karta hai agar application ko kuch khaas sharton ko doosron se pehle check karne ki zaroorat ho. Parentheses ke andar mojood expressions ko doosre operators par tarjeeh (precedence) milti hai aur wo pehle evaluate hotay hain. Aao aisi hi aik situation dekhte hain:

*(Yahan HTB wali query kuch is tarah ki hoti hai: `SELECT * FROM logins WHERE (username='...' AND password='...') AND id > 1;`)*

Upar wali query is baat ko yaqeeni banati hai ke user ki `id` hamesha `1` se bari ho, jo kisi ko bhi `admin` ke taur par login karne se rokegi. Is ke ilawa, hum yeh bhi dekhte hain ke query mein istemal hone se pehle password ko hash kiya gaya tha. Yeh hamain password field ke zariye inject karne se rokega kyunkay hamara input hash mein tabdeel ho jata hai.

Aao pehle valid credentials `admin` / `p@ssw0rd` ke saath login karke dekhte hain ke kya response aata hai.

Tawaqqu ke mutabiq, login fail ho gaya halanke humne bilkul sahi credentials diye thay, kyunkay `admin` ki ID `1` ke barabar hai. To aao ab kisi doosre user, jaise `tom`, ke credentials ke saath login karke dekhte hain.

Aise user ke taur par login karna jis ki `id` `1` ke barabar nahi hai, kamyaab raha. To phir hum `admin` ke taur par kaise login kar saktay hain? Hum comments wale pichle hissay se jaante hain ke hum query ke baqi hissay ko comment out karne ke liye comments istemal kar saktay hain. To aao username ke taur par `admin'-- ` istemal karke dekhte hain.

Login aik syntax error ki wajah se fail ho gaya, kyunkay khule hue parenthesis `(` ko band karne wale parenthesis `)` se balance nahi kiya gaya tha. Query ko kamyaabi se chalane ke liye, hamain aik closing parenthesis `)` shamil karna hoga. Aao ab username `admin')-- ` istemal karke dekhte hain taake bracket band ho jaye aur baqi hissa comment out ho jaye.

Query kamyaab rahi, aur hum `admin` ke taur par login ho gaye. Hamare input ke nateejay mein banne wali aakhri query yeh hai:

```sql
SELECT * FROM logins where (username='admin')

```
