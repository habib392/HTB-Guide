### HTML Kya Hai?
Web applications ke front end ka pehla aur sab se ghalib/aam component **HTML (HyperText Markup Language)** hai. Internet par hum jo bhi web page dekhtay hain, HTML us ki buniyad mein hoti hai. Is mein har page ke buniyadi elements hotay hain — jaise titles, forms, images, aur bohot se doosray elements. Phir web browser in elements ko interpret kar ke end-user ko dikhata hai.
### Basic HTML Example Aur Browser Output
Screenshot mein aik buniyadi HTML page ki misal di gayi hai:
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Page Title</title>
  </head>
  <body>
    <h1>A Heading</h1>
    <p>A Paragraph</p>
  </body>
</html>

```
 * <!DOCTYPE html> aur <html> main structure shuru karte hain.
 * <head> ke andar <title>Page Title</title> diya gaya hai.
 * <body> ke andar <h1>A Heading</h1> aur <p>A Paragraph</p> likha gaya hai.
 * Browser mein yeh render ho kar aik bara heading (**A Heading**) aur us ke neeche aik paragraph (**A Paragraph**) dikhata hai.
### HTML Structure (Tree Form)
Jaisa ke dekha ja sakta hai, HTML elements **tree form** mein dikhai jatay hain, jo **XML** aur doosri languages ke kafi qareeb hai.
 * Har element ke andar doosray HTML elements ho saktay hain, jabke main HTML tag ko page ke andar ke tamam doosray elements ko sametna chahiye, jo document ke andar aatay hain — aur yahi HTML ko **XML** documents waghera se alag pehchan deta hai.
 * Screenshot ke neeche nested boxes ke zariye dikhaya gaya hai ke <html> ke andar <head> aur <body> hotay hain, aur un ke andar <title>, <h1>, aur <p> kaise baithay hotay hain.
### Tags, Content, id, Aur class
 * Har HTML element ko aik **tag** se open aur close kiya jata hai jo us element ki type batata hai — maslan paragraph ke liye <p>, aur content un tags ke darmiyan rakha jata hai.
 * Tags apni **id** ya **class** bhi rakh saktay hain — jaise <p id='para1'> ya <p id='red-paragraphs'> — jo **CSS** ke liye zaroori hoti hai taake element ki formatting sahi tareeqay se ho sakay.
 * Dono tags aur un ke darmiyan ka content mil kar poora **element** banatay hain.
### Pentester / Red Teamer Ke Lihaz Se Kaam Ki Baat
Jab tum kisi page ka HTML source ya DOM dekhtay ho, toh **forms**, **hidden inputs**, **id / class attributes**, aur **links/elements** se app ke structure aur user inputs ke entry points ka andaza hota hai.

---

### 1. URL Encoding Kya Hai?
HTML aur web mein **URL Encoding** (ya **percent encoding**) aik bohot aham concept hai. Kisi page ke contents ko browser mein sahi dikhane ke liye zaroori hai ke usay pata ho ke konsa charset istemal ho raha hai. URLs mein browsers sirf **ASCII encoding** istemal kar saktay hain, jo sirf alphanumeric characters aur kuch khas special characters ki ijazat deti hai. Is liye ASCII character set ke bahar ya unsafe characters ko URL ke andar encode karna parhta hai. URL encoding unsafe ASCII characters ko **% symbol** aur us ke baad **do hexadecimal digits** se replace karti hai.
 * **Single-Quote Aur Space Ki Misal:**
   Single-quote character **'** encode ho kar **%27** banta hai, jisay browsers single-quote ke tor par samajh saktay hain. URLs mein spaces nahi ho saktin aur space ko ya toh **+** (plus sign) ya **%20** se replace kiya jata hai.
#### Screenshot Ki Table (Aam Encodings)
 * space → %20
 * ! → %21
 * " → %22
 * # → %23
 * $ → %24
 * % → %25
 * & → %26
 * ' → %27
 * ( → %28
 * ) → %29
URL encoding/decoding ke liye online tools aur **Burp Suite** ka decoder/encoder istemal kiya ja sakta hai taake mukhtalif encodings ke darmiyan convert kiya ja sakay.
### 2. Usage Aur DOM (Document Object Model) Kya Hai?
 * **Aam Tags Ka Istemal:**
   <head> mein aam taur par woh elements hotay hain jo page par seedha print nahi hotay (jaise page title), jabke main page elements <body> ke neeche hotay hain. Doosray aham elements mein <style> (CSS code ke liye) aur <script> (page ke JS code ke liye) shamil hain.
 * **DOM Ki Tareef (W3C):**
   In mein se har element ko **DOM (Document Object Model)** kehte hain. **World Wide Web Consortium (W3C)** ke mutabiq DOM aik aisa platform- aur language-neutral interface hai jo programs aur scripts ko ijazat deta hai ke woh kisi document ke content, structure, aur style ko **dynamically** access aur update kar saken.
 * **DOM Standard Ke 3 Hissay:**
   * **Core DOM:** Tamam document types ke liye standard model.
   * **XML DOM:** XML documents ke liye standard model.
   * **HTML DOM:** HTML documents ke liye standard model.
 * **DOM Ka Istemal Aur Pentesting Mein Faida:**
   Tree view se hum DOMs ko document.head ya document.h1 waghera ke tor par refer kar saktay hain. HTML DOM structure ko samajhne se hamein pata chalta hai ke page par konsa element kahan hai, hum kisi khas element ka source code dekh kar potential issues dhoondh saktay hain, aur elements ko un ki **id**, **tag name**, ya **class name** se locate kar saktay hain. Yeh **XSS** jaisi front-end vulnerabilities ke waqt bhi kaam aata hai jab hum existing elements ko manipulate ya naye elements banatay hain.
### Pentester / Red Teamer Ke Lihaz Se Kaam Ki Baat
 * Jab kisi payload (jaise ', <, >, ya space) ko URL ya parameter mein bhejte hain, toh **URL encoding** (%27, %20, waghera) samajhna zaroori hota hai ke input kaise encode ya decode ho raha hai.
 * **DOM** ke zariye JavaScript page ke structure ko live badal sakti hai — is liye **XSS** aur client-side logic ki testing mein DOM aur document elements ko samajhna bohot kaam aata hai.
