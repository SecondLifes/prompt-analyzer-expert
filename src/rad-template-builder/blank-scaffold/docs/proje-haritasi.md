# Proje Haritası — Blank Spec-Kit Scaffold

> Bu dosya, kitin altındaki her dosya/klasörün **ne işe yaradığını, ne olduğunu ve ne olmadığını** açıklar. Amaç: yeni birinin (insan ya da AI) kaynağı tek tek açmadan, sadece bu haritadan yönünü bulabilmesi. Bu kit, `template-builder` skill'inin yeni bir spec-kit inşa ederken kopyaladığı **boş (dil/stack-bağımsız) scaffold**'dur — belirli bir dile/stack'e özgü içerik yok, sadece mimari/mekanizma var.
>
> **Güncel kalması nasıl sağlanıyor:** `template-builder`, bu scaffold'dan bir kopya çıkarıp doldururken, `.agents/rules/`, `.agents/commands/` veya `.agents/skills/` altına bir şey eklenip/çıkarılınca bu dosyanın kopyası da aynı turda elle güncellenmelidir (bkz. `.agents/rules/sync-workflow.md`). `tools/generate-ai-configs.ps1`, her çalıştığında `.agents/` altındaki her dosyanın burada adı geçip geçmediğini kontrol edip eksik olanları **uyarı olarak** yazdırır — ama açıklamayı otomatik yazmaz, sadece unutulmadığını garanti eder.

## Bu kit nedir, ne değildir

**Nedir:** Herhangi bir dil/stack için AI asistanlarına (Claude Code, Cursor, Codex CLI, GitHub Copilot, Gemini/Antigravity, Kiro) verilecek bir **davranış/kural şablonunun boş iskeleti**dir — çoklu-araç senkron mimarisi, klasör yapısı ve mekanizmalar hazır; dile/stack'e özgü kurallar, skill'ler ve örnekler henüz doldurulmamıştır.

**Ne değildir:**
- Çalıştırılabilir bir kütüphane/framework değildir — herhangi bir gerçek projeye bağımlılığı yoktur.
- Belirli bir dile/stack'e özgü içerik içermez — bu, `template-builder`'ın mülakat sonucunda dolduracağı kısımdır.

## Mimari — tek cümlede

Kuralların, komutların ve becerilerin (skills) **gerçek içeriği sadece `.agents/` altında yaşar**; `.claude/`, `.cursor/` klasörlerindeki kural dosyaları oradan **otomatik üretilir** (elle düzenlenmez). Nedeni ve mekanizması: [.agents/rules/sync-workflow.md](../.agents/rules/sync-workflow.md).

---

