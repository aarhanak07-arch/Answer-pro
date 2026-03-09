.
├── index.html
├── physics.html
├── chemistry.html
├── maths.html
├── chapter.html
├── style.css
└── data
	├── physics.json
	├── chemistry.json
	└── :root{
  --bg:#0b1220;
  --card:#111a2e;
  --text:#e9eefc;
  --muted:#a8b3d6;
  --accent:#7aa2ff;
  --border:rgba(255,255,255,.12);
}
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;background:linear-gradient(180deg,#0b1220,#070b14);color:var(--text)}
a{color:inherit;text-decoration:none}
.header{position:sticky;top:0;background:rgba(7,11,20,.7);backdrop-filter:blur(10px);border-bottom:1px solid var(--border)}
.wrap{max-width:1000px;margin:0 auto;padding:14px 16px}
.brand{font-weight:800;letter-spacing:.2px}
.nav{display:flex;gap:10px;flex-wrap:wrap;margin-top:10px}
.pill{padding:8px 12px;border:1px solid var(--border);border-radius:999px;color:var(--muted)}
.pill.active{border-color:var(--accent);color:var(--text)}
.hero{padding:20px 16px}
.h1{font-size:28px;font-weight:900;margin:8px 0 6px}
.sub{color:var(--muted);margin:0 0 14px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:12px}
.card{background:rgba(17,26,46,.75);border:1px solid var(--border);border-radius:16px;padding:14px}
.card h3{margin:0 0 8px}
.small{color:var(--muted);font-size:14px}
.btn{display:inline-block;margin-top:10px;padding:10px 12px;border-radius:12px;background:var(--accent);color:#081025;font-weight:800}
.input{width:100%;padding:12px;border-radius:12px;border:1px solid var(--border);background:#0b1220;color:var(--text);outline:none}
.list{display:flex;flex-direction:column;gap:10px}
.qa{padding:12px;border-radius:14px;border:1px solid var(--border);background:rgba(10,16,30,.6)}
.q{font-weight:900;margin:0 0 6px}
.a{margin:0;color:var(--text)}
.footer{padding:24px 16px;color:var(--muted);text-align:center}
code{background:rgba(255,255,255,.06);padding:2px 6px;border-radius:8px}<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Class 11 (Maharashtra Board) – Answers</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="header">
    <div class="wrap">
      <div class="brand">Class 11 – Maharashtra Board</div>
      <nav class="nav">
        <a class="pill" href="physics.html">Physics</a>
        <a class="pill" href="chemistry.html">Chemistry</a>
        <a class="pill" href="maths.html">Maths</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="wrap">
        <div class="h1">Textbook Answers & Notes</div>
        <p class="sub">Public website hosted on GitHub Pages. Add your chapters in JSON files.</p>

        <div class="grid">
          <div class="card">
            <h3>Physics</h3>
            <div class="small">Chapters, numericals, and key concepts.</div>
            <a class="btn" href="physics.html">Open Physics</a>
          </div>
          <div class="card">
            <h3>Chemistry</h3>
            <div class="small">Definitions, reactions, and short answers.</div>
            <a class="btn" href="chemistry.html">Open Chemistry</a>
          </div>
          <div class="card">
            <h3>Maths</h3>
            <div class="small">Steps, formulas, and practice answers.</div>
            <a class="btn" href="maths.html">Open Maths</a>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    Built by you • Hosted on GitHub Pages
  </footer>
</body>
</html>
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Chapter</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="header">
    <div class="wrap">
      <div id="brand" class="brand">Chapter</div>
      <nav class="nav">
        <a class="pill" href="index.html">Home</a>
        <a id="subLink" class="pill" href="#">Back to subject</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="wrap">
        <input id="search" class="input" placeholder="Search question keywords…" />
        <div style="height:12px"></div>
        <div id="list" class="list"></div>
      </div>
    </section>
  </main>

  <script>
    const params = new URLSearchParams(location.search);
    const subject = params.get('subject');
    const chapterId = params.get('chapter');

    const dataFile = {
      physics: 'data/physics.json',
      chemistry: 'data/chemistry.json',
      maths: 'data/maths.json'
    }[subject];

    const subjectPage = {
      physics: 'physics.html',
      chemistry: 'chemistry.html',
      maths: 'maths.html'
    }[subject];

    document.getElementById('subLink').href = subjectPage || 'index.html';

    function render(items){
      const root = document.getElementById('list');
      root.innerHTML = items.map(x => `
        <div class="qa">
          <p class="q">Q. ${x.q}</p>
          <p class="a">${x.a}</p>
        </div>
      `).join('');
    }

    async function main(){
      if(!dataFile || !chapterId){
        document.getElementById('brand').textContent = 'Not found';
        render([{q:'Missing link info', a:'Go back and open a chapter again.'}]);
        return;
      }

      const res = await fetch(dataFile);
      const json = await res.json();
      const chapter = json.chapters.find(c => c.id === chapterId);

      if(!chapter){
        document.getElementById('brand').textContent = 'Chapter not found';
        render([{q:'Chapter not found', a:'Check chapter id in the URL and JSON file.'}]);
        return;
      }

      document.title = chapter.title + ' – ' + subject;
      document.getElementById('brand').textContent = chapter.title;

      const all = chapter.items;
      render(all);

      const input = document.getElementById('search');
      input.addEventListener('input', () => {
        const term = input.value.trim().toLowerCase();
        if(!term){
          render(all);
          return;
        }
        const filtered = all.filter(x => (x.q + ' ' + x.a).toLowerCase().includes(term));
        render(filtered);
      });
    }

    main();
  </script>
</body>
</html>
{
  "subject": "Physics",
  "board": "Maharashtra State Board",
  "grade": "11",
  "chapters": [
    {
      "id": "ch1",
      "title": "Chapter 1",
      "items": [
        {"q": "Write the definition of …", "a": "Your own answer here."},
        {"q": "Solve: …", "a": "Step 1… Step 2… Final answer…"}
      ]
    }
  ]
}
{
  "subject": "Chemistry",
  "board": "Maharashtra State Board",
  "grade": "11",
  "chapters": [
    {
      "id": "ch1",
      "title": "Chapter 1",
      "items": [
        {"q": "State …", "a": "Your own answer here."}
      ]
    }
  ]
}


{
  "subject": "Maths",
  "board": "Maharashtra State Board",
  "grade": "11",
  "chapters": [
    {
      "id": "ch1",
      "title": "Chapter 1",
      "items": [
        {"q": "Find …", "a": "Write full steps and final answer."}
      ]
    }
  ]
}


