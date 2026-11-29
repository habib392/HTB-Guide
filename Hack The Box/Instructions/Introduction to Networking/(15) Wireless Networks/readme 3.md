### Security Features (Hifazati Khusoosiyat)

WiFi networks mein ghair-majaz rasai (unauthorized access) ko rokne aur network par bheje janay walay data ki razdari (**privacy**) aur asliyat (**integrity**) ko yaqeeni banane ke liye kayi security features hotay hain. In mein se chand ahem features yeh hain:

* **Encryption**
* **Access Control**
* **Firewall**

---

### 1. Encryption (Data Ko Code Mein Tabdeel Karna)

Wireless networks par bheje janay walay data ki **confidentiality** (razdari) ko mehfooz rakhne ke liye hum mukhtalif encryption algorithms istemal kar saktay hain. WiFi networks mein sab se zyada aam encryption algorithms yeh hain:

* **WEP** (Wired Equivalent Privacy)
* **WPA2** (WiFi Protected Access 2)
* **WPA3** (WiFi Protected Access 3)

*(Note: Inka kaam hawa mein janay walay data ko aisi shakal mein badalna hai ke agar koi beech mein signals pakar bhi le to usay parh na sake).*

---

### 2. Access Control (Dakhlay Ka Control)

WiFi networks ko default tor par is tarah set kiya jata hai ke woh khaas **authentication methods** (tasdeeq ke tareeqon) ka istemal kartay hue sirf majaz (authorized) devices ko hi network mein shamil honay ki ijazat detay hain. Taham, in tareeqon ko tabdeel karke mazeed sakht bhi kiya ja sakta hai — jaise authorized devices ki pehchan karne ke liye **password** ya kisi **unique identifier** (jaise **MAC address**) ko lazmi qarar dena.

---

### 3. Firewall (Hifazati Deewar)

**Firewall** ek aisa security system hai jo pehle se tay shuda security rules (usoolon) ki bunyad par network ke andar aane walay (**incoming**) aur bahar janay walay (**outgoing**) data traffic ko control karta hai. Misal ke tor par, WiFi routers ke andar aksar built-in firewalls hoti hain jo Internet se aane walay ghair-zaroori ya khatarnak traffic ko block kar sakti hain aur network ko mukhtalif qisam ke cyber khatrat (cyber threats) se bachati hain.

---

## Encryption Protocols (Data Ko Mehfooz Banane Ke Protocols)

**WEP** (Wired Equivalent Privacy) aur **WPA** (WiFi Protected Access) aise encryption protocols hain jo WiFi network par bheje janay walay data ko mehfooz banatay hain. WPA mukhtalif encryption algorithms istemal kar sakta hai, jin mein **AES** (Advanced Encryption Standard) bhi shamil hai.

### WEP (Purana Aur Kamzor Protocol)

WEP data ko encrypt karne ke liye **40-bit** ya **104-bit** key istemal karta hai, jabke AES istemal karne wala WPA **128-bit** key istemal karta hai. Lambi keys zyada mazboot encryption deti hain aur hamlay ke khilaf zyada taqatwar hoti hain. Taham, WEP mukhtalif hamlay (attacks) ka shikar ho sakta hai jin se attacker network ka data decrypt kar sakta hai. Iske ilawa, WEP naye devices aur operating systems ke sath compatibile nahi hai aur aam tor par ab mehfooz nahi samjha jata. Aakhir mein, WEP **RC4** cipher encryption algorithm istemal karta hai, jo isay attack ke qabil banata hai.

WEP authentication ke liye **shared key** istemal karta hai, jis ka matlab hai ke encryption aur authentication dono ke liye ek hi key istemal hoti hai. WEP protocol ke do versions hain:

* **WEP-40 / WEP-64**
* **WEP-104**

WEP-40 (jise WEP-64 bhi kehte hain) **40-bit** secret key istemal karta hai, jabke WEP-104 **104-bit** key istemal karta hai. Yeh key ek **Initialization Vector (IV)** aur ek **secret key** mein taqseem hoti hai.

IV ek chhoti si value hoti hai jo encrypted data ke sath packet header mein shamil hoti hai aur WEP-40 aur WEP-104 dono ke liye key banane ke liye istemal hoti hai. Ise is liye shamil kiya jata hai taake har key unique (alag) ho. Secret key random bits ka ek silsila hota hai jo data encrypt karne ke liye istemal hota hai. Taham, WEP-104 mein **80-bit** lambi secret key hoti hai. Farq ko wazeh dekhne ke liye yeh table dekhein:

