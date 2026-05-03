# index.html
ターゲット1400のテストサイト
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>英単語学習アプリ・スマホ対応版</title>
    <style>
        :root { --primary: #3498db; --sidebar-bg: #2c3e50; --bg: #f4f7f6; --white: #ffffff; }
        
        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

        body { font-family: 'Helvetica Neue', Arial, sans-serif; margin: 0; display: flex; height: 100vh; background: var(--bg); color: #333; overflow: hidden; }

        /* サイドバー（スマホでは初期非表示） */
        .sidebar { 
            width: 240px; background: var(--sidebar-bg); color: white; display: flex; flex-direction: column; 
            padding-top: 20px; flex-shrink: 0; position: absolute; height: 100%; z-index: 2000;
            transition: transform 0.3s ease; transform: translateX(-100%);
        }
        .sidebar.open { transform: translateX(0); }
        .sidebar h2 { text-align: center; font-size: 1.2rem; margin-bottom: 20px; border-bottom: 1px solid #3e5871; padding-bottom: 15px; }
        .nav-item { padding: 18px 25px; cursor: pointer; transition: 0.3s; color: #bdc3c7; border-left: 4px solid transparent; font-size: 1.1rem; }
        .nav-item.active { background: #34495e; border-left: 4px solid var(--primary); color: white; font-weight: bold; }

        /* スマホ用ヘッダー（三ボタン） */
        .mobile-header { 
            display: flex; align-items: center; background: var(--sidebar-bg); color: white; 
            width: 100%; height: 50px; position: fixed; top: 0; left: 0; z-index: 1500; padding: 0 15px;
        }
        .menu-toggle { font-size: 24px; cursor: pointer; background: none; border: none; color: white; padding: 10px; }

        /* メインコンテンツ */
        .main-content { flex: 1; padding: 70px 15px 20px 15px; overflow-y: auto; display: flex; justify-content: center; width: 100%; }
        .page { display: none; width: 100%; max-width: 600px; }
        .page.active { display: block; animation: fadeIn 0.2s ease-in; }

        /* カード・ボタンのデザイン */
        .card { background: var(--white); padding: 20px; border-radius: 12px; box-shadow: 0 2px 10px rgba(0,0,0,0.05); margin-bottom: 15px; }
        .btn { display: block; width: 100%; padding: 16px; margin: 10px 0; border: none; border-radius: 10px; background: var(--primary); color: white; font-size: 1.1rem; font-weight: bold; cursor: pointer; text-align: center; }
        .option-btn { display: block; width: 100%; padding: 18px; margin: 10px 0; border: 2px solid #eee; border-radius: 12px; background: white; cursor: pointer; text-align: left; font-size: 1.1rem; line-height: 1.4; }
        .correct { background: #d4edda !important; border-color: #28a745 !important; color: #155724; }
        .wrong { background: #f8d7da !important; border-color: #dc3545 !important; color: #721c24; }

        /* テーブル・履歴 */
        .table-container { overflow-x: auto; }
        table { width: 100%; border-collapse: collapse; min-width: 300px; }
        th, td { padding: 12px 8px; border-bottom: 1px solid #eee; text-align: left; font-size: 0.9rem; }
        
        /* オーバーレイ */
        #sidebar-overlay { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.4); z-index: 1900; }
        
        /* モーダル */
        #modal-overlay { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); z-index: 3000; justify-content: center; align-items: center; padding: 20px; }
        .modal-content { background: white; width: 100%; max-width: 500px; max-height: 85vh; border-radius: 15px; padding: 20px; overflow-y: auto; position: relative; }
        
        @media (min-width: 768px) {
            .mobile-header { display: none; }
            .sidebar { transform: translateX(0); position: relative; width: 220px; }
            .main-content { padding-top: 40px; }
            #sidebar-overlay { display: none !important; }
        }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    </style>
</head>
<body>

    <div class="mobile-header">
        <button class="menu-toggle" onclick="toggleMenu()">☰ Menu</button>
    </div>

    <div id="sidebar-overlay" onclick="toggleMenu()"></div>
    <div class="sidebar" id="sidebar">
        <h2>Study App</h2>
        <div id="btn-home" class="nav-item active">ホーム</div>
        <div id="btn-quiz" class="nav-item">単語クイズ</div>
        <div id="btn-history" class="nav-item">学習履歴</div>
    </div>

    <div class="main-content">
        <div id="page-home" class="page active">
            <h1>ホーム</h1>
            <div class="card"><h3>スマホ対応完了</h3><p>左上のボタンからメニューを開けます。</p></div>
        </div>

        <div id="page-quiz" class="page">
            <div id="quiz-menu" class="card">
                <h1>クイズ範囲</h1>
                <button class="btn" onclick="startQuiz(1, 32)">1 ～ 32</button>
                <button class="btn" onclick="startQuiz(33, 68)">33 ～ 68</button>
                <button class="btn" onclick="startQuiz(69, 100)">69 ～ 100</button>
                <button class="btn" onclick="startQuiz(1, 100)" style="background:#444">全範囲</button>
            </div>
            <div id="quiz-game" class="card" style="display:none;">
                <div style="display:flex; justify-content:space-between; color:#888; margin-bottom:10px;">
                    <span id="q-progress"></span><span id="q-score"></span>
                </div>
                <div id="q-text" style="font-size:1.3rem; margin-bottom:20px; font-weight:bold;"></div>
                <div id="q-options"></div>
            </div>
            <div id="quiz-result" class="card" style="display:none; text-align:center;">
                <h2>結果発表</h2>
                <div id="final-score" style="font-size:3.5rem; color:var(--primary); font-weight:bold; margin:15px;"></div>
                <button class="btn" onclick="changePage('quiz')">戻る</button>
            </div>
        </div>

        <div id="page-history" class="page">
            <h1>学習履歴</h1>
            <div class="card">
                <button onclick="clearHistory()" style="float:right; font-size:0.7rem;">リセット</button>
                <div class="table-container">
                    <table id="history-table">
                        <thead><tr><th>日時</th><th>範囲</th><th>点数</th></tr></thead>
                        <tbody id="history-body"></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <div id="modal-overlay">
        <div class="modal-content">
            <span style="float:right; cursor:pointer; font-weight:bold; font-size:1.5rem;" onclick="closeModal()">&times;</span>
            <h2 id="modal-title" style="font-size:1.2rem;">詳細</h2>
            <div id="modal-body"></div>
        </div>
    </div>

<script>
    // 100単語データ（安定版と共通）
    const masterData = [
        {a:"believe",q:"I (____) that you will succeed."}, {a:"consider",q:"We (____) the lion to be the king of beasts."},
        {a:"expect",q:"He (____) the problem to get worse."}, {a:"decide",q:"I have (____) to buy a new car."},
        {a:"allow",q:"She did not (____) her daughter to go to the party."}, {a:"remember",q:"I (____) visiting Kyoto when I was a student."},
        {a:"worry",q:"You shouldn't (____) about the future."}, {a:"concern",q:"The report (____) environmental issues."},
        {a:"suggest",q:"I (____) that we should take a break."}, {a:"explain",q:"Can you (____) how this machine works?"},
        {a:"describe",q:"He (____) the scene in great detail."}, {a:"improve",q:"I want to (____) my English skills."},
        {a:"produce",q:"The factory (____) 500 cars a month."}, {a:"create",q:"She (____) a beautiful work of art."},
        {a:"provide",q:"The school (____) students with lunches."}, {a:"support",q:"My family always (____) my decisions."},
        {a:"prevent",q:"The medicine (____) the disease from spreading."}, {a:"increase",q:"The population of the city is (____)."},
        {a:"decrease",q:"The price of oil has (____)."}, {a:"reduce",q:"We need to (____) our spending."},
        {a:"achieve",q:"He (____) his goal of becoming a doctor."}, {a:"manage",q:"She (____) to finish the work on time."},
        {a:"prepare",q:"I'm (____) for the entrance exam."}, {a:"develop",q:"They are (____) a new type of software."},
        {a:"encourage",q:"My teacher (____) me to study harder."}, {a:"remain",q:"The secret (____) unknown for many years."},
        {a:"exist",q:"Does life (____) on other planets?"}, {a:"survive",q:"Many animals (____) the cold winter."},
        {a:"maintain",q:"It's important to (____) a healthy lifestyle."}, {a:"experience",q:"He (____) many difficulties in his life."},
        {a:"opportunity",q:"I had the (____) to study abroad."}, {a:"situation",q:"We are in a very difficult (____)."},
        {a:"condition",q:"The car is in good (____)."}, {a:"benefit",q:"There are many (____) to exercise."},
        {a:"value",q:"The (____) of the house has increased."}, {a:"result",q:"The (____) of the exam was good."},
        {a:"cause",q:"What was the (____) of the accident?"}, {a:"effect",q:"The medicine had a strange (____)."},
        {a:"theory",q:"He developed a new scientific (____)."}, {a:"evidence",q:"There is no (____) that he did it."},
        {a:"society",q:"We live in a modern (____)."}, {a:"community",q:"The (____) worked together to clean the park."},
        {a:"government",q:"The (____) decided to raise taxes."}, {a:"policy",q:"The company has a strict (____)."},
        {a:"economy",q:"The country's (____) is growing."}, {a:"industry",q:"The car (____) is very important."},
        {a:"culture",q:"I want to learn about different (____)."}, {a:"tradition",q:"They follow the (____) of their ancestors."},
        {a:"environment",q:"We must protect the (____)."}, {a:"pollution",q:"Air (____) is a serious problem."},
        {a:"resource",q:"Water is a precious (____)."}, {a:"energy",q:"We need to find new sources of (____)."},
        {a:"issue",q:"This is a very important (____)."}, {a:"standard",q:"The living (____) has improved."},
        {a:"quality",q:"The (____) of the product is high."}, {a:"amount",q:"A large (____) of money was stolen."},
        {a:"degree",q:"He has a (____) in economics."}, {a:"pressure",q:"She is under a lot of (____)."},
        {a:"effort",q:"You should make an (____) to be on time."}, {a:"purpose",q:"What is the (____) of your visit?"},
        {a:"opinion",q:"In my (____), this plan is not good."}, {a:"reason",q:"Is there a (____) why you are late?"},
        {a:"fact",q:"In (____), she didn't know anything."}, {a:"matter",q:"It's only a (____) of time."},
        {a:"subject",q:"English is my favorite (____)."}, {a:"knowledge",q:"He has a wide (____) of history."},
        {a:"skill",q:"Developing new (____) is important."}, {a:"ability",q:"She has the (____) to play the piano."},
        {a:"individual",q:"We should respect (____) differences."}, {a:"average",q:"The (____) age of the students is twenty."},
        {a:"common",q:"It's a (____) mistake among learners."}, {a:"public",q:"Smoking is prohibited in (____) places."},
        {a:"private",q:"I want to keep my (____) life separate."}, {a:"social",q:"They have active (____) lives."},
        {a:"political",q:"He is interested in (____) issues."}, {a:"economic",q:"The country is facing (____) difficulties."},
        {a:"physical",q:"Regular (____) exercise is good."}, {a:"mental",q:"(____) health is as important as physical health."},
        {a:"global",q:"Climate change is a (____) problem."}, {a:"international",q:"She works for an (____) organization."},
        {a:"local",q:"We should buy (____) products."}, {a:"natural",q:"The park is full of (____) beauty."},
        {a:"necessary",q:"It is (____) to wear a seat belt."}, {a:"possible",q:"Is it (____) to finish by tomorrow?"},
        {a:"likely",q:"It is (____) to rain this afternoon."}, {a:"various",q:"They offer (____) types of services."},
        {a:"different",q:"My opinion is (____) from yours."}, {a:"similar",q:"These two products are very (____)."},
        {a:"simple",q:"The answer is quite (____)."}, {a:"complex",q:"The human brain is a (____) organ."},
        {a:"modern",q:"We live in a (____) world."}, {a:"ancient",q:"They are studying (____) civilizations."},
        {a:"recent",q:"Have you seen any (____) movies?"}, {a:"future",q:"I'm worried about the (____)."},
        {a:"save",q:"We should (____) water and electricity."}, {a:"happen",q:"What (____) to you yesterday?"},
        {a:"occur",q:"The accident (____) at midnight."}, {a:"work",q:"This machine doesn't (____) properly."},
        {a:"change",q:"The weather will (____) tomorrow."}, {a:"run",q:"He (____) a small restaurant in the city."},
        {a:"turn",q:"(____) left at the next corner."}
    ];

    let currentSet = [], currentIdx = 0, score = 0, sessionRes = [], historyData = [];
    let isSaving = false;

    // スマホ用メニュー開閉
    function toggleMenu() {
        const sidebar = document.getElementById('sidebar');
        const overlay = document.getElementById('sidebar-overlay');
        const isOpen = sidebar.classList.toggle('open');
        overlay.style.display = isOpen ? 'block' : 'none';
    }

    function changePage(p) {
        document.querySelectorAll('.page').forEach(pg => pg.classList.remove('active'));
        document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
        document.getElementById('page-'+p).classList.add('active');
        document.getElementById('btn-'+p).classList.add('active');
        if(window.innerWidth < 768) toggleMenu(); // スマホ時は移動後に閉じる
        if(p === 'quiz') {
            document.getElementById('quiz-menu').style.display='block';
            document.getElementById('quiz-game').style.display='none';
            document.getElementById('quiz-result').style.display='none';
        }
    }

    window.onload = () => {
        const saved = localStorage.getItem('study_history_mobile_v1');
        if(saved) historyData = JSON.parse(saved);
        updateHistoryTable();
        document.getElementById('btn-home').onclick = () => changePage('home');
        document.getElementById('btn-quiz').onclick = () => changePage('quiz');
        document.getElementById('btn-history').onclick = () => changePage('history');
    };

    function startQuiz(min, max) {
        currentSet = [...masterData.slice(min-1, max)].sort(()=>Math.random()-0.5).slice(0, 20);
        currentIdx = 0; score = 0; sessionRes = []; isSaving = false;
        document.getElementById('quiz-menu').style.display='none';
        document.getElementById('quiz-game').style.display='block';
        loadQ();
    }

    function loadQ() {
        const qData = currentSet[currentIdx];
        document.getElementById('q-progress').innerText = `${currentIdx+1}/${currentSet.length}`;
        document.getElementById('q-score').innerText = `点数: ${score}`;
        document.getElementById('q-text').innerText = qData.q;
        const container = document.getElementById('q-options');
        container.innerHTML = '';
        let opts = [qData.a];
        while(opts.length < 4) {
            let r = masterData[Math.floor(Math.random()*100)].a;
            if(!opts.includes(r)) opts.push(r);
        }
        opts.sort(()=>Math.random()-0.5).forEach(o => {
            const b = document.createElement('button');
            b.className = 'option-btn'; b.innerText = o;
            b.onclick = () => {
                const isOk = (o === qData.a);
                sessionRes.push({q:qData.q, correct:qData.a, user:o, isOk:isOk});
                if(isOk) { b.classList.add('correct'); score++; }
                else { b.classList.add('wrong'); Array.from(container.children).forEach(x=>{if(x.innerText===qData.a) x.classList.add('correct');}); }
                Array.from(container.children).forEach(btn => btn.disabled = true);
                setTimeout(() => {
                    currentIdx++;
                    if(currentIdx < currentSet.length) loadQ(); else finish();
                }, 700);
            };
            container.appendChild(b);
        });
    }

    function finish() {
        if(isSaving) return; isSaving = true;
        document.getElementById('quiz-game').style.display='none';
        document.getElementById('quiz-result').style.display='block';
        document.getElementById('final-score').innerText = `${score} / ${currentSet.length}`;
        const entry = {
            date: new Date().toLocaleString('ja-JP', {month:'2-digit', day:'2-digit', hour:'2-digit', minute:'2-digit'}),
            range: `${currentSet.length}問`, score: `${score}/${currentSet.length}`,
            details: [...sessionRes]
        };
        historyData.unshift(entry);
        localStorage.setItem('study_history_mobile_v1', JSON.stringify(historyData));
        updateHistoryTable();
    }

    function updateHistoryTable() {
        const tbody = document.getElementById('history-body');
        tbody.innerHTML = '';
        historyData.forEach((h, i) => {
            const tr = document.createElement('tr');
            tr.className = 'history-row';
            tr.innerHTML = `<td>${h.date}</td><td>${h.range}</td><td>${h.score}</td>`;
            tr.onclick = () => showD(i);
            tbody.appendChild(tr);
        });
    }

    function showD(i) {
        const h = historyData[i];
        const b = document.getElementById('modal-body');
        b.innerHTML = '';
        document.getElementById('modal-title').innerText = h.date + " の詳細";
        h.details.forEach((d, idx) => {
            const div = document.createElement('div');
            div.className = 'detail-item';
            div.innerHTML = `<div style="font-weight:bold">${idx+1}. ${d.q}</div>
                <div style="font-size:0.9rem;"><span class="tag ${d.isOk?'tag-correct':'tag-wrong'}">${d.isOk?'○':'×'}</span> 答: ${d.user} ${!d.isOk?'<span style="color:green">(正:'+d.correct+')</span>':''}</div>`;
            b.appendChild(div);
        });
        document.getElementById('modal-overlay').style.display='flex';
    }

    function closeModal() { document.getElementById('modal-overlay').style.display='none'; }
    function clearHistory() { if(confirm('履歴をリセットしますか？')) { historyData=[]; localStorage.setItem('study_history_mobile_v1', JSON.stringify([])); updateHistoryTable(); } }
</script>
</body>
</html>
