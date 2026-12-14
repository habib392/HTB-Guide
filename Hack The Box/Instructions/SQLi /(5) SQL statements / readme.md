Yeh **SQL Injection Fundamentals** ka paanchwa hissa (**Section 5 / 17: SQL Statements**) hai, aur ab tum aisi statements dekh rahe ho jin mein **SELECT** bhi shamil hai — jo aage chal kar UNION SELECT aur data nikaalne ke concepts se juda hai.

### 1. INSERT Statement (Naya Record Daalna)
 * **Maqsad:** Table mein naya data/record daalne ke liye INSERT statement istemal hoti hai.
 * **Tamam Columns Ki Value (INSERT INTO table_name VALUES (...)):** Screenshot mein INSERT INTO logins VALUES(1, 'admin', 'p@ssw0rd', '2020-07-02'); se logins table mein aik row daali gayi hai. Is mein table ke tamam columns ke hisaab se values deni parti hain.
 * **Khaas Columns Select Karna:** Agar tum default values (jaise id ya date_of_joining) chhorna chaho, to columns ka naam likh kar sirf unhi ki values de sakte ho — jaise INSERT INTO logins(username, password) VALUES('administrator', 'admin_p@ss');. Lekin NOT NULL wale column ko khaali chhorne par error aayega.
 * **Ek Saath Kayi Records:** Comma se alag karke aik hi query mein kayi rows bhi daali ja sakti hain (jaise john aur tom ke records). Note mein yeh bhi bataya gaya hai ke passwords ko clear text mein store karna buri aadat hai; unhe hash/encrypt karke rakhna chahiye.
### 2. SELECT Statement (Data Nikaalna / Dekhna)
 * **Maqsad:** Table se data nikaalne/parhne ke liye SELECT istemal hota hai (aur aage chal kar yeh SQLi mein bhi bohat kaam aata hai).
 * **Saara Data (SELECT * FROM table_name;):** * (asterisk) wildcard ke taur par kaam karta hai aur table ke **tamam columns** dikhata hai, jabke FROM table batata hai. Jaise SELECT * FROM logins; se poore logins table ke records nazar aaye.
 * **Khaas Columns (SELECT col1, col2 FROM table_name;):** Agar sirf kuch columns dekhne hon to unka naam likhte hain — jaise SELECT username,password FROM logins; se sirf username aur password aaye.
### 3. DROP Statement (Table Ya Database Hamesha Ke Liye Khatam Karna)
 * **Maqsad:** Server se tables aur databases hatane ke liye DROP istemal hota hai.
 * **Misaal:** DROP TABLE logins; se logins table bilkul khatam ho gaya aur SHOW TABLES; par Empty set aaya. Note mein khabardar kiya gaya hai ke DROP baghair confirmation ke hamesha aur poori tarah delete kar deta hai, is liye ehtiyat se chalana chahiye.
### 4. ALTER Statement (Table Ka Structure / Columns Badalna)
 * **Maqsad:** ALTER kisi maujooda table ka naam, fields, ya columns badalne/add/delete karne ke liye hota hai.
 * **Ahem Commands (logins table par):**
   * ADD: Naya column daalna — ALTER TABLE logins ADD newColumn INT;
   * RENAME COLUMN: Column ka naam badalna — ALTER TABLE logins RENAME COLUMN newColumn TO newerColumn;
   * MODIFY: Column ki data type badalna — ALTER TABLE logins MODIFY newerColumn DATE;
   * DROP: Column hatana — ALTER TABLE logins DROP newerColumn;
 * **Permissions:** Yeh sab tabhi chalega jab tumhare paas us table par kaafi privileges hon.
### 5. UPDATE Statement (Maujooda Record Badalna)
 * **Maqsad:** ALTER table ki properties/structure badalta hai, jabke UPDATE table ke andar maujood records ki values ko shart (WHERE) ke mutabiq update karta hai.
 * **Misaal:** UPDATE logins SET password = 'change_password' WHERE id > 1; ne un tamam records ka password badal diya jahan id 1 se bara tha (aur id = 1 wala admin waisa hi raha). Note mein likha hai ke WHERE lagana zaroori hai taake pata chale kin records ko update karna hai, aur WHERE aage agle hisse mein discuss hoga.

---

### Q

Haan ab iss note main bhi mostly information web developers ky liye hi thi, jo meray liye yani as a pentester ky liye thi wo bhi btao

### A

Yeh bilkul sahi filter laga rahe ho — aur yeh tumhare CWES goal aur web pentesting ki practical zaroorat ke bilkul mutabiq hai.
Is section ki zyada tar baatein database manage/design karne walon ke hisaab se likhi gayi hain, lekin **aik pentester ke taur par** is mein se sirf yeh chund cheezein tumhare kaam ki hain:
### Pentester Ke Liye Asal Kaam Ki Baatein
 * **SELECT Statement (Sab Se Zaroori):** Web SQL injection mein data nikaalne ke waqt (khaas taur par UNION SELECT ke zariye) aksar SELECT query hi chal rahi hoti hai. Is liye SELECT * FROM ... aur SELECT col1, col2 FROM ... ka kaam samajhna pentester ke liye seedha faida mand hai.
 * **Passwords Hash Hone Chahiye (INSERT Note):** Screenshot ke note mein likha hai ke passwords plain text mein nahi balkay hashed/encrypted hone chahiye. Aik pentester ke taur par yeh jaanna zaroori hai ke agar SQLi se database dump milta hai to passwords aksar hash ki shakal mein milte hain (jinhain crack karna parta hai), har jagah seedha plain password nahi milta.
 * **WHERE Condition Ki Ahmiyat (UPDATE Note):** Jab kisi query mein WHERE lagta hai to wo sirf khaas rows ko target karti hai. Pentesting mein jab tum injection ke zariye logic ya conditions badaltay ho, to WHERE ka kaam samajhna query ko sahih tarah samajhne mein madad deta hai.
 * **Privileges Ka Farq (DROP / ALTER):** Agar tum kisi SQLi ya database access ke zariye DROP ya ALTER jaisi cheez soch bhi rahe ho, to us ke liye database user ke paas kaafi privileges hone zaroori hain — kam privileges wale user se yeh kaam nahi hotay.
### Baqi Kya Kuch Tumhare Kaam Ka Nahi?
 * INSERT, UPDATE, DROP, ALTER ka full syntax ya table mein naye columns add/rename/modify karna — yeh sab database administration aur development ka kaam hai. Pentester ke taur par inhe ratne ki zaroorat nahi.
