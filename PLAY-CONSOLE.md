# Popeye Doku — Google Play Console

## Uygulama bilgileri
| Alan | Değer |
|---|---|
| Paket adı | `com.jawk.popeyedoku` (ilk AAB yüklenince değiştirilemez) |
| Varsayılan dil | İngilizce (en-US) |
| Uygulama mı oyun mu | Oyun |
| Kategori | Bulmaca (Puzzle) |
| Ücret | Ücretsiz |
| Reklam içeriyor | Evet (AdMob: banner, geçiş, ödüllü) |
| Uygulama içi satın alma | Yok |
| Gizlilik politikası | https://cemrebaou.github.io/privacy.html |
| Hedef kitle | 13 yaş ve üstü (reklamlı olduğu için çocuk / Aileler programına girmez) |
| İçerik derecelendirmesi | Şiddet, korku, kumar, kullanıcı etkileşimi yok → "Herkes / PEGI 3" |

## Veri güvenliği formu
- Oyun kendisi veri toplamaz; ilerleme yalnızca cihazda (localStorage) saklanır. Hesap yok.
- AdMob SDK: **Cihaz veya diğer kimlikler** (reklam kimliği) ve **Uygulama etkinliği / Uygulama etkileşimleri**, **Teşhis (kilitlenme günlükleri)** toplar.
  Amaç: Reklam veya pazarlama, Analiz, Sahtekârlık önleme. Paylaşım: Evet (Google, reklam için).
- Aktarım sırasında şifrelenir: Evet. Veri silme isteği: kullanıcı reklam kimliğini cihaz ayarlarından sıfırlayabilir.
- "Reklam kimliği" beyanı: Evet, AdMob kullanıyor (`com.google.android.gms.permission.AD_ID`).

## Mağaza görselleri (`play-assets/`, hepsi `popeye-doku-play-assets.zip` içinde)
- Uygulama simgesi: `icon-512x512.png` (512×512)
- Öne çıkan görsel: `banner-1024x500.png` (1024×500)
- Telefon ekran görüntüleri: `screen-01` … `screen-08` (1080×1920)

## Mağaza metinleri
Sınırlar: ad en çok 30, kısa açıklama en çok 80, tam açıklama en çok 4000 karakter.
⚠ "Popeye" adı ve karakteri başka bir şirketin tescilli markasıdır; Google bu adla yayını reddedebilir.

### tr-TR — Türkçe
**Uygulama adı:** Popeye Doku: Mantık Bulmacası
**Kısa açıklama:** Her satır, sütun ve renkte 1 Popeye! Tahminsiz çözülen sonsuz mantık bulmacası.
**Tam açıklama:**
```
Popeye lombozlardan başını çıkardı, ama nerede saklandığını bulmak sana kalmış!

★ KURALLAR ÇOK BASİT
• Her satırda ve her sütunda 1 Popeye var.
• Her renkli bölgede 1 Popeye var.
• Popeye'lar birbirine değmez, çaprazdan bile.

★ NASIL OYNANIR
Tek dokunuş: "burada yok" işareti koy ya da kaldır.
Çift dokunuş: kareyi aç. Popeye çıkarsa harika; çıkmazsa bir can gider.

★ HER BÖLÜM TEK ÇÖZÜMLÜ
Bölümler senin için üretilir, hepsinin tek bir çözümü vardır ve tahmin etmeden, sadece mantıkla çözülür. 4×4'ten 8×8'e kadar büyüyen tablolar, arada zor bölümler ve nefes bölümleri.

★ YARDIMCILAR
Ampul olamayacak kareleri işaretler, büyüteç bir Popeye'ı gösterir. Takıldığında kullan!

★ ÖZELLİKLER
• Rehberli öğretici bölüm
• Zekâ puanı: oynadıkça bölümler sana göre ayarlanır
• Kutlama ve neşeli sesler
• 11 dil
• İnternetsiz oynanır
• Ücretsiz; isteğe bağlı ödüllü reklamlarla can ve yardım kazan
```

