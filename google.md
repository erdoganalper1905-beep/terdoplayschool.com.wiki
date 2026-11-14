Terdoplayschool.com wiki'sine hoş geldiniz!
<!DOCTYPE html>
<html lang="tr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta
      name="description"
      content="TERDOPLAY SCHOOL - 2D oyunlar, eğlenceli mini oyunlar ve okul temalı oyun deneyimi."
    />
    <title>TERDOPLAY SCHOOL | 2D Oyunlar</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap"
      rel="stylesheet"
    />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="page-shell">
      <header class="topbar">
        <nav class="nav container">
          <div class="brand">
            <div class="brand-mark">T</div>
            <div>
              <p class="brand-name">TERDOPLAY</p>
              <span class="brand-sub">SCHOOL</span>
            </div>
          </div>

          <div class="nav-links">
            <a href="#oyunlar">Oyunlar</a>
            <a href="#ozellikler">Özellikler</a>
            <a href="#hakkimizda">Hakkımızda</a>
            <a href="#iletisim">İletişim</a>
          </div>

          <button class="nav-cta">Hemen Başla</button>
        </nav>
      </header>

      <main>
        <section class="hero container">
          <div class="hero-copy">
            <p class="eyebrow">TERDOPLAYSCHOOL.COM</p>
            <h1>2D oyunlar, eğlence ve rekabet tek adreste!</h1>
            <p class="hero-text">
              20 farklı mini oyunla dolu, renkli ve hızlı oynanabilir bir oyun sitesi.
              Spor, zeka, hız ve macera temalı 2D oyunlar seni bekliyor.
            </p>

            <div class="hero-actions">
              <a class="primary-btn" href="#oyunlar">Oyunları Gör</a>
              <button id="randomGameBtn" class="secondary-btn">Rastgele Oyun</button>
            </div>

            <div class="hero-stats">
              <div>
                <strong>20</strong>
                <span>Oyun</span>
              </div>
              <div>
                <strong>2D</strong>
                <span>Mini Oyun</span>
              </div>
              <div>
                <strong>100%</strong>
                <span>Keyif</span>
              </div>
            </div>
          </div>

          <div class="hero-art">
            <div class="game-window">
              <div class="window-header">
                <span></span>
                <span></span>
                <span></span>
              </div>
              <div class="screen-content">
                <div class="pixel-card large">
                  <span class="tag">Random Basket</span>
                  <h3>Hızlı ve eğlenceli</h3>
                </div>
                <div class="mini-row">
                  <div class="pixel-card small purple">
                    <span>Race</span>
                  </div>
                  <div class="pixel-card small cyan">
                    <span>Quiz</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section id="oyunlar" class="games container">
          <div class="section-heading">
            <div>
              <p class="eyebrow">Oyun Kütüphanesi</p>
              <h2>20 farklı 2D oyun</h2>
            </div>
            <div class="filter-wrap">
              <input id="searchInput" type="text" placeholder="Oyun ara..." />
            </div>
          </div>

          <div id="categoryFilters" class="category-filters" aria-label="Oyun kategorileri">
            <button class="filter-btn active" data-category="all">Tümü</button>
            <button class="filter-btn" data-category="spor">Spor</button>
            <button class="filter-btn" data-category="zeka">Zeka</button>
            <button class="filter-btn" data-category="hız">Hız</button>
            <button class="filter-btn" data-category="macera">Macera</button>
          </div>

          <div id="gameGrid" class="game-grid" aria-live="polite"></div>
        </section>

        <section id="ozellikler" class="features container">
          <div class="section-heading center">
            <p class="eyebrow">Neden TERDOPLAY?</p>
            <h2>Kullanıcı dostu oyun deneyimi</h2>
          </div>

          <div class="feature-grid">
            <article class="feature-card">
              <div class="feature-icon">⚡</div>
              <h3>Hızlı Açılır</h3>
              <p>Oyunlar hızlı bir şekilde yüklenir ve mobilde kolayca oynanır.</p>
            </article>
            <article class="feature-card">
              <div class="feature-icon">🎮</div>
              <h3>2D Oyunlar</h3>
              <p>Basit ama eğlenceli, tarayıcı tabanlı 2D oyunlar tasarlanmıştır.</p>
            </article>
            <article class="feature-card">
              <div class="feature-icon">🏆</div>
              <h3>Rekabet</h3>
              <p>Skor tutma, yarışma ve eğlence odaklı oyun yapısı sunar.</p>
            </article>
          </div>
        </section>

        <section id="hakkimizda" class="about container">
          <div class="about-box">
            <div>
              <p class="eyebrow">Hakkımızda</p>
              <h2>TERDOPLAY SCHOOL</h2>
            </div>
            <p>
              Bu site okul temalı oyun deneyimi yaratmak için tasarlandı. Öğrenciler,
              arkadaşlar ve oyun severler için eğlenceli ve bağımlılık yapmayan 2D oyunlar
              hazırlanır. Her oyun, kısa süreli keyif ve rekabet hissi sunar.
            </p>
          </div>
        </section>
      </main>

      <footer id="iletisim" class="footer">
        <div class="container footer-inner">
          <div>
            <p class="footer-brand">TERDOPLAY SCHOOL</p>
            <p>© 2026 Tüm hakları saklıdır.</p>
          </div>
          <div class="footer-links">
            <a href="#oyunlar">Oyunlar</a>
            <a href="#ozellikler">Özellikler</a>
            <a href="#hakkimizda">Hakkımızda</a>
          </div>
        </div>
      </footer>
    </div>

    <div id="gameModal" class="modal" aria-hidden="true">
      <div class="modal-content">
        <button id="closeModal" class="close-btn" aria-label="Kapat">×</button>
        <div id="modalBody"></div>
      </div>
    </div>

    <script src="script.js"></script>
  </body>
