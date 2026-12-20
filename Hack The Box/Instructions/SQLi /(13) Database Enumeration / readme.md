### Database Enumeration (Section 13 / 17)
Pichlay sections mein humne MySQL ki mukhtalif SQL queries aur SQL injections ke istemal ke baray mein seekha. Is section mein us sab ko practical taur par istemal karte hue SQL injection ke andar SQL queries ke zariye database se data gather kiya jata hai.
### MySQL Fingerprinting
Database ko enumerate karne se pehle, aam taur par hamain yeh pehchanna parta hai ke hum kis qism ke DBMS ke saath deal kar rahe hain. Is ki wajah yeh hai ke har DBMS ki queries mukhtalif hoti hain, aur usay jaanne se hamain pata chalta hai ke kaun si queries istemal karni hain.
Shuruati andazay ke taur par, agar HTTP responses mein webserver Apache ya Nginx nazar aaye, to yeh acha andaza hota hai ke webserver Linux par chal raha hai, is liye DBMS ghaleban MySQL hai. Yahi baat Microsoft DBMS par bhi laagu hoti hai agar webserver IIS ho, to ghaleban wo MSSQL hoga. Taaham, yeh aik door ka andaza hai, kyunkay kisi bhi operating system ya web server par bohat se doosre databases bhi istemal ho saktay hain. Is liye, database ki qism fingerprint karne ke liye mukhtalif queries test ki jaati hain.
Kyunkay is module mein hum MySQL cover karte hain, aao MySQL databases ko fingerprint karte hain. Neeche di gayi queries aur un ka output batate hain ke hum MySQL ke saath deal kar rahe hain:
| Payload | When to Use | Expected Output | Wrong Output |
|---|---|---|---|
| SELECT @@version | Jab hamain full query output mil raha ho | MySQL Version (maslan 10.3.22-MariaDB-1ubuntu1) | MSSQL mein MSSQL version aata hai; baqi DBMS mein error |
| SELECT POW(1,1) | Jab hamain sirf numeric output mil raha ho | 1 | Baqi DBMS mein error |
| SELECT SLEEP(5) | Blind / No Output | Page response 5 seconds delay hota hai aur 0 return hota hai | Baqi DBMS mein response delay nahi hoga |
Jaisa ke humne pichle section ki misaal mein dekha, jab humne @@version try kiya, to hamain yeh mila:
http://SERVER_IP:PORT/search.php?port_code=cn' UNION select 1,@@version,3,4-- -
Output 10.3.22-MariaDB-1ubuntu1 ka matlab hai ke hum MySQL jaisay MariaDB DBMS ke saath deal kar rahe hain. Kyunkay hamare paas direct query output hai, hamain baqi payloads test karne ki zaroorat nahi parti, warna hum unhein bhi test karke dekh saktay hain.
### INFORMATION_SCHEMA Database
UNION SELECT ke zariye tables se data nikaalne ke liye, hamain apni SELECT queries ko sahi tarah banana hota hai. Is ke liye hamain yeh maloomat chahiye hoti hain:
 * Databases ki list
 * Har database ke andar tables ki list
 * Har table ke andar columns ki list
Is maloomat ke saath, hum DBMS ke andar kisi bhi database ke kisi bhi table ke kisi bhi column se data dump karne ke liye apna SELECT statement bana saktay hain. Yahin par hum INFORMATION_SCHEMA database ka istemal karte hain.
INFORMATION_SCHEMA database mein server par mojood databases aur tables ke baray mein metadata hota hai. SQL injection vulnerabilities ko exploit karte waqt yeh database bohat ahem kirdar ada karta hai. Kyunkay yeh aik alag database hai, is liye hum is ke tables ko seedha SELECT statement se call nahi kar saktay. Agar hum SELECT statement mein sirf table ka naam likhein, to wo usi database ke andar tables talash karega.
Is liye, kisi doosre DB mein mojood table ko refer karne ke liye, hum dot (.) operator istemal kar saktay hain. Misaal ke taur par, my_database naam ke database mein mojood users table ko SELECT karne ke liye hum yeh likh saktay hain:
```sql
SELECT * FROM my_database.users;
```[span_34](start_span)[span_34](end_span)

