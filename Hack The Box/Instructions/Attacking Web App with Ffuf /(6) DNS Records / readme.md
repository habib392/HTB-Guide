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
