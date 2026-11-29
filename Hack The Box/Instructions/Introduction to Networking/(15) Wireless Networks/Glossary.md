## Wireless Networks — Complete Glossary

### 1. Bunyadi Wireless Concepts (Core Networking)
 * **Wireless Network:** Aisa computer network jo devices ke darmiyan data bhejne ke liye cables (taaron) ke bajaye wireless connections istemal karta hai.
 * **Radio Frequency (RF):** Woh electromagnetic waves jin ke zariye wireless devices hawa mein data bhejti aur receive karti hain (WiFi mein aam tor par **2.4 GHz** aur **5 GHz** bands istemal hotay hain).
 * **Wireless Adapter:** Har device (laptop, mobile) ke andar laga ek hardware component jo data ko RF signals mein badal kar hawa mein bhejta hai aur aane walay RF signals ko wapas data mein convert karta hai.
 * **LAN / WiFi:** Local Area Network jo chhotay ilaqay (ghar ya office) ko cover karta hai (range chand sau feet tak hoti hai).
 * **WWAN (Wireless Wide Area Network):** Bara wireless network jo poore shehar ya mulk ko cover karta hai, jaise mobile cellular data (**3G, 4G LTE, 5G**).
 * **WAP (Wireless Access Point):** Central device (jaise router) jo wireless devices ko aapas mein aur wired network (Internet/WAN) ke sath jorta hai, aur network access control karta hai.
### 2. WiFi Connection Aur Protocols
 * **IEEE 802.11:** Woh bunyadi wireless networking protocol aur standard jo batata hai ke wireless devices aur WAPs aapas mein kaise communicate karenge.
 * **SSID (Service Set Identifier):** WiFi network ka naam (jisay router **Beacon Frames** ke zariye broadcast karta hai).
 * **Hidden SSID:** Router ki broadcasting band karke WiFi ka naam chhupana taake aam devices ko nazar na aaye (lekin authentication packets capture karke yeh naam phir bhi nikala ja sakta hai).
 * **Association Request Frame:** Woh frame jo device connect honay ke liye WAP ko bhejti hai. Is mein **MAC address**, **SSID**, **Supported data rates**, **Supported channels**, aur **Supported security protocols** shamil hotay hain.
 * **DHCP:** Protocol jo network se connect honay wali devices ko khudkar tareeqay se IP addresses deta hai.
 * **TCP/IP:** Protocols ka majmua jo network par data packets ko sahi manzil tak route aur deliver karta hai.
### 3. Encryption Aur Security Protocols
 * **WEP (Wired Equivalent Privacy):** Sab se purana aur kamzor WiFi encryption protocol jo **RC4** cipher istemal karta hai. Is mein **WEP-40/64** (24-bit IV + 40-bit secret key) aur **WEP-104** (24-bit IV + 80-bit secret key) hotay hain. Chhotay IV ki wajah se isay brute-force aur CRC flaw se aasani se hack kiya ja sakta hai.
 * **WEP Challenge-Response Handshake:** WEP network mein device ki pehchan karne ka 4-step amal jis mein WAP ek random **challenge string** bhejta hai aur client apni shared secret key ke sath uska jawab calculate karke wapas bhejta hai.
 * **CRC (Cyclic Redundancy Check):** WEP mein error pakarne ka mechanism. Yeh plaintext data par calculate hota hai, isi khami (flaw) ki wajah se attacker encryption key janay baghair bhi single packet ko decrypt kar sakta hai.
 * **WPA / WPA2 / WPA3 (WiFi Protected Access):** Mazboot aur modern security protocols jo **AES** (128-bit ya is se bari keys) istemal kartay hain. Is ki do aqsam hain:
   * **WPA-Personal:** Gharon aur chhotay offices ke liye (Pre-Shared Key / ek hi password).
   * **WPA-Enterprise:** Baray idaron ke liye jo centralized authentication server (jaise **RADIUS** ya **TACACS+**) istemal karta hai.
### 4. Authentication Protocols Aur Enterprise Security
 * **EAP (Extensible Authentication Protocol):** Ek authentication framework jis par mazeed security protocols bantay hain.
 * **LEAP (Lightweight EAP):** Purana authentication protocol jo encryption aur authentication ke liye ek hi shared key istemal karta hai (kamzor samjha jata hai).
 * **PEAP (Protected EAP):** Mehfooz authentication protocol jo digital certificate aur **tunneled TLS** (encrypted tunnel) ke zariye authentication ko mehfooz banata hai.
 * **EAP-TLS:** Bohat mazboot security protocol jo **PKI (Public Key Infrastructure)** aur digital certificates ke zariye client aur WAP dono ki pehchan verify karta hai.
 * **TACACS+:** Enterprise protocol jo routers aur switches jaisay network devices tak access control karne ke liye users ki authentication aur authorization karta hai (SSL/TLS ya IPSec se encrypted hota hai).
### 5. Wireless Attacks Aur Hardening (Hifazat)
 * **Disassociation Attack:** Ek DoS (Denial of Service) attack jis mein attacker WAP ka nakli MAC address istemal karke (MAC Spoofing) clients ko nakli **disassociation frames** bhejta hai taake woh network se disconnect ho jayen. Isay MITM attack ki tayyari ke liye bhi istemal kiya jata hai.
 * **Wireless Hardening:** Wireless network ko hamlay se bachanay ke liye sakht security lagana — jis mein **SSID broadcasting band karna**, **WPA2/WPA3 lagana**, **MAC Filtering** (sirf manzoor-shuda MAC addresses ko ijazat dena), aur **EAP-TLS** deploy karna shamil hai.
 * **Firewall:** Router mein built-in hifazati nizam jo pehle se tay shuda rules ke mutabiq incoming aur outgoing traffic ko filter aur block karta hai.

