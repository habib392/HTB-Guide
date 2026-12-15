### 1. ORDER BY (Results Ko Tarteeb Dena)
 * **Aasan Matlab:** ORDER BY se hum query ke nateeje ko kisi column ke mutabiq tarteeb (sort) dete hain. Default tarteeb ascending (ASC, chote se bara / A se Z) hoti hai, jabke ulta karne ke liye DESC (bare se chota / Z se A) likhte hain.
 * **Misaalein:**
   * SELECT * FROM logins ORDER BY password; — passwords ke mutabiq A se Z tarteeb deta hai.
   * SELECT * FROM logins ORDER BY password DESC; — Z se A tarteeb deta hai.
   * SELECT * FROM logins ORDER BY password DESC, id ASC; — pehle password ke mutabiq, aur agar passwords aik jaise hon to phir id ke mutabiq sort karta hai.
 * **Pentester Ke Liye Kaam:** UNION SQL injection mein columns ki taadad pata lagane ke liye ORDER BY 1--, ORDER BY 2-- bohat zyada istemal hota hai — jahan number barhane par error aaye, wahin columns ki limit pakri jaati hai.
### 2. LIMIT (Sirf Chund Records Nikaalna)
 * **Aasan Matlab:** Jab table mein bohat zyada records hon aur sirf kuch rows chahiye hon to LIMIT istemal hota hai.
 * **Misaalein:**
   * SELECT * FROM logins LIMIT 2; — shuru ke sirf 2 records dikhata hai.
   * SELECT * FROM logins LIMIT 1, 2; — yahan pehla number (1) **offset** hai (ginti 0 se shuru hoti hai, yani pehla record chhor kar doosre record se shuru karo) aur doosra number (2) batata hai ke kitne records dikhane hain.
 * **Pentester Ke Liye Kaam:** Jab kisi website par UNION ya error-based SQLi mein screen par aik waqt mein sirf **aik hi row** dikh rahi ho, to pentester LIMIT 0,1, LIMIT 1,1, LIMIT 2,1 laga kar aik-aik karke saaray users/passwords nikaalta hai.
### 3. WHERE Clause (Khaas Shart Ke Mutabiq Filter Karna)
 * **Aasan Matlab:** SELECT ke saath WHERE laga kar hum sirf wahi data filter kartay hain jo hamari shart poori kare.
 * **Misaalein:**
   * SELECT * FROM logins WHERE id > 1; — jin ki id 1 se bari hai sirf unhe dikhao.
   * SELECT * FROM logins where username = 'admin'; — sirf admin ka record dikhao.
 * **Quotes Ka Rule:** String (text) aur date values ko single quotes (') ya double quotes (") mein likhna zaroori hai, jabke numbers ko seedha baghair quotes ke likh saktay hain.
 * **Pentester Ke Liye Kaam:** Web login aur search forms ke peeche zyada tar WHERE clause hi chal raha hota hai (jaise WHERE username = '$input'), jisay tum ' OR 1=1-- se break kartay ho.
### 4. LIKE Clause (Pattern Matching / Adhoora Naam Dhoondhna)
 * **Aasan Matlab:** Jab poora lafz yaad na ho aur milta-julta pattern dhoondhna ho to LIKE istemal hota hai.
 * **Do Wildcards:**
   * **% (Percent):** Zero ya jitne bhi characters hon, sab ko match karta hai. Maslan SELECT * FROM logins WHERE username LIKE 'admin%'; se admin aur administrator dono aa gaye.
   * **_ (Underscore):** Sirf **aik single character** ki jagah leta hai. Maslan SELECT * FROM logins WHERE username like '___'; (teen underscores) ne sirf teen harfon wala naam tom nikaala.
 * **Pentester Ke Liye Kaam:** Search bars aksar LIKE '%input%' use karti hain, aur Blind SQLi mein characters guess karne ke liye bhi LIKE kaam aata hai.
