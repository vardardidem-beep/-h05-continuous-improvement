# H05 — Sürekli İyileştirme Mekanizma Haritası

**Doküman kodu:** DOC-MAP-H05-001
**Sürüm:** v001 · 2026-09-24
**Durum:** `CANDIDATE_STANDARD` · `NOT_CANONICAL` · `FOUNDER_APPROVAL_REQUIRED`
**Hazırlayan:** K04 Documentation Agent
**İçerik sahipliği:** Bu doküman yalnız bir **harita/index**'tir — aşağıdaki
dört mekanizmanın kendi kod/config dosyalarının içeriği ilgili projenin
(H00, H04, PRG&BPR) kendi sahipliğinde kalır; K04 bu turda hiçbirini
değiştirmedi, taşımadı veya kopyalamadı.
**Şablon notu:** `00_STANDARD/K04_document_templates/TEMPLATE_ROUTING.json`
içinde "çapraz-proje mekanizma haritası" için ayrı bir rota tanımlı değil
(en yakın aile: `DOC-FLOW-XCH-*` çapraz-BU akış şemaları). Bu doküman o
ailenin genel doküman-kontrol disiplinini (kod/sürüm/durum/hazırlayan/
tarih/revizyon) analoji yoluyla uygular — yeni bir resmi ISO 9001 şablon
türü icat edilmedi; Founder/K00 onayı olmadan kanonik değildir.

---

## 1. Amaç ve kapsam disiplini

Founder kararı (2026-09-24): H05-Continuous-Improvement gerçek bir birim
olarak kuruldu — "sürekli iyileştirme" kavramının, holding genelinde
dağınık dört gerçek mekanizmasını **taşımadan, kopyalamadan** tek
bulunabilir bir yerden gösteren bir index. İki eski envanter kaydı
(`H00-AI-Media-Holding/07_OPEN_DECISIONS_BACKLOG.md` ve
`20_HOLDING_WIDE_GITHUB_SKILLS_AND_TOOLS_PREINSTALLATION_AUDIT_2026-08-02.md`)
H05'i yanlışlıkla "Skill-Registry" olarak tanımlamıştı; bu doküman ve
H05'in kendi `CLAUDE.md`'si (2026-09-24, hash `44896808369401eb9dff6ce632fa8062f36dc72a746ddd9abaeec565d88888a6`)
güncel/otoriter tanımı taşır. Eski kayıtlar append-only disipliniyle
yerinde bırakıldı, düzeltilmedi.

Bu doküman:
- Dört mekanizmanın **gerçek** durumunu (kod var mı, test var mı, gerçek
  veriyle çalışıyor mu, armed mi) — yeni teşhis üretmeden, verilen gerçek
  bulguları biçimlendirerek — raporlar.
- Aralarındaki **gerçek veya potansiyel** akışı gösterir; icat edilmiş bir
  beşinci mekanizma veya varsayımsal entegrasyon eklemez.
- K04'ün kendi kapsamı dışında kalan (kod düzeltme, mimari tasarım,
  bağımsız audit görüşü, regülasyon kararı) hiçbir işi üstlenmez.

---

## 2. Dört gerçek mekanizma

### 2.1 — H02 Performance Intelligence Learning Loop

**Durum etiketi:** `ÇALIŞIYOR (veri toplama tarafı — armed) + HAZIR ama VARSAYILAN OLARAK KAPALI (öneri üretme tarafı)`

**Gerçek dosya yolu:**
`H00-AI-Media-Holding/installation/unified-agent-installation/67_h02_performance_intelligence_learning_loop/2026-08-19_RC1/60_learning_loop/learning_loop.py`
(+ kendi test dosyası: `.../80_tests/test_learning_loop.py`, 8 test
fonksiyonu — bu turda K04 tarafından yeniden çalıştırılmadı, sadece
dosyanın var olduğu ve fonksiyon isimleriyle eşleştiği doğrulandı)

**Gerçek özet (kod incelemesi, 2026-09-24):**

