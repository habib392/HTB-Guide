### Web APIs (Section 9 / 12)
**Web API** (Web Application Programming Interface) rules aur specifications ka ek set hai jo mukhtalif software applications ko web par communicate karne deta hai. Yeh ek universal language ki tarah kaam karti hai taake alag-alag components data aur services exchange kar sakein, chahe unki programming language kuch bhi ho.
Asal mein, Web API **server** (jahan data aur functionality host hoti hai) aur **client** (browser, mobile app, ya doosra server) ke darmiyan ek **bridge** ka kaam karti hai.
#### 1. Representational State Transfer (REST)
 * Web services banane ka ek popular architectural style hai.
 * Stateless, client-server communication use karta hai.
 * Standard HTTP methods (GET, POST, PUT, DELETE) se CRUD (Create, Read, Update, Delete) operations karta hai.
 * Data aksar lightweight formats jaise **JSON** ya **XML** mein exchange hota hai.
 * **Example:** GET /users/123
#### 2. Simple Object Access Protocol (SOAP)
 * Zyada formal aur standardized protocol hai.
 * Messages ke liye **XML** use karta hai jo SOAP envelopes mein pack ho kar HTTP ya SMTP par bheje jaate hain.
 * Enterprise systems mein kaam aata hai jahan strict data integrity, security, aur transaction handling chahiye ho.
 * **Example:** <soapenv:Envelope> ... <tem:GetStockPrice><tem:StockName>AAPL</tem:StockName></tem:GetStockPrice> ... </soapenv:Envelope>
#### 3. GraphQL
 * APIs ke liye ek query language aur runtime hai.
 * REST ki tarah har resource ke liye alag endpoints ke bajaye aksar **single endpoint** deta hai, jahan client apni zaroorat ka exact data maang sakta hai.
 * Is se over-fetching aur under-fetching ka masla kam hota hai.
 * **Example:** query { user(id: 123) { name email } }
#### Advantages of Web APIs
 * Standardized tareeqe se client ko server data access/manipulate karne deta hai aur code reusability barhata hai.
 * Third-party integrations (social login, payment gateways, maps) aasan banata hai.
 * **Microservices architecture** ki buniyad hai, jahan bari app choti independent services mein banti hai jo APIs ke zariye baat karti hain.
