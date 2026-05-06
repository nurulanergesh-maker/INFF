<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Информатика | 8-сынып электронды кітап</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Segoe UI", Arial, sans-serif;
    }

    body {
      min-height: 100vh;
      overflow-x: hidden;
      color: #eef6ff;
      background:
        radial-gradient(circle at 10% 10%, rgba(88, 166, 255, 0.35), transparent 32%),
        radial-gradient(circle at 90% 20%, rgba(127, 90, 240, 0.28), transparent 35%),
        radial-gradient(circle at 50% 90%, rgba(0, 221, 255, 0.22), transparent 35%),
        linear-gradient(135deg, #08111f 0%, #102544 50%, #07101f 100%);
    }

    .book {
      width: 100%;
      min-height: 100vh;
      position: relative;
    }

    .page {
      display: none;
      min-height: 100vh;
      padding: 42px 7%;
      position: relative;
      animation: pageFade 0.45s ease;
    }

    .page.active {
      display: block;
    }

    @keyframes pageFade {
      from { opacity: 0; transform: translateY(18px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .glass {
      width: min(1120px, 100%);
      margin: 0 auto;
      padding: 34px;
      border-radius: 34px;
      background: rgba(255, 255, 255, 0.09);
      border: 1px solid rgba(255, 255, 255, 0.18);
      box-shadow: 0 30px 90px rgba(0, 0, 0, 0.34), inset 0 0 40px rgba(255, 255, 255, 0.04);
      backdrop-filter: blur(16px);
      position: relative;
      overflow: hidden;
    }

    .glass::before {
      content: "";
      position: absolute;
      width: 280px;
      height: 280px;
      right: -90px;
      top: -90px;
      background: radial-gradient(circle, rgba(88, 166, 255, 0.33), transparent 68%);
      pointer-events: none;
    }

    .cover {
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 40px 7%;
    }

    .cover-card {
      width: min(980px, 100%);
      min-height: 650px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      gap: 24px;
      border-radius: 42px;
      background:
        linear-gradient(145deg, rgba(255, 255, 255, 0.14), rgba(255, 255, 255, 0.04)),
        radial-gradient(circle at 50% 20%, rgba(126, 198, 255, 0.36), transparent 46%);
      border: 1px solid rgba(255, 255, 255, 0.22);
      box-shadow: 0 45px 100px rgba(0, 0, 0, 0.42);
      position: relative;
      overflow: hidden;
    }

    .cover-card::before,
    .cover-card::after {
      content: "";
      position: absolute;
      border-radius: 50%;
      background: linear-gradient(135deg, rgba(71, 165, 255, 0.38), rgba(0, 242, 255, 0.10));
      filter: blur(1px);
    }

    .cover-card::before {
      width: 220px;
      height: 220px;
      left: -55px;
      top: 80px;
      box-shadow: 30px 28px 0 rgba(255, 255, 255, 0.05);
    }

    .cover-card::after {
      width: 170px;
      height: 170px;
      right: 62px;
      bottom: 70px;
      box-shadow: -35px -25px 0 rgba(255, 255, 255, 0.06);
    }

    .cube-scene {
      position: absolute;
      inset: 0;
      pointer-events: none;
      perspective: 800px;
      opacity: 0.7;
    }

    .cube {
      position: absolute;
      width: 76px;
      height: 76px;
      border-radius: 18px;
      background: linear-gradient(145deg, rgba(124, 202, 255, 0.32), rgba(255, 255, 255, 0.08));
      border: 1px solid rgba(255, 255, 255, 0.28);
      transform: rotateX(55deg) rotateZ(45deg);
      box-shadow: 0 22px 50px rgba(48, 169, 255, 0.16);
    }

    .cube.one { left: 12%; bottom: 20%; }
    .cube.two { right: 15%; top: 18%; width: 54px; height: 54px; }
    .cube.three { left: 20%; top: 18%; width: 44px; height: 44px; }

    .cover-title {
      font-size: clamp(54px, 9vw, 118px);
      font-weight: 900;
      letter-spacing: 3px;
      color: #eaf7ff;
      text-transform: uppercase;
      text-shadow:
        0 6px 0 rgba(67, 144, 255, 0.28),
        0 18px 40px rgba(37, 166, 255, 0.45),
        0 0 18px rgba(255, 255, 255, 0.45);
      z-index: 2;
    }

    .grade {
      font-size: clamp(26px, 4vw, 46px);
      font-weight: 700;
      color: #aee2ff;
      text-shadow: 0 12px 25px rgba(0, 0, 0, 0.35);
      z-index: 2;
    }

    .subtitle {
      max-width: 760px;
      font-size: 18px;
      line-height: 1.7;
      color: rgba(238, 246, 255, 0.86);
      z-index: 2;
    }

    .title-row {
      display: flex;
      gap: 20px;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 26px;
      position: relative;
      z-index: 2;
    }

    h1, h2, h3 {
      line-height: 1.2;
    }

    h1 {
      font-size: clamp(32px, 5vw, 56px);
      font-weight: 900;
      color: #f0fbff;
      text-shadow: 0 12px 34px rgba(0, 161, 255, 0.34);
    }

    h2 {
      font-size: clamp(28px, 4vw, 44px);
      color: #dff6ff;
      margin-bottom: 16px;
    }

    h3 {
      font-size: 24px;
      color: #9ee4ff;
      margin: 22px 0 10px;
    }

    p {
      font-size: 18px;
      line-height: 1.75;
      color: rgba(238, 246, 255, 0.9);
      margin-bottom: 15px;
      position: relative;
      z-index: 2;
    }

    .content-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 18px;
      margin-top: 28px;
      position: relative;
      z-index: 2;
    }

    .topic-btn {
      width: 100%;
      min-height: 130px;
      border: none;
      border-radius: 26px;
      padding: 22px;
      text-align: left;
      cursor: pointer;
      color: #eefaff;
      background: linear-gradient(145deg, rgba(73, 158, 255, 0.28), rgba(255, 255, 255, 0.07));
      border: 1px solid rgba(255, 255, 255, 0.16);
      box-shadow: 0 20px 44px rgba(0, 0, 0, 0.22);
      transition: 0.25s ease;
      position: relative;
      overflow: hidden;
    }

    .topic-btn:hover {
      transform: translateY(-7px) scale(1.02);
      box-shadow: 0 28px 56px rgba(47, 165, 255, 0.25);
      border-color: rgba(154, 225, 255, 0.55);
    }

    .topic-btn span {
      display: block;
      font-size: 14px;
      color: #88d5ff;
      margin-bottom: 8px;
      font-weight: 800;
    }

    .topic-btn strong {
      font-size: 21px;
      line-height: 1.35;
    }

    .diagram {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 16px;
      margin: 24px 0;
      position: relative;
      z-index: 2;
    }

    .diagram-card {
      min-height: 120px;
      padding: 20px;
      border-radius: 24px;
      background: linear-gradient(145deg, rgba(255,255,255,0.16), rgba(255,255,255,0.05));
      border: 1px solid rgba(255,255,255,0.14);
      box-shadow: 0 18px 38px rgba(0,0,0,0.22);
      transform: perspective(600px) rotateX(4deg);
    }

    .diagram-icon {
      font-size: 38px;
      margin-bottom: 10px;
    }

    .formula {
      padding: 18px 22px;
      margin: 18px 0;
      border-radius: 22px;
      background: rgba(4, 14, 28, 0.58);
      border-left: 5px solid #66d9ff;
      box-shadow: 0 18px 45px rgba(0,0,0,0.22);
      font-size: 22px;
      font-weight: 800;
      color: #dff7ff;
      position: relative;
      z-index: 2;
    }

    .note {
      padding: 18px 22px;
      border-radius: 22px;
      background: rgba(101, 214, 255, 0.12);
      border: 1px solid rgba(126, 220, 255, 0.22);
      margin: 20px 0;
      position: relative;
      z-index: 2;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 30px;
      position: relative;
      z-index: 3;
    }

    .btn {
      border: none;
      border-radius: 999px;
      padding: 14px 24px;
      cursor: pointer;
      font-weight: 800;
      font-size: 16px;
      color: #031121;
      background: linear-gradient(135deg, #dff7ff, #64d8ff 55%, #6aa8ff);
      box-shadow: 0 16px 36px rgba(62, 184, 255, 0.32);
      transition: 0.22s ease;
    }

    .btn:hover {
      transform: translateY(-3px);
      box-shadow: 0 24px 48px rgba(62, 184, 255, 0.42);
    }

    .btn.secondary {
      color: #e9f8ff;
      background: rgba(255, 255, 255, 0.10);
      border: 1px solid rgba(255, 255, 255, 0.20);
      box-shadow: none;
    }

    .next-edge {
      position: absolute;
      right: 34px;
      bottom: 34px;
      z-index: 5;
      border: 2px solid rgba(255, 255, 255, 0.7);
      animation: pulse 1.8s infinite;
    }

    @keyframes pulse {
      0%, 100% { box-shadow: 0 0 0 0 rgba(102, 217, 255, 0.5); }
      50% { box-shadow: 0 0 0 14px rgba(102, 217, 255, 0); }
    }

    .progress {
      position: fixed;
      top: 0;
      left: 0;
      height: 5px;
      width: 0%;
      background: linear-gradient(90deg, #65d8ff, #7b61ff);
      z-index: 50;
      transition: 0.3s ease;
    }

    .question {
      padding: 22px;
      border-radius: 24px;
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.14);
      margin-bottom: 16px;
      position: relative;
      z-index: 2;
    }

    .question h3 {
      margin-top: 0;
      font-size: 20px;
      color: #effbff;
    }

    .options {
      display: grid;
      gap: 9px;
      margin-top: 12px;
    }

    label.option {
      display: block;
      padding: 12px 14px;
      border-radius: 16px;
      background: rgba(255,255,255,0.07);
      border: 1px solid rgba(255,255,255,0.10);
      cursor: pointer;
      transition: 0.2s ease;
    }

    label.option:hover {
      background: rgba(118, 214, 255, 0.14);
    }

    input[type="radio"] {
      margin-right: 9px;
      transform: scale(1.1);
    }

    .result-box {
      display: none;
      margin-top: 24px;
      padding: 24px;
      border-radius: 26px;
      background: rgba(9, 22, 42, 0.74);
      border: 1px solid rgba(125, 218, 255, 0.24);
      position: relative;
      z-index: 2;
    }

    .answer-list {
      display: none;
      margin-top: 18px;
      padding-left: 20px;
      color: #dff7ff;
      line-height: 1.8;
      font-size: 17px;
    }

    .correct {
      color: #87ffbf;
      font-weight: 800;
    }

    .wrong {
      color: #ff9ba8;
      font-weight: 800;
    }

    .mini-nav {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      justify-content: center;
      margin-bottom: 22px;
      position: relative;
      z-index: 3;
    }

    .mini-nav button {
      border: 1px solid rgba(255,255,255,0.18);
      background: rgba(255,255,255,0.08);
      color: #dff7ff;
      padding: 9px 13px;
      border-radius: 999px;
      cursor: pointer;
    }

    .mini-nav button:hover {
      background: rgba(102, 217, 255, 0.18);
    }

    @media (max-width: 700px) {
      .page { padding: 26px 4%; }
      .glass { padding: 24px; border-radius: 26px; }
      .cover-card { min-height: 560px; padding: 24px; }
      .next-edge { right: 18px; bottom: 18px; }
      p { font-size: 16px; }
    }
  </style>
</head>
<body>
  <div class="progress" id="progress"></div>

  <main class="book">
    <section class="page cover active" id="page-cover">
      <div class="cover-card">
        <div class="cube-scene">
          <div class="cube one"></div>
          <div class="cube two"></div>
          <div class="cube three"></div>
        </div>
        <div class="cover-title">Информатика</div>
        <div class="grade">8-сынып</div>
        <p class="subtitle">Заманауи электронды кітап: компьютердің техникалық сипаттамалары, ақпаратты өлшеу әдістері және компьютерлік желілер.</p>
        <button class="btn next-edge" onclick="showPage('page-menu')">Келесі бет →</button>
      </div>
    </section>

    <section class="page" id="page-menu">
      <div class="glass">
        <div class="title-row">
          <div>
            <h1>Компьютер мен желілердің техникалық сипаттамалары</h1>
            <p>Төмендегі бөлім тақырыптарын бассаңыз, әр тақырыпқа арналған жеке теориялық бет ашылады.</p>
          </div>
        </div>

        <div class="content-grid">
          <button class="topic-btn" onclick="showPage('page-1')"><span>1-бөлім</span><strong>Алфавиттік әдіс</strong></button>
          <button class="topic-btn" onclick="showPage('page-2')"><span>2-бөлім</span><strong>Ықтималдық әдіс</strong></button>
          <button class="topic-btn" onclick="showPage('page-3')"><span>3-бөлім</span><strong>Компьютердің ішкі құрылымы мен қосымша құрылғылары</strong></button>
          <button class="topic-btn" onclick="showPage('page-4')"><span>4-бөлім</span><strong>Процессор мен оның сипаттамалары</strong></button>
          <button class="topic-btn" onclick="showPage('page-5')"><span>5-бөлім</span><strong>Компьютерлік желілер</strong></button>
        </div>

        <div class="diagram">
          <div class="diagram-card"><div class="diagram-icon">💾</div><strong>Ақпарат</strong><p>Бит, байт және ақпарат көлемі.</p></div>
          <div class="diagram-card"><div class="diagram-icon">🧠</div><strong>Процессор</strong><p>Есептеу және басқару орталығы.</p></div>
          <div class="diagram-card"><div class="diagram-icon">🌐</div><strong>Желі</strong><p>Компьютерлер арасындағы байланыс.</p></div>
        </div>

        <div class="controls">
          <button class="btn secondary" onclick="showPage('page-cover')">← Титул бет</button>
          <button class="btn" onclick="showPage('page-test')">Тестке өту →</button>
        </div>
      </div>
    </section>

    <section class="page" id="page-1">
      <div class="glass">
        <div class="mini-nav"></div>
        <h2>1. Алфавиттік әдіс</h2>
        <div class="diagram">
          <div class="diagram-card"><div class="diagram-icon">🔤</div><strong>Алфавит</strong><p>Таңбалар жиыны.</p></div>
          <div class="diagram-card"><div class="diagram-icon">0️⃣1️⃣</div><strong>Екілік код</strong><p>Компьютер тілі.</p></div>
          <div class="diagram-card"><div class="diagram-icon">📏</div><strong>Өлшем</strong><p>Бит арқылы есептеу.</p></div>
        </div>
        <p>Алфавиттік әдіс — ақпарат көлемін анықтаудың ең қарапайым және түсінікті тәсілдерінің бірі. Бұл әдіс бойынша кез келген хабарлама белгілі бір алфавит арқылы жазылады деп қарастырылады. Алфавит дегеніміз — ақпаратты жазуға қолданылатын барлық таңбалардың жиыны. Мысалы, қазақ әліпбиінің әріптері, сандар, тыныс белгілері, бос орын және арнайы символдар алфавит құрамына кіреді.</p>
        <p>Компьютер кез келген мәтінді, санды немесе белгіні екілік код арқылы сақтайды. Екілік код тек екі таңбадан тұрады: 0 және 1. Сондықтан компьютердегі ақпарат битпен өлшенеді. Бит — ақпараттың ең кіші өлшем бірлігі. Алфавиттік әдісте бір символдың ақпараттық салмағы алфавиттегі символдар санына байланысты болады.</p>
        <div class="formula">i = log₂N</div>
        <p>Мұндағы <b>i</b> — бір символдың ақпараттық салмағы, ал <b>N</b> — алфавиттегі символдар саны. Егер алфавитте 2 символ болса, онда бір символ 1 бит ақпарат береді. Егер 8 символ болса, бір символ 3 бит болады, себебі 2³ = 8. Ал 32 символдан тұратын алфавитте бір символ 5 бит ақпарат береді, себебі 2⁵ = 32.</p>
        <div class="formula">I = K × i</div>
        <p>Мұндағы <b>I</b> — хабарламаның ақпарат көлемі, <b>K</b> — хабарламадағы символдар саны, <b>i</b> — бір символдың ақпараттық салмағы.</p>
        <p>Мысалы, алфавитте 32 символ бар делік. Бір символдың ақпараттық салмағы 5 бит болады. Егер хабарлама 100 символдан тұрса, онда оның ақпарат көлемі: <b>I = 100 × 5 = 500 бит</b>.</p>
        <div class="note">Ереже: алфавиттегі таңбалар саны артқан сайын бір символдың ақпараттық салмағы да артады.</div>
        <p>Алфавиттік әдіс мәтіндік ақпаратты компьютер жадында сақтау көлемін есептеуге көмектеседі. Бұл әдіс файл көлемін, мәтін ұзындығын, символдардың кодталуын түсіндіруде маңызды. Информатикада бұл тақырып ақпаратты өлшеу, сақтау және өңдеу ұғымдарымен тығыз байланысты.</p>
        <div class="controls"><button class="btn secondary" onclick="showPage('page-menu')">← Мазмұн</button><button class="btn" onclick="showPage('page-2')">Келесі тақырып →</button></div>
      </div>
    </section>

    <section class="page" id="page-2">
      <div class="glass">
        <div class="mini-nav"></div>
        <h2>2. Ықтималдық әдіс</h2>
        <div class="diagram">
          <div class="diagram-card"><div class="diagram-icon">🎲</div><strong>Оқиға</strong><p>Болуы мүмкін нәтиже.</p></div>
          <div class="diagram-card"><div class="diagram-icon">📉</div><strong>Сирек оқиға</strong><p>Көбірек ақпарат береді.</p></div>
          <div class="diagram-card"><div class="diagram-icon">📊</div><strong>Ықтималдық</strong><p>p мәні арқылы есептеледі.</p></div>
        </div>
        <p>Ықтималдық әдіс — ақпарат мөлшерін оқиғаның пайда болу мүмкіндігі арқылы анықтайтын әдіс. Бұл әдістің негізгі мағынасы: оқиға неғұрлым сирек кездессе, ол туралы хабар соғұрлым көп ақпарат береді. Ал жиі кездесетін немесе алдын ала белгілі оқиға аз ақпарат береді.</p>
        <p>Мысалы, «күн ертең шығады» деген хабар көп ақпарат бермейді, себебі бұл оқиға әрдайым болады және оның ықтималдығы өте жоғары. Ал «ертең қар жауады» деген хабар көбірек ақпарат беруі мүмкін, әсіресе жаз мезгілінде айтылса. Себебі мұндай оқиға сирек кездеседі.</p>
        <div class="formula">I = log₂(1 / p)</div>
        <p>Мұндағы <b>I</b> — ақпарат мөлшері, <b>p</b> — оқиғаның ықтималдығы. Егер оқиғаның ықтималдығы жоғары болса, ақпарат мөлшері аз болады. Егер ықтималдық төмен болса, ақпарат мөлшері көп болады.</p>
        <p>Мысалы, тиынды лақтырғанда екі нәтиже болуы мүмкін: елтаңба немесе сан. Әрқайсысының ықтималдығы 1/2. Бұл жағдайда ақпарат мөлшері: <b>I = log₂(1 / 1/2) = log₂2 = 1 бит</b>.</p>
        <p>Егер оқиғаның ықтималдығы 1/4 болса: <b>I = log₂4 = 2 бит</b>. Егер ықтималдық 1/8 болса: <b>I = log₂8 = 3 бит</b>. Яғни оқиға сиреген сайын ақпарат мөлшері артады.</p>
        <div class="note">Ереже: хабар белгісіздікті азайтса, ол ақпарат береді.</div>
        <p>Бұл әдіс ақпарат теориясында, статистикада, деректерді қысуда және кодтауда кеңінен қолданылады. Мысалы, компьютерде мәтінді қысу кезінде жиі кездесетін әріптерге қысқа код, ал сирек кездесетін әріптерге ұзын код беріледі. Осылайша ақпаратты сақтау үшін аз орын жұмсалады.</p>
        <p>Ықтималдық әдіс бізге ақпараттың тек таңбалар санымен ғана емес, оның жаңалығымен де байланысты екенін түсіндіреді. Сондықтан бұл әдіс информатикада маңызды теориялық негіздердің бірі болып есептеледі.</p>
        <div class="controls"><button class="btn secondary" onclick="showPage('page-menu')">← Мазмұн</button><button class="btn" onclick="showPage('page-3')">Келесі тақырып →</button></div>
      </div>
    </section>

    <section class="page" id="page-3">
      <div class="glass">
        <div class="mini-nav"></div>
        <h2>3. Компьютердің ішкі құрылымы мен қосымша құрылғылары</h2>
        <div class="diagram">
          <div class="diagram-card"><div class="diagram-icon">🧩</div><strong>Аналық тақша</strong><p>Барлық бөлшекті байланыстырады.</p></div>
          <div class="diagram-card"><div class="diagram-icon">⚙️</div><strong>Процессор</strong><p>Командаларды орындайды.</p></div>
          <div class="diagram-card"><div class="diagram-icon">💽</div><strong>SSD/HDD</strong><p>Ақпаратты ұзақ сақтайды.</p></div>
          <div class="diagram-card"><div class="diagram-icon">🖥️</div><strong>Қосымша құрылғылар</strong><p>Енгізу және шығару.</p></div>
        </div>
        <p>Компьютер — ақпаратты қабылдайтын, өңдейтін, сақтайтын және шығаратын электрондық құрылғы. Оның жұмыс істеуі көптеген ішкі және сыртқы құрылғылардың өзара байланысына негізделеді. Компьютердің негізгі ішкі құрылғылары жүйелік блоктың ішінде орналасады. Оларға аналық тақша, процессор, жедел жад, қатты диск немесе SSD, бейне карта, дыбыс картасы және қуат көзі жатады.</p>
        <p><b>Аналық тақша</b> — компьютердің барлық құрылғыларын байланыстыратын негізгі бөлік. Процессор, жедел жад, бейне карта және басқа құрылғылар аналық тақшаға қосылады. Ол құрылғылар арасында мәлімет алмасуды қамтамасыз етеді.</p>
        <p><b>Процессор</b> — компьютердің негізгі есептеу құрылғысы. Ол бағдарламалардағы командаларды орындайды және барлық есептеу жұмыстарын жүргізеді. Процессордың жылдамдығы компьютердің жалпы өнімділігіне тікелей әсер етеді.</p>
        <p><b>Жедел жад немесе RAM</b> — уақытша ақпарат сақтайтын құрылғы. Компьютер қосулы тұрған кезде бағдарламалар мен деректер жедел жадта сақталады. Компьютер өшкен кезде жедел жадтағы мәліметтер жойылады.</p>
        <p><b>Қатты диск және SSD</b> — ақпаратты ұзақ уақыт сақтауға арналған құрылғылар. Оларда операциялық жүйе, бағдарламалар, құжаттар, суреттер, бейнелер және басқа файлдар сақталады. SSD қатты дискіге қарағанда жылдамырақ жұмыс істейді.</p>
        <p>Бейне карта экранға графикалық ақпаратты шығаруға жауап береді. Ол әсіресе ойындарда, бейнемонтажда және графикалық бағдарламаларда маңызды рөл атқарады. Дыбыс картасы дыбысты өңдеп, колонка немесе құлаққап арқылы шығаруға мүмкіндік береді.</p>
        <p>Қосымша құрылғылар компьютердің мүмкіндігін кеңейтеді. Оларға пернетақта, тінтуір, монитор, принтер, сканер, веб-камера, микрофон, колонка, флеш-жад жатады. Пернетақта мәтін енгізуге, тінтуір басқаруға, монитор ақпаратты көруге арналған. Принтер ақпаратты қағазға шығарады, ал сканер қағаздағы мәтін немесе суретті компьютерге енгізеді.</p>
        <div class="note">Ереже: ішкі құрылғылар компьютердің жұмысын қамтамасыз етеді, ал қосымша құрылғылар пайдаланушы мен компьютер арасындағы байланысты жеңілдетеді.</div>
        <p>Компьютердің ішкі және қосымша құрылғыларын білу пайдаланушыға техниканы дұрыс қолдануға, ақауларды түсінуге және құрылғы таңдауда қателеспеуге көмектеседі.</p>
        <div class="controls"><button class="btn secondary" onclick="showPage('page-menu')">← Мазмұн</button><button class="btn" onclick="showPage('page-4')">Келесі тақырып →</button></div>
      </div>
    </section>

    <section class="page" id="page-4">
      <div class="glass">
        <div class="mini-nav"></div>
        <h2>4. Процессор мен оның сипаттамалары</h2>
        <div class="diagram">
          <div class="diagram-card"><div class="diagram-icon">⚡</div><strong>Жиілік</strong><p>ГГц арқылы өлшенеді.</p></div>
          <div class="diagram-card"><div class="diagram-icon">🧬</div><strong>Ядро саны</strong><p>Бірнеше тапсырманы орындайды.</p></div>
          <div class="diagram-card"><div class="diagram-icon">🚀</div><strong>Кэш жады</strong><p>Өте жылдам жад.</p></div>
          <div class="diagram-card"><div class="diagram-icon">64</div><strong>Разрядтылық</strong><p>Өңделетін ақпарат көлемі.</p></div>
        </div>
        <p>Процессор — компьютердің ең маңызды құрылғыларының бірі. Ол компьютердегі барлық негізгі есептеу жұмыстарын орындайды. Процессорды көбінесе компьютердің «миы» деп атайды, себебі ол бағдарламалардың командаларын өңдеп, басқа құрылғылардың жұмысын басқарады.</p>
        <p>Компьютерде кез келген әрекет процессор арқылы орындалады. Мысалы, мәтін теру, сурет ашу, интернетке кіру, ойын ойнау, бейне көру — барлығы процессордың қатысуымен жүзеге асады. Процессор неғұрлым қуатты болса, компьютер соғұрлым жылдам жұмыс істейді.</p>
        <p>Процессордың негізгі сипаттамаларына тактілік жиілік, ядро саны, кэш жады және разрядтылық жатады.</p>
        <p><b>Тактілік жиілік</b> процессордың бір секундта қанша операция орындай алатынын көрсетеді. Ол герцпен өлшенеді. Қазіргі процессорларда жиілік көбінесе гигагерцпен көрсетіледі. Мысалы, 3.0 ГГц процессор секундына өте көп операция орындай алады дегенді білдіреді.</p>
        <p><b>Ядро саны</b> да маңызды сипаттама болып табылады. Бұрын процессорларда бір ғана ядро болса, қазіргі процессорларда екі, төрт, алты, сегіз немесе одан да көп ядро болуы мүмкін. Көп ядролы процессор бірнеше тапсырманы бір уақытта орындауға мүмкіндік береді. Мысалы, бір уақытта интернет ашып, музыка тыңдап, құжатпен жұмыс істеуге болады.</p>
        <p><b>Кэш жады</b> — процессордың ішінде орналасқан өте жылдам жад. Ол жиі қолданылатын мәліметтерді уақытша сақтайды. Кэш жады неғұрлым үлкен болса, процессор мәліметтерге соғұрлым тез қол жеткізеді.</p>
        <p><b>Разрядтылық</b> процессордың бір уақытта қанша ақпарат өңдей алатынын көрсетеді. Қазіргі компьютерлерде көбіне 64 биттік процессорлар қолданылады. Бұл үлкен көлемдегі жадпен жұмыс істеуге және күрделі бағдарламаларды орындауға мүмкіндік береді.</p>
        <div class="note">Ереже: процессор өнімділігі тек жиілікке ғана емес, ядро санына, архитектурасына, кэш көлеміне және технологиялық ерекшеліктеріне де байланысты.</div>
        <p>Сондықтан компьютер таңдағанда процессор сипаттамаларын мұқият қарау қажет. Процессор информатикада компьютердің техникалық сипаттамаларын түсінудің негізгі тақырыптарының бірі болып саналады.</p>
        <div class="controls"><button class="btn secondary" onclick="showPage('page-menu')">← Мазмұн</button><button class="btn" onclick="showPage('page-5')">Келесі тақырып →</button></div>
      </div>
    </section>

    <section class="page" id="page-5">
      <div class="glass">
        <div class="mini-nav"></div>
        <h2>5. Компьютерлік желілер</h2>
        <div class="diagram">
          <div class="diagram-card"><div class="diagram-icon">🏫</div><strong>LAN</strong><p>Жергілікті желі.</p></div>
          <div class="diagram-card"><div class="diagram-icon">🏙️</div><strong>MAN</strong><p>Қалалық желі.</p></div>
          <div class="diagram-card"><div class="diagram-icon">🌍</div><strong>WAN</strong><p>Ауқымды желі.</p></div>
          <div class="diagram-card"><div class="diagram-icon">📶</div><strong>Wi‑Fi</strong><p>Сымсыз байланыс.</p></div>
        </div>
        <p>Компьютерлік желі — екі немесе одан да көп компьютердің бір-бірімен байланысу жүйесі. Желінің негізгі мақсаты — ақпарат алмасу, ортақ құрылғыларды пайдалану және байланыс орнату. Қазіргі кезде компьютерлік желілер мектепте, үйде, кеңседе, банкте, ауруханада және өндірісте кеңінен қолданылады.</p>
        <p>Желі арқылы пайдаланушылар файл жібере алады, ортақ принтерді пайдалана алады, интернетке қосыла алады және бір-бірімен жылдам байланыса алады. Мысалы, мектептегі информатика кабинетінде бірнеше компьютер бір желіге қосылса, мұғалім оқушыларға тапсырманы бірден жібере алады.</p>
        <p>Компьютерлік желілер көлеміне қарай бірнеше түрге бөлінеді. <b>LAN</b> — жергілікті желі. Ол бір бөлме, ғимарат немесе мектеп ішінде қолданылады. <b>MAN</b> — қалалық желі. Ол бір қала аумағындағы мекемелерді байланыстырады. <b>WAN</b> — ауқымды желі. Ол қалалар, елдер және құрлықтар арасындағы компьютерлерді байланыстырады. Интернет — дүниежүзілік ең үлкен желі.</p>
        <p>Желілер сымды және сымсыз болуы мүмкін. Сымды желіде компьютерлер арнайы кабель арқылы қосылады. Мұндай желі тұрақты және жылдам болады. Сымсыз желіде Wi-Fi технологиясы қолданылады. Ол кабельсіз интернетке қосылуға мүмкіндік береді.</p>
        <p>Компьютерлік желінің негізгі құрылғыларына роутер, модем, коммутатор, сервер және желілік карта жатады. Роутер интернетті бірнеше құрылғыға таратады. Модем интернет сигналын қабылдайды. Коммутатор бірнеше компьютерді бір желіге біріктіреді. Сервер ақпаратты сақтайды және басқа компьютерлерге қызмет көрсетеді.</p>
        <p>Желіде қауіпсіздік ережелерін сақтау өте маңызды. Құпиясөзді қорғау, күмәнді сілтемелерді ашпау, антивирус қолдану және жеке мәліметтерді жарияламау қажет. Себебі желі арқылы зиянды бағдарламалар таралуы мүмкін.</p>
        <div class="note">Ереже: компьютерлік желі ақпарат алмасуды жылдамдатады, бірақ қауіпсіздік талаптарын сақтауды қажет етеді.</div>
        <p>Компьютерлік желілер қазіргі ақпараттық қоғамның негізі болып табылады. Олар адамдарға жылдам ақпарат алмасуға, білім алуға, жұмыс істеуге және байланыс жасауға мүмкіндік береді.</p>
        <div class="controls"><button class="btn secondary" onclick="showPage('page-menu')">← Мазмұн</button><button class="btn" onclick="showPage('page-test')">Тестке өту →</button></div>
      </div>
    </section>

    <section class="page" id="page-test">
      <div class="glass">
        <div class="mini-nav"></div>
        <h2>Қорытынды тест</h2>
        <p>Тест 10 сұрақтан тұрады. Жауаптарды белгілеп, «Нәтижені шығару» батырмасын басыңыз. Дұрыс жауаптар тек нәтижеден кейін ашылады.</p>

        <form id="quizForm">
          <div class="question"><h3>1. Ақпараттың ең кіші өлшем бірлігі қандай?</h3><div class="options"><label class="option"><input type="radio" name="q1" value="a">Байт</label><label class="option"><input type="radio" name="q1" value="b">Бит</label><label class="option"><input type="radio" name="q1" value="c">Мегабайт</label></div></div>
          <div class="question"><h3>2. Алфавиттік әдісте бір символдың ақпараттық салмағы қандай формуламен анықталады?</h3><div class="options"><label class="option"><input type="radio" name="q2" value="a">i = log₂N</label><label class="option"><input type="radio" name="q2" value="b">I = p × K</label><label class="option"><input type="radio" name="q2" value="c">N = I + K</label></div></div>
          <div class="question"><h3>3. Ықтималдық әдістің негізгі идеясы қандай?</h3><div class="options"><label class="option"><input type="radio" name="q3" value="a">Сирек оқиға көбірек ақпарат береді</label><label class="option"><input type="radio" name="q3" value="b">Тек мәтінді өлшейді</label><label class="option"><input type="radio" name="q3" value="c">Тек файл атауын анықтайды</label></div></div>
          <div class="question"><h3>4. Аналық тақшаның негізгі қызметі қандай?</h3><div class="options"><label class="option"><input type="radio" name="q4" value="a">Дыбысты күшейту</label><label class="option"><input type="radio" name="q4" value="b">Барлық құрылғыларды байланыстыру</label><label class="option"><input type="radio" name="q4" value="c">Қағазға шығару</label></div></div>
          <div class="question"><h3>5. RAM қандай ақпаратты сақтайды?</h3><div class="options"><label class="option"><input type="radio" name="q5" value="a">Уақытша ақпаратты</label><label class="option"><input type="radio" name="q5" value="b">Тек суреттерді</label><label class="option"><input type="radio" name="q5" value="c">Қағаз құжаттарды</label></div></div>
          <div class="question"><h3>6. Процессорды неге компьютердің «миы» деп атайды?</h3><div class="options"><label class="option"><input type="radio" name="q6" value="a">Ол экранды жарықтандырады</label><label class="option"><input type="radio" name="q6" value="b">Ол командаларды өңдеп, есептеу жұмысын орындайды</label><label class="option"><input type="radio" name="q6" value="c">Ол интернет таратады</label></div></div>
          <div class="question"><h3>7. Процессордың тактілік жиілігі көбінесе немен өлшенеді?</h3><div class="options"><label class="option"><input type="radio" name="q7" value="a">Гигагерцпен</label><label class="option"><input type="radio" name="q7" value="b">Сантиметрмен</label><label class="option"><input type="radio" name="q7" value="c">Литрмен</label></div></div>
          <div class="question"><h3>8. LAN дегеніміз не?</h3><div class="options"><label class="option"><input type="radio" name="q8" value="a">Жергілікті желі</label><label class="option"><input type="radio" name="q8" value="b">Ауқымды желі</label><label class="option"><input type="radio" name="q8" value="c">Қалалық желі</label></div></div>
          <div class="question"><h3>9. Роутердің қызметі қандай?</h3><div class="options"><label class="option"><input type="radio" name="q9" value="a">Интернетті бірнеше құрылғыға таратады</label><label class="option"><input type="radio" name="q9" value="b">Мәтінді қағазға шығарады</label><label class="option"><input type="radio" name="q9" value="c">Процессорды салқындатады</label></div></div>
          <div class="question"><h3>10. Желідегі қауіпсіздікке не жатады?</h3><div class="options"><label class="option"><input type="radio" name="q10" value="a">Күмәнді сілтемелерді ашу</label><label class="option"><input type="radio" name="q10" value="b">Құпиясөзді қорғау және антивирус қолдану</label><label class="option"><input type="radio" name="q10" value="c">Барлық жеке мәліметті жариялау</label></div></div>
        </form>

        <div class="controls">
          <button class="btn" type="button" onclick="checkQuiz()">Нәтижені шығару</button>
          <button class="btn secondary" type="button" onclick="resetQuiz()">Қайта тапсыру</button>
        </div>

        <div class="result-box" id="resultBox">
          <h3 id="scoreText"></h3>
          <p id="commentText"></p>
          <button class="btn" type="button" onclick="toggleAnswers()">Дұрыс жауаптарды көру</button>
          <ol class="answer-list" id="answerList">
            <li>Бит</li>
            <li>i = log₂N</li>
            <li>Сирек оқиға көбірек ақпарат береді</li>
            <li>Барлық құрылғыларды байланыстыру</li>
            <li>Уақытша ақпаратты</li>
            <li>Командаларды өңдеп, есептеу жұмысын орындайды</li>
            <li>Гигагерцпен</li>
            <li>Жергілікті желі</li>
            <li>Интернетті бірнеше құрылғыға таратады</li>
            <li>Құпиясөзді қорғау және антивирус қолдану</li>
          </ol>
        </div>

        <div class="controls"><button class="btn secondary" onclick="showPage('page-menu')">← Мазмұн</button><button class="btn" onclick="showPage('page-cover')">Басты бетке қайту</button></div>
      </div>
    </section>
  </main>

  <script>
    const pages = [
      'page-cover',
      'page-menu',
      'page-1',
      'page-2',
      'page-3',
      'page-4',
      'page-5',
      'page-test'
    ];

    const navItems = [
      ['page-cover', 'Титул'],
      ['page-menu', 'Мазмұн'],
      ['page-1', '1'],
      ['page-2', '2'],
      ['page-3', '3'],
      ['page-4', '4'],
      ['page-5', '5'],
      ['page-test', 'Тест']
    ];

    function showPage(pageId) {
      document.querySelectorAll('.page').forEach(page => page.classList.remove('active'));
      document.getElementById(pageId).classList.add('active');
      window.scrollTo({ top: 0, behavior: 'smooth' });
      updateProgress(pageId);
    }

    function updateProgress(pageId) {
      const index = pages.indexOf(pageId);
      const percent = ((index + 1) / pages.length) * 100;
      document.getElementById('progress').style.width = percent + '%';
    }

    function buildMiniNav() {
      document.querySelectorAll('.mini-nav').forEach(nav => {
        nav.innerHTML = '';
        navItems.forEach(([id, label]) => {
          const btn = document.createElement('button');
          btn.textContent = label;
          btn.onclick = () => showPage(id);
          nav.appendChild(btn);
        });
      });
    }

    const answers = {
      q1: 'b',
      q2: 'a',
      q3: 'a',
      q4: 'b',
      q5: 'a',
      q6: 'b',
      q7: 'a',
      q8: 'a',
      q9: 'a',
      q10: 'b'
    };

    function checkQuiz() {
      let score = 0;
      const total = Object.keys(answers).length;

      Object.keys(answers).forEach(questionName => {
        const chosen = document.querySelector(`input[name="${questionName}"]:checked`);
        const questionBlock = document.querySelector(`input[name="${questionName}"]`).closest('.question');
        questionBlock.classList.remove('correct', 'wrong');

        if (chosen && chosen.value === answers[questionName]) {
          score++;
          questionBlock.style.borderColor = 'rgba(135, 255, 191, 0.55)';
        } else {
          questionBlock.style.borderColor = 'rgba(255, 155, 168, 0.55)';
        }
      });

      const resultBox = document.getElementById('resultBox');
      const scoreText = document.getElementById('scoreText');
      const commentText = document.getElementById('commentText');
      const answerList = document.getElementById('answerList');

      resultBox.style.display = 'block';
      answerList.style.display = 'none';
      scoreText.textContent = `Сіздің нәтижеңіз: ${score} / ${total}`;

      if (score >= 9) {
        commentText.textContent = 'Өте жақсы! Тақырыпты жоғары деңгейде меңгердіңіз.';
      } else if (score >= 7) {
        commentText.textContent = 'Жақсы нәтиже! Кейбір тақырыптарды тағы бір қайталап шықсаңыз болады.';
      } else if (score >= 5) {
        commentText.textContent = 'Орташа нәтиже. Теориялық бөлімдерді қайта оқып шығу ұсынылады.';
      } else {
        commentText.textContent = 'Тақырыпты қайта қарап, негізгі ережелерді жаттап алыңыз.';
      }

      resultBox.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    function toggleAnswers() {
      const answerList = document.getElementById('answerList');
      answerList.style.display = answerList.style.display === 'block' ? 'none' : 'block';
    }

    function resetQuiz() {
      document.getElementById('quizForm').reset();
      document.getElementById('resultBox').style.display = 'none';
      document.getElementById('answerList').style.display = 'none';
      document.querySelectorAll('.question').forEach(q => q.style.borderColor = 'rgba(255,255,255,0.14)');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    buildMiniNav();
    updateProgress('page-cover');
  </script>
</body>
</html>
