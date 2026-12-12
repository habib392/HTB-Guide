Yeh **CRUD API** ka section batata hai ke City Search jaisi application PHP parameters ke bajaye API endpoint ke zariye kaise kaam kar sakti hai, aur hum database ke table aur row par HTTP methods ke zariye direct operations kaise perform kar sakte hain. Roman Urdu mein isko saaf aur aasan tarike se dekhte hain.
### 1. APIs Aur Database Ke Saath Interaction
 * Mukhtalif tarah ki APIs hoti hain, aur kaafi APIs database ke saath interact karne ke liye banai jaati hain.
 * Aisi API query mein hum aksar **table** aur **row** specify kar sakte hain, aur phir HTTP method ke zariye zaroori kaam karte hain.
 * Maslan, agar api.php endpoint ke zariye city table ki london wali row update karni ho, to URL/command kuch is tarah hoti hai:
   ```bash
   curl -X PUT http://<SERVER_IP>:<PORT>/api.php/city/london ...SNIP...
   
   ```
### 2. CRUD Operations Aur HTTP Methods
Aam tor par APIs database entity par **4 main operations** karti hain—jinhe **CRUD** kaha jata hai, aur yahi principle REST APIs aur doosri APIs mein bhi kaam aata hai:
| Operation | HTTP Method | Kaam |
|---|---|---|
| **Create** | **POST** | Database table mein naya data add karta hai. |
| **Read** | **GET** | Database table se specified entity/data parhta hai. |
| **Update** | **PUT** | Database table ka data update karta hai. |
| **Delete** | **DELETE** | Database table se specified row hata deta hai. |
### 3. Ahem Pentest Baatein
 * Har API bilkul ek jaisi nahi hoti—endpoint structure aur behavior mukhtalif ho sakte hain.
 * **User access control** decide karta hai ke aap kaunse actions (jaise PUT ya DELETE) kar sakte hain aur kya results dekh sakte hain.
 * Mazeed detail ke liye *Introduction to Web Applications* module dekha ja sakta hai.

---

Yeh **Read** ka hissa batata hai ke CRUD API se GET request ke zariye data kaise parha jata hai, search/partial match aur saare records kaise liye jaate hain, aur jq + -s se JSON output ko kaise saaf aur readable banaya jata hai. Roman Urdu mein isko saaf aur aasan tarike se dekhte hain.
### 1. API Se Single Record Read Karna
API ke baad table ka naam (jaise /city) aur uske baad search term (jaise /london) likh kar GET request bheji jaati hai:
```bash
curl http://<SERVER_IP>:<PORT>/api.php/city/london

```
Output ek JSON string ki shakal mein aata hai, jaise:
```json
[{"city_name":"London","country_name":"(UK)"}]

```
### 2. -s Aur jq Se JSON Output Ko Clean Banana
 * **-s (silent):** cURL ki extra progress/unneeded output ko khamosh kar deta hai.
 * **| jq:** JSON output ko properly indent aur format karke parhne mein aasan banata hai.
```bash
curl -s http://<SERVER_IP>:<PORT>/api.php/city/london | jq

```
Is se output kuch is tarah formatted nazar aata hai:
```json
[
  {
    "city_name": "London",
    "country_name": "(UK)"
  }
]

```
### 3. Partial Search Aur Saari Entries Nikalna
 * **Matching / Partial Results:** Agar poora naam na dein to milte-julte records bhi aa sakte hain, jaise /le se Leeds, Dudley, Leicester waghera:
   ```bash
   curl -s http://<SERVER_IP>:<PORT>/api.php/city/le | jq
   
   ```
 * **Saare Records (Empty String):** Aakhir mein / ke baad empty value dene par table ki saari entries aa sakti hain:
   ```bash
   curl -s http://<SERVER_IP>:<PORT>/api.php/city/ | jq
   
   ```
 * **Browser Tip:** In mein se kisi bhi URL ko browser mein open karke dekh sakte ho ke browser us JSON result ko kaise render karta hai.

---

