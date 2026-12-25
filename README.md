# menu
<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>منيو المطعم</title>
  <style>
    :root {
      --bg: #faf7f2;
      --card: #ffffff;
      --text: #1e1b18;
      --muted: #6b625b;
      --accent: #b45309;
      --accent-dark: #92400e;
      --border: #e7e0d6;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 92px;
    }
    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(250, 247, 242, 0.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      padding: 16px;
    }
    .wrap { max-width: 960px; margin: 0 auto; }
    h1 { margin: 0 0 4px; font-size: 1.5rem; }
    .subtitle { margin: 0 0 12px; color: var(--muted); font-size: 0.95rem; }
    .controls { display: flex; gap: 10px; flex-wrap: wrap; }
    input[type="search"] {
      flex: 1 1 220px;
      padding: 10px 14px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: #fff;
      font-size: 0.95rem;
    }
    .cats { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 2px; }
    .cat-btn {
      border: 1px solid var(--border);
      background: #fff;
      color: var(--text);
      padding: 8px 14px;
      border-radius: 999px;
      cursor: pointer;
      white-space: nowrap;
      font-size: 0.9rem;
    }
    .cat-btn.active {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }
    main { padding: 20px 16px; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 16px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }
    .card img {
      width: 100%;
      height: 165px;
      object-fit: cover;
      background: #efeae2;
    }
    .card-body { padding: 14px; display: flex; flex-direction: column; flex: 1; }
    .row { display: flex; justify-content: space-between; gap: 8px; align-items: baseline; }
    .title { margin: 0; font-size: 1.05rem; }
    .price { font-weight: 700; color: var(--accent-dark); white-space: nowrap; }
    .desc { margin: 8px 0 14px; color: var(--muted); font-size: 0.9rem; line-height: 1.45; flex: 1; }
    .qty-box { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
    .qty-btn {
      width: 34px; height: 34px; border-radius: 8px;
      border: 1px solid var(--border); background: var(--bg);
      font-size: 1.1rem; cursor: pointer; font-weight: 700;
    }
    .qty-btn.primary { background: var(--accent); color: #fff; border-color: var(--accent); }
    .cart-bar {
      position: fixed;
      left: 0; right: 0; bottom: 0;
      background: #1e1b18;
      color: #fff;
      padding: 12px 16px;
      z-index: 20;
    }
    .cart-inner {
      max-width: 960px; margin: 0 auto;
      display: flex; justify-content: space-between; align-items: center; gap: 12px;
    }
    .wa-btn {
      background: #16a34a;
      color: #fff;
      border: 0;
      padding: 11px 18px;
      border-radius: 10px;
      font-weight: 700;
      cursor: pointer;
      font-size: 0.95rem;
    }
    .wa-btn:disabled { opacity: 0.45; cursor: not-allowed; }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <h1 id="shopName">اسم المكان</h1>
      <p class="subtitle" id="shopNote">اطلب مباشرة عبر واتساب بدون أي رسوم</p>
      <div class="controls">
        <input id="searchInput" type="search" placeholder="ابحث عن صنف..." />
        <div class="cats" id="catsBar"></div>
      </div>
    </div>
  </header>

  <main>
    <div class="wrap">
      <div class="grid" id="menuGrid"></div>
    </div>
  </main>

  <div class="cart-bar">
    <div class="wrap cart-inner">
      <div>
        <strong id="cartSummary">السلة فارغة</strong>
      </div>
      <button class="wa-btn" id="sendWaBtn" disabled>إرسال الطلب واتساب</button>
    </div>
  </div>

  <script>
    // عدّل البيانات دي حسب مكانك
    const CONFIG = {
      shopName: "ركن القهوة والمطبخ",
      shopNote: "توصيل سريع داخل المنطقة • الدفع عند الاستلام",
      whatsappPhone: "201000000000", // كود الدولة + الرقم بدون أصفار بادئة أو +
      currency: "ج.م"
    };

    const MENU_ITEMS = [
      {
        id: 1,
        name: "لاتيه ساخن",
        category: "مشروبات",
        price: 75,
        desc: "إسبريسو مزدوج مع حليب مبخر ناعم.",
        img: "https://images.unsplash.com/photo-1541167760496-162955ed8a9f?auto=format&fit=crop&w=600&q=70"
      },
      {
        id: 2,
        name: "برجر كلاسيك",
        category: "أطباق رئيسية",
        price: 190,
        desc: "لحم بقري مشوي مع صوص خاص وبطاطس.",
        img: "https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=600&q=70"
      },
      {
        id: 3,
        name: "تشيز كيك توت",
        category: "حلويات",
        price: 110,
        desc: "طبقة كريمية غنية مع صوص توت طازج.",
        img: "https://images.unsplash.com/photo-1533134242443-d4fd215305ad?auto=format&fit=crop&w=600&q=70"
      }
    ];

    const state = { category: "الكل", search: "", cart: {} };

    document.getElementById("shopName").textContent = CONFIG.shopName;
    document.getElementById("shopNote").textContent = CONFIG.shopNote;

    function renderCats() {
      const cats = ["الكل", ...new Set(MENU_ITEMS.map(i => i.category))];
      const bar = document.getElementById("catsBar");
      bar.innerHTML = "";
      cats.forEach(cat => {
        const btn = document.createElement("button");
        btn.className = "cat-btn" + (state.category === cat ? " active" : "");
        btn.textContent = cat;
        btn.onclick = () => { state.category = cat; renderCats(); renderGrid(); };
        bar.appendChild(btn);
      });
    }

    function changeQty(id, delta) {
      const next = (state.cart[id] || 0) + delta;
      if (next <= 0) delete state.cart[id];
      else state.cart[id] = next;
      renderGrid();
      renderCart();
    }

    function renderGrid() {
      const grid = document.getElementById("menuGrid");
      const q = state.search.trim().toLowerCase();
      const filtered = MENU_ITEMS.filter(item => {
        const matchCat = state.category === "الكل" || item.category === state.category;
        const matchSearch = !q || item.name.toLowerCase().includes(q) || item.desc.toLowerCase().includes(q);
        return matchCat && matchSearch;
      });

      grid.innerHTML = filtered.map(item => {
        const qty = state.cart[item.id] || 0;
        return `
          <article class="card">
            <img src="${item.img}" alt="${item.name}" loading="lazy" />
            <div class="card-body">
              <div class="row">
                <h2 class="title">${item.name}</h2>
                <span class="price">${item.price} ${CONFIG.currency}</span>
              </div>
              <p class="desc">${item.desc}</p>
              <div class="qty-box">
                <button class="qty-btn" onclick="changeQty(${item.id}, -1)">-</button>
                <strong>${qty}</strong>
                <button class="qty-btn primary" onclick="changeQty(${item.id}, 1)">+</button>
              </div>
            </div>
          </article>
        `;
      }).join("") || "<p>لا توجد أصناف مطابقة.</p>";
    }

    function renderCart() {
      const entries = Object.entries(state.cart);
      const btn = document.getElementById("sendWaBtn");
      const summary = document.getElementById("cartSummary");

      if (!entries.length) {
        summary.textContent = "السلة فارغة";
        btn.disabled = true;
        return;
      }

      let total = 0;
      let count = 0;
      const lines = entries.map(([id, qty]) => {
        const item = MENU_ITEMS.find(i => i.id === Number(id));
        const sub = item.price * qty;
        total += sub;
        count += qty;
        return `• ${item.name} × ${qty} = ${sub} ${CONFIG.currency}`;
      });

      summary.textContent = `${count} أصناف — الإجمالي: ${total} ${CONFIG.currency}`;
      btn.disabled = false;
      btn.onclick = () => {
        const text = encodeURIComponent(
          `مرحباً ${CONFIG.shopName}، أود طلب:\n${lines.join("\n")}\nالإجمالي: ${total} ${CONFIG.currency}`
        );
        window.open(`https://wa.me/${CONFIG.whatsappPhone}?text=${text}`, "_blank");
      };
    }

    document.getElementById("searchInput").addEventListener("input", e => {
      state.search = e.target.value;
      renderGrid();
    });

    renderCats();
    renderGrid();
    renderCart();
  </script>
</body>
</html>
