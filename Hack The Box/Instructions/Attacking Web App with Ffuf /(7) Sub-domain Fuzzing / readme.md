Yeh **Section 7 / 13: Sub-domain Fuzzing** hai, jis mein ffuf ke zariye kisi website ke sub-domains (*.website.com) dhoondna sikhaya gaya hai.
### 1. Sub-domains Kya Hain Aur Kaise Check Hotay Hain?
 * **Sub-domain** kisi main domain ke neechay banay wali koi bhi site hoti hai—jaise photos.google.com, google.com ka sub-domain hai.
 * Is tareeqay mein hum mukhtalif sub-domain names check kartay hain ke kya un ka **public DNS record** mojood hai jo humein kisi kaam karnay walay server IP par le jaye.
 * Is ke liye do cheezein chahiye hotin hain: aik **wordlist** aur aik **target**.
### 2. Wordlist Aur Public Target Par Scan
 * SecLists ke /opt/useful/seclists/Discovery/DNS/ folder mein sub-domains ki lists hotin hain—yahan subdomains-top1million-5000.txt istemal ki gayi hai (aur baray scan ke liye bari list bhi li ja sakti hai).
 * Public target (inlanefreight.com) par FUZZ ko sub-domain ki jagah rakh kar scan chalaya jata hai:
   ```bash
   ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u https://FUZZ.inlanefreight.com/
   
   ```
 * Is par real sub-domains ke hits aatay hain, maslan support, ns3, blog, my, aur www.
### 3. academy.htb Par Kyun Hits Nahi Aaye?
 * Jab wahi scan [http://FUZZ.academy.htb/](http://FUZZ.academy.htb/) par chalaya jata hai, to koi hit nahi aata aur errors aatay hain (Errors: 4997).
 * Is ka yeh matlab **nahi** ke academy.htb ke neechay koi sub-domain hai hi nahi.
 * Matlab yeh hai ke academy.htb ka koi **public DNS record** nahi hai. Hum ne /etc/hosts mein sirf main domain academy.htb add kiya tha, jabke ffuf baqi sub-domains dhoond raha hai jo na /etc/hosts mein hain aur na public DNS mein.
Isi wajah se jab public DNS mein sub-domains nahi miltay, to aglay step mein **VHost fuzzing** (HTTP Host header ke zariye server par virtual hosts dhoondna) ka tareeqa aata hai.
