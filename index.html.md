<!DOCTYPE html>  
<html lang="ja">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>ゆりが丘祭り　ミニカフェオーダーシステム</title>  
  <script src="https://cdn.tailwindcss.com"></script>  
</head>  
<body class="bg-slate-100 text-slate-800 min-h-screen flex flex-col font-sans">  
  
  <!-- ヘッダー -->  
  <header class="bg-white shadow-sm sticky top-0 z-30 border-b border-slate-200">  
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">  
      <div class="flex items-center gap-3">  
        <h1 class="text-lg sm:text-xl font-bold text-slate-800">ゆりが丘祭り　ミニカフェオーダーシステム</h1>  
        <span id="syncStatus" class="text-xs px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-700 font-medium">接続中...</span>  
      </div>  
      <div class="flex items-center gap-2">  
        <div class="inline-flex rounded-lg bg-slate-100 p-1 border border-slate-200">  
          <button onclick="setView('split')" id="btn-split" class="px-3 py-1.5 text-sm font-medium rounded-md transition bg-white shadow-sm text-indigo-600">両方表示</button>  
          <button onclick="setView('customer')" id="btn-customer" class="px-3 py-1.5 text-sm font-medium rounded-md transition text-slate-600 hover:text-slate-900">客側</button>  
          <button onclick="setView('kitchen')" id="btn-kitchen" class="px-3 py-1.5 text-sm font-medium rounded-md transition text-slate-600 hover:text-slate-900">厨房側</button>  
        </div>  
        <button onclick="toggleSound()" id="soundBtn" class="px-3 py-1.5 text-sm font-medium rounded-lg border border-slate-200 bg-white hover:bg-slate-50 text-slate-700">  
          通知音: ON  
        </button>  
      </div>  
    </div>  
  </header>  
  
  <!-- メインコンテンツ -->  
  <main class="flex-1 max-w-7xl w-full mx-auto p-4 grid grid-cols-1 lg:grid-cols-2 gap-6 items-start">  
      
    <!-- 客側タブレット画面 -->  
    <section id="customerPanel" class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden flex flex-col">  
      <div class="bg-indigo-600 text-white px-5 py-3 flex items-center justify-between">  
        <h2 class="font-bold text-lg">客側オーダー画面</h2>  
        <div class="flex gap-1.5">  
          <button onclick="setCategory('all')" id="cat-all" class="px-3 py-1 text-xs font-bold rounded-full bg-white text-indigo-700">すべて</button>  
          <button onclick="setCategory('food')" id="cat-food" class="px-3 py-1 text-xs font-bold rounded-full bg-indigo-500 text-white hover:bg-indigo-400">フード</button>  
          <button onclick="setCategory('drink')" id="cat-drink" class="px-3 py-1 text-xs font-bold rounded-full bg-indigo-500 text-white hover:bg-indigo-400">ドリンク</button>  
        </div>  
      </div>  
  
      <!-- メニュー一覧 -->  
      <div id="menuGrid" class="p-4 grid grid-cols-2 sm:grid-cols-3 gap-3 bg-slate-50"></div>  
  
      <!-- カートエリア -->  
      <div class="p-4 border-t border-slate-200 bg-white">  
        <div class="flex items-center justify-between mb-2">  
          <h3 class="font-bold text-slate-700">ご注文カート</h3>  
          <span id="cartTotalCount" class="text-sm font-bold text-indigo-600">合計 0点</span>  
        </div>  
        <div id="cartList" class="space-y-2 mb-4 max-h-48 overflow-y-auto text-sm">  
          <p class="text-slate-400 text-center py-3">カートは空です</p>  
        </div>  
        <button onclick="submitOrder()" id="submitBtn" disabled class="w-full py-3.5 rounded-xl font-bold text-white bg-indigo-600 hover:bg-indigo-700 disabled:bg-slate-300 disabled:cursor-not-allowed transition shadow-sm text-base">  
          注文を確定する  
        </button>  
      </div>  
    </section>  
  
    <!-- 厨房モニター画面 -->  
    <section id="kitchenPanel" class="bg-slate-800 rounded-2xl shadow-sm border border-slate-700 overflow-hidden flex flex-col min-h-[400px]">  
      <div class="bg-slate-900 text-white px-5 py-3 flex items-center justify-between border-b border-slate-700">  
        <h2 class="font-bold text-lg">厨房モニター</h2>  
        <span id="kitchenCount" class="px-3 py-1 rounded-full bg-amber-500 text-slate-900 text-sm font-bold">残り注文 0件</span>  
      </div>  
      <div id="ordersList" class="p-4 grid grid-cols-1 sm:grid-cols-2 gap-3 flex-1 content-start">  
        <p class="text-slate-400 text-center py-10 col-span-full">現在の注文はありません</p>  
      </div>  
    </section>  
  
  </main>  
  
  <!-- トースト通知 -->  
  <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-slate-900 text-white px-5 py-3 rounded-full shadow-lg text-sm font-medium opacity-0 pointer-events-none transition-opacity duration-300 z-50">  
    注文を送信しました！  
  </div>  
  
  <!-- Firebase SDK (別端末リアルタイム同期用) -->  
  <script type="module">  
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";  
    import { getDatabase, ref, push, onValue, remove, runTransaction } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";  
  
    const firebaseConfig = {  
      databaseURL: "https://yurigaoka-fastival-default-rtdb.firebaseio.com"  
    };  
  
    const app = initializeApp(firebaseConfig);  
    const db = getDatabase(app);  
    const ordersRef = ref(db, 'orders');  
    const counterRef = ref(db, 'orderCounter');  
  
    const PRICE_LABEL = 'チケット無しの場合　10円';  
    const MENU_ITEMS = [  
      { id: 'f1', category: 'food', name: 'フランクフルト', priceLabel: PRICE_LABEL },  
      { id: 'd1', category: 'drink', name: '水', priceLabel: '' },  
      { id: 'd2', category: 'drink', name: 'カルピス', priceLabel: PRICE_LABEL },  
      { id: 'd3', category: 'drink', name: 'ソーダ', priceLabel: PRICE_LABEL },  
      { id: 'd4', category: 'drink', name: 'コーンスープ', priceLabel: PRICE_LABEL }  
    ];  
  
    let currentCategory = 'all';  
    let cart = {};  
    let soundEnabled = true;  
    let knownOrderKeys = new Set();  
    let isFirstLoad = true;  
    let ordersData = [];  
  
    // 接続ステータス表示  
    const syncStatusEl = document.getElementById('syncStatus');  
  
    // Firebaseから注文データをリアルタイム監視  
    onValue(ordersRef, (snapshot) => {  
      syncStatusEl.textContent = 'オンライン同期中';  
      syncStatusEl.className = 'text-xs px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-700 font-medium';  
  
      const val = snapshot.val() || {};  
      const entries = Object.entries(val).map(([key, data]) => ({ key, ...data }));  
      // 注文時刻の古い順（先着順）に並べる  
      entries.sort((a, b) => a.timestamp - b.timestamp);  
  
      // 新規注文が来たらチャイムを鳴らす  
      if (!isFirstLoad) {  
        const hasNew = entries.some(o => !knownOrderKeys.has(o.key));  
        if (hasNew && soundEnabled) {  
          playChime();  
        }  
      }  
      knownOrderKeys = new Set(entries.map(o => o.key));  
      isFirstLoad = false;  
  
      ordersData = entries;  
      renderKitchen();  
    }, (error) => {  
      console.error(error);  
      syncStatusEl.textContent = '接続エラー';  
      syncStatusEl.className = 'text-xs px-2.5 py-1 rounded-full bg-red-100 text-red-700 font-medium';  
    });  
  
    // 通知音（Web Audio API）  
    function playChime() {  
      try {  
        const ctx = new (window.AudioContext || window.webkitAudioContext)();  
        const osc = ctx.createOscillator();  
        const gain = ctx.createGain();  
        osc.type = 'sine';  
        osc.frequency.setValueAtTime(880, ctx.currentTime);  
        osc.frequency.setValueAtTime(1174.66, ctx.currentTime + 0.12);  
        gain.gain.setValueAtTime(0.15, ctx.currentTime);  
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.5);  
        osc.connect(gain);  
        gain.connect(ctx.destination);  
        osc.start();  
        osc.stop(ctx.currentTime + 0.5);  
      } catch (e) {}  
    }  
  
    // グローバル関数として登録  
    window.setView = (mode) => {  
      const cust = document.getElementById('customerPanel');  
      const kitch = document.getElementById('kitchenPanel');  
      const main = document.querySelector('main');  
  
      ['split', 'customer', 'kitchen'].forEach(m => {  
        const btn = document.getElementById(`btn-${m}`);  
        if (m === mode) {  
          btn.className = 'px-3 py-1.5 text-sm font-medium rounded-md transition bg-white shadow-sm text-indigo-600';  
        } else {  
          btn.className = 'px-3 py-1.5 text-sm font-medium rounded-md transition text-slate-600 hover:text-slate-900';  
        }  
      });  
  
      if (mode === 'split') {  
        cust.classList.remove('hidden');  
        kitch.classList.remove('hidden');  
        main.className = 'flex-1 max-w-7xl w-full mx-auto p-4 grid grid-cols-1 lg:grid-cols-2 gap-6 items-start';  
      } else if (mode === 'customer') {  
        cust.classList.remove('hidden');  
        kitch.classList.add('hidden');  
        main.className = 'flex-1 max-w-3xl w-full mx-auto p-4 grid grid-cols-1 gap-6 items-start';  
      } else {  
        cust.classList.add('hidden');  
        kitch.classList.remove('hidden');  
        main.className = 'flex-1 max-w-5xl w-full mx-auto p-4 grid grid-cols-1 gap-6 items-start';  
      }  
    };  
  
    window.toggleSound = () => {  
      soundEnabled = !soundEnabled;  
      document.getElementById('soundBtn').textContent = `通知音: ${soundEnabled ? 'ON' : 'OFF'}`;  
    };  
  
    window.setCategory = (cat) => {  
      currentCategory = cat;  
      ['all', 'food', 'drink'].forEach(c => {  
        const btn = document.getElementById(`cat-${c}`);  
        if (c === cat) {  
          btn.className = 'px-3 py-1 text-xs font-bold rounded-full bg-white text-indigo-700';  
        } else {  
          btn.className = 'px-3 py-1 text-xs font-bold rounded-full bg-indigo-500 text-white hover:bg-indigo-400';  
        }  
      });  
      renderMenu();  
    };  
  
    window.updateCart = (id, delta) => {  
      const next = (cart[id] || 0) + delta;  
      if (next <= 0) {  
        delete cart[id];  
      } else {  
        cart[id] = next;  
      }  
      renderMenu();  
      renderCart();  
    };  
  
    window.submitOrder = async () => {  
      const entries = Object.entries(cart);  
      if (entries.length === 0) return;  
  
      const btn = document.getElementById('submitBtn');  
      btn.disabled = true;  
      btn.textContent = '送信中...';  
  
      try {  
        // 注文番号を1つ増やす  
        const tx = await runTransaction(counterRef, (curr) => (curr || 0) + 1);  
        const orderNumber = tx.snapshot.val();  
  
        const items = entries.map(([id, qty]) => {  
          const item = MENU_ITEMS.find(m => m.id === id);  
          return { id: item.id, name: item.name, qty };  
        });  
  
        await push(ordersRef, {  
          orderNumber,  
          items,  
          timestamp: Date.now()  
        });  
  
        cart = {};  
        renderMenu();  
        renderCart();  
        showToast(`注文 #${orderNumber} を厨房に送信しました！`);  
      } catch (err) {  
        alert('送信に失敗しました。ネットワークやFirebaseのルールを確認してください。');  
        console.error(err);  
      } finally {  
        btn.textContent = '注文を確定する';  
        renderCart();  
      }  
    };  
  
    window.completeOrder = async (key) => {  
      try {  
        await remove(ref(db, `orders/${key}`));  
      } catch (err) {  
        alert('消去に失敗しました。');  
        console.error(err);  
      }  
    };  
  
    function showToast(msg) {  
      const toast = document.getElementById('toast');  
      toast.textContent = msg;  
      toast.classList.remove('opacity-0');  
      setTimeout(() => toast.classList.add('opacity-0'), 2500);  
    }  
  
    function renderMenu() {  
      const grid = document.getElementById('menuGrid');  
      const items = currentCategory === 'all'  
        ? MENU_ITEMS  
        : MENU_ITEMS.filter(m => m.category === currentCategory);  
  
      grid.innerHTML = items.map(item => {  
        const qty = cart[item.id] || 0;  
        return `  
          <div class="bg-white rounded-xl p-3.5 border border-slate-200 shadow-sm flex flex-col justify-between gap-3">  
            <div>  
              <h4 class="font-bold text-slate-800 text-base leading-snug">${item.name}</h4>  
              ${item.priceLabel ? `<p class="text-xs text-slate-500 mt-1">${item.priceLabel}</p>` : ''}  
            </div>  
            ${qty === 0 ? `  
              <button onclick="updateCart('${item.id}', 1)" class="w-full py-2 rounded-lg bg-indigo-50 hover:bg-indigo-100 text-indigo-700 font-bold text-sm transition">  
                追加  
              </button>  
            ` : `  
              <div class="flex items-center justify-between bg-indigo-50 rounded-lg p-1">  
                <button onclick="updateCart('${item.id}', -1)" class="w-8 h-8 rounded-md bg-white text-indigo-700 font-bold shadow-sm">-</button>  
                <span class="font-bold text-indigo-900">${qty}</span>  
                <button onclick="updateCart('${item.id}', 1)" class="w-8 h-8 rounded-md bg-indigo-600 text-white font-bold shadow-sm">+</button>  
              </div>  
            `}  
          </div>  
        `;  
      }).join('');  
    }  
  
    function renderCart() {  
      const list = document.getElementById('cartList');  
      const totalEl = document.getElementById('cartTotalCount');  
      const btn = document.getElementById('submitBtn');  
      const entries = Object.entries(cart);  
  
      const totalQty = entries.reduce((sum, [, qty]) => sum + qty, 0);  
      totalEl.textContent = `合計 ${totalQty}点`;  
      btn.disabled = totalQty === 0;  
  
      if (entries.length === 0) {  
        list.innerHTML = '<p class="text-slate-400 text-center py-3">カートは空です</p>';  
        return;  
      }  
  
      list.innerHTML = entries.map(([id, qty]) => {  
        const item = MENU_ITEMS.find(m => m.id === id);  
        return `  
          <div class="flex items-center justify-between bg-slate-50 px-3 py-2 rounded-lg border border-slate-100">  
            <div>  
              <div class="font-bold text-slate-800">${item.name}</div>  
              ${item.priceLabel ? `<div class="text-xs text-slate-500">${item.priceLabel}</div>` : ''}  
            </div>  
            <div class="flex items-center gap-2">  
              <button onclick="updateCart('${id}', -1)" class="w-7 h-7 rounded bg-white border border-slate-200 font-bold text-slate-600">-</button>  
              <span class="w-5 text-center font-bold">${qty}</span>  
              <button onclick="updateCart('${id}', 1)" class="w-7 h-7 rounded bg-indigo-600 text-white font-bold">+</button>  
            </div>  
          </div>  
        `;  
      }).join('');  
    }  
  
    function formatTime(ts) {  
      const d = new Date(ts);  
      return `${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`;  
    }  
  
    function formatElapsed(ts) {  
      const diff = Math.max(0, Math.floor((Date.now() - ts) / 1000));  
      const m = Math.floor(diff / 60);  
      const s = diff % 60;  
      return `${m}:${String(s).padStart(2, '0')}`;  
    }  
  
    function renderKitchen() {  
      const container = document.getElementById('ordersList');  
      const countEl = document.getElementById('kitchenCount');  
      countEl.textContent = `残り注文 ${ordersData.length}件`;  
  
      if (ordersData.length === 0) {  
        container.innerHTML = '<p class="text-slate-400 text-center py-10 col-span-full">現在の注文はありません</p>';  
        return;  
      }  
  
      container.innerHTML = ordersData.map(order => `  
        <div class="bg-slate-700 rounded-xl p-4 border border-slate-600 flex flex-col justify-between gap-3">  
          <div>  
            <div class="flex items-center justify-between border-b border-slate-600 pb-2 mb-3">  
              <span class="text-xl font-black text-amber-400">#${order.orderNumber}</span>  
              <div class="text-right text-xs text-slate-300">  
                <div>${formatTime(order.timestamp)}</div>  
                <div class="font-mono text-amber-200 font-bold" data-ts="${order.timestamp}">経過 ${formatElapsed(order.timestamp)}</div>  
              </div>  
            </div>  
            <ul class="space-y-2">  
              ${order.items.map(it => `  
                <li class="flex items-center justify-between text-white text-lg font-bold">  
                  <span>${it.name}</span>  
                  <span class="bg-slate-900 text-amber-300 px-2.5 py-0.5 rounded-lg">× ${it.qty}</span>  
                </li>  
              `).join('')}  
            </ul>  
          </div>  
          <button onclick="completeOrder('${order.key}')" class="w-full py-2.5 mt-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm transition">  
            完了（消去）  
          </button>  
        </div>  
      `).join('');  
    }  
  
    // 経過時間を1秒ごとに更新  
    setInterval(() => {  
      document.querySelectorAll('[data-ts]').forEach(el => {  
        const ts = Number(el.getAttribute('data-ts'));  
        el.textContent = `経過 ${formatElapsed(ts)}`;  
      });  
    }, 1000);  
  
    // 初期描画  
    renderMenu();  
    renderCart();  
  </script>  
</body>  
</html>  