Yeh **Create** aur **Update** ka hissa batata hai ke API ke zariye database table mein naya record (POST) kaise add kiya jata hai aur mojooda record (PUT / PATCH) kaise update kiya jata hai. Roman Urdu mein isko saaf aur aasan tarike se dekhte hain.
### 1. Create (POST + JSON + Content-Type: application/json)
Nayi entry add karne ke liye POST method use hota hai, JSON data -d mein diya jata hai, aur header mein Content-Type: application/json set kiya jata hai:
```bash
curl -X POST http://<SERVER_IP>:<PORT>/api.php/city/ -d '{"city_name":"HTB_City", "country_name":"HTB"}' -H 'Content-Type: application/json'

```
 * **Verify Karna:** Add hone ke baad GET se read karke confirm kiya ja sakta hai ke HTB_City table mein aa gayi hai:
   ```bash
   curl -s http://<SERVER_IP>:<PORT>/api.php/city/HTB_City | jq
   
   ```
 * **Exercise:** DevTools Console mein fetch() POST request ke zariye bhi nayi city add karke test kar sakte ho.
### 2. Update (PUT vs PATCH Aur OPTIONS)
 * **PUT:** Poori entry/resource ko update ya replace karne ke liye use hota hai.
 * **PATCH:** Entry ko partially (sirf kuch fields, jaise sirf city_name) update karne ke liye use hota hai.
 * **OPTIONS:** Is HTTP method se yeh check kiya ja sakta hai ke server kaunse methods (PUT, PATCH, waghera) accept karta hai.
### 3. PUT Se Entry Kaise Update Hoti Hai
PUT ka tareeqa POST jaisa hi hota hai, bas farq yeh hai ke **URL mein us entity/row ka naam batana parta hai** jise edit karna ho (warna API ko pata nahi chalega ke kis record ko badalna hai):
```bash
curl -X PUT http://<SERVER_IP>:<PORT>/api.php/city/london -d '{"city_name":"New_HTB_City", "country_name":"HTB"}' -H 'Content-Type: application/json'

```
 * Yahan /city/london ko target karke uski jagah New_HTB_City set kiya gaya hai.
 * **Verify Karna:** Pehle london read karo (jo ab nahi milni chahiye) aur phir New_HTB_City read karo:
   ```bash
   curl -s http://<SERVER_IP>:<PORT>/api.php/city/london | jq
   curl -s http://<SERVER_IP>:<PORT>/api.php/city/New_HTB_City | jq
   
   ```
 * **Important Note:** Kuch APIs mein update (PUT) karne par agar woh record pehle se maujood na ho to woh naya entry create bhi kar sakti hain (upsert behavior)—lekin is lab mein aisa nahi hota. Non-existing city ko update karke dekho ke kya response aata hai.

### Q

Acha yaar mera aik sawal hai agar hum kisi website ky database main yeh changes jaisy delete, add, update waghaira kuch kr sakein too yeh too vulnerability hai database main 

Or phir dosra sawal yeh hai ky jab hum Burpsuite ky zariye easily inn request/response or inn ky headers ko dekh skty hain too phir curl command kiun sikhayi jaa rhi hai or main iss ky it y mushkil payloads or flags kiun yaad rakhon

### A

Yeh dono sawal bilkul solid hain aur web pentesting ki samajh ke liye bohot ahem hain.
### 1. Database Mein Add / Update / Delete Kar Sakna Kya Vulnerability Hai?
Nahi, **khud-ba-khud yeh vulnerability nahi hai**—yeh API ya web app ka **normal kaam (intended functionality)** ho sakta hai agar user authenticated aur authorized ho. Maslan:
 * Ek normal user apni profile update kare, apna address badle, ya apni banayi hui post delete kare—to yeh feature hai, bug nahi.
 * **Vulnerability tab banti hai** jab **Access Control / Authentication / Input Validation** toot jaye—maslan:
   * **Broken Access Control / IDOR:** Tum kisi aur user ki profile/data update ya delete kar sako.
   * **Missing Authentication:** Baghair login ke sensitive POST / PUT / DELETE chal jaye.
   * **SQL Injection / Mass Assignment:** Tumhare input se backend query ya forbidden fields (jaise role: "admin") change ho jayein.
