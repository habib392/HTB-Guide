### Databases Ki Do Bari Qismein
 * **Relational vs Non-Relational:** Aam taur par databases ko **Relational Databases** aur **Non-Relational Databases** mein baanta jata hai. Sirf **Relational Databases** mein **SQL** istemal hoti hai, jabke **Non-Relational Databases** rabta/kaam karne ke liye mukhtalif tareeqay istemal kartay hain.
### 1. Relational Databases (RDBMS) Kya Hotay Hain?
 * **Schema Aur Tables:** Yeh sab se aam database qisam hai jo data ka dhancha/template tay karne ke liye **schema** istemal karti hai. Jaise aik company jo cheezon ki bikri, gahakon aur quantity ka record rakhti hai — alag tables mein alag cheezein rakhi ja sakti hain (maslan aik table mein customer info, doosre mein bikri aur qeemat, teesre mein kis ne kab kya khareeda).
 * **Keys Aur Relations (users aur posts Misaal):** Tables ko **keys** ke zariye jora jata hai taake rows ya columns ka data jaldi aur sahih tareeqay se nikala ja sake. Screenshot mein users table (id, username, first_name, last_name) aur posts table (id, user_id, date, content) dikhaye gaye hain. users ki id ko posts ke user_id se jor kar har post ka user maloom kiya ja sakta hai — baghair har post ke saath poori user detail dobara likhe.
 * **Schema Ka Matlab:** Database ke andar tables ke darmiyan jo talluq (relationship) hota hai, usay **Schema** kehte hain.
 * **Fayda Aur Misaal:** Is tarah aik hi query se kisi khaas user ki tamam tables se juray data ko jaldi nikaala ja sakta hai. Aasan structure aur behtar management ki wajah se baray data ke liye yeh fast aur reliable hain. Is ki sab se aam misaal **MySQL** hai (aur **Microsoft Access**, **SQL Server**, **Oracle**, **PostgreSQL** waghera bhi RDBMS hain).
### 2. Non-Relational Databases (NoSQL) Kya Hotay Hain?
 * **Tables/Keys Ke Baghair:** NoSQL database mein tables, rows, columns, primary keys, relationships ya schemas nahi hotay. Is ke bajaye data ki qisam ke mutabiq mukhtalif storage models istemal hotay hain.
 * **Scalable Aur Flexible:** Kyunke is mein koi sakht/defined structure nahi hota, is liye yeh bohat **scalable** aur **flexible** hotay hain — jab data ka dhancha pehle se bilkul fix/structured na ho to NoSQL behtar rehta hai.
 * **Chaar Aam Storage Models:**
   1. **Key-Value**
   2. **Document-Based**
   3. **Wide-Column**
   4. **Graph**
 * **JSON / Key-Value Misaal:** Screenshot mein Key-Value ki misaal di gayi hai (jaise "100001" key aur us ke andar "date" aur "content" wali value, JSON ki shakal mein — bilkul Python ya PHP ki dictionary/key-value pair jaisa).
 * **Misaal Aur Attack:** Is ki sab se aam misaal **MongoDB** hai. In mein **NoSQL injection** hoti hai jo SQL injection se bilkul mukhtalif hai, aur aage kisi module mein parhi jayegi.
