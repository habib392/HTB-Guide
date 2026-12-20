### Union Injection (Section 12 / 17)
Ab jabke hum jaante hain ke UNION clause kaise kaam karta hai aur usay kaise istemal kiya jata hai, aao dekhte hain ke apni SQL injections mein is ka istemal kaise karte hain. Aik misaal lete hain: "Search for a port" ka page hai jahan Port Code, Port City, aur Port Volume ke results nazar aa rahe hain.
Hum search parameter mein aik mumkinah SQL injection dekhte hain. SQLi discovery ke steps apply karte hue hum aik single quote (') daaltay hain, aur hamain error milta hai: You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near ''' at line 1.
Kyunkay humne error paida kiya, is ka matlab yeh ho sakta hai ke page SQL injection ke liye vulnerable hai. Yeh scenario Union-based injection ke zariye exploitation ke liye ideal hai, kyunkay hum apni queried results dekh saktay hain.
### Detect number of columns
Union-based queries ko exploit karne se aage barhne se pehle, hamain yeh maloom karna hoga ke server ne kitne columns select kiye hain. Columns ki tadaad maloom karne ke do tareeqay hain:
 * Using ORDER BY
 * Using UNION
#### Using ORDER BY
Columns ki tadaad maloom karne ka pehla tareeqa ORDER BY function ke zariye hai, jis ka zikar hum pehle kar chuke hain. Hamain aik aisi query inject karni hogi jo results ko hamare bataye hue column (yaani column 1, column 2, waghera) ke mutabiq sort kare, yahan tak ke hamain yeh error mile ke specified column mojood nahi hai.
Misaal ke taur par, hum ' order by 1--  se shuru kar saktay hain. Agar yeh kamyaab ho jaye, to table mein kam az kam aik column hona chahiye. Phir hum order by 2 aur phir order by 3 karenge yahan tak ke kisi aise number par pohnchein jo error return kare, ya page koi output na dikhaye — jis ka matlab hoga ke yeh column number mojood nahi hai. Aakhri kamyaab column jo successfully sort hua, wahi total number of columns batata hai.
Agar hum order by 4 par fail hon, to is ka matlab hai table mein teen columns hain. Aao apni pichli misaal par wapas chalte hain aur yahi payload try karte hain:

' order by 1-- -

**Reminder:** Hum aakhir mein aik extra dash (`-`) laga rahe hain taake dikha sakein ke `1` ke baad space hai[span_17](start_span)[span_17](end_span).

Jaisa ke hum dekhte hain, hamain normal result milta hai[span_18](start_span)[span_18](end_span).

Agla step: doosre column ke saath try karte hain:

' order by 2-- -

Hamain phir bhi results milte hain. Tawaqqu ke mutabiq, woh mukhtalif tarah se sort hue hain.

Hum column 3 aur 4 ke liye bhi yahi karte hain aur results wapas paate hain. Lekin jab hum column 5 par `ORDER BY` karne ki koshish karte hain, to yeh error aata hai: `Unknown column '5' in 'order clause.

Is ka matlab hai ke is table mein bilkul 4 columns hai .

---

### Using UNION

Doosra tareeqa yeh hai ke mukhtalif columns ki tadaad ke saath Union injection ki koshish ki jaye yahan tak ke results wapas mil jayein. Pehla tareeqa hamesha results return karta hai yahan tak ke error aaye, jabke yeh tareeqa us waqt tak error deta hai jab tak kamyabi na mile. Hum 3-column `UNION` query inject karke shuru kar saktay hain:


UNION select 1,2,3-- -

Hamain yeh error milta hai ke columns match nahi karte: `The used SELECT statements have a different number of columns`[span_28](start_span)[span_28](end_span).

To, aao chaar columns try karte hain aur response dekhte hain:

```sql
cn' UNION select 1,2,3,4-- -
```[span_29](start_span)[span_29](end_span)

Is baar hamain kamyaabi se results milte hain, jis ka matlab aik baar phir yeh hai ke table mein 4 columns hain[span_30](start_span)[span_30](end_span). Columns ki tadaad maloom karne ke liye hum koi bhi tareeqa istemal kar saktay hain[span_31](start_span)[span_31](end_span). Jab hamain columns ki tadaad pata chal jaye, to hum apna payload bana saktay hain aur agle step par barh saktay hain[span_32](start_span)[span_32](end_span).

---

### Location of Injection

Jabke aik query multiple columns return kar sakti hai, web application un mein se sirf kuch hi display kar sakti hai[span_33](start_span)[span_33](end_span). Is liye, agar hum apni query kisi aise column mein inject karein jo page par print nahi hota, to hamain us ka output nahi milega[span_34](start_span)[span_34](end_span). Yahi wajah hai ke hamain yeh maloom karna hota hai ke page par kaun se columns print ho rahe hain, taake tay kar sakein ke injection kahan rakhni hai[span_35](start_span)[span_35](end_span). Pichli misaal mein, jabke injected query ne `1`, `2`, `3`, aur `4` return kiye, humne output data ke taur par page par sirf `2`, `3`, aur `4` wapas display hotay dekhe[span_36](start_span)[span_36](end_span).

Yeh bohat aam baat hai ke har column user ko wapas display na ho[span_37](start_span)[span_37](end_span). Misaal ke taur par, `ID` field aksar mukhtalif tables ko aapas mein jorne ke liye istemal hota hai, lekin user ko usay dekhne ki zaroorat nahi hoti[span_38](start_span)[span_38](end_span). Is se hamain pata chalta hai ke columns `2`, `3`, aur `4` print hotay hain to hum un mein se kisi mein bhi apni injection rakh saktay hain[span_39](start_span)[span_39](end_span). Hum apni injection shuru mein (column 1 mein) nahi rakh saktay, warna us ka output print nahi hoga[span_40](start_span)[span_40](end_span).

Junk data ke taur par numbers istemal karne ka yeh faida hai ke is se yeh track karna aasan ho jata hai ke kaun se columns print ho rahe hain, taake hum jaan sakein ke apni query kis column mein rakhni hai[span_41](start_span)[span_41](end_span). Yeh dekhne ke liye ke hum numbers ke bajaye database se asal data hasil kar saktay hain, hum `@@version` SQL query ko test ke taur par istemal kar saktay hain aur number `2` ke bajaye doosre column mein rakh saktay hain:

```sql
cn' UNION select 1,@@version,3,4-- -
```[span_42](start_span)[span_42](end_span)

Jaisa ke hum dekh saktay hain, hamain database version display hota hua mil jata hai[span_43](start_span)[span_43](end_span). Ab hum jaante hain ke Union SQL injection payloads kaise banaye jaate hain taake hamari query ka output page par kamyaabi se print ho[span_44](start_span)[span_44](end_span). Agle section mein, hum database ko enumerate karne aur doosre tables aur databases se data hasil karne ke tareeqay dekhenge[span_45](start_span)[span_45](end_span).

```