`learning_loop.py` 160 satır, 4 gerçek fonksiyon içerir
(`_now_iso`, `_records_with_real_evidence`, `generate_recommendations`,
`apply_learning_loop_to_record`). `generate_recommendations()` Content
Performance Record'lardan (gerçek `actual` verisi olanlardan)
`packaging_pattern_tags` + transcript `hook_type` alanlarını okur, frekans
sayar ve `DEFAULT_MIN_EVIDENCE_COUNT=5` altındaki örneklemlerde
`INSUFFICIENT_EVIDENCE` ile **fail-closed** döner (istatistiksel anlamsız
öneri üretmeyi reddeder, yumuşatmaz). Bu, ayrı bir dosya olan
`h02_performance_intelligence_hook.py` (paylaşılan, parametrik çağrı
noktası — `vertical`/`brief_source`/`write_enabled` keyword-only) üzerinden
H02N'in gerçek orkestratörüne (`daily_scan_and_produce.py`,
`45_h02n_daily_scan_and_produce/2026-07-31_RC2/10_orchestration/`) bağlıdır:
satır 2175 `import h02_performance_intelligence_hook`, satır 2200-2223
`_generate_learning_loop_recommendations(run_key)` sarmalayıcısı, satır
2439'da gerçek çalışma anında çağrılıyor.

**Önemli, doğrudan koddan doğrulanmış nüans (K04'ün kendi gözlemi, yeni
teşhis değil — dört orkestratör dosyasının hepsinde `grep` ile teyit
edildi):** çağrı noktası gerçek ve canlıdır, ama H02N/H02FIN/H02C/AKI'nin
**dördünde de** `LEARNING_LOOP_WRITE_ENABLED = False` (varsayılan) —
fonksiyon her gerçek günlük çalışmada çağrılıyor ama flag `False` olduğu
için `None` döndürüp erken çıkıyor; `learning_loop.generate_recommendations()`
gerçek prodüksiyonda bugün itibariyle **hiç tetiklenmiyor**. Bu,
`learning_loop.py`'nin kendi girdi verisini üreten ayrı flag'ten
(`PERFORMANCE_INTELLIGENCE_WRITE_ENABLED = True`, 2026-08-20 Founder GO'dan
beri armed — Content Performance Record'ların kendisi gerçekten
yazılıyor) **farklı bir flag'tir**: veri toplama tarafı çalışıyor, öneri
üretme tarafı kod-tamam+test-edilmiş+çağrı-noktasına-bağlı ama
kapalı. Bu, üç kategoriden (ÇALIŞIYOR/HAZIR-BAĞLANMAMIŞ/TASARIM-AŞAMASI)
hiçbirine tam oturmadığı için burada ayrıştırılarak açıkça yazıldı — flag'i
`True`'ya çevirmek ayrı, Founder onayı gereken bir karardır (bu doküman bu
kararı vermez).

---

### 2.2 — PRG&BPR Ders Geri-Besleme Kuyruğu (lesson-feedback)

**Durum etiketi:** `ÇALIŞIYOR (armed)`

**Gerçek dosya yolu:**
`PRG-BPR-Personal-Agent/tools/lesson_feedback/` (kendi `README.md`'si,
hash `733dcb5a94c2bd7cedbf548c7931978c979022b8c15f5c12d8d6ac46718c3d75`)

