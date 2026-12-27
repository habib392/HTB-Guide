### Virtual Host and Subdomain Fuzzing

Virtual hosting (vhosting) aur subdomains dono web content ko organize aur manage karne mein ahem kirdar ada karte hain.

Virtual hosting ek hi server ya IP address se multiple websites ya domains serve karne ki sahulat deta hai. Har vhost ek unique domain name ya hostname se jura hota hai. Jab koi client HTTP request bhejta hai, to web server yeh tay karne ke liye `Host` header dekhta hai ke kis vhost ka content deliver karna hai. Is se resources ka behtar istemal aur cost mein kami aati hai, kyunke multiple websites ek hi server infrastructure share kar sakti hain.

Subdomains, doosri taraf, primary domain name ki extensions hoti hain, jo domain ke andar ek hierarchical structure banati hain. Yeh website ke andar mukhtalif sections ya services ko organize karne ke liye use hoti hain. Misaal ke tor par, `blog.example.com` aur `shop.example.com` main domain `example.com` ke subdomains hain. Vhosts ke baraks, subdomains DNS (Domain Name System) records ke zariye specific IP addresses par resolve hotay hain.

| Feature | Virtual Hosts | Subdomains |
| --- | --- | --- |
| **Identification** | HTTP requests mein `Host` header se pehchane jaate hain. | DNS records se pehchane jaate hain, jo specific IP addresses ki taraf point karte hain. |
| **Purpose** | Zyada tar ek hi server par multiple websites host karne ke liye. | Website ke andar mukhtalif sections ya services organize karne ke liye. |
| **Security Risks** | Misconfigured vhosts internal applications ya sensitive data expose kar sakte hain. | Agar DNS records mismanaged hon to subdomain takeover vulnerabilities ho sakti hain. |

---

### Gobuster

**Gobuster** ek versatile command-line tool hai jo apni directory/file aur DNS busting capabilities ke liye mashhoor hai. Yeh hidden directories, files, aur subdomains nikalne ke liye target web servers ya domains ko systematically probe karta hai, jis se yeh security assessments aur penetration testing mein ek qeemati asset ban jata hai.

Gobuster ki flexibility mukhtalif qisam ke content ko fuzz karne tak pheli hui hai:

* **Directories:** Web server par hidden directories discover karna.
* **Files:** Specific extensions (e.g., `.php`, `.txt`, `.bak`) wali files pehchanna.
* **Subdomains:** Kisi diye gaye domain ke subdomains enumerate karna.
* **Virtual Hosts (vhosts):** `Host` header ko manipulate karke hidden virtual hosts nikalna.

---

### Gobuster VHost Fuzzing

Jabke Gobuster zyada tar directory aur file enumeration ke liye jaana jata hai, iski capabilities virtual host (vhost) discovery tak bhi pheli hui hain, jis se yeh web server ka security posture assess karne mein ek kaam ka tool ban jata hai.

Follow karne ke liye page ke neeche question section se target system start karo. Apne spawned instance ke IP address se `IP` replace karke neeche wali command se specified vhost apne `hosts` file mein add karo. In fuzzing tasks ke liye hum `/usr/share/seclists/Discovery/Web-Content/common.txt` wordlists use karein ge:

```text
habib392@htb[/htb]$ echo "IP inlanefreight.htb" | sudo tee -a /etc/hosts

```

Gobuster vhost fuzzing command ko dissect karte hain:

```text
habib392@htb[/htb]$ gobuster vhost -u http://inlanefreight.htb:81 -w /usr/share/seclists/Discovery/Web-Content/common.txt --append-domain

```

