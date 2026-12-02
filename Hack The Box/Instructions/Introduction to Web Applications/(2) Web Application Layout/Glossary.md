## Glossary

### Section 2 Glossary: Web Application Layout & Architecture

* **Web Application Infrastructure:** Web app ko chalane ke liye zaroori servers, databases, aur hosting setup ka dhancha.
* **Web Application Components:** App ke main hissay jin se woh interact karti hai — **Client**, **Server** (webserver, app logic, database), **Services/Microservices**, aur **Functions/Serverless**.
* **Web Application Architecture:** Components ke darmiyan aapas ke talluqat (relationships), data flow, aur rules ka naksha.
* **Client-Server Model:** Browser (**Client**) request bhejta hai aur **Server** process kar ke response wapas bhejta hai.
* **One Server Model:** Poori app, code, aur database aik hi server par; setup aasan magar risk sab se zyada (*all eggs in one basket*).
* **Many Servers - One Database:** Multiple servers/apps aik hi database server se juray hotay hain; segmentation milti hai, access control zaroori hota hai.
* **Many Servers - Many Databases:** Har app/service ka data alag database/setup mein; high isolation aur redundancy milti hai, aksar load balancer ke sath.
* **Data Sync:** Mukhtalif jagahon ya copies ke data ko aapas mein aik jaisa aur updated rakhna.
* **Replication:** Backup, redundancy, ya load sharing ke liye kisi server/database ki copy/replica banana.
* **Load Balancer:** Incoming traffic ko multiple servers mein baantna aur kisi server ke down hone par backup nodes par bhejna.
* **Presentation Layer (Tier 1):** User ko dikhne wala UI hissa — **HTML, CSS, JavaScript** jo browser mein render hota hai.
* **Application Layer (Tier 2):** Backend logic, request processing, aur **authorization / privileges** check karne wali layer.
* **Data Layer (Tier 3):** Data store aur retrieve karne wali layer jo application layer ke sath kaam karti hai.
* **Microservices:** Bari app ko choti, independent services (jaise auth, search, payments, reviews) mein baantna jo stateless tareeqay se interact kartin hain.
* **Serverless:** Cloud provider servers/OS manage karta hai, app containers/functions mein chalti hai — lekin code, auth, aur permissions ki zimmedari app walon ki rehti hai.
* **Docker:** App aur us ki dependencies ko aik sealed, portable **container** mein pack karne ka tool taake har jagah aik jaisa chale.
* **Architecture Design:** System ke components aur permissions/boundaries ka blueprint — jahan ghalti ho toh **RBAC bypass** ya unauthorized access jaisay design flaws paida hotay hain.

---

### Quick Pentester / Red Team Memory Hook

* **UI / Browser** = Presentation Layer (XSS / client data exposure)
* **Logic / Auth / Roles** = Application Layer (Broken Access Control / IDOR)
* **Storage / Queries** = Data Layer (SQLi / sensitive data exposure)