Is lab mein CRUD isliye dikhaya gaya hai taake tum samajh sako ke HTTP methods (GET, POST, PUT, DELETE) aur endpoints ke zariye backend data kaise manipulate hota hai.
### 2. Jab Burp Suite Hai To curl Kiun Seekhein Aur Flags Yaad Rakhna Zaroori Hai Kya?
Burp Suite web pentesting ke liye behtareen hai, lekin curl ki apni jagah hai:
 * **curl kiun zaroori hai:**
   1. **Speed aur Automation:** Jab ek hi request ko baar-baar ya hundreds/thousands dafa script ya loop mein chalana ho, to terminal par curl Burp se bohot tez kaam karta hai.
   2. **Har Jagah Mojood:** Linux servers, containers, minimal shells, ya aisi jagah jahan GUI/Burp kholna bhari ya mushkil ho, wahan curl har jagah milta hai.
   3. **Clean & Direct Testing:** Kisi single endpoint, header, cookie, ya JSON payload ko bina kisi proxy/browser noise ke seedha test karne ke liye curl sabse seedha rasta hai.
 * **Kya saare flags ratta marne hain?**
   Bilkul nahi. Roz-marra ke kuch common flags (-X, -d, -H, -b, -i, -L, -s) waqt ke saath practice karte-karte khud yaad ho jaate hain, baqi zaroorat parne par curl --help ya cheatsheet se dekhe ja sakte hain. Pentesting mein **concept samajhna** (method, header, cookie, body kya kaam kar raha hai) zyada zaroori hai, syntax khud ba khud baith jata hai.

---

Yeh **DELETE** ka hissa CRUD ke aakhri operation (Delete) ko cover karta hai aur dikhata hai ke API ke zariye kisi entry ko kaise remove kiya jata hai aur real applications mein privileges aur authentication kaise kaam karte hain. Roman Urdu mein isko saaf aur aasan tarike se dekhte hain.
### 1. DELETE Se Entry Remove Karna
Kisi city ko delete karna read karne jitna hi seedha hai—bas API endpoint ke aakhir mein entity/city ka naam do aur -X DELETE use karo:
```bash
curl -X DELETE http://<SERVER_IP>:<PORT>/api.php/city/New_HTB_City

```
 * **Verify Karna:** Delete karne ke baad dobara read karne par empty array [] aata hai, jo batata hai ke woh record ab database mein maujood nahi hai:
   ```bash
   curl -s http://<SERVER_IP>:<PORT>/api.php/city/New_HTB_City | jq
   
   ```
 * **Exercise:** Jo city tumne pehle POST se add ki thi, usko DELETE karke saari entries read karo aur confirm karo ke woh hat gayi hai.
### 2. Real Applications Mein Privileges Aur Authentication
Ab tum cURL ke zariye CRUD ke teeno-chaaro operations (Create, Read, Update, Delete) kar sakte ho, lekin real apps mein kuch ahem baatein hoti hain:
 * **Access Control & Vulnerabilities:** Real web applications mein har user ko yeh sab actions karne ki ijazat nahi hoti. Agar koi bhi user baghair rok-tok ke kisi bhi entry ko modify ya delete kar sake to woh security vulnerability maani jaati hai.
 * **Read vs. Write Privileges:** Har user ke apne privileges hote hain ke woh kya **read** kar sakta hai aur kya **write** kar sakta hai (jahan **write** se murad data add karna, modify karna, ya delete karna hai).
 * **API Authentication:** API ko authenticate karne ke liye aksar cookie (-b) ya authorization header (-H, jaise Authorization ya **JWT**) bhejna parta hai, jabke baqi operations ka tareeqa lagbhag wahi rehta hai.

 ---

### HacktheBox Question

First, try to update any city's name to be 'flag'. Then, delete any city. Once done, search for a city named 'flag' to get the flag.

### Answer

### 1. Read All Entries (`GET`)

Table ki saari cities dekhne ke liye endpoint ke aakhir mein `/` diya gaya:

```cmd
curl -s http://154.57.164.80:44455/api.php/city/

```

* **`-s`:** Extra progress info chhupa kar sirf response body dikhata hai.
* **Maqsad:** Mojooda cities ke exact naam dekhna taake update ya delete ke liye sahi target mil sake.

---

### 2. Update Existing Entry (`PUT` + JSON + `Content-Type`)