| Protocol | IV | Secret Key |
| --- | --- | --- |
| **WEP-40 / WEP-64** | 24-bit | 40-bit |
| **WEP-104** | 24-bit | 80-bit |

Taham, choonkay WEP mein IV ka size kaafi chhota hota hai, is liye is par **brute force** (tamam mumkinah combinations try karna) karke sahi value maloom ki ja sakti hai. Uske baad isay packet ka data decrypt karne ke liye istemal kiya ja sakta hai. Is se wireless network ka data samne aa sakta hai aur network ki security khतरे mein par sakti hai.

### WPA (Mehfooz Protocol)

WPA sab se aala darjay ki security deta hai aur WEP jaisay hamlay ka shikar nahi hota. Iske ilawa, WPA zyada mehfooz authentication tareeqay istemal karta hai, jaise **Pre-Shared Key (PSK)** ya **802.1X authentication server**, jo ghair-majaz rasai ke khilaf zyada mazboot hifazat detay hain. Agarcha bohot purani devices WPA support na karein, lekin yeh zyada tar devices aur operating systems ke sath compatibile hai. Tamam wireless networks — khaas tor par offices jaisi ahem jagahon par — aam tor par kam az kam **WPA2** ya **WPA3** encryption istemal karni chahiye.

---

## Authentication Protocols (Pehchan Ki Tasdeeq Ke Protocols)

**LEAP** (Lightweight Extensible Authentication Protocol) aur **PEAP** (Protected Extensible Authentication Protocol) aise authentication protocols hain jo wireless networks ko mehfooz bananay ke liye istemal hotay hain. Yeh wireless network par devices ki pehchan karne ka mehfooz tareeqa detay hain aur aksar WEP ya WPA ke sath mil kar hifazat ki ek izafi layer banatay hain.

LEAP aur PEAP dono **EAP** (Extensible Authentication Protocol) par mabni hain, jo mukhtalif networking jagahon par istemal honay wala ek authentication framework hai. Taham, LEAP aur PEAP ke darmiyan ek bara farq yeh hai ke woh authentication ke amal ko kaise mehfooz banatay hain:

* **LEAP** authentication ke liye **shared key** istemal karta hai, yani encryption aur authentication ke liye ek hi key hoti hai. Agar key leak ya compromise ho jaye to network tak rasai hasil karna aasan ho sakta hai.
* **PEAP** ek zyada mehfooz tareeqa istemal karta hai jise **tunneled Transport Layer Security (TLS)** kehte hain. Yeh tareeqa digital certificate ke zariye device aur WAP ke darmiyan ek mehfooz connection banata hai, aur ek encrypted tunnel authentication ke amal ko mehfooz rakhti hai. Yeh ghair-majaz rasai ke khilaf zyada mazboot hifazat aur hamlay ke muqable mein zyada taqat deti hai.

---

## TACACS+ (Network Devices Ki Access Control)

Wireless network mein, jab koi **WAP** kisi **TACACS+** (Terminal Access Controller Access-Control System Plus) server ko authentication request bhejta hai, to imkan hota hai ke poora request packet encrypt kiya jaye taake request ki confidentiality aur integrity mehfooz rahay.

TACACS+ ek aisa protocol hai jo **routers** aur **switches** jaisay network devices tak pohanchnay walay users ko authenticate (pehchan) aur authorize (ijazat) karne ke liye istemal hota hai. Jab WAP TACACS+ server ko authentication request bhejta hai, to is request mein aam tor par user ki credentials (username/password waghera) aur session ki doosri maloomat shamil hoti hain.

### 1. TACACS Ka Asal Kaam Kya Hai?
 * **TACACS** (*Terminal Access Controller Access-Control System*) ka main maqsad **network devices (jaise routers aur switches) par login aur admin access ko control karna** hai:
   1. **Authentication (Kaun aa raha hai?):** Jab koi network engineer/admin router par login karta hai to uska username/password check karna.
   2. **Authorization (Kya kar sakta hai?):** Us admin ko kaun-kaun si commands chalane ki ijazat hai, yeh tay karna.
   3. **Accounting (Kya kiya?):** Kis ne kab login kiya aur kaun si commands chalayin, iska log/record rakhna.
### 2. Data Encryption Ka Scene Kya Hai?
 * Router ke zariye jo **aam traffic/data** guzarta hai, wo encrypt hai ya nahi—yeh TACACS ka kaam nahi hai (wo kaam HTTPS/TLS, SSH, IPsec, VPN waghera ka hota hai).
 * Haalbatta, **TACACS+** khud router aur TACACS server ke darmiyan jo **authentication/command messages** bhejta hai, unhein encrypt rakhta hai taake raaste mein koi credentials na pakar le.

