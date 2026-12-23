Yeh **Section 11 / 13: Parameter Fuzzing - POST** hai. Pichlay section mein GET parameter deprecated nikla tha, is liye ab wahi kaam **POST body** ke zariye fuzz karna sikhaya ja raha hai.
### 1. GET vs. POST Mein Asli Farq
 * **GET** mein parameters URL ke aakhir mein ? ke baad jatay hain.
 * **POST** mein parameters URL mein nahi jatay, balkay HTTP request ke **body/data** field mein bhejay jatay hain.
### 2. ffuf Se POST Fuzzing Kaise Kartay Hain?
 * -X POST: Request method POST set karta hai.
 * -d 'FUZZ=key': Body data mein FUZZ rakh kar parameter names test karta hai.
 * -H 'Content-Type: application/x-www-form-urlencoded': PHP ko batata hai ke form-encoded data aa raha hai.
 * -fs xxx: Default noise response size ko filter karta hai (apne actual baseline byte number ke saath).
```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ \
  -u http://admin.academy.htb:PORT/admin/admin.php \
  -X POST -d 'FUZZ=key' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -fs xxx

```
### 3. Output Aur Verification (curl)
 * Scan mein puranay GET hit ke saath **id** jaisa naya parameter milta hai.
 * Phir curl se verify kiya jata hai:
   ```bash
   curl http://admin.academy.htb:PORT/admin/admin.php -X POST \
     -d 'id=key' \
     -H 'Content-Type: application/x-www-form-urlencoded'
   
   ```
 * Response mein **"Invalid id!"** aata hai—is ka matlab parameter ab accept ho raha hai, bas value (key) galat hai (ab id ki values fuzz karni hongi).
### Windows CMD Note (Pichli Ghalti Na Dohrana)
 * Target IP + Port use karo ([http://154.57.164.69](http://154.57.164.69):PORT/admin/admin.php ya live port) aur -H "Host: admin.academy.htb" alag rakho, quotes properly band karo, aur xxx ki jagah real byte size lagao.
