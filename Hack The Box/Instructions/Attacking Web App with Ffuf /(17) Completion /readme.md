### Subsy pehly subdomain find ki
subdomains find krna kafi zaroori hoti hain or iss command ky zariye subdomains find ki gyi

Pehly yeh payload chla kr check kiya jata hai ky payload working hai ya nhi 
**ffuf -w "C:\subdomains\subdomains-top1million-5000.txt:FUZZ" -u "http://academy.htb/34131" -H "HOST: FUZZ.academy.htb" -ic -t 200**

1. -ic flag sy extra details remove hoo jati hain 
2. -t 200 sy fast scanning hoti hai magar sirf HTB labs main krni hai 

Jab yeh chal jaye too noise bhot zyada aati hai iusko remove krny ky liye -fs flag use hota hai size ky sath

**ffuf -w "C:\subdomains\subdomains-top1million-5000.txt:FUZZ" -u "http://academy.htb/34131" -H "HOST: FUZZ.academy.htb" -ic -t 200 -fs 774**

### Phir extension find ki .php waghaira 


### Phir recursive scan chala kr directory finding ki or yeh kaam recursive scan ky baghair bhi hoo skta hai 


### Phir parameters find kiye ? ky baad waly 


### Phir parameters sy value nikali or iusko GET method sy change kr ky POST method kr ky chala liya