* **`gobuster vhost`:** Yeh flag Gobuster ka vhost fuzzing mode activate karta hai, aur usay directories ya files ke bajaye virtual hosts discover karne par focus karne ka kehta hai.
* **`-u [http://inlanefreight.htb:81](http://inlanefreight.htb:81)`:** Yeh target server ka base URL specify karta hai. Gobuster is URL ko buniyad bana kar mukhtalif vhost names ke saath requests banayega. Is misaal mein target server `inlanefreight.htb` par hai aur port `81` par listen kar raha hai.
* **`-w /usr/share/seclists/Discovery/Web-Content/common.txt`:** Yeh us wordlist file ki taraf ishara karta hai jise Gobuster potential vhost names banane ke liye use karega. `SecLists` ki `common.txt` wordlist mein aam tor par use hone wale vhost names aur subdomains ka collection hota hai.
* **`--append-domain`:** Yeh zaroori flag Gobuster ko kehta hai ke wordlist ke har word ke saath base domain (`inlanefreight.htb`) jor de. Is se yaqeeni hota hai ke har request ke `Host` header mein mukammal domain name (e.g., `admin.inlanefreight.htb`) shamil ho, jo vhost discovery ke liye zaroori hai.

Asal mein, Gobuster wordlist se har word leta hai, uske saath base domain jorta hai, aur phir us modified `Host` header ke saath target URL par HTTP request bhejta hai. Server ke responses (e.g., status codes, response size) analyze karke Gobuster un valid vhosts ko pehchan sakta hai jo publicly advertised ya documented na hon.

Command chalane par target ke khilaf vhost scan execute hoga:

```text
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:             http://inlanefreight.htb:81
[+] Method:          GET
[+] Threads:         10
[+] Wordlist:        /usr/share/SecLists/Discovery/Web-Content/common.txt
[+] User Agent:      gobuster/3.6
[+] Timeout:         10s
[+] Append Domain:   true
===============================================================
Starting gobuster in VHOST enumeration mode
===============================================================
Found: .git/logs/.inlanefreight.htb:81 Status: 400 [Size: 157]
...
Found: admin.inlanefreight.htb:81 Status: 200 [Size: 100]
Found: android/config.inlanefreight.htb:81 Status: 400 [Size: 157]
...
Progress: 4730 / 4730 (100.00%)
===============================================================
Finished
===============================================================

```

Scan complete hone ke baad humein results ki ek list nazar aati hai. Khas tor par `200` status code wale vhosts dilchaspi ke qabil hotay hain. HTTP mein `200` status successful response batata hai, jis se lagta hai ke vhost valid aur accessible hai. Misaal ke tor par, line `Found: admin.inlanefreight.htb:81 Status: 200 [Size: 100]` batati hai ke vhost `admin.inlanefreight.htb` mila aur usne kamyabi se respond kiya.

---

### Gobuster Subdomain Fuzzing

Jabke aksar vhost aur directory discovery se jora jata hai, Gobuster subdomain enumeration mein bhi bohat acha hai — jo kisi target domain ka attack surface map karne ka ek ahem step hai. Potential subdomain names ki variations ko systematically test karke Gobuster un hidden ya bhoolay hue subdomains ko nikal sakta hai jo kaam ki info ya vulnerabilities host kar sakte hain.

Gobuster subdomain fuzzing command ko break down karte hain:

```text
habib392@htb[/htb]$ gobuster dns -d inlanefreight.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

```

* **`gobuster dns`:** Gobuster ka DNS fuzzing mode activate karta hai, aur usay subdomains discover karne par focus karne ki hidayat deta hai.
* **`-d inlanefreight.com`:** Target domain (e.g., `inlanefreight.com`) specify karta hai jiske subdomains tum discover karna chahte ho.
* **`-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt`:** Us wordlist file ki taraf ishara karta hai jise Gobuster potential subdomain names banane ke liye use karega. Is misaal mein hum top 5000 sab se common subdomains wali wordlist use kar rahe hain.

Under the hood, Gobuster wordlist ki buniyad par subdomain names banata hai, unhein target domain ke saath jorta hai, aur phir DNS queries ke zariye un subdomains ko resolve karne ki koshish karta hai. Agar koi subdomain IP address par resolve ho jaye, to usay valid samjha jata hai aur output mein shamil kiya jata hai.

