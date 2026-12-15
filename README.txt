Logo post generatori
====================
Muallif: Toshmatov Muhammad, Toshkent viloyati Ohangaron shahar 5-maktab informatika o‘qituvchisi, AI mutaxassisi

Bu papkada bitta tayyor dars dasturi bor. U butunlay bepul, Claude hisobi ham,
internet ham kerak emas: hamma narsa (rasm, video, test, PDF) brauzerning o‘zida yasaladi.

PAPKADAGI FAYLLAR
  index.html            — dasturning o‘zi (shuni oching)
  manifest.webmanifest, sw.js, icon-*.png, apple-touch-icon.png
                        — telefonga ilova qilib o‘rnatish va internetsiz ishlash uchun
  README.txt            — shu yo‘riqnoma

1) ENG OSON: INTERNETSIZ KOMPYUTERDA
  1. ZIP faylni oching (o‘ng tugma → «Extract All» / «Hammasini chiqarish»).
  2. Papkadagi index.html ni Google Chrome yoki Microsoft Edge’da oching (ikki marta bosing).
  Hammasi shu. Internet kerak emas. Papkani fleshkaga yozib, sinfdagi istalgan kompyuterga olib borish mumkin.

2) BEPUL HAVOLA QILISH: NETLIFY DROP (kod yozish shart emas)
  1. Kompyuterda https://app.netlify.com/drop sahifasini oching.
  2. ZIP’dan chiqarilgan «logo-generator» papkasini sahifadagi katta maydonga sichqoncha bilan sudrab tashlang.
  3. Bir necha soniyada «...netlify.app» bilan tugaydigan havola paydo bo‘ladi.
  4. Hisobsiz yuklangan sayt vaqtinchalik parol bilan yopiq turadi. Uni saqlab qolish va hammaga ochish uchun
     o‘sha sahifada bepul ro‘yxatdan o‘ting (Google yoki email orqali) va saytni o‘zingizga biriktiring («Claim»).
     Agar sayt shundan keyin ham yopiq bo‘lsa, sayt sozlamalarida uni ochiq (public) qiling.
  5. Havolani o‘quvchilarga yuboring. Ular Claude hisobisiz ochadi.
  Yangilash: sayt sahifasidagi «Deploys» bo‘limiga yangi papkani yana sudrab tashlang.

3) BEPUL HAVOLA QILISH: GITHUB PAGES
  1. https://github.com saytida bepul hisob oching.
  2. «New repository» tugmasini bosing, nom bering (masalan, logo-generator), «Public» ni tanlang, «Create repository».
  3. «uploading an existing file» havolasini bosing va papka ICHIDAGI barcha fayllarni (index.html va boshqalar)
     sudrab tashlang, so‘ng «Commit changes».
  4. Settings → Pages → Branch: «main», papka: «/ (root)» → Save.
  5. 1–2 daqiqadan keyin havola tayyor bo‘ladi: https://FOYDALANUVCHI-NOMINGIZ.github.io/logo-generator/

TELEFONGA ILOVA QILIB O‘RNATISH (internetsiz ishlashi uchun)
  1. Havolani telefonda Chrome’da bir marta internet bilan oching.
  2. Menyu (⋮) → «Bosh ekranga qo‘shish» yoki «Ilovani o‘rnatish». iPhone’da: Safari → Ulashish → «Bosh ekranga qo‘shish».
  3. Endi belgisi bosh ekranda turadi va internet bo‘lmasa ham ochiladi.
  Eslatma: telefonda ZIP’dan to‘g‘ridan-to‘g‘ri ochish noqulay, telefon uchun havola (2 yoki 3-usul) qulayroq.

CLAUDE’DAGI SAHIFA HAQIDA
  Claude ilovasidagi sahifani «Share» (Ulashish) orqali ham ulashish mumkin, lekin uni ochish uchun Claude kerak bo‘lishi mumkin.
  Netlify yoki GitHub Pages havolasi esa hech qanday hisobsiz ochiladi.

ESLATMA
  • Eng yaxshi ishlaydi: yangi Chrome, Edge yoki Safari. Juda eski brauzerlarda ranglar oddiyroq ko‘rinishi mumkin.
  • Video yozib olish brauzerga bog‘liq: Chrome/Edge’da ishlaydi.
