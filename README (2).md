# صعود — لعبة المضاعف (نقاط فقط)

نسخة تجريبية من لعبة المضاعف (crash) بالعربي، مبنية للجوال: الطيارة تطير والمضاعف يطلع، وسحب قبل ما تختفي.

- **نقاط وهمية فقط.** ماكو إيداع، ماكو سحب، وماكو أي طريق للدفع أو استلام فلوس.
- اللاعبين اللي يظهرون بالجولة محاكاة، مو ناس حقيقيين داخلين.
- **الرياضيات حقيقية وقابلة للتحقق:** كل جولة سيرفر سيد جديد، هاشه (SHA-512) ينشر قبل الجولة وينكشف بعدها. النتيجة = `floor((1 − edge) / (1 − u) × 100) / 100` حيث `u` من أول ١٣ رقم من `SHA-512(serverSeed : clientSeed : nonce)`. الحافة الافتراضية ٣٪ (RTP ٩٧٪)، فاحتمال الوصول لمضاعف m يساوي تقريباً `RTP ÷ m`.
- صفحة «شفافية» داخل اللعبة تعيد حساب أي جولة مكشوفة وتقارنها بالنتيجة الفعلية.
- الرصيد والجولات ينحفظون بمتصفح الجهاز فقط.

اللعبة: https://mellad-anesthesia.github.io/saood-game/

---

Points-only demo of a crash multiplier game, Arabic UI, mobile first. No deposits, no withdrawals, no real money. Simulated other players. Provably fair: SHA-512 commit of a fresh server seed per round, revealed after the round, with a built-in verifier and a configurable house edge (default 3%, 97% RTP).
