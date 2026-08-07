<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BOOMBAP.GROOVE - Menu Minuman</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;700;900&family=Montserrat:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #0b0205;
            --card-bg: rgba(35, 8, 16, 0.7);
            --primary-maroon: #800020;
            --accent-pink: #ff6b8b;
            --gold-accent: #d4af37;
            --gold-light: #f3e5ab;
            --text-light: #f8f8f8;
            --text-muted: #b3a0a6;
            --glass-border: rgba(255, 107, 139, 0.2);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--bg-color);
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(128, 0, 32, 0.35) 0%, transparent 40%),
                radial-gradient(circle at 90% 80%, rgba(255, 107, 139, 0.2) 0%, transparent 40%);
            background-attachment: fixed;
            color: var(--text-light);
            min-height: 100vh;
            padding-bottom: 60px;
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header Section */
        header {
            text-align: center;
            padding: 60px 20px 40px;
            position: relative;
        }

        .header-subtitle {
            font-family: 'Montserrat', sans-serif;
            font-size: 0.9rem;
            letter-spacing: 6px;
            text-transform: uppercase;
            color: var(--accent-pink);
            margin-bottom: 10px;
            font-weight: 600;
        }

        .brand-title {
            font-family: 'Cinzel', serif;
            font-size: 3.5rem;
            font-weight: 900;
            letter-spacing: 4px;
            background: linear-gradient(135deg, #ffffff 0%, var(--accent-pink) 50%, var(--gold-accent) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-transform: uppercase;
            text-shadow: 0 10px 20px rgba(0,0,0,0.5);
            margin-bottom: 15px;
        }

        .header-tagline {
            color: var(--text-muted);
            font-size: 1rem;
            font-weight: 300;
            letter-spacing: 2px;
            max-width: 600px;
            margin: 0 auto;
        }

        .divider {
            height: 2px;
            width: 80px;
            background: linear-gradient(90deg, transparent, var(--gold-accent), transparent);
            margin: 25px auto 0;
        }

        /* Grid Layout */
        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }

        /* Card Style */
        .drink-card {
            background: var(--card-bg);
            border: 1px solid var(--glass-border);
            border-radius: 16px;
            overflow: hidden;
            backdrop-filter: blur(10px);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            display: flex;
            flex-direction: column;
            position: relative;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .drink-card:hover {
            transform: translateY(-10px);
            border-color: var(--accent-pink);
            box-shadow: 0 15px 35px rgba(255, 107, 139, 0.25), 0 0 15px rgba(128, 0, 32, 0.4);
        }

        .card-image-wrapper {
            width: 100%;
            height: 260px;
            overflow: hidden;
            position: relative;
            background: radial-gradient(circle, rgba(128,0,32,0.4) 0%, rgba(11,2,5,0.8) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .drink-img {
            max-height: 100%;
            max-width: 100%;
            object-fit: contain;
            filter: drop-shadow(0 10px 15px rgba(0,0,0,0.7));
            transition: transform 0.5s ease;
        }

        .drink-card:hover .drink-img {
            transform: scale(1.08) rotate(2deg);
        }

        .badge {
            position: absolute;
            top: 15px;
            right: 15px;
            background: linear-gradient(135deg, var(--primary-maroon), var(--accent-pink));
            color: #fff;
            font-size: 0.7rem;
            font-weight: 700;
            padding: 6px 12px;
            border-radius: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
        }

        .card-content {
            padding: 25px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .drink-title {
            font-family: 'Cinzel', serif;
            font-size: 1.4rem;
            color: var(--text-light);
            margin-bottom: 8px;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .drink-desc {
            font-size: 0.85rem;
            color: var(--text-muted);
            line-height: 1.5;
            margin-bottom: 20px;
            flex-grow: 1;
        }

        .card-footer {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-top: 1px solid rgba(255, 255, 255, 0.08);
            padding-top: 15px;
            margin-top: auto;
        }

        .price-tag {
            display: flex;
            flex-direction: column;
        }

        .price-label {
            font-size: 0.7rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .price-amount {
            font-family: 'Cinzel', serif;
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--gold-light);
        }

        .order-btn {
            background: linear-gradient(135deg, var(--primary-maroon) 0%, var(--accent-pink) 100%);
            color: #fff;
            border: none;
            padding: 10px 20px;
            border-radius: 8px;
            font-family: 'Montserrat', sans-serif;
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 1px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(128, 0, 32, 0.4);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .order-btn:hover {
            opacity: 0.95;
            box-shadow: 0 6px 20px rgba(255, 107, 139, 0.5);
            transform: scale(1.03);
        }

        /* Modal Payment Styles */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(5, 1, 3, 0.85);
            backdrop-filter: blur(8px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            opacity: 0;
            visibility: hidden;
            transition: all 0.3s ease;
        }

        .modal-overlay.active {
            opacity: 1;
            visibility: visible;
        }

        .modal-container {
            background: linear-gradient(145deg, #18050b, #2a0a14);
            border: 1px solid var(--accent-pink);
            border-radius: 20px;
            width: 90%;
            max-width: 480px;
            padding: 30px;
            position: relative;
            box-shadow: 0 20px 50px rgba(0,0,0,0.8), 0 0 30px rgba(255, 107, 139, 0.2);
            transform: scale(0.9);
            transition: transform 0.3s ease;
        }

        .modal-overlay.active .modal-container {
            transform: scale(1);
        }

        .close-btn {
            position: absolute;
            top: 20px;
            right: 20px;
            background: none;
            border: none;
            color: var(--text-muted);
            font-size: 1.5rem;
            cursor: pointer;
            transition: color 0.2s;
        }

        .close-btn:hover {
            color: var(--accent-pink);
        }

        .modal-header {
            text-align: center;
            margin-bottom: 25px;
        }

        .modal-title {
            font-family: 'Cinzel', serif;
            font-size: 1.5rem;
            color: var(--gold-light);
            margin-bottom: 5px;
        }

        .modal-subtitle {
            font-size: 0.85rem;
            color: var(--text-muted);
        }

        .order-summary {
            background: rgba(0,0,0,0.3);
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 15px;
            border: 1px solid rgba(255,255,255,0.05);
        }

        .summary-img {
            width: 60px;
            height: 60px;
            object-fit: contain;
        }

        .summary-details h4 {
            font-family: 'Cinzel', serif;
            font-size: 1.1rem;
            color: #fff;
        }

        .summary-details p {
            font-size: 0.95rem;
            color: var(--accent-pink);
            font-weight: 600;
        }

        .form-group {
            margin-bottom: 18px;
        }

        .form-group label {
            display: block;
            font-size: 0.8rem;
            color: var(--text-muted);
            margin-bottom: 6px;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .form-control {
            width: 100%;
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,107,139,0.3);
            border-radius: 8px;
            padding: 12px 15px;
            color: #fff;
            font-family: 'Montserrat', sans-serif;
            font-size: 0.9rem;
            outline: none;
            transition: border-color 0.3s;
        }

        .form-control:focus {
            border-color: var(--accent-pink);
            background: rgba(255,255,255,0.08);
        }

        .payment-methods {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-top: 8px;
        }

        .method-option {
            background: rgba(255,255,255,0.05);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 8px;
            padding: 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s;
        }

        .method-option:hover, .method-option.selected {
            border-color: var(--accent-pink);
            background: rgba(255, 107, 139, 0.15);
        }

        .method-option span {
            font-size: 0.75rem;
            display: block;
            margin-top: 4px;
            color: var(--text-light);
        }

        .pay-now-btn {
            width: 100%;
            background: linear-gradient(135deg, var(--gold-accent), var(--gold-light));
            color: #0b0205;
            border: none;
            padding: 14px;
            border-radius: 10px;
            font-weight: 700;
            font-size: 1rem;
            letter-spacing: 1px;
            text-transform: uppercase;
            cursor: pointer;
            margin-top: 15px;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .pay-now-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(212, 175, 55, 0.4);
        }

        /* Success Message */
        .success-box {
            text-align: center;
            display: none;
            padding: 20px 0;
        }

        .success-icon {
            font-size: 3.5rem;
            color: #4E4;
            margin-bottom: 15px;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .brand-title {
                font-size: 2.3rem;
            }
            .header-subtitle {
                font-size: 0.75rem;
            }
            .menu-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- Header Section -->
        <header>
            <div class="header-subtitle">VIP Houseparty Lounge</div>
            <h1 class="brand-title">BOOMBAP.GROOVE</h1>
            <p class="header-tagline">Exclusive Beverage Selection & Premium Vibe</p>
            <div class="divider"></div>
        </header>

        <!-- Menu Section -->
        <main class="menu-grid">

            <!-- Item 1: Atlas -->
            <div class="drink-card">
                <span class="badge">Popular</span>
                <div class="card-image-wrapper">
                    <!-- SVG Placeholder Bottle -->
                    <svg class="drink-img" viewBox="0 0 100 240" width="120" height="200">
                        <path d="M40,20 L60,20 L60,40 L65,60 L65,210 C65,220 55,225 50,225 C45,225 35,220 35,210 L35,60 L40,40 Z" fill="#111" stroke="#d4af37" stroke-width="2"/>
                        <rect x="42" y="10" width="16" height="10" fill="#d4af37" rx="2"/>
                        <rect x="37" y="90" width="26" height="70" fill="#222" rx="3" stroke="#d4af37" stroke-width="1"/>
                        <text x="50" y="120" font-family="'Cinzel', serif" font-size="8" fill="#d4af37" text-anchor="middle" font-weight="bold">ATLAS</text>
                        <text x="50" y="135" font-family="'Montserrat', sans-serif" font-size="5" fill="#fff" text-anchor="middle">WHISKEY</text>
                    </svg>
                </div>
                <div class="card-content">
                    <h2 class="drink-title">Atlas Whisky</h2>
                    <p class="drink-desc">Whisky dengan citarasa kaya, aroma kayu ek yang kaya, dan sentuhan karamel yang lembut untuk malam pesta yang berkelas.</p>
                    <div class="card-footer">
                        <div class="price-tag">
                            <span class="price-label">Harga</span>
                            <span class="price-amount">Rp 650.000</span>
                        </div>
                        <button class="order-btn" onclick="openPayment('Atlas Whisky', 'Rp 650.000', 'ATLAS')">
                            Pesan
                        </button>
                    </div>
                </div>
            </div>

            <!-- Item 2: Jameson -->
            <div class="drink-card">
                <span class="badge">Smooth</span>
                <div class="card-image-wrapper">
                    <svg class="drink-img" viewBox="0 0 100 240" width="120" height="200">
                        <path d="M40,20 L60,20 L60,40 L65,60 L65,210 C65,220 55,225 50,225 C45,225 35,220 35,210 L35,60 L40,40 Z" fill="#0a3a18" stroke="#ff6b8b" stroke-width="1.5"/>
                        <rect x="42" y="10" width="16" height="10" fill="#ff6b8b" rx="2"/>
                        <rect x="37" y="85" width="26" height="75" fill="#f4e8c1" rx="2"/>
                        <text x="50" y="115" font-family="'Cinzel', serif" font-size="7" fill="#0a3a18" text-anchor="middle" font-weight="bold">JAMESON</text>
                        <text x="50" y="130" font-family="'Montserrat', sans-serif" font-size="4.5" fill="#800020" text-anchor="middle">IRISH WHISKEY</text>
                    </svg>
                </div>
                <div class="card-content">
                    <h2 class="drink-title">Jameson Irish Whiskey</h2>
                    <p class="drink-desc">Triple-distilled Irish Whiskey yang sangat halus dengan keseimbangan sempurna antara rasa buah, floral, dan sentuhan vanila.</p>
                    <div class="card-footer">
                        <div class="price-tag">
                            <span class="price-label">Harga</span>
                            <span class="price-amount">Rp 750.000</span>
                        </div>
                        <button class="order-btn" onclick="openPayment('Jameson Irish Whiskey', 'Rp 750.000', 'JAMESON')">
                            Pesan
                        </button>
                    </div>
                </div>
            </div>

            <!-- Item 3: Gordon's Pink -->
            <div class="drink-card">
                <span class="badge">Favorite</span>
                <div class="card-image-wrapper">
                    <svg class="drink-img" viewBox="0 0 100 240" width="120" height="200">
                        <path d="M40,20 L60,20 L60,40 L65,60 L65,210 C65,220 55,225 50,225 C45,225 35,220 35,210 L35,60 L40,40 Z" fill="#e85d75" opacity="0.85" stroke="#fff" stroke-width="1"/>
                        <rect x="42" y="10" width="16" height="10" fill="#fff" rx="2"/>
                        <rect x="37" y="85" width="26" height="75" fill="#ffffff" opacity="0.9" rx="2"/>
                        <text x="50" y="110" font-family="'Cinzel', serif" font-size="6.5" fill="#800020" text-anchor="middle" font-weight="bold">GORDON'S</text>
                        <text x="50" y="122" font-family="'Montserrat', sans-serif" font-size="5" fill="#e85d75" text-anchor="middle" font-weight="bold">PREMIUM PINK</text>
                    </svg>
                </div>
                <div class="card-content">
                    <h2 class="drink-title">Gordon's Pink Gin</h2>
                    <p class="drink-desc">Rasa manis alami dari buah raspberry dan redcurrant segar berpadu sempurna dengan juniper berkualitas tinggi.</p>
                    <div class="card-footer">
                        <div class="price-tag">
                            <span class="price-label">Harga</span>
                            <span class="price-amount">Rp 680.000</span>
                        </div>
                        <button class="order-btn" onclick="openPayment('Gordon's Pink Gin', 'Rp 680.000', 'GORDON'S')">
                            Pesan
                        </button>
                    </div>
                </div>
            </div>

            <!-- Item 4: Clase Azul -->
            <div class="drink-card">
                <span class="badge">Ultra Luxury</span>
                <div class="card-image-wrapper">
                    <svg class="drink-img" viewBox="0 0 100 240" width="120" height="200">
                        <!-- Ceramic Bottle Shape -->
                        <path d="M42,15 L58,15 L56,50 L68,100 L68,210 C68,222 58,228 50,228 C42,228 32,222 32,210 L32,100 L44,50 Z" fill="#fcfcfc" stroke="#1d4ed8" stroke-width="2"/>
                        <!-- Blue Feathery Pattern -->
                        <path d="M50,110 Q40,130 35,150 Q50,140 50,110 Z" fill="#1d4ed8"/>
                        <path d="M50,110 Q60,130 65,150 Q50,140 50,110 Z" fill="#1d4ed8"/>
                        <path d="M50,150 Q40,170 35,190 Q50,180 50,150 Z" fill="#1d4ed8"/>
                        <path d="M50,150 Q60,170 65,190 Q50,180 50,150 Z" fill="#1d4ed8"/>
                        <circle cx="50" cy="30" r="8" fill="#d4af37"/>
                        <text x="50" y="85" font-family="'Cinzel', serif" font-size="6" fill="#1d4ed8" text-anchor="middle" font-weight="bold">CLASE AZUL</text>
                    </svg>
                </div>
                <div class="card-content">
                    <h2 class="drink-title">Clase Azul Reposado</h2>
                    <p class="drink-desc">Tequila ultra-premium dalam botol keramik buatan tangan. Rasa vanilla, hazelnut, dan sentuhan agave panggang yang mewah.</p>
                    <div class="card-footer">
                        <div class="price-tag">
                            <span class="price-label">Harga</span>
                            <span class="price-amount">Rp 4.200.000</span>
                        </div>
                        <button class="order-btn" onclick="openPayment('Clase Azul Reposado', 'Rp 4.200.000', 'AZUL')">
                            Pesan
                        </button>
                    </div>
                </div>
            </div>

            <!-- Item 5: Captain Morgan -->
            <div class="drink-card">
                <span class="badge">Party Essential</span>
                <div class="card-image-wrapper">
                    <svg class="drink-img" viewBox="0 0 100 240" width="120" height="200">
                        <path d="M40,20 L60,20 L60,40 L65,60 L65,210 C65,220 55,225 50,225 C45,225 35,220 35,210 L35,60 L40,40 Z" fill="#a03000" opacity="0.9" stroke="#d4af37" stroke-width="1.5"/>
                        <rect x="42" y="10" width="16" height="10" fill="#800020" rx="2"/>
                        <rect x="37" y="85" width="26" height="75" fill="#f5e0b3" rx="2"/>
                        <text x="50" y="110" font-family="'Cinzel', serif" font-size="6" fill="#800020" text-anchor="middle" font-weight="bold">CAPTAIN</text>
                        <text x="50" y="120" font-family="'Cinzel', serif" font-size="6" fill="#800020" text-anchor="middle" font-weight="bold">MORGAN</text>
                        <text x="50" y="132" font-family="'Montserrat', sans-serif" font-size="4" fill="#a03000" text-anchor="middle">SPICED RUM</text>
                    </svg>
                </div>
                <div class="card-content">
                    <h2 class="drink-title">Captain Morgan Spiced Rum</h2>
                    <p class="drink-desc">Rum kaya rempah dengan aroma vanila hangat, rempah-rempah alami, dan sedikit sentuhan kayu manis. Sempurna untuk dikombinasikan.</p>
                    <div class="card-footer">
                        <div class="price-tag">
                            <span class="price-label">Harga</span>
                            <span class="price-amount">Rp 450.000</span>
                        </div>
                        <button class="order-btn" onclick="openPayment('Captain Morgan Spiced Rum', 'Rp 450.000', 'CAPTAIN')">
                            Pesan
                        </button>
                    </div>
                </div>
            </div>

        </main>
    </div>

    <!-- Modal Pembayaran -->
    <div class="modal-overlay" id="paymentModal">
        <div class="modal-container">
            <button class="close-btn" onclick="closePayment()">&times;</button>
            
            <div id="modalFormContent">
                <div class="modal-header">
                    <h3 class="modal-title">Checkout Pesanan</h3>
                    <p class="modal-subtitle">Selesaikan pembayaran untuk konfirmasi pesanan Anda</p>
                </div>

                <div class="order-summary">
                    <div id="summaryImgContainer">
                        <!-- SVG / Icon Placeholder -->
                    </div>
                    <div class="summary-details">
                        <h4 id="orderDrinkName">Nama Minuman</h4>
                        <p id="orderDrinkPrice">Rp 0</p>
                    </div>
                </div>

                <form onsubmit="processPayment(event)">
                    <div class="form-group">
                        <label for="buyerName">Nama / No. Meja (VIP Area)</label>
                        <input type="text" id="buyerName" class="form-control" placeholder="Contoh: Alex - Meja 03" required>
                    </div>

                    <div class="form-group">
                        <label>Metode Pembayaran</label>
                        <div class="payment-methods">
                            <div class="method-option selected" onclick="selectPayment(this)">
                                💳 <span>QRIS</span>
                            </div>
                            <div class="method-option" onclick="selectPayment(this)">
                                🏦 <span>Transfer</span>
                            </div>
                            <div class="method-option" onclick="selectPayment(this)">
                                💵 <span>Cash VIP</span>
                            </div>
                        </div>
                    </div>

                    <button type="submit" class="pay-now-btn">Bayar Sekarang</button>
                </form>
            </div>

            <!-- Success Screen -->
            <div class="success-box" id="successContent">
                <div class="success-icon">✓</div>
                <h3 class="modal-title" style="color:#fff;">Pesanan Diterima!</h3>
                <p class="modal-subtitle" style="margin-top: 10px; line-height: 1.6;">
                    Terima kasih! Minuman Anda sedang disiapkan dan akan segera diantarkan ke meja Anda.<br>
                    <strong style="color: var(--accent-pink);">Enjoy the BOOMBAP.GROOVE vibe! 🔥</strong>
                </p>
                <button class="pay-now-btn" style="margin-top:25px;" onclick="closePayment()">Kembali ke Menu</button>
            </div>
        </div>
    </div>

    <script>
        function openPayment(name, price, tag) {
            document.getElementById('orderDrinkName').innerText = name;
            document.getElementById('orderDrinkPrice').innerText = price;
            
            // Set simple icon
            document.getElementById('summaryImgContainer').innerHTML = 
                `<div style="width:50px; height:50px; background:rgba(255,107,139,0.2); border-radius:10px; display:flex; align-items:center; justify-content:center; color:var(--accent-pink); font-weight:bold; font-family:'Cinzel';">${tag}</div>`;

            // Reset views
            document.getElementById('modalFormContent').style.display = 'block';
            document.getElementById('successContent').style.display = 'none';

            // Show modal
            document.getElementById('paymentModal').classList.add('active');
        }

        function closePayment() {
            document.getElementById('paymentModal').classList.remove('active');
        }

        function selectPayment(element) {
            document.querySelectorAll('.method-option').forEach(el => el.classList.remove('selected'));
            element.classList.add('selected');
        }

        function processPayment(event) {
            event.preventDefault();
            // Simulate processing
            document.getElementById('modalFormContent').style.display = 'none';
            document.getElementById('successContent').style.display = 'block';
        }

        // Close modal when clicking overlay
        document.getElementById('paymentModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closePayment();
            }
        });
    </script>
</body>
</html>