Authentication request ko encrypt karne se yeh yaqeeni banaya jata hai ke yeh hassas (sensitive) maloomat kisi ghair-majaz shakhs ko nazar na aaye jo network par is request ko intercept (pakar) sakay. Is se request mein her-pher (tampering) karne ya uski jagah apni koi nuqsan-deh request rakhne ko rokne mein bhi madad milti hai.

Authentication request ko encrypt karne ke liye mukhtalif encryption methods istemal ho saktay hain, jaise **SSL/TLS** ya **IPSec**. Istemaal honay wala khas encryption method TACACS+ server ki configuration aur WAP ki salahiyaton par munhasir hota hai.

---

## Disassociation Attack (Network Se Jabran Disconnect Karne Ka Hamla)

**Disassociation Attack** ek aisa wireless network attack hai jis ka maqsad **WAP** aur us se juray **clients** (mobiles, laptops waghera) ke darmiyan rabtay mein khalal (disruption) dalna hai. Yeh hamla ek ya ek se zyada clients ko **disassociation frames** bhej kar kiya jata hai.

* **Kaam Karne Ka Tareeqa:** Asal mein WAP kisi client ko network se disconnect karne ke liye disassociation frames istemal karta hai. Jab WAP kisi client ko yeh frame bhejta hai, to client network se disconnect ho jata hai aur network dobara istemal karne ke liye usay phir se connect hona parta hai.
* **Attack Ka Maqsad:** Attacker apni location aur network ki security ke mutabiq yeh attack network ke andar ya bahar se kar sakta hai. Is attack ka maqsad WAP aur clients ke darmiyan rabta tor kar users ko pareshan karna ya kaam mein rukawat dalna hai. Iske ilawa, isay doosre baray attacks (jaise **MITM - Man-in-the-Middle attack**) ki tayyari (precursor) ke tor par bhi istemal kiya jata hai — jab client disconnect hokar dobara connect honay ki koshish karta hai, to us waqt uska handshake capture kiya ja sakta hai ya usay kisi nakli (Evil Twin) network se jora ja sakta hai.

---

## Wireless Hardening (Wireless Network Ko Mazeed Mazboot Aur Mehfooz Banana)

Wireless networks ko bachanay ke kayi tareeqay hain, lekin chand ahem iqdamat aise hain jo network ki security ko bohot zyada barha saktay hain:

* **Disabling broadcasting** (WiFi ka naam chhupana)
* **WiFi Protected Access (WPA)**
* **MAC filtering**
* **Deploying EAP-TLS**

### 1. Disabling Broadcasting (SSID Broadcast Band Karna)

SSID ki broadcasting band karna ek aisa security iqdam hai jis se network ko dhoondna aur us se connect hona mushkil ho jata hai. Jab SSID broadcast ho raha hota hai, to woh **beacon frames** mein shamil hota hai jo WAP musalsal hawa mein bhejta rehta hai taake network ki maujoodgi ka ailan ho sake. Jab aap broadcasting band kar detay hain, to WAP beacon frames nahi bhejta aur network un devices ko nazar nahi aata jo pehle se connect nahi hain.

### 2. WPA (WiFi Protected Access)

WPA wireless communication ke liye mazboot encryption aur authentication deta hai, jo ghair-majaz rasai aur hassas data ki chori (interception) se bachata hai. WPA ke do bunyadi versions hain:

1. **WPA-Personal:** Yeh gharon aur chhotay karobari networks ke liye banaya gaya hai (jis mein sab aik hi password istemal kartay hain).
2. **WPA-Enterprise:** Yeh baray idaron aur companies ke liye banaya gaya hai aur clients ki pehchan (identity) ki tasdeeq karne ke liye ek markazi (centralized) authentication server (jaise **RADIUS** ya **TACACS+**) istemal karta hai.

### 3. MAC Filtering

**MAC filtering** ek aisa security tareeqa hai jo WAP ko is qabil banata hai ke woh kisi device ke **MAC address** ki bunyad par uska connection qabool ya radd (reject) kare. Agar WAP ko is tarah configure kiya jaye ke woh sirf manzoor-shuda (approved) MAC addresses wali devices ko hi accept kare, to ghair-majaz devices ko network se connect honay se roka ja sakta hai. *(Note: Pentesting mein attackers MAC spoofing ke zariye isay bypass bhi kar letay hain).*