### en-US — English
**App name:** Popeye Doku: Logic Puzzle
**Short description:** One Popeye in every row, column and color! Endless logic puzzles, no guessing.
**Full description:**
```
Popeye is peeking out of the portholes, but finding where he hides is up to you!

★ SIMPLE RULES
• Exactly 1 Popeye in every row and every column.
• Exactly 1 Popeye in every colored region.
• Popeyes never touch, not even diagonally.

★ HOW TO PLAY
Single tap: place or remove a "not here" mark.
Double tap: open a square. Find Popeye and cheer; miss and you lose a life.

★ EVERY LEVEL HAS ONE SOLUTION
Levels are generated for you, each with exactly one solution that you can reach by pure logic, no guessing. Boards grow from 4×4 to 8×8, with hard levels and breather levels along the way.

★ HELPERS
The light bulb marks squares that can't hold Popeye, the magnifier reveals one. Use them when you're stuck!

★ FEATURES
• Guided tutorial
• IQ score: levels adapt to how you play
• Celebrations and cheerful sounds
• 11 languages
• Play offline
• Free; optional rewarded ads give extra lives and hints
```

### zh-CN — 中文
**应用名称:** Popeye Doku：逻辑谜题
**简短说明:** 每行、每列、每种颜色各有1个大力水手！无需猜测的无尽逻辑谜题。
**完整说明:**
```
大力水手从舷窗里探出头来，找到他藏在哪里就看你的了！

★ 规则简单
• 每一行和每一列都恰好有 1 个大力水手。
• 每个颜色区域恰好有 1 个大力水手。
• 大力水手互不相邻，斜向也不行。

★ 玩法
单击：放置或移除"这里没有"标记。
双击：打开方格。找到大力水手就欢呼；猜错会失去一条命。

★ 每关只有一个解
关卡为你自动生成，每关都只有唯一解，只靠逻辑就能解开，无需猜测。棋盘从 4×4 逐渐扩大到 8×8，途中还有困难关卡和休息关卡。

★ 帮手
灯泡会标记不可能有大力水手的方格，放大镜会揭示一个大力水手。卡住时就用吧！

★ 特色
• 引导式教程
• 智力分数：关卡会随你的表现调整
• 庆祝动画和欢快音效
• 11 种语言
• 无需联网
• 免费；可选的奖励广告可获得额外生命和提示
```

### hi-IN — हिन्दी
**ऐप का नाम:** Popeye Doku: लॉजिक पहेली
**छोटा विवरण:** हर पंक्ति, स्तंभ और रंग में 1 पॉपआई! बिना अंदाज़े वाली अनगिनत लॉजिक पहेलियाँ।
**पूरा विवरण:**
```
पॉपआई खिड़कियों से झाँक रहा है, पर वह कहाँ छिपा है यह ढूँढना तुम्हारा काम है!

★ आसान नियम
• हर पंक्ति और हर स्तंभ में ठीक 1 पॉपआई।
• हर रंगीन हिस्से में ठीक 1 पॉपआई।
• पॉपआई एक-दूसरे को नहीं छूते, तिरछे भी नहीं।

★ कैसे खेलें
एक टैप: "यहाँ नहीं" निशान लगाओ या हटाओ।
डबल टैप: खाना खोलो। पॉपआई मिला तो वाह; नहीं मिला तो एक जान जाएगी।

★ हर स्तर का एक ही हल
स्तर तुम्हारे लिए बनाए जाते हैं, हर एक का सिर्फ़ एक हल है जो बिना अंदाज़े, केवल तर्क से मिलता है। बोर्ड 4×4 से 8×8 तक बढ़ते हैं, बीच में कठिन और आराम वाले स्तर भी आते हैं।

★ मददगार
बल्ब उन खानों को चिह्नित करता है जहाँ पॉपआई नहीं हो सकता, आवर्धक लेंस एक पॉपआई दिखाता है। अटको तो इस्तेमाल करो!

★ खूबियाँ
• गाइड वाला ट्यूटोरियल
• IQ स्कोर: तुम्हारे खेल के हिसाब से स्तर बदलते हैं
• जश्न और मज़ेदार आवाज़ें
• 11 भाषाएँ
• बिना इंटरनेट खेलो
• मुफ़्त; वैकल्पिक इनाम वाले विज्ञापनों से अतिरिक्त जान और मदद पाओ
```

