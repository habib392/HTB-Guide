### Virtual Private Networks (VPN)

**Virtual Private Network (VPN)** aik aisi technology hai jo kisi **private network** aur aik **remote device** (door baithe computer ya laptop) ke darmiyan aik mehfooz aur **encrypted** connection banati hai. Is ki madad se door baithe device ko private network tak direct access mil jata hai, jis se network ke resources aur services ko mehfooz aur khufiya tareeqay se istemal kiya ja sakta hai.

Misal ke taur par, kisi **administrator** ne doosri jagah se internal servers ko manage karna hai taake employees internal services smoothly istemal karte rahen. Bohot si companies apne servers ki access mehdood (restrict) rakhti hain taake clients sirf local network se un servers tak pohnch saken. Yahan **VPN** kaam aata hai: administrator internet ke zariye VPN server se connect hota hai, apni identity verify (**authenticate**) karta hai, aur aik **encrypted tunnel** banata hai taake koi teesra banda data transfer ko parh na sakay. Is ke ilawa, administrator ke computer ko aik **local (internal) IP address** bhi assign kiya jata hai, jis ke zariye woh internal servers ko access aur manage kar sakta hai.

Administrators aam taur par company ke network tak mehfooz aur kam kharch (**cost-effective**) remote access dene ke liye VPNs istemal karte hain. VPN aam taur par **TCP/1723** port **Point-to-Point Tunneling Protocol (PPTP)** VPN connections ke liye, aur **UDP/500** port **IKEv1** aur **IKEv2** VPN connections ke liye istemal karta hai.

Is se employees ghar se ya safar ke dauran bhi kisi remote location se network aur is ke resources—jaise **email** aur **file servers**—ko access kar sakte hain. Administrators ke VPN istemal karne ki kai wajah hain:

* **Behtar Security:** VPNs remote device aur private network ke darmiyan connection ko encrypt karte hain, jis se attackers ke liye sensitive data intercept karna aur churana kaafi mushkil ho jata hai. Is tarah poori communication zyada mehfooz ho jati hai.
* **Kahin Se Bhi Access:** Employees jahan bhi hon, sirf internet connection hone ki soorat mein kahin se bhi private network aur us ke resources tak pohnch sakte hain. Yeh work-from-home ya traveling karne walay employees ke liye bohot mufeed hai.
* **Kam Kharch (Cost-Effective):** VPNs **leased lines** ya **dedicated connections** ke muqablay mein saste par sakte hain, kyunke yeh remote users ko private network se jorne ke liye public internet ka istemal karte hain.
* **Branch Offices Ka Rabta:** Is ke ilawa, VPNs ko mukhtalif remote locations—jaise **branch offices**—ko aik hi private network mein jorne ke liye bhi istemal kiya ja sakta hai, jis se network resources ko manage aur access karna asaan ho jata hai.

---

### VPN Ke Kaam Karne Ke Zaroori Ajzaa (Components & Requirements)

| Requirement | Description (Roman Urdu Mein) |
| --- | --- |
| **VPN Client** | Yeh remote device par install hota hai aur VPN server ke sath VPN connection banane aur barqarar rakhne ke liye istemal hota hai. Misal ke taur par, yeh aik **OpenVPN client** ho sakta hai. |
| **VPN Server** | Yeh aik computer ya network device hota hai jo VPN clients se aane walay connections ko accept karta hai aur VPN clients aur private network ke darmiyan traffic ko route karta hai. |
| **Encryption** | VPN connections ko mukhtalif encryption algorithms aur protocols—jaise **AES** aur **IPsec**—ke zariye encrypt kiya jata hai taake connection mehfooz rahay aur bheja gaya data محفوظ (protected) rahay. |
| **Authentication** | Mehfooz connection banane ke liye VPN server aur client ka aik doosray ko **shared secret**, **certificate**, ya kisi aur authentication method ke zariye verify karna zaroori hota hai. |

---

VPN client aur server connection banane aur barqarar rakhne ke liye in ports ka istemal karte hain. **TCP/IP layer** par, VPN connection aam taur par **Encapsulating Security Payload (ESP)** protocol istemal karta hai taake VPN traffic ko encrypt aur authenticate kiya ja sakay. Is se VPN client aur server public internet ke zariye mehfooz tareeqay se data exchange kar sakte hain.

---

### IPsec (Internet Protocol Security)

**IPsec** aik network security protocol hai jo internet communication ke liye **encryption** aur **authentication** (pehchan/tasdeeq) faraham karta hai. Yeh aik taqatwar aur bohot zyada istemal honay wala protocol hai jo har **IP packet** ke data payload ko encrypt karta hai aur aik **Authentication Header (AH)** shamil karta hai, jis se yeh verify kiya jata hai ke packet ki integrity barqarar hai aur us ke sath koi chher chhar nahi hui.