### 4. Deploying EAP-TLS

**EAP-TLS** ek security protocol hai jo wireless communication ko authenticate aur encrypt karne ke liye istemal hota hai. Yeh clients ki pehchan ki tasdeeq karne aur mehfooz connections banane ke liye **digital certificates** aur **PKI** (Public Key Infrastructure) ka istemal karta hai. EAP-TLS laganay se WAP ko bohot mazboot authentication aur encryption milti hai, jo network mein ghair-majaz dakhlay aur data ki chori ko rokti hai.

---

### Q 

yani agar koi network hai jaisy aik router ky sath 3 devices connected hain or aik hacker ya attacker hai woh chahta hai ky yeh devices iss router sy disconnect hoo jayein yani iunko tang krna chahta hai too woh Disassociation attack krta hai, lekin yeh attacker aisa krta kya hai aisa ky WAP jo hai woh network main connected devices ko disassociation frame bhejna shuru kr deta hai?


### A

Acha Sawal hai. Yeh bilkul pentesting ke core logic wala sawal hai ke attacker aakhir hawa mein aisa kya bhejta hai ke connected devices disconnect ho jati hain.

Is mein aik chhoti si mis-conception durust kar lein: **Attacker WAP ko majboor nahi karta ke woh disassociation frames bheje — balkay attacker khud WAP ban kar (nakli identity ke sath) un devices ko disassociation frames bhejta hai.**

Is poore khel ke peechay **IEEE 802.11** protocol ki ek purani khami (flaw) hai, jisay is tarah samjhein:

### 1. Management Frames Unencrypted Hotay Hain (Bina Tasdeeq Ke)

WiFi mein 3 tarah ke frames hotay hain: **Data frames** (jo password/encryption se mehfooz hotay hain), **Control frames**, aur **Management frames** (jaise connection banana, disconnect karna, beacon frames waghera).

* Purane aur aam WiFi networks (WPA2 ke aam setup) mein **Management frames encrypt ya authenticate nahi hotay**.
* Iska matlab yeh hai ke agar kisi device ko hawa se ek **Disassociation Frame** ya **Deauthentication Frame** milta hai, to device yeh check nahi karti ke *"Kya yeh waqai mere asli router ne bheja hai ya kisi attacker ne?"* — woh foran us hukam ko maan kar disconnect ho jati hai.

### 2. Attacker Kya Karta Hai? (MAC Spoofing + Packet Injection)

Jab attacker un 3 devices ko disconnect karna chahta hai, to woh yeh 3 kaam karta hai:

1. **Monitor Mode On Karna:** Attacker apne wireless adapter (jaise Kali Linux mein Alfa card) ko **Monitor Mode** mein daalta hai taake woh hawa mein urtay hue tamam WiFi packets ko sun aur dekh sake (bhale woh us network se connected ho ya na ho).
2. **Router aur Clients Ke MAC Addresses Dekhna:** Attacker hawa se packets sun kar do cheezein note karta hai:
* Router (WAP) ka **MAC Address** (jise BSSID kehte hain).
* Un 3 connected devices ke **MAC Addresses**.


3. **Spoofed Frames Bhejna (Nakli Router Banna):** Ab attacker apne tool (jaise `aireplay-ng` ya `mdk4`) se hawa mein nakli **Disassociation / Deauthentication frames** inject karta hai.
* Attacker un packets ke **Source Address** (bhejne walay ka pata) mein **Router ka MAC address** likh deta hai (isay **MAC Spoofing** kehte hain).
* Aur **Destination Address** (paane walay ka pata) mein un **3 devices ke MAC addresses** likh deta hai.



### 3. Devices Par Kya Asar Hota Hai?

Jab un 3 devices ko woh nakli packet milta hai, to unhein lagta hai ke *"Hamare apne router ne hamein network se nikalne (disconnect honay) ka hukam diya hai"*. Is liye woh foran WiFi se disconnect ho jati hain.

Jab tak attacker musalsal yeh nakli packets hawa mein bhejta rehta hai, tab tak woh 3 devices router se dobara connect nahi ho patin — aur isi tarah yeh ek **Denial of Service (DoS)** attack ban jata hai.

*(Note: Is attack se bachne ke liye **WPA3** aur **802.11w (Protected Management Frames - PMF)** banaya gaya hai, jo management frames par bhi digital signature lagata hai taake koi attacker router ki nakli identity istemal karke disconnect ka hukam na bhej sake).*