</html>
:root {
  --bg: #07111f;
  --bg-soft: #0c1a2d;
  --panel: rgba(12, 25, 40, 0.72);
  --panel-strong: #101f33;
  --primary: #66e3ff;
  --secondary: #8d7bff;
  --accent: #ffca5d;
  --text: #edf6ff;
  --muted: #9db6d1;
  --border: rgba(157, 182, 209, 0.2);
  --success: #4ade80;
  --shadow: 0 20px 50px rgba(8, 16, 27, 0.45);
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: "Inter", sans-serif;
  background:
    radial-gradient(circle at top left, rgba(102, 227, 255, 0.18), transparent 25%),
    radial-gradient(circle at top right, rgba(141, 123, 255, 0.18), transparent 25%),
    var(--bg);
  color: var(--text);
}

img {
  max-width: 100%;
  display: block;
}

button,
input {
  font: inherit;
}

button {
  cursor: pointer;
}

.container {
  width: min(1180px, calc(100% - 32px));
  margin: 0 auto;
}

.page-shell {
  min-height: 100vh;
}

.topbar {
  position: sticky;
  top: 0;
  z-index: 40;
  backdrop-filter: blur(14px);
  background: rgba(7, 17, 31, 0.8);
  border-bottom: 1px solid var(--border);
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 76px;
  gap: 20px;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 12px;
}

.brand-mark {
  width: 38px;
  height: 38px;
  border-radius: 12px;
  display: grid;
  place-items: center;
  font-weight: 900;
  background: linear-gradient(135deg, var(--primary), var(--secondary));
  color: var(--bg);
  box-shadow: var(--shadow);
}

.brand-name,
.brand-sub {
  margin: 0;
  line-height: 1;
}

.brand-name {
  font-weight: 800;
  letter-spacing: 0.12em;
  font-size: 0.82rem;
}

.brand-sub {
  display: block;
  margin-top: 3px;
  font-size: 0.68rem;
  color: var(--muted);
  letter-spacing: 0.2em;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 28px;
  flex-wrap: wrap;
}