**Gerçek özet:** İki append-only JSONL dosyası — `LESSON_SUGGESTION_QUEUE.jsonl`
(her satır bir ders-önerisi: modül, başlık, gövde, kaynak oturum) ve
`LESSON_DECISIONS.jsonl` (her satır bir triaj kararı — `PROMOTED`/
`DISMISSED`/`SUPERSEDED`; `PROMOTED` bile ledger'ı otomatik değiştirmez,
gerçek ekleme `~/.claude/PRGBPR_LESSONS.md`'ye hâlâ ayrı/elle bir adımdır).
Tespit mekanik değil — kod hiçbir transkript taramaz/LLM çağırmaz, sadece
üst oturumun zaten verdiği bir yargıyı yapılandırır. Bir launchd görevi
(`com.prgbpr.loop.lesson_feedback.plist`) 2026-08-28'de Founder GO ile
armed edildi ve doğrulandı (`launchctl list`) — bekleyen öneri varsa her
gün 07:00'de tek bir Telegram hatırlatması gönderiyor, aynı bot/credential'ı
`prgbpr_self_supervisory_loop.py` ile paylaşarak (yeni bot kurulmadı).

---

### 2.3 — cmo_strategy (H04)

**Durum etiketi:** `ÇALIŞIYOR (armed, bugün — 2026-09-24 — ilk gerçek başarılı cron çalışması)`

**Gerçek dosya yolu:**
`H04-Social-Media-Operations/cmo_strategy/` (giriş noktası
`run_cmo_strategy.py`, hash `106f4e335fe5d5fe710188de2549d92dd87f81b31de5cffed139e25da752a262`;
handler dosyası `real_action_handlers.py`, hash
`361ea53c080db2641f2fb4937d6ee8b7873166cb8c02ba6adb9f7912404f0f6a`)

**Gerçek özet:** `run_cmo_strategy.py` 4 hattın (`H02_AKI`, `H02C_TUYO`,
`H03_DIDELLE`, `H04_DIVAREL`) gerçek `signal_readers/*.py`'lerini okur,
`synthesizer.synthesize()` ile gerçek `Recommendation`'lar üretir, aynı
(line, action_type) için zaten `PENDING` bir kuyruk kaydı varsa yeni satır
açmadan (dedup) `decision_queue.DEFAULT_QUEUE_PATH`'e yazar. Onay akışı:
`execution_dispatcher.dispatch_approved()` yalnız gerçek bir Founder
onayından SONRA, ayrı/bilinçli bir adımda çağrılır — günlük cron kendisi
otomatik dispatch etmez (istisna: `AUTO_RENOTIFY_ACTION_TYPES` allowlist'i,
daha önce en az bir kez gerçek insan onayı almış, asla harcama/yayın/retry
olmayan çift-güvenli bildirim tipleri için). Bugün (2026-09-24) armed cron
(`com.h04.cmo-strategy-daily.plist`) yanlış python3 binary'sinin
düzeltilmesinden sonra ilk kez gerçek/başarılı çalıştı.

**Handler sayısı:** `real_action_handlers.py`'de **7 gerçek handler
fonksiyonu** var (`handle_retry_failed_production`,
`handle_send_pending_visual_prompts`, `handle_resolve_pending_approval`,
`handle_connect_channel`, `handle_refresh_competitor_intelligence`,
`handle_research_competitors_for_niche`, `handle_open_social_accounts`),
ama `REAL_HANDLERS_BY_LINE_AND_ACTION` eşleme sözlüğünde bu 7 fonksiyon
**10 (line, action_type) kombinasyonuna** bağlanmış (bazı fonksiyonlar
birden fazla hat için yeniden kullanılıyor — ör. `handle_resolve_pending_approval`
üç hatta, `handle_refresh_competitor_intelligence` iki hatta). Görev
tanımındaki "şu an 10" ifadesi bu 10 eşleme girdisine karşılık gelir;
bu oturumda (2026-09-24) eklenenler: `RESEARCH_COMPETITORS_FOR_NICHE`/
`H03_DIDELLE`, `REFRESH_COMPETITOR_INTELLIGENCE`/`H02_AKI`+`H04_DIVAREL`,
`RESOLVE_PENDING_APPROVAL`/`H02_AKI`. Her handler yalnız TEK gerçek şey
yapar (gerçek bir Telegram bildirimi gönderir) — hiçbiri kendi başına
otomatik retry/yayın/hesap açma tetiklemez (`real_action_handlers.py`'nin
kendi docstring'i, "insan kararı gerektirir, bu handler kendisi
tetiklemez"). Ayrıca `cmo_strategy/tests/test_cmo_strategy.py`'de 18 test
fonksiyonu var (bu turda yeniden çalıştırılmadı).

---

### 2.4 — H00 Revenue, Growth & Continuous Improvement Loop

**Durum etiketi:** `TASARIM-AŞAMASI (kısmen kod var — CEO Ledger — ama henüz gerçek bir agent invocation'ı tarafından hiç kullanılmadı)`

**Gerçek dosya yolu:**
`H00-AI-Media-Holding/prgbpr_fork/K01_bpr/H00_REVENUE_GROWTH_CONTINUOUS_IMPROVEMENT_LOOP_D1_v001.md`
(hash `5672c270259911530dd8b451f2450f1eaede9dff380939e512f14b0227d37592`)

**Gerçek özet (dokümanın kendi AS-IS tablosundan, §2 ve §10-11):**
Dokümanın kendi 7 capability'sinden yalnız #1 (H02/H03 KPI'ların H00
sözleşmesinden okunması) tam **DONE**; #2 (25 bin $ hedefe göre boşluk
analizi) ve #7 (haftada ≤3 öneri kadansı) **PARTIAL** (spec var, mekanik
zorlama yok); #3 (Etsy/YouTube fırsat araştırması) Etsy tarafında
**PARTIAL→sonradan zaten armed gerçek pipeline'a bağlandığı anlaşıldı**
(§10a'daki kendi kritik düzeltmesi — ilk AS-IS araştırması yanlış H03
alt klasörüne bakmıştı), YouTube tarafı **GENUINE ZERO**; #4 (öneri+karar
kaydı) ve #5 (gerçek KPI sonucu ölçümü) aynı gün (2026-09-07) **CEO
Recommendation & Decision Ledger** ile koda döküldü (JSON Schema + boş
seed JSONL + 13/13 offline test — ama doğrudan dokümanın kendi §10d'sinde
"zero real `ai-ceo-agent` invocations have yet written a real ledger
entry" diye açıkça işaretli, yani `CODE_ADDED` ama henüz
`REAL_CALL_VERIFIED` değil); #6 (geçmiş kararlardan öğrenme) aynı ledger
okuma talimatıyla tasarlandı ama aynı sebeple henüz gerçek bir çalıştırma
görmedi. **Hiçbir scheduler/launchd bu mekanizma için armed değil**
(Founder'ın kendi "scheduler değişikliği yapma" talimatı, doğrudan
`launchctl list` ile teyitli).