### es-ES — Español
**Nombre de la app:** Popeye Doku: Puzle Lógico
**Descripción breve:** ¡Un Popeye por fila, columna y color! Puzles lógicos infinitos, sin adivinar.
**Descripción completa:**
```
Popeye se asoma por los ojos de buey, ¡pero encontrar dónde se esconde depende de ti!

★ REGLAS SENCILLAS
• Exactamente 1 Popeye en cada fila y en cada columna.
• Exactamente 1 Popeye en cada región de color.
• Los Popeyes nunca se tocan, ni siquiera en diagonal.

★ CÓMO SE JUEGA
Un toque: pon o quita la marca de "aquí no".
Doble toque: abre una casilla. Si encuentras a Popeye, ¡genial!; si fallas, pierdes una vida.

★ CADA NIVEL TIENE UNA SOLUCIÓN
Los niveles se generan para ti, cada uno con una única solución a la que llegas solo con lógica, sin adivinar. Tableros de 4×4 hasta 8×8, con niveles difíciles y niveles de respiro por el camino.

★ AYUDAS
La bombilla marca casillas donde no puede haber Popeye y la lupa revela uno. ¡Úsalas cuando te atasques!

★ CARACTERÍSTICAS
• Tutorial guiado
• Puntuación de inteligencia: los niveles se adaptan a tu forma de jugar
• Celebraciones y sonidos alegres
• 11 idiomas
• Juega sin conexión
• Gratis; anuncios con recompensa opcionales para conseguir vidas y pistas
```

### fr-FR — Français
**Nom de l'appli :** Popeye Doku : Puzzle Logique
**Description courte :** Un Popeye par ligne, colonne et couleur ! Puzzles logiques infinis, sans hasard.
**Description complète :**
```
Popeye pointe le nez par les hublots, mais c'est à toi de trouver où il se cache !

★ DES RÈGLES SIMPLES
• Exactement 1 Popeye dans chaque ligne et chaque colonne.
• Exactement 1 Popeye dans chaque zone de couleur.
• Les Popeyes ne se touchent jamais, même en diagonale.

★ COMMENT JOUER
Un appui : pose ou retire une marque « pas ici ».
Double appui : ouvre une case. Popeye trouvé, bravo ; raté, tu perds une vie.

★ UNE SEULE SOLUTION PAR NIVEAU
Les niveaux sont générés pour toi, chacun avec une solution unique que tu trouves par la seule logique, sans deviner. Des grilles de 4×4 à 8×8, avec des niveaux difficiles et des niveaux pour souffler.

★ DES AIDES
L'ampoule marque les cases où Popeye ne peut pas être, la loupe en révèle un. Utilise-les quand tu bloques !

★ POINTS FORTS
• Tutoriel guidé
• Score de QI : les niveaux s'adaptent à ta façon de jouer
• Célébrations et sons joyeux
• 11 langues
• Jouable hors ligne
• Gratuit ; des pubs récompensées facultatives donnent des vies et des indices
```

### ar — العربية
**اسم التطبيق:** Popeye Doku: لغز منطقي
**الوصف المختصر:** باباي واحد في كل صف وعمود ولون! ألغاز منطقية لا تنتهي، بلا تخمين.
**الوصف الكامل:**
```
باباي يطل من نوافذ السفينة، لكن العثور على مكان اختبائه مهمتك أنت!

★ قواعد بسيطة
• باباي واحد بالضبط في كل صف وكل عمود.
• باباي واحد بالضبط في كل منطقة ملونة.
• لا يتلامس باباي مع آخر أبدًا، ولا حتى قطريًا.

★ طريقة اللعب
لمسة واحدة: ضع علامة "ليس هنا" أو أزلها.
لمستان: افتح المربع. إن وجدت باباي فرائع، وإن أخطأت تخسر حياة.

★ لكل مرحلة حل واحد
تُصنع المراحل لك، ولكل منها حل وحيد تصل إليه بالمنطق فقط دون تخمين. ألواح تكبر من 4×4 حتى 8×8، مع مراحل صعبة ومراحل للاستراحة.

★ أدوات مساعدة
المصباح يعلّم المربعات التي لا يمكن أن يكون فيها باباي، والعدسة المكبرة تكشف واحدًا. استخدمها عندما تتعثر!

★ المزايا
• درس تعليمي موجّه
• نقاط الذكاء: المراحل تتكيف مع طريقة لعبك
• احتفالات وأصوات مبهجة
• 11 لغة
• العب دون إنترنت
• مجاني؛ إعلانات اختيارية بمكافأة تمنحك أرواحًا وتلميحات إضافية
```

