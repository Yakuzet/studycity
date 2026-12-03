# StudyCity (Ders Şehri)

A gamified study app for Android: daily goals, streaks, a Pomodoro-style timer, a focus check system, a store and a village-building strategy game that only grows while you study. Available in 7 languages (Türkçe, English, Deutsch, Français, Русский, 日本語, 简体中文). Works in portrait and landscape and adapts to phones, foldables (e.g. Galaxy Z Fold), tablets and small PC windows (Phone Link).

> I had already written this app before, and I revised it with the help of AI.

**[🇹🇷 Türkçe açıklama aşağıda](#türkçe)**

<p align="center">
  <img src="images/today.jpg" width="180" alt="Today">
  <img src="images/focus.jpg" width="180" alt="Focus timer">
  <img src="images/plan.jpg" width="180" alt="Plan and goals">
  <img src="images/village.jpg" width="180" alt="Village welcome">
  <img src="images/store.jpg" width="180" alt="Store">
</p>
<p align="center">
  <img src="images/village-3d.jpg" width="760" alt="The 3D village">
</p>

## Download

The latest APK is on the [Releases](../../releases) page. The app is getting ready for Google Play; this page will link to it once it is there.

**When updating:** install the new APK over the old app, don't uninstall it first. Uninstalling also deletes your goals, streaks and coins.

The source code is no longer published here. This repository only holds the description, screenshots and the latest APK.

## Features

- **Five tabs:** Today, Focus, Plan, Village and Store.
- **Timer (Focus):** set work length, break length and number of rounds (presets 25/5 ×4, 50/10 ×3, …), plus an optional long break every N rounds. Today's progress and focus percentage sit right under the timer, and the estimated end time is shown once you start. In the last 10 seconds of a phase it ticks, beeps in the last 3 seconds, then switches after your chosen delay.
  - Adding minutes during a round counts as extra time and pays double; ending a round early costs coins.
  - Runs on alarms, so it keeps working while the app is closed; the notification shows a countdown with Pause / Resume / Stop.
- **Goals:** daily study minutes (🔥 the most rewarding streak), extra goals (pages, questions, topics, custom) with their own streaks, and deadline goals ("400 pages by 20 December") that show the daily pace and whether you are ahead or behind.
- **Study windows:** e.g. weekdays 17:00–19:00, with start, nudge and ending reminders and their own streaks.
- **Focus check:** optional beeps and "Are you focused?" questions during work rounds; answers become a focus percentage per session, day and overall.
- **Two currencies:** Study Coins come only from studying; village Gold comes from the village (mines, battles, chests) and never turns into Study Coins. The economy was tuned with a one-year simulation of five kinds of students.
- **Store:** timer styles (rings, clocks, animated scenes), sports mini-game timers, colour themes, photo backgrounds and streak freezes.
- **Village game:** opens after your first hour-long study session.
  - The Village tab greets you with the village elder or, later, the Commander, who sums up loot, battles and raids since your last visit. "Enter the village" opens a full-screen landscape game.
  - The village is locked while a study round runs. During breaks everything costs 5% less, outside a session 5% more.
  - Every construction and upgrade costs gold **and study minutes**: builders only work while you study.
  - Defenses, traps, walls, an academy for research, a hero altar, a spell forge, gold mines, vaults and decorations.
  - Real-time 3D battles: tap to drop one troop, press and drag to drop a line, two fingers to rotate and zoom.
  - Raids, a weekly boss, chests, quests and leagues.
- **Sound & music:** sound effects, lo-fi, piano, rain and forest study music, village and battle music.
- **Safe saves:** atomic writes, hourly backups and an automatic backup file in `Downloads/StudyCity/` (Android 10+) that survives uninstalling; export/import in Settings.

## Credits

All of these are free to use; credit is given with thanks.

- **3D models, 2D sprites and sound effects:** [Kenney](https://kenney.nl) (Castle Kit, Fantasy Town Kit, Nature Kit, Tower Defense Kit, Blocky Characters, Medieval RTS, RPG Audio, Impact Sounds, Interface Sounds, Sci-Fi Sounds), CC0.
- **Music (CC0 / public domain):** cynicmusic ([pixelsphere.org](http://pixelsphere.org)) – *Town Theme RPG*, *Battle Theme A*; Holizna – *2 Hour Delay* (Lo-Fi and Chill); Kimiko Ishizaka – Bach, *Goldberg Variations*, Aria (The Open Goldberg Variations); Kresiek The Furry – *AMB Rain Loop 2*; Evillan – forest evening recording (Wikimedia Commons). Jingles, interface cues and brown noise were generated for the app.
- **Interface icons:** Material Icons (Apache 2.0).
- **Background photos:** [Unsplash](https://unsplash.com) (via [Lorem Picsum](https://picsum.photos)), [Unsplash License](https://unsplash.com/license); colours enhanced for the app.

| Background | Photographer | Photo |
|---|---|---|
| Kuzey Işıkları (Aurora) | Nelly Volkovich | [unsplash.com/photos/ZSMgNjYrHRM](https://unsplash.com/photos/ZSMgNjYrHRM) |
| Yıldız İzleri (Star trails) | ahmadreza sajadi | [unsplash.com/photos/55xd_uiUYEE](https://unsplash.com/photos/55xd_uiUYEE) |
| Bulutların Üstü (Above the clouds) | Joshua Earle | [unsplash.com/photos/Dwheufds6kQ](https://unsplash.com/photos/Dwheufds6kQ) |
| Şelale (Waterfall) | Jeff Sheldon | [unsplash.com/photos/SdSc4sWVMRU](https://unsplash.com/photos/SdSc4sWVMRU) |
| Çöl Kumulları (Dunes) | Luca Zanon | [unsplash.com/photos/aViOQZzikVs](https://unsplash.com/photos/aViOQZzikVs) |
| Karlı Yol (Winter road) | Ali Inay | [unsplash.com/photos/yNaGxHqjOuw](https://unsplash.com/photos/yNaGxHqjOuw) |
| Gün Batımı (Sunset) | Leah Tardivel | [unsplash.com/photos/v8-AqxWvb6A](https://unsplash.com/photos/v8-AqxWvb6A) |
| Bambu Ormanı (Bamboo) | Ståle Grut | [unsplash.com/photos/NUgw97CVdAk](https://unsplash.com/photos/NUgw97CVdAk) |
| Sonbahar Parkı (Autumn) | Rula Sibai | [unsplash.com/photos/nIkuMWT4Imc](https://unsplash.com/photos/nIkuMWT4Imc) |
| Fiyort (Fjord) | Jeff Sheldon | [unsplash.com/photos/oOFrXiz8-0A](https://unsplash.com/photos/oOFrXiz8-0A) |
| Lale Bahçesi (Tulips) | Leigh Kendell | [unsplash.com/photos/-So60UAgCtU](https://unsplash.com/photos/-So60UAgCtU) |
| Gece Şehri (Night city) | Anders Jildén | [unsplash.com/photos/nrLtvA05jk8](https://unsplash.com/photos/nrLtvA05jk8) |

---

## Türkçe

Oyunlaştırılmış bir Android ders çalışma uygulaması: günlük hedefler, seriler, Pomodoro tarzı zamanlayıcı, dikkat kontrolü, mağaza ve sadece sen çalışırken büyüyen bir köy kurma strateji oyunu. 7 dilde (Türkçe, English, Deutsch, Français, Русский, 日本語, 简体中文). Hem dikey hem yatay çalışır; telefon, katlanabilir telefon (ör. Galaxy Z Fold), tablet ve bilgisayardaki küçük pencereye (Phone Link) göre düzenini kendisi ayarlar.

> Bu uygulamayı daha önce kendim yazmıştım, yapay zekâ yardımıyla revize ettim.

### İndirme

En son APK [Sürümler](../../releases) sayfasında. Uygulama Google Play'e hazırlanıyor; yayınlanınca bu sayfadan bağlantısı verilecek.

**Güncellerken:** Yeni APK'yı eski uygulamanın üzerine kur, önce silme. Silersen hedefler, seriler ve paralar da silinir.

Kaynak kod artık burada yayınlanmıyor. Bu depoda yalnızca açıklama, ekran görüntüleri ve son APK var.

### Özellikler

- **Beş sekme:** Bugün, Odak, Plan, Köy ve Mağaza.
- **Zamanlayıcı (Odak):** Çalışma süresi, mola süresi ve tur sayısı; istersen her N turda bir uzun mola. Günün ilerlemesi ve odak yüzdesi sayacın hemen altında, başlayınca tahmini bitiş saati görünür. Fazın son 10 saniyesinde tik tak, son 3 saniyede bip, sonra seçtiğin bekleme kadar durup geçer.
  - Tur sırasında eklenen dakikalar ek süre sayılır ve 2 kat ödül verir; turu erken bitirmenin bedeli var.
  - Uygulama kapalıyken de alarmla çalışır; bildirimde geri sayım ve Duraklat / Devam / Bitir var.
- **Hedefler:** Günlük çalışma süresi (🔥 en çok ödül veren seri), kendi serisi olan ek hedefler (sayfa, soru, konu, özel) ve süreli hedefler ("20 Aralık'a kadar 400 sayfa"): günlük gereken hız, plandan önde mi geride mi.
- **Çalışma aralıkları:** ör. hafta içi 17:00–19:00; başlangıç, hatırlatma ve bitiş uyarıları, ayrı seriler.
- **Dikkat toplama:** İsteğe bağlı bip ve "Odaklı mısın?" soruları; cevaplar oturum, gün ve tüm zamanlar için odak yüzdesine dönüşür.
- **İki para birimi:** Ders Parası yalnızca çalışarak kazanılır; köy altını köyden gelir (ocaklar, savaşlar, sandıklar) ve asla Ders Parasına dönüşmez. Ekonomi, beş öğrenci tipiyle bir yıllık simülasyonla dengelendi.
- **Mağaza:** Sayaç stilleri (halkalar, saatler, hareketli sahneler), spor mini oyun sayaçları, renk temaları, fotoğraflı arka planlar ve seri dondurucu.
- **Köy oyunu:** İlk bir saatlik çalışma oturumundan sonra açılır.
  - Köy sekmesinde köy muhtarı, ileride Komutan seni karşılar; son ziyaretinden beri ganimeti, savaşları ve baskınları özetler. "Köye gir" tam ekran yatay oyunu açar.
  - Çalışma turu sürerken köy kilitli. Molada her şey %5 ucuz, oturum dışında %5 pahalı.
  - Her inşaat ve yükseltme altın **ve ders süresi** ister; ustalar sadece sen çalışırken çalışır.
  - Savunmalar, tuzaklar, surlar, araştırma için akademi, kahraman sunağı, büyü atölyesi, altın ocakları, ambarlar ve süsler.
  - Gerçek zamanlı 3D savaş: dokun = tek asker, basılı tut ve sürükle = sıra sıra asker, iki parmak = çevir ve yakınlaştır.
  - Baskınlar, haftalık canavar, sandıklar, görevler ve ligler.
- **Ses ve müzik:** Ses efektleri; lo-fi, piyano, yağmur ve orman çalışma müzikleri; köy ve savaş müzikleri.
- **Güvenli kayıt:** Güvenli yazma, saatlik yedek ve `İndirilenler/StudyCity/` klasörüne otomatik yedek dosyası (Android 10+); uygulamayı silsen bile kalır. Ayarlar'da dışa/içe aktarma.

### Teşekkürler

3D modeller, 2D çizimler ve ses efektleri [Kenney](https://kenney.nl) (CC0); müzikler CC0 / kamu malı kayıtlar; arayüz simgeleri Material Icons (Apache 2.0); arka plan fotoğrafları Unsplash. Ayrıntılı liste yukarıda, [Credits](#credits) bölümünde.