Kisi mojooda city (`Edinburgh`) ka naam badal kar `flag` karne ke liye `PUT` request bheji gayi:

```cmd
curl -i -X PUT http://154.57.164.80:44455/api.php/city/Edinburgh -d "{\"city_name\":\"flag\", \"country_name\":\"HTB\"}" -H "Content-Type: application/json"

```

* **`-i`:** HTTP status code aur headers bhi saath dikhata hai (jahan `HTTP/1.1 200 OK` aaya).
* **`-X PUT`:** HTTP method `PUT` set karta hai.
* **`-d "..."`:** JSON payload bhejta hai; Windows `cmd` mein double quotes ke andar `\"` escape kiye gaye hain.
* **`-H "Content-Type: application/json"`:** Server ko batata hai ke body JSON format mein hai.

---

### 3. Delete Another Entry (`DELETE`)

`flag` wali entry ko bachane ke liye kisi doosri city (`Birmingham` ya `Glasgow`) ko `DELETE` method se remove kiya gaya:

```cmd
curl -X DELETE http://154.57.164.80:44455/api.php/city/Birmingham

```

* **`-X DELETE`:** Specified city record ko delete karne ke liye `DELETE` method bhejta hai.

---

### 4. Search / Read `flag` (`GET`)

Aakhir mein `flag` ke liye `GET` request bhej kar result check kiya gaya:

```cmd
curl -s http://154.57.164.80:44455/api.php/city/flag

```

* **Note:** Agar `flag` ko pehle hi delete kar diya jaye to dobara read karne par empty array `[]` aata hai kyunki woh record maujood nahi rehta.

---

### Quick GitHub Note Checklist

* **`GET`:** Data read/search karne ke liye.
* **`POST`:** Naya record add karne ke liye.
* **`PUT`:** Mojooda record update/replace karne ke liye (URL mein target item ka naam zaroori hai).
* **`DELETE`:** Mojooda record hatane ke liye (URL mein target item ka naam zaroori hai).

---

### Q

haan ab yeh complete too hoo gya hai magar yaqeen jano mujy bilkul samj nhi aaya ky yeh humny kya kiya hai or main real websites main testing ky dauran iss sy kaisy faida uthaon ga yeh bhi

### A

Yeh achhi baat hai ke tumne seedha bol diya ke samajh nahi aaya—kyunki jab lab ka flag to nikal aaye magar **logic** na baithe to uska real faida kam hota hai.

Isko bilkul seedhe aur aasan lafzoon mein samajhte hain: **abhi jo tumne kiya woh asal mein kya tha**, aur **real websites ki testing mein iska kya faida hai**.

---

### 1. Humne Abhi Jo Kiya, Woh Asal Mein Kya Tha?

Is exercise mein koi "hack" ya database ka "bada vulnerability" exploit nahi hua tha—balky tumne **ek API endpoint ke zariye database ke records par CRUD operations chalaye** (`PUT` = Update, `DELETE` = Delete, `GET` = Read) aur dekha ke backend un changes ke baad search result kaise deta hai.

Socho ek simple system hai jahan cities ki list ek database table mein rakhi hui hai aur `api.php/city/...` us table tak pohnchne ka rasta (API) hai:

* **Pehle (`PUT`):** Tumne `api.php/city/<city_name>` par `PUT` request bheji aur JSON body mein `"city_name":"flag"` diya. Iska matlab tha: *"Database mein is city ka naam badal kar `flag` kar do."*


* **Phir (`DELETE`):** Tumne `api.php/city/<city_name>` par `DELETE` request bheji. Iska matlab tha: *"Database se is record ko hata do."*


* **Aakhir mein (`GET` / Search):** Tumne `flag` search kiya, to backend ne condition/state ke mutabiq response (flag) diya.



Yani tumne **browser ke form ya buttons ke baghair**, seedha HTTP methods (`PUT`, `DELETE`, `GET`) aur JSON data ke zariye backend API se baat ki.

---

### 2. Real Websites Ki Testing Mein Is Ka Kya Faida Hoga?

Real websites aur web apps mein frontend (UI/buttons) aksar sirf wahi actions dikhata hai jo normal user ke liye design kiye gaye hon—maslan "Edit Profile" ya "Delete Post". Lekin backend APIs aksar **zyada actions** accept karti hain ya **permission checks** mein kamzor hoti hain.