.nav-links a,
.footer-links a {
  color: var(--muted);
  text-decoration: none;
  transition: color 0.2s ease;
}

.nav-links a:hover,
.footer-links a:hover {
  color: var(--text);
}

.nav-cta,
.primary-btn,
.secondary-btn,
.filter-btn,
.card-button,
.close-btn {
  border: none;
  border-radius: 12px;
  transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
}

.nav-cta,
.primary-btn {
  background: linear-gradient(135deg, var(--primary), #7fe6ff);
  color: #04121e;
  font-weight: 800;
  padding: 0.9rem 1.3rem;
  box-shadow: 0 15px 30px rgba(102, 227, 255, 0.25);
}

.secondary-btn {
  background: rgba(255, 255, 255, 0.04);
  color: var(--text);
  border: 1px solid var(--border);
  padding: 0.9rem 1.3rem;
}

.nav-cta:hover,
.primary-btn:hover,
.secondary-btn:hover,
.filter-btn:hover,
.card-button:hover,
.close-btn:hover {
  transform: translateY(-2px);
  filter: brightness(1.04);
}

.hero {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  align-items: center;
  gap: 44px;
  padding: 72px 0 52px;
}

.eyebrow {
  margin: 0 0 12px;
  color: var(--primary);
  letter-spacing: 0.14em;
  text-transform: uppercase;
  font-size: 0.73rem;
  font-weight: 800;
}

.hero-copy h1 {
  margin: 0;
  font-size: clamp(2.6rem, 5vw, 4.5rem);
  line-height: 1.05;
  letter-spacing: -0.06em;
}

.hero-text {
  max-width: 620px;
  color: var(--muted);
  font-size: 1.05rem;
  line-height: 1.8;
  margin: 18px 0 0;
}

.hero-actions {
  margin-top: 32px;
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 16px;
}

.primary-btn,
.secondary-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
}

.hero-stats {
  display: flex;
  flex-wrap: wrap;
  gap: 28px;
  margin-top: 30px;
}

.hero-stats div {
  display: grid;
  gap: 6px;
}

.hero-stats strong {
  font-size: clamp(1.5rem, 3vw, 2.2rem);
}

.hero-stats span {
  color: var(--muted);
}

.hero-art {
  display: flex;
  justify-content: center;
}

.game-window {
  width: min(100%, 480px);
  background: rgba(14, 23, 38, 0.9);
  border: 1px solid var(--border);
  border-radius: 26px;
  box-shadow: var(--shadow);
  overflow: hidden;
}

.window-header {
  background: rgba(255, 255, 255, 0.03);
  border-bottom: 1px solid var(--border);
  display: flex;
  gap: 8px;
  padding: 16px 18px;
}

.window-header span {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  display: inline-block;
}