---

### 2.5 — AKI haftalık üretim döngüsü: overflow-kapısı düzeltmesi (2026-10-08, pointer-only ek)

**Durum etiketi:** `DÜZELTİLDİ (kod + offline test — henüz REAL_CALL_VERIFIED değil)`

**Gerçek dosya yolu (pointer — detay burada tekrar yazılmaz, gerçek içerik kendi
dosyasında kalır):**
`H00-AI-Media-Holding/installation/unified-agent-installation/68_h02_aki_automated_production/2026-08-22_RC1/10_orchestration/aki_daily_scan_and_produce.py`

**Gerçek özet (tek satır):** AKI'nin kendi-konusunu-kendi-üreten
`DEMO_FIRST_VERDICT_CTA` şablonu artık `run_once()`'un H02N-overflow kapısını
atlıyor (önceden bu şablon de dahil her çağrı bu kapının arkasında bloke
oluyordu); aynı gün EN+TR çift dilli üretim + `cmo_strategy/signal_readers/h02_reader.py`
ve `synthesizer.py`'nin `_h02_recommendations()` fonksiyonuna dil-bazlı ayrı
sinyal kontrolü eklendi. Kanıt: `test_aki_daily_scan_and_produce.py` 147/147,
`test_aki_next_episode_scenario_drafter.py` 57/57, `cmo_strategy/tests/` 83/83
— hepsi PASS (2026-10-08, offline). **Henüz canlıda doğrulanmadı** — bir
sonraki Çarşamba 23:30 TRT koşusu ilk gerçek `REAL_CALL_VERIFIED` fırsatı
olacak; bu satır o doğrulamayı iddia etmez.

---

## 3. Mekanizmalar arası gerçek/potansiyel akış

