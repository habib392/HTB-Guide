Yeh **Section 10 / 13: Parameter Fuzzing - GET** hai. Is mein bataya gaya hai ke jab koi page mil jaye lekin access na milay, to URL ke **GET parameters** ko fuzz kar ke chhupay hue options ya keys kaise dhoondtay hain.
### 1. Masla Kya Samne Aaya?
 * Jab hum admin.academy.htb par recursive scan chalatay hain to humein yeh page milta hai:
   ```text
   http://admin.academy.htb:PORT/admin/admin.php
   
   ```
 * Browser mein yeh page kholnay par message aata hai: **"You don't have access to read the flag!"**
 * Chunkay hum ne login nahi kiya aur na hi hamaray paas koi session cookie hai, is ka matlab backend kisi **key** ya **parameter** ka intezar kar raha hai jo URL (GET) ya form (POST) ke zariye bheja jaye.
 * **Pentesting Tip:** Parameter fuzzing se aise unpublished/hidden parameters mil jatay hain jo aam tor par kam tested aur kam secure hotay hain—baad mein inhi par SQLi, XSS, ya IDOR jaisi vulnerabilities check ki jaati hain.
### 2. GET Request Fuzzing Kaise Kaam Karti Hai?
 * GET parameters URL ke aakhir mein ? ke baad name=value ki shakal mein lagtay hain:
   ```text
   http://admin.academy.htb:PORT/admin/admin.php?param1=key
   
   ```
 * Hum param1 ki jagah **FUZZ** rakh kar SecLists ki parameter wordlist (burp-parameter-names.txt) chalatay hain:
   ```bash
   ffuf -w /opt/useful/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://admin.academy.htb:PORT/admin/admin.php?FUZZ=key -fs xxx
   
   ```
 * **Filter (-fs xxx) kyun lagaya?** Kyunkay ghalat parameters par server har baar wahi default page (*"You don't have access to read the flag!"*) wapas bhejta hai. Pehle baghair -fs ke chala kar default response size dekha jata hai, aur phir -fs se us size ko filter kar diya jata hai taake sirf mukhtalif jawab samne aaye.
### 3. Nateeja Aur Agla Qadam
 * Scan se aik valid GET parameter milta hai (screenshot mein us ka naam [REDACTED] hai taake tum khud fuzz kar ke nikalo).
 * Jab hum URL mein ?PARAMETER=key laga kar page kholtay hain to pehla error badal kar naya message aata hai: **"This method is deprecated."**
 * Is ka matlab yeh parameter pehchana to gaya hai, lekin **GET method** ab purana/band (deprecated) ho chuka hai—is liye aglay section mein isi kaam ko **POST request** ke zariye fuzz karna sikhaya jaye ga.

NOTE: pehly C:Windows/System32/drivers/etc/hosts file main admin.academy.htb register krwana parhta hai or iuska tariqa yeh hai ky ip address ky sath isay likh diya jaye example

157.23.14.16 admin.academy.htb 

or phir save kr dena hai