Bilkul isi tarah, hum `INFORMATION_SCHEMA` database mein mojood tables bhi dekh saktay hain[span_35](start_span)[span_35](end_span).

---

### SCHEMATA

Apni enumeration shuru karne ke liye, hamain yeh maloom karna hoga ke DBMS par kaun se databases available hain[span_36](start_span)[span_36](end_span). `INFORMATION_SCHEMA` database mein mojood `SCHEMATA` table mein server par mojood tamam databases ki maloomat hoti hai[span_37](start_span)[span_37](end_span). Isay database names hasil karne ke liye istemal kiya jata hai taake hum unhein query kar sakein[span_38](start_span)[span_38](end_span). `SCHEMA_NAME` column mein is waqt mojood tamam database names hotay hain[span_39](start_span)[span_39](end_span).

Pehle isay local database par test karke dekhte hain ke query kaise istemal hoti hai:

```sql
mysql> SELECT SCHEMA_NAME FROM INFORMATION_SCHEMA.SCHEMATA;
+--------------------+
| SCHEMA_NAME        |
+--------------------+
| mysql              |
| information_schema |
| performance_schema |
| ilfreight          |
| dev                |
+--------------------+
5 rows in set (0.01 sec)
```[span_40](start_span)[span_40](end_span)

Hamain `ilfreight` aur `dev` databases nazar aate hain[span_41](start_span)[span_41](end_span).

**Note:** Pehle teen databases default MySQL databases hain aur kisi bhi server par mojood hotay hain, is liye DB enumeration ke dauran hum aam taur par unhein ignore karte hain[span_42](start_span)[span_42](end_span). Kabhi-kabhar choutha `'sys'` DB bhi hota hai[span_43](start_span)[span_43](end_span).

Ab, yahi kaam `UNION` SQL injection ke zariye is payload se karte hain:

```sql
cn' UNION select 1,schema_name,3,4 from INFORMATION_SCHEMA.SCHEMATA-- -
```[span_44](start_span)[span_44](end_span)

Ek baar phir, default databases ke ilawa hamain do databases `ilfreight` aur `dev` nazar aate hain[span_45](start_span)[span_45](end_span). Aao maloom karte hain ke web application ports ka data nikaalne ke liye kis database par chal rahi hai[span_46](start_span)[span_46](end_span). Hum current database `SELECT database()` query se maloom kar saktay hain — bilkul usi tarah jaise pichle section mein DBMS version maloom kiya tha[span_47](start_span)[span_47](end_span):

```sql
cn' UNION select 1,database(),2,3-- -
```[span_48](start_span)[span_48](end_span)

Hamain database ka naam `ilfreight` nazar aata hai[span_49](start_span)[span_49](end_span). Taaham, doosra database `dev` dilchasp lagta hai, is liye us se tables nikaalne ki koshish karte hain[span_50](start_span)[span_50](end_span).

---

### TABLES

`dev` database se data dump karne se pehle, hamain tables ki list leni hogi taake `SELECT` statement se unhein query kar sakein[span_51](start_span)[span_51](end_span). Kisi database ke andar tamam tables maloom karne ke liye, hum `INFORMATION_SCHEMA` database mein `TABLES` table istemal kar saktay hain[span_52](start_span)[span_52](end_span).

