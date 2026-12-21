### 1. VHosts vs. Sub-domains (Asli Concept)

* Sub-domain fuzzing sirf **public DNS records** check karti hai, is liye private ya internal names wahan nahi milte.
* **VHost** aisa sub-domain/site hota hai jo usi server aur usi IP par chal raha ho—aik hi IP do ya zyada sites serve kar sakti hai.
* VHosts ka public DNS record ho bhi sakta hai aur nahi bhi. Is liye jab hum apnay mojooda IP par `Host` header badal kar test kartay hain, to public aur non-public donon qisam ke VHosts pakray ja saktay hain.

### 2. Command Kaise Kaam Karti Hai?

* Wordlist ko manually `hosts` file mein dalnay ke bajaye hum HTTP **`Host`** header ke andar `FUZZ` rakhtay hain:
```bash
ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:PORT/ -H 'Host: FUZZ.academy.htb'

```


* **Windows CMD note:** Linux mein single quotes `'Host: FUZZ.academy.htb'` chaltay hain, jabke Windows CMD mein double quotes zyada safe rehtay hain:
```cmd
ffuf -w "C:\subdomains\subdomains-top1million-5000.txt:FUZZ" -u http://academy.htb:PORT/ -H "Host: FUZZ.academy.htb" -fs 900

```



### 3. Output Ko Kaise Parhna Hai?

* Screenshot/output mein `mail2`, `dns2`, `ns3`, `webmail`, `static` waghera sab **`Status: 200`** aur **`Size: 900`** de rahay hain.
* Yeh noise/default response hai kyunke URL `[http://academy.htb](http://academy.htb):PORT/` hi hai aur sirf header change ho raha hai.
* Jab koi **asli VHost** match hota hai, to aam tor par **Size, Words, ya Lines** (`900`, `423`, `56`) badal jatay hain—is liye `-fs 900` (ya `-fw` / `-fl`) lagana sab se zaroori hota hai.
* Jo naya VHost milay, usay apni `hosts` file mein add kar ke aagay directories aur files fuzz ki jaati hain.
  
---

Sahi Command Jo Sirf Asli VHost Dikhaye Gi
-fs 900 ki jagah -fs 986 (ya -fw 423) laga kar chalao:

ffuf -w "C:\subdomains\subdomains-top1million-5000.txt:FUZZ" -u http://154.57.164.69:33461/ -H "Host: FUZZ.academy.htb" -fs 986
Ab jab scan chalay ga to Size: 986 wali saari bheed chhup jaye gi aur sirf wohi VHost samne aaye ga jis ka size 986 se mukhtalif hoga.

-fs 986 ke saath chala kar dekho—konsa VHost nikal kar aata hai?
