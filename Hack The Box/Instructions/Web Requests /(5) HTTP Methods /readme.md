### HTTP Methods Aur Status Codes Ka Basic Flow

HTTP mein mukhtalif request methods hote hain jo browser ya tool ko forms, data, ya files bhejne aur server ko yeh batane ke kaam aate hain ke request ko kaise process aur reply karna hai.

* **`cURL -v` mein:** Poori request preview karte waqt pehli line mein HTTP method nazar aata hai (jaise `GET / HTTP/1.1`).
* **Browser DevTools mein:** Network tab ke **Method** column mein method show hota hai.
* **Status Code:** Response headers mein status code aata hai jo batata hai ke request process hokar kya result nikla.

---

### 1. Request Methods

Kaunse methods available hain, yeh server aur application ki configuration par depend karta hai. Zyada tar modern web apps `GET` aur `POST` par chalti hain, jabke REST APIs mein `PUT` aur `DELETE` bhi kaafi dekhe jaate hain.

| Method | Kaam Aur Pentest Note |
| --- | --- |
| **GET** | Kisi specific resource ko mangwata hai; extra data URL ki query string (`?param=value`) ke zariye bheja ja sakta hai. |
| **POST** | Server ko data bhejta hai (text, PDFs, ya binary data) jo headers ke baad request body mein hota hai; aksar login/forms ya file/image/document upload mein use hota hai. |
| **HEAD** | Wahi headers mangwata hai jo `GET` request par aate, lekin response body nahi aati; aksar download se pehle response size/length check karne ke liye use hota hai. |
| **PUT** | Server par naye resources banata hai (aur REST APIs mein update ke liye bhi aata hai); proper control na ho to malicious file/resource upload ho sakta hai. |
| **DELETE** | Web server par mojood resource ko delete karta hai; secure na ho to zaroori files delete karke Denial of Service (DoS) kar sakta hai. |
| **OPTIONS** | Server ke baare mein info deta hai, jaise kaunse methods server accept karta hai. |
| **PATCH** | Diye gaye location par mojood resource mein partial (hissay ki) tabdeeliyan karta hai. |

---

### 2. Status Code Classes (5 Classes)

Server response mein status codes ki 5 main classes hoti hain:

| Class | Matlab |
| --- | --- |
| **1xx** | Informational hota hai; request ki processing par asar nahi dalta. |
| **2xx** | Request kamyabi se succeed ho gayi. |
| **3xx** | Server client ko kisi aur jagah redirect kar raha hai. |
| **4xx** | Client ki taraf se galat ya improper request (jaise mojood na hone wali resource mangwana ya bura format). |
| **5xx** | Khud HTTP server ke andar koi masla aa gaya. |

---

### 3. Common Status Codes

Standard HTTP codes ke ilawa Cloudflare ya AWS jaise providers apne custom codes bhi use karte hain, lekin yeh common codes har jagah milte hain:

| Code | Matlab Aur Pentest Context |
| --- | --- |
| **200 OK** | Request kamyab rahi aur response body mein aam tor par requested resource hota hai. |
| **302 Found** | Client ko doosre URL par redirect karta hai (jaise login ke baad dashboard par bhejna). |
| **400 Bad Request** | Malformed request par aata hai (jaise missing line terminators). |
| **403 Forbidden** | Client ko resource ka access nahi hai; kabhi-kabhi malicious input detect hone par bhi aata hai. |
| **404 Not Found** | Jab client aisi resource mangwaye jo server par exist hi nahi karti. |
| **500 Internal Server Error** | Jab server request ko process nahi kar pata. |
