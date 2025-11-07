<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Sublime Évasion — Home</title>  <!-- Fonts -->  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;800&family=Mountains+of+Christmas:wght@400;700&display=swap" rel="stylesheet">  <style>
    :root{
      --bg:#f7f5f0;
      --accent:#2f4f4f; /* deep teal */
      --sand:#d4a373;
      --muted:#6b6b6b;
      --card:#ffffff;
      --radius:16px;
    }
    *{box-sizing:border-box}
    body{font-family:'Poppins',system-ui,Arial; margin:0; background:var(--bg); color:#222}

    /* container */
    .site{max-width:1100px; margin:28px auto; padding:20px}

    /* top bar */
    .topbar{display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{background:linear-gradient(135deg,var(--sand),#f2d5b0);padding:10px 14px;border-radius:12px;display:flex;align-items:center;gap:10px}
    .logo h1{margin:0;font-family:'Mountains of Christmas',cursive;font-size:20px;color:var(--accent)}
    .tag{font-size:12px;color:var(--muted)}

    /* language buttons */
    .lang-switch{display:flex; gap:8px}
    .lang-btn{border:none;padding:8px 12px;border-radius:8px;cursor:pointer;font-weight:700}
    .lang-btn.ar{background:var(--accent);color:#fff}
    .lang-btn.fr{background:var(--sand);color:#fff}

    /* hero */
    .hero{margin-top:18px;background-image:linear-gradient(rgba(0,0,0,0.12),rgba(0,0,0,0.06)),url('https://source.unsplash.com/1600x900/?mountains,desert');background-size:cover;background-position:center;border-radius:18px;padding:40px;color:#fff}
    .hero h2{font-size:32px;margin:0 0 10px;font-weight:800}
    .hero p{margin:0 0 18px;max-width:760px}
    .hero .cta{display:flex; gap:12px;flex-wrap:wrap}
    .btn{padding:12px 18px;border-radius:10px;border:none;cursor:pointer;font-weight:700}
    .btn.primary{background:var(--accent);color:#fff}
    .btn.ghost{background:transparent;border:2px solid rgba(255,255,255,0.6);color:#fff}

    /* nav */
    .nav{display:flex;gap:14px;flex-wrap:wrap;margin-top:16px}
    .nav a{color:#fff;text-decoration:none;padding:8px 10px;border-radius:8px;background:rgba(255,255,255,0.06)}

    /* sections */
    .section{background:var(--card);padding:20px;border-radius:var(--radius);margin-top:24px;box-shadow:0 6px 20px rgba(10,10,10,0.04)}
    .grid{display:grid;grid-template-columns:1fr 320px;gap:20px}

    .trip-card{border-radius:12px;padding:14px;background:linear-gradient(180deg,#fff,#fbfaf7);box-shadow:0 6px 18px rgba(40,40,40,0.04)}
    .trip-card h3{margin:0 0 6px}
    .trip-meta{font-size:13px;color:var(--muted);margin-bottom:8px}
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
    .gallery img{width:100%;height:100px;object-fit:cover;border-radius:8px}

    /* responsive */
    @media(max-width:880px){
      .grid{grid-template-columns:1fr}
      .hero h2{font-size:26px}
      .gallery img{height:90px}
    }

    /* RTL support for Arabic blocks */
    .ar{direction:rtl;text-align:right}
    .fr{direction:ltr;text-align:left}

    /* small helpers */
    .muted{color:var(--muted)}
    footer{margin-top:26px;text-align:center;color:var(--muted);font-size:14px}
  </style></head>
<body>
  <div class="site"><div class="topbar">
  <div class="brand">
    <div class="logo">
      <svg width="36" height="36" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2 12c0 5.523 4.477 10 10 10s10-4.477 10-10S17.523 2 12 2 2 6.477 2 12z" fill="#ffffff" opacity="0.06"/><path d="M6 14s2-6 6-6 6 6 6 6-4-2-6-2-6 2-6 2z" fill="#2f4f4f"/></svg>
      <div>
        <h1>Sublime Évasion</h1>
        <div class="tag">مغامرات • Nature • Randonnées</div>
      </div>
    </div>
  </div>

  <div style="display:flex;align-items:center;gap:12px">
    <nav class="nav" aria-label="Main navigation">
      <a href="#home">الرئيسية / Accueil</a>
      <a href="#trips">الرحلات / Sorties</a>
      <a href="#gallery">صورنا / Galerie</a>
      <a href="#community">مجتمعنا / Communauté</a>
      <a href="#contact">اتصل بنا / Contact</a>
    </nav>

    <div class="lang-switch">
      <button class="lang-btn ar" onclick="setLanguage('ar')" title="العربية">🇹🇳 AR</button>
      <button class="lang-btn fr" onclick="setLanguage('fr')" title="Français">🇫🇷 FR</button>
    </div>
  </div>
</div>

<!-- HERO -->
<section class="hero" id="home">
  <div class="nav"> <!-- small breadcrumb style as visual -->
    <span style="background:rgba(255,255,255,0.12);padding:6px 10px;border-radius:8px">Sublime Évasion</span>
  </div>

  <div style="margin-top:18px;">
    <div class="lang-block ar" data-lang="ar">
      <h2>🌍 عيش المغامرة مع Sublime Évasion</h2>
      <p>نأخذك لاكتشاف أجمل الأماكن في تونس — من الصحراء الذهبية إلى الجبال الخضراء. انضم إلينا، اكتشف، وصنع ذكريات لا تُنسى.</p>
      <div class="cta">
        <button class="btn primary" onclick="document.getElementById('trips').scrollIntoView({behavior:'smooth'})">استكشف الرحلات القادمة</button>
        <button class="btn ghost" onclick="document.getElementById('community').scrollIntoView({behavior:'smooth'})">انضم إلى المجتمع</button>
      </div>
    </div>

    <div class="lang-block fr" data-lang="fr" style="display:none">
      <h2>🌍 Vivez l’aventure avec Sublime Évasion</h2>
      <p>Nous vous emmenons découvrir les plus beaux lieux de Tunisie — du désert aux montagnes. Rejoignez-nous et créez des souvenirs inoubliables.</p>
      <div class="cta">
        <button class="btn primary" onclick="document.getElementById('trips').scrollIntoView({behavior:'smooth'})">Voir les prochaines sorties</button>
        <button class="btn ghost" onclick="document.getElementById('community').scrollIntoView({behavior:'smooth'})">Rejoindre la communauté</button>
      </div>
    </div>
  </div>
</section>

<!-- TRIPS + SIDEBAR -->
<div class="section" id="trips">
  <div class="grid">
    <div>
      <div class="trip-card">
        <div class="lang-block ar" data-lang="ar">
          <h3>🏜️ رحلة قصر غيلان — الأحد 16 نوفمبر 2025</h3>
          <div class="trip-meta">الانطلاق: تونس العاصمة • السعر: 55 د.ت • الأماكن محدودة</div>
          <p class="muted">الرمال الذهبية، ركوب الجمال والتخييم تحت النجوم. رحلة مثالية للمبتدئين والعائلات.</p>

          <div style="margin-top:12px;display:flex;gap:10px;flex-wrap:wrap">
            <button class="btn primary">احجز الآن</button>
            <a href="#previous" class="btn" style="background:transparent;border:2px solid var(--sand);color:var(--accent)">الرحلات السابقة</a>
          </div>
        </div>

        <div class="lang-block fr" data-lang="fr" style="display:none">
          <h3>🏜️ Ksar Ghilane — Dimanche 16 Novembre 2025</h3>
          <div class="trip-meta">Départ: Tunis • Prix: 55 DT • Places limitées</div>
          <p class="muted">Dunes, balades à dos de chameau et nuit sous les étoiles — idéale pour familles et débutants.</p>

          <div style="margin-top:12px;display:flex;gap:10px;flex-wrap:wrap">
            <button class="btn primary">Réserver</button>
            <a href="#previous" class="btn" style="background:transparent;border:2px solid var(--sand);color:var(--accent)">Sorties précédentes</a>
          </div>
        </div>

      </div>

      <!-- small list of other trips -->
      <div style="margin-top:16px;display:flex;gap:10px;flex-direction:column">
        <a class="trip-card" style="text-decoration:none;color:inherit;display:block;">🌲 عين دراهم — مارس 2025</a>
        <a class="trip-card" style="text-decoration:none;color:inherit;display:block;">🌅 طبرقة — صيف 2025</a>
      </div>

    </div>

    <!-- Sidebar: gallery + map -->
    <aside>
      <div style="margin-bottom:14px;">
        <h4 style="margin:0 0 8px">📸 صور مختارة / Photos</h4>
        <div class="gallery">
          <img src="https://source.unsplash.com/400x300/?tunisia,desert" alt="">
          <img src="https://source.unsplash.com/400x300/?tunisia,mountains" alt="">
          <img src="https://source.unsplash.com/400x300/?camp,fire" alt="">
        </div>
      </div>

      <div>
        <h4 style="margin:12px 0 8px">📍 موقع الرحلة / Lieu</h4>
        <!-- NOTE: Replace the iframe src below with the "Embed a map" iframe you get from Google Maps -->
        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d16380.84753924584!2d9.0047667!3d33.0164957!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x1256b9a7aef4ef2f%3A0xf7e2cbf09c4a1c23!2sKsar%20Ghilane!5e0!3m2!1sen!2stn!4v1697048123456" width="100%" height="200" style="border:0;border-radius:10px;" allowfullscreen="" loading="lazy"></iframe>
      </div>
    </aside>
  </div>
</div>

<!-- GALLERY SECTION -->
<div class="section" id="gallery">
  <h3 class="lang-block ar" data-lang="ar">📷 صورنا</h3>
  <h3 class="lang-block fr" data-lang="fr" style="display:none">📷 Galerie</h3>
  <p class="muted lang-block ar" data-lang="ar">ذكريات من رحلاتنا — اضغط على الصور لفتح الألبوم.</p>
  <p class="muted lang-block fr" data-lang="fr" style="display:none">Souvenirs de nos sorties — cliquez pour ouvrir l'album.</p>

  <div style="display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:12px;margin-top:12px">
    <img src="https://source.unsplash.com/600x400/?desert,stars" style="width:100%;border-radius:12px;">
    <img src="https://source.unsplash.com/600x400/?hike,mountains" style="width:100%;border-radius:12px;">
    <img src="https://source.unsplash.com/600x400/?sea,rocks" style="width:100%;border-radius:12px;">
    <img src="https://source.unsplash.com/600x400/?camp,campfire" style="width:100%;border-radius:12px;">
  </div>
</div>

<!-- VIDEOS -->
<div class="section" id="videos">
  <h3 class="lang-block ar" data-lang="ar">🎥 فيديوهات</h3>
  <h3 class="lang-block fr" data-lang="fr" style="display:none">🎥 Vidéos</h3>

  <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:12px">
    <!-- TikTok embed: replace data-video-id and cite link -->
    <div style="text-align:center;padding:12px;border-radius:12px;background:#fff;">
      <div class="lang-block ar" data-lang="ar"><p class="muted">فيديو TikTok</p></div>
      <div class="lang-block fr" data-lang="fr" style="display:none"><p class="muted">TikTok</p></div>
      <blockquote class="tiktok-embed" cite="https://www.tiktok.com/@sublimeevasion/video/1234567890" data-video-id="1234567890" style="max-width:325px;min-width:200px;margin:auto;">
        <section>مشاهدة على TikTok</section>
      </blockquote>
    </div>

    <!-- Facebook embed: replace href with your public video/link -->
    <div style="text-align:center;padding:12px;border-radius:12px;background:#fff;">
      <div class="lang-block ar" data-lang="ar"><p class="muted">فيديو Facebook</p></div>
      <div class="lang-block fr" data-lang="fr" style="display:none"><p class="muted">Facebook</p></div>
      <iframe src="https://www.facebook.com/plugins/video.php?href=https://www.facebook.com/sublimeevasion/videos/1234567890" width="100%" height="240" style="border-radius:10px;border:0;" scrolling="no" frameborder="0" allowfullscreen="true"></iframe>
    </div>
  </div>
</div>

<!-- COMMUNITY -->
<div class="section" id="community">
  <div class="grid">
    <div>
      <h3 class="lang-block ar" data-lang="ar">💬 مجتمعنا</h3>
      <h3 class="lang-block fr" data-lang="fr" style="display:none">💬 Communauté</h3>
      <p class="muted lang-block ar" data-lang="ar">انضم إلى دردشاتنا الرسمية وشارك الصور والأفكار.</p>
      <p class="muted lang-block fr" data-lang="fr" style="display:none">Rejoignez nos discussions officielles et partagez vos photos.</p>

      <div style="margin-top:10px;display:flex;gap:10px">
        <!-- Replace href with your Telegram / Discord invite links -->
        <a class="btn primary" href="https://t.me/your-telegram-link" target="_blank">Telegram</a>
        <a class="btn" href="https://discord.gg/your-discord-link" target="_blank" style="background:transparent;border:2px solid var(--sand);color:var(--accent)">Discord</a>
      </div>
    </div>

    <aside>
      <h4 class="lang-block ar" data-lang="ar">انضم الآن</h4>
      <h4 class="lang-block fr" data-lang="fr" style="display:none">Rejoignez-nous</h4>
      <p class="muted">نشرة أخبار عبر البريد الإلكتروني قادمة قريبًا • Newsletter coming soon</p>
    </aside>
  </div>
</div>

<!-- CONTACT -->
<div class="section" id="contact">
  <h3 class="lang-block ar" data-lang="ar">📞 اتصل بنا</h3>
  <h3 class="lang-block fr" data-lang="fr" style="display:none">📞 Contact</h3>

  <form style="display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:12px">
    <input placeholder="الاسم / Nom" style="padding:12px;border-radius:10px;border:1px solid #eee">
    <input placeholder="البريد الإلكتروني / Email" style="padding:12px;border-radius:10px;border:1px solid #eee">
    <textarea placeholder="رسالتك / Message" style="grid-column:1 / -1;padding:12px;border-radius:10px;border:1px solid #eee;min-height:120px"></textarea>
    <button class="btn primary" style="grid-column:1 / -1">أرسل الرسالة / Envoyer</button>
  </form>

</div>

<footer>
  © Sublime Évasion — كل الحقوق محفوظة / Tous droits réservés
</footer>

  </div>  <!-- scripts -->  <script async src="https://www.tiktok.com/embed.js"></script>  <script>
    function setLanguage(lang){
      // show/hide blocks
      document.querySelectorAll('.lang-block').forEach(el=>el.style.display='none');
      document.querySelectorAll('.lang-block[data-lang="'+lang+'"]').forEach(el=>el.style.display='block');

      // adjust direction for body
      if(lang==='ar'){
        document.documentElement.lang='ar';
        document.documentElement.dir='rtl';
      } else {
        document.documentElement.lang='fr';
        document.documentElement.dir='ltr';
      }
    }

    // default to Arabic (user can switch)
    setLanguage('ar');
  </script></body>
</html>