## Kök dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `AGENTS.md` | Codex CLI, Cursor, GitHub Copilot, Gemini/Antigravity ve Kiro'nun **doğrudan okuduğu** evrensel kural özeti. `[FILL IN]` placeholder'larıyla dolu — template-builder mülakat sonucunda doldurur. **Elle yazılır, script'ten üretilmez.** |
| `README.md` | İnsan okuyucu için proje tanıtımı, kurulum (Quick Start), kit yapısının genel görünümü. Aynı şekilde placeholder'lı. Başlığı `{spec-kits-name}` — İngilizce, template-builder mülakatında kullanıcı ile kararlaştırılıp onaylanan tek isim (ayrı bir Türkçe başlık yok, README.tr-TR.md da aynı ismi kullanır). |
| `README.tr-TR.md` | `README.md`'nin birebir Türkçe karşılığı — aynı `[FILL IN]` yapısı, aynı bölüm sırası, aynı `{spec-kits-name}` başlığı (çevrilmez). template-builder ikisini paralel doldurur (Step 12). Dosya adı nokta-ayraçlı (`README.tr-TR.md`), alt çizgili değil — `CONTRIBUTING.tr-TR.md`/`SECURITY.tr-TR.md` ile aynı kalıp. |
| `LICENSE` | Apache License 2.0. Dosyanın sonundaki APPENDIX bölümünde `Copyright {{YEAR}} {{COPYRIGHT_HOLDER}}` token'lı — template-builder bu iki token'ı workspace kökündeki `template-vars.json`'dan okuyup gerçek değerle değiştirir (bkz. o dosyanın kendi `$comment` alanı). Apache-2.0'ın kendisi (TERMS AND CONDITIONS gövdesi) hiç değiştirilmez, sadece appendix'teki copyright satırı token'lı. |
| `CODE_OF_CONDUCT.md` | Contributor Covenant v1.4 — standart, dil-agnostik metin. **Türkçe çevirisi kasıtlı olarak yok** (referans projede de yoktu — davranış kuralları genelde tek dilde tutulur, hukuki netlik için). Sadece `[FILL IN: contact email]` doldurulur. |
| `CONTRIBUTING.md` / `CONTRIBUTING.tr-TR.md` | "Contributing to {spec-kits-name}" — hata bildirimi, PR süreci, teknik standartlara (AGENTS.md'ye referansla) işaret. README.tr-TR.md gibi paralel çift. |
| `SECURITY.md` / `SECURITY.tr-TR.md` | Güvenlik açığı bildirme süreci — Supported Versions tablosu `:white_check_mark:`/`:x:` kullanır. README.tr-TR.md gibi paralel çift. |
| `.gitignore` | Genel (dil-agnostik) git-ignore kuralları — node_modules, .venv, .env, log/temp dosyaları vb. Stack-özgü derleme çıktısı desenleri template-builder tarafından eklenir. |
| `.cursorignore` | Cursor'un indekslemeyeceği yollar — `.agents/`, `tools/` gibi önemli yollar burada asla dışlanmaz. |

## `.agents/` — Tek Kaynak (Single Source of Truth)

Bu klasör kitin **kalbi**dir. Yeni bir kural/komut/skill eklerken/düzenlerken HER ZAMAN burada çalışılır.

### `.agents/rules/` — şu an 1 dosya (boş scaffold hâli)

| Dosya | Konu |
|---|---|
| `sync-workflow.md` | **Önce bunu oku.** Bu mimarinin nasıl çalıştığı, `.agents` değişince ne yapılması gerektiği. Dil-agnostik, bu yüzden boş scaffold'da tek hayatta kalan kural dosyası budur. |

Stack'e özgü kural dosyaları (`[stack]-conventions.md`, `[framework]-patterns.md` vb.) template-builder tarafından mülakat sonucunda buraya eklenir.

### `.agents/commands/` — 1 dosya

| Dosya | Ne işe yarar |
|---|---|
| `review.md` | `/review` slash-komutunun kaynağı — git diff'i proje kurallarına göre incelet. `[FILL IN]` placeholder'larıyla genel bir iskelet — stack-özgü kontrol maddeleri template-builder tarafından doldurulur. |

### `.agents/skills/` — şu an 4 klasör (boş scaffold hâli)

Skill'ler, rules'tan farklı olarak **otomatik yüklenmez** — AI, konuyla ilgili bir istek geldiğinde ilgili `SKILL.md`'yi kendisi seçip okur (progressive disclosure). Her skill'in kendi klasöründe `SKILL.md` (giriş noktası) ve bazılarında `references/` (derin referans) bulunur — 250-350 satırı aşan tek-parça `SKILL.md` kabul edilmez, `references/*.md`'ye bölünmelidir.

Dört skill de workspace'in kendi `.claude/skills/`'inden bundle edilir; her template bunlarla doğar. `rad-skill-finder` ve `rad-prompt-engineer`'ın **taşınabilir varyantları** vardır (workspace'e özgü mutlak yol referansları kaldırılmış) — `rad-python` ve `rad-web-scraping`'in buna ihtiyacı yoktu, ikisi de hiç mutlak yol içermiyordu. Dördü de **statik kopyadır** — kaynak workspace skill'i güncellenince otomatik yansımaz, template-builder Step 11'de her biri tazelenip tazelenmediği kontrol edilir.

