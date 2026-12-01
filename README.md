# Rozgar Mobile — Daily Update Guide (Roman Urdu)
Site: Rozgar Mobile — Jobs + Mobile Prices, Pakistan + Gulf + UK/USA/Australia. Live: Netlify (rozgar-mobile-pk).
## Roz update kaise karein (5-10 minute, roz subah)
1. `data.js` kholo — SIRF is file ko badlo.
2. JOBS: naya job add karo (title, org, country PK/SA/AE/QA/GB/US/AU, place, edu, last, link, note). Purani last date guzar jaye to job hata do. Last date SIRF official ad (fpsc.gov.pk, ppsc.gop.pk, almarai.com, gov.uk) se lo.
3. MOBILES: price PKR mein update karo. Sources roz check karo: Mobzilo.com, MobilePakistan.pk, UrduPoint mobile section, WhatMobile. Shop price 2-3 hazar alag ho sakta hai — "approx" likha hai.
4. RATES: 1 USD = kitne PKR hai, wohi update karo. AED = USD*3.67 approx, SAR = USD*3.75 approx — ya market rate se likho. GBP approx hai.
5. UPDATED_ON ki date badlo (aaj ki date).
6. Phir Netlify Drop par dobara upload karo (same project) — 2 minute mein live ho jayega. Ya git/netlify CLI se deploy karo.
7. Check karo: home page kholo, country selector badlo (Pakistan/UAE/Saudi/UK/USA/Qatar), price badalni chahiye; search box se job/mobile dhoondo.
## Localization kaise kaam karta hai
- Country selector (localStorage mein save hota hai) + Auto-detect button: pehle timezone se andaza, phir free ipapi.co/json se country. API fail ho to timezone, uske baad Pakistan default.
- Language toggle: Urdu+English (Pakistan default) / English (baaki default English, user badal sakta hai).
- Currency: PKR base price se convert hota hai — USD 276, AED 75.28, SAR 73.7, QAR 75.8, GBP ~365 (23 Nov 2026, approx). Jahan asli AED/USD price mili (jaise Galaxy A07 AED 419, $90), wohi dikhayi gayi hai, baaki convert hain.
## Google / pre-launch (1 Dec 2026 — sab tayyar, deploy 3 Dec ko)
- Sitemap: `sitemap.xml` (10 pages, lastmod ke saath). Robots: `robots.txt` (Allow all + sitemap).
- Privacy: `privacy.html`, Terms: `terms.html` — dono footer mein linked hain.
- Cookie banner: har page par (Accept/Decline, localStorage `rm_cookie`).
- Favicon: `favicon.ico` + `favicon.png` (RM, green). Social preview: `og-image.jpg` (1200x630) + OG/Twitter tags har page par.
- 404 page: `404.html` (Netlify khud serve karta hai).
- Force HTTPS + security headers: `netlify.toml` mein.
- Analytics: GA4 gtag snippet har page par hai, lekin Measurement ID abhi placeholder hai (`G-XXXXXXXXXX`). **Asli ID analytics.google.com se GA4 property bana kar replace karna hai** — har page mein wohi string dhoond kar badlo.
- Search Console verification: har page ke `<head>` mein comment hai — wahan apna `<meta name="google-site-verification" ...>` tag paste karo, phir Search Console mein sitemap submit karo: `https://vetdrsaif-lang.github.io/rozgar-mobile-pk/sitemap.xml`.
- Images compress ki gayi hain (max 400px, ~60% chhoti). data.js mein koi job/price tabdeeli nahi.
- **Deploy: Netlify credits 3 Dec 2026 tak khatam hain.** 3 Dec ko poora `jobs-mobile-site/` folder Netlify Drop par dobara upload karo (same rozgar-mobile-pk project — naya site mat banao).
## Kya NAHI karna
- AdSense apply mat karo jab tak traffic na ho (pehle 20-30 articles + traffic chahiye).
- Google Search Console: Dr Saif ke Google account se karna hai, bina uske mat karo.
- Koi fake job/price mat likho, kisi se job ke liye paisa mat lo/mango.