IPsec encryption aur authentication ke liye do protocols ka istemal karta hai:

1. **Authentication Header (AH):** Yeh protocol IP packets ko **integrity** aur **authenticity** deta hai, lekin **encryption nahi karta**. Yeh har IP packet mein aik authentication header shamil karta hai jis mein aik **cryptographic checksum** hota hai — is se pata chalta hai ke packet raaste mein badla toh nahi gaya.
2. **Encapsulating Security Payload (ESP):** Yeh protocol IP packets ko **encryption** aur **optional authentication** (zaroorat ke mutabiq) deta hai. Yeh har IP packet ke data payload ko encrypt karta hai aur zaroorat parne par AH ki tarah authentication bhi add kar sakta hai.

---

### IPsec Ke Do Modes

| Mode | Description (Roman Urdu Mein) |
| --- | --- |
| **Transport Mode** | Is mode mein IPsec har IP packet ke data payload ko encrypt aur authenticate karta hai, lekin **IP header ko encrypt nahi karta**. Yeh aam taur par do hosts ke darmiyan end-to-end communication ko mehfooz karne ke liye istemal hota hai. |
| **Tunnel Mode** | Is mode mein IPsec **pooray IP packet ko** (shamil **IP header** ke) encrypt aur authenticate karta hai. Yeh aam taur par do networks ke darmiyan **VPN tunnel** banane ke liye istemal hota hai. |

---

### Firewall Aur Zaroori Protocols

Misal ke taur par, aik administrator darmiyan mein **firewall** laga sakta hai. Agar firewall ke bahar mojood kisi **VPN client** se andar mojood **VPN server** tak IPsec VPN traffic guzarni ho, toh firewall mein neeche diye gaye protocols ko allow karna paray ga:

| Protocol | Port / Number | Description (Roman Urdu Mein) |
| --- | --- | --- |
| **Internet Protocol (IP)** | IP protocol numbers **50–51** (ESP, AH) | Yeh buniyadi protocol hai jo poori internet communication ki buniyad banata hai aur VPN client aur server ke darmiyan packets route karta hai. IPsec mein protocol **50 (ESP)** aur **51 (AH)** VPN se mutaliq headers ko pehchante hain. |
| **Internet Key Exchange (IKE)** | **UDP/500** | IKE aik protocol hai jo VPN client aur VPN server ke darmiyan mehfooz communication banata aur barqarar rakhta hai. Yeh **Diffie-Hellman** key exchange algorithm par mabni hota hai aur shared secret keys tayyar karta hai jin se VPN traffic encrypt aur decrypt hoti hai. |
| **Encapsulating Security Payload (ESP)** | IP protocol **50** (**NAT-T: UDP/4500**) | ESP IP datagrams ko encryption aur authentication deta hai. Yeh IKE ke zariye bani keys istemal kar ke VPN traffic ko encrypt karta hai — ya toh seedha IP protocol 50 ke taur par, ya phir **NAT traversal** hone par **UDP/4500** ke andar wrap kar ke. |

---

Yeh tamam protocols IPsec VPN traffic chalane ke liye zaroori hain kyunke yeh public internet par mehfooz baat cheet ke liye encryption aur security dete hain. In protocols ke baghair VPN traffic ko raaste mein intercept karne aur badalne ka khatra rahay ga.

---

### PPTP (Point-to-Point Tunneling Protocol)

**PPTP** aik network protocol hai jo VPN client aur VPN server ke darmiyan aik mehfooz tunnel bana kar VPNs tayyar karne ki sahoolat deta hai, aur is tunnel ke andar bheje janay walay data ko **encapsulate** (wrap/pack) karta hai. Yeh shuru mein **Point-to-Point Protocol (PPP)** ki aik extension tha, aur bohot se operating systems isay support karte hain.

Taaham, apni maloom **vulnerabilities** (kamzorion) ki wajah se PPTP ko ab mehfooz nahi samjha jata. Yeh **IP** ke zariye **IP**, **IPX**, ya **NetBEUI** jaise protocols ko tunnel kar sakta hai, lekin is ki jagah ab zyada mehfooz VPN protocols—jaise **L2TP/IPsec**, **IPsec/IKEv2**, aur **OpenVPN**—ne le li hai. **2012** se PPTP ka istemal kam hua hai kyunke is ka authentication tareeqa, **MSCHAPv2**, purani **DES** encryption istemal karta hai, jise khas hardware ke zariye aasani se crack kiya ja sakta hai.
