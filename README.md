# استوديو قوة كلمات المرور وفحص التسريب | Password Strength & Breach Check Studio

![Live Demo](https://img.shields.io/badge/Live-Demo-2ee59d) ![Field](https://img.shields.io/badge/Defensive-Cybersecurity-7c6cff) ![Bilingual](https://img.shields.io/badge/AR%20RTL%20%7C%20EN%20LTR-38e1c6)

**المبرمج مرتضى · Programmer Mortada** — مشروع أمن سيبراني دفاعي حقيقي من برنامج 10 مشاريع يومياً.

## المعاينة الحية | Live Preview
https://murtaza-omr.github.io/password-strength-breach-studio/

## الفكرة | Idea
أدوات فحص قوة كلمات المرور وفحص التسريب (مثل Have I Been Pwned ومديري كلمات المرور) منتشرة في أمريكا وأوروبا ونادرة بالعربية. هذا الاستوديو يجمعها بلوحة تحكم حقيقية ومساعد صابونة AI 🔴، وكل التحليل محلي على جهاز المستخدم.

Password strength and breach-check tools (like Have I Been Pwned and password managers) are common in the US/Europe and rare in Arabic. This studio combines them with a real dashboard and the Sabouna AI assistant 🔴, with all analysis local on the user's device.

## الميزات الحقيقية | Real Features
- **محلّل محلي بالكامل**: إنتروبيا خام وفعلية (بت)، كشف كلمات شائعة وقاموسية (مع فك leet)، تسلسلات، تكرار، أنماط مكررة، مشيات لوحة مفاتيح، تواريخ/سنوات، معلومات شخصية، وبنية متوقعة — كل خصم معلن بالبت.
- **فحص تسريب حي آمن**: Have I Been Pwned بنموذج k-anonymity — يُرسل أول 5 أحرف فقط من بصمة SHA-1، وكلمة المرور لا تغادر الجهاز أبداً.
- **زمن كسر محسوب** بأربع سرعات هجوم معلنة (متصل مقيّد/غير مقيّد، هاش بطيء bcrypt، هاش سريع GPU).
- **فاحص سياسات**: NIST SP 800-63B، مؤسسية صارمة، أو مخصّصة بقواعد قابلة للضبط.
- **مولّد عبارات/كلمات مرور** بعشوائية تشفيرية (crypto.getRandomValues مع رفض التحيّز) وإنتروبيا دقيقة من قائمة 1265 كلمة مضمّنة أو حجم الأبجدية.
- لوحة تحكم بارزة بـ8 مؤشرات حقيقية، رسوم زمن كسر وتركيبة أحرف متحركة، سجل جلسة (أرقام فقط، بلا كلمات مرور)، تصدير JSON/CSV، ثنائي اللغة عربي RTL/إنجليزي LTR، ومساعد صابونة AI يجيب محلياً عن المشروع وبياناتك الحية.

- **Fully local analyzer**: raw/effective entropy (bits), common & dictionary words (with leet decoding), sequences, repeats, repeated patterns, keyboard walks, dates/years, personal info, predictable structure — every penalty declared in bits.
- **Safe live breach check**: Have I Been Pwned k-anonymity — only the first 5 SHA-1 characters are sent; the password never leaves the device.
- **Computed crack times** at four declared attack speeds (throttled/unthrottled online, slow bcrypt hash, fast GPU hash).
- **Policy checker**: NIST SP 800-63B, strict corporate, or custom rules.
- **Passphrase/password generator** with cryptographic randomness (crypto.getRandomValues with rejection sampling) and exact entropy from an embedded 1,265-word list or alphabet size.
- Prominent dashboard with 8 real indicators, animated crack-time and composition charts, session history (numbers only, never passwords), JSON/CSV export, bilingual Arabic RTL / English LTR, and the Sabouna AI assistant answering locally about the project and your live data.

## طريقة الاستخدام | How to Use
1. اكتب كلمة مرور للتجربة في المحلّل وشاهد لوحة التحكم والدرجة والنتائج تتحرك فوراً.
2. أضف معلومة شخصية (اسمك/سنة ميلادك) لترى إن كانت كلمتك تحتويها — كل شيء محلي.
3. اضغط «فحص التسريب الحي» لمعرفة إن ظهرت كلمتك في تسريبات حقيقية، دون إرسالها أبداً.
4. قارن كلمتك بسياسة NIST أو سياسة مؤسستك في فاحص السياسات.
5. ولّد عبارة مرور من 5 كلمات أو أكثر، انسخها إلى مدير كلمات مرور، وفعّل التحقق بخطوتين (2FA) دائماً.

1. Type a test password in the analyzer and watch the dashboard, score and findings move instantly.
2. Add personal info (your name/birth year) to see if your password contains it — everything stays local.
3. Press the live breach check to learn whether your password appeared in real breaches, without ever sending it.
4. Compare your password against the NIST policy or your organization's policy in the policy checker.
5. Generate a passphrase of 5+ words, save it in a password manager, and always enable two-factor authentication (2FA).

## صدق المنهج | Honest Method
درجة القوة نموذج شفاف (إنتروبيا ناقص خصومات أنماط معلنة) وليست قياساً مخبرياً؛ زمن الكسر يعتمد على سرعات هجوم معلنة؛ فحص التسريب حقيقي من قاعدة Have I Been Pwned الحية. لا تُخزَّن كلمات المرور ولا تُرسَل أبداً، والتقارير المصدّرة لا تحتويها.

The strength score is a transparent model (entropy minus declared pattern penalties), not a lab measurement; crack times use declared attack speeds; the breach check is real, from the live Have I Been Pwned database. Passwords are never stored or sent, and exported reports never contain them.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى · Programmer Mortada**

#أمن_سيبراني #كلمات_المرور #صابونة_AI #مشاريع_يومية #المبرمج_مرتضى #Cybersecurity #PasswordSecurity #SabounaAI #DailyProjects #ProgrammerMortada