### bn-BD — বাংলা
**অ্যাপের নাম:** Popeye Doku: যুক্তির ধাঁধা
**সংক্ষিপ্ত বিবরণ:** প্রতি সারি, কলাম ও রঙে ১টি পপআই! অনুমান ছাড়া অফুরন্ত যুক্তির ধাঁধা।
**পূর্ণ বিবরণ:**
```
পপআই জাহাজের গোল জানালা দিয়ে উঁকি দিচ্ছে, কিন্তু সে কোথায় লুকিয়ে আছে তা খুঁজে বের করা তোমার কাজ!

★ সহজ নিয়ম
• প্রতিটি সারি ও কলামে ঠিক ১টি পপআই।
• প্রতিটি রঙিন অংশে ঠিক ১টি পপআই।
• পপআইরা একে অপরকে ছোঁয় না, কোনাকুনিও না।

★ কীভাবে খেলবে
এক ট্যাপ: "এখানে নেই" চিহ্ন দাও বা সরাও।
ডাবল ট্যাপ: ঘর খোলো। পপআই পেলে দারুণ; না পেলে একটি জীবন যাবে।

★ প্রতিটি লেভেলের একটিই সমাধান
লেভেলগুলো তোমার জন্য তৈরি হয়, প্রতিটির একটিই সমাধান যা অনুমান ছাড়া শুধু যুক্তি দিয়ে পাওয়া যায়। বোর্ড ৪×৪ থেকে ৮×৮ পর্যন্ত বড় হয়, মাঝে কঠিন ও বিশ্রামের লেভেলও আছে।

★ সাহায্যকারী
বাল্ব সেই ঘরগুলো চিহ্নিত করে যেখানে পপআই থাকতে পারে না, আতশ কাচ একটি পপআই দেখায়। আটকে গেলে ব্যবহার করো!

★ বৈশিষ্ট্য
• পথ দেখানো টিউটোরিয়াল
• বুদ্ধির স্কোর: তোমার খেলা অনুযায়ী লেভেল বদলায়
• উৎসব আর আনন্দের শব্দ
• ১১টি ভাষা
• ইন্টারনেট ছাড়াই খেলো
• ফ্রি; ঐচ্ছিক পুরস্কারের বিজ্ঞাপনে বাড়তি জীবন ও সাহায্য পাও
```

### pt-BR — Português
**Nome do app:** Popeye Doku: Quebra-Cabeça
**Descrição curta:** Um Popeye por linha, coluna e cor! Quebra-cabeças lógicos sem fim e sem chute.
**Descrição completa:**
```
Popeye está espiando pelas escotilhas, mas descobrir onde ele se esconde é com você!

★ REGRAS SIMPLES
• Exatamente 1 Popeye em cada linha e em cada coluna.
• Exatamente 1 Popeye em cada região colorida.
• Os Popeyes nunca se tocam, nem na diagonal.

★ COMO JOGAR
Um toque: coloque ou tire a marca de "aqui não".
Dois toques: abra a casa. Achou o Popeye, ótimo; errou, perde uma vida.

★ CADA FASE TEM UMA SOLUÇÃO
As fases são geradas para você, cada uma com uma única solução que se alcança só com lógica, sem chutar. Tabuleiros de 4×4 até 8×8, com fases difíceis e fases para respirar no caminho.

★ AJUDANTES
A lâmpada marca as casas onde o Popeye não pode estar e a lupa revela um. Use quando travar!

★ RECURSOS
• Tutorial guiado
• Pontuação de QI: as fases se adaptam ao seu jeito de jogar
• Comemorações e sons alegres
• 11 idiomas
• Jogue sem internet
• Grátis; anúncios premiados opcionais dão vidas e dicas extras
```

