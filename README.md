<!doctype html>
<html lang="az">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Anesteziologiya və Reanimatologiya — 50 İmtahan Flashkartı</title>
<style>
:root{
  --bg:#f4f7fb; --panel:#ffffff; --text:#172033; --muted:#6f7a8f;
  --line:#dce3ee; --accent:#2463eb; --accent2:#0f4fcb;
  --ok:#16855b; --warn:#b36b00; --bad:#c53b3b; --easy:#673ab7;
  --soft-bg:#eef3fc; --soft-ok:#edf8f3;
  --shadow:0 16px 42px rgba(28,48,82,.12);
}
[data-theme="dark"]{
  --bg:#0e1420; --panel:#161f2f; --text:#eef4ff; --muted:#9dacbf;
  --line:#2a3850; --accent:#78a6ff; --accent2:#9bbcff;
  --ok:#5bd1a1; --warn:#f4b55e; --bad:#ff7f7f; --easy:#b69cff;
  --soft-bg:#1c2940; --soft-ok:#142b26;
  --shadow:0 18px 48px rgba(0,0,0,.32);
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:Inter,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
button,select,input{font:inherit}
.app{max-width:1240px;margin:auto;padding:20px}
.topbar{display:flex;gap:14px;align-items:center;justify-content:space-between;margin-bottom:16px}
.brand h1{font-size:clamp(20px,3vw,30px);margin:0 0 4px}
.brand p{margin:0;color:var(--muted);font-size:14px}
.top-actions{display:flex;gap:8px;flex-wrap:wrap}
.btn{border:1px solid var(--line);background:var(--panel);color:var(--text);border-radius:12px;padding:10px 14px;cursor:pointer;transition:.15s}
.btn:hover{transform:translateY(-1px);border-color:var(--accent)}
.btn.primary{background:var(--accent);color:#fff;border-color:var(--accent)}
.controls{display:grid;grid-template-columns:1.2fr 1.2fr auto auto;gap:10px;background:var(--panel);border:1px solid var(--line);padding:12px;border-radius:16px;box-shadow:var(--shadow)}
.controls select,.controls input{width:100%;padding:10px 12px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--text);outline:none}
.switch{display:flex;align-items:center;gap:8px;white-space:nowrap;padding:0 4px;color:var(--muted);font-size:14px}
.switch input{width:auto}
.stats{display:grid;grid-template-columns:repeat(6,1fr);gap:10px;margin:14px 0}
.stat{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:12px}
.stat b{font-size:21px;display:block}
.stat span{font-size:12px;color:var(--muted)}
.progress-wrap{height:8px;background:var(--line);border-radius:999px;overflow:hidden;margin:4px 0 16px}
.progress{height:100%;width:0;background:linear-gradient(90deg,var(--accent),var(--ok));transition:.25s}
.study-grid{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:16px}
.card-shell{perspective:1200px;min-height:520px}
.card{position:relative;width:100%;min-height:520px;transform-style:preserve-3d;transition:transform .46s;cursor:pointer}
.card.flipped{transform:rotateY(180deg)}
.face{position:absolute;inset:0;backface-visibility:hidden;background:var(--panel);border:1px solid var(--line);border-radius:22px;box-shadow:var(--shadow);padding:26px;display:flex;flex-direction:column;overflow-y:auto}
.back{transform:rotateY(180deg)}
.badges{display:flex;flex-wrap:wrap;gap:7px;margin-bottom:14px}
.badge{font-size:12px;border-radius:999px;padding:5px 10px;background:var(--bg);border:1px solid var(--line);color:var(--muted)}
.badge.topic{color:var(--accent);border-color:color-mix(in srgb,var(--accent) 35%,var(--line));font-weight:600}
.card-index{margin-left:auto;color:var(--muted);font-size:12px}
.prompt{font-size:clamp(22px,2.8vw,32px);line-height:1.35;margin:auto 0;font-weight:750;letter-spacing:-.02em}
.answer-wrap{display:flex;flex-direction:column;gap:14px;margin:6px 0}
.ans-box{border-radius:14px;padding:15px 18px;border:1px solid var(--line);background:var(--soft-bg)}
.ans-box.short{background:var(--soft-ok);border-color:color-mix(in srgb,var(--ok) 35%,var(--line))}
.ans-label{font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.06em;margin-bottom:6px;color:var(--accent)}
.ans-box.short .ans-label{color:var(--ok)}
.ans-text{font-size:clamp(15px,1.7vw,18px);line-height:1.58;font-weight:500}
.ans-box.short .ans-text{font-weight:650}
.flip-hint{margin-top:auto;color:var(--muted);font-size:12.5px;text-align:center;padding-top:14px}
.side{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:16px;height:max-content;box-shadow:var(--shadow)}
.side h3{margin:0 0 12px;font-size:16px}
.rating{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.rate{padding:12px 8px;border-radius:11px;border:1px solid var(--line);background:var(--bg);color:var(--text);cursor:pointer;font-weight:600;transition:.12s}
.rate:hover:not(:disabled){transform:translateY(-1px)}
.rate small{display:block;color:var(--muted);font-size:10.5px;margin-top:4px;font-weight:400}
.rate.again{border-color:color-mix(in srgb,var(--bad) 50%,var(--line));color:var(--bad)}
.rate.hard{border-color:color-mix(in srgb,var(--warn) 50%,var(--line));color:var(--warn)}
.rate.good{border-color:color-mix(in srgb,var(--ok) 50%,var(--line));color:var(--ok)}
.rate.easy{border-color:color-mix(in srgb,var(--easy) 50%,var(--line));color:var(--easy)}
.rate:disabled{opacity:.35;cursor:not-allowed}
.navrow{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:10px}
.tipbox{margin-top:14px;padding:12px;border-radius:12px;background:var(--bg);font-size:12.5px;color:var(--muted);line-height:1.5}
.keyboard{margin-top:14px;border-top:1px solid var(--line);padding-top:12px;color:var(--muted);font-size:12px;line-height:1.75}
kbd{background:var(--bg);border:1px solid var(--line);border-bottom-width:2px;border-radius:6px;padding:1px 6px;color:var(--text)}
.empty{display:none;background:var(--panel);border:1px solid var(--line);border-radius:20px;padding:50px;text-align:center;box-shadow:var(--shadow)}
.browser{margin-top:18px;background:var(--panel);border:1px solid var(--line);border-radius:18px;overflow:hidden}
.browser-head{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;border-bottom:1px solid var(--line)}
.browser-body{max-height:0;overflow:hidden;transition:max-height .3s}
.browser.open .browser-body{max-height:520px;overflow:auto}
.row{display:grid;grid-template-columns:55px 1.2fr 1.6fr 100px;gap:10px;padding:10px 16px;border-bottom:1px solid var(--line);font-size:13px;cursor:pointer}
.row:hover{background:var(--bg)}
.row .muted{color:var(--muted)}
.footer{color:var(--muted);font-size:12px;line-height:1.55;margin:18px 4px 40px}
.toast{position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(30px);background:#111827;color:white;padding:10px 16px;border-radius:10px;opacity:0;pointer-events:none;transition:.2s;z-index:99;font-size:13px}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
@media(max-width:900px){
  .controls{grid-template-columns:1fr 1fr}
  .stats{grid-template-columns:repeat(3,1fr)}
  .study-grid{grid-template-columns:1fr}
  .side{order:2}
}
@media(max-width:620px){
  .app{padding:12px}
  .topbar{align-items:flex-start;flex-direction:column}
  .controls{grid-template-columns:1fr}
  .stats{grid-template-columns:repeat(2,1fr)}
  .card-shell,.card{min-height:460px}
  .face{padding:20px}
  .row{grid-template-columns:46px 1fr;gap:5px}
  .row .hide-mobile{display:none}
}
</style>
</head>
<body>
<div class="app">
  <div class="topbar">
    <div class="brand">
      <h1>Anesteziologiya və Reanimatologiya — 50 Flashkart</h1>
      <p>Qısa + Geniş imtahan cavabı • Anti-loop dinamik təkrar alqoritmi</p>
    </div>
    <div class="top-actions">
      <button class="btn" id="themeBtn">🌙 Tema</button>
      <button class="btn" id="shuffleBtn">🔀 Qarışdır</button>
      <button class="btn" id="resetBtn">↺ Proqresi sıfırla</button>
    </div>
  </div>

  <div class="controls">
    <select id="topicSel"><option value="">Bütün bölmələr</option></select>
    <input id="search" placeholder="Suallarda və cavablarda axtar...">
    <label class="switch"><input type="checkbox" id="dueOnly"> Yalnız təkrar növbəsi çatanlar</label>
    <button class="btn primary" id="newSession">Yeni sessiya</button>
  </div>

  <div class="stats">
    <div class="stat"><b id="totalStat">0</b><span>Filtrdə kart</span></div>
    <div class="stat"><b id="dueStat">0</b><span>Təkrar növbəsi çatan</span></div>
    <div class="stat"><b id="learnedStat">0</b><span>Öyrənilmiş</span></div>
    <div class="stat"><b id="againStat">0</b><span>Çətin / Çox pis</span></div>
    <div class="stat"><b id="sessionStat">0</b><span>Sessiyada baxılıb</span></div>
    <div class="stat"><b id="masteryStat">0%</b><span>Ümumi mənimsəmə</span></div>
  </div>
  <div class="progress-wrap"><div class="progress" id="progress"></div></div>

  <div class="study-grid" id="studyArea">
    <div class="card-shell">
      <div class="card" id="card">
        <div class="face front">
          <div class="badges">
            <span class="badge topic" id="topicBadge"></span>
            <span class="card-index" id="cardIndex"></span>
          </div>
          <div class="prompt" id="question"></div>
          <div class="flip-hint">Cavabları açmaq üçün karta kliklə və ya <kbd>Space</kbd></div>
        </div>
        <div class="face back">
          <div class="badges">
            <span class="badge topic" id="topicBadge2"></span>
            <span class="card-index" id="cardIndex2"></span>
          </div>
          <div class="answer-wrap">
            <div class="ans-box short">
              <div class="ans-label">Qısa imtahan cavabı</div>
              <div class="ans-text" id="shortAnswer"></div>
            </div>
            <div class="ans-box">
              <div class="ans-label">Geniş imtahan cavabı (İzahlı nəqli)</div>
              <div class="ans-text" id="longAnswer"></div>
            </div>
          </div>
          <div class="flip-hint">Qiymətləndir: <kbd>1</kbd> Çox pis • <kbd>2</kbd> Pis • <kbd>3</kbd> Yaxşı • <kbd>4</kbd> Çox yaxşı</div>
        </div>
      </div>
    </div>

    <aside class="side">
      <h3>Özünü qiymətləndir</h3>
      <div class="rating">
        <button class="rate again" data-grade="again">1 — Çox pis<small id="lblAgain">Tez-tez təkrar</small></button>
        <button class="rate hard" data-grade="hard">2 — Pis<small id="lblHard">Bir az gec</small></button>
        <button class="rate good" data-grade="good">3 — Yaxşı<small id="lblGood">Orta tezliklə</small></button>
        <button class="rate easy" data-grade="easy">4 — Çox yaxşı<small id="lblEasy">Çox gec</small></button>
      </div>
      <div class="navrow">
        <button class="btn" id="prevBtn">← Əvvəlki</button>
        <button class="btn" id="nextBtn">Növbəti →</button>
      </div>
      <div class="tipbox" id="scheduleInfo">Cavabı açdıqdan sonra kartı qiymətləndir. Anti-loop mexanizmi eyni sualların ardıcıl dövr etməsinin qarşısını alır.</div>
      <div class="keyboard">
        <b>Qısayollar</b><br>
        <kbd>Space</kbd> kartı çevir<br>
        <kbd>←</kbd>/<kbd>→</kbd> əvvəlki/növbəti<br>
        <kbd>1</kbd> Çox pis • <kbd>2</kbd> Pis<br>
        <kbd>3</kbd> Yaxşı • <kbd>4</kbd> Çox yaxşı
      </div>
    </aside>
  </div>

  <div class="empty" id="empty">
    <h2>Bu filtr üçün kart qalmadı 🎉</h2>
    <p>“Yalnız təkrar növbəsi çatanlar” seçilibsə söndür və ya başqa bölmə seç.</p>
  </div>

  <div class="browser" id="browser">
    <div class="browser-head">
      <b>Kart bazası (50 sual)</b>
      <button class="btn" id="browseBtn">Siyahını göstər</button>
    </div>
    <div class="browser-body" id="browserBody"></div>
  </div>

  <div class="footer">
    Baza <b>reanimasiya_261223_135419.pdf</b> faylı əsasında hazırlanıb (Anesteziologiya, İntensiv terapiya və Reanimatologiya).
    Təkrar alqoritmi dinamikdir və ardıcıl eyni sualların dövr etməsi (loop) aşkarlandıqda intervalı avtomatik genişləndirir. Proqres <b>localStorage</b>-da saxlanılır.
  </div>
</div>
<div class="toast" id="toast"></div>

<script>
const CARDS = [
  // ANESTEZİOLOGİYA (1-20)
  {
    id: 1, topic: "Anesteziologiya",
    q: "Spinal anesteziya zamanı arterial təzyiqin (AT) kəskin düşməsi əsasən hansı mexanizmlərlə izah edilir?",
    short: "Spinal anesteziya zamanı AT-nin kəskin düşməsi simpatik blokada nəticəsində yaranan periferik vazodilatasiya və venoz qayıdışın azalması ilə əlaqədardır.",
    long: "Spinal anestezik T1–L2 səviyyəsində simpatik sinir liflərini bloklayır. Bunun nəticəsində periferik vazodilatasiya yaranır, qanın venalarda toplanması (venoz pooling) səbəbindən ürəyə venoz qayıdış azalır, ürək atım həcmi və ürək çıxışı enir və nəticədə arterial təzyiq kəskin düşür. Yüksək spinal blok (T4-dən yuxarı), hipovolemiya, T1–T4 kardioakselerator liflərin blokadasına bağlı bradikardiya, yaşlılıq və hamiləlik bu vəziyyəti daha da dərinləşdirən əlavə faktorlardır."
  },
  {
    id: 2, topic: "Anesteziologiya",
    q: "Hemorragik şok vəziyyətində hansı qeyri-inhalyasion anestetikin tətbiqi daha məsləhətdir?",
    short: "Hemorragik şok zamanı qeyri-inhalyasion anestetik kimi ketamin seçilməlidir, çünki simpatomimetik təsir göstərir, AT-ni və ürək çıxışını saxlayır, tənəffüsü ciddi basqılamır.",
    long: "Hemorragik şokda əsas problem hipovolemiya, arterial təzyiqin və ürək çıxışının azalması və toxuma hipoksiyasıdır. Propofol AT-ni kəskin saldığı, tiopental miokard depressiyası, midazolam isə hipotoniya yaratdığı üçün bu halda məsləhət görülmür. Ketamin isə katexolaminlərin ifrazını artıraraq simpatomimetik təsir göstərir, AT-ni, ürək dərəcəsini və çıxışını qoruyur, güclü analgeziya və bronxodilatasiya verir, spontan tənəffüsü tam basqılamır. Şokda 0,5–1 mq/kq venadaxili azaldılmış dozada, çox vaxt opioid və ya benzodiazepinlə birlikdə tətbiq olunur."
  },
  {
    id: 3, topic: "Anesteziologiya",
    q: "Ümumi anesteziyada əzələlərin relaksasiyası qeyd edilir, tənəffüs səthiləşib, AT enib, nəbz sürətlənib. Narkozun hansı mərhələsidir?",
    short: "Ümumi anesteziya zamanı əzələ relaksasiyası, səthi tənəffüs, arterial təzyiqin enməsi və taxikardiya cərrahi narkoz mərhələsinə — III mərhələyə xasdır.",
    long: "Guedel təsnifatına görə ümumi anesteziya 4 mərhələyə bölünür: I mərhələ (analgeziya), II mərhələ (eksitasiya/oyanma), III mərhələ (cərrahi narkoz) və IV mərhələ (medullar iflic). Cərrahi narkoz mərhələsində əzələ tonusu itir və relaksasiya yaranır, mərkəzi depressiya səbəbindən tənəffüs səthiləşir, arterial təzyiq enir, kompensator taxikardiya yaranır və göz refleksləri zəifləyərək itir; bu mərhələ cərrahi müdaxilə üçün optimal şərait yaradır."
  },
  {
    id: 4, topic: "Anesteziologiya",
    q: "Spinal anesteziya fonunda arterial təzyiqin (AT) kəskin düşməsi və huşun pozulması hansı səbəblə əlaqədardır?",
    short: "Spinal anesteziya fonunda AT-nin kəskin düşməsi və huşun pozulması anestezikin yüksək səviyyəyə yayılması nəticəsində yaranan total (yüksək) spinal blokla əlaqədardır.",
    long: "Total spinal blok zamanı yerli anestezik planlaşdırılandan daha yuxarı — beyin kötüyünə qədər yayılaraq simpatik sinir sistemini tam bloklayır. Nəticədə kəskin periferik vazodilatasiya, venoz qayıdışın və ürək çıxışının azalması, arterial təzyiqin kəskin düşməsi və beyin perfuziyasının pozulması səbəbindən huşun itməsi baş verir. T1–T4 kardioakselerator liflərin blokadası bradikardiyaya, tənəffüs mərkəzinin depressiyası isə hipoksiya və apnoeyə gətirib çıxara bilər."
  },
  {
    id: 5, topic: "Anesteziologiya",
    q: "Diaqnostik kolonoskopiyada sedasiya məqsədi ilə hansı preparat və necə istifadə olunmalıdır?",
    short: "Diaqnostik kolonoskopiyada sedasiya məqsədi ilə propofol istifadə olunur: 0,5–1 mq/kq venadaxili yavaş bolus şəklində verilir, lazım gələrsə aşağı dozalı infuziya ilə davam etdirilir.",
    long: "Diaqnostik kolonoskopiyada qısa müddətli sedasiya, sürətli təsir başlanğıcı və tez oyanma tələb olunduğundan seçim preparatı propofoldur. İlkin olaraq 0,5–1 mq/kq venadaxili yavaş bolus yeridilir, davamlı sedasiya üçün isə 25–75 mkq/kq/dəq infuziya və ya fraksion boluslar tətbiq edilir. Propofol mümkün olmadıqda alternativ kimi midazolam (0,02–0,05 mq/kq) və fentanil (0,5–1 mkq/kq) istifadə oluna bilər; prosedur boyunca SpO2, AT, EKQ nəzarəti, oksigen və reanimasiya avadanlığı hazır olmalıdır."
  },
  {
    id: 6, topic: "Anesteziologiya",
    q: "Ümumi anesteziyadan sonra erkən dövrdə xəstədə sürətlə artan hipertermiya baş verərsə intensiv müalicə taktikası necədir?",
    short: "Bu hal malign hipertermiyaya işarədir. Müalicə: anesteziyanın dərhal dayandırılması, 100% O2 ilə hiperventilyasiya, dantrolenin venadaxili yeridilməsi, aktiv soyutma, metabolik korreksiya və monitorinq.",
    long: "İnhalyasion anestetiklər və süksinilxolin fonunda yaranan sürətli hipertermiya, taxikardiya, hiperkapniya (ETCO2 artımı), əzələ rigidliyi və asidoz malign hipertermiyanı göstərir. Təcili olaraq bütün tətikləyici anesteziklər dayandırılmalı və xəstə 100% oksigenlə hiperventilyasiya edilməlidir. Spesifik antidot olan dantrolen 2–2,5 mq/kq venadaxili ilkin dozada yeridilir və klinik effektə qədər təkrarlanır (maks. 10 mq/kq). Paralel olaraq aktiv soyutma aparılır, metabolik asidoz NaHCO3 ilə, hiperkalemiya isə kalsium qlükonat və qlükoza-insulinlə korreksiya olunur; diurez ≥2 ml/kq/saat saxlanılır və kalsium kanal blokerləri dantrolenlə birlikdə qətiyyən istifadə edilmir."
  },
  {
    id: 7, topic: "Anesteziologiya",
    q: "Endotraxeal narkozdan sonra erkən mərhələdə tənəffüsün sayı və həcmi dinamik azalarsa bu nəyin əlamətidir və nə etmək lazımdır?",
    short: "Bu, rezidual miorelaksasiyanın əlamətidir. Tənəffüs dəstəyi göstərilməli, miorelaksantlar neostigmin və atropinlə antagonizə olunmalı və xəstə monitorinq edilməlidir.",
    long: "Qeyri-depolarizəedici miorelaksantların (rokuronium, vekuronium və s.) yetərincə antagonizə olunmaması və ya vaxtından əvvəl ekstubasiya nəticəsində tənəffüs əzələlərinin zəifliyi, hipoventilyasiya, hiperkapniya və hipoksiya yaranır. Taktika olaraq dərhal Ambu kisəsi və ya mexaniki ventilyasiya ilə tənəffüs dəstəyi təmin edilir, miorelaksantı antagonizə etmək üçün neostigmin (0,04–0,07 mq/kq İV) bradikardiyanın qarşısını alan atropin və ya qlixopirrolatla birlikdə yeridilir, SpO2, AT, EKQ və kapnoqrafiya izlənir. Alternativ səbəb kimi opioid doza aşımı (nalokson tələb edir), hipotermiya və hipoksiya da istisna edilməlidir."
  },
  {
    id: 8, topic: "Anesteziologiya",
    q: "Ümumi anesteziya zamanı sidik ifrazı saatda 20 ml-ə qədər azaldıqda nə haqda düşünmək olar və nə etmək lazımdır?",
    short: "Böyrək perfuziyasının azalmasını (ən çox hipovolemiya və hipotenziya) düşündürür. İlk olaraq kateter yoxlanmalı, hemodinamika qiymətləndirilməli və maye resussitasiyası aparılmalıdır.",
    long: "Anesteziya zamanı sidik ifrazının 20 ml/saatadək azalması patoloji oliquriyadır və əsasən prerenal səbəblərlə — hipovolemiya, arterial hipotenziya və ya ürək çıxışının azalması ilə, daha nadir hallarda isə sidik kateterinin mexaniki tıxanması və ya erkən kəskin böyrək zədələnməsi ilə bağlı olur. Addım-addım yanaşma olaraq əvvəlcə kateterin keçiriciliyi yoxlanır, AT (MAP ≥65 mmHg), nəbz və qan itkisi qiymətləndirilir, 250–500 ml kristalloid bolusu və ya qan komponentləri verilir, maye yetərsizdirsə vazopressorlar (noradrenalin, efedrin) qoşulur və anesteziyanın dərinliyi azaldılır. Diuretiklər yalnız hipervolemiya istisna edildikdən sonra düşünülür."
  },
  {
    id: 9, topic: "Anesteziologiya",
    q: "Premedikasiyadan sonra mənfi emosional reaksiyalar, dəri örtüklərinin hiperemiyası, taxikardiya, hipertenziya varsa səbəbi nədir?",
    short: "Premedikasiyadan sonra bu əlamətlər antixolinergiklərin (xüsusilə atropinin) təsiri ilə əlaqədardır.",
    long: "Atropin və digər M-xolinoblokatorların istifadəsi klassik antixolinergik sindrom yarada bilər. Bu zaman mərkəzi sinir sisteminin oyanması nəticəsində narahatlıq və mənfi emosional reaksiyalar, vazodilatasiyaya bağlı dəri hiperemiyası ('atropin flush'), vagal blokadaya bağlı taxikardiya və simpatik tonusun nisbi üstünlüyünə bağlı arterial hipertenziya müşahidə olunur. Diferensial diaqnostikada adətən hipotoniya və bronxospazm verən allergik reaksiya ilə qarışdırılmamalıdır."
  },
  {
    id: 10, topic: "Anesteziologiya",
    q: "Epidural anesteziyanın aparılmasına əks göstərişlər və gözlənilən ağırlaşmalar hansılardır?",
    short: "Əks göstərişlər: koagulopatiya, infeksiya, sepsis, ağır hipovolemiya və xəstənin imtinası. Əsas ağırlaşmalar: hipotenziya, total spinal blok, baş ağrısı, toksiklik, abses və hematoma.",
    long: "Epidural anesteziyaya mütləq əks göstərişlərə xəstənin imtinası, punksiya yerində infeksiya, sepsis, korrigə olunmamış koagulopatiya, ağır hipovolemiya və kütlə effektli yüksək kəllədaxili təzyiq aiddir; nisbi əks göstərişlərə isə onurğa deformasiyaları, nevroloji xəstəliklər və qızdırma daxildir. Gözlənilən ağırlaşmalara simpatik blokadaya bağlı arterial hipotenziya və bradikardiya, total spinal blok, tənəffüs çatışmazlığı, postdural ponksiya baş ağrısı, lokal anesteziklərin sistem toksikliyi, epidural abses, meningit, epidural hematoma və sidik retensiyası aiddir."
  },
  {
    id: 11, topic: "Anesteziologiya",
    q: "Endotraxeal anesteziyada dəri və selikli qişaların hiperemiyası, kapnoqrafda CO2 yüksəlməsinin səbəbi və anestezioloqun taktikası?",
    short: "Bu, malign hipertermiyanı düşündürür. Taktika: tətikləyici anesteziklərin dayandırılması, 100% O2 ilə hiperventilyasiya, dantrolen yeridilməsi, aktiv soyutma və metabolik korreksiya.",
    long: "Malign hipertermiya zamanı skelet əzələlərində kəskin hipermetabolizm nəticəsində CO2 istehsalı sürətlə artır və kapnoqrafda ETCO2-nin yüksəlməsi hipertermiyadan əvvəl görünən ən erkən əlamət olur; periferik vazodilatasiya isə dəri və selikli qişaların hiperemiyasını yaradır. Təxirəsalınmaz taktika kimi halogenli inhalyasion anesteziklər və süksinilxolin dərhal dayandırılır, 100% oksigenlə hiperventilyasiya aparılır, 2–2,5 mq/kq İV dantrolen yeridilir, bədən aktiv soyudulur, asidoz və hiperkalemiya korreksiya edilir, temperatur, elektrolitlər və diurez izlənir."
  },
  {
    id: 12, topic: "Anesteziologiya",
    q: "Fleboektomiya əməliyyatı zamanı hansı anesteziya növünə üstünlük verilməlidir?",
    short: "Fleboektomiya əməliyyatı zamanı əsasən regional — spinal (subaraxnoidal) anesteziyaya üstünlük verilir.",
    long: "Varikoz venaların çıxarılması (fleboektomiya) əməliyyatında spinal anesteziya alt ətraflarda ideal sensor-motor blok, güclü analgeziya və əzələ relaksasiyası təmin edir. Ümumi anesteziyaya ehtiyac qalmadığı üçün tromboembolik ağırlaşma riski azalır, əməliyyatdan sonra ağrı daha yüngül olur və xəstənin erkən mobilizasiyası mümkün olur. Uzun əməliyyatlarda epidural, müasir praktikada tumesent lokal, əks göstəriş olduqda isə ümumi anesteziya alternativ kimi seçilə bilər."
  },
  {
    id: 13, topic: "Anesteziologiya",
    q: "Xəstəyə ümumi anesteziya fonunda keysəriyyə əməliyyatı aparılacaq. Hansı qeyri-inhalyasion anestetik seçilməlidir?",
    short: "Ümumi anesteziya altında keysəriyyə əməliyyatı zamanı qeyri-inhalyasion anestetik kimi tiopental natrium seçilməlidir.",
    long: "Keysəriyyə əməliyyatının induksiyasında tiopental natrium uzun illərdir klassik 'qızıl standart' sayılır. O, sürətli induksiya yaradır, plasentar baryeri nisbətən az keçdiyi üçün dölə minimal depressiv təsir göstərir, uterus tonusunu zəiflətmir və ana hemodinamikasını stabil saxlayır. Propofol hipotenziya və döl depressiyası, benzodiazepinlər yenidoğanda tənəffüs depressiyası, ketamin isə hipertenziya yaratdığı üçün standart seçim deyil."
  },
  {
    id: 14, topic: "Anesteziologiya",
    q: "Xəstədə spinal anesteziyadan sonra güclü baş ağrıları müşahidə olunur. Səbəbi və müalicə taktikası?",
    short: "Səbəbi likvor sızması nəticəsində yaranan postdural ponksiya baş ağrısıdır (PDPH). Müalicə yataq rejimi, maye və kofeinlə başlanır, effekt olmadıqda epidural blood patch tətbiq edilir.",
    long: "Spinal anesteziya zamanı sərt beyin qişasının (dura mater) deşilməsi likvor sızmasına, kəllədaxili təzyiqin enməsinə və beyin strukturlarının aşağı dartılması ilə damarların reflektor genişlənməsinə səbəb olur. Ağrı oturanda və ayağa qalxanda artır, uzandıqda azalır. İlk mərhələdə yataq rejimi, bol maye, kofein və analgetiklərlə konservativ müalicə aparılır; effekt olmadıqda isə qızıl standart kimi epidural boşluğa xəstənin öz qanından 15–20 ml yeridilərək (epidural blood patch) sızma bağlanır."
  },
  {
    id: 15, topic: "Anesteziologiya",
    q: "Cərrahi əməliyyatlar zamanı hərəkətsizliyin, əzələ atoniyasının təmin olunması üçün hansı tədbirlər həyata keçirilməlidir?",
    short: "Ümumi anesteziya fonunda neyromüskulyar blokatorlar (əzələ relaksantları) tətbiq edilir və süni ventilyasiya aparılır.",
    long: "Təkcə ümumi anesteziklər tam əzələ atoniyası yaratmadığı üçün sinir-əzələ ötürülməsini bloklayan miorelaksantlar tətbiq edilir. İntubasiya üçün sürətli və qısa təsirli depolarizəedici süksinilxolin, uzunmüddətli əməliyyatlar üçün isə qeyri-depolarizəedici relaksantlar (rokuronium, vekuronium, atrakurium) istifadə olunur. Bu zaman tənəffüs əzələləri də bloklandığından mexaniki ventilyasiya aparılır, TOF monitorinqi ilə blokun dərinliyi izlənir və əməliyyat sonunda neostigmin və ya sugammadeks ilə reversiya edilir."
  },
  {
    id: 16, topic: "Anesteziologiya",
    q: "Təcili cərrahi müdaxiləyə xəstələrin hazırlanması və requrgitasiyanın profilaktikası necə aparılır?",
    short: "Hazırlıq: sürətli qiymətləndirmə, mədənin boşaldılması, damar yolu və stabilləşmə. Profilaktika: antasidlər, metoklopramid, rapid sequence induction (RSI), Sellick manevri və manjetli intubasiya.",
    long: "Təcili əməliyyatda mədə dolu olduğu üçün əsas risk aspirasiyadır. Xəstənin hava yolu və hemodinamikası sürətlə qiymətləndirilir, vaxt varsa nazogastral zondla mədə boşaldılır, geniş venoz yol açılıb maye-elektrolit balansı bərpa edilir. Premedikasiyada aspirasiya riskini artıran sedativlərdən qaçılır, antasidlər (Na-sitrat), H2-blokator/PPI və metoklopramid verilir. İnduksiya 100% O2 ilə preoksigenasiya, sürətli induksiya və süksinilxolinlə maskasız intubasiya (RSI), krikoid qığırdağa təzyiq (Sellick manevri) və manjetli endotraxeal borunun dərhal şişirdilməsi ilə icra edilir."
  },
  {
    id: 17, topic: "Anesteziologiya",
    q: "Yerli anesteziyanın ağırlaşmaları, profilaktika və müalicəsi necədir?",
    short: "Ağırlaşmalar: sistem toksiklik (LAST), allergiya, hematoma, sinir zədəsi, vazovagal reaksiya. Profilaktika: düzgün doza, aspirasiya testi, yavaş yeridilmə. Müalicə: O2, qıcolma əleyhinə terapiya, lipid emulsiya.",
    long: "Yerli anesteziyanın ən təhlükəli ağırlaşması ağızda keyimə, qıcolma, aritmiya və ürək dayanması ilə gedən lokal anesteziklərin sistem toksikliyidir (LAST); bundan başqa allergik reaksiyalar, hematoma, infeksiya, sinir zədələnməsi, vazovagal sinkop və adrenalinə bağlı taxikardiya yarana bilər. Profilaktika üçün doza dəqiq hesablanmalı, damar daxilinə düşməmək üçün aspirasiya testi aparılmalı və dərman yavaş yeridilməlidir. LAST zamanı inyeksiya dərhal dayandırılır, 100% O2 verilir, qıcolma benzodiazepinlərlə aradan qaldırılır və 20%-li lipid emulsiya (intralipid 1,5 ml/kq bolus) tətbiq edilir."
  },
  {
    id: 18, topic: "Anesteziologiya",
    q: "Yerli anesteziyada lidokain tətbiqindən sonra AT enməsi, təngənəfəslik, sianoz, taxikardiya varsa səbəbi nədir və taktika?",
    short: "Bu, anafilaktik şokdur (çox vaxt konservantlara bağlı). Taktika: preparatı dayandır, hava yolu + 100% O2, dərhal adrenalin (0,3–0,5 mq İM), İV maye, antihistamin, kortikosteroid və salbutamol.",
    long: "Lidokaindən dərhal sonra AT enməsi, bronxospazm, sianoz və taxikardiyanın yaranması əksər hallarda lidokainin konservantlarına qarşı inkişaf edən anafilaktik şokdur. Taktika olaraq preparat dərhal dayandırılır, hava yolu açılıb 100% oksigen verilir, əsas dərman kimi 0,3–0,5 mq (1:1000) adrenalin əzələdaxili yeridilir və lazım gələrsə 5–15 dəqiqədən bir təkrarlanır. Sürətli izotonik NaCl infuziyası başlanır, H1-blokator, gecikmiş fazanın qarşısı üçün kortikosteroid, bronxospazm varsa salbutamol verilir və xəstə bifazik reaksiya riskinə görə hospitalizasiya edilir."
  },
  {
    id: 19, topic: "Anesteziologiya",
    q: "Ketamin əsasında anesteziyanın müsbət və mənfi cəhətləri hansılardır?",
    short: "Müsbət: hemodinamik stabillik, tənəffüsün qorunması, bronxodilatasiya, güclü analgeziya. Mənfi: psixomimetik reaksiyalar, kəllə/gözdaxili təzyiqin artması, hipersekresiya, taxikardiya.",
    long: "Ketaminin üstünlüklərinə simpatomimetik təsiri hesabına AT və ürək çıxışını saxlaması (şok və travmada idealdır), spontan tənəffüsü və qoruyucu refleksləri qoruması, bronxodilatasiya yaratması, güclü analgeziya verməsi və müxtəlif yollarla rahat tətbiq edilməsi aiddir. Mənfi cəhətləri isə böyüklərdə halüsinasiya və dezorientasiya (benzodiazepinlərlə azaldılır), kəllədaxili və gözdaxili təzyiqi artırması, tüpürcək/bronxial hipersekresiya (atropinlə önlənir), ürək iş yükünü yüksəltməsi və qusma riskidir."
  },
  {
    id: 20, topic: "Anesteziologiya",
    q: "Xəstədə ağız dəhlizinin travması, hematoma olan halda traxeyanın intubasiyasının hansı üsulla aparılmasına üstünlük verərdiniz?",
    short: "Üstünlük verilən üsul fiberoptik nəzarət altında nazotraxeal intubasiyadır.",
    long: "Ağız dəhlizinin travması və hematoması zamanı orotraxeal intubasiya qanaxmanı və hematomanı böyüdə, görünüşü pisləşdirərək travmanı dərinləşdirə bilər. Nazal yol ağız boşluğundan yan keçdiyi üçün oyanıq vəziyyətdə, yerli anesteziya və minimal sedasiya ilə fiberoptik bronxoskopla nazotraxeal intubasiya ən təhlükəsiz və nəzarətli üsuldur. Burun selikli qişasına vazokonstriktor tətbiq olunur və qanaxmanın olmadığı tərəf seçilir; bu üsul mümkün deyilsə təcili cərrahi hava yolu (krikotireotomiya/traxeostomiya) açılır."
  },

  // İNTENSİV TERAPİYA (21-40)
  {
    id: 21, topic: "İntensiv terapiya",
    q: "Xəstədə qusma zamanı bronxospastik sindrom inkişaf edib. Səbəbi və müalicə taktikası?",
    short: "Səbəb: aspirasiya və vagal refleksə bağlı reflektor bronxospazm. Müalicə: yan vəziyyət, aspirasiya, O2, β2-aqonist (salbutamol), ipratropium və ağır halda sistemik GKS.",
    long: "Qusma zamanı turşu tərkibli mədə möhtəviyyatının tənəffüs yollarına aspirasiyası selikli qişanı qıcıqlandırır və vagal refleksi aktivləşdirərək bronxların reflektor spazmına səbəb olur. Təcili olaraq xəstə yan vəziyyətə çevrilir, ağız-udlaq boşluğu sorulur və oksigen verilir. Bronxospazmı açmaq üçün inhalyasion salbutamol, effekt yetərsizsə ipratropium bromid, ağır hallarda isə sistemik qlükokortikoidlər (prednizolon/metilprednizolon) tətbiq edilir; aspirasiya riskinə görə antiemetik, PPI/H2-blokator və şübhə varsa antibiotik qoşulur."
  },
  {
    id: 22, topic: "İntensiv terapiya",
    q: "Stranqulyasion asfiksiyada qırtlağın sürətlə artan ödemi aşkar olursa tənəffüs yollarının keçiriciliyi necə bərpa olunmalıdır?",
    short: "Stranqulyasion asfiksiyada qırtlağın sürətlə artan ödemi zamanı tənəffüs yollarının keçiriciliyi təcili konikotomiya yolu ilə bərpa olunur.",
    long: "Qırtlaq ödemi sürətlə artdıqda endotraxeal intubasiya çox vaxt mümkün olmur və təkrar zorakı cəhdlər vaxt itkisinə və təhlükəyə səbəb olur. Həyati göstərişlə qırtlaq ödemindən aşağı səviyyədə hava yolu açan ən sürətli üsul təcili konikotomiyadır (krikotiroidotomiya); şərait və vaxt imkan verərsə alternativ olaraq təcili traxeostomiya da icra edilə bilər."
  },
  {
    id: 23, topic: "İntensiv terapiya",
    q: "Uşaqda Kvinke ödemi qeyd edilirsə tənəffüs yollarının keçiriciliyi hansı metodla bərpa olunmalıdır?",
    short: "Uşaqda Kvinke ödemi zamanı ilk növbədə erkən endotraxeal intubasiya aparılır; mümkün olmadıqda iynə konikotomiyası və ya traxeostomiya icra edilir.",
    long: "Uşaqlarda Kvinke ödemi qırtlağı sürətlə şişirsə də, ilk seçim həmişə qeyri-cərrahi üsul olan erkən endotraxeal intubasiyadır və bu, qırtlaq tam bağlanmadan icra edilməlidir. Uşaqlarda anatomik xüsusiyyətlərə görə klassik konikotomiya tövsiyə olunmadığı üçün intubasiya alınmadığı hallarda alternativ olaraq iynə konikotomiyası və ya təcrübəli mütəxəssis tərəfindən təcili traxeostomiya aparılır."
  },
  {
    id: 24, topic: "İntensiv terapiya",
    q: "Bronxial astmalı xəstədə 'lal ağciyərlər' qeyd edilirsə, astmatik statusun hansı mərhələsidir və intensiv terapiyanın ardıcıllığı necədir?",
    short: "'Lal ağciyərlər' II mərhələdir (dekompensasiya). Müalicə: O2 → nebulyasion β2-aqonist + ipratropium → sistemik GKS → (ehtiyac olarsa) aminofillin → intubasiya və İV ventilyasiya.",
    long: "'Lal ağciyərlər' diffuz ağır bronxospazm və selik tıxacları nəticəsində hava axınının kəskin azalması səbəbindən auskultasiyada xırıltıların itməsidir və bu, yaxşılaşma deyil, II mərhələnin həyati təhlükəli əlamətidir. İntensiv terapiyada ardıcıl olaraq yüksək axınlı O2 (SpO2 ≥92–94%), nebulyasiya ilə salbutamol və ipratropium bromid, erkən İV qlükokortikoidlər, ehtiyatla aminofillin, maye-elektrolit (K+) korreksiyası aparılır; effekt olmadıqda uzadılmış ekspirasiyalı mexaniki ventilyasiya üçün intubasiya edilir. Sedativlər qətiyyən qadağandır."
  },
  {
    id: 25, topic: "İntensiv terapiya",
    q: "Xəstə süni tənəffüs aparatına qoşulub, lakin döş qəfəsi ekskursiya etmirsə nə baş vermişdir və təcili hansı tədbir görülməlidir?",
    short: "Bu, gərgin (valvulyar) pnevmotoraksın göstəricisidir. Təcili iynə torakosentezi, sonra isə plevra (Bülau) drenajı aparılmalıdır.",
    long: "Mexaniki ventilyasiya fonunda plevra boşluğuna hava daxil olub çıxa bilmədikdə intraplevral təzyiq sürətlə artır, ağciyər kollabə olur, döş qəfəsi ekskursiya etmir və venoz qayıdışın azalması ilə sürətli hemodinamik kollaps yaranır. Rentgen/KT nəticəsini gözləmədən dərhal II qabırğaarası sahədə orta körpücük xətti (və ya IV–V sahədə qoltuqaltı xətt) ilə iynə torakosentezi edilir, ardınca isə Bülau plevra drenajı qoyulur."
  },
  {
    id: 26, topic: "İntensiv terapiya",
    q: "Miokard infarktı fonunda huşun pozulması, yapışqan tər, akrosianoz, taxikardiya, hipotoniya, oliquriya müşahidə edilir. Diaqnoz qoyun.",
    short: "Miokard infarktı fonunda bu əlamətlər kardiogen şok üçün xarakterikdir.",
    long: "Miokard infarktı nəticəsində sol mədəciyin nasos funksiyasının kəskin azalması kardiogen şoka gətirib çıxarır. Bu zaman beyin hipoperfuziyası huşun pozulmasına, simpatik aktivləşmə yapışqan soyuq tərə və taxikardiyaya, periferik vazokonstriksiya akrosianoza, böyrək hipoperfuziyası isə oliquriyaya səbəb olur."
  },
  {
    id: 27, topic: "İntensiv terapiya",
    q: "Dəm qazı ilə zəhərlənmiş xəstədə THS 10–12, PaO2 50 mm c.süt., SaO2 70–80%-dir. Müalicə taktikasını seçin.",
    short: "Endotraxeal intubasiya və 100% oksigenlə süni ventilyasiya, ardınca imkan varsa hiperbarik oksigenoterapiya (HBO) aparılmalıdır.",
    long: "Hipoventilyasiya (THS 10–12/dəq), ağır hipoksemiya (PaO2 50 mm c.süt.) və həyati təhlükəli desaturasiya (SaO2 70–80%) ağır dəm qazı (CO) zəhərlənməsi və respirator çatışmazlıq deməkdir. Bu xəstədə burun kateteri və ya sadə maska kifayət etmir; dərhal endotraxeal intubasiya icra edilib 100% oksigenlə mexaniki ventilyasiyaya başlanmalı və karboksihemoglobinin sürətli dissosiasiyası üçün hiperbarik oksigenoterapiya tətbiq edilməlidir."
  },
  {
    id: 28, topic: "İntensiv terapiya",
    q: "AT enməsi, taxikardiya, auskultasiyada yaş xırıltılar, dərinin solğun-avazımış və soyuq tərlə örtülməsi halında müalicə taktikası necədir?",
    short: "Bu, kardiogen şok + ağciyər ödemidir. Müalicə: oksigen → inotrop dəstək (dobutamin ± noradrenalin) → hemodinamika stabilləşdikdən sonra diuretiklər. Nitratlar qadağandır.",
    long: "Kəskin sol mədəcik çatışmazlığı fonunda yaranan kardiogen şok və ağciyər ödemi zamanı əvvəlcə təzyiq stabilləşdirilməlidir, çünki hipotoniya fonunda təkbaşına nitrat və morfin təhlükəlidir. Yüksək axınlı O2 (lazımsa CPAP/NIV və ya intubasiya) verilir, ürək atımını artırmaq üçün dobutamin, AT çox aşağıdırsa noradrenalin qoşulur; yalnız təzyiq stabilləşdikdən sonra İV furosemid tətbiq olunur və əsas səbəb (məsələn, MI reperfuziyası) müalicə edilir."
  },
  {
    id: 29, topic: "İntensiv terapiya",
    q: "Eritrositar kütlə köçürülməsi zamanı xəstədə kəskin hipotoniya və taxikardiya müşahidə olunmuşdur. Səbəbi və müalicəsi?",
    short: "Səbəb: kəskin hemotransfuzion şok (ABO uyğunsuzluğu). Müalicə: transfuziyanın dərhal dayandırılması, intensiv infuzion terapiya, GKS, vazopressorlar və diurezin təmin edilməsi.",
    long: "Uyğunsuz eritrositlərin köçürülməsi intravaskulyar hemolizə və bioloji aktiv maddələrin kütləvi ifrazına səbəb olaraq kəskin vazodilatasiya, hipotoniya və taxikardiya törədir. Dərhal transfuziya dayandırılır (venoz yol saxlanılır), sürətli kristalloid infuziyası və lazım gələrsə vazopressorlar (noradrenalin/dopamin) başlanır, İV qlükokortikoidlər və antihistaminlər yeridilir, böyrəkləri qorumaq üçün furosemidlə diurez saxlanır və qan/sidik nümunələri laboratoriyaya göndərilir."
  },
  {
    id: 30, topic: "İntensiv terapiya",
    q: "Oliqo-anuriya, qanda kreatinin, sidik cövhərinin, kaliumun artması, AT yüksəlməsi, huşun pozulması hansı xəstəliyin əlamətləridir?",
    short: "Kəskin böyrək çatışmazlığının (uremik mərhələnin) əlamətləridir.",
    long: "Bu klinik-laborator kompleks dekompensasiya olunmuş kəskin böyrək çatışmazlığına (KBÇ) uyğundur. Filtrasiyanın kəskin enməsi oliqo-anuriya, azotemiya (kreatinin və sidik cövhərinin artması), həyati təhlükəli hiperkalemiya, maye retensiyası və RAAS aktivləşməsinə bağlı arterial hipertenziya və uremik ensefalopatiya nəticəsində huşun pozulması ilə təzahür edir."
  },
  {
    id: 31, topic: "İntensiv terapiya",
    q: "Antibiotik tətbiqi fonunda kəskin taxikardiya, AT enməsi, larinqobronxospazm nəyin əlamətidir və intensiv yardım necədir?",
    short: "Anafilaktik şokun əlamətidir. Müalicə: tez oksigenasiya, adrenalin, maye terapiyası, qırtlaq ödemi varsa intubasiya, əlavə H1/H2-antihistaminlər və GKS.",
    long: "Antibiotik sonrası dərhal başlayan taxikardiya, hipotoniya və larinqobronxospazm kəskin vazodilatasiya və kapilyar sızıntı ilə gedən anafilaktik şokdur. Dərhal antibiotik dayandırılır, hava yolu qorunur (qırtlaq ödemi varsa intubasiya, yüngül halda 100% O2), əsas preparat kimi adrenalin (0,3–0,5 mq İM) yeridilir, izotonik kristalloidlər köçürülür və əlavə olaraq H1/H2-blokatorlarla kortikosteroidlər tətbiq edilir."
  },
  {
    id: 32, topic: "İntensiv terapiya",
    q: "Opioidlə zəhərlənmədə reanimasiya fonunda qan dövranı bərpa olub, huş aydınlaşmayıb və tənəffüs bərpa olmayıb. Ehtimal edilən səbəb?",
    short: "Hipoksik ensefalopatiya (beynin oksigen çatışmazlığına bağlı geri dönüşsüz zədələnməsi).",
    long: "Opioid zəhərlənməsi ağır respirator depressiya və uzunmüddətli hipoksiya yaradır. Reanimasiya nəticəsində qan dövranı bərpa olunsa da, beynin oksigen çatışmazlığına bağlı zədələnməsi (hipoksik-işemik beyin zədəsi / postresüsitasiya ensefalopatiyası) geri dönüşsüz xarakter aldığı üçün xəstə komada qalır və spontan tənəffüs bərpa olunmur."
  },
  {
    id: 33, topic: "İntensiv terapiya",
    q: "Xəstələrdə mədənin zondlanması, antasid preparatlarının istifadəsi və Sellik metodunun tətbiqi hansı məqsədlə aparılır?",
    short: "Mədə turşuluğunu azaltmaq, mədə qanaxması və stress ülserlərinin qarşısını almaq, aspirasiya riskini minimuma endirmək məqsədilə aparılır.",
    long: "Nazogastrik və ya orogastrik zondlama mədədə turşu və qazların yığılmasının, reflüks və aspirasiyanın qarşısını alır. Antasidlər (Mg/Al hidroksid, NaHCO3) mədə turşuluğunu neytrallaşdıraraq selikli qişanı qoruyur və aspirasiya pnevmoniyasının profilaktikasını təmin edir. Sellik metodu isə reanimasiya və əməliyyat xəstələrində stress ülserləri, mədə qanaxması və requrgitasiya riskini azaltmaq məqsədilə tətbiq edilir."
  },
  {
    id: 34, topic: "İntensiv terapiya",
    q: "Kəskin tənəffüs çatışmazlığında intensiv tədbirlərin ardıcıllığını göstərin.",
    short: "1. ABCD qiymətləndirmə → 2. Oksigenasiya → 3. Hava yolunun qorunması → 4. Mexaniki ventilyasiya → 5. Hemodinamik/metabolik dəstək → 6. Etioloji müalicə.",
    long: "Kəskin tənəffüs çatışmazlığında əvvəlcə ABCD prinsipi ilə qiymətləndirmə aparılır, sonra SpO2 ≥90–94% olana qədər 100% oksigen (və ya CPAP/BiPAP) verilir. Huş pozulduqda və ya hiperkapniyada endotraxeal intubasiya icra edilərək mexaniki ventilyasiyaya başlanır; paralel olaraq maye və vazopressorlarla hemodinamika stabilləşdirilir, elektrolitlər izlənir və əsas səbəbə (astma, sepsis, ödem, zəhərlənmə) uyğun spesifik müalicə aparılır."
  },
  {
    id: 35, topic: "İntensiv terapiya",
    q: "Kəskin inkişaf edən təngnəfəslik, döş qəfəsində ağrılar, boyun venalarının şişməsi, sianoz, D-dimer > 500 mkq/ml. Səbəb nədir?",
    short: "Kəskin pulmoner emboliya (PE / ağciyər arteriyasının tromboemboliyası).",
    long: "Tromboz nəticəsində ağciyər arteriyasının obstruksiyası sağ ürəyin yükünü kəskin artıraraq venoz təzyiqin yüksəlməsinə (boyun venalarının şişməsi), hipoksiyaya (sianoz və təngnəfəslik) və döş qəfəsində ağrıya səbəb olur. D-dimerin 500 mkq/ml-dən yüksək olması tromboemboliya diaqnozunu dəstəkləyən mühüm göstəricidir."
  },
  {
    id: 36, topic: "İntensiv terapiya",
    q: "Koma zamanı dəri isti, quru, Kussmaul tənəffüsü və SpO2 87% varsa nədən şübhələnmək və nə etmək lazımdır?",
    short: "Diabetik ketoasidoz (DKA). Tədbirlər: oksigenasiya, hava yolunun qorunması, İV maye terapiyası, insulin infuziyası və kalium monitorinqi.",
    long: "Ağır hiperosmolyarlıq və metabolik asidoz komaya, dehidratasiya isti və quru dəriyə, asidozun kompensasiyası isə dərin və sürətli Kussmaul tənəffüsünə səbəb olur. Təxirəsalınmaz olaraq SpO2 ≥92% olması üçün 100% O2 verilir, huş pozulduğu üçün intubasiya və mexaniki ventilyasiya aparılır, İV izotonik kristalloidlərlə (NaCl 0,9%) həcm bərpa edilir, insulin infuziyası qoşulur və kalium ilə turşu-qələvi balansı ciddi izlənilir."
  },
  {
    id: 37, topic: "İntensiv terapiya",
    q: "Mədə-bağırsaq qanaxması fonunda AT 70/38 mm c.st., Ps 125 sapvari, Hb 6 q/l, Ht 19%. Müalicə tədbirləri necə aparılmalıdır?",
    short: "1. ABC qiymətləndirmə → 2. İV kristalloidlə həcmin bərpası → 3. Eritrositar kütlə köçürülməsi → 4. Endoskopik/cərrahi hemostaz → 5. O2 və monitorinq.",
    long: "Bu mənzərə kəskin qan itkisinə bağlı ağır hipovolemik şokdur. Dərhal ABC qiymətləndirilməsi aparılır, 1–2 L kristalloid (NaCl 0,9% və ya Ringer-Laktat) infuziyası ilə AT ≥90 mmHg hədəflənərək həcm bərpa edilir, paralel olaraq eritrositar kütlə köçürülür. Eyni zamanda qanaxmanı dayandırmaq üçün təcili endoskopik hemostaz və ya cərrahi müdaxilə təşkil edilir, oksigen və ciddi monitorinq təmin olunur."
  },
  {
    id: 38, topic: "İntensiv terapiya",
    q: "Astmatik statusun 'lal ağciyərlər' (II mərhələ) mərhələsində daxil olmuş xəstənin intensiv müalicə taktikasını seçin.",
    short: "O2 → nebulyasiya ilə β2-aqonist + ipratropium → sistemik GKS → (ehtiyac varsa) aminofillin → intubasiya və mexaniki ventilyasiya.",
    long: "'Lal ağciyərlər' ağır hipoksemiya və dekompensasiya deməkdir. Müalicədə yüksək axınlı O2 (lazımsa CPAP/BiPAP) verilir, nebulyasiya ilə salbutamol və ipratropium bromid tətbiq olunur, erkən İV prednizolon/metilprednizolon başlanır, ağır hallarda monitorinq altında aminofillin əlavə edilir. Dehidratasiya və kalium səviyyəsi korreksiya olunur; effekt yoxdursa hiperinflyasiyadan qaçmaq üçün aşağı tənəffüs həcmi və uzadılmış ekspirasiya ilə mexaniki ventilyasiya aparılır."
  },
  {
    id: 39, topic: "İntensiv terapiya",
    q: "Hiperqlikemik (ketoasidemik) koma zamanı infuzion terapiyanın komponentlərini seçin.",
    short: "1. İzotonik kristalloidlər (NaCl 0,9%/Ringer) → 2. Kalium (KCl) → 3. İnsulin infuziyası İV → 4. pH < 6,9 olduqda NaHCO3 → 5. Oksigen (SpO2 < 92%).",
    long: "Diabetik ketoasidoz komasında hemodinamikanı və metabolik balansı bərpa etmək üçün ilk saatda 1–1,5 L izotonik kristalloid köçürülür. Kalium səviyyəsi 5,5 mmol/l-dən aşağı olduqda İV KCl əlavə edilir. Qlükozanı salmaq üçün 0,1 V/kq/saat İV insulin infuziyası başlanır (qlükoza endikcə 5–10%-li qlükoza ilə paralel davam etdirilir). Natrium bikarbonat yalnız pH < 6,9 kimi çox ağır asidozda verilir və hipoksiya olduqda oksigen dəstəyi təmin olunur."
  },
  {
    id: 40, topic: "İntensiv terapiya",
    q: "Üşütmə, ürəkbulanma, zəiflik, sidik ifrazının azalması, kalium 7,4 mmol/l, Hb 10 q/dl, kreatinin 700 mkmol/l. Müalicə taktikanız?",
    short: "1. Hiperkalemiyanın təcili korreksiyası (Ca qlükonat, insulin+qlükoza, NaHCO3, β2-aqonist, furosemid) → 2. Həcm stabilliyi → 3. Hemodializ → 4. Monitorinq.",
    long: "Kaliumun 7,4 mmol/l olması həyati təhlükəli hiperkalemiyadır və kəskin böyrək çatışmazlığı ilə müşayiət olunur. Dərhal miokard membranını sabitləşdirmək üçün İV kalsium qlükonat (3–5 dəqiqəyə təsir edir), kaliumu hüceyrəyə keçirmək üçün insulin + qlükoza, asidoz varsa NaHCO3, əlavə olaraq β2-aqonist nebulyasiyası və sidik ifrazı varsa furosemid tətbiq edilir. Oliqouriya, ağır azotemiya və yüksək kalium səbəbindən xəstəyə hemodializ göstərişdir."
  },

  // REANİMATOLOGİYA (41-50)
  {
    id: 41, topic: "Reanimatologiya",
    q: "Venaların kateterizasiyasının məqsədləri, ən çox istifadə olunan venalar və təhlükəsizlik prinsipləri?",
    short: "Məqsəd: maye/dərman tətbiqi, CVP monitorinqi, dializ, qan analizi. Venalar: v. jugularis interna, v. subclavia, v. femoralis, periferik venalar. Təhlükəsizlik: steril texnika, USM, rentgen.",
    long: "Venaların kateterizasiyası şoklarda həcm bərpası, inotrop/vazopressorların yeridilməsi, mərkəzi venoz təzyiqin (CVP) ölçülməsi, hemodializ və tez-tez qan nümunəsi götürülməsi üçün aparılır. CVP üçün ən ideal yol v. jugularis interna, uzunmüddətli və aşağı infeksiya riskli yol v. subclavia, təcili hallarda isə yüksək tromboz/infeksiya riskli v. femoralis istifadə olunur. Prosedur steril şəraitdə, ağırlaşmaları azaltmaq üçün USM yönləndirməsi altında aparılır və kateterin yeri ilə pnevmotoraks riski rentgenlə yoxlanır."
  },
  {
    id: 42, topic: "Reanimatologiya",
    q: "Klinik ölümün diaqnostikası hansı meyarlara əsaslanır?",
    short: "Klinik ölüm: huşsuzluq, spontan tənəffüsün və qan dövranının olmaması (puls və AT yoxdur), pupillaların genişlənib işığa reaksiya verməməsi.",
    long: "Klinik ölüm qan dövranı və tənəffüsün dayandığı, lakin beyin zədələnməsinin hələ geri dönə bildiyi vəziyyətdir. Diaqnoz laborator test gözləmədən birbaşa klinik meyarlara əsasən qoyulur: xəstə hərəkətsiz və huşsuzdur, spontan tənəffüs və döş qəfəsi hərəkəti yoxdur, yuxu və mil arteriyalarında puls və AT təyin edilmir, pupillalar genişlənib işığa reaksiya vermir. EKQ-də asistol və kapnometriyada EtCO2-nin minimal olması bu diaqnozu dəstəkləyir."
  },
  {
    id: 43, topic: "Reanimatologiya",
    q: "Ürək-ağciyər reanimasiyasında tətbiq edilən əsas preparatlar hansılardır?",
    short: "Adrenalin, amiodaron/lidokain, NaHCO3, kalsium qlükonat, insulin+qlükoza/β2-aqonist və noradrenalin/dopamin.",
    long: "Standart CPR zamanı asistol, PEA və VF/VT-də koronar və serebral perfuziyanı artırmaq üçün hər 3–5 dəqiqədən bir 1 mq İV/İO adrenalin yeridilir. Rezistent VF/VT zamanı antiaritmik olaraq amiodaron (300 mq, sonra 150 mq İV bolus) və ya lidokain tətbiq olunur. Uzunmüddətli CPR və ağır asidozda (pH < 7,1) NaHCO3, hiperkalemiya/hipokalsemiyada kalsium qlükonat və insulin + qlükoza, post-CPR hipotoniyada isə noradrenalin və ya dopamin istifadə edilir."
  },
  {
    id: 44, topic: "Reanimatologiya",
    q: "Ürək masajının ağırlaşmaları hansılardır?",
    short: "Skelet: qabırğa/döş sümüyü sınığı, pnevmotoraks. Daxili orqan: ürək kontuziyası, qaraciyər/dalaq travması. Hemodinamik/nevroloji: aritmiya, mədə distensiyası, hipoksik ensefalopatiya.",
    long: "Ürək masajı həyat qurtarıcı olsa da, qabırğa və döş sümüyü sınıqları, pnevmotoraks və hemotoraks kimi toraks ağırlaşmalarına səbəb ola bilər. Həmçinin uzun və güclü kompressiyalar ürək kontuziyası, qaraciyər, dalaq və mədə travmaları, nadir hallarda isə aorta diseksiyası törədə bilər. Reanimasiya sonrası dövrdə mədə distensiyası, reperfuziya aritmiyaları və hipoksik ensefalopatiya müşahidə oluna bilər."
  },
  {
    id: 45, topic: "Reanimatologiya",
    q: "Defibrilyasiya zamanı buraxılan əsas səhvlər hansılardır?",
    short: "Elektrodların səhv yerləşdirilməsi və zəif yapışması, yanlış enerji seçimi, 'All clear' əmrinə əməl etməmək, asistol/PEA-da şok vermək və CPR koordinasiyasının pozulması.",
    long: "Defibrilyasiya zamanı texniki səhvlərə elektrodların yanlış mövqedə qoyulması, dərinin nəm və ya tüklü olması səbəbindən zəif kontakt və yanlış enerji seçimi (bifazik 120–200 J, monofazik 360 J) aiddir. Təhlükəsizlik səhvi kimi 'All clear!' əmrinə əməl edilməməsi personalın elektrik zərbəsi almasına yol aça bilər. Protokol səhvləri isə ritmi yoxlamadan asistol/PEA-da şok vermək və CPR ilə defibrilyasiya arasında gecikmə yaratmaqdır."
  },
  {
    id: 46, topic: "Reanimatologiya",
    q: "Kardioversiyanın göstərişləri və aparılma metodu necədir?",
    short: "Göstəriş: hemodinamik instabil SVT, AF, atrial flutter, pulslu VT. Metod: sinxronizə şok (monofazik 200–360 J, bifazik 100–200 J), sedasiya+analgeziya, EKQ və SpO2 monitorinqi.",
    long: "Kardioversiya hemodinamik cəhətdən instabil supraventrikulyar taxikardiyalar, səyrici aritmiya, atrial flutter və pulslu mədəcik taxikardiyasında təcili olaraq, dərmana cavab verməyən simptomatik aritmiyalarda isə planlı şəkildə aparılır (asistol və PEA-da göstəriş deyil). Prosedur R dişciyi ilə sinxronizə edilmiş elektrik şoku ilə, anterior-posterior və ya anterior-lateral elektrod yerləşdirilməsi ilə, huşlu xəstədə sedasiya və analgeziya altında, EKQ və SpO2 monitorinqi ilə icra edilir."
  },
  {
    id: 47, topic: "Reanimatologiya",
    q: "Monitorda EKQ müşahidə apararkən qəflətən düz xəttin qeyd olunması zamanı reanimatoloqun taktikası?",
    short: "1. Monitor və elektrodları yoxla → 2. Pulsu yoxla → 3. Asistol təsdiqlənirsə dərhal CPR (30:2) → 4. Adrenalin 1 mq hər 3–5 dəq → 5. Hava yolu/O2 → 6. H və T səbəblərini aradan qaldır.",
    long: "EKQ-də düz xətt (asistol) görüldükdə əvvəlcə elektrodların və kabellərin kontaktı yoxlanaraq texniki səhv istisna edilir və xəstənin yuxu/bud arteriyasında pulsu yoxlanır. Həqiqi asistol təsdiqlənərsə dərhal CPR (30:2, 100–120/dəq, 5–6 sm dərinlik) başlanır, hər 3–5 dəqiqədən bir 1 mq İV/İO adrenalin verilir, hava yolu və oksigenasiya təmin olunur və geri dönə bilən H/T səbəbləri (hipoksiya, hipovolemiya, asidoz, kalium pozğunluğu, hipotermiya, tromboz, tamponad, toksin, gərgin pnevmotoraks) araşdırılır."
  },
  {
    id: 48, topic: "Reanimatologiya",
    q: "Miokard infarktı diaqnozu ilə müalicə alan xəstədə mədəciklərin fibrilyasiyası baş vermişdir. Reanimasiya alqoritmi?",
    short: "CPR başla (30:2) → təcili defibrilyasiya (bifazik 120–200 J, monofazik 360 J) → 2 dəq CPR → təkrar ritm yoxlanışı → adrenalin (1 mq) → rezistent VF-də amiodaron (300/150 mq) → H/T səbəbləri.",
    long: "Mədəcik fibrilyasiyası (VF) effektiv nasos fəaliyyəti olmadığı üçün dərhal defibrilyasiya tələb edən vəziyyətdir. Huşsuz və pulssuz xəstədə 30:2 nisbətində CPR başlanır, sinxronizasiyasız şok (bifazik 120–200 J və ya monofazik 360 J) verilir və dərhal 2 dəqiqə CPR davam etdirilir. Hər 3–5 dəqiqədən bir 1 mq adrenalin yeridilir, rezistent VF zamanı 300 mq (ardından 150 mq) amiodaron bolus verilir, hava yolu təmin edilir və H/T səbəbləri ilə yanaşı koronar reperfuziya (PCI/tromboliz) planlanır."
  },
  {
    id: 49, topic: "Reanimatologiya",
    q: "Uşaqlarda ürək-ağciyər reanimasiyasının xüsusiyyətləri hansılardır?",
    short: "Əsas səbəb hipoksiya → əvvəl nəfəs. Nisbət: 1 xilasedici 30:2, 2 xilasedici 15:2 (<8 yaş). Dərinlik: döş qəfəsinin 1/3-i. Şok: bifazik 2–4 J/kq. Adrenalin 0,01 mq/kq, amiodaron 5 mq/kq.",
    long: "Böyüklərdən fərqli olaraq uşaqlarda ürək dayanmasının əsas səbəbi tənəffüs çatışmazlığı və hipoksiyadır, buna görə reanimasiya nəfəs dəstəyindən başlanır. Kompressiya/nəfəs nisbəti 8 yaşdan kiçiklərdə iki xilasedici ilə 15:2, bir xilasedici ilə 30:2 təşkil edir. Döş qəfəsi ön-arxa ölçüsünün 1/3-i qədər sıxılır, tezlik 100–120/dəq saxlanır. Defibrilyasiya enerjisi çəkiyə görə (bifazik 2–4 J/kq, monofazik 4 J/kq), adrenalin 0,01 mq/kq və amiodaron 5 mq/kq hesablanır."
  },
  {
    id: 50, topic: "Reanimatologiya",
    q: "Klinik ölümün bioloji ölümə keçməsinin meyarları hansılardır?",
    short: "Neyroloji (pupillalar işığa reaksiya vermir, reflekslər itir), dəri/cisim (livor mortis, rigor mortis, algor mortis), metabolik (hiperkalemiya, laktat artımı, asidoz) və hemodinamikanın bərpa olunmaması.",
    long: "Klinik ölümdən fərqli olaraq bioloji ölüm toxumaların geri dönməz nekrozudur və reanimasiya ilə bərpa olunmur. Onun əsas meyarlarına bütün beyin reflekslərinin tam itməsi və genişlənmiş tərpənməz pupillalar, meyit ləkələrinin (livor mortis), əzələ sərtliyinin (rigor mortis) və bədən soyumasının (algor mortis) yaranması, dərin asidoz, hiperkalemiya, laktat artımı və aparılan tədbirlərə baxmayaraq qan dövranının bərpa edilməməsi daxildir."
  }
];

const STORE_KEY = "reanimasiya_flashcards_50_antiloop_v1";
const THEME_KEY = "reanimasiya_theme_v1";
let progress = JSON.parse(localStorage.getItem(STORE_KEY) || "{}");
let reviewCounter = Number(localStorage.getItem(STORE_KEY + "_counter") || "0");
let recentHistory = JSON.parse(localStorage.getItem(STORE_KEY + "_recent") || "[]");
let sessionReviewed = 0;
let queue = [];
let pos = 0;
let flipped = false;
let currentId = null;

const $ = s => document.querySelector(s);
const topicSel = $("#topicSel"), search = $("#search"), dueOnly = $("#dueOnly");
const card = $("#card"), empty = $("#empty"), studyArea = $("#studyArea");
const rateBtns = [...document.querySelectorAll(".rate")];

function esc(s){return String(s??"").replace(/[&<>"']/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;"}[m]));}
function toast(msg){const t=$("#toast");t.textContent=msg;t.classList.add("show");setTimeout(()=>t.classList.remove("show"),1800);}
function save(){
  localStorage.setItem(STORE_KEY, JSON.stringify(progress));
  localStorage.setItem(STORE_KEY + "_counter", String(reviewCounter));
  localStorage.setItem(STORE_KEY + "_recent", JSON.stringify(recentHistory.slice(-12)));
}
function pFor(id){
  return progress[id] || {reps:0, intervalQ:0, nextAt:0, lastGrade:null, lapses:0, streak:0, loopBoost:0};
}
function isDue(c){
  const p = pFor(c.id);
  return p.reps > 0 && Number(p.nextAt || 0) <= reviewCounter;
}
function topicList(){return [...new Set(CARDS.map(c=>c.topic))];}
function filtered(){
  const t = topicSel.value, q = search.value.trim().toLocaleLowerCase("az");
  return CARDS.filter(c=>{
    if(t && c.topic !== t) return false;
    if(dueOnly.checked && !isDue(c)) return false;
    if(q && !(c.q+" "+c.short+" "+c.long+" "+c.topic).toLocaleLowerCase("az").includes(q)) return false;
    return true;
  });
}

function computeInterval(g, cardId){
  const poolSize = Math.max(1, queue.length);
  const p = pFor(cardId);
  const baseMap = {again: 2, hard: 5, good: 12, easy: 28};
  let interval = baseMap[g] || 12;

  if(poolSize <= 10){
    const scale = {again: 0.4, hard: 0.65, good: 0.9, easy: 1.4}[g];
    interval = Math.max(1, Math.round(poolSize * scale));
  }

  const seenRecently = recentHistory.slice(-6).filter(id => id === cardId).length;
  let boost = Number(p.loopBoost || 0);
  if(seenRecently >= 1){
    boost += (g === "again" ? 2 : 4);
  } else if(boost > 0 && g !== "again"){
    boost = Math.max(0, boost - 1);
  }

  if(g === "good" || g === "easy"){
    interval += Math.min(18, (p.streak || 0) * (g === "easy" ? 6 : 3));
  }

  return {interval: Math.max(1, interval + boost), boost};
}

function updateRateLabels(){
  if(!queue.length) return;
  const c = queue[pos];
  if(!c) return;
  $("#lblAgain").textContent = `${computeInterval("again", c.id).interval} sualdan sonra`;
  $("#lblHard").textContent  = `${computeInterval("hard", c.id).interval} sualdan sonra`;
  $("#lblGood").textContent  = `${computeInterval("good", c.id).interval} sualdan sonra`;
  $("#lblEasy").textContent  = `${computeInterval("easy", c.id).interval} sualdan sonra`;
}

function buildQueue(keep=false){
  const previous = currentId;
  queue = filtered();
  if(!queue.length){pos=0;currentId=null;render();renderBrowser();return;}
  if(keep && previous){
    const i = queue.findIndex(c=>c.id===previous);
    pos = i>=0 ? i : 0;
  }else{
    pos = pickNextIndex();
  }
  currentId = queue[pos]?.id ?? null;
  render();
  renderBrowser();
}
function shuffleArray(a){
  for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}
}
function pickNextIndex(excludeId=null){
  if(!queue.length) return 0;
  const cooldownSet = new Set(recentHistory.slice(-Math.min(4, Math.max(0, queue.length - 1))));
  const all = queue.map((c,i)=>({c,i,p:pFor(c.id)}));

  const dueFresh = all
    .filter(x => x.c.id!==excludeId && !cooldownSet.has(x.c.id) && x.p.reps>0 && Number(x.p.nextAt||0)<=reviewCounter)
    .sort((a,b)=>Number(a.p.nextAt||0)-Number(b.p.nextAt||0));
  if(dueFresh.length) return dueFresh[0].i;

  const unseen = all.filter(x => x.c.id!==excludeId && !x.p.reps);
  if(unseen.length) return unseen[Math.floor(Math.random()*unseen.length)].i;

  const nonRecent = all
    .filter(x => x.c.id!==excludeId && !cooldownSet.has(x.c.id))
    .sort((a,b)=>Number(a.p.nextAt||0)-Number(b.p.nextAt||0));
  if(nonRecent.length) return nonRecent[0].i;

  const fallback = all
    .filter(x => x.c.id!==excludeId)
    .sort((a,b)=>Number(a.p.nextAt||0)-Number(b.p.nextAt||0));
  return fallback.length ? fallback[0].i : 0;
}

function shuffleQueue(){shuffleArray(queue);pos=pickNextIndex();currentId=queue[pos]?.id??null;render();toast("Kartlar qarışdırıldı");}
function setFlipped(v){
  flipped=v; card.classList.toggle("flipped",flipped);
  rateBtns.forEach(b=>b.disabled=!flipped);
}
function render(){
  updateStats();
  if(!queue.length){studyArea.style.display="none";empty.style.display="block";return;}
  studyArea.style.display="grid";empty.style.display="none";
  if(pos>=queue.length)pos=0;if(pos<0)pos=queue.length-1;
  const c=queue[pos];
  $("#topicBadge").textContent=$("#topicBadge2").textContent=c.topic;
  $("#cardIndex").textContent=$("#cardIndex2").textContent=`${pos+1} / ${queue.length} · #${c.id}`;
  $("#question").textContent=c.q;
  $("#shortAnswer").textContent=c.short;
  $("#longAnswer").textContent=c.long;
  updateRateLabels();

  const p=pFor(c.id);
  let txt="Yeni kart. Cavabı açdıqdan sonra özünü qiymətləndir.";
  if(p.reps>0){
    const remain=Math.max(0,Number(p.nextAt||0)-reviewCounter);
    const boostNote = p.loopBoost > 0 ? ` · anti-loop +${p.loopBoost}` : "";
    txt=`Təkrar: ${p.reps}× · son interval: ${p.intervalQ||0} sual${boostNote} · ${remain===0?"növbəsi çatıb":remain+" sualdan sonra"}`;
  }
  $("#scheduleInfo").textContent=txt;
  setFlipped(false);
}
function updateStats(){
  const t=topicSel.value, q=search.value.trim().toLocaleLowerCase("az");
  const f = CARDS.filter(c=>{
    if(t&&c.topic!==t)return false;
    if(q&&!(c.q+" "+c.short+" "+c.long+" "+c.topic).toLocaleLowerCase("az").includes(q))return false;
    return true;
  });
  const due=f.filter(isDue).length;
  const learned=f.filter(c=>pFor(c.id).reps>=1 && ["good","easy"].includes(pFor(c.id).lastGrade)).length;
  const hard=f.filter(c=>["again","hard"].includes(pFor(c.id).lastGrade)).length;
  const mastery=f.length?Math.round(100*learned/f.length):0;
  $("#totalStat").textContent=f.length;
  $("#dueStat").textContent=due;
  $("#learnedStat").textContent=learned;
  $("#againStat").textContent=hard;
  $("#sessionStat").textContent=sessionReviewed;
  $("#masteryStat").textContent=mastery+"%";
  $("#progress").style.width=mastery+"%";
}
function grade(g){
  if(!queue.length||!flipped)return;
  const c=queue[pos];
  const p={...pFor(c.id)};
  const {interval, boost} = computeInterval(g, c.id);

  reviewCounter += 1;
  recentHistory.push(c.id);
  if(recentHistory.length > 15) recentHistory.shift();

  p.reps=(p.reps||0)+1;
  p.intervalQ=interval;
  p.nextAt=reviewCounter+interval;
  p.lastGrade=g;
  p.loopBoost=boost;
  if(g==="again"){
    p.lapses=(p.lapses||0)+1;
    p.streak=0;
  } else if(g==="good" || g==="easy"){
    p.streak=(p.streak||0)+1;
  } else {
    p.streak=0;
  }

  progress[c.id]=p;
  save();
  sessionReviewed++;

  const label = {again:"Çox pis", hard:"Pis", good:"Yaxşı", easy:"Çox yaxşı"}[g];
  toast(`${label}: ${interval} sualdan sonra təkrar gələcək`);

  pos=pickNextIndex(c.id);
  currentId=queue[pos]?.id ?? null;
  render();
  renderBrowser();
}
function next(){if(queue.length){pos=(pos+1)%queue.length;currentId=queue[pos].id;render();}}
function prev(){if(queue.length){pos=(pos-1+queue.length)%queue.length;currentId=queue[pos].id;render();}}
function renderBrowser(){
  const list=filtered();
  $("#browserBody").innerHTML=list.map(c=>{
    const p=pFor(c.id);
    return `<div class="row" data-id="${c.id}">
      <div>#${c.id}</div>
      <div>${esc(c.q)}<div class="muted">${esc(c.topic)}</div></div>
      <div class="hide-mobile">${esc(c.short)}</div>
      <div class="muted hide-mobile">${p.reps?`təkrar ${p.reps}×`:"yeni"}</div>
    </div>`;
  }).join("");
  [...document.querySelectorAll(".row")].forEach(r=>r.onclick=()=>{
    const id=+r.dataset.id;
    const idx=queue.findIndex(c=>c.id===id);
    if(idx>=0){pos=idx;currentId=queue[pos].id;render();window.scrollTo({top:0,behavior:"smooth"});}
  });
}
function resetProgress(){
  if(confirm("Bütün flashkart proqresini sıfırlamaq istəyirsən?")){
    progress={};reviewCounter=0;recentHistory=[];sessionReviewed=0;save();buildQueue();toast("Proqres sıfırlandı");
  }
}

topicSel.innerHTML += topicList().map(t=>`<option>${esc(t)}</option>`).join("");
topicSel.onchange=()=>buildQueue();
search.oninput=()=>buildQueue();
dueOnly.onchange=()=>buildQueue();
$("#newSession").onclick=()=>{buildQueue();shuffleArray(queue);pos=pickNextIndex();currentId=queue[pos]?.id??null;sessionReviewed=0;render();toast("Yeni sessiya başladı");};
$("#shuffleBtn").onclick=shuffleQueue;
$("#resetBtn").onclick=resetProgress;
$("#prevBtn").onclick=prev;$("#nextBtn").onclick=next;
card.onclick=()=>setFlipped(!flipped);
rateBtns.forEach(b=>b.onclick=e=>{e.stopPropagation();grade(b.dataset.grade)});
$("#browseBtn").onclick=()=>{
  $("#browser").classList.toggle("open");
  $("#browseBtn").textContent=$("#browser").classList.contains("open")?"Siyahını gizlət":"Siyahını göstər";
};
$("#themeBtn").onclick=()=>{
  const cur=document.documentElement.dataset.theme==="dark"?"light":"dark";
  document.documentElement.dataset.theme=cur;localStorage.setItem(THEME_KEY,cur);
};
document.documentElement.dataset.theme=localStorage.getItem(THEME_KEY)||"light";

document.addEventListener("keydown",e=>{
  if(["INPUT","SELECT","TEXTAREA"].includes(document.activeElement.tagName))return;
  if(e.code==="Space"){e.preventDefault();setFlipped(!flipped)}
  else if(e.key==="ArrowRight")next();
  else if(e.key==="ArrowLeft")prev();
  else if(flipped && ["1","2","3","4"].includes(e.key)){
    grade({1:"again",2:"hard",3:"good",4:"easy"}[e.key]);
  }
});

buildQueue();
</script>
</body>
</html>