.window-header span:nth-child(1) { background: #ff5f57; }
.window-header span:nth-child(2) { background: #ffbd2f; }
.window-header span:nth-child(3) { background: #28c840; }

.screen-content {
  padding: 22px;
  display: grid;
  gap: 18px;
}

.pixel-card {
  position: relative;
  overflow: hidden;
  border-radius: 22px;
  padding: 22px;
  min-height: 160px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: linear-gradient(135deg, rgba(102, 227, 255, 0.14), rgba(141, 123, 255, 0.2));
}

.pixel-card::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(255,255,255,0.06), transparent);
}

.pixel-card.large {
  min-height: 200px;
}

.pixel-card.small {
  min-height: 120px;
}

.pixel-card > * {
  position: relative;
  z-index: 1;
}

.tag {
  display: inline-flex;
  background: rgba(0, 0, 0, 0.18);
  border: 1px solid rgba(255,255,255,0.1);
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 0.72rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.pixel-card h3 {
  margin: 18px 0 0;
  font-size: clamp(1.4rem, 3vw, 2rem);
}

.mini-row {
  display: grid;
  grid-template-columns: repeat(2, minmax(120px, 1fr));
  gap: 16px;
}

.pixel-card.small.purple {
  background: linear-gradient(135deg, rgba(141, 123, 255, 0.3), rgba(83, 114, 255, 0.15));
}

.pixel-card.small.cyan {
  background: linear-gradient(135deg, rgba(102, 227, 255, 0.25), rgba(145, 233, 200, 0.18));
}

.pixel-card.small span {
  display: inline-block;
  margin-top: 30px;
  font-weight: 800;
  font-size: 1.2rem;
}

.games,
.features,
.about {
  padding: 46px 0 20px;
}

.section-heading {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 20px;
  margin-bottom: 28px;
}

.section-heading.center {
  text-align: center;
  display: block;
}

.section-heading h2 {
  margin: 0;
  font-size: clamp(2rem, 4vw, 2.8rem);
}

.filter-wrap {
  min-width: min(100%, 260px);
}

.filter-wrap input {
  width: 100%;
  padding: 0.9rem 1rem;
  border-radius: 12px;
  border: 1px solid var(--border);
  background: rgba(255,255,255,0.02);
  color: var(--text);
  outline: none;
}

.category-filters {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 28px;
}

.filter-btn {
  background: rgba(255, 255, 255, 0.03);
  color: var(--muted);
  border: 1px solid var(--border);
  padding: 0.7rem 1rem;
}

.filter-btn.active {
  background: linear-gradient(135deg, rgba(102, 227, 255, 0.25), rgba(141, 123, 255, 0.2));
  color: var(--text);
  border-color: rgba(102, 227, 255, 0.3);
}

.game-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 22px;
}

.game-card {
  background: linear-gradient(180deg, rgba(16, 31, 51, 0.9), rgba(8, 18, 29, 0.9));
  border: 1px solid var(--border);
  border-radius: 22px;
  overflow: hidden;
  box-shadow: var(--shadow);
}

.card-top {
  min-height: 150px;
  padding: 18px;
  display: flex;
  align-items: flex-end;
  background: linear-gradient(135deg, var(--primary), var(--secondary));
  position: relative;
  overflow: hidden;
}

.card-top::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(255,255,255,0.14), transparent);
}

.card-top span {
  position: relative;
  z-index: 1;
  display: inline-flex;
  padding: 0.45rem 0.7rem;
  border-radius: 999px;
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  background: rgba(5, 15, 25, 0.25);
}

.card-content {
  padding: 18px 18px 20px;
}

.card-content h3 {
  margin: 0 0 10px;
  font-size: 1.25rem;
}

.card-content p {
  margin: 0 0 16px;
  color: var(--muted);
  line-height: 1.7;
  min-height: 48px;
}

.card-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 14px;
  color: var(--muted);
  font-size: 0.82rem;
}

.card-actions {
  display: flex;
  gap: 10px;
}

.card-button {
  flex: 1;
  padding: 0.8rem 0.7rem;
  font-weight: 700;
}

