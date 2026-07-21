<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kiểm Tra Từ Vựng: Sức Khỏe</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,500;0,700;1,600&family=Quicksand:wght@400;500;600;700&family=Caveat:wght@500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#eef6fb; --bg2:#dcecf7; --primary:#2f8fd1; --primary-dark:#1f5f8f; --primary-light:#bfe0f5;
    --accent:#ff8a80; --accent2:#5ec6a0; --card:#ffffff; --text:#173a52; --muted:#6a8ba3;
    --correct:#2e9e52; --correct-bg:#e3f7e6; --wrong:#e0523f; --wrong-bg:#fdeae7;
    --lvl1:#7fc7e0; --lvl2:#5ec6a0; --lvl3:#ff8a80; --lvl4:#ffc94a; --lvl5:#9d8cf0;
    --shadow:0 8px 24px rgba(31,95,143,0.14); --radius:18px;
  }
  *{box-sizing:border-box;}
  body{margin:0; font-family:'Quicksand',sans-serif; background:radial-gradient(circle at 10% 10%, var(--bg2), transparent 40%),radial-gradient(circle at 90% 20%, var(--primary-light), transparent 45%), var(--bg); color:var(--text); min-height:100vh; position:relative; overflow-x:hidden; padding-bottom:60px;}
  h1,h2,h3{font-family:'Fraunces',serif;}
  .float-deco{position:fixed; opacity:0.16; z-index:0; pointer-events:none; animation:floaty 7s ease-in-out infinite;}
  @keyframes floaty{0%,100%{transform:translateY(0px) rotate(0deg);} 50%{transform:translateY(-18px) rotate(8deg);}}
  .deco1{top:6%; left:3%; width:65px;} .deco2{top:62%; left:2%; width:55px; animation-delay:1.5s;}
  .deco3{top:14%; right:4%; width:70px; animation-delay:0.8s;} .deco4{top:76%; right:6%; width:60px; animation-delay:2.2s;}
  .deco5{top:42%; left:47%; width:50px; animation-delay:3s;}

  .wrap{max-width:940px; margin:0 auto; padding:28px 18px; position:relative; z-index:1;}
  header.hero{text-align:center; background:linear-gradient(135deg, var(--primary) 0%, #5aa8e0 100%); color:#fff; border-radius:24px; padding:36px 24px; box-shadow:var(--shadow);}
  header.hero h1{font-size:2rem; margin:0 0 8px; font-weight:700;}
  header.hero p{margin:4px 0; opacity:0.95; font-size:0.98rem;}
  .badge-row{display:flex; gap:10px; justify-content:center; flex-wrap:wrap; margin-top:16px;}
  .badge{background:rgba(255,255,255,0.18); border:1px solid rgba(255,255,255,0.5); padding:6px 14px; border-radius:999px; font-size:0.82rem;}

  .info-toggle{display:block; margin:22px auto 0; background:#fff; color:var(--primary-dark); border:2px solid var(--primary-light); border-radius:14px; padding:14px 18px; cursor:pointer; font-family:'Quicksand'; font-weight:600; box-shadow:var(--shadow); width:100%; text-align:left; font-size:0.95rem;}
  .info-panel{display:none; background:#fff; border-radius:14px; padding:18px 20px; margin-top:8px; box-shadow:var(--shadow); font-size:0.88rem; line-height:1.7;}
  .info-panel.show{display:block;}
  .info-panel ul{margin:8px 0; padding-left:20px;}
  .info-panel li{margin-bottom:4px;}

  .progress-bar-outer{background:var(--bg2); border-radius:999px; height:14px; overflow:hidden; margin-top:16px;}
  .progress-bar-inner{background:linear-gradient(90deg, var(--accent), var(--primary)); height:100%; width:0%; transition:width .4s ease;}

  section.block{background:var(--card); border-radius:var(--radius); padding:24px 22px; margin-top:26px; box-shadow:var(--shadow); border:1px solid #e3f0f9; border-top:6px solid var(--lvl1);}
  section.block.lvl2{border-top-color:var(--lvl2);} section.block.lvl3{border-top-color:var(--lvl3);}
  section.block.lvl4{border-top-color:var(--lvl4);} section.block.lvl5{border-top-color:var(--lvl5);}
  .block-head{display:flex; align-items:flex-start; gap:12px; margin-bottom:6px;}
  .block-icon{font-size:1.6rem;}
  .block-title{font-size:1.22rem; color:var(--primary-dark); margin:0;}
  .citation{font-family:'Caveat',cursive; color:#d97a5c; font-size:1.1rem; margin:0 0 14px;}
  .subtext{color:var(--muted); font-size:0.88rem; margin-bottom:16px;}

  /* Flashcards */
  .flash-grid{display:grid; grid-template-columns:repeat(auto-fill, minmax(190px,1fr)); gap:14px; margin-bottom:10px;}
  .flash-card{background:var(--bg2); border-radius:14px; padding:18px 14px; text-align:center; cursor:pointer; min-height:110px; display:flex; align-items:center; justify-content:center; transition:background .2s; border:2px solid transparent;}
  .flash-card:hover{border-color:var(--primary-light);}
  .flash-card.flipped{background:var(--primary-light);}
  .flash-front{font-weight:700; font-size:1.05rem; color:var(--primary-dark);}
  .flash-back{display:none; font-size:0.82rem; line-height:1.5;}
  .flash-card.flipped .flash-front{display:none;}
  .flash-card.flipped .flash-back{display:block;}
  .flash-back .ipa{color:#d97a5c; font-family:'Caveat',cursive; font-size:1.1rem;}
  .flash-back .pos{font-style:italic; color:var(--muted);}
  .flash-progress{font-size:0.82rem; color:var(--muted);}

  .q{margin-bottom:16px; padding:14px 16px; border-radius:14px; background:#fbfdfe; border:1px solid #eef6fb;}
  .q-text{font-weight:600; margin-bottom:10px; font-size:0.96rem;}
  .options{display:flex; flex-direction:column; gap:8px;}
  .opt{background:#fff; border:2px solid var(--bg2); border-radius:10px; padding:9px 12px; cursor:pointer; font-size:0.9rem; transition:all .15s ease;}
  .opt:hover{border-color:var(--primary-light);}
  .opt.correct{border-color:var(--correct); background:var(--correct-bg); color:var(--correct); font-weight:700;}
  .opt.wrong{border-color:var(--wrong); background:var(--wrong-bg); color:var(--wrong);}
  .opt.disabled{pointer-events:none;}
  input.text-answer{padding:8px 10px; border-radius:10px; border:2px solid var(--bg2); font-family:'Quicksand'; font-size:0.92rem; width:100%;}
  textarea.essay-answer{width:100%; min-height:70px; padding:10px; border-radius:10px; border:2px solid var(--bg2); font-family:'Quicksand'; font-size:0.9rem; resize:vertical;}
  input.text-answer:focus, textarea.essay-answer:focus{outline:none; border-color:var(--primary);}
  .feedback-line{margin-top:8px; font-size:0.85rem; font-weight:600;}
  .feedback-line.ok{color:var(--correct);} .feedback-line.bad{color:var(--wrong);}
  .attempts-left{font-size:0.78rem; color:var(--muted); margin-top:4px;}
  .sample-answer{margin-top:8px; background:var(--bg2); border-radius:10px; padding:10px 12px; font-size:0.85rem; display:none;}
  .sample-answer.show{display:block;}
  .btn{background:var(--primary); color:#fff; border:none; padding:11px 22px; border-radius:12px; font-weight:700; cursor:pointer; font-family:'Quicksand'; font-size:0.94rem; box-shadow:0 4px 12px rgba(47,143,209,0.3);}
  .btn.small{padding:6px 14px; font-size:0.8rem; box-shadow:none;}
  .btn.retry{background:var(--accent);}
  .btn.ghost{background:transparent; color:var(--primary-dark); border:2px solid var(--primary-light); box-shadow:none;}
  .btn:disabled{opacity:0.5; cursor:not-allowed;}
  .section-score{margin-top:14px; font-weight:700; color:var(--primary-dark);}
  .final-panel{background:linear-gradient(135deg, var(--accent) 0%, #ffb199 100%); border-radius:20px; padding:28px; margin-top:30px; text-align:center; color:#5a1e00; box-shadow:var(--shadow); display:none;}
  .final-panel.show{display:block;}
  .final-score{font-size:2.4rem; font-weight:700; margin:10px 0;}
  .final-msg{font-family:'Caveat',cursive; font-size:1.3rem;}
  .history-panel{margin-top:16px; background:#fff; border-radius:14px; padding:16px; box-shadow:var(--shadow); font-size:0.85rem;}
  .history-panel h4{margin:0 0 8px; color:var(--primary-dark);}
  .history-row{display:flex; justify-content:space-between; padding:4px 0; border-bottom:1px solid #eef6fb;}
  footer.refs{margin-top:36px; background:#e4f1fa; border-radius:16px; padding:20px 22px; font-size:0.82rem; color:var(--muted); line-height:1.7;}
  footer.refs h4{color:var(--primary-dark); margin:0 0 8px;}
</style>
</head>
<body>

<svg class="float-deco deco1" viewBox="0 0 64 64" fill="none"><path d="M32 56 C10 40 4 26 14 16 C22 8 32 14 32 22 C32 14 42 8 50 16 C60 26 54 40 32 56 Z" fill="#ff8a80" stroke="#d9584a" stroke-width="2"/><path d="M6 32 L18 32 L22 20 L28 44 L34 26 L38 32 L58 32" stroke="#ffffff" stroke-width="2" fill="none"/></svg>
<svg class="float-deco deco2" viewBox="0 0 64 64" fill="none"><rect x="24" y="6" width="16" height="52" rx="4" fill="#ffffff" stroke="#2f8fd1" stroke-width="3"/><rect x="6" y="24" width="52" height="16" rx="4" fill="#ffffff" stroke="#2f8fd1" stroke-width="3"/></svg>
<svg class="float-deco deco3" viewBox="0 0 64 64" fill="none"><ellipse cx="24" cy="32" rx="12" ry="20" fill="#5ec6a0" stroke="#3a9a76" stroke-width="2" transform="rotate(-30 24 32)"/><ellipse cx="40" cy="32" rx="12" ry="20" fill="#ffffff" stroke="#3a9a76" stroke-width="2" transform="rotate(-30 40 32)"/></svg>
<svg class="float-deco deco4" viewBox="0 0 64 64" fill="none"><circle cx="32" cy="14" r="8" fill="none" stroke="#2f8fd1" stroke-width="3"/><path d="M32 22 L32 40 C32 50 42 50 42 40" stroke="#2f8fd1" stroke-width="3" fill="none"/><circle cx="44" cy="42" r="5" fill="#2f8fd1"/></svg>
<svg class="float-deco deco5" viewBox="0 0 64 64" fill="none"><rect x="28" y="6" width="8" height="40" rx="4" fill="#ffffff" stroke="#ff8a80" stroke-width="2"/><circle cx="32" cy="52" r="8" fill="#ff8a80"/></svg>

<div class="wrap">
  <header class="hero">
    <h1>🩺 Kiểm Tra Từ Vựng: Sức Khỏe 🩺</h1>
    <p>Health &amp; Medicine Vocabulary</p>
    <p>10 từ vựng &middot; Ôn tập chủ động &middot; Chấm điểm &amp; lưu lịch sử</p>
    <div class="badge-row">
      <span class="badge">Ôn tập</span>
      <span class="badge">Nghĩa - Từ loại - Phát âm</span>
      <span class="badge">Trắc nghiệm</span>
      <span class="badge">Tự luận</span>
    </div>
  </header>

  <button class="info-toggle" id="infoToggle">📚 Vì sao bài kiểm tra này được thiết kế như vậy? (bấm để xem)</button>
  <div class="info-panel" id="infoPanel">
    <p>Bài kiểm tra áp dụng các phương pháp <strong>ôn tập và kiểm tra chủ động</strong> đã được nghiên cứu khoa học chứng minh hiệu quả:</p>
    <ul>
      <li><strong>Ôn tập bằng thẻ ghi nhớ (Flashcards):</strong> giúp tiếp xúc lại từ vựng trước khi kiểm tra (Levels of Processing - Craik &amp; Lockhart, 1972).</li>
      <li><strong>Kiểm tra 3 khía cạnh của từ (nghĩa, từ loại, cách đọc):</strong> xử lý từ vựng ở nhiều chiều sâu khác nhau giúp ghi nhớ bền vững hơn.</li>
      <li><strong>Trắc nghiệm theo ngữ cảnh:</strong> rèn khả năng suy luận và sử dụng từ đúng ngữ cảnh (Retrieval Practice - Roediger &amp; Karpicke, 2006).</li>
      <li><strong>Tự luận - tự viết câu:</strong> đây là hình thức ôn tập chủ động và hiệu quả nhất vì học sinh phải tự sản sinh ra ngôn ngữ (Generation Effect - Slamecka &amp; Graf, 1978). Hệ thống sẽ kiểm tra xem câu có dùng đúng từ vựng yêu cầu không; giáo viên nên xem lại nội dung chi tiết.</li>
      <li>Mỗi câu trắc nghiệm được làm lại tối đa 3 lần. Điểm số và lịch sử làm bài được lưu lại trên máy của em.</li>
    </ul>
  </div>

  <div class="progress-bar-outer"><div class="progress-bar-inner" id="overallProgress"></div></div>
  <p style="text-align:center; font-size:0.82rem; color:var(--muted); margin-top:6px;" id="overallProgressLabel">Đã hoàn thành 0/6 phần</p>

  <!-- PHẦN 1: FLASHCARD ÔN TẬP -->
  <section class="block" id="section1">
    <div class="block-head"><span class="block-icon">🔄</span><h2 class="block-title">Phần 1 - Ôn lại từ vựng (Flashcards)</h2></div>
    <p class="citation">"Levels of Processing" - Craik &amp; Lockhart (1972)</p>
    <p class="subtext">Bấm vào từng thẻ để xem phiên âm, từ loại và nghĩa. Hãy xem hết cả 10 thẻ trước khi qua phần kiểm tra!</p>
    <div class="flash-grid" id="flashGrid"></div>
    <p class="flash-progress" id="flashProgress">Đã xem: 0/10 thẻ</p>
  </section>

  <!-- PHẦN 2: KIỂM TRA NGHĨA -->
  <section class="block lvl2" id="section2">
    <div class="block-head"><span class="block-icon">💬</span><h2 class="block-title">Phần 2 - Kiểm tra nghĩa của từ</h2></div>
    <p class="subtext">Chọn nghĩa tiếng Việt đúng của mỗi từ.</p>
    <div id="meaningContainer"></div>
    <button class="btn" id="checkMeaning">Kiểm tra Phần 2</button>
    <p class="section-score" id="meaningScore"></p>
  </section>

  <!-- PHẦN 3: KIỂM TRA TỪ LOẠI -->
  <section class="block lvl3" id="section3">
    <div class="block-head"><span class="block-icon">🗂️</span><h2 class="block-title">Phần 3 - Kiểm tra từ loại</h2></div>
    <p class="subtext">Chọn đúng từ loại của mỗi từ/cụm từ.</p>
    <div id="posContainer"></div>
    <button class="btn" id="checkPos">Kiểm tra Phần 3</button>
    <p class="section-score" id="posScore"></p>
  </section>

  <!-- PHẦN 4: KIỂM TRA PHÁT ÂM -->
  <section class="block lvl4" id="section4">
    <div class="block-head"><span class="block-icon">🔊</span><h2 class="block-title">Phần 4 - Kiểm tra cách đọc (phiên âm)</h2></div>
    <p class="subtext">Chọn phiên âm IPA đúng của mỗi từ.</p>
    <div id="pronContainer"></div>
    <button class="btn" id="checkPron">Kiểm tra Phần 4</button>
    <p class="section-score" id="pronScore"></p>
  </section>

  <!-- PHẦN 5: TRẮC NGHIỆM ÁP DỤNG -->
  <section class="block lvl5" id="section5">
    <div class="block-head"><span class="block-icon">📝</span><h2 class="block-title">Phần 5 - Bài tập trắc nghiệm (áp dụng vào câu)</h2></div>
    <p class="citation">"Retrieval Practice" - Roediger &amp; Karpicke (2006)</p>
    <p class="subtext">Chọn từ phù hợp nhất để hoàn thành câu.</p>
    <div id="mcqContainer"></div>
    <button class="btn" id="checkMcq">Kiểm tra Phần 5</button>
    <p class="section-score" id="mcqScore"></p>
  </section>

  <!-- PHẦN 6: TỰ LUẬN -->
  <section class="block" id="section6" style="border-top-color:#9d8cf0;">
    <div class="block-head"><span class="block-icon">✍️</span><h2 class="block-title">Phần 6 - Bài tập tự luận (viết câu)</h2></div>
    <p class="citation">"Generation Effect" - Slamecka &amp; Graf (1978)</p>
    <p class="subtext">Viết một câu tiếng Anh hoàn chỉnh có sử dụng từ/cụm từ được yêu cầu. Hệ thống sẽ kiểm tra xem câu của em có dùng đúng từ vựng không.</p>
    <div id="essayContainer"></div>
    <button class="btn" id="checkEssay">Nộp Phần 6</button>
    <p class="section-score" id="essayScore"></p>
  </section>

  <div class="final-panel" id="finalPanel">
    <h2>🏆 Kết quả tổng kết</h2>
    <div class="final-score" id="finalScoreText">0 / 45</div>
    <p class="final-msg" id="finalMsg"></p>
    <button class="btn ghost" id="resetAllBtn">Làm lại toàn bộ bài kiểm tra</button>
  </div>

  <div class="history-panel">
    <h4>📊 Lịch sử làm bài (lưu trên máy này)</h4>
    <div id="historyList"><p style="color:var(--muted);">Chưa có lần làm bài nào.</p></div>
  </div>

  <footer class="refs">
    <h4>Tài liệu tham khảo</h4>
    Roediger, H. L., &amp; Karpicke, J. D. (2006). Test-enhanced learning. <em>Psychological Science, 17</em>(3), 249-255.<br>
    Slamecka, N. J., &amp; Graf, P. (1978). The generation effect. <em>Journal of Experimental Psychology, 4</em>(6), 592-604.<br>
    Craik, F. I. M., &amp; Lockhart, R. S. (1972). Levels of processing. <em>Journal of Verbal Learning, 11</em>(6), 671-684.
  </footer>
</div>

<script>
document.addEventListener('DOMContentLoaded', function(){

  document.getElementById('infoToggle').addEventListener('click', function(){
    document.getElementById('infoPanel').classList.toggle('show');
  });

  function normalize(str){ return str.trim().toLowerCase().replace(/\s+/g,' '); }

  // ================= DATA =================
  const words = [
    {word:"antibiotic", pos:"n", ipa:"/ˌæntibaɪˈɒtɪk/", vi:"thuốc kháng sinh"},
    {word:"food poisoning", pos:"n", ipa:"/fuːd ˈpɔɪzənɪŋ/", vi:"ngộ độc thức ăn"},
    {word:"germ", pos:"n", ipa:"/dʒɜːm/", vi:"vi trùng"},
    {word:"give up", pos:"phr.v", ipa:"/ɡɪv ʌp/", vi:"từ bỏ"},
    {word:"infection", pos:"n", ipa:"/ɪnˈfekʃən/", vi:"bệnh lây nhiễm, sự lây nhiễm"},
    {word:"ingredient", pos:"n", ipa:"/ɪnˈɡriːdiənt/", vi:"thành phần"},
    {word:"life expectancy", pos:"n", ipa:"/ˈlaɪf ɪkˈspektənsi/", vi:"tuổi thọ"},
    {word:"muscle", pos:"n", ipa:"/ˈmʌsl/", vi:"sức mạnh cơ bắp"},
    {word:"nutrient", pos:"n", ipa:"/ˈnjuːtriənt/", vi:"chất dinh dưỡng"},
    {word:"organism", pos:"n", ipa:"/ˈɔːɡənɪzəm/", vi:"sinh vật, thực thể sống"}
  ];

  const meaningOptionsPool = words.map(w=>w.vi);
  function pickDistractors(correctVi, count){
    const pool = meaningOptionsPool.filter(v => v !== correctVi);
    const shuffled = pool.sort(()=>Math.random()-0.5);
    return shuffled.slice(0, count);
  }
  const meaningItems = words.map(w => {
    const distractors = pickDistractors(w.vi, 3);
    const options = [w.vi, ...distractors].sort(()=>Math.random()-0.5);
    return {word:w.word, options: options, correct: options.indexOf(w.vi)};
  });

  const posItems = words.map(w => {
    const options = ["n","v","adj","phr.v"];
    return {word:w.word, options:options, correct: options.indexOf(w.pos)};
  });

  const pronDistractorsMap = {
    "antibiotic": ["/ˌæntɪbaɪˈɒtɪks/","/æntiˈbɒtɪk/","/ˌæntɪˈbaɪətɪk/"],
    "food poisoning": ["/fʊd ˈpɔɪznɪŋ/","/fuːd ˈpɔɪzɪŋ/","/fuːt ˈpɔɪzənɪŋ/"],
    "germ": ["/dʒerm/","/gɜːm/","/dʒiːm/"],
    "give up": ["/ɡaɪv ʌp/","/ɡɪv əp/","/gɪv ɒp/"],
    "infection": ["/ɪnˈfeksjən/","/ɪnfekˈʃɒn/","/ɪnˈfɪkʃən/"],
    "ingredient": ["/ˈɪŋɡriːdiənt/","/ɪnˈɡredient/","/ɪnˈɡraɪdiənt/"],
    "life expectancy": ["/ˈlɪf ɪkˈspektənsi/","/ˈlaɪf ɪksˈpektæntsi/","/ˈlaɪf ekˈspektənsi/"],
    "muscle": ["/ˈmʌskl/","/ˈmʌzl/","/ˈmɒsl/"],
    "nutrient": ["/ˈnʌtriənt/","/ˈnjuːtrient/","/nuːˈtrient/"],
    "organism": ["/ɔːˈɡænɪzəm/","/ˈɔːɡnɪzəm/","/ˈɔːrɡənɪsm/"]
  };
  const pronItems = words.map(w => {
    const options = [w.ipa, ...pronDistractorsMap[w.word]].sort(()=>Math.random()-0.5);
    return {word:w.word, options: options, correct: options.indexOf(w.ipa)};
  });

  const mcqItems = [
    {sentence:"Doctors often prescribe ___ to treat bacterial infections.", options:["antibiotics","nutrients","organisms","germs"], correct:0},
    {sentence:"Eating expired food can cause ___.", options:["food poisoning","life expectancy","infection","muscle"], correct:0},
    {sentence:"Washing your hands helps to kill ___ that can make you sick.", options:["germs","ingredients","nutrients","organisms"], correct:0},
    {sentence:"He decided to ___ smoking for his health.", options:["give up","take up","look up","put up"], correct:0},
    {sentence:"A high fever can be a sign of an ___.", options:["infection","ingredient","organism","nutrient"], correct:0},
    {sentence:"Please check the ___ list before buying this product.", options:["ingredient","nutrient","germ","organism"], correct:0},
    {sentence:"Thanks to modern medicine, human ___ has increased significantly.", options:["life expectancy","muscle","infection","germ"], correct:0},
    {sentence:"Vegetables are rich in ___ that our body needs.", options:["nutrients","organisms","germs","antibiotics"], correct:0},
    {sentence:"Regular exercise helps to build ___.", options:["muscle","nutrient","germ","infection"], correct:0},
    {sentence:"A virus is a tiny ___ that can cause disease.", options:["organism","ingredient","life expectancy","antibiotic"], correct:0}
  ];
  mcqItems.forEach(item => {
    const correctVal = item.options[item.correct];
    const shuffled = [...item.options].sort(()=>Math.random()-0.5);
    item.options = shuffled;
    item.correct = shuffled.indexOf(correctVal);
  });

  const essayItems = [
    {prompt:"Viết một câu sử dụng từ \"antibiotic\".", keyword:"antibiotic", sample:"Sample: The doctor gave me antibiotics to treat my throat infection."},
    {prompt:"Viết một câu sử dụng cụm động từ \"give up\".", keyword:"give up", sample:"Sample: My father decided to give up smoking last year."},
    {prompt:"Viết một câu sử dụng từ \"nutrient\" hoặc \"nutrients\".", keyword:"nutrient", sample:"Sample: Fruits and vegetables provide many important nutrients."},
    {prompt:"Viết một câu giải thích vì sao \"life expectancy\" ngày nay cao hơn trước đây.", keyword:"life expectancy", sample:"Sample: Life expectancy has increased because of better healthcare and nutrition."},
    {prompt:"Viết một câu sử dụng từ \"infection\".", keyword:"infection", sample:"Sample: If you don't clean the wound, it might get an infection."}
  ];

  // ================= STATE =================
  const sectionDone = {1:false,2:false,3:false,4:false,5:false,6:false};
  const scores = {
    2:{score:0,total:meaningItems.length}, 3:{score:0,total:posItems.length},
    4:{score:0,total:pronItems.length}, 5:{score:0,total:mcqItems.length}, 6:{score:0,total:essayItems.length}
  };

  function updateOverallProgress(){
    const doneCount = Object.values(sectionDone).filter(Boolean).length;
    document.getElementById('overallProgress').style.width = (doneCount/6*100)+'%';
    document.getElementById('overallProgressLabel').textContent = 'Đã hoàn thành ' + doneCount + '/6 phần';
    if(doneCount === 6){ showFinal(); }
  }

  // ================= PHẦN 1: FLASHCARDS =================
  const flashGrid = document.getElementById('flashGrid');
  let flippedCount = 0;
  const flippedSet = new Set();
  words.forEach((w, idx) => {
    const card = document.createElement('div');
    card.className = 'flash-card';
    card.dataset.idx = idx;
    card.innerHTML = '<div class="flash-front">' + w.word + '</div>' +
      '<div class="flash-back"><span class="ipa">' + w.ipa + '</span><br><span class="pos">(' + w.pos + ')</span><br>' + w.vi + '</div>';
    flashGrid.appendChild(card);
  });
  flashGrid.addEventListener('click', function(e){
    const card = e.target.closest('.flash-card');
    if(!card) return;
    card.classList.toggle('flipped');
    const idx = card.dataset.idx;
    if(!flippedSet.has(idx)){
      flippedSet.add(idx);
      flippedCount++;
      document.getElementById('flashProgress').textContent = 'Đã xem: ' + flippedCount + '/10 thẻ';
      if(flippedCount === words.length){
        sectionDone[1] = true;
        updateOverallProgress();
      }
    }
  });

  // ================= GENERIC MCQ RENDER HELPER =================
  function renderMcqSection(container, items, attemptsArr, correctArr, scoreKey, getQuestionText){
    items.forEach((item, idx) => {
      const qDiv = document.createElement('div');
      qDiv.className = 'q';
      qDiv.dataset.idx = idx;
      let optsHtml = '<div class="options">';
      item.options.forEach((opt, oIdx) => { optsHtml += '<div class="opt" data-idx="'+idx+'" data-opt="'+oIdx+'">' + opt + '</div>'; });
      optsHtml += '</div>';
      qDiv.innerHTML = '<div class="q-text">' + (idx+1) + '. ' + getQuestionText(item) + '</div>' + optsHtml + '<p class="attempts-left" data-idx="'+idx+'">Còn 3 lần thử</p>';
      container.appendChild(qDiv);
    });

    function checkQuestion(idx, chosenOpt){
      if(correctArr[idx]) return;
      const qDiv = container.querySelector('.q[data-idx="'+idx+'"]');
      const opts = qDiv.querySelectorAll('.opt');
      const attemptsLabel = qDiv.querySelector('.attempts-left[data-idx="'+idx+'"]');
      if(chosenOpt === items[idx].correct){
        opts[chosenOpt].classList.add('correct');
        opts.forEach(o=>o.classList.add('disabled'));
        correctArr[idx] = true; scores[scoreKey].score++;
        attemptsLabel.textContent = '✓ Chính xác!';
      } else {
        attemptsArr[idx]--;
        opts[chosenOpt].classList.add('wrong');
        setTimeout(()=>opts[chosenOpt].classList.remove('wrong'),500);
        if(attemptsArr[idx] <= 0){
          opts[items[idx].correct].classList.add('correct');
          opts.forEach(o=>o.classList.add('disabled'));
          attemptsLabel.textContent = 'Đã hết lượt. Đáp án đúng đã hiện màu xanh.';
        } else { attemptsLabel.textContent = 'Còn ' + attemptsArr[idx] + ' lần thử'; }
      }
    }

    container.addEventListener('click', function(e){
      const opt = e.target.closest('.opt');
      if(!opt || opt.classList.contains('disabled')) return;
      const idx = parseInt(opt.dataset.idx);
      if(attemptsArr[idx] > 0 && !correctArr[idx]) checkQuestion(idx, parseInt(opt.dataset.opt));
    });

    return checkQuestion;
  }

  // ---- PHẦN 2: NGHĨA ----
  const meaningContainer = document.getElementById('meaningContainer');
  const meaningAttempts = meaningItems.map(()=>3);
  const meaningCorrect = meaningItems.map(()=>false);
  renderMcqSection(meaningContainer, meaningItems, meaningAttempts, meaningCorrect, 2, (item)=> 'Từ "' + item.word + '" có nghĩa là gì?');
  document.getElementById('checkMeaning').addEventListener('click', function(){
    document.getElementById('meaningScore').textContent = 'Điểm Phần 2: ' + scores[2].score + '/' + scores[2].total;
    const allDone = meaningItems.every((item,idx)=> meaningCorrect[idx] || meaningAttempts[idx] <= 0);
    if(allDone){ sectionDone[2] = true; updateOverallProgress(); }
    else { alert('Em hãy trả lời tất cả các câu trước khi kiểm tra nhé!'); }
  });

  // ---- PHẦN 3: TỪ LOẠI ----
  const posContainer = document.getElementById('posContainer');
  const posAttempts = posItems.map(()=>3);
  const posCorrect = posItems.map(()=>false);
  renderMcqSection(posContainer, posItems, posAttempts, posCorrect, 3, (item)=> 'Từ "' + item.word + '" thuộc loại từ nào?');
  document.getElementById('checkPos').addEventListener('click', function(){
    document.getElementById('posScore').textContent = 'Điểm Phần 3: ' + scores[3].score + '/' + scores[3].total;
    const allDone = posItems.every((item,idx)=> posCorrect[idx] || posAttempts[idx] <= 0);
    if(allDone){ sectionDone[3] = true; updateOverallProgress(); }
    else { alert('Em hãy trả lời tất cả các câu trước khi kiểm tra nhé!'); }
  });

  // ---- PHẦN 4: PHÁT ÂM ----
  const pronContainer = document.getElementById('pronContainer');
  const pronAttempts = pronItems.map(()=>3);
  const pronCorrect = pronItems.map(()=>false);
  renderMcqSection(pronContainer, pronItems, pronAttempts, pronCorrect, 4, (item)=> 'Đâu là phiên âm đúng của từ "' + item.word + '"?');
  document.getElementById('checkPron').addEventListener('click', function(){
    document.getElementById('pronScore').textContent = 'Điểm Phần 4: ' + scores[4].score + '/' + scores[4].total;
    const allDone = pronItems.every((item,idx)=> pronCorrect[idx] || pronAttempts[idx] <= 0);
    if(allDone){ sectionDone[4] = true; updateOverallProgress(); }
    else { alert('Em hãy trả lời tất cả các câu trước khi kiểm tra nhé!'); }
  });

  // ---- PHẦN 5: TRẮC NGHIỆM ÁP DỤNG ----
  const mcqContainer = document.getElementById('mcqContainer');
  const mcqAttempts = mcqItems.map(()=>3);
  const mcqCorrect = mcqItems.map(()=>false);
  renderMcqSection(mcqContainer, mcqItems, mcqAttempts, mcqCorrect, 5, (item)=> item.sentence);
  document.getElementById('checkMcq').addEventListener('click', function(){
    document.getElementById('mcqScore').textContent = 'Điểm Phần 5: ' + scores[5].score + '/' + scores[5].total;
    const allDone = mcqItems.every((item,idx)=> mcqCorrect[idx] || mcqAttempts[idx] <= 0);
    if(allDone){ sectionDone[5] = true; updateOverallProgress(); }
    else { alert('Em hãy trả lời tất cả các câu trước khi kiểm tra nhé!'); }
  });

  // ---- PHẦN 6: TỰ LUẬN ----
  const essayContainer = document.getElementById('essayContainer');
  essayItems.forEach((item, idx) => {
    const qDiv = document.createElement('div');
    qDiv.className = 'q';
    qDiv.dataset.idx = idx;
    qDiv.innerHTML = '<div class="q-text">' + (idx+1) + '. ' + item.prompt + '</div>' +
      '<textarea class="essay-answer" data-idx="'+idx+'" placeholder="Viết câu trả lời của em ở đây..."></textarea>' +
      '<div class="feedback-line" data-idx="'+idx+'"></div>' +
      '<div class="sample-answer" data-idx="'+idx+'">' + item.sample + '</div>';
    essayContainer.appendChild(qDiv);
  });
  const essayChecked = essayItems.map(()=>false);

  document.getElementById('checkEssay').addEventListener('click', function(){
    essayItems.forEach((item, idx) => {
      if(essayChecked[idx]) return;
      const qDiv = essayContainer.querySelector('.q[data-idx="'+idx+'"]');
      const textarea = qDiv.querySelector('textarea');
      const feedback = qDiv.querySelector('.feedback-line[data-idx="'+idx+'"]');
      const sampleDiv = qDiv.querySelector('.sample-answer[data-idx="'+idx+'"]');
      const answer = normalize(textarea.value);
      const keyword = normalize(item.keyword);
      const wordCount = textarea.value.trim().split(/\s+/).filter(Boolean).length;
      if(answer.includes(keyword) && wordCount >= 4){
        feedback.textContent = '✓ Câu của em có dùng đúng từ vựng yêu cầu! Hãy so sánh với câu mẫu bên dưới.';
        feedback.className = 'feedback-line ok';
        scores[6].score++;
      } else {
        feedback.textContent = '✗ Câu của em chưa dùng từ/cụm từ yêu cầu hoặc còn quá ngắn. Xem câu mẫu bên dưới để tham khảo nhé.';
        feedback.className = 'feedback-line bad';
      }
      sampleDiv.classList.add('show');
      textarea.disabled = true;
      essayChecked[idx] = true;
    });
    document.getElementById('essayScore').textContent = 'Điểm Phần 6: ' + scores[6].score + '/' + scores[6].total + ' (giáo viên nên xem lại nội dung chi tiết)';
    sectionDone[6] = true;
    updateOverallProgress();
    this.disabled = true;
  });

  // ================= FINAL PANEL + HISTORY =================
  const HISTORY_KEY = 'health_vocab_test_history';

  function showFinal(){
    const totalScore = scores[2].score + scores[3].score + scores[4].score + scores[5].score + scores[6].score;
    const totalMax = scores[2].total + scores[3].total + scores[4].total + scores[5].total + scores[6].total;
    document.getElementById('finalScoreText').textContent = totalScore + ' / ' + totalMax;
    const pct = totalScore/totalMax;
    let msg = '';
    if(pct >= 0.9) msg = 'Xuất sắc! Em đã nắm rất vững từ vựng về sức khỏe! 🌟';
    else if(pct >= 0.7) msg = 'Rất tốt! Em chỉ cần ôn lại một vài từ nữa thôi! 💪';
    else if(pct >= 0.5) msg = 'Khá ổn! Hãy ôn lại các từ còn sai để nhớ lâu hơn nhé! 📖';
    else msg = 'Em nên xem lại flashcard và làm lại bài kiểm tra nhé! Cố lên! 🌱';
    document.getElementById('finalMsg').textContent = msg;
    document.getElementById('finalPanel').classList.add('show');

    let history = [];
    try{ history = JSON.parse(localStorage.getItem(HISTORY_KEY)) || []; }catch(e){ history = []; }
    history.push({date: new Date().toLocaleString('vi-VN'), score: totalScore, total: totalMax});
    localStorage.setItem(HISTORY_KEY, JSON.stringify(history));
    renderHistory();
  }

  function renderHistory(){
    let history = [];
    try{ history = JSON.parse(localStorage.getItem(HISTORY_KEY)) || []; }catch(e){ history = []; }
    const listEl = document.getElementById('historyList');
    if(history.length === 0){ listEl.innerHTML = '<p style="color:var(--muted);">Chưa có lần làm bài nào.</p>'; return; }
    listEl.innerHTML = '';
    history.slice().reverse().forEach(h => {
      const row = document.createElement('div');
      row.className = 'history-row';
      row.innerHTML = '<span>' + h.date + '</span><span>' + h.score + '/' + h.total + '</span>';
      listEl.appendChild(row);
    });
  }
  renderHistory();

  document.getElementById('resetAllBtn').addEventListener('click', function(){
    if(confirm('Em có chắc muốn làm lại toàn bộ bài kiểm tra không? Bài làm hiện tại sẽ mất.')){ location.reload(); }
  });

});
</script>
</body>
</html>
