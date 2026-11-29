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

Acha Sawal hai. Yeh paragraph WiFi encryption protocols, authentication protocols, aur enterprise network access control (**TACACS+**) ko samjhata hai. Niche iska mukammal aur asaan Roman Urdu tarjuma hai:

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

Authentication request ko encrypt karne se yeh yaqeeni banaya jata hai ke yeh hassas (sensitive) maloomat kisi ghair-majaz shakhs ko nazar na aaye jo network par is request ko intercept (pakar) sakay. Is se request mein her-pher (tampering) karne ya uski jagah apni koi nuqsan-deh request rakhne ko rokne mein bhi madad milti hai.

Authentication request ko encrypt karne ke liye mukhtalif encryption methods istemal ho saktay hain, jaise **SSL/TLS** ya **IPSec**. Istemaal honay wala khas encryption method TACACS+ server ki configuration aur WAP ki salahiyaton par munhasir hota hai.
