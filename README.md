<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quantium Cheats | CS2 BETA</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background: #0a0a0a;
            color: #e0e0e0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            padding: 40px 20px;
        }
        .container {
            max-width: 1000px;
            width: 100%;
        }

         .header {
            text-align: center;
            padding: 40px 0 30px;
            border-bottom: 2px solid #cc0000;
            margin-bottom: 40px;
        }
        .header h1 {
            font-size: 52px;
            color: #cc0000;
            text-shadow: 0 0 30px rgba(204, 0, 0, 0.4);
        }
        .header h1 .beta {
            display: inline-block;
            background: #cc0000;
            color: #fff;
            font-size: 16px;
            font-weight: bold;
            padding: 4px 16px;
            border-radius: 20px;
            margin-left: 12px;
            vertical-align: middle;
            letter-spacing: 1px;
        }
        .header .subtitle {
            color: #888;
            font-size: 20px;
            margin-top: 8px;
        }
        .header .version-info {
            margin-top: 12px;
            color: #666;
            font-size: 14px;
        }
        .header .version-info span {
            color: #cc0000;
            font-weight: bold;
        }

        /* DOWNLOAD BLOCK — ТЕПЕРЬ ПОДПИСКА */
        .subscribe-block {
            background: #1a1a1a;
            border: 2px solid #cc0000;
            border-radius: 12px;
            padding: 30px;
            text-align: center;
            margin-bottom: 40px;
            box-shadow: 0 0 40px rgba(204, 0, 0, 0.15);
        }
        .subscribe-block .price {
            font-size: 28px;
            color: #fff;
            font-weight: bold;
        }
        .subscribe-block .price small {
            font-size: 16px;
            color: #888;
            font-weight: normal;
        }
        .subscribe-block .note {
            color: #ffaa00;
            font-size: 14px;
            margin: 10px 0 20px;
            background: #1a1500;
            padding: 8px 16px;
            border-radius: 6px;
            border: 1px solid #ffaa00;
            display: inline-block;
        }
        .subscribe-btn {
            display: inline-block;
            background: #cc0000;
            color: #fff;
            padding: 18px 60px;
            font-size: 22px;
            font-weight: bold;
            text-decoration: none;
            border-radius: 8px;
            transition: 0.3s;
            border: none;
            cursor: pointer;
        }
        .subscribe-btn:hover {
            background: #ff0000;
            transform: scale(1.05);
            box-shadow: 0 0 40px rgba(204, 0, 0, 0.5);
        }
        .subscribe-block .safe-badge {
            margin-top: 16px;
            color: #4caf50;
            font-size: 14px;
        }
        .subscribe-block .safe-badge::before {
            content: "✓ ";
            font-weight: bold;
        }

        /* FEATURES GRID */
        .section-title {
            font-size: 28px;
            color: #fff;
            border-left: 4px solid #cc0000;
            padding-left: 16px;
            margin: 40px 0 24px;
        }
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 40px;
        }
        .feature-card {
            background: #141414;
            border: 1px solid #2a2a2a;
            border-radius: 10px;
            padding: 24px;
            transition: 0.3s;
        }
        .feature-card:hover {
            border-color: #cc0000;
            box-shadow: 0 0 20px rgba(204, 0, 0, 0.1);
        }
        .feature-card .icon {
            font-size: 32px;
            margin-bottom: 10px;
        }
        .feature-card h3 {
            color: #cc0000;
            font-size: 18px;
            margin-bottom: 8px;
        }
        .feature-card p {
            color: #999;
            font-size: 14px;
            line-height: 1.6;
        }
        .feature-card .badge {
            display: inline-block;
            background: #2a2a2a;
            color: #888;
            font-size: 11px;
            padding: 2px 10px;
            border-radius: 12px;
            margin-top: 8px;
        }


        .info-section {
            background: #111;
            border-radius: 10px;
            padding: 24px 30px;
            margin-bottom: 24px;
            border-left: 3px solid #cc0000;
        }
        .info-section h3 {
            color: #cc0000;
            font-size: 20px;
            margin-bottom: 12px;
        }
        .info-section ul {
            list-style: none;
            padding: 0;
        }
        .info-section ul li {
            padding: 6px 0;
            color: #bbb;
            font-size: 15px;
            border-bottom: 1px solid #1a1a1a;
        }
        .info-section ul li:last-child {
            border-bottom: none;
        }
        .info-section ul li::before {
            content: "▸ ";
            color: #cc0000;
        }
        .info-section .code-block {
            background: #0a0a0a;
            padding: 12px 16px;
            border-radius: 6px;
            font-family: 'Consolas', monospace;
            font-size: 13px;
            color: #4caf50;
            margin: 10px 0;
            border: 1px solid #2a2a2a;
            overflow-x: auto;
        }

        /* CHANGELOG */
        .changelog-item {
            display: flex;
            gap: 16px;
            padding: 12px 0;
            border-bottom: 1px solid #1a1a1a;
        }
        .changelog-item .date {
            color: #666;
            font-size: 13px;
            min-width: 100px;
        }
        .changelog-item .desc {
            color: #ddd;
            font-size: 14px;
        }
        .changelog-item .desc .tag {
            display: inline-block;
            font-size: 11px;
            padding: 1px 10px;
            border-radius: 12px;
            margin-right: 8px;
            font-weight: bold;
        }
        .tag-new { background: #2e7d32; color: #a5d6a7; }
        .tag-fix { background: #b71c1c; color: #ef9a9a; }
        .tag-upd { background: #e65100; color: #ffcc80; }


        .footer {
            text-align: center;
            padding: 30px 0 10px;
            border-top: 1px solid #1a1a1a;
            margin-top: 40px;
            color: #555;
            font-size: 13px;
        }
        .footer a {
            color: #cc0000;
            text-decoration: none;
        }
        .footer a:hover {
            text-decoration: underline;
        }

        @media (max-width: 600px) {
            .header h1 { font-size: 32px; }
            .subscribe-btn { padding: 14px 30px; font-size: 18px; }
            .features-grid { grid-template-columns: 1fr; }
            .changelog-item { flex-direction: column; gap: 4px; }
            .changelog-item .date { min-width: auto; }
        }
    </style>
</head>
<body>
<div class="container">

    <!-- HEADER -->
    <div class="header">
        <h1>
            ⚡ QUANTIUM CHEATS
            <span class="beta">BETA</span>
        </h1>
        <p class="subtitle">Counter-Strike 2 · Rage Edition · External</p>
        <p class="version-info">
            Версия <span>BETA V0.1</span> · Обновлено: 24.07.2026
        </p>
    </div>

    <!-- ПОДПИСКА (вместо скачивания) -->
    <div class="subscribe-block">
        <div class="price">БЕСПЛАТНО (До релиза) <small>· BETA-тест</small></div>
        <div class="note">⚠️ Бета-версия. Сообщайте о багах в Telegram.</div>
        <a href="https://t.me/quantium_cheats" target="_blank" class="subscribe-btn">📢 СЛЕДИТЕ ЗА НОВОСТЯМИ</a>
        <div class="safe-badge">Undetected · External · Без инъекций</div>
    </div>

    <!-- FEATURES -->
    <h2 class="section-title">🔥 Функционал</h2>
    <div class="features-grid">
        <div class="feature-card">
            <div class="icon">🎯</div>
            <h3>RageBot</h3>
            <p>Автоматическое прицеливание с настройкой под любую ситуацию. Выбирай цель: голова, шея, корпус.</p>
            <span class="badge">Aimbot</span>
        </div>
        <div class="feature-card">
            <div class="icon">👁️</div>
            <h3>ESP / Wallhack</h3>
            <p>Видимость всех игроков через стены: рамки, скелеты, здоровье, оружие, дистанция и имена.</p>
            <span class="badge">Visual</span>
        </div>
        <div class="feature-card">
            <div class="icon">🔫</div>
            <h3>TriggerBot</h3>
            <p>Автоматический выстрел при наведении на врага. Два режима: удержание или переключение.</p>
            <span class="badge">Combat</span>
        </div>
        <div class="feature-card">
            <div class="icon">🛡️</div>
            <h3>Anti-Flash</h3>
            <p>Полная защита от светошумовых гранат. Флешки не ослепляют — ты видишь всё.</p>
            <span class="badge">Defense</span>
        </div>
        <div class="feature-card">
            <div class="icon">🐇</div>
            <h3>BunnyHop</h3>
            <p>Автоматические прыжки без потери скорости. Передвигайся по карте быстрее всех.</p>
            <span class="badge">Movement</span>
        </div>
        <div class="feature-card">
            <div class="icon">🔄</div>
            <h3>Radar</h3>
            <p>Расширенная миникарта с отображением всех игроков, направления их взгляда и дистанции.</p>
            <span class="badge">Utility</span>
        </div>
    </div>

    <!-- SYSTEM REQUIREMENTS -->
    <h2 class="section-title">💻 Системные требования</h2>
    <div class="info-section">
        <ul>
            <li><strong>ОС:</strong> Windows 10 / 11 (64-bit)</li>
            <li><strong>Игра:</strong> Counter-Strike 2 (актуальная версия)</li>
            <li><strong>Процессор:</strong> Любой, поддерживающий SSE2</li>
            <li><strong>ОЗУ:</strong> 6 GB (для чита) + требования игры</li>
            <li><strong>Режим окна:</strong> Borderless Windowed / Windowed Fullscreen</li>
            <li><strong>Права:</strong> Запуск от имени администратора</li>
        </ul>
    </div>

    <!-- INSTALLATION -->
    <h2 class="section-title">📥 Установка</h2>
    <div class="info-section">
        <ol style="color:#bbb; padding-left:20px; line-height:1.8;">
            <li>Следи за новостями в <strong>Telegram</strong> — ссылка выше.</li>
            <li>Когда появится ссылка на скачивание, скачай <strong>CS2_External.exe</strong>.</li>
            <li>Запусти <strong>CS2</strong> и дождись загрузки в меню или на карте.</li>
            <li>Запусти <strong>CS2_External.exe</strong> <span style="color:#cc0000;">от имени администратора</span>.</li>
            <li>В консоли появится подтверждение: <span style="color:#4caf50;">"Running..."</span></li>
            <li>В игре нажми <strong>HOME</strong> — откроется меню чита.</li>
            <li>Настрой функции под себя и наслаждайся.</li>
        </ol>
        <div style="margin-top:12px; color:#888; font-size:14px;">
            ⚠️ Антивирус может ругаться — добавь файл в исключения.
        </div>
    </div>

    <!-- CHANGELOG -->
    <h2 class="section-title">📋 История обновлений</h2>
    <div class="info-section">
        <div class="changelog-item">
            <div class="date">24.07.2026</div>
            <div class="desc">
                <span class="tag tag-new">НОВОЕ</span>
                Первый публичный релиз BETA V0.1. Базовый функционал: RageBot, ESP, TriggerBot, Anti-Flash, BunnyHop, Radar.
            </div>
        </div>
        <div class="changelog-item">
            <div class="date">22.07.2026</div>
            <div class="desc">
                <span class="tag tag-upd">ОБНОВЛЕНИЕ</span>
                Обновлены офсеты под последний патч CS2 от 21.07.2026.
            </div>
        </div>
        <div class="changelog-item">
            <div class="date">20.07.2026</div>
            <div class="desc">
                <span class="tag tag-fix">ИСПРАВЛЕНИЕ</span>
                Исправлена проблема с отображением ESP при смене карты.
            </div>
        </div>
    </div>

    <!-- CONTACTS -->
    <h2 class="section-title">📞 Контакты</h2>
    <div class="info-section">
        <ul>
            <li><strong>Telegram:</strong> <a href="https://t.me/quantium_cheats" target="_blank" style="color:#26a5e4;">@quantium_cheats</a> — новости и обновления</li>
        </ul>
    </div>

    <!-- FOOTER -->
    <div class="footer">
        <p>Quantium Cheats · Counter-Strike 2 · BETA V0.1</p>
        <p style="margin-top:4px;">
            <a href="#">Политика конфиденциальности</a> · 
            <a href="#">Условия использования</a>
        </p>
    </div>

</div>
</body>
</html>
