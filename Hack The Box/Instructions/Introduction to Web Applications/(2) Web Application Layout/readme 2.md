### 1. Web Application Components (Main Hisse)

Har web application mein components ki tadaad alag-alag ho sakti hai, lekin pichlay models ke tamam components ko in **4 main hisson** mein baanta ja sakta hai:

* **1. Client:**
Woh side jo user ke pas hoti hai — aam taur par web browser — jo requests bhejta hai aur response dikhata hai.
* **2. Server:**
Is ke andar teen aham hissay hotay hain:
* **Webserver:** Jo HTTP requests receive karta hai aur static/dynamic responses serve karta hai.
* **Web Application Logic:** Asli backend code/business rules jo faisla karta hai ke user ki request par kya kaam hona hai.
* **Database:** Jahan structured data (users, orders, records, waghera) store aur retrieve hota hai.


* **3. Services (Microservices):**
Alag-alag choti ya independent services jo khas kaam karti hain:
* **3rd Party Integrations:** Bahar ki companies/APIs se rabta (jaise payment, email, SMS, ya login providers).
* **Web Application Integrations:** Usi organization ya system ke doosray internal apps/services ke sath rabta.


* **4. Functions (Serverless):**
Aisa code/logic jo dedicated server khud manage karne ke bajaye event/request par run hota hai (serverless model).

---

### 2. Web Application Architecture (Three-Tier Architecture)

Web application ke components ko aksar **teen layers** (ya **Three-Tier Architecture**) mein samjha jata hai:

| Layer | Kaam / Description |
| --- | --- |
| **Presentation Layer** | Is mein **UI (User Interface)** process components hotay hain jin ke zariye user application aur system se interact karta hai. Browser isay aam taur par **HTML, JavaScript, aur CSS** ki shakal mein paata aur dikhata hai. |
| **Application Layer** | Yeh yaqeen banati hai ke client ki tamam web requests sahi tareeqay se process hon. Yahan **authorization, privileges (permissions)** waghera check hotay hain aur client ko bhejne wala data tayyar hota hai. |
| **Data Layer** | Yeh application layer ke sath mil kar kaam karti hai aur yeh tay karti hai ke zaroori data kahan store hai aur kaise access kiya ja sakta hai. |

---
