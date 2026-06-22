<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>한국어 단어장</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;700&family=Be+Vietnam+Pro:wght@300;400;600;700&display=swap');
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#0f0f13;--surface:#1a1a24;--surface2:#23232f;--border:#2e2e3e;
  --accent:#c084fc;--accent2:#818cf8;--accent3:#34d399;--danger:#f87171;
  --warn:#fbbf24;--text:#e2e8f0;--text2:#94a3b8;--text3:#64748b;
  --korean:'Noto Sans KR',sans-serif;--body:'Be Vietnam Pro',sans-serif;
  --radius:16px;--radius-sm:8px;
}
body{background:var(--bg);color:var(--text);font-family:var(--body);min-height:100vh;display:flex;flex-direction:column;}
header{padding:14px 24px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--border);background:var(--surface);position:sticky;top:0;z-index:100;}
.logo{display:flex;align-items:center;gap:10px;}
.logo-symbol{font-family:var(--korean);font-size:1.6rem;font-weight:700;background:linear-gradient(135deg,var(--accent),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;}
.logo-text{font-size:.82rem;color:var(--text2);line-height:1.3;}
.logo-text strong{display:block;color:var(--text);font-size:.95rem;}
.header-stats{display:flex;gap:16px;font-size:.78rem;color:var(--text2);}
.stat{text-align:center;}.stat span{display:block;font-size:1.1rem;font-weight:700;color:var(--accent);}
.tabs{display:flex;gap:2px;padding:14px 20px 0;background:var(--surface);border-bottom:1px solid var(--border);overflow-x:auto;}
.tab{padding:9px 16px;border:none;background:transparent;color:var(--text2);font-family:var(--body);font-size:.85rem;font-weight:600;cursor:pointer;border-radius:var(--radius-sm) var(--radius-sm) 0 0;transition:all .2s;border-bottom:3px solid transparent;white-space:nowrap;}
.tab:hover{color:var(--text);background:var(--surface2);}
.tab.active{color:var(--accent);border-bottom-color:var(--accent);background:var(--bg);}
.panel{display:none;flex:1;padding:24px 20px;overflow-y:auto;}
.panel.active{display:flex;flex-direction:column;gap:18px;}
.btn{padding:8px 16px;border:1px solid var(--border);background:var(--surface);color:var(--text);border-radius:50px;font-family:var(--body);font-size:.82rem;font-weight:600;cursor:pointer;transition:all .2s;display:inline-flex;align-items:center;gap:5px;}
.btn:hover{background:var(--surface2);border-color:var(--accent);}
.btn-primary{background:linear-gradient(135deg,var(--accent),var(--accent2));border-color:transparent;color:#fff;}
.btn-primary:hover{opacity:.85;border-color:transparent;}
.btn-success{background:var(--accent3);border-color:transparent;color:#0f0f13;}
.btn-danger{background:var(--danger);border-color:transparent;color:#fff;}
.btn-sm{padding:5px 12px;font-size:.75rem;}
select{padding:7px 12px;background:var(--surface);border:1px solid var(--border);border-radius:50px;color:var(--text);font-family:var(--body);font-size:.82rem;outline:none;cursor:pointer;}
/* Flashcard */
.card-controls{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:10px;}
.card-counter{color:var(--text2);font-size:.88rem;}.card-counter strong{color:var(--text);}
.controls-row{display:flex;gap:7px;flex-wrap:wrap;}
.level-pills{display:flex;gap:7px;flex-wrap:wrap;}
.pill{padding:5px 14px;border-radius:50px;border:1px solid var(--border);background:var(--surface);color:var(--text2);font-size:.78rem;font-weight:600;cursor:pointer;transition:all .2s;}
.pill:hover{border-color:var(--accent);}
.pill.active{border-color:var(--accent);color:#fff;background:var(--accent);}
.pill.lp-1.active{background:var(--accent3);border-color:var(--accent3);color:#0f0f13;}
.pill.lp-2.active{background:var(--accent2);border-color:var(--accent2);}
.pill.lp-3.active{background:var(--accent);border-color:var(--accent);}
.pill.lp-4.active{background:var(--danger);border-color:var(--danger);}
.progress-bar{width:100%;max-width:600px;margin:0 auto;height:4px;background:var(--border);border-radius:4px;overflow:hidden;}
.progress-fill{height:100%;background:linear-gradient(90deg,var(--accent),var(--accent2));border-radius:4px;transition:width .4s;}
.flip-wrapper{perspective:1200px;width:100%;max-width:600px;margin:0 auto;}
.flip-card{width:100%;height:360px;position:relative;transform-style:preserve-3d;transition:transform .6s cubic-bezier(.4,0,.2,1);cursor:pointer;}
.flip-card.flipped{transform:rotateY(180deg);}
.card-face{position:absolute;inset:0;backface-visibility:hidden;border-radius:var(--radius);border:1px solid var(--border);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;padding:28px;background:var(--surface);}
.card-face.back{transform:rotateY(180deg);background:linear-gradient(135deg,#1e1a2e,#1a1a24);border-color:var(--accent);}
.card-word{font-family:var(--korean);font-size:clamp(2.2rem,5.5vw,3.8rem);font-weight:700;color:var(--text);}
.card-roman{font-size:1rem;color:var(--accent2);letter-spacing:.04em;}
.card-meaning{font-size:1.2rem;font-weight:600;color:var(--text);}
.card-example{font-size:.82rem;color:var(--text2);text-align:center;line-height:1.7;}
.card-example .kor{color:var(--accent3);font-family:var(--korean);display:block;margin-bottom:2px;}
.card-grammar{font-size:.74rem;color:var(--warn);background:#1f1a0a;border:1px solid #3d3010;border-radius:var(--radius-sm);padding:7px 11px;text-align:left;width:100%;line-height:1.55;}
.card-tag{font-size:.68rem;padding:2px 8px;border-radius:50px;background:var(--bg);color:var(--accent);border:1px solid var(--accent);position:absolute;top:12px;left:12px;}
.card-level{font-size:.68rem;padding:2px 8px;border-radius:50px;position:absolute;top:12px;right:12px;}
.card-type{font-size:.68rem;padding:2px 8px;border-radius:50px;position:absolute;bottom:32px;right:12px;font-weight:700;}
.lv-1{background:#0d2011;color:var(--accent3);border:1px solid var(--accent3);}
.lv-2{background:#0d1620;color:var(--accent2);border:1px solid var(--accent2);}
.lv-3{background:#1e1a2e;color:var(--accent);border:1px solid var(--accent);}
.lv-4{background:#211616;color:var(--danger);border:1px solid var(--danger);}
.tp-N{background:#0d1a2e;color:#60a5fa;border:1px solid #60a5fa;}
.tp-V{background:#0d2011;color:#34d399;border:1px solid #34d399;}
.tp-A{background:#1e1a0a;color:#fbbf24;border:1px solid #fbbf24;}
.tp-D{background:#1a0d1e;color:#e879f9;border:1px solid #e879f9;}
.tp-E{background:#1a1010;color:#f87171;border:1px solid #f87171;}
.tp-Nu{background:#101a1a;color:#2dd4bf;border:1px solid #2dd4bf;}
.card-hint{position:absolute;bottom:12px;font-size:.68rem;color:var(--text3);}
.nav-row{display:flex;align-items:center;justify-content:center;gap:12px;margin-top:2px;}
/* Quiz */
.quiz-header{display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:10px;}
.quiz-score-row{display:flex;gap:10px;align-items:center;}
.score-chip{padding:5px 12px;border-radius:50px;font-size:.78rem;font-weight:700;}
.score-correct{background:#162421;color:var(--accent3);border:1px solid var(--accent3);}
.score-wrong{background:#211616;color:var(--danger);border:1px solid var(--danger);}
.quiz-question-box{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:30px 24px;text-align:center;}
.quiz-q-label{font-size:.76rem;color:var(--text3);text-transform:uppercase;letter-spacing:.08em;margin-bottom:10px;}
.quiz-word{font-family:var(--korean);font-size:clamp(2.2rem,5.5vw,4rem);font-weight:700;color:var(--text);}
.quiz-roman{font-size:.95rem;color:var(--accent2);margin-top:3px;}
.quiz-options{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.quiz-opt{padding:14px 12px;background:var(--surface);border:2px solid var(--border);border-radius:var(--radius-sm);color:var(--text);font-family:var(--body);font-size:.88rem;font-weight:600;cursor:pointer;transition:all .2s;text-align:left;}
.quiz-opt:hover:not(:disabled){border-color:var(--accent);background:#1e1a2e;}
.quiz-opt.correct{border-color:var(--accent3);background:#162421;color:var(--accent3);}
.quiz-opt.wrong{border-color:var(--danger);background:#211616;color:var(--danger);}
.quiz-opt:disabled{cursor:default;}
.quiz-feedback{text-align:center;padding:12px;border-radius:var(--radius-sm);font-size:.9rem;font-weight:600;margin-top:4px;}
.quiz-feedback.correct{background:#162421;color:var(--accent3);}
.quiz-feedback.wrong{background:#211616;color:var(--danger);}
.quiz-result{text-align:center;padding:36px 20px;}
.quiz-result .big{font-size:3.5rem;font-weight:700;}
.quiz-result h2{font-size:1.8rem;margin-bottom:6px;}
.quiz-result p{color:var(--text2);margin:6px 0;}
/* Stroke */
.stroke-search{display:flex;gap:7px;flex-wrap:wrap;align-items:center;}
.stroke-search input{flex:1;min-width:120px;padding:8px 13px;background:var(--surface);border:1px solid var(--border);border-radius:50px;color:var(--text);font-family:var(--korean);font-size:1rem;outline:none;transition:border-color .2s;}
.stroke-search input:focus{border-color:var(--accent);}
.stroke-word-grid{display:flex;flex-direction:column;gap:6px;}
.stroke-word-row{display:flex;align-items:center;gap:10px;padding:10px 14px;background:var(--surface);border:1px solid var(--border);border-radius:var(--radius-sm);cursor:pointer;transition:all .2s;}
.stroke-word-row:hover,.stroke-word-row.active{border-color:var(--accent);background:#1e1a2e;}
.stroke-word-row.has-data{border-color:#4a3060;}
.stroke-word-korean{font-family:var(--korean);font-size:1.4rem;font-weight:700;color:var(--text);min-width:90px;}
.stroke-word-info{display:flex;flex-direction:column;gap:2px;}
.stroke-word-roman{font-size:.78rem;color:var(--accent2);}
.stroke-word-meaning{font-size:.82rem;color:var(--text2);}
.syl-picker{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;}
.syl-btn{font-family:var(--korean);font-size:2rem;font-weight:700;padding:10px 16px;background:var(--surface2);border:2px solid var(--border);border-radius:var(--radius-sm);color:var(--text);cursor:pointer;transition:all .2s;min-width:60px;text-align:center;}
.syl-btn:hover{border-color:var(--accent);background:#1e1a2e;}
.syl-btn.active{border-color:var(--accent);background:#1e1a2e;color:var(--accent);}
.syl-btn.has-data{border-color:#4a3060;}
.stroke-viewer{display:flex;flex-direction:column;align-items:center;gap:14px;margin-top:4px;}
.stroke-viewer h2{font-family:var(--korean);font-size:1.3rem;color:var(--text);text-align:center;}
.stroke-box{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:18px;display:flex;flex-direction:column;align-items:center;gap:12px;width:100%;max-width:380px;}
.svg-wrap{background:#fff;border-radius:var(--radius-sm);width:240px;height:240px;}
.svg-wrap svg{width:100%;height:100%;}
.stroke-btns{display:flex;gap:6px;flex-wrap:wrap;justify-content:center;}
.stroke-counter{font-size:.8rem;color:var(--accent);font-weight:600;text-align:center;min-height:1.2em;}
.stroke-note{font-size:.72rem;color:var(--text3);font-style:italic;text-align:center;line-height:1.5;}
/* List */
.list-filters{display:flex;gap:7px;flex-wrap:wrap;align-items:center;}
.list-filters input{flex:1;min-width:150px;padding:8px 13px;background:var(--surface);border:1px solid var(--border);border-radius:50px;color:var(--text);font-family:var(--body);font-size:.88rem;outline:none;transition:border-color .2s;}
.list-filters input:focus{border-color:var(--accent);}
.word-table{border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;}
.word-table table{width:100%;border-collapse:collapse;}
.word-table th{padding:9px 14px;text-align:left;font-size:.72rem;color:var(--text3);text-transform:uppercase;letter-spacing:.07em;background:var(--surface);border-bottom:1px solid var(--border);}
.word-table td{padding:10px 14px;font-size:.88rem;border-bottom:1px solid var(--border);vertical-align:top;}
.word-table tr:last-child td{border-bottom:none;}
.word-table tr:hover td{background:var(--surface);}
.kor-cell{font-family:var(--korean);font-size:1.05rem;font-weight:700;}
.roman-cell{color:var(--accent2);font-size:.78rem;}
.tag-cell span{font-size:.68rem;padding:2px 7px;border-radius:50px;background:var(--bg);color:var(--accent);border:1px solid var(--accent);}
.grammar-cell{font-size:.75rem;color:var(--warn);max-width:260px;line-height:1.5;}
.lv-badge{font-size:.65rem;padding:2px 6px;border-radius:50px;display:inline-block;}
.play-btn{background:transparent;border:1px solid var(--border);color:var(--text2);border-radius:50%;width:28px;height:28px;display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:.85rem;transition:all .2s;}
.play-btn:hover{border-color:var(--accent3);color:var(--accent3);}
.empty-state{text-align:center;padding:40px 20px;color:var(--text3);}
.empty-state .big{font-size:2.2rem;margin-bottom:6px;}
.toast{position:fixed;bottom:20px;left:50%;transform:translateX(-50%) translateY(80px);background:var(--surface2);border:1px solid var(--border);color:var(--text);padding:9px 18px;border-radius:50px;font-size:.82rem;font-weight:600;z-index:999;transition:transform .3s;pointer-events:none;}
.toast.show{transform:translateX(-50%) translateY(0);}
@media(max-width:540px){
  .tabs{padding:12px 10px 0;}.tab{padding:7px 10px;font-size:.78rem;}
  .panel{padding:16px 12px;}.quiz-options{grid-template-columns:1fr;}
  header{padding:12px 14px;}.header-stats{gap:12px;}
}
</style>
</head>
<body>
<header>
  <div class="logo">
    <div class="logo-symbol">한</div>
    <div class="logo-text"><strong>한국어 단어장</strong>Học từ vựng tiếng Hàn</div>
  </div>
  <div class="header-stats">
    <div class="stat"><span id="stat-total">0</span>Từ</div>
    <div class="stat"><span id="stat-learned">0</span>Đã học</div>
    <div class="stat"><span id="stat-level">Tất cả</span>Cấp</div>
  </div>
</header>
<div style="display:flex;flex:1;flex-direction:column;">
  <div class="tabs">
    <button class="tab active" onclick="switchTab('flashcard')">🃏 Flashcard</button>
    <button class="tab" onclick="switchTab('quiz')">✏️ Trắc nghiệm</button>
    <button class="tab" onclick="switchTab('stroke')">✍️ Nét chữ</button>
    <button class="tab" onclick="switchTab('list')">📋 Danh sách</button>
  </div>
  <!-- FLASHCARD -->
  <div class="panel active" id="panel-flashcard">
    <div class="card-controls">
      <div class="card-counter">Thẻ <strong id="fc-index">1</strong> / <strong id="fc-total">0</strong></div>
      <div class="controls-row">
        <button class="btn btn-sm" onclick="shuffleCards()">🔀 Xáo trộn</button>
        <button class="btn btn-sm" onclick="speakCurrent()">🔊 Phát âm</button>
        <select id="fc-tag" onchange="applyFilter()"><option value="">Tất cả chủ đề</option></select>
      </div>
    </div>
    <div class="level-pills">
      <div class="pill active" onclick="setPillLevel(this,'')">Tất cả</div>
      <div class="pill lp-1" onclick="setPillLevel(this,'1')">🟢 Sơ cấp</div>
      <div class="pill lp-2" onclick="setPillLevel(this,'2')">🔵 Trung cấp</div>
      <div class="pill lp-3" onclick="setPillLevel(this,'3')">🟣 Cao cấp</div>
      <div class="pill lp-4" onclick="setPillLevel(this,'4')">🔴 TOPIK</div>
    </div>
    <div class="progress-bar"><div class="progress-fill" id="fc-progress"></div></div>
    <div class="flip-wrapper">
      <div class="flip-card" id="flip-card" onclick="flipCard()">
        <div class="card-face front">
          <div class="card-tag" id="fc-tag-label"></div>
          <div class="card-level" id="fc-level-label"></div>
          <div class="card-word" id="fc-word"></div>
          <div class="card-roman" id="fc-roman"></div>
          <div class="card-type" id="fc-type"></div>
          <div class="card-hint">Nhấn để xem nghĩa</div>
        </div>
        <div class="card-face back">
          <div class="card-tag" id="fc-tag-b"></div>
          <div class="card-level" id="fc-level-b"></div>
          <div class="card-meaning" id="fc-meaning"></div>
          <div class="card-example">
            <span class="kor" id="fc-ex-kor"></span>
            <span id="fc-ex-viet"></span>
          </div>
          <div class="card-grammar" id="fc-grammar"></div>
          <div class="card-hint">Nhấn để lật lại</div>
        </div>
      </div>
    </div>
    <div class="nav-row">
      <button class="btn btn-sm" onclick="prevCard()">← Trước</button>
      <button class="btn btn-danger btn-sm" onclick="markCard(false)">✗ Chưa nhớ</button>
      <button class="btn btn-success btn-sm" onclick="markCard(true)">✓ Đã nhớ</button>
      <button class="btn btn-sm" onclick="nextCard()">Tiếp →</button>
    </div>
  </div>
  <!-- QUIZ -->
  <div class="panel" id="panel-quiz">
    <div class="quiz-header">
      <div>
        <div style="font-size:1.05rem;font-weight:700;">Trắc nghiệm</div>
        <div style="font-size:.78rem;color:var(--text2)">Câu <span id="q-num">0</span> / <span id="q-total">0</span></div>
      </div>
      <div class="quiz-score-row">
        <div class="score-chip score-correct">✓ <span id="q-correct">0</span></div>
        <div class="score-chip score-wrong">✗ <span id="q-wrong">0</span></div>
        <select id="quiz-level" onchange="startQuiz()">
          <option value="">Tất cả cấp độ</option>
          <option value="1">🟢 Sơ cấp</option>
          <option value="2">🔵 Trung cấp</option>
          <option value="3">🟣 Cao cấp</option>
          <option value="4">🔴 TOPIK</option>
        </select>
        <button class="btn btn-sm" onclick="startQuiz()">↺ Làm lại</button>
      </div>
    </div>
    <div id="quiz-area"></div>
  </div>
  <!-- STROKE -->
  <div class="panel" id="panel-stroke">
    <div class="stroke-search">
      <input type="text" id="stroke-inp" placeholder="Tìm từ..." oninput="filterStroke(this.value)">
      <button class="btn btn-sm" onclick="document.getElementById('stroke-inp').value='';renderStrokeGrid(words)">✕</button>
    </div>
    <p style="font-size:.74rem;color:var(--text3);">Chọn từ → chọn âm tiết → xem nét. 💜 Viền tím = có đủ data SVG</p>
    <div class="stroke-word-grid" id="stroke-word-grid"></div>
    <div class="stroke-viewer" id="stroke-viewer" style="display:none">
      <h2 id="sv-title"></h2>
      <div class="syl-picker" id="syl-picker"></div>
      <div class="stroke-box">
        <div class="svg-wrap" id="svg-wrap"></div>
        <div class="stroke-counter" id="sv-counter"></div>
        <div class="stroke-btns">
          <button class="btn btn-sm btn-primary" id="btn-play" onclick="playStrokes()">▶ Phát</button>
          <button class="btn btn-sm" onclick="resetStrokes()">↺ Reset</button>
          <button class="btn btn-sm" onclick="prevStroke()">‹ Nét trước</button>
          <button class="btn btn-sm" onclick="nextStroke()">Nét sau ›</button>
          <button class="btn btn-sm" onclick="speakStroke()">🔊 Phát âm</button>
        </div>
        <div class="stroke-note" id="sv-note"></div>
      </div>
    </div>
  </div>
  <!-- LIST -->
  <div class="panel" id="panel-list">
    <div class="list-filters">
      <input type="text" id="list-search" placeholder="Tìm kiếm..." oninput="renderList()">
      <select id="list-tag" onchange="renderList()"><option value="">Tất cả chủ đề</option></select>
      <select id="list-level" onchange="renderList()">
        <option value="">Tất cả cấp</option>
        <option value="1">🟢 Sơ cấp</option>
        <option value="2">🔵 Trung cấp</option>
        <option value="3">🟣 Cao cấp</option>
        <option value="4">🔴 TOPIK</option>
      </select>
    </div>
    <div class="word-table" id="word-table"></div>
  </div>
</div>
<div class="toast" id="toast"></div>
<script>
// ═══════════════════════════════════════════════════════
// JAMO STROKE DATA
// Quy tắc: 1)Ngang trước dọc sau  2)Trái->phải  3)Trên->xuống
// L=[x1,y1,x2,y2]  C=[x1,y1,cx1,cy1,cx2,cy2,x2,y2]
// ═══════════════════════════════════════════════════════
const JS = {
  'ㄱ':{n:'기역',s:[['L',15,22,78,22],['L',78,22,78,82]]},
  'ㄴ':{n:'니은',s:[['L',22,18,22,80],['L',22,80,80,80]]},
  'ㄷ':{n:'디귿',s:[['L',18,20,80,20],['L',18,80,80,80],['L',18,20,18,80]]},
  'ㄹ':{n:'리을',s:[['L',18,18,80,18],['L',80,18,80,46],['L',80,46,18,46],['L',18,46,18,58],['L',18,58,80,58],['L',80,58,80,80],['L',18,80,80,80]]},
  'ㅁ':{n:'미음',s:[['L',18,20,80,20],['L',18,20,18,80],['L',80,20,80,80],['L',18,80,80,80]]},
  'ㅂ':{n:'비읍',s:[['L',22,18,76,18],['L',22,50,76,50],['L',22,82,76,82],['L',22,18,22,82],['L',76,18,76,82]]},
  'ㅅ':{n:'시옷',s:[['C',50,15,38,32,22,55,14,82],['C',50,15,62,32,76,55,84,82]]},
  'ㅇ':{n:'이응',s:[['C',50,14,20,14,14,50,14,50],['C',14,50,14,86,50,86,50,86],['C',50,86,86,86,86,50,86,50],['C',86,50,86,14,50,14,50,14]]},
  'ㅈ':{n:'지읒',s:[['L',15,26,83,26],['C',50,26,34,46,18,68,12,84],['C',50,26,65,46,80,68,86,84]]},
  'ㅊ':{n:'치읓',s:[['L',44,6,56,6],['L',15,24,83,24],['C',50,24,34,44,18,66,12,82],['C',50,24,65,44,80,66,86,82]]},
  'ㅋ':{n:'키읔',s:[['L',15,22,78,22],['L',25,52,68,52],['L',78,22,78,82]]},
  'ㅌ':{n:'티읕',s:[['L',15,20,83,20],['L',15,42,83,42],['L',15,80,83,80],['L',15,20,15,80]]},
  'ㅍ':{n:'피읖',s:[['L',15,26,83,26],['L',15,76,83,76],['L',30,26,30,76],['L',68,26,68,76]]},
  'ㅎ':{n:'히읗',s:[['L',44,8,56,8],['L',20,26,78,26],['C',50,36,20,36,14,62,14,62],['C',14,62,14,88,50,88,50,88],['C',50,88,86,88,86,62,86,62],['C',86,62,86,36,50,36,50,36]]},
  'ㅏ':{n:'아',s:[['L',48,35,80,35],['L',48,10,48,90]]},
  'ㅑ':{n:'야',s:[['L',48,28,80,28],['L',48,52,80,52],['L',48,10,48,90]]},
  'ㅓ':{n:'어',s:[['L',50,35,18,35],['L',50,10,50,90]]},
  'ㅕ':{n:'여',s:[['L',50,28,18,28],['L',50,52,18,52],['L',50,10,50,90]]},
  'ㅗ':{n:'오',s:[['L',50,12,50,52],['L',14,52,84,52]]},
  'ㅛ':{n:'요',s:[['L',32,12,32,52],['L',66,12,66,52],['L',14,52,84,52]]},
  'ㅜ':{n:'우',s:[['L',14,44,84,44],['L',50,44,50,88]]},
  'ㅠ':{n:'유',s:[['L',14,44,84,44],['L',32,44,32,88],['L',66,44,66,88]]},
  'ㅡ':{n:'으',s:[['L',12,50,86,50]]},
  'ㅣ':{n:'이',s:[['L',50,10,50,90]]},
  'ㅐ':{n:'애',s:[['L',30,34,62,34],['L',30,10,30,90],['L',66,10,66,90]]},
  'ㅔ':{n:'에',s:[['L',28,34,60,34],['L',28,10,28,90],['L',64,10,64,90]]},
  'ㅒ':{n:'얘',s:[['L',26,28,56,28],['L',26,50,56,50],['L',26,10,26,90],['L',60,10,60,90]]},
  'ㅖ':{n:'예',s:[['L',24,28,54,28],['L',24,50,54,50],['L',24,10,24,90],['L',58,10,58,90]]},
  'ㅘ':{n:'와',s:[['L',32,18,32,55],['L',12,55,52,55],['L',52,38,84,38],['L',52,18,52,88]]},
  'ㅝ':{n:'워',s:[['L',12,42,84,42],['L',48,42,48,88],['L',48,64,16,64]]},
};

const CHO  = ['ㄱ','ㄲ','ㄴ','ㄷ','ㄸ','ㄹ','ㅁ','ㅂ','ㅃ','ㅅ','ㅆ','ㅇ','ㅈ','ㅉ','ㅊ','ㅋ','ㅌ','ㅍ','ㅎ'];
const JUNG = ['ㅏ','ㅐ','ㅑ','ㅒ','ㅓ','ㅔ','ㅕ','ㅖ','ㅗ','ㅘ','ㅙ','ㅚ','ㅛ','ㅜ','ㅝ','ㅞ','ㅟ','ㅠ','ㅡ','ㅢ','ㅣ'];
const JONG = ['','ㄱ','ㄲ','ㄳ','ㄴ','ㄵ','ㄶ','ㄷ','ㄹ','ㄺ','ㄻ','ㄼ','ㄽ','ㄾ','ㄿ','ㅀ','ㅁ','ㅂ','ㅄ','ㅅ','ㅆ','ㅇ','ㅈ','ㅊ','ㅋ','ㅌ','ㅍ','ㅎ'];

function decompose(char){
  const c=char.charCodeAt(0)-0xAC00;
  if(c<0||c>11171) return null;
  return {cho:CHO[Math.floor(c/28/21)], jung:JUNG[Math.floor((c/28)%21)], jong:JONG[c%28]};
}
function f(v){return Math.round(v*10)/10;}
function toPath(seg){
  if(seg[0]==='L') return 'M'+f(seg[1])+' '+f(seg[2])+' L'+f(seg[3])+' '+f(seg[4]);
  return 'M'+f(seg[1])+' '+f(seg[2])+' C'+f(seg[3])+' '+f(seg[4])+','+f(seg[5])+' '+f(seg[6])+','+f(seg[7])+' '+f(seg[8]);
}
function tx(seg,box){
  const px=v=>box.x+(v/100)*box.w, py=v=>box.y+(v/100)*box.h;
  const s=[...seg];
  if(s[0]==='L'){s[1]=px(s[1]);s[2]=py(s[2]);s[3]=px(s[3]);s[4]=py(s[4]);}
  else{s[1]=px(s[1]);s[2]=py(s[2]);s[3]=px(s[3]);s[4]=py(s[4]);s[5]=px(s[5]);s[6]=py(s[6]);s[7]=px(s[7]);s[8]=py(s[8]);}
  return s;
}
function getSylStrokes(char){
  const jamo=decompose(char);
  if(!jamo) return null;
  const {cho,jung,jong}=jamo;
  const isV=['ㅏ','ㅐ','ㅑ','ㅒ','ㅓ','ㅔ','ㅕ','ㅖ','ㅣ','ㅘ','ㅙ','ㅚ','ㅝ','ㅞ','ㅟ','ㅢ'].includes(jung);
  const hasJ=!!jong;
  let cB,jB,jnB;
  if(isV&&!hasJ){cB={x:4,y:4,w:54,h:92};jB={x:57,y:4,w:38,h:92};}
  else if(isV&&hasJ){cB={x:4,y:4,w:52,h:54};jB={x:56,y:4,w:38,h:54};jnB={x:4,y:60,w:92,h:36};}
  else if(!isV&&!hasJ){cB={x:10,y:4,w:80,h:50};jB={x:10,y:54,w:80,h:40};}
  else{cB={x:10,y:4,w:80,h:36};jB={x:10,y:40,w:80,h:28};jnB={x:10,y:68,w:80,h:28};}
  const res=[];
  const parts=[[cho,cB],[jung,jB]];
  if(hasJ) parts.push([jong,jnB]);
  for(const [jm,box] of parts){
    const d=JS[jm];
    if(!d){res.push({jamo:jm,seg:null,label:jm+'(no data)'});continue;}
    d.s.forEach((seg,i)=>res.push({jamo:jm,seg:tx(seg,box),label:d.n+' net '+(i+1)+'/'+d.s.length}));
  }
  return res;
}
function hasData(char){
  const j=decompose(char);
  if(!j) return false;
  return [j.cho,j.jung,j.jong].filter(Boolean).every(x=>!!JS[x]);
}

// ═══════════════════════════════════════════════════════
// 100 TỪ VỰNG
// type: N=명사 V=동사 A=형용사 D=부사 E=표현 Nu=수사
// ═══════════════════════════════════════════════════════
const words=[
// CẤP 1
{k:"안녕하세요",r:"annyeonghaseyo",m:"Xin chào (lịch sự)",t:"E",ek:"안녕하세요, 만나서 반가워요!",ev:"Xin chào, rất vui được gặp bạn!",g:"안녕(bình an)+하다+세요(kính ngữ). Dùng với người lớn. Thân mật: 안녕!",tag:"Chào hỏi",lv:"1"},
{k:"감사합니다",r:"gamsahamnida",m:"Cảm ơn (trang trọng)",t:"E",ek:"도와주셔서 감사합니다.",ev:"Cảm ơn vì đã giúp đỡ tôi.",g:"감사+합니다(kính ngữ). Thân mật: 고마워요. Trả lời: 천만에요.",tag:"Chào hỏi",lv:"1"},
{k:"미안합니다",r:"mianhamnida",m:"Xin lỗi (trang trọng)",t:"E",ek:"늦어서 미안합니다.",ev:"Xin lỗi vì đến trễ.",g:"미안하다+합니다. Trang trọng hơn: 죄송합니다. Thân mật: 미안해.",tag:"Chào hỏi",lv:"1"},
{k:"안녕히 가세요",r:"annyeonghi gaseyo",m:"Tạm biệt (người ra về)",t:"E",ek:"내일 봐요! 안녕히 가세요.",ev:"Hẹn gặp ngày mai! Tạm biệt.",g:"가세요=đi(kính). Nói với người ĐI. Nói với người Ở lại: 안녕히 계세요.",tag:"Chào hỏi",lv:"1"},
{k:"이름",r:"ireum",m:"Tên",t:"N",ek:"이름이 뭐예요?",ev:"Bạn tên là gì?",g:"이름이 뭐예요? = tên+이(trợ từ chủ ngữ)+뭐(gì)+예요(là).",tag:"Giới thiệu",lv:"1"},
{k:"나라",r:"nara",m:"Đất nước",t:"N",ek:"어느 나라 사람이에요?",ev:"Bạn là người nước nào?",g:"어느(nào)+나라+사람+이에요. 이에요 dùng sau phụ âm, 예요 sau nguyên âm.",tag:"Giới thiệu",lv:"1"},
{k:"직업",r:"jigeop",m:"Nghề nghiệp",t:"N",ek:"직업이 뭐예요?",ev:"Nghề nghiệp của bạn là gì?",g:"직업이 뭐예요? 저는 학생이에요 = Tôi là học sinh.",tag:"Giới thiệu",lv:"1"},
{k:"밥",r:"bap",m:"Cơm / Bữa ăn",t:"N",ek:"밥 먹었어요?",ev:"Bạn ăn cơm chưa?",g:"먹었어요=먹다+었(quá khứ)+어요. Người Hàn dùng câu này như lời chào.",tag:"Ẩm thực",lv:"1"},
{k:"물",r:"mul",m:"Nước",t:"N",ek:"물 한 잔 주세요.",ev:"Cho tôi một ly nước.",g:"한(một)+잔(ly)+주세요(xin cho). 주세요=주다+세요(mệnh lệnh lịch sự).",tag:"Ẩm thực",lv:"1"},
{k:"맛있어요",r:"masisseoyo",m:"Ngon",t:"A",ek:"이 음식이 정말 맛있어요!",ev:"Món ăn này thật sự rất ngon!",g:"맛있다=맛(vị)+있다(có). Ngược: 맛없어요. 정말=thật sự.",tag:"Ẩm thực",lv:"1"},
{k:"집",r:"jip",m:"Nhà",t:"N",ek:"집에 가고 싶어요.",ev:"Tôi muốn về nhà.",g:"에 가다=đi đến. 고 싶다=muốn làm. Ghép: 집에 가고 싶어요.",tag:"Địa điểm",lv:"1"},
{k:"학교",r:"hakgyo",m:"Trường học",t:"N",ek:"학교에서 한국어를 배워요.",ev:"Tôi học tiếng Hàn ở trường.",g:"에서=tại(nơi hành động). 에=đến(đích). Phân biệt 에 vs 에서.",tag:"Giáo dục",lv:"1"},
{k:"친구",r:"chingu",m:"Bạn bè",t:"N",ek:"제 친구예요.",ev:"Đây là bạn tôi.",g:"제=저의(của tôi, rút gọn). 예요 sau nguyên âm, 이에요 sau phụ âm.",tag:"Xã hội",lv:"1"},
{k:"가족",r:"gajok",m:"Gia đình",t:"N",ek:"가족이 몇 명이에요?",ev:"Gia đình có mấy người?",g:"몇(mấy)+명(người-đơn vị đếm)+이에요. 명 là đơn vị đếm người trang trọng.",tag:"Gia đình",lv:"1"},
{k:"엄마",r:"eomma",m:"Mẹ",t:"N",ek:"엄마가 요리해요.",ev:"Mẹ đang nấu ăn.",g:"가=trợ từ chủ ngữ sau nguyên âm. 이=sau phụ âm. 요리하다=nấu ăn.",tag:"Gia đình",lv:"1"},
{k:"아빠",r:"appa",m:"Bố / Ba",t:"N",ek:"아빠는 회사에 가요.",ev:"Bố đi làm.",g:"는/은=trợ từ chủ đề. Khác 이/가(chủ ngữ). 회사=công ty.",tag:"Gia đình",lv:"1"},
{k:"오빠",r:"oppa",m:"Anh (nữ gọi)",t:"N",ek:"오빠, 밥 먹었어?",ev:"Anh ơi, ăn cơm chưa?",g:"오빠=nữ gọi anh/bạn trai lớn tuổi. 형=nam gọi anh. 언니=nữ gọi chị.",tag:"Gia đình",lv:"1"},
{k:"오늘",r:"oneul",m:"Hôm nay",t:"D",ek:"오늘 날씨가 좋아요.",ev:"Hôm nay thời tiết đẹp.",g:"날씨가 좋아요: thời tiết(날씨)+가(chủ)+tốt(좋다)+요.",tag:"Thời gian",lv:"1"},
{k:"내일",r:"naeil",m:"Ngày mai",t:"D",ek:"내일 뭐 해요?",ev:"Ngày mai bạn làm gì?",g:"뭐(gì)+해요(làm). Câu hỏi chỉ cần đổi ngữ điệu lên.",tag:"Thời gian",lv:"1"},
{k:"지금",r:"jigeum",m:"Bây giờ",t:"D",ek:"지금 어디에 있어요?",ev:"Bạn đang ở đâu bây giờ?",g:"어디(đâu)+에(vị trí)+있어요(ở). 있다=ở/có. 없다=không có.",tag:"Thời gian",lv:"1"},
{k:"사랑해요",r:"saranghaeyo",m:"Tôi yêu bạn",t:"V",ek:"당신을 사랑해요.",ev:"Tôi yêu bạn.",g:"사랑하다->사랑해요(해요체). Thân mật: 너를 사랑해.",tag:"Tình cảm",lv:"1"},
{k:"좋아요",r:"joayo",m:"Tốt / Thích",t:"A",ek:"한국 음식이 너무 좋아요.",ev:"Tôi rất thích đồ ăn Hàn.",g:"좋다->좋아요. 너무=quá, rất(khẩu ngữ).",tag:"Cảm xúc",lv:"1"},
{k:"예뻐요",r:"yeppeoyo",m:"Đẹp",t:"A",ek:"꽃이 정말 예뻐요.",ev:"Bông hoa thật đẹp.",g:"예쁘다->예뻐요(biến tắc ㅡ탈락). 아름답다=đẹp thơ mộng hơn.",tag:"Tính từ",lv:"1"},
{k:"크다",r:"keuda",m:"To / Lớn",t:"A",ek:"방이 정말 커요.",ev:"Phòng thực sự rộng.",g:"크다->커요(bỏ ㅡ+어요). Ngược: 작다->작아요(nhỏ).",tag:"Tính từ",lv:"1"},
{k:"하나",r:"hana",m:"Một (số thuần Hàn)",t:"Nu",ek:"사과 하나 주세요.",ev:"Cho tôi một quả táo.",g:"Số thuần Hàn: 하나(1) 둘(2) 셋(3) 넷(4) 다섯(5). Dùng với đơn vị đếm bản địa.",tag:"Số đếm",lv:"1"},
// CẤP 2
{k:"지하철",r:"jihacheol",m:"Tàu điện ngầm",t:"N",ek:"지하철 몇 호선이에요?",ev:"Đây là tuyến số mấy?",g:"몇(mấy)+호선(số tuyến)+이에요.",tag:"Di chuyển",lv:"2"},
{k:"버스",r:"beoseu",m:"Xe buýt",t:"N",ek:"버스를 타고 학교에 가요.",ev:"Tôi đi xe buýt đến trường.",g:"을/를 타다=đi(phương tiện). 타고=타+고(nối mệnh đề).",tag:"Di chuyển",lv:"2"},
{k:"택시",r:"taeksi",m:"Taxi",t:"N",ek:"택시 불러 줄게요.",ev:"Tôi sẽ gọi taxi cho bạn.",g:"불러 줄게요=gọi+줄게요(tôi sẽ làm cho). Thể tương lai hứa hẹn.",tag:"Di chuyển",lv:"2"},
{k:"병원",r:"byeongwon",m:"Bệnh viện",t:"N",ek:"병원에 가야 해요.",ev:"Tôi phải đi bệnh viện.",g:"아/어야 하다=phải làm. 가야 해요=phải đi.",tag:"Sức khỏe",lv:"2"},
{k:"약",r:"yak",m:"Thuốc",t:"N",ek:"약을 먹어야 해요.",ev:"Bạn phải uống thuốc.",g:"약을 먹다=uống thuốc(dùng 먹다 không phải 마시다).",tag:"Sức khỏe",lv:"2"},
{k:"날씨",r:"nalssyi",m:"Thời tiết",t:"N",ek:"오늘 날씨가 어때요?",ev:"Hôm nay thời tiết thế nào?",g:"어때요?=thế nào?(tình trạng). 어떻다->어때요.",tag:"Thiên nhiên",lv:"2"},
{k:"비가 오다",r:"biga oda",m:"Trời mưa",t:"V",ek:"비가 와서 우산을 챙겼어요.",ev:"Vì mưa nên tôi mang ô.",g:"아/어서=vì...nên. 우산=ô dù. 챙기다=chuẩn bị mang theo.",tag:"Thiên nhiên",lv:"2"},
{k:"음식",r:"eumsik",m:"Đồ ăn",t:"N",ek:"한국 음식 중에 뭘 제일 좋아해요?",ev:"Bạn thích món Hàn nào nhất?",g:"중에(trong số)+뭘(=무엇을)+제일(nhất)+좋아하다.",tag:"Ẩm thực",lv:"2"},
{k:"김치",r:"gimchi",m:"Kim chi",t:"N",ek:"김치를 담가 본 적 있어요?",ev:"Bạn đã thử làm kim chi chưa?",g:"아/어 본 적 있다=đã từng thử. 담그다=muối kim chi.",tag:"Ẩm thực",lv:"2"},
{k:"쇼핑",r:"syoping",m:"Mua sắm",t:"N",ek:"주말에 쇼핑하러 가요.",ev:"Cuối tuần tôi đi mua sắm.",g:"(으)러 가다=đi để làm(mục đích di chuyển).",tag:"Mua sắm",lv:"2"},
{k:"얼마예요",r:"eolmayeyo",m:"Bao nhiêu tiền?",t:"E",ek:"이거 얼마예요?",ev:"Cái này bao nhiêu tiền?",g:"이거=이것(rút gọn). 얼마=bao nhiêu tiền. Câu hỏi giá cơ bản.",tag:"Mua sắm",lv:"2"},
{k:"회사",r:"hoesa",m:"Công ty",t:"N",ek:"어느 회사에서 일해요?",ev:"Bạn làm ở công ty nào?",g:"에서=tại(nơi làm việc). 일하다=làm việc.",tag:"Công việc",lv:"2"},
{k:"돈",r:"don",m:"Tiền",t:"N",ek:"돈을 모으고 있어요.",ev:"Tôi đang tiết kiệm tiền.",g:"고 있다=đang làm(tiến hành). 모으다=gom góp/tiết kiệm.",tag:"Công việc",lv:"2"},
{k:"여행",r:"yeohaeng",m:"Du lịch",t:"N",ek:"방학에 여행을 가고 싶어요.",ev:"Tôi muốn đi du lịch dịp nghỉ.",g:"방학(nghỉ hè/xuân)+에(vào dịp). 고 싶다=muốn.",tag:"Du lịch",lv:"2"},
{k:"호텔",r:"hotel",m:"Khách sạn",t:"N",ek:"호텔을 예약했어요.",ev:"Tôi đã đặt khách sạn.",g:"예약하다(đặt trước)+았어요(quá khứ).",tag:"Du lịch",lv:"2"},
{k:"문화",r:"munhwa",m:"Văn hóa",t:"N",ek:"한국 문화에 관심이 있어요.",ev:"Tôi có hứng thú với văn hóa Hàn.",g:"에 관심이 있다=có hứng thú với. 없다=không có hứng thú.",tag:"Văn hóa",lv:"2"},
{k:"음악",r:"eumak",m:"Âm nhạc",t:"N",ek:"음악을 들으면서 공부해요.",ev:"Tôi vừa học vừa nghe nhạc.",g:"면서=vừa...vừa(đồng thời). 듣다->들으면서(bất quy tắc ㄷ).",tag:"Giải trí",lv:"2"},
{k:"영화",r:"yeonghwa",m:"Phim điện ảnh",t:"N",ek:"같이 영화 보러 갈까요?",ev:"Chúng ta cùng đi xem phim nhé?",g:"같이=cùng nhau. 보러=để xem. 갈까요?=đi không?(đề nghị).",tag:"Giải trí",lv:"2"},
{k:"운동",r:"undong",m:"Thể dục",t:"N",ek:"매일 운동하는 편이에요.",ev:"Tôi có xu hướng tập mỗi ngày.",g:"는 편이다=có xu hướng/thiên về. 매일=mỗi ngày.",tag:"Sức khỏe",lv:"2"},
{k:"사진",r:"sajin",m:"Ảnh / Chụp ảnh",t:"N",ek:"사진 찍어도 돼요?",ev:"Tôi có thể chụp ảnh không?",g:"아/어도 되다=được phép làm. 찍다(chụp)+어도 돼요?",tag:"Sinh hoạt",lv:"2"},
{k:"시간",r:"sigan",m:"Thời gian",t:"N",ek:"시간이 있으면 같이 가요.",ev:"Nếu có thời gian cùng đi nhé.",g:"(으)면=nếu(điều kiện). 있으면=nếu có. 같이 가요=cùng đi.",tag:"Thời gian",lv:"2"},
{k:"주말",r:"jumal",m:"Cuối tuần",t:"N",ek:"주말에 보통 뭐 해요?",ev:"Cuối tuần bạn thường làm gì?",g:"보통=thường thường. Hỏi thói quen: 보통+시간부사+뭐 해요?",tag:"Thời gian",lv:"2"},
{k:"약속",r:"yakssok",m:"Hẹn / Lời hứa",t:"N",ek:"내일 약속이 있어요.",ev:"Ngày mai tôi có hẹn.",g:"있어요=có(tồn tại). 약속이 있다=có hẹn. 없다=không có hẹn.",tag:"Sinh hoạt",lv:"2"},
{k:"피곤해요",r:"pigonhaeyo",m:"Mệt mỏi",t:"A",ek:"요즘 너무 피곤해요.",ev:"Dạo này tôi mệt quá.",g:"피곤하다->피곤해요. 하다 động từ: bỏ 다+여요->해요. 요즘=dạo này.",tag:"Cảm xúc",lv:"2"},
{k:"힘들어요",r:"himdeureoyo",m:"Vất vả / Khó khăn",t:"A",ek:"한국어가 힘들지만 재미있어요.",ev:"Tiếng Hàn vất vả nhưng thú vị.",g:"지만=nhưng(tương phản). 힘들다+지만+재미있다.",tag:"Cảm xúc",lv:"2"},
// CẤP 3
{k:"경험",r:"gyeongheom",m:"Kinh nghiệm",t:"N",ek:"다양한 경험을 쌓는 것이 중요해요.",ev:"Tích lũy trải nghiệm đa dạng là quan trọng.",g:"는 것=danh hóa ĐT(việc làm gì). 쌓는 것이 중요하다=việc tích lũy quan trọng.",tag:"Phát triển",lv:"3"},
{k:"노력",r:"noryeok",m:"Nỗ lực",t:"N",ek:"노력하면 반드시 성공할 수 있어요.",ev:"Nỗ lực thì chắc chắn có thể thành công.",g:"(으)면=nếu. 반드시=chắc chắn. 을/ㄹ 수 있다=có thể.",tag:"Phát triển",lv:"3"},
{k:"목표",r:"mokpyo",m:"Mục tiêu",t:"N",ek:"올해 목표가 뭐예요?",ev:"Mục tiêu năm nay của bạn là gì?",g:"올해=năm nay. 목표가 뭐예요?=mục tiêu là gì?",tag:"Phát triển",lv:"3"},
{k:"습관",r:"seupkwan",m:"Thói quen",t:"N",ek:"좋은 습관을 만드는 데 시간이 걸려요.",ev:"Tạo thói quen tốt cần thời gian.",g:"는 데 시간이 걸리다=mất thời gian để. 걸리다=mất(thời gian).",tag:"Phát triển",lv:"3"},
{k:"관계",r:"gwangye",m:"Mối quan hệ",t:"N",ek:"인간관계가 복잡해요.",ev:"Quan hệ giữa người với người phức tạp.",g:"인간관계=quan hệ con người. 복잡하다=phức tạp->복잡해요.",tag:"Xã hội",lv:"3"},
{k:"의견",r:"uigyeon",m:"Ý kiến",t:"N",ek:"당신의 의견을 말씀해 주세요.",ev:"Hãy cho biết ý kiến của bạn.",g:"말씀해 주세요=xin hãy nói(kính ngữ). 주세요sau ĐT=xin hãy làm cho tôi.",tag:"Giao tiếp",lv:"3"},
{k:"문제",r:"munje",m:"Vấn đề",t:"N",ek:"이 문제를 어떻게 해결할까요?",ev:"Làm sao giải quyết vấn đề này?",g:"어떻게+해결하다+ㄹ까요(chúng ta nên). Câu bàn luận.",tag:"Giao tiếp",lv:"3"},
{k:"이유",r:"iyu",m:"Lý do",t:"N",ek:"한국어를 배우는 이유가 뭐예요?",ev:"Lý do bạn học tiếng Hàn là gì?",g:"배우는(mệnh đề quan hệ)+이유+가+뭐예요. Hỏi lý do.",tag:"Giao tiếp",lv:"3"},
{k:"결정",r:"gyeoljeong",m:"Quyết định",t:"N",ek:"혼자 결정하기 어려워요.",ev:"Khó quyết định một mình.",g:"기 어렵다=khó để làm. 기 쉽다=dễ để làm. 혼자=một mình.",tag:"Phát triển",lv:"3"},
{k:"연락",r:"yeollak",m:"Liên lạc",t:"N",ek:"연락 주시면 감사하겠습니다.",ev:"Nếu liên lạc tôi rất biết ơn.",g:"감사하겠습니다=tôi sẽ biết ơn(kính ngữ trang trọng). 겠=dự đoán/ý chí.",tag:"Giao tiếp",lv:"3"},
{k:"기억",r:"giieok",m:"Ký ức / Nhớ",t:"N",ek:"어릴 때 기억이 흐릿해요.",ev:"Ký ức hồi nhỏ mờ nhạt rồi.",g:"을/ㄹ 때=khi(thời gian). 어릴 때=khi còn nhỏ. 흐릿하다=mờ nhạt.",tag:"Cảm xúc",lv:"3"},
{k:"발전",r:"baljeon",m:"Phát triển",t:"N",ek:"한국은 빠른 속도로 발전했어요.",ev:"Hàn Quốc đã phát triển với tốc độ nhanh.",g:"빠른(nhanh-tính từ)+속도(tốc độ)+로(bằng/với).",tag:"Xã hội",lv:"3"},
{k:"환경",r:"hwangyeong",m:"Môi trường",t:"N",ek:"환경 보호에 더 관심을 가져야 해요.",ev:"Cần quan tâm hơn đến bảo vệ môi trường.",g:"더(hơn nữa)+관심을 가지다(quan tâm)+아야 하다(phải).",tag:"Xã hội",lv:"3"},
{k:"성격",r:"seonggyeok",m:"Tính cách",t:"N",ek:"성격이 좋은 사람이 좋아요.",ev:"Tôi thích người có tính cách tốt.",g:"성격이 좋은(mệnh đề quan hệ)+사람. Tính từ đứng trước danh từ.",tag:"Con người",lv:"3"},
{k:"인생",r:"insaeng",m:"Cuộc đời",t:"N",ek:"인생은 짧으니까 즐겁게 살아요.",ev:"Cuộc đời ngắn nên hãy sống vui.",g:"으니까=vì/do đó(nguyên nhân chủ quan). 즐겁게=vui vẻ(phó từ).",tag:"Con người",lv:"3"},
{k:"행복",r:"haengbok",m:"Hạnh phúc",t:"N",ek:"행복은 가까운 곳에 있어요.",ev:"Hạnh phúc ở gần thôi.",g:"가까운(gần)+곳(nơi)+에 있다. 가깝다->가까운(bất quy tắc ㅂ).",tag:"Con người",lv:"3"},
{k:"기회",r:"gihoe",m:"Cơ hội",t:"N",ek:"기회가 오면 놓치지 마세요.",ev:"Khi cơ hội đến đừng để lỡ.",g:"지 마세요=đừng(cấm đoán lịch sự). 놓치다=bỏ lỡ.",tag:"Phát triển",lv:"3"},
{k:"준비",r:"junbi",m:"Chuẩn bị",t:"N",ek:"미리 준비하는 것이 중요해요.",ev:"Chuẩn bị trước là quan trọng.",g:"미리(trước)+준비하다+는 것이+중요하다. Danh hóa ĐT.",tag:"Phát triển",lv:"3"},
{k:"선택",r:"seontaek",m:"Lựa chọn",t:"N",ek:"좋은 선택을 했어요.",ev:"Bạn đã có lựa chọn tốt.",g:"좋은+선택+을+하다->했어요(quá khứ).",tag:"Phát triển",lv:"3"},
{k:"부탁",r:"butak",m:"Nhờ vả",t:"N",ek:"한 가지 부탁이 있어요.",ev:"Tôi có một việc muốn nhờ.",g:"한 가지(một điều)+부탁이 있다. Mở đầu lịch sự khi cần nhờ người.",tag:"Giao tiếp",lv:"3"},
{k:"느끼다",r:"neukkida",m:"Cảm thấy",t:"V",ek:"한국에서 많은 것을 느꼈어요.",ev:"Tôi đã cảm nhận được nhiều điều ở Hàn.",g:"많은 것을=nhiều điều. 느꼈어요=느끼다+었어요(quá khứ).",tag:"Cảm xúc",lv:"3"},
// CẤP 4
{k:"가능성",r:"ganeungseong",m:"Khả năng / Tiềm năng",t:"N",ek:"이 계획이 실현될 가능성이 있어요.",ev:"Kế hoạch này có khả năng được thực hiện.",g:"이/가 될 가능성=khả năng trở thành. 실현되다=được thực hiện(피동).",tag:"Học thuật",lv:"4"},
{k:"논리",r:"nolli",m:"Logic / Lý luận",t:"N",ek:"논리적인 사고가 필요해요.",ev:"Cần tư duy logic.",g:"논리적인=có tính logic. 적(접미사)=tính/mang tính. 필요하다=cần.",tag:"Học thuật",lv:"4"},
{k:"영향",r:"yeonghyang",m:"Ảnh hưởng",t:"N",ek:"SNS가 젊은이들에게 큰 영향을 미쳐요.",ev:"MXH ảnh hưởng lớn đến giới trẻ.",g:"에게=với/cho(người nhận). 영향을 미치다=tạo ảnh hưởng.",tag:"Xã hội",lv:"4"},
{k:"과정",r:"gwajeong",m:"Quá trình",t:"N",ek:"결과보다 과정이 중요할 수 있어요.",ev:"Quá trình có thể quan trọng hơn kết quả.",g:"보다=hơn(so sánh). 결과보다 과정이=quá trình hơn kết quả.",tag:"Học thuật",lv:"4"},
{k:"제도",r:"jedo",m:"Chế độ / Hệ thống",t:"N",ek:"사회 제도를 개선해야 한다.",ev:"Cần phải cải thiện chế độ xã hội.",g:"아야/어야 한다=phải. 개선하다=cải thiện. 한다=văn viết trang trọng.",tag:"Xã hội",lv:"4"},
{k:"현상",r:"hyeonsang",m:"Hiện tượng",t:"N",ek:"이 현상의 원인을 분석해야 해요.",ev:"Cần phân tích nguyên nhân hiện tượng này.",g:"의=trợ từ sở hữu. 현상의 원인=nguyên nhân của hiện tượng.",tag:"Học thuật",lv:"4"},
{k:"해결책",r:"haegyeolchaek",m:"Giải pháp",t:"N",ek:"근본적인 해결책을 찾아야 해요.",ev:"Cần tìm giải pháp căn bản.",g:"근본적인=căn bản/gốc rễ. 찾아야 해요=phải tìm.",tag:"Học thuật",lv:"4"},
{k:"의식",r:"uisik",m:"Ý thức / Nhận thức",t:"N",ek:"환경 보호 의식을 높여야 해요.",ev:"Cần nâng cao ý thức bảo vệ môi trường.",g:"높이다=nâng cao(사동). 을 높이다=nâng cao cái gì.",tag:"Xã hội",lv:"4"},
{k:"갈등",r:"galdeung",m:"Mâu thuẫn",t:"N",ek:"세대 간 갈등을 줄이려면 대화가 필요해요.",ev:"Để giảm mâu thuẫn thế hệ cần đối thoại.",g:"으려면=để có thể/nếu muốn. 줄이다=giảm bớt. 세대 간=giữa các thế hệ.",tag:"Xã hội",lv:"4"},
{k:"반면",r:"banmyeon",m:"Mặt khác / Trong khi đó",t:"D",ek:"도시는 편리한 반면 복잡해요.",ev:"Thành phố tiện lợi nhưng mặt khác phức tạp.",g:"는 반면(에)=mặt khác(đối lập). Liên từ văn viết quan trọng trong TOPIK.",tag:"Học thuật",lv:"4"},
{k:"경쟁",r:"gyeongjaeng",m:"Cạnh tranh",t:"N",ek:"치열한 경쟁 속에서 살아남으려면 실력이 있어야 해요.",ev:"Để sống sót trong cạnh tranh khốc liệt cần thực lực.",g:"속에서=trong(không gian). 살아남다=sống sót. 으려면=nếu muốn.",tag:"Xã hội",lv:"4"},
{k:"복잡하다",r:"bokjaphada",m:"Phức tạp",t:"A",ek:"상황이 생각보다 복잡했어요.",ev:"Tình huống phức tạp hơn tôi nghĩ.",g:"보다=hơn. 생각보다=hơn tưởng. 복잡했어요=quá khứ.",tag:"Tính từ",lv:"4"},
{k:"비교",r:"bigyo",m:"So sánh",t:"N",ek:"두 제품을 비교해 봤어요.",ev:"Tôi đã thử so sánh hai sản phẩm.",g:"아/어 보다=thử làm. 비교해 봤어요=đã thử so sánh.",tag:"Học thuật",lv:"4"},
{k:"추상적",r:"chusamjeok",m:"Trừu tượng",t:"A",ek:"너무 추상적인 표현이에요.",ev:"Cách diễn đạt quá trừu tượng.",g:"추상적인=trừu tượng(추상+적+인). 표현=cách diễn đạt.",tag:"Học thuật",lv:"4"},
{k:"전반적",r:"jeonbanjeok",m:"Tổng thể / Nhìn chung",t:"A",ek:"전반적으로 좋은 결과예요.",ev:"Nhìn chung kết quả tốt.",g:"전반적으로=nhìn chung(phó từ). 결과=kết quả.",tag:"Học thuật",lv:"4"},
{k:"기여하다",r:"giyeohada",m:"Đóng góp",t:"V",ek:"사회에 기여하고 싶어요.",ev:"Tôi muốn đóng góp cho xã hội.",g:"에 기여하다=đóng góp cho/vào. 고 싶다=muốn.",tag:"Xã hội",lv:"4"},
];

// ═══════════════════════════════════════════════════════
// STATE & CONSTANTS
// ═══════════════════════════════════════════════════════
let fcWords=[],fcIdx=0,fcLearned=new Set(),activeLv='';
let qWords=[],qIdx=0,qRight=0,qWrong=0;
let swWord=null,swStrokes=[],swCur=0,swPlaying=false,swTimer=null,swSylIdx=0;

const LVC={1:'lv-1',2:'lv-2',3:'lv-3',4:'lv-4'};
const LVN={1:'🟢 Sơ cấp',2:'🔵 Trung cấp',3:'🟣 Cao cấp',4:'🔴 TOPIK'};
const TPN={N:'명사 Danh từ',V:'동사 Động từ',A:'형용사 Tính từ',D:'부사 Phó từ',E:'표현 Cụm từ',Nu:'수사 Số từ'};

function initApp(){
  document.getElementById('stat-total').textContent=words.length;
  const tags=[...new Set(words.map(w=>w.tag).filter(Boolean))];
  ['fc-tag','list-tag'].forEach(id=>{
    const el=document.getElementById(id);
    el.innerHTML='<option value="">Tất cả chủ đề</option>';
    tags.forEach(t=>el.innerHTML+=`<option value="${t}">${t}</option>`);
  });
  applyFilter();startQuiz();renderStrokeGrid(words);renderList();
}
function switchTab(name){
  document.querySelectorAll('.tab').forEach((t,i)=>t.classList.toggle('active',['flashcard','quiz','stroke','list'][i]===name));
  document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));
  document.getElementById('panel-'+name).classList.add('active');
}

// ── Flashcard ──
function setPillLevel(el,lv){
  document.querySelectorAll('.pill').forEach(p=>p.classList.remove('active'));
  el.classList.add('active');activeLv=lv;applyFilter();
}
function applyFilter(){
  const tag=document.getElementById('fc-tag').value;
  fcWords=words.filter(w=>(!activeLv||w.lv===activeLv)&&(!tag||w.tag===tag));
  fcIdx=0;document.getElementById('flip-card').classList.remove('flipped');
  renderCard();
  document.getElementById('stat-level').textContent=activeLv?(LVN[activeLv]||'').replace(/^../,''):'Tất cả';
}
function renderCard(){
  if(!fcWords.length){document.getElementById('fc-word').textContent='Không có từ';return;}
  const w=fcWords[fcIdx];
  document.getElementById('fc-index').textContent=fcIdx+1;
  document.getElementById('fc-total').textContent=fcWords.length;
  document.getElementById('fc-word').textContent=w.k;
  document.getElementById('fc-roman').textContent=w.r||'';
  document.getElementById('fc-meaning').textContent=w.m||'';
  document.getElementById('fc-ex-kor').textContent=w.ek||'';
  document.getElementById('fc-ex-viet').textContent=w.ev||'';
  document.getElementById('fc-grammar').textContent='📖 '+(w.g||'');
  ['fc-tag-label','fc-tag-b'].forEach(id=>document.getElementById(id).textContent=w.tag||'');
  const lc=LVC[w.lv]||'lv-1',ln=LVN[w.lv]||'';
  ['fc-level-label','fc-level-b'].forEach(id=>{const e=document.getElementById(id);e.textContent=ln;e.className='card-level '+lc;});
  const te=document.getElementById('fc-type');
  if(te){te.textContent=TPN[w.t]||'';te.className='card-type tp-'+(w.t||'');}
  document.getElementById('fc-progress').style.width=((fcIdx+1)/fcWords.length*100).toFixed(1)+'%';
  document.getElementById('stat-learned').textContent=fcLearned.size;
}
function flipCard(){document.getElementById('flip-card').classList.toggle('flipped');}
function nextCard(){fcIdx=(fcIdx+1)%fcWords.length;document.getElementById('flip-card').classList.remove('flipped');renderCard();}
function prevCard(){fcIdx=(fcIdx-1+fcWords.length)%fcWords.length;document.getElementById('flip-card').classList.remove('flipped');renderCard();}
function shuffleCards(){fcWords.sort(()=>Math.random()-.5);fcIdx=0;document.getElementById('flip-card').classList.remove('flipped');renderCard();showToast('🔀 Đã xáo trộn!');}
function markCard(known){
  const w=fcWords[fcIdx];
  if(known){fcLearned.add(w.k);showToast('✓ Đã nhớ!');}
  else{fcLearned.delete(w.k);showToast('✗ Chưa nhớ');}
  document.getElementById('stat-learned').textContent=fcLearned.size;nextCard();
}
function speakCurrent(){if(fcWords[fcIdx])speak(fcWords[fcIdx].k);}

// ── Quiz ──
function startQuiz(){
  const lv=document.getElementById('quiz-level').value;
  qWords=(lv?words.filter(w=>w.lv===lv):[...words]).sort(()=>Math.random()-.5);
  qIdx=0;qRight=0;qWrong=0;
  document.getElementById('q-correct').textContent=0;
  document.getElementById('q-wrong').textContent=0;
  document.getElementById('q-num').textContent=0;
  document.getElementById('q-total').textContent=qWords.length;
  renderQ();
}
function renderQ(){
  const area=document.getElementById('quiz-area');
  if(!qWords.length){area.innerHTML='<div class="empty-state"><div class="big">📋</div>Không có từ</div>';return;}
  if(qIdx>=qWords.length){
    const pct=Math.round(qRight/qWords.length*100);
    area.innerHTML=`<div class="quiz-result"><div class="big">${pct}%</div><h2>${pct>=80?'🎉 Xuất sắc!':pct>=60?'👏 Khá tốt!':'📚 Cần ôn thêm!'}</h2><p>Đúng: <strong>${qRight}</strong> / Sai: <strong>${qWrong}</strong> / Tổng: <strong>${qWords.length}</strong></p><br><button class="btn btn-primary" onclick="startQuiz()">↺ Làm lại</button></div>`;
    return;
  }
  const w=qWords[qIdx];
  const pool=words.filter(x=>x.k!==w.k);
  const opts=[w];
  while(opts.length<4&&pool.length) opts.push(pool.splice(Math.floor(Math.random()*pool.length),1)[0]);
  opts.sort(()=>Math.random()-.5);
  area.innerHTML=`<div class="quiz-question-box"><div class="quiz-q-label">Từ này có nghĩa là gì?</div><div class="quiz-word">${w.k}</div><div class="quiz-roman">${w.r||''}</div></div><div class="quiz-options">${opts.map(o=>`<button class="quiz-opt" onclick="pickOpt(this,'${o.k.replace(/'/g,"\\'")}','${w.k.replace(/'/g,"\\'")}')">${o.m}</button>`).join('')}</div><div id="quiz-fb"></div>`;
}
function pickOpt(el,chosen,correct){
  document.querySelectorAll('.quiz-opt').forEach(b=>b.disabled=true);
  const fb=document.getElementById('quiz-fb');
  if(chosen===correct){
    el.classList.add('correct');qRight++;
    fb.className='quiz-feedback correct';fb.textContent='✓ Chính xác!';speak(correct);
  } else {
    el.classList.add('wrong');qWrong++;
    const cw=words.find(w=>w.k===correct);
    document.querySelectorAll('.quiz-opt').forEach(b=>{if(cw&&b.textContent===cw.m)b.classList.add('correct');});
    fb.className='quiz-feedback wrong';fb.textContent='✗ Sai rồi!';
  }
  qIdx++;
  document.getElementById('q-correct').textContent=qRight;
  document.getElementById('q-wrong').textContent=qWrong;
  document.getElementById('q-num').textContent=qIdx;
  setTimeout(()=>renderQ(),1400);
}

// ── Stroke ──
function renderStrokeGrid(list){
  document.getElementById('stroke-word-grid').innerHTML=list.map(w=>{
    const ok=hasData(w.k.charAt(0));
    return `<div class="stroke-word-row${ok?' has-data':''}" onclick="selectSW(${words.indexOf(w)})"><div class="stroke-word-korean">${w.k}</div><div class="stroke-word-info"><div class="stroke-word-roman">${w.r||''}</div><div class="stroke-word-meaning">${w.m}</div></div></div>`;
  }).join('');
}
function filterStroke(q){
  renderStrokeGrid(words.filter(w=>w.k.includes(q)||(w.m||'').toLowerCase().includes(q.toLowerCase())));
}
function selectSW(idx){
  if(swTimer){clearInterval(swTimer);swTimer=null;swPlaying=false;}
  swWord=words[idx];swSylIdx=0;
  document.querySelectorAll('.stroke-word-row').forEach(e=>e.classList.remove('active'));
  document.getElementById('stroke-viewer').style.display='flex';
  document.getElementById('sv-title').textContent=swWord.k+' — '+swWord.m;
  buildSylPicker();selectSyl(0);
}
function buildSylPicker(){
  const syls=[...swWord.k];
  document.getElementById('syl-picker').innerHTML=syls.map((s,i)=>`<button class="syl-btn${hasData(s)?' has-data':''}${i===0?' active':''}" onclick="selectSyl(${i})">${s}</button>`).join('');
}
function selectSyl(idx){
  swSylIdx=idx;
  document.querySelectorAll('.syl-btn').forEach((b,i)=>b.classList.toggle('active',i===idx));
  if(swTimer){clearInterval(swTimer);swTimer=null;swPlaying=false;}
  document.getElementById('btn-play').textContent='▶ Phát';
  const char=[...swWord.k][idx];
  const jamo=decompose(char);
  if(!jamo){swStrokes=[];renderStaticSVG(char);document.getElementById('sv-note').textContent='Không phải Hangul chuẩn.';document.getElementById('sv-counter').textContent='';return;}
  swStrokes=getSylStrokes(char)||[];swCur=0;
  const parts=[jamo.cho,jamo.jung,jamo.jong].filter(Boolean);
  const missing=[...new Set(swStrokes.filter(s=>!s.seg).map(s=>s.jamo))];
  document.getElementById('sv-note').textContent=missing.length?('⚠️ Chưa có data: '+missing.join(' ')):('✅ '+parts.join(' + ')+' — '+swStrokes.length+' nét');
  renderSVG();updateCtr();
}
function renderSVG(){
  const wrap=document.getElementById('svg-wrap');
  const char=swWord?[...swWord.k][swSylIdx]:'';
  let s=`<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">`;
  s+=`<rect width="100" height="100" fill="white"/>`;
  s+=`<line x1="50" y1="0" x2="50" y2="100" stroke="#e8e8e8" stroke-width="0.6" stroke-dasharray="2,2"/>`;
  s+=`<line x1="0" y1="50" x2="100" y2="50" stroke="#e8e8e8" stroke-width="0.6" stroke-dasharray="2,2"/>`;
  s+=`<rect width="100" height="100" fill="none" stroke="#ccc" stroke-width="0.8"/>`;
  if(!swStrokes.length||swStrokes.every(x=>!x.seg)){
    s+=`<text x="50" y="65" font-family="Noto Sans KR,sans-serif" font-size="48" font-weight="bold" text-anchor="middle" fill="#1a1a2e">${char}</text>`;
  } else {
    swStrokes.forEach(st=>{if(!st.seg)return;s+=`<path d="${toPath(st.seg)}" fill="none" stroke="#ebebeb" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>`;});
    for(let i=0;i<swCur&&i<swStrokes.length;i++){
      const st=swStrokes[i];if(!st.seg)continue;
      const last=i===swCur-1;
      s+=`<path d="${toPath(st.seg)}" fill="none" stroke="${last?'#c084fc':'#1a1a2e'}" stroke-width="${last?4.5:3.5}" stroke-linecap="round" stroke-linejoin="round"/>`;
      if(last){const p=st.seg;s+=`<circle cx="${f(p[1])}" cy="${f(p[2])}" r="2.5" fill="#c084fc"/>`;}
    }
  }
  s+=`</svg>`;wrap.innerHTML=s;
}
function renderStaticSVG(char){
  document.getElementById('svg-wrap').innerHTML=`<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg"><rect width="100" height="100" fill="white"/><line x1="50" y1="0" x2="50" y2="100" stroke="#e8e8e8" stroke-width="0.6" stroke-dasharray="2,2"/><line x1="0" y1="50" x2="100" y2="50" stroke="#e8e8e8" stroke-width="0.6" stroke-dasharray="2,2"/><rect width="100" height="100" fill="none" stroke="#ccc" stroke-width="0.8"/><text x="50" y="65" font-family="Noto Sans KR,sans-serif" font-size="48" font-weight="bold" text-anchor="middle" fill="#1a1a2e">${char}</text></svg>`;
}
function updateCtr(){
  const t=swStrokes.length,c=swCur;
  document.getElementById('sv-counter').textContent=!t?'':c===0?('Tổng '+t+' nét — nhấn ▶ hoặc Nét sau ›'):c>=t?('✅ Hoàn thành '+t+'/'+t+' nét'):('Nét '+c+'/'+t+': '+swStrokes[c-1].label);
}
function nextStroke(){if(swCur<swStrokes.length)swCur++;renderSVG();updateCtr();}
function prevStroke(){if(swCur>0)swCur--;renderSVG();updateCtr();}
function resetStrokes(){if(swTimer){clearInterval(swTimer);swTimer=null;}swPlaying=false;document.getElementById('btn-play').textContent='▶ Phát';swCur=0;renderSVG();updateCtr();}
function playStrokes(){
  if(!swStrokes.length)return;
  if(swPlaying){clearInterval(swTimer);swTimer=null;swPlaying=false;document.getElementById('btn-play').textContent='▶ Phát';return;}
  swCur=0;renderSVG();swPlaying=true;document.getElementById('btn-play').textContent='⏸ Dừng';
  swTimer=setInterval(()=>{swCur++;renderSVG();updateCtr();if(swCur>=swStrokes.length){clearInterval(swTimer);swTimer=null;swPlaying=false;document.getElementById('btn-play').textContent='▶ Phát lại';}},850);
}
function speakStroke(){if(swWord)speak(swWord.k);}

// ── List ──
function renderList(){
  const q=(document.getElementById('list-search').value||'').toLowerCase();
  const tag=document.getElementById('list-tag').value;
  const lv=document.getElementById('list-level').value;
  const fl=words.filter(w=>(!q||w.k.includes(q)||(w.m||'').toLowerCase().includes(q)||(w.r||'').toLowerCase().includes(q))&&(!tag||w.tag===tag)&&(!lv||w.lv===lv));
  const tbl=document.getElementById('word-table');
  if(!fl.length){tbl.innerHTML='<div class="empty-state"><div class="big">🔍</div>Không tìm thấy từ nào</div>';return;}
  tbl.innerHTML=`<table><thead><tr><th>Tiếng Hàn</th><th>Phiên âm</th><th>Nghĩa</th><th>Từ loại</th><th>Ngữ pháp</th><th>Cấp</th><th></th></tr></thead><tbody>${fl.map(w=>`<tr><td><div class="kor-cell">${w.k}</div></td><td><div class="roman-cell">${w.r||''}</div></td><td>${w.m||''}</td><td>${w.t?`<span class="lv-badge tp-${w.t}">${TPN[w.t]||''}</span>`:''}</td><td><div class="grammar-cell">${w.g||''}</div></td><td><span class="lv-badge ${LVC[w.lv]||''}">${LVN[w.lv]||''}</span></td><td><button class="play-btn" onclick="speak('${w.k.replace(/'/g,"\\'")}')">🔊</button></td></tr>`).join('')}</tbody></table>`;
}

// ── TTS ──
function speak(text){
  if(!text||!('speechSynthesis' in window))return;
  window.speechSynthesis.cancel();
  const u=new SpeechSynthesisUtterance(text);
  u.lang='ko-KR';u.rate=0.82;
  const v=window.speechSynthesis.getVoices().find(v=>v.lang.startsWith('ko'));
  if(v)u.voice=v;
  window.speechSynthesis.speak(u);
}
if('speechSynthesis' in window){
  window.speechSynthesis.getVoices();
  window.speechSynthesis.addEventListener('voiceschanged',()=>window.speechSynthesis.getVoices());
}
// ── Toast ──
let toastT;
function showToast(msg){
  const t=document.getElementById('toast');
  t.textContent=msg;t.classList.add('show');
  clearTimeout(toastT);toastT=setTimeout(()=>t.classList.remove('show'),2200);
}
initApp();
</script>
</body>
</html>