Yeh command chalane par Gobuster aisi output de sakta hai:

```text
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Domain:     inlanefreight.com
[+] Threads:    10
[+] Timeout:    1s
[+] Wordlist:   /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
===============================================================
Starting gobuster in DNS enumeration mode
===============================================================
Found: www.inlanefreight.com
Found: blog.inlanefreight.com
...
Progress: 4989 / 4990 (99.98%)
===============================================================
Finished
===============================================================

```

Output mein `"Found:"` se shuru hone wali har line Gobuster ke zariye discover kiya gaya valid subdomain batati hai.

**Note:** Latest Gobuster release mein `-d` ab requests ke darmiyan delay set karta hai, domain nahi. Agar tum latest version use kar rahe ho to target domain specify karne ke liye `--do` ya `--domain` use karo.

### Q

yaar mujy yeh VHost wala thora concept clear krna hai ky yeh kaisy web server or website ky darmiyan use hoty hain inka kya purpose hota hai

yeh baat too mujy pata hai ky aik web server pr bhot saari websites hosted hoo skti hai lekin VHost kya krta hai

### A

Acha Sawal hai. Tumhara base bilkul sahi hai ke ek hi server/IP par multiple websites chal sakti hain — **VHost (Virtual Host)** woh **traffic router / rule-book** hai jo web server ke andar baith kar yeh faisla karta hai ke **kis website ka folder aur config kis request ko dena hai**.

---

### VHost Asal Mein Kya Karta Hai? (Step-by-Step)

Jab ek hi IP (`10.10.10.50`) par `shop.com`, `blog.com`, aur `admin.internal` teeno chal rahe hon, to server ke paas teeno ke liye alag-alag **rules** hotay hain (Apache mein `VirtualHost` blocks, Nginx mein `server` blocks).

1. **Request Aati Hai:** Browser server ko HTTP request bhejta hai aur usmein `Host:` header likhta hai (maslan `Host: blog.com`).
2. **Web Server Header Parhta Hai:** Apache ya Nginx dekhta hai ke *"acha, is request ka `Host` `blog.com` hai."*
3. **Matching VHost Chunta Hai:** Server apni VHost list mein `blog.com` wala block dhoondta hai.
4. **Sahi Website Serve Karta Hai:** Us block ke mutabiq `DocumentRoot` (maslan `/var/www/blog`), logs, aur settings utha kar wahi website bhej deta hai. Agar koi match na kare to default VHost chal jata hai (ya error aata hai).

---

### VHost Ka Purpose Kya Hai?

* **Routing / Separation:** Ek hi IP/port par alag-alag domains ko alag folders, PHP versions, SSL certificates, aur error logs dena.
* **Cost & Hardware Efficiency:** Har nayi site ke liye naya server ya naya public IP kharidne ki zaroorat nahi rehti.
* **Internal / Hidden Sites:** Kabhi-kabhi companies `dev.company.local` ya `panel.inlanefreight.htb` jaise VHosts usi server par rakhti hain jo public DNS mein publish nahi hotay.

---

### Pentester / Fuzzing Mein Kyun Zaroori Hai?

* **DNS mein na mile to bhi VHost mil sakta hai:** `gobuster dns` sirf public DNS records check karta hai; lekin agar koi hidden site sirf **server ki VHost config** mein hai, to `Host` header badal kar (`gobuster vhost` ya `ffuf -H "Host: FUZZ.domain"`) hi woh samne aati hai.
* **Misconfiguration Ka Risk:** Kabhi default VHost ya poorly isolated VHost se internal admin panels, old apps, ya sensitive configs expose ho jaate hain.

---

### Chota Sa `hosts` File Note

Jab lab mein IP `154.57.164.77` par domain `inlanefreight.htb` ho to `/etc/hosts` (ya Windows `hosts`) sirf browser/tool ko **DNS ke baghair IP batata hai** — aur **VHost** server ke andar us `Host` header ko dekh kar sahi site pick karta hai.