.card-button.primary {
  background: linear-gradient(135deg, var(--primary), #7fe6ff);
  color: #061724;
}

.card-button.secondary {
  background: rgba(255,255,255,0.03);
  color: var(--text);
  border: 1px solid var(--border);
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  margin-top: 24px;
}

.feature-card {
  background: rgba(13, 24, 38, 0.75);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 24px 20px;
}

.feature-icon {
  width: 52px;
  height: 52px;
  display: grid;
  place-items: center;
  border-radius: 14px;
  background: linear-gradient(135deg, rgba(102, 227, 255, 0.2), rgba(141, 123, 255, 0.2));
  font-size: 1.5rem;
  margin-bottom: 18px;
}

.feature-card h3 {
  margin: 0 0 10px;
}

.feature-card p {
  margin: 0;
  color: var(--muted);
  line-height: 1.7;
}

.about-box {
  padding: clamp(24px, 4vw, 36px);
  border-radius: 24px;
  border: 1px solid var(--border);
  background: linear-gradient(135deg, rgba(102, 227, 255, 0.08), rgba(141, 123, 255, 0.09));
  box-shadow: var(--shadow);
}

.about-box p {
  margin: 16px 0 0;
  color: var(--muted);
  line-height: 1.8;
  max-width: 800px;
}

.footer {
  border-top: 1px solid var(--border);
  margin-top: 40px;
  background: rgba(6, 14, 21, 0.7);
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  padding: 22px 0;
}

.footer-brand {
  margin: 0 0 6px;
  font-weight: 800;
  letter-spacing: 0.08em;
}

.footer-inner p {
  margin: 0;
  color: var(--muted);
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.modal {
  position: fixed;
  inset: 0;
  background: rgba(3, 8, 14, 0.76);
  display: none;
  align-items: center;
  justify-content: center;
  padding: 20px;
  z-index: 80;
}

.modal.open {
  display: flex;
}

.modal-content {
  position: relative;
  width: min(640px, 100%);
  background: #0d1c2c;
  border: 1px solid var(--border);
  border-radius: 22px;
  box-shadow: var(--shadow);
  padding: 22px;
}

.close-btn {
  position: absolute;
  top: 12px;
  right: 14px;
  width: 38px;
  height: 38px;
  font-size: 1.3rem;
  background: rgba(255,255,255,0.05);
  color: var(--text);
}

.modal-body {
  margin-top: 20px;
}

.modal-body h3 {
  margin: 0 0 12px;
  font-size: clamp(1.8rem, 3vw, 2.3rem);
}

.modal-body p {
  color: var(--muted);
  line-height: 1.75;
}

.modal-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 20px 0;
}

.modal-badges span {
  display: inline-flex;
  border-radius: 999px;
  padding: 0.5rem 0.75rem;
  background: rgba(102, 227, 255, 0.08);
  border: 1px solid rgba(102, 227, 255, 0.2);
  color: var(--text);
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.04em;
}

@media (max-width: 860px) {
  .nav {
    flex-wrap: wrap;
    justify-content: center;
    padding: 18px 0;
  }

  .nav-links {
    justify-content: center;
  }

  .hero {
    grid-template-columns: 1fr;
    padding-top: 52px;
  }

  .section-heading {
    align-items: flex-start;
    flex-direction: column;
  }

  .filter-wrap {
    width: 100%;
  }
}

@media (max-width: 520px) {
  .nav-links {
    gap: 12px 18px;
    font-size: 0.9rem;
  }

  .hero-actions {
    flex-direction: column;
    align-items: stretch;
  }

  .primary-btn,
  .secondary-btn,
  .nav-cta {
    width: 100%;
  }

  .game-grid {
    grid-template-columns: 1fr;
  }

  .footer-inner {
    flex-direction: column;
    text-align: center;
  }
}
const games = [
  {
    id: 1,
    name: "Random Basket",
    category: "spor",
    badge: "Spor",
    description: "Topu doğru hedefe at ve yüksek skor yap.",
    difficulty: "Kolay",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #66e3ff, #8d7bff)"
  },
  {
    id: 2,
    name: "Pixel Runner",
    category: "hız",
    badge: "Hız",
    description: "Engelleri aşarak en yüksek mesafeyi tamamla.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #5eead4, #3b82f6)"
  },
  {
    id: 3,
    name: "Color Match",
    category: "zeka",
    badge: "Zeka",
    description: "Renkleri doğru sırayla eşleştir ve kombinasyonları çöz.",
    difficulty: "Kolay",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #f9a8d4, #fb7185)"
  },
  {
    id: 4,
    name: "Sky Hopper",
    category: "macera",
    badge: "Macera",
    description: "Bulutların üzerinde zıplayıp puan topla.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #7dd3fc, #22d3ee)"
  },
  {
    id: 5,
    name: "Block Breaker",
    category: "spor",
    badge: "Spor",
    description: "Topu sektirerek tüm blokları kırmaya çalış.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #fbbf24, #f97316)"
  },
  {
    id: 6,
    name: "Memory Flip",
    category: "zeka",
    badge: "Zeka",
    description: "Kartları aç, çiftleri bul ve hafızanı kullan.",
    difficulty: "Kolay",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #c084fc, #8b5cf6)"
  },
  {
    id: 7,
    name: "Dino Dash",
    category: "hız",
    badge: "Hız",
    description: "Dino koşusuyla engelleri atla ve süreyi yakala.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #34d399, #10b981)"
  },
  {
    id: 8,
    name: "Robot Rescue",
    category: "macera",
    badge: "Macera",
    description: "Robotu düşmanlardan kurtar ve çıkışı bul.",
    difficulty: "Zor",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #fca5a5, #ef4444)"
  },
  {
    id: 9,
    name: "Math Rush",
    category: "zeka",
    badge: "Zeka",
    description: "Hızlı hesap yap, doğru cevabı topla.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #93c5fd, #2563eb)"
  },
  {
    id: 10,
    name: "Ball Bounce",
    category: "spor",
    badge: "Spor",
    description: "Sahnenin içinde zıplayıp en yüksek skoru hedefle.",
    difficulty: "Kolay",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #f5d0fe, #a78bfa)"
  },
  {
    id: 11,
    name: "Neon Drift",
    category: "hız",
    badge: "Hız",
    description: "Kısa virajları yönet ve skorunu arttır.",
    difficulty: "Zor",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #22d3ee, #8b5cf6)"
  },
  {
    id: 12,
    name: "Star Catch",
    category: "macera",
    badge: "Macera",
    description: "Yıldızları topla, bonusu yakala ve puan kazan.",
    difficulty: "Kolay",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #fcd34d, #f59e0b)"
  },
  {
    id: 13,
    name: "Puzzle Path",
    category: "zeka",
    badge: "Zeka",
    description: "Haritayı çöz, doğru yolu bul ve çıkışı aç.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #a7f3d0, #10b981)"
  },
  {
    id: 14,
    name: "Arrow Aim",
    category: "spor",
    badge: "Spor",
    description: "Göstergeyi doğru yere konumlandır ve isabetli atış yap.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #fca5a5, #f87171)"
  },
  {
    id: 15,
    name: "Moon Jump",
    category: "macera",
    badge: "Macera",
    description: "Ay yüzeyinde zıplayarak puanları topla.",
    difficulty: "Kolay",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #bfdbfe, #60a5fa)"
  },
  {
    id: 16,
    name: "Dice Quest",
    category: "zeka",
    badge: "Zeka",
    description: "Zar at, sayıları oku ve doğru adımı yakala.",
    difficulty: "Kolay",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #fed7aa, #fb923c)"
  },
  {
    id: 17,
    name: "Grid Sprint",
    category: "hız",
    badge: "Hız",
    description: "Kareler arası hızlı geçiş yap ve rakipleri geç.",
    difficulty: "Zor",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #67e8f9, #06b6d4)"
  },
  {
    id: 18,
    name: "Word Blast",
    category: "zeka",
    badge: "Zeka",
    description: "Harfleri doğru sıraya koy ve kelimeyi tamamla.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #ddd6fe, #a78bfa)"
  },
  {
    id: 19,
    name: "Jump Arena",
    category: "spor",
    badge: "Spor",
    description: "Sahne içinde zıplayıp yüksek skor elde et.",
    difficulty: "Orta",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #f9a8d4, #ec4899)"
  },
  {
    id: 20,
    name: "Pixel Quest",
    category: "macera",
    badge: "Macera",
    description: "Macerayı başlat, ödülleri topla ve hedefe ulaş.",
    difficulty: "Zor",
    players: "1 Kişi",
    accent: "linear-gradient(135deg, #86efac, #22c55e)"
  }
];

const gameGrid = document.getElementById("gameGrid");
const searchInput = document.getElementById("searchInput");
const filterButtons = document.querySelectorAll(".filter-btn");
const randomGameBtn = document.getElementById("randomGameBtn");
const modal = document.getElementById("gameModal");
const modalBody = document.getElementById("modalBody");
const closeModal = document.getElementById("closeModal");

let activeCategory = "all";

function renderGames() {
  const searchTerm = searchInput.value.trim().toLowerCase();

  const filteredGames = games.filter((game) => {
    const matchesCategory = activeCategory === "all" || game.category === activeCategory;
    const matchesSearch = !searchTerm || game.name.toLowerCase().includes(searchTerm);
    return matchesCategory && matchesSearch;
  });

  if (!filteredGames.length) {
    gameGrid.innerHTML = `
      <div class="game-card" style="grid-column: 1 / -1;">
        <div class="card-content">
          <h3>Sonuç bulunamadı</h3>
          <p>Aradığın oyun bulunamadı. Başka bir isim veya kategori deneyebilirsin.</p>
        </div>
      </div>
    `;
    return;
  }

  gameGrid.innerHTML = filteredGames
    .map(
      (game) => `
        <article class="game-card" data-id="${game.id}">
          <div class="card-top" style="background: ${game.accent};">
            <span>${game.badge}</span>
          </div>
          <div class="card-content">
            <h3>${game.name}</h3>
            <p>${game.description}</p>
            <div class="card-meta">
              <span>${game.difficulty}</span>
              <span>${game.players}</span>
            </div>
            <div class="card-actions">
              <button class="card-button primary" data-action="play" data-id="${game.id}">Oyna</button>
              <button class="card-button secondary" data-action="info" data-id="${game.id}">Bilgi</button>
            </div>
          </div>
        </article>
      `
    )
    .join("");
}

function openGameModal(game) {
  modalBody.innerHTML = `
    <div class="modal-body">
      <h3>${game.name}</h3>
      <p>${game.description}</p>
      <div class="modal-badges">
        <span>${game.badge}</span>
        <span>${game.difficulty}</span>
        <span>${game.players}</span>
      </div>
      <p>
        Bu oyun, TERDOPLAY SCHOOL oyun kütüphanesinde yer alacak şekilde tasarlanmıştır.
        Gerçek oyun dosyası eklenince burada aktif olarak oynatılabilir.
      </p>
    </div>
  `;
  modal.classList.add("open");
  modal.setAttribute("aria-hidden", "false");
}

function openRandomGame() {
  const randomGame = games[Math.floor(Math.random() * games.length)];
  openGameModal(randomGame);
}

searchInput.addEventListener("input", renderGames);

filterButtons.forEach((button) => {
  button.addEventListener("click", () => {
    filterButtons.forEach((item) => item.classList.remove("active"));
    button.classList.add("active");
    activeCategory = button.dataset.category;
    renderGames();
  });
});

gameGrid.addEventListener("click", (event) => {
  const target = event.target;
  const action = target.dataset.action;
  const id = Number(target.dataset.id);

  if (!action || !id) return;

  const selectedGame = games.find((game) => game.id === id);
  if (!selectedGame) return;

  if (action === "info") {
    openGameModal(selectedGame);
  }

  if (action === "play") {
    openGameModal(selectedGame);
  }
});

randomGameBtn.addEventListener("click", openRandomGame);

closeModal.addEventListener("click", () => {
  modal.classList.remove("open");
  modal.setAttribute("aria-hidden", "true");
});

modal.addEventListener("click", (event) => {
  if (event.target === modal) {
    modal.classList.remove("open");
    modal.setAttribute("aria-hidden", "true");
  }
});

renderGames();
# TERDOPLAY SCHOOL

Bu proje, `terdoplayschool.com` için hazırlanmış mobil uyumlu bir 2D oyun sitesi örneğidir.

## Özellikler
- 20 farklı mini oyun kartı
- Arama ve kategori filtresi
- Mobil uyumlu tasarım
- Modern koyu tema ve oyun temalı düzen
- Rastgele oyun seçimi

## Çalıştırma
Yerel olarak çalıştırmak için:

```bash
python3 -m http.server 8000