1. **AD Har Website Mein Nahi Hoti:**
Bilkul sahi — **Active Directory (AD)** har website mein nahi hoti. Aam websites ya apps apne users/credentials **apne application database** (jaise MySQL, PostgreSQL, MongoDB waghera) mein rakhti hain — aksar salted hashes (jaise bcrypt/Argon2) ki shakal mein, ya purani/kamzor apps mein weak hashes ya plain text mein bhi.
2. **AD Websites Ke Andar Credentials Store Karne Ki Jagah Nahi Hai:**
**Active Directory** khud web app ke andar baith kar credentials store karne ka normal tareeqa nahi hai; balkay AD **company ka central identity/directory system** hota hai (jo users, groups, computers, aur domain policies manage karta hai). Jab kisi **internal ya enterprise web app / SSO / VPN / email portal** mein login aata hai, toh woh authentication ke liye AD se verify kar sakta hai (jaise LDAP, Kerberos, SAML, ya OIDC ke zariye).
3. **Kya AD Use Karna "Zyada Safe Tareeqa" Hai?**
* **Corporate / Enterprise environment** ke liye centralized identity (jaise AD / identity providers) **central management, MFA, password policies, aur single sign-on** ki wajah se bohot helpful aur organized hoti hai — **lekin** agar kisi web app mein **SQL injection** ya **auth/access flaw** maujood ho, toh sirf AD hone se vulnerability khud-ba-khud khatam nahi ho jati.
* Aur jaise module mein bataya gaya: agar kisi web app mein SQLi mil jaye jo AD users/emails se juri ho, toh wahan se nikalne walay usernames/emails aage **VPN ya O365/Outlook** par password spraying ke liye istemal ho saktay hain.
* Web app ko safe rakhne ke liye sab se zaroori cheez **parameterized queries / prepared statements** (SQLi rokne ke liye), strong password hashing, proper access control, aur input validation hai.



---

### Aik Line Mein Khulasa

* **Normal / choti apps:** Apne database mein user records/hashes rakhti hain.
* **Enterprise / corporate apps:** Aksar company ke central identity system (AD) ke sath authenticate hoti hain — lekin app ka code secure na ho toh flaws phir bhi aa saktay hain.

Kya yeh point ab bilkul clear hai? Aage ka kaunsa hissa parhna hai?