### ru-RU — Русский
**Название:** Popeye Doku: Логика
**Краткое описание:** По одному Попаю в ряду, столбце и цвете! Бесконечные головоломки без угадывания.
**Полное описание:**
```
Попай выглядывает из иллюминаторов, но найти, где он прячется, — твоя задача!

★ ПРОСТЫЕ ПРАВИЛА
• Ровно 1 Попай в каждом ряду и каждом столбце.
• Ровно 1 Попай в каждой цветной области.
• Попаи никогда не касаются друг друга, даже по диагонали.

★ КАК ИГРАТЬ
Одно касание: поставь или убери отметку «здесь нет».
Двойное касание: открой клетку. Нашёл Попая — отлично; ошибся — теряешь жизнь.

★ У КАЖДОГО УРОВНЯ ОДНО РЕШЕНИЕ
Уровни создаются для тебя, у каждого ровно одно решение, к которому ведёт только логика, без угадывания. Поля растут от 4×4 до 8×8, по пути встречаются сложные уровни и уровни для передышки.

★ ПОМОЩНИКИ
Лампочка отмечает клетки, где Попая быть не может, а лупа показывает одного. Используй, если застрял!

★ ОСОБЕННОСТИ
• Обучение с подсказками
• Показатель IQ: уровни подстраиваются под твою игру
• Праздничные анимации и весёлые звуки
• 11 языков
• Игра без интернета
• Бесплатно; необязательная реклама с наградой даёт жизни и подсказки
```

### ur — اردو
**ایپ کا نام:** Popeye Doku: منطقی پہیلی
**مختصر تفصیل:** ہر قطار، کالم اور رنگ میں 1 پاپ آئی! بغیر اندازے کی نہ ختم ہونے والی پہیلیاں۔
**مکمل تفصیل:**
```
پاپ آئی جہاز کی گول کھڑکیوں سے جھانک رہا ہے، مگر وہ کہاں چھپا ہے یہ ڈھونڈنا تمہارا کام ہے!

★ آسان اصول
• ہر قطار اور ہر کالم میں ٹھیک 1 پاپ آئی۔
• ہر رنگین حصے میں ٹھیک 1 پاپ آئی۔
• پاپ آئی ایک دوسرے کو نہیں چھوتے، ترچھے بھی نہیں۔

★ کیسے کھیلیں
ایک ٹیپ: "یہاں نہیں" کا نشان لگاؤ یا ہٹاؤ۔
ڈبل ٹیپ: خانہ کھولو۔ پاپ آئی ملا تو زبردست؛ نہ ملا تو ایک جان جائے گی۔

★ ہر مرحلے کا ایک ہی حل
مرحلے تمہارے لیے بنائے جاتے ہیں، ہر ایک کا صرف ایک حل ہے جو اندازے کے بغیر صرف منطق سے ملتا ہے۔ بورڈ 4×4 سے 8×8 تک بڑھتے ہیں، راستے میں مشکل اور آرام والے مرحلے بھی آتے ہیں۔

★ مددگار
بلب ان خانوں پر نشان لگاتا ہے جہاں پاپ آئی نہیں ہو سکتا، محدب عدسہ ایک پاپ آئی دکھاتا ہے۔ اٹکو تو استعمال کرو!

★ خوبیاں
• رہنمائی والا سبق
• ذہانت کا اسکور: مرحلے تمہارے کھیل کے مطابق بدلتے ہیں
• جشن اور خوشگوار آوازیں
• 11 زبانیں
• انٹرنیٹ کے بغیر کھیلو
• مفت؛ اختیاری انعامی اشتہارات سے اضافی جانیں اور مدد پاؤ
```
