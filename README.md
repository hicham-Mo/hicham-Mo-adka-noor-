# hicham-Mo-adka-noor-<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>أضكا نور — المساعد المعرفي العربي</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Tajawal:wght@300;400;500;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #04050a;
  --s1: #080c14;
  --s2: #0c1220;
  --border: #162030;
  --border2: #1e2f45;
  --text: #dce4f0;
  --muted: #4a607a;
  --muted2: #688099;
  --gold: #c9a84c;
  --gold2: #e8c76a;
  --teal: #00c4a0;
  --blue: #3a8fff;
  --purple: #9966ff;
}
* { margin:0; padding:0; box-sizing:border-box; }
body { background:var(--bg); color:var(--text); font-family:'Tajawal',sans-serif; height:100vh; display:flex; flex-direction:column; overflow:hidden; }

body::before {
  content:''; position:fixed; inset:0;
  background:radial-gradient(ellipse 80% 50% at 50% 0%, rgba(201,168,76,.04) 0%, transparent 60%);
  pointer-events:none; z-index:0;
}

.header {
  padding:14px 28px; background:rgba(4,5,10,.9); backdrop-filter:blur(20px);
  border-bottom:1px solid var(--border); display:flex; align-items:center;
  justify-content:space-between; flex-shrink:0; position:relative; z-index:10;
}
.logo { display:flex; align-items:center; gap:12px; }
.logo-orb {
  width:38px; height:38px; border-radius:50%;
  background:radial-gradient(circle at 35% 35%, var(--gold2), var(--gold), #8b6010);
  box-shadow:0 0 20px rgba(201,168,76,.4); display:flex; align-items:center;
  justify-content:center; font-size:.9rem; animation:orb-pulse 3s infinite;
}
@keyframes orb-pulse {
  0%,100%{box-shadow:0 0 20px rgba(201,168,76,.4)}
  50%{box-shadow:0 0 35px rgba(201,168,76,.7)}
}
.logo-text { font-family:'Amiri',serif; }
.logo-ar { font-size:1.2rem; color:var(--gold2); font-weight:700; }
.logo-en { font-size:.7rem; color:var(--muted2); letter-spacing:.08em; margin-top:-2px; }

.header-center { display:flex; gap:6px; }
.domain-tab {
  padding:6px 14px; border-radius:6px; border:1px solid var(--border2);
  background:transparent; color:var(--muted2); font-size:.75rem; font-weight:700;
  cursor:pointer; font-family:'Tajawal',sans-serif; transition:all .2s;
}
.domain-tab.active { background:rgba(201,168,76,.12); border-color:var(--gold); color:var(--gold); }
.domain-tab:hover:not(.active) { color:var(--text); border-color:var(--muted); }
.domain-tab.verify-tab.active { background:rgba(0,196,160,.12); border-color:var(--teal); color:var(--teal); }

.verify-banner {
  padding:8px 28px; background:rgba(0,196,160,.07); border-bottom:1px solid rgba(0,196,160,.25);
  color:var(--teal); font-size:.76rem; text-align:center; flex-shrink:0; line-height:1.5;
}
.classify-row { margin-bottom:7px; }
.classify-badge {
  display:inline-block; padding:3px 11px; border-radius:20px; font-size:.7rem; font-weight:800;
}
.badge-confirmed { background:rgba(0,196,160,.13); color:var(--teal); border:1px solid rgba(0,196,160,.4); }
.badge-disputed { background:rgba(201,168,76,.13); color:var(--gold2); border:1px solid rgba(201,168,76,.4); }
.badge-opinion { background:rgba(153,102,255,.13); color:var(--purple); border:1px solid rgba(153,102,255,.4); }

.api-setup { display:flex; align-items:center; gap:8px; }
.api-dot { width:7px; height:7px; border-radius:50%; background:var(--teal); box-shadow:0 0 8px var(--teal); animation:blink 2s infinite; }
@keyframes blink{0%,100%{opacity:1}50%{opacity:.4}}
.api-label { font-size:.72rem; color:var(--muted2); }
.btn-key {
  padding:5px 12px; border-radius:5px; border:1px solid var(--border2);
  background:transparent; color:var(--muted2); font-size:.72rem; cursor:pointer;
  font-family:'Tajawal',sans-serif; transition:all .2s;
}
.btn-key:hover { border-color:var(--gold); color:var(--gold); }

.app { display:flex; flex:1; overflow:hidden; position:relative; z-index:1; }

.sidebar {
  width:240px; background:var(--s1); border-left:1px solid var(--border);
  display:flex; flex-direction:column; overflow:hidden; flex-shrink:0;
}
.sb-top { padding:16px; border-bottom:1px solid var(--border); }
.sb-search {
  width:100%; padding:8px 12px; background:var(--bg); border:1px solid var(--border2);
  color:var(--text); border-radius:7px; font-size:.8rem; font-family:'Tajawal',sans-serif;
  outline:none; direction:rtl;
}
.sb-search:focus { border-color:var(--gold); }

.domains-list { flex:1; overflow-y:auto; padding:10px; }
.domains-list::-webkit-scrollbar { width:3px; }
.domains-list::-webkit-scrollbar-thumb { background:var(--border2); }

.domain-group { margin-bottom:16px; }
.domain-group.hidden { display:none; }
.dg-label {
  font-size:.64rem; text-transform:uppercase; letter-spacing:.12em;
  color:var(--muted); padding:4px 8px; margin-bottom:4px; font-weight:700;
}
.domain-item {
  display:flex; align-items:center; gap:8px; padding:8px 10px;
  border-radius:7px; cursor:pointer; transition:all .15s; border:1px solid transparent;
}
.domain-item.hidden { display:none; }
.domain-item:hover { background:var(--s2); }
.domain-item.active { background:rgba(201,168,76,.08); border-color:rgba(201,168,76,.2); }
.di-icon { font-size:.95rem; width:18px; text-align:center; flex-shrink:0; }
.di-name { font-size:.8rem; font-weight:600; color:var(--muted2); }
.domain-item.active .di-name { color:var(--gold); }
.domain-item:hover .di-name { color:var(--text); }

.sb-bottom { padding:12px; border-top:1px solid var(--border); }
.new-chat-btn {
  width:100%; padding:9px; border-radius:7px;
  background:linear-gradient(135deg,rgba(201,168,76,.2),rgba(201,168,76,.1));
  border:1px solid rgba(201,168,76,.3); color:var(--gold); font-size:.8rem;
  font-weight:700; cursor:pointer; font-family:'Tajawal',sans-serif; transition:all .2s;
}
.new-chat-btn:hover { background:rgba(201,168,76,.25); }

.chat-main { flex:1; display:flex; flex-direction:column; overflow:hidden; }

.chat-topbar {
  padding:12px 24px; border-bottom:1px solid var(--border); background:var(--s1);
  display:flex; align-items:center; justify-content:space-between; flex-shrink:0;
}
.active-domain {
  display:flex; align-items:center; gap:10px; font-size:.88rem; font-weight:700;
}
.ad-indicator {
  width:10px; height:10px; border-radius:50%;
  background:linear-gradient(135deg,var(--gold),var(--gold2));
  box-shadow:0 0 8px rgba(201,168,76,.5);
}
.chat-actions { display:flex; gap:6px; }
.ca-btn {
  padding:5px 12px; border-radius:5px; border:1px solid var(--border2);
  background:transparent; color:var(--muted2); font-size:.72rem; cursor:pointer;
  font-family:'Tajawal',sans-serif; transition:all .2s;
}
.ca-btn:hover { border-color:var(--gold); color:var(--gold); }

.messages {
  flex:1; overflow-y:auto; padding:28px 32px;
  display:flex; flex-direction:column; gap:20px;
}
.messages::-webkit-scrollbar { width:4px; }
.messages::-webkit-scrollbar-thumb { background:var(--border2); border-radius:2px; }

.welcome {
  flex:1; display:flex; flex-direction:column; align-items:center;
  justify-content:center; gap:20px; text-align:center; padding:40px;
}
.welcome-orb {
  width:80px; height:80px; border-radius:50%;
  background:radial-gradient(circle at 35% 35%, var(--gold2), var(--gold), #6b4a08);
  box-shadow:0 0 40px rgba(201,168,76,.3); font-size:2rem;
  display:flex; align-items:center; justify-content:center;
  animation:orb-pulse 3s infinite;
}
.welcome-title { font-family:'Amiri',serif; font-size:2rem; color:var(--gold2); }
.welcome-sub { font-size:.88rem; color:var(--muted2); line-height:1.8; max-width:440px; }

.suggestions { display:grid; grid-template-columns:1fr 1fr; gap:10px; max-width:500px; width:100%; margin-top:8px; }
.sug-btn {
  padding:12px 14px; background:var(--s1); border:1px solid var(--border2);
  border-radius:10px; text-align:right; cursor:pointer; transition:all .2s;
  font-family:'Tajawal',sans-serif;
}
.sug-btn:hover { border-color:var(--gold); background:rgba(201,168,76,.05); }
.sug-icon { font-size:1.1rem; display:block; margin-bottom:5px; }
.sug-text { font-size:.78rem; color:var(--muted2); line-height:1.5; }
.sug-btn:hover .sug-text { color:var(--text); }

.msg { display:flex; gap:12px; animation:fadeUp .35s ease; max-width:82%; }
@keyframes fadeUp{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
.msg.user { align-self:flex-start; flex-direction:row-reverse; }
.msg.assistant { align-self:flex-end; }

.msg-avatar {
  width:34px; height:34px; border-radius:50%; flex-shrink:0;
  display:flex; align-items:center; justify-content:center; font-size:.85rem;
}
.av-user { background:var(--s2); border:1px solid var(--border2); color:var(--muted2); }
.av-nour {
  background:radial-gradient(circle at 35% 35%, var(--gold2), var(--gold), #8b6010);
  box-shadow:0 0 10px rgba(201,168,76,.3);
}

.msg-content { display:flex; flex-direction:column; gap:4px; }
.msg-meta { font-size:.65rem; color:var(--muted); padding:0 4px; }
.msg.user .msg-meta { text-align:right; }
.msg-bubble {
  padding:13px 16px; border-radius:12px; font-size:.88rem; line-height:1.8;
  white-space:pre-wrap; word-break:break-word;
}
.msg.user .msg-bubble {
  background:var(--s2); border:1px solid var(--border2);
  border-radius:12px 12px 3px 12px;
}
.msg.assistant .msg-bubble {
  background:rgba(201,168,76,.06); border:1px solid rgba(201,168,76,.15);
  border-radius:12px 12px 12px 3px; color:var(--text);
}

.domain-badge {
  display:inline-flex; align-items:center; gap:5px; margin-top:6px;
  padding:3px 9px; border-radius:20px; font-size:.65rem; font-weight:700;
  background:rgba(201,168,76,.1); color:var(--gold); border:1px solid rgba(201,168,76,.2);
  align-self:flex-end;
}

.loading-orb {
  display:flex; gap:5px; align-items:center; padding:13px 16px;
  background:rgba(201,168,76,.06); border:1px solid rgba(201,168,76,.15);
  border-radius:12px 12px 12px 3px; align-self:flex-end;
}
.loading-orb span {
  width:7px; height:7px; border-radius:50%; background:var(--gold);
  animation:bounce .8s infinite ease-in-out;
}
.loading-orb span:nth-child(2){animation-delay:.15s}
.loading-orb span:nth-child(3){animation-delay:.3s}
@keyframes bounce{0%,100%{transform:scale(.6);opacity:.4}50%{transform:scale(1);opacity:1}}

.input-zone {
  padding:16px 24px 20px; border-top:1px solid var(--border);
  background:rgba(4,5,10,.8); backdrop-filter:blur(10px); flex-shrink:0;
}
.input-wrap {
  background:var(--s1); border:1px solid var(--border2); border-radius:12px;
  padding:12px 16px; display:flex; gap:10px; align-items:flex-end;
  transition:border .2s;
}
.input-wrap:focus-within { border-color:var(--gold); }
.msg-textarea {
  flex:1; background:transparent; border:none; color:var(--text);
  font-size:.9rem; font-family:'Tajawal',sans-serif; outline:none;
  resize:none; min-height:24px; max-height:140px; direction:rtl;
  line-height:1.6;
}
.send-btn {
  width:38px; height:38px; border-radius:9px; border:none; cursor:pointer;
  background:linear-gradient(135deg,var(--gold),var(--gold2));
  color:#04050a; font-size:1rem; transition:all .2s; flex-shrink:0;
  display:flex; align-items:center; justify-content:center;
}
.send-btn:hover:not(:disabled) { transform:scale(1.06); box-shadow:0 0 14px rgba(201,168,76,.4); }
.send-btn:disabled { opacity:.3; cursor:not-allowed; transform:none; }
.input-hint {
  font-size:.68rem; color:var(--muted); text-align:center; margin-top:8px;
}

.modal-overlay {
  position:fixed; inset:0; background:rgba(0,0,0,.7); z-index:200;
  display:none; align-items:center; justify-content:center;
  backdrop-filter:blur(4px);
}
.modal-overlay.open { display:flex; }
.modal {
  background:var(--s1); border:1px solid var(--border2); border-radius:16px;
  padding:28px; width:480px; max-width:92vw; max-height:85vh; overflow-y:auto;
  box-shadow:0 20px 60px rgba(0,0,0,.6);
  animation:modalIn .25s ease;
}
@keyframes modalIn{from{opacity:0;transform:scale(.95)}to{opacity:1;transform:scale(1)}}
.modal-title { font-size:1.1rem; font-weight:800; margin-bottom:6px; }
.modal-sub { font-size:.78rem; color:var(--muted2); margin-bottom:18px; line-height:1.7; }
.principle-item {
  display:flex; gap:10px; padding:10px 0; border-top:1px solid var(--border);
}
.principle-item:first-of-type { border-top:none; }
.principle-icon { font-size:1rem; flex-shrink:0; }
.principle-text { font-size:.8rem; color:var(--text); line-height:1.7; }
.principle-text b { color:var(--gold2); }
.modal-save {
  width:100%; padding:11px; border-radius:8px; margin-top:16px;
  background:linear-gradient(135deg,var(--gold),var(--gold2));
  color:#04050a; border:none; font-size:.88rem; font-weight:800;
  cursor:pointer; font-family:'Tajawal',sans-serif; transition:all .2s;
}
.modal-save:hover { opacity:.9; }
.modal-close { float:left; background:transparent; border:none; color:var(--muted2); cursor:pointer; font-size:1.2rem; }

.toast {
  position:fixed; bottom:20px; left:50%; transform:translateX(-50%) translateY(60px);
  background:var(--s1); border:1px solid var(--gold); color:var(--text);
  padding:10px 20px; border-radius:8px; font-size:.82rem; transition:transform .3s; z-index:999;
}
.toast.show { transform:translateX(-50%) translateY(0); }
</style>
</head>
<body>

<div class="header">
  <div class="logo">
    <div class="logo-orb">◈</div>
    <div class="logo-text">
      <div class="logo-ar">أضكا نور</div>
      <div class="logo-en">ADKA NOUR • AI Assistant</div>
    </div>
  </div>
  <div class="header-center">
    <button class="domain-tab active" data-key="general" onclick="setDomain('general','◈','مساعد معرفي شامل')">عام</button>
    <button class="domain-tab" data-key="science" onclick="setDomain('science','⚛️','العلوم الحديثة')">علوم</button>
    <button class="domain-tab" data-key="islamic" onclick="setDomain('islamic','🕌','المعرفة الإسلامية')">إسلامي</button>
    <button class="domain-tab" data-key="tech" onclick="setDomain('tech','💻','التقنية')">تقنية</button>
    <button class="domain-tab" data-key="business" onclick="setDomain('business','📊','إدارة الأعمال')">أعمال</button>
    <button class="domain-tab verify-tab" data-key="verify" onclick="setDomain('verify','🔍','بروتوكول التحقق')">🔍 تحقّق</button>
  </div>
  <div class="api-setup">
    <div class="api-dot"></div>
    <span class="api-label">متصل بنموذج Claude</span>
    <button class="btn-key" onclick="openModal()">ℹ️ مبادئ أضكا نور</button>
  </div>
</div>

<div class="app">

  <aside class="sidebar">
    <div class="sb-top">
      <input class="sb-search" placeholder="🔍 بحث في المجالات..." id="domain-search" oninput="filterDomains(this.value)">
    </div>
    <div class="domains-list" id="domains-list">
      <div class="domain-group">
        <div class="dg-label">المعرفة الإسلامية</div>
        <div class="domain-item" onclick="selectDomain('quran','📖','تفسير القرآن')"><span class="di-icon">📖</span><span class="di-name">تفسير القرآن</span></div>
        <div class="domain-item" onclick="selectDomain('hadith','📜','الحديث النبوي')"><span class="di-icon">📜</span><span class="di-name">الحديث النبوي</span></div>
        <div class="domain-item" onclick="selectDomain('fiqh','⚖️','الفقه الإسلامي')"><span class="di-icon">⚖️</span><span class="di-name">الفقه الإسلامي</span></div>
        <div class="domain-item" onclick="selectDomain('history_islam','🕌','التاريخ الإسلامي')"><span class="di-icon">🕌</span><span class="di-name">التاريخ الإسلامي</span></div>
      </div>
      <div class="domain-group">
        <div class="dg-label">العلوم الحديثة</div>
        <div class="domain-item" onclick="selectDomain('physics','⚛️','الفيزياء')"><span class="di-icon">⚛️</span><span class="di-name">الفيزياء</span></div>
        <div class="domain-item" onclick="selectDomain('biology','🧬','علم الأحياء')"><span class="di-icon">🧬</span><span class="di-name">علم الأحياء</span></div>
        <div class="domain-item" onclick="selectDomain('math','📐','الرياضيات')"><span class="di-icon">📐</span><span class="di-name">الرياضيات</span></div>
        <div class="domain-item" onclick="selectDomain('medicine','🏥','الطب')"><span class="di-icon">🏥</span><span class="di-name">الطب والصحة</span></div>
      </div>
      <div class="domain-group">
        <div class="dg-label">التقنية والأعمال</div>
        <div class="domain-item" onclick="selectDomain('ai','🤖','الذكاء الاصطناعي')"><span class="di-icon">🤖</span><span class="di-name">الذكاء الاصطناعي</span></div>
        <div class="domain-item" onclick="selectDomain('programming','💻','البرمجة')"><span class="di-icon">💻</span><span class="di-name">البرمجة</span></div>
        <div class="domain-item" onclick="selectDomain('business','📊','إدارة الأعمال')"><span class="di-icon">📊</span><span class="di-name">إدارة الأعمال</span></div>
        <div class="domain-item" onclick="selectDomain('marketing','📣','التسويق')"><span class="di-icon">📣</span><span class="di-name">التسويق الرقمي</span></div>
      </div>
      <div class="domain-group">
        <div class="dg-label">اللغة والتاريخ</div>
        <div class="domain-item" onclick="selectDomain('arabic','📝','اللغة العربية')"><span class="di-icon">📝</span><span class="di-name">اللغة العربية</span></div>
        <div class="domain-item" onclick="selectDomain('history','🏛️','التاريخ العام')"><span class="di-icon">🏛️</span><span class="di-name">التاريخ العام</span></div>
        <div class="domain-item" onclick="selectDomain('philosophy','🔮','الفلسفة')"><span class="di-icon">🔮</span><span class="di-name">الفلسفة والمنطق</span></div>
      </div>
    </div>
    <div class="sb-bottom">
      <button class="new-chat-btn" onclick="newChat()">＋ محادثة جديدة</button>
    </div>
  </aside>

  <div class="chat-main">
    <div class="chat-topbar">
      <div class="active-domain">
        <div class="ad-indicator"></div>
        <span id="active-domain-icon">◈</span>
        <span id="active-domain-name">مساعد معرفي شامل</span>
      </div>
      <div class="chat-actions">
        <button class="ca-btn" onclick="copyLast()">نسخ آخر رد</button>
        <button class="ca-btn" onclick="newChat()">مسح</button>
      </div>
    </div>
    <div class="verify-banner" id="verify-banner" style="display:none;">
      🔍 <b>بروتوكول التحقق نشط</b> — تصنيف منهجي (محسوم / متنازع عليه / رأي قيمي) بحدود معرفة النموذج وحدها، بلا بحث مباشر في الإنترنت من هذه الأداة. للتحقق الفعلي بمصادر حية، اسأل في محادثة تدعم البحث على الإنترنت.
    </div>

    <div class="messages" id="messages">
      <div class="welcome" id="welcome">
        <div class="welcome-orb">◈</div>
        <div class="welcome-title">أضكا نور</div>
        <div class="welcome-sub">مساعد معرفي عربي يجمع العلم الحديث والمعرفة الإسلامية، ويلتزم بالعقلانية والحكمة والمسؤولية الأخلاقية والقانونية في كل إجابة — اسألني في أي مجال</div>
        <div class="suggestions">
          <button class="sug-btn" onclick="askSuggestion('ما العلاقة بين العلم الحديث والقرآن الكريم؟')">
            <span class="sug-icon">📖⚛️</span>
            <span class="sug-text">العلم والقرآن الكريم</span>
          </button>
          <button class="sug-btn" onclick="askSuggestion('كيف أبدأ مشروعاً تجارياً ناجحاً في المغرب؟')">
            <span class="sug-icon">💼🇲🇦</span>
            <span class="sug-text">مشروع تجاري في المغرب</span>
          </button>
          <button class="sug-btn" onclick="askSuggestion('اشرح لي الذكاء الاصطناعي بأسلوب بسيط')">
            <span class="sug-icon">🤖💡</span>
            <span class="sug-text">شرح الذكاء الاصطناعي</span>
          </button>
          <button class="sug-btn" onclick="askSuggestion('ما هي أبرز إنجازات العلماء المسلمين في التاريخ؟')">
            <span class="sug-icon">🕌🔬</span>
            <span class="sug-text">إنجازات العلماء المسلمين</span>
          </button>
        </div>
      </div>
    </div>

    <div class="input-zone">
      <div class="input-wrap">
        <textarea class="msg-textarea" id="msg-input" placeholder="اسألني في أي موضوع — علوم، دين، تقنية، أعمال..." rows="1"
          onkeydown="handleKey(event)" oninput="autoResize(this)
          
