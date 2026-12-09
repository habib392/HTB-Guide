Acha Sawal hai — Habib, ab jab database (web_lab) aur table (users) tumhare apne haath mein hain, toh isay **complete SQLi practice** ke lihaz se expand karne ka sab se clean tareeqa yeh hai ke hum users table mein secret_note (aur/ya password_hash) jaisa column add karein aur aik naya table notes banayein taake aage chal kar tum **column/table enumeration, UNION SELECT extraction, aur sensitive data exposure** ko practically test kar sako.
### Step-By-Step: web_lab Database Ko Update Karne Ka Tareeqa
#### Step 1: phpMyAdmin Kholo Aur web_lab Select Karo
 1. Browser mein **http://localhost/phpmyadmin** (ya [http://127.0.0.1/phpmyadmin](http://127.0.0.1/phpmyadmin)) kholo.
 2. Left sidebar mein **web_lab** database par click karo.
 3. Upar tabs mein **SQL** tab par click karo — yahan hum seedha SQL queries chala kar schema update karenge.
#### Step 2: users Table Mein Naye Columns Add Karo (ALTER TABLE)
Abhi tumhare users table mein id, username, aur role hain. Is mein password_hash aur secret_note add karte hain (yahan password ko plain text ke bajaye hash/sample value rakhenge taake tumhe real-world security practice ki bhi aadat ho):
```sql
ALTER TABLE users
ADD COLUMN password_hash VARCHAR(255) NOT NULL DEFAULT '',
ADD COLUMN secret_note VARCHAR(255) NOT NULL DEFAULT '';

```
Phir **Go** dabao — is se users table ke andar naye columns ban jayenge.
#### Step 3: Existing Users (habib, ali, sara) Ko Sample Data Do (UPDATE)
Ab in naye columns mein sample data daalo taake jab tum UNION ya data extraction test karo, toh tumhe nazar aaye ke kaun sa data leak ho raha hai:
```sql
UPDATE users
SET password_hash = '$2y$10$examplehashforhabib1234567890',
    secret_note = 'Admin backup pin: 8841'
WHERE username = 'habib';

UPDATE users
SET password_hash = '$2y$10$examplehashforali12345678901',
    secret_note = 'Ali draft note'
WHERE username = 'ali';

UPDATE users
SET password_hash = '$2y$10$examplehashforsara1234567890',
    secret_note = 'Editor review checklist'
WHERE username = 'sara';

```
#### Step 4: Aik Naya Table notes Banao (CREATE TABLE + INSERT)
Taake tum **multiple tables** aur **doosre table se data nikalne** ka scenario bhi practice kar sako, aik naya table notes banao:
```sql
CREATE TABLE notes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    owner VARCHAR(100) NOT NULL,
    title VARCHAR(150) NOT NULL,
    content VARCHAR(255) NOT NULL
);

INSERT INTO notes (owner, title, content) VALUES
('habib', 'Server Config', 'Internal staging endpoint is /staging-api'),
('sara', 'Article Ideas', 'SQLi vs Prepared Statements guide');

```
#### Step 5: Browse Tab Se Verify Karo
 1. Left side par **users** par click kar ke **Browse** tab dekho — password_hash aur secret_note columns aur unki values nazar aani chahiyein.
 2. Phir **notes** table par click kar ke **Browse** tab dekho — dono rows nazar aani chahiyein.
### Pentester / Red Teamer Ke Lihaz Se Choti Si Baat
Jab lab ka database khud design karo, toh har table aur column ka maqsad soch kar rakho — users mein sensitive columns (secret_note, password_hash) aur doosra notes table tumhe yeh samajhne mein madad dega ke attacker sirf ek row nahi, balkay **doosre columns aur doosre tables** tak kaise pahunchta hai.
Kya yeh ALTER TABLE, UPDATE, aur CREATE TABLE queries phpMyAdmin mein chala kar Browse tab mein naye columns aur notes table confirm ho gaye?

---

Acha Sawal hai — Habib, pehla hissa bilkul sahi hai ke **hashing one-way hoti hai** aur usay seedha **decode/decrypt nahi kiya ja sakta**, lekin doosra hissa thora sa theek karna zaroori hai: **web server ya backend bhi hash ko wapas real password mein badal kar nahi parh sakta** — balkay backend ka kaam hi kuch aur hota hai!
### Backend / Server Hash Ko Kaise Handle Karta Hai?
 1. **Real Password Kisi Ko Bhi Nahi Pata Hota (Agar Sahi Hash Ho):**
   Jab user account banata hai, toh backend real password (maslan MyPass123) ko hash kar ke database mein password_hash save kar leta hai, aur real password ko wahan store nahi rakhta. Is se agar database leak bhi ho jaye, toh attacker ke paas real password seedha nahi aata.
 2. **Login Ke Waqt Backend Kya Karta Hai? (Compare / Verify, Decode Nahi):**
   Jab user login karne ke liye dobara MyPass123 likhta hai, toh:
   * Backend database se purana password_hash nikalta hai.
   * User ki nayi input (MyPass123) ko usi hashing algorithm se guzar kar **naya hash** banata hai.
   * Phir **dono hashes ko aapas mein match/compare** karta hai — agar dono hashes match kar jayein, toh login allow ho jata hai; agar match na karein, toh login reject.
   * Yaani backend hash ko **decode** nahi karta, balkay **hash-to-hash comparison** karta hai.
### Hashing vs Encryption Mein Chota Sa Farq
 * **Encryption (AES, RSA, TLS):** Do-tarfa (reversible) hoti hai — sahi **key** ho toh ciphertext se wapas plaintext nikala ja sakta hai.
 * **Hashing (bcrypt, SHA-256):** One-way hoti hai — is mein koi decryption key nahi hoti ke hash se asli password wapas nikal aaye. Password storage ke liye aam tor par bcrypt / Argon2 jaisi slow, salted hashing use ki jati hai taake brute-force/guessing mushkil ho.
### Pentester / Red Teamer Ke Lihaz Se Choti Si Baat
Pentest mein jab tumhe password_hash mile, toh yeh mat sochna ke isay "decrypt" kar loon ga — balkay is ki **format/strength** dekho: weak/unsalted hash ho toh offline cracking/hash comparison se test hoti hai, aur strong bcrypt hash ho toh us ki limit samajh kar aage ke attack paths dekho.
Ab yeh baat clear hui ke login ke waqt backend real password nikalne ke bajaye **hashes match** kaise karta hai?