Aşağıdaki, **yalnız yukarıdaki dört mekanizmanın kendi kodunda/dokümanında
zaten var olan** gerçek veya açıkça tasarlanmış bağlantıları listeler —
K04 tarafından icat edilmiş yeni bir beşinci mekanizma veya varsayımsal
bir köprü yoktur.

- **cmo_strategy → H07/H00 sözleşmesi (gerçek, mevcut):** `signal_readers/*.py`
  her hattın kendi gerçek H02/H02C/H03/H04 verisini okuyor; ürettiği
  `Recommendation`'lar `decision_queue.jsonl`'a yazılıyor, Founder onayından
  sonra `execution_dispatcher` gerçek Telegram/işlem tetikliyor. Bu, H00 D1
  tasarımının §4a'sındaki "öneri + Founder kararı" ledger fikriyle **aynı
  şekil** (öneri → insan kararı → kayıt) ama **ayrı, bağlanmamış bir gerçek
  mekanizma** — cmo_strategy'nin `DECISION_QUEUE.jsonl`'ı H00'ın
  `CEO_RECOMMENDATION_LEDGER.jsonl`'ından farklı bir dosya, aralarında
  hiçbir gerçek okuma/senkron kodu yok. Bu doğrudan §2.4'te işaretlenen
  aynı boşluğun bir yansıması: iki paralel "öneri+karar kaydı" şekli var,
  henüz birleştirilmedi.
- **learning_loop.py → cmo_strategy (potansiyel, bugün bağlı değil):**
  `learning_loop.py`'nin pattern-frekansı + minimum-kanıt-eşiği tasarımı
  (H00 D1'in kendi §2 satırındaki ifadesiyle "reusable design precedent,
  not reusable code, for capability 6") ileride cmo_strategy'nin
  `synthesizer.py`'sine bir "hangi geçmiş öneri/pattern gerçekten işe
  yaradı" girdisi olarak beslenebilir — ama bugün `LEARNING_LOOP_WRITE_ENABLED=False`
  olduğu için learning_loop kendi çıktısını bile üretmiyor; bu bağlantı
  şu an tamamen varsayımsal, sıfır kod bağlantısı var.
  **AÇIKÇA: bugün bağlı değil.**
- **lesson-feedback kuyruğu → hiçbiri (kasıtlı olarak izole, gerçek):**
  Bu mekanizma K0x çalışmalarından çıkan ders-niteliğindeki sapmaları
  kaydeder — H02/H04/H00'ın iş/gelir mekanizmalarından ayrı bir katmandır
  (PRG&BPR'nin kendi metodoloji kalitesini iyileştirir, holding'in
  gelir/büyüme kararlarını değil). Bu doğru/kasıtlı bir izolasyondur, bir
  boşluk değildir — H05'in kendi `CLAUDE.md`'si de dört mekanizmayı "aynı
  H05 çatısı altında index'lenmiş" olarak tanımlar, "birbirine bağlı"
  olarak değil.
- **H00 CEO Ledger → gerçek KPI kaynağı (tasarlandı, henüz canlı veri akışı
  yok):** Ledger'ın `kpi_snapshot_at_creation`/`outcome_checkpoints` alanları
  `h00_management_contract`'tan (H07'nin ürettiği gerçek KPI sözleşmesi)
  beslenecek şekilde tasarlandı — ama §2.4'te belirtildiği gibi ledger'da
  bugün 0 gerçek satır var, yani bu okuma yolu kod olarak var ama gerçek
  veriyle hiç çalıştırılmadı.

---

## 4. Sıradaki gerçek adım (K04'ün kendi önceliklendirme notu)

K04'ün kendi gözlemi — Founder onayı gerektiren bir öneri, bir karar değil:

1. **En büyük gerçek boşluk hâlâ H00 D1 tasarımının kendisi:** 2026-09-07
   tarihli tasarım, kendi ilerlemesine rağmen (CEO Ledger kodu +
   13/13 offline test) bugün itibariyle **hiç gerçek bir `ai-ceo-agent`
   çalıştırması tarafından kullanılmadı** — CODE_ADDED durumda donmuş,
   REAL_CALL_VERIFIED değil. Bu, "sürekli iyileştirme" başlığının en somut
   iddiası (geçmiş kararlardan öğrenme) olduğu için en yüksek gerçek
   önceliktir.