Is skill ka real pentesting mein seedha faida in jagahon par hota hai:

* **Hidden ya Undocumented Methods (`PUT`, `DELETE`, `PATCH`):**
Ho sakta hai website ke UI mein kisi cheez ko delete ya edit karne ka button hi na ho, lekin backend API (`POST` ke ilawa `PUT` ya `DELETE`) accept karti ho. Tum `curl` ya Burp Repeater se `DELETE` ya `PUT` bhej kar check kar sakte ho ke server kya response deta hai.
* **Broken Access Control / IDOR:**
Agar koi API endpoint `/api.php/orders/105` ya `/api.php/users/12` type ka hai aur tum `GET`, `PUT`, ya `DELETE` request mein ID/name badal kar dekhte ho to pata chalta hai ke kya ek user kisi doosre user ka data parh, badal, ya delete kar sakta hai.
* **Testing Without UI / Automation:**
Jab tumhe kisi API endpoint par jaldi se different JSON payloads ya methods test karne hon, to browser par click-click karne ke bajaye `curl` ya Burp se direct request bhejna bohot tez aur clean hota hai.
* **Understanding Backend Behavior:**
Jab tumhe pata hota hai ke `PUT` se update hota hai, `DELETE` se remove hota hai, `Content-Type: application/json` se server samajhta hai ke body JSON hai, aur response `200 OK` ya `[]` kyun aaya—to real apps mein responses dekh kar tum andaza laga sakte ho ke backend andar se kya kar raha hai.

---

### 3. Ek Chhota Sa Check

Agar abhi tumse koi pooche ke is lab mein `PUT` aur `DELETE` chalanay ka **main maqsad** kya tha—kya woh kisi database security bug ko hack karna tha ya API ke zariye data update/delete karna aur response observe karna? Apne lafzoon mein batao to pata chal jayega ke picture kitni clear hui.

---

### My Understanding

yani ky aik cities ki list hai database main or hum ius main sy attock city ky name ko change kr ky flag rakh diya ab kisi or city ky name ko delete krna hai flag ko nhi kiunky flag sy data chahie or yeh taab hi mumkin hoga jab aik city kam hoga iss liye humny Karachi ko delete kr diya or data mangwaya too response agya flag ka

Yani frontend ky baghair curl command ky zariye hum backend api ko request bhejty hain ky yeh data delete, update kr doo agar aisa possible hai too website main aik vulnerability exist krti hai joky frontend pr too show nhi hoti magar hacker using curl iusko modify kr skta hai or even kisi or user ka data bhi dekh skta hai 

### A

Yeh bilkul sahi pakra hai—tumhara concept ab sahi jagah baith raha hai.

### 1. Lab Ke Flow Ki Samajh

* Database mein cities ki ek list hai aur API (`/api.php/city/...`) us par kaam karti hai.
* Tumne ek city ka naam badal kar `flag` rakha (`PUT`), aur kisi doosri city ko delete kiya (`DELETE`), phir `flag` ke liye request bheji (`GET`).
* Is lab mein `PUT` aur `DELETE` chalanay ka maqsad yahi tha ke tum **API ke zariye data update/delete karna** aur backend ke response ko samajhna seekho.

### 2. Real Websites Mein Iska Kya Faida Hai?

Frontend (website ke buttons/forms) aksar sirf wahi actions dikhata hai jo normal flow ke mutabiq hain, lekin **backend API** direct requests (`curl`, Burp Repeater, ya scripts) receive karti hai.

Agar backend API mein sahi checks na hon, to:

* **Hidden / Direct API Actions:** Frontend par button na bhi ho, tab bhi API `PUT`, `PATCH`, ya `DELETE` accept kar sakti hai.
* **Broken Access Control / IDOR:** Agar API mein user ki permission/ownership check nahi hui, to koi attacker ID ya record badal kar kisi aur ka data dekh, edit, ya delete kar sakta hai.

Bas ek baat clear rakhna: **khud `curl` se `PUT` ya `DELETE` bhejna vulnerability nahi hai**—vulnerability tab hoti hai jab server baghair haq/permission ke woh change allow kar de.