`TABLES` table mein poore database ke tamam tables ki maloomat hoti hai[span_53](start_span)[span_53](end_span). Is table mein multiple columns hotay hain, lekin hamari dilchaspi `TABLE_SCHEMA` aur `TABLE_NAME` columns mein hai[span_54](start_span)[span_54](end_span). `TABLE_NAME` column mein table names hotay hain, jabke `TABLE_SCHEMA` column us database ki taraf ishara karta hai jis se har table talluq rakhta hai[span_55](start_span)[span_55](end_span). Yeh kaam bilkul waise hi kiya ja sakta hai jaise humne database names maloom kiye thay[span_56](start_span)[span_56](end_span). Misaal ke taur par, `dev` database ke andar tables maloom karne ke liye hum yeh payload istemal kar saktay hain:

```sql
cn' UNION select 1,TABLE_NAME,TABLE_SCHEMA,4 from INFORMATION_SCHEMA.TABLES where table_schema='dev'-- -
```[span_57](start_span)[span_57](end_span)

**Note:** Dekho humne `2` aur `3` numbers ko `TABLE_NAME` aur `TABLE_SCHEMA` se badal diya taake aik hi query mein dono columns ka output mil jaye[span_58](start_span)[span_58](end_span). Saath hi humne `where table_schema='dev'` condition is liye lagayi taake sirf `'dev'` database ke tables aayein, warna tamam databases ke tables aa jaate jo bohat zyada ho saktay hain[span_59](start_span)[span_59](end_span).

Hamain `dev` database mein chaar tables nazar aate hain: `credentials`, `framework`, `pages`, aur `posts`[span_60](start_span)[span_60](end_span)[span_61](start_span)[span_61](end_span). Misaal ke taur par, `credentials` table mein sensitive maloomat ho sakti hain[span_62](start_span)[span_62](end_span)[span_63](start_span)[span_63](end_span).

---

### COLUMNS

`credentials` table ka data dump karne ke liye, hamain pehle us table ke column names maloom karne honge, jo `INFORMATION_SCHEMA` database mein `COLUMNS` table mein milte hain[span_64](start_span)[span_64](end_span). `COLUMNS` table mein tamam databases mein mojood tamam columns ki maloomat hoti hai[span_65](start_span)[span_65](end_span). Is se hamain kisi table ko query karne ke liye column names mil jaate hain[span_66](start_span)[span_66](end_span). Is ke liye `COLUMN_NAME`, `TABLE_NAME`, aur `TABLE_SCHEMA` columns istemal kiye ja saktay hain[span_67](start_span)[span_67](end_span). Pehle ki tarah, `credentials` table mein column names maloom karne ke liye yeh payload try karte hain:

```sql
cn' UNION select 1,COLUMN_NAME,TABLE_NAME,TABLE_SCHEMA from INFORMATION_SCHEMA.COLUMNS where table_name='credentials'-- -
```[span_68](start_span)[span_68](end_span)

Is table ke do columns hain jin ke naam `username` aur `password` hain[span_69](start_span)[span_69](end_span). Hum is maloomat ko istemal karke table se data dump kar saktay hain[span_70](start_span)[span_70](end_span).

---

### Data

Ab jabke hamare paas tamam maloomat hain, hum apni `UNION` query bana saktay hain taake `dev` database mein mojood `credentials` table ke `username` aur `password` columns ka data dump ho[span_71](start_span)[span_71](end_span). Hum columns `2` aur `3` ki jagah `username` aur `password` rakh saktay hain:

```sql
cn' UNION select 1, username, password, 4 from dev.credentials-- -
```[span_72](start_span)[span_72](end_span)

**Remember:** `dev` database ke andar `credentials` ko refer karne ke liye dot operator bhoolna mat, kyunkay hum pehle bataye gaye mutabiq `ilfreight` database mein chal rahe hain[span_73](start_span)[span_73](end_span).

Hum `credentials` table ki tamam entries hasil karne mein kamyaab ho gaye, jin mein sensitive maloomat jaisay password hashes aur aik API key shamil hain[span_74](start_span)[span_74](end_span).