---

## Q

Dekho ab main btata hon kuch cheezein jo mujy sahi samj ayi hue hain woh yeh hain ky

Haar electronic device jaisy (laptop, mobile, pc, tablet waghaira) main aik Wireless adapter hota hai joky wifi signals ko hawa main bhejny or acxept krny ky kaam aata hai. 

Baki ab agar WAP ki baat karein too isky liye traffic police ki term sub sy best hai jaisy jab hamara mobile router sy connect hony ky Network ka SSID name daalta hai or sath password bhi too hamara mobile searching shuru kr deta hai ky pass main aisa konsa network maujood hai or hai bhi ya nhi or phir yeh mobile ki Association request information jis main MAC address waghaira shamil hain yeh information ly kr WAP (Wireless Access Point) yani traffic police ky pass or phir WAP check krta hai or decide krta hai ky yeh information aagy router tk pohanchani hai ya nhi waisy too yeh aam toor pr permission dy deta hai lekin agar WAP main MAC address filtering lagi hoo too phir pehly WAP MAC address check krta hai or phir permission deta hai.
Aik router main 3 cheezein Modem, Router or WAP hoty hain. hamari request packet ki form main pehly router ky pass jati hain or phir jo router main ability hoti hai WAP ki iuski madad sy woh wireless network ko Wired network main convert kr deta hai yani phir hamara packet router ky baad dosray router phir teesray router or phir ISP tk wire ky zariye jata hai or yehi kaam WAP ky zariye hota hai.

Isky ilawa Inn wireless networks ko protect krna bhi bhot zyada zaroori hai takay hamara packet hawa main safely travel kare or isky liye WEP, WPA2/WPA3 use hota hai. 

WEP aik purana protocol hai wireless networks ko protect krny ka yani beech main encryption use krta hai yeh magar aj ky time pr sub sy zyada vulnerable samja jata hai kiunky iss ky Choty IV or CRC vulnerability ki wajah sy isko hack krna bhot easy hoo jata hai. WEP Challenge-Response Handshake aisa process hai jis main wireless network ko mazeed protect krny ki koshish ki jati hai yani thora bhot zyada security but phir bhi vulnerable or dosra CRC flaw hoo too plaintext main attacker iski wajah sy without encryption key ky packet ko  decrypt kr deta hai. Lekin jo marzi keh doo WEP aj ky time pr jitni marzi security kr ly yeh secure nhi hai.

Aj ky time pr new modern versions agye hain jaisy WPA2 or WPA3. inn dono main WPA3 too bhot zyada protected hota hai kiunky 128 bit ki key istemal krta hai jisy brute force krna bhot zyada mushkil hai.

Ab agar baat karein EAP ki too yeh WPA ky oper bhi aik or extra protection layer ko kehty hain iski 2 types hain jinn main LEAP bhi secure hota hai magar shared key yani authentication or encryption dono ky liye aik hi key use krta hai jiski wajah sy PEAP sy kam secure mana jata hai, PEAP iss sy bhi zyada secure or modern hai woh digital certificate or TLS tunnel ky zariye users ki authentication krta hai ky waqai real banda hi network main connect hoo rha hai phir iss sy bhi zyada protected EAP-TLS hai jo bhot mazboot security key use krti hai.

Or baki dissociation attack aik aisi technique hai jis main attacker kisi victim ki device ko network sy remove krny ki koshish krta hai isky liye woh fake MAC address ka ise krky fake disassociation frames bhejta hai taake woh device network sy disconnect hoo jaye.

Phir Wireless hardening ki baat karein too yeh aik aisa tareeqa hai jo network pentesters ko pata hona chahie jis main Wireless network ko secure kis tarah bnaya jata hai yeh tareeqa btaya jata hai jis main SSID broadcasting band karna, WPA2/WPA3 lagana, MAC Filtering (sirf manzoor-shuda MAC addresses ko ijazat dena), aur EAP-TLS deploy karna shamil hai.

## A

Yeh summary bohot zabardast hai — tumne poore section ka main concept apne alfaaz mein bilkul sahi samjha liya hai.

Bas chand chhoti chhoti technical baatein hain jinhein thora sa clear kar lein taake tumhara concept 100% accurate rahe:
 1. **Modem, Router aur WAP Ka Farq:** Dabbe mein teenon cheezein hoti hain, lekin kaam taqseem hota hai: **WAP** wireless signals ko wired cable tak pohanchata hai, **Router** traffic ko aage doosre routers ya ISP ki taraf route karta hai, aur **Modem** ISP ki line ke mutabiq signal convert karta hai. (Aur aam desktop PCs mein aksar wireless adapter built-in nahi hota jab tak USB ya PCIe card na lagaya jaye).
 2. **WPA2 vs WPA3:** Dono hi WEP se bohot behtar hain. WPA2-AES bhi aam tor par 128-bit encryption istemal karta hai, jabke **WPA3** ki asal taqat sirf key size nahi balkay iska **SAE** handshake aur modern protection hai jo password guessing/dictionary attacks ko kaafi mushkil banata hai.
 3. **EAP:** Yeh aam ghar ke WiFi password ke bajaye zyada tar **WPA-Enterprise** (offices/organizations) mein identity verify karne ke liye istemal hota hai, aur **EAP-TLS** mein **digital certificates** (client aur server dono ke) sab se mazboot authentication detay hain.
Baqi **Disassociation attack**, **MAC filtering**, **WEP ki kamzoriyan**, aur **Wireless hardening** — yeh sab tumne bilkul sahi tareeqay se pakar liya hai.
