Yeh **Section 6 / 13: DNS Records** hai. Is mein bataya gaya hai ke jab kisi internal/lab domain (jaise academy.htb) ka zikar milay to browser usay kyun nahi khol sakta aur /etc/hosts se usay kaise resolve kiya jata hai.
### 1. Masla Kya Aata Hai?
 * Jab /blog ke andar kisi page ko kholnay par yeh message milta hai ke *"Admin panel moved to academy.htb"*, aur hum browser mein academy.htb kholnay ki koshish kartay hain, to browser **"can't connect to the server"** ka error deta hai.
 * HTB ki lab sites public internet par nahi hotin; woh HTB ke internal network/lab environment ke andar hoti hain.
 * Browser seedha **IP address** samajhta hai. Jab hum domain/URL dete hain to woh pehle local **/etc/hosts** file check karta hai aur phir public DNS (jaise Google DNS 8.8.8.8) se poochta hai. Chunkay academy.htb public DNS mein registered nahi hota, is liye connection fail ho jata hai.
### 2. /etc/hosts Mein Entry Kaise Daltay Hain?
 * Apni machine/lab environment mein academy.htb ko target IP se map karnay ke liye /etc/hosts file mein entry add ki jaati hai:
   ```bash
   sudo sh -c 'echo "SERVER_IP academy.htb" >> /etc/hosts'
   
   ```
 * Is ke baad URL mein **PORT** lagana na bholein (jaise [http://academy.htb](http://academy.htb):PORT)—ab site khul jani chahiye.
 * *(Note: Chunkay tum Windows istemal kar rahay ho, to Windows mein yahi kaam Administrator Notepad ya CMD se C:\Windows\System32\drivers\etc\hosts file mein IP academy.htb likh kar hota hai.)*
### 3. Agla Qadam: Sub-domains (*.academy.htb)
 * academy.htb:PORT kholnay par wahi main page nazar aata hai jo IP par aata tha, aur /blog/index.php bhi access ho jata hai.
 * Lekin IP par recursive scan karnay ke bawajood admin ya panels nahi milay.
 * Is liye ab ***.academy.htb** ke under **sub-domains** dhoonday jaein ge, jo aglay section ka topic hai.
Yeh concept real-world pentesting mein bhi bohot aam hai—jab internal domains ya virtual hosts milen to hosts file update kar ke aagay check kiya jata hai.

---

### Q

Haan bilkul mujy pata hai ky DNS ka aik public record hota hai jahan sy ip address or domain ko dekha jata hai 

Or haan bilkul yeh lab too hamary local environment ky liye hai iss liye iski domain internet pr registered nhi hogi, iss liye iss masly ko hal krny ky liye humny command chalyi

Tumny kaha ky real websites main bhi kuch internal domains mil skti hain jo direct open hony pr error dein magar ip address sy open hoo jayein iss liye ius jagah pr yeh command use krni hoti hai iss liye yeh concept sikhaya gya hai lekin iss ki kiun zaroorat parhti hai or iss sy kya hota hai phir aagy

### A

Tumhari samajh bilkul durust hai—public DNS mein sirf internet-facing records hotay hain, jabke internal/lab domains wahan nahi hotay.
### Real Websites Mein Iski Zaroorat Kyun Parti Hai?
 * **Internal / Staging / Admin Domains:** Real companies aksar apnay **admin panels**, **internal portals**, **staging/testing sites**, ya **VPN/intranet services** ke liye aise domains banati hain jo public DNS mein publish nahi hotay.
 * **Leaks Se Milnay Walay Naam:** Pentesting ke dauran kabhi source code, JavaScript files, error messages, SSL certificates, headers, ya kisi redirect/response se aisa naam mil jata hai (jaise internal-admin.company.com ya staging.company.com).
 * **Direct IP vs Host Header:** Agar tum sirf IP address kholtay ho, to server par aik se zyada sites ya virtual hosts hon to ya to default page aata hai ya koi aur app khulti hai. Aur agar tum domain naam browser mein daltay ho par woh public DNS mein nahi hai, to browser connection hi nahi kar pata.
 * **Apni Machine Ko Batana:** hosts file mein IP domain.com likhne ka matlab yeh hota hai ke tum apni machine/browser ko kehtay ho: *"Is domain ke liye public DNS se na poocho, seedha is IP par request bhejo."*
### Is Ke Baad Aage Kya Hota Hai?
 1. **Site Ka Asli Chehra Samne Aata Hai:** Jab tum domain naam ke saath (aur zaroorat par port ke saath) request bhejtay ho, to browser **Host** header mein wahi domain bhejta hai. Web server us Host header ko dekh kar wohi khaas site ya virtual host serve karta hai jo direct IP par shayad chhupi hui thi.
 2. **Naya Attack Surface Khulta Hai:** Us domain ke neechay alag login page, admin panel, old version, ya weak authentication ho sakti hai jo main public site par nahi thi.
 3. **Subdomains Aur Fuzzing Aage Barhti Hai:** Phir us domain ke subdomains (*.domain.com), directories, aur files fuzz ki jaati hain taake dekha ja sakay ke wahan koi hidden panel, sensitive file, ya vulnerability mojood hai ya nahi.
*Ek choti si wazahat:* Real-world pentesting mein kisi bhi live target par test karnay se pehle **authorization / scope** hona zaroori hota hai, aur local hosts entry sirf tumhari apni machine ke andar routing badalti hai—server ki settings nahi badalti.