| Klasör | Ne işe yarar |
|---|---|
| `rad-skill-finder/` | Workspace'in kendi `.claude/skills/rad-skill-finder/`'ının taşınabilir varyantı — bu projenin kendi `.agents/skills/`'ını, `npx skills` ekosistemini, GitHub awesome-list'lerini ve web'i arar; sıfırdan yazmadan önce ilgili bir skill olup olmadığını kontrol eder. |
| `rad-python/` | Workspace'in kendi `.claude/skills/rad-python/`'unun birebir kopyası (workspace'e özgü içerik yok) — performans/test/tasarım-deseni odaklı genel Python mühendislik skill'i. Stack'in kendisi Python olmasa bile, AI iş sırasında yardımcı script yazarken (veri işleme, doğrulama, tek seferlik otomasyon) bunu kullanır. |
| `rad-prompt-engineer/` | Workspace'in kendi `.claude/skills/rad-prompt-engineer/`'ının taşınabilir varyantı — beş uzmanlık merceğini (Prompt Engineer & Analyst, Repo Auditor, DevOps/Config Engineer, Systems Forensics Analyst, Context Engineer) aynı anda üstlenip bu projenin kendi prompt/rule/skill/sync-mimarisi içeriğini denetler; eksik/kritik/hatalı/uyarı/tavsiye seviyesinde bulgu üretir. `references/five-lenses.md`'de beş merceğin kendi kendine yeten, yoğunlaştırılmış hâli bulunur — dış dosyaya bağımlılık yok. |
| `rad-web-scraping/` | Workspace'in kendi `.claude/skills/rad-web-scraping/`'inin birebir kopyası (workspace'e özgü içerik yok) — genel web scraping / yapılandırılmış veri çıkarma skill'i. Hangi kaynağı (API > gömülü JSON > DOM en son) ve hangi aracı (crawl4AI, ScrapeGraphAI, düz HTTP, Playwright) seçeceğine karar verir; `references/tool-selection.md` doğrulanmış araç kıyası, `references/discovery-and-extraction-patterns.md` keşif/çıkarma desenlerini içerir. |

Bunun dışındaki skill'ler template-builder tarafından, `rad-skill-finder` ile bulunan ve kullanıcı onayından geçen skill'lerle doldurulur.

---

## Araç-özel adaptörler

Bu klasörlerin çoğu **üretilmiş** (generated) içerik barındırır — kaynağı `.agents/`'tır, elle düzenlenmez.

| Klasör/Dosya | Durum | Ne işe yarar |
|---|---|---|
| `.claude/CLAUDE.md` | Elle yazılır | Claude Code'un otomatik okuduğu kök talimat — proje özeti + `.agents/` mimarisine yönlendirme. `[FILL IN]` placeholder'lı. |
| `.claude/settings.json` | Elle yazılır | İzin ayarları (`permissions.allow`/`ask`). |
| `.claude/rules/*.md` | ⚙️ **Üretilmiş** | `.agents/rules/`'ın birebir kopyası — Claude Code'un native olarak buradan okuduğu format. |
| `.claude/commands/review.md` | ⚙️ **Üretilmiş** | `.agents/commands/review.md`'nin kopyası — `/review` komutu. |
| `.claude/commands/<skill-adı>.md` | ⚙️ **Üretilmiş** | Her `.agents/skills/*` klasörü için otomatik üretilen ince komut sarmalayıcısı — skill'i doğal-dil eşleşmesine güvenmeden, deterministik şekilde ilk adımından başlatır. Sadece Claude Code'da var. |
| `.cursor/rules/*.md` | ⚙️ **Üretilmiş** | `.agents/rules/`'ın Cursor formatındaki kopyası. |
| `.gemini/rules/project-rules.md` | Elle yazılır | Gemini/Antigravity için `AGENTS.md`'ye benzer, Gemini'ye özel kısa özet. `[FILL IN]` placeholder'lı. |
| `.github/copilot-instructions.md` | Elle yazılır | GitHub Copilot'un workspace'e enjekte ettiği ön-prompt; `AGENTS.md`'ye referans verir, tekrar etmez. `[FILL IN]` placeholder'lı. |
| `.kiro/steering/*.md` (4 dosya: `product.md`, `tech.md`, `structure.md`, `frameworks.md`) | Elle yazılır | Kiro AI'nin "steering" (yönlendirme) dokümanları — kural değil, daha çok "proje bağlamı" niteliğinde, bu yüzden `.agents/` senkron şemasının dışında tutuluyor. `[FILL IN]` placeholder'lı. |
| `.specify/*.md` (4 şablon) | Elle yazılır | Spec-driven geliştirme şablonları (`constitution.md`, `spec-template.md`, `plan-template.md`, `tasks-template.md`) — büyük bir özellik eklerken kod yazmadan önce doldurulması önerilen, opsiyonel şablonlar. Çoğu zaten dil-agnostik; birkaçında stack-özgü `[FILL IN]` yer tutucusu var. |
| `.vscode/settings.json` | Elle yazılır | VS Code'un `files.exclude`/`search.exclude` ayarları — şu an sadece genel (OS/dependency) desenler var, stack-özgü derleme çıktıları template-builder tarafından eklenir. |

## `tools/`

| Dosya | Ne işe yarar |
|---|---|
| `generate-ai-configs.ps1` | `.agents/rules` ve `.agents/commands`'ı okuyup `.claude/rules`, `.cursor/rules`, `.claude/commands`'a kopyalayan PowerShell script. Ayrıca `.agents/skills/*` altındaki her klasör için `.claude/commands/<skill-adı>.md` adında ince bir komut sarmalayıcısı üretir — isim bir hand-authored komutla çakışırsa o skill için üretim atlanır ve uyarı basılır. `.agents/rules`, `.agents/commands` altında bir dosya eklenip/silinip/değiştirildiğinde VEYA `.agents/skills` altına bir skill eklenip/kaldırıldığında çalıştırılması **zorunludur** (bkz. `sync-workflow.md`). Dil/stack-agnostik — hiçbir değişiklik gerektirmez. |

## `docs/`

| Dosya | Ne işe yarar |
|---|---|
| `proje-haritasi.md` | Bu dosya. |
| `ai-ignore-strategy.md` | Hangi dosyaların AI bağlamından hariç tutulacağı/tutulmayacağı stratejisi (`.gitignore`, `.cursorignore`, `.vscode/settings.json` ile ilişkisi). |

## `examples/`

Şu an **boş**. Derlenebilir/örnek kaynak kodu — kural dosyalarındaki kısa kod parçacıklarının aksine, burada **tam çalışan örnekler** olması beklenir. AI, bir desenin gerçek uygulamasını görmek istediğinde buraya bakar. template-builder, mülakat sonucunda stack'e özgü örnekleri buraya ekler.

## `src/`

Bu projenin **varsayılan çalışma/çıktı kökü** — kullanıcı başka bir yer belirtmedikçe, AI'nin ürettiği gerçek teslim edilebilirler (script, modül, ne istendiyse) buraya yazılır. `examples/`'dan farkı: `examples/` küratörlü referans içerik, `src/` ise gerçek üretilen iş. Şu an sadece kendi amacını açıklayan bir `README.md` içeriyor — boş klasör git'te izlenmediği için bu dosya aynı zamanda klasörün var olmasını garanti ediyor. `AGENTS.md`'nin "Working Directory" bölümüne bakın.