```

### Q

Metadata kya hota hai?

Dosra yeh ky mujy yeh sqli ky liye enumeration ka tariqa kuch khaas samj nhi aaya lekin jitna samj aaya hai woh dekho

As a pentester main kisi bhi website main sqli test krny ky liye kisi bhi parameter ky zariye sub sy pehly database name find krny ki koshish karon ga yani database ki list nikalon ga. (Note: DBMS aik system hai jis ky zariye sub databases manage hoty hain iss liye background main almost haar website pr DBMS hi use hota hai isky baray main find krny ki zaroorat nhi hoti) Phir database list ky baad table, or phir columns or phir username or password nikalna

### A

Yeh bilkul practical aur groundwork wala sawal hai — enumeration ka flow samajhna SQLi exploitation ke liye bohat zaroori hai.
### 1. Metadata Kya Hota Hai?
**Metadata** ka simple matlab hai: **"data ke baray mein data"** — yaani asal records nahi, balkay un records aur structures ki description/info.
 * **Database Ki Zaban Mein:**
   * Tumhara asal data yeh hai: admin, password hash, API key, ya posts ke mazameen.
   * **Metadata** yeh hai: is server par kaun-kaun se databases hain (ilfreight, dev), un mein kaun-kaun se tables hain (credentials, posts), aur un tables mein kaun-kaun se columns hain (username, password).
 * **Aik Choti Si Misaal:** Jaise kisi book ke andar ki kahani asal data hai, aur shuru ka **Index / Table of Contents** metadata hai — jo batata hai ke kaun sa chapter kis page par hai. INFORMATION_SCHEMA database SQL server ka wahi index hai.
### 2. Tumhari Enumeration Line Par Correction (DBMS Ka Note)
Tumhara overall flow (DB list -> tables -> columns -> data) bilkul sahi hai, lekin **DBMS wale note** mein aik choti si correction zaroori hai:
 * **Ghalat Fehmi:** "Har website par aik hi DBMS hota hai, is liye fingerprint karne ki zaroorat nahi."
 * **Asal Haqeeqat:** DBMS aik *category* hai (Database Management System), lekin us ke andar **different engines/flavours** hotay hain — jaise **MySQL / MariaDB**, **PostgreSQL**, **MSSQL**, **Oracle**, **SQLite**.
 * **Pentester Ko Kyun Check Karna Parta Hai?**
   * Har DBMS ka metadata aur syntax alag hota hai.
   * MySQL/MariaDB mein INFORMATION_SCHEMA.SCHEMATA aur @@version chalta hai, lekin Oracle ya MSSQL mein system views aur functions mukhtalif hotay hain.
   * Is liye **fingerprinting** (jaise @@version, SLEEP(), ya error behavior dekhna) bekar nahi hoti — balkay galat payload bhej kar waqt aur noise bachati hai.
### 3. Enumeration Ka Asal Tareeqa (Step-by-Step Flow)
 1. **Columns & Visible Slots:** Pehle ORDER BY ya UNION SELECT 1,2,3... se column count aur printed positions check karo.
 2. **DBMS & Current DB:** Pehchana ke engine kaun sa hai (MySQL, MSSQL, waghera) aur database() se current DB dekha.
 3. **Databases (Schemas):** INFORMATION_SCHEMA.SCHEMATA se databases ki list nikalo (default mysql, information_schema, performance_schema aksar skip karte hain).
 4. **Tables:** INFORMATION_SCHEMA.TABLES mein table_schema='target_db' laga kar tables nikalo.
 5. **Columns:** INFORMATION_SCHEMA.COLUMNS mein table_name='target_table' laga kar columns nikalo.
 6. **Data Dump:** Phir db_name.table_name (dot operator) ke saath SELECT karke matlooba columns nikaalo.
*(Ek aur choti si baat: real-world pentesting mein har parameter par UNION seedha nahi chalta — agar output page par print nahi ho raha to blind/error-based ya time-based tareeqon par jaana parta hai.)*