#### How APIs Are Different from a Web Server
| Feature | Web Server | API (Application Programming Interface) |
|---|---|---|
| **Purpose** | Static content (HTML, CSS, images) aur dynamic web pages serve karna. | Different software applications ko data exchange aur actions trigger karne ka zariya dena. |
| **Communication** | Web browsers ke saath HTTP par baat karta hai. | HTTP, HTTPS, SOAP, waghera protocols use kar sakta hai. |
| **Data Format** | HTML, CSS, JavaScript, aur web formats. | JSON, XML, aur specification ke mutabiq formats. |
| **User Interaction** | Users directly browser se interact karte hain. | Users aam tor par directly interact nahi karte; apps behind the scenes call karti hain. |
| **Access** | Aksar internet par publicly accessible. | Public, private (internal), ya partner-based ho sakti hai. |
| **Example** | [https://www.example.com](https://www.example.com) khol kar page dekhna. | Weather app ka remote API se data laa kar screen par dikhana. |
### Conclusion
Traditional web pages ke muqable mein Web APIs ka structure aur response format alag hota hai, is liye fuzzing mein bhi sirf random folders/files dhoondne ke bajaye **API endpoints, parameters, aur JSON/XML data formats** par focus karna parhta hai.

# Q

Isko misal sy btao

Different software applications ko data exchange aur actions trigger karne ka zariya dena purpose hai API ka

Mujy nhi samj aati ky API kis tarah interact krti hai 3rd party software sy 4 4 examples dy kr samjao jo mane dekhi hon

# A

API ko aise samjho jaise restaurant mein **waiter** — tum (app) khud kitchen (3rd-party software) mein nahi jaate, balke waiter ke zariye order (data) dete ho aur wahan se kaam (action) karwa ke result le aate ho.
Jab do alag software aapas mein baat karte hain, to **data exchange** (info bhejna/lena) aur **action trigger** (koi kaam karwana) dono hotay hain.
### 1. "Continue with Google" (Login)
 * **3rd-Party Software:** Google Accounts.
 * **Data Exchange:** Tumhara email, profile info, aur auth token.
 * **Action Triggered:** Google login screen kholna aur verify karna ke yeh waqai tum ho, taake naya password banaye baghair app mein login ho jao.
### 2. Online Payment (Card / Wallet Checkout)
 * **3rd-Party Software:** Payment gateway / bank system.
 * **Data Exchange:** Order ID, amount, currency, aur payment status (success / failed).
 * **Action Triggered:** Account se paise deduct karna aur merchant ko confirmation bhejna ke order paid ho chuka hai.
### 3. Maps App Ke Andar (Ride / Delivery / Location)
 * **3rd-Party Software:** Map service (jaise Google Maps).
 * **Data Exchange:** Latitude/longitude coordinates, distance, aur traffic time.
 * **Action Triggered:** Route calculate karna, pin drop karna, aur live ETA update karna.
### 4. Weather Widget / Phone Weather App
 * **3rd-Party Software:** Meteorological / weather data server.
 * **Data Exchange:** City name/coordinates \rightarrow temperature, humidity, forecast JSON.
 * **Action Triggered:** Location ke hisaab se fresh forecast fetch karke screen par render karna.
### Ek Line Ka Rule
3rd-party app tumhe apna poora database ya source code nahi deti; woh sirf **API endpoints** ke zariye controlled request leti hai, action chalati hai, aur zaroori response wapas bhejti hai.

# Q

Yani jab main kisi website jaisy hackthebox main gya too yahan jab main login ya sign in krny ky liye jata hon too continue with google ka option aata hai too main ius pr click krta hon too hackthebox ki hi website sy request jati hai Google ki API ko kya iss shakhs ka account hai database main check karo or kiunky mera account already hota hai too main hackthebox main login hoo jata hon.

Yani API main hum aik website main kisi dosray software ya website ko display krwa skty hain ya ius ka kaam krwa skty hain

Baki thori si networking or explain kr doo beech ki

# A

Tumhara base concept bilkul sahi pakra gaya hai, bas ek choti si technical correction aur beech ki networking ko saaf kar lete hain.
### 1. Choti Si Correction (Database Wali Baat)
Hack The Box **Google ke database mein directly ja kar check nahi karta** ke *"is shakhs ka account hai ya nahi"*. Asal mein **OAuth / OpenID Connect** ka flow chalta hai:
 1. Tum HTB par **Continue with Google** dabate ho.
 2. Browser Google ke login/consent page par redirect hota hai (tumhara Google password HTB ko kabhi nahi milta).
 3. Tum approve karte ho to Google HTB ko ek **token** (aur verified identity info jaise email/subject ID) deta hai.
 4. HTB us token ko verify karke **apne** database mein dekhta hai ke is Google ID/email se HTB user mojood hai ya nahi — ho to login, na ho to naya account.
### 2. "Display Karwana" vs. "Kaam Karwana"
 * **Kaam Karwana (API):** Backend ya frontend API ke zariye action/data lena (maslan auth token, payment status, route distance).
 * **Display Karwana:** Aksar **iframe / SDK / embedded widget** ya frontend rendering se hota hai — maslan map ka widget ya Google ka popup/button — jo *andar* se apni API ko call kar raha hota hai.
### 3. Beech Ki Networking (Step-by-Step)
 1. **DNS Resolution:** Browser accounts.google.com aur hackthebox.com ke IP addresses resolve karta hai (UDP/TCP port 53).
 2. **TCP + TLS Handshake:** Port 443 par HTTPS connection banta hai — encryption shuru aur certificate verify hota hai.
 3. **HTTP/HTTPS Request (Host + Headers):** Request mein GET/POST, path, Authorization: Bearer <token>, aur Content-Type: application/json jata hai.
 4. **Routing / Reverse Proxy / API Gateway:** Request edge/load balancer se hoti hui API server ya microservice tak pohnchti hai.
 5. **Callback / Redirect:** Google redirect URI ke zariye browser ko wapas HTB par bhejta hai; HTB phir session cookie set karke tumhe logged-in kar deta hai.
### Pentester Angle (Fuzzing Se Link)
Jab tum APIs fuzz karte ho, to yahi networking layers expose hoti hain: **auth headers/tokens** (missing/weak auth), **endpoints** (IDOR/BOLA, hidden routes), aur **callbacks/redirects** (open redirect ya token leakage).

# Q

Yaar dekho APIs backend ka aik hissan hain yeh too main janta hon or backend main aik API too hoti nhi hai be shumar APIs hoti hain or haar API alag maqsad ky liye jaisy yahan API login wali use hogi yani ky hackthebox jis web server pr hosted hai iusky backend main login API pr google token bhejta hai or phir woh verification kr ky hamy login hony deta hai

# A

Yeh bilkul sahi pakra hai tumne. Ek backend ke andar ek API nahi hoti, balke alag-alag kaamon ke liye **endpoints / routes** ka poora set hota hai (jise aam zuban mein "bhot saari APIs" keh lete hain).
### Backend Mein Kaun-Kaun Si APIs / Endpoints Hotay Hain?
 * **Auth / Login API** (maslan /api/auth/google ya /oauth/callback) \rightarrow Google token verify karti hai, session/JWT banati hai, aur login karwati hai.
 * **User / Profile API** (maslan /api/users/me) \rightarrow naam, rank, avatar laati hai.
 * **Labs / Machines API** (maslan /api/machines/spawn) \rightarrow instance spawn/stop karti hai.
 * **Billing / Submissions API** \rightarrow flag submit ya subscription check karti hai.
### HTB Login Flow Mein Exact Kya Hota Hai?
 1. Browser Google se token/code le kar HTB ke **login/callback endpoint** par bhejta hai.
 2. HTB ka backend us token ko **Google ki verification endpoint** se check karta hai (signature, expiry, audience).
 3. Sab ok ho to HTB apne DB mein user match/create karta hai aur session cookie/token de deta hai.
### Pentester Ki Nazar Se Kyun Ahem Hai?
Kyunke har endpoint ki **auth aur validation logic alag** ho sakti hai:
 * Login API tight ho sakti hai, lekin kisi purane /api/v1/users/{id} endpoint par BOLA/IDOR ho sakta hai.
 * Is liye fuzzing mein hum sirf folders nahi, balke **API endpoints, HTTP methods (GET/POST/PUT/DELETE), aur parameters** test karte hain.