2. **İkinci gözlem:** `learning_loop.py`'nin `LEARNING_LOOP_WRITE_ENABLED=False`
   flag'i dört hattın hepsinde aynı — bu K04'ün önerisi değil ama Founder'a
   görünür olması gereken bir gerçek: flag'i açmak (veya açık bırakmama
   kararını resmileştirmek) ayrı, açık bir Founder kararı gerektirir; bu
   doküman o kararı vermez.
3. **Üçüncü gözlem:** cmo_strategy'nin `DECISION_QUEUE.jsonl`'ı ile H00'ın
   `CEO_RECOMMENDATION_LEDGER.jsonl`'ı aynı "öneri+karar" şeklini paylaşıyor
   ama birbirinden habersiz — Standing Lessons Ledger'ın (2026-09-07
   kaydı, "ortak mantık TEK yerde yaşamalı") ruhuna uygun bir gelecek
   K01 tasarım sorusu olabilir, ama bu K04 turunun kapsamı dışında —
   burada yalnız gözlem olarak not edildi, tasarım önerisi K01'in işidir.

---

## 5. Kaynaklar ve hash'ler (provenance)

| Kaynak dosya | SHA-256 |
|---|---|
| `learning_loop.py` | `df52eaeea6e9eb33f9783fb7c53b7d393b364fba066202ec49af3217db47ea64` |
| `test_learning_loop.py` | `54bb9525567a34eadd3b26b767a1e19fbd9ef84a4815f995707b96c163268f8a` |
| `h02_performance_intelligence_hook.py` | `d99ce5c5c89e05bda9fc12a178450e5082ee0ae174d3bef48f1e1300842632b8` |
| `tools/lesson_feedback/README.md` | `733dcb5a94c2bd7cedbf548c7931978c979022b8c15f5c12d8d6ac46718c3d75` |
| `cmo_strategy/real_action_handlers.py` | `361ea53c080db2641f2fb4937d6ee8b7873166cb8c02ba6adb9f7912404f0f6a` |
| `cmo_strategy/run_cmo_strategy.py` | `106f4e335fe5d5fe710188de2549d92dd87f81b31de5cffed139e25da752a262` |
| `H00_REVENUE_GROWTH_CONTINUOUS_IMPROVEMENT_LOOP_D1_v001.md` | `5672c270259911530dd8b451f2450f1eaede9dff380939e512f14b0227d37592` |
| `H05-Continuous-Improvement/CLAUDE.md` (2026-09-24) | `44896808369401eb9dff6ce632fa8062f36dc72a746ddd9abaeec565d88888a6` |

Hash algoritması: `sha256` (gerçek `shasum -a 256` ile, 2026-09-24
tarihinde bu doküman hazırlanırken hesaplandı). `daily_scan_and_produce.py`
(H02N), `finance_daily_scan_and_produce.py` (H02FIN), `h02c_daily_scan_and_produce.py`
(H02C), `aki_daily_scan_and_produce.py` (AKI) — `LEARNING_LOOP_WRITE_ENABLED`
flag'inin dördünde de `False` olduğu doğrudan `grep` ile teyit edildi, ayrı
hash kaydı bu turda çıkarılmadı (bu dosyalar canlı/armed orkestratörler,
K04 bu turda içerik kopyalamadı — yalnız satır numarasıyla referans verildi).

---

## 6. Revizyon geçmişi

| Sürüm | Tarih | Değişiklik | Hazırlayan |
|---|---|---|---|
| v001 | 2026-09-24 | İlk sürüm — dört gerçek mekanizmanın haritası, gerçek durum etiketleri, kaynak hash'leri | K04 |
| v001 (ek) | 2026-10-08 | Additive ek — §2.5: AKI haftalık üretim mekanizmasının overflow-kapısı düzeltmesi, pointer-only (henüz REAL_CALL_VERIFIED değil); var olan hiçbir satır değiştirilmedi | K04 |
