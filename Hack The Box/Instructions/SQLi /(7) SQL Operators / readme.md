Yeh **SQL Operators** wala section hai, aur aik pentester ke taur par yeh **bohat kaam ki cheez hai** — kyunkay SQL injection payloads (OR, AND, !=, precedence) isi logic par chalte hain.
### 1. Logical Operators (AND, OR, NOT) Aur 1 / 0 Ka Matlab
 * MySQL mein 1 ka matlab **True** (sach) aur 0 ka matlab **False** (ghalat) hota hai (koi bhi non-zero number true maana jata hai).
 * **AND:** Jab **dono** shartein (condition1 aur condition2) sach hon to result 1 (true) aata hai; aik bhi ghalat ho to 0 (false).
   * SELECT 1 = 1 AND 'test' = 'test'; -> 1 (dono sach hain)
   * SELECT 1 = 1 AND 'test' = 'abc'; -> 0 (doosri shart ghalat hai)
 * **OR:** Jab **kam az kam aik** shart sach ho to result 1 (true) aata hai; dono ghalat hon tab 0 (false).
   * SELECT 1 = 1 OR 'test' = 'abc'; -> 1 (1 = 1 sach hai)
   * SELECT 1 = 2 OR 'test' = 'abc'; -> 0 (dono ghalat hain)
 * **NOT:** Result ko **ulta** kar deta hai (1 ko 0 aur 0 ko 1).
   * SELECT NOT 1 = 1; -> 0
   * SELECT NOT 1 = 2; -> 1
### 2. Symbol Operators Aur Queries Mein Istemal
 * **Symbols:** AND ke liye &&, OR ke liye ||, aur NOT ke liye ! (aur "not equal to" ke liye !=) istemal hota hai.
 * **Queries Mein Misaalein:**
   * SELECT * FROM logins WHERE username != 'john'; -> wo tamam users dikhata hai jin ka username john nahi hai (admin, administrator, tom).
   * SELECT * FROM logins WHERE username != 'john' AND id > 1; -> sirf wo records dikhata hai jin mein id 1 se bari ho **aur** username john na ho (administrator, tom).
### 3. Operator Precedence (Pehle Kaun Chalega?)
Jab aik hi query mein kayi operations hon, to pehle upar wale chalte hain aur phir neeche wale:
 1. Math multiply/divide/modulus: /, *, %
 2. Math plus/minus: +, -
 3. Comparison: =, >, <, <=, >=, !=, LIKE
 4. NOT (!)
 5. AND (&&)
 6. OR (||)
 * **Misaal:** SELECT * FROM logins WHERE username != 'tom' AND id > 3 - 2;
   * Pehle 3 - 2 calculate ho kar 1 banta hai.
   * Phir username != 'tom' aur id > 1 check hotay hain.
   * Aakhir mein AND se dono shartein poori karne wale records (administrator aur john) nikal aatay hain.
### Pentester Ke Liye Kyun Zaroori Hai?
 * Jab tum kisi login ya WHERE query mein ' OR 1=1-- ya ' AND 1=2-- jaise payloads daaltay ho, to wahin yeh OR / AND logic aur operator precedence kaam karti hai — kabhi precedence ya AND/OR ki wajah se payload break ho jata hai ya unexpectedly chal jata hai.
