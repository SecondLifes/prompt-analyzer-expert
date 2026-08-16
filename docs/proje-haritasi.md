# Proje Haritası — Prompt Analyzer Expert Spec-Kit

> Bu dosya, kitin altındaki her dosya/klasörün **ne işe yaradığını** açıklar. Bu kit `rad-template-builder`'ın `blank-scaffold`'undan üretildi, ama diğer stack-kitlerinden (örn. `batch-script-expert`) farklı bir domain'i var: kod yazmayı değil, **prompt/kural/skill denetimini** öğretiyor — beş-mercek metodolojisi (Prompt Engineer & Analyst, Repo Auditor, DevOps/Config Engineer, Systems Forensics Analyst, Context Engineer).
>
> **Güncel kalması nasıl sağlanıyor:** `.agents/rules/`, `.agents/commands/` veya `.agents/skills/` altına bir şey eklenip/çıkarılınca bu dosya aynı turda elle güncellenmelidir (bkz. `.agents/rules/sync-workflow.md`). `tools/generate-ai-configs.ps1` her çalıştığında eksik anlatılan dosyaları uyarı olarak yazdırır.

## Bu kit nedir, ne değildir

**Nedir:** Bir prompt/kural/skill **denetim ve tasarım metodolojisi** spec-kit'i — herhangi bir AI aracına, beş uzmanlık merceğini aynı anda üstlenip bir prompt/sistem/skill'i analiz etmeyi, bulgu sınıflandırmayı ve (onay alınırsa) revize etmeyi öğretir. `.claude/skills/rad-prompt-studio/`'nun (workspace'in kendi iç aracı) taşınabilir, bağımsız dağıtılabilir versiyonudur.

**Ne değildir:**
- Kod üreten bir kit değil — çıktısı analiz raporları ve (onaylanırsa) revize edilmiş prompt/kural içeriğidir, çalıştırılabilir yazılım değil.
- Workspace'e bağımlı değil — `src/`'e ne bırakılırsa onu analiz eder, herhangi bir projeye kopyalanıp kullanılabilir.

## Mimari — tek cümlede

Kuralların, komutların ve becerilerin (skills) **gerçek içeriği sadece `.agents/` altında yaşar**; `.claude/`, `.cursor/` klasörlerindeki kural dosyaları oradan **otomatik üretilir**. Nedeni ve mekanizması: [.agents/rules/sync-workflow.md](../.agents/rules/sync-workflow.md).

Bu kite özgü ikinci bir akış var — **analiz girdi/çıktı akışı**: `src/`'e bırakılan içerik → beş-mercek kimliğiyle analiz → `src/analysis/`'e `{ai_adı}_v{numara}.md` olarak kayıt. Bkz. [.agents/rules/analysis-output.md](../.agents/rules/analysis-output.md).

---

## Kök dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `AGENTS.md` | Codex CLI, Cursor, GitHub Copilot, Gemini/Antigravity, Kiro ve (manuel olarak) Qwen/Kimi'nin okuduğu evrensel kural özeti — Identity, Skill Check, Working Directory, Proactive Quality Suggestions, `rad-prompt-studio` skill'inin tetikleyici paragrafı. |
| `README.md` / `README.tr-TR.md` | İnsan okuyucu için tanıtım — paralel doldurulmuş İngilizce/Türkçe çift, aynı "Prompt Analyzer Expert" başlığı (ayrı Türkçe başlık yok). Dosya adı nokta-ayraçlı. Rozet satırında ve footer'da `ACKNOWLEDGMENTS.md`/`.tr-TR.md`'ye link var; üç HTML-yorum resim placeholder'ı (`docs/images/overview.png`, `core-features.png`, `design-philosophy.png`) ve gerçek içerikli bir "🎯 Design & Philosophy" / "Tasarım ve Felsefe" bölümü içeriyor. |
| `settings.json` | Bu kitin kendi çalışma-zamanı ayarları — commit'lenir. Şu an sadece `versioning.current_version` (semver) tutuyor; şema `.agents/rules/kit-settings.md`'de. |
| `ACKNOWLEDGMENTS.md` / `ACKNOWLEDGMENTS.tr-TR.md` | Bu kitin dayandığı açık kaynak/ticari/referans kaynakları için "teşekkürler" sayfası — README'nin rozet satırı, indeksi ve footer'ından link verilir. Bu kitin metodolojisi özgün olduğundan Open Source/Commercial tabloları büyük ölçüde boş; asıl içerik Referanslar bölümünde (workspace'in kendi beş-mercek sistemi, Agent Skills açık standardı, `npx skills`/vercel-labs ekosistemi). |
| `LICENSE` | Apache License 2.0 — APPENDIX'teki `Copyright 2026 Emrah BAŞPINAR - Recep Eymen BAŞPINAR` `template-vars.json`'dan dolduruldu, gövde metni değiştirilmedi. |
| `CODE_OF_CONDUCT.md` | Contributor Covenant v1.4 — Türkçe çevirisi kasıtlı olarak yok. |
| `CONTRIBUTING.md` / `CONTRIBUTING.tr-TR.md` | "Contributing to Prompt Analyzer Expert" — hata bildirimi, PR süreci, teknik standartlar. |
| `SECURITY.md` / `SECURITY.tr-TR.md` | Güvenlik açığı bildirme süreci — `:white_check_mark:`/`:x:` kullanan Supported Versions tablosu. |
| `.gitignore` / `.cursorignore` | Genel (dil-agnostik) desenler — bu kitte derleme çıktısı yok, sadece IDE/secret/log gürültüsü hariç tutulur. |

## `.agents/` — Tek Kaynak

### `.agents/rules/` — 4 dosya

| Dosya | Konu |
|---|---|
| `sync-workflow.md` | Çoklu-araç senkron mimarisinin nasıl çalıştığı — önce bunu oku. |
| `kit-settings.md` | Kit kökündeki `settings.json`'ın şeması ve kullanım kuralları (versiyon bilgisi, Golden Rule 7'nin etiketleme adımı buradan okur/yazar). |
| `local-machine-registry.md` | Tek, makine geneli `.rad` hub'ı (`%ProgramData%\rad`): tek bir `settings.json` (root + kits + kisisel ayarlar birlikte), ortak kurallar/skiller/analiz hepsi workspace'in kendi `share\` klasorune canli link. Baska bir kite kendi `settings.json`'daki `references` ile ad uzerinden referans verme (yol asla hardcode edilmez), ortak kurallari canli okuma, ve kurulu kutuphane kaynagini tahmin yerine dogrudan okuma kurallari burada. |
| `analysis-output.md` | `src/` (girdi) → `src/analysis/` (çıktı) akışı, `{ai_adı}_v{numara}.md` isimlendirme kuralı, versiyonlama mantığı. |

### `.agents/commands/` — 1 dosya

| Dosya | Ne işe yarar |
|---|---|
| `review.md` | `/review` slash-komutu — `git diff`'i beş-mercek metodolojisine göre incelet: kanıt-atıflı mı, verdict şişirilmiş mi, yetkisiz revizyon var mı, çıktı adlandırması doğru mu. |

### `.agents/skills/` — 5 klasör

| Klasör | Ne işe yarar |
|---|---|
| `rad-prompt-studio/` | **Bu kitin ana skill'i.** Workspace'in `rad-prompt-studio`'sunun güncel içeriğinin birebir kopyası — ama ayrı bir "yardımcı denetim aracı" değil, kitin **öğrettiği konunun kendisi**; bu yüzden tek klasörde birleştirildi (blank-scaffold'un normalde ayrı bundle ettiği `rad-prompt-studio` kopyası burada yok — gereksiz tekrar olurdu). Not: `rad-prompt-studio`'nun Design/Analysis/Edit üç modundan bu kit yalnızca Analysis'i (ve Design'ın `prompt-patterns.md` kataloğunu) devralıyor — Edit modu (onay kapılı revizyon akışı) bilinçli olarak dışarıda bırakıldı, çünkü bu kitin çıktısı analiz raporlarıdır. `references/` **kökünde SADECE** 5 mercek dosyası var (`prompt-engineer-analyst.md`, `repo-auditor.md`, `devops-config-engineer.md`, `systems-forensics-analyst.md`, `context-engineer.md`) — `SKILL.md` Step 1 artık bunları isimle sabitlemiyor, "`references/` kökünde ne varsa hepsi bir mercektir, sayı/isim önemli değil" diyor; kökte SADECE gerçek mercekler durduğu için bu kural doğru çalışıyor. İki alt klasör hiçbir zaman mercek sayılmaz: `design/prompt-patterns.md` (Design-mode kataloğu, yüklenmez varsayılan olarak) ve `prompts/analysis-base-prompt.md` (bu kitin ürettiği **her** analiz için tek standart: on-kategorili taksonomi — OVERALL/CRITICAL/BUG/ERROR/MISSING/WARNING/ADVISORY/ADDITION/REMOVAL·MERGE/DISCARDED —, Standard Finding Format, doğrulama süreci; tek dosya/klasör analizi, beş mercek dosyasının kendisinin meta-denetimi ve çoklu-AI sonuçlarını uzlaştırma dahil hepsini kapsıyor — eskiden ayrı olan `cross-ai-review.md` ve `self-review-standard.md` bunda birleştirildi). |
| `rad-skill-finder/` | Workspace'in kendi `.claude/skills/rad-skill-finder/`'ının birebir aynası — sıfırdan yazmadan önce ilgili bir skill olup olmadığını kontrol eder. |
| `python/` | Workspace'in kendi `.claude/skills/python/`'unun birebir kopyası — AI'nin yardımcı script yazması gerektiğinde (örn. bir analiz sonucunu işleyen tek seferlik bir script) kullanılır. |
| `rad-web-scraping/` | Workspace'in kendi `.claude/skills/rad-web-scraping/`'inin birebir kopyası — bu kitin ana konusuyla doğrudan ilgili değil, blank-scaffold'un varsayılan bundle'ının bir parçası olarak geldi; kullanılmazsa zararsız. |
| `rad-code-fix/` | Workspace'in kendi `.claude/skills/rad-code-fix/`'inin birebir kopyasi (workspace'e ozgu icerik yok) — dilden ve arac zincirinden bagimsiz butun-dosya kod denetimi. Once olculebilir bir baslangic durumu alir, bulgulari kanitla raporlar, onaylanan duzeltmeleri bagimlilik DAG'inda yapraktan koke dogru uygular, mevcut koda ozellik ekler ve baskasinin yazdigi bir bulgu raporunu — her maddeyi kodun bugunku haline karsi yeniden dogrulayip artik gecerli olmayanlari ayirarak — uygular. `references/` altinda bulgu taksonomisi, guvenli probe kaliplari ve arac-zinciri kesif haritasi bulunur. |

---

## Araç-özel adaptörler

| Klasör/Dosya | Durum | Ne işe yarar |
|---|---|---|
| `.claude/CLAUDE.md` | Elle yazılır | Claude Code'un otomatik okuduğu kök talimat — Identity/Skill Check/Working Directory/Proactive Quality Suggestions burada da birebir var (AGENTS.md'ye referans değil, Claude Code AGENTS.md'yi okumuyor). |
| `.claude/settings.json` | Elle yazılır | İzin ayarları. |
| `.claude/rules/*.md`, `.claude/commands/*.md` | ⚙️ **Üretilmiş** | `.agents/rules`, `.agents/commands`'ın kopyası + her skill için `/rad-prompt-studio`, `/rad-skill-finder` vb. komut sarmalayıcıları. |
| `.cursor/rules/*.md` | ⚙️ **Üretilmiş** | `.agents/rules/`'ın Cursor formatındaki kopyası. |
| `.gemini/rules/project-rules.md` | Elle yazılır | Gemini/Antigravity için kısa özet — Identity/Skill Check/Working Directory/Proactive Quality Suggestions dahil. |
| `.github/copilot-instructions.md` | Elle yazılır | GitHub Copilot ön-prompt'u — aynı dört zorunlu bölüm dahil, artı beş-mercek metodolojisine özel "What NOT to do" listesi. |
| `.kiro/steering/*.md` (4 dosya) | Elle yazılır | `product.md` (amaç/hedef kitle), `tech.md` (Markdown "stack"ı, VERIFICATION PROTOCOL test yerine), `structure.md` (src/ → src/analysis/ akışı), `frameworks.md` (beş-mercek metodolojisinin karar ağacı). |
| `.specify/*.md` | Elle yazılır | Spec-driven şablonlar — dil-agnostik, değişmedi. |
| `.vscode/settings.json` | Elle yazılır | Genel excludes. |

## `tools/`

| Dosya | Ne işe yarar |
|---|---|
| `register.bat` | Bu kiti makine-geneli `.rad` registry'sine kaydeder — kendi kayıt mantığını taşımaz, sadece hub kökündeki symlink üzerinden workspace'in kendi `rad.ps1`'ini `-Action Register` ile çağırır. Hub kurulu değilse sadece "Hub kurulu değil." der, durur. `-Name` ile farklı ad, `-Unregister` ile kayıt silme. Kit taşınınca/yeniden klonlanınca tekrar çalıştırılmalı. |
| `generate-ai-configs.ps1` | `.agents/rules`, `.agents/commands`'ı `.claude/`, `.cursor/`'a senkronlar; her `.agents/skills/*` için `/​<skill-adı>` komut sarmalayıcısı üretir. |

## `docs/`

| Dosya | Ne işe yarar |
|---|---|
| `proje-haritasi.md` | Bu dosya. |
| `ai-ignore-strategy.md` | AI bağlam dahil etme/hariç tutma stratejisi. |
| `prompt-analyzer-expert-analysis.md` | Beş-mercek öz-denetimi (Step 11'de üretilir). |
| `Prompts/image-prompts.md` / `.tr-TR.md` | README banner'ları için 3 AI-görsel-üretim prompt'u — kendi başına yeterli, kite özgü sanat yönetimi: **"Spektrum Odası"** (karanlık optik gözlemevi; tek beyaz ışının kristal prizmada beş mor-cyan ışına ayrılması = beş mercek; robot/maskot/klavye yok). Eski paylaşılan `Prompts/system/` temel-prompt şeması emekliye ayrıldı. README'lerdeki (EN+TR) görsel etiketleri artık açık; PNG'ler üretilip `docs/images/`e inince görünürler. |

## `examples/`

Metodolojinin uygulandığı somut bir örnek: küçük bir prompt/kural dosyası + o dosyanın beş-mercek yöntemiyle üretilmiş gerçek bir analiz çıktısı — kullanıcı "bu nasıl kullanılır" sorusuna kod okumadan cevap bulabilsin diye.

## `src/`

Bu kitin **girdi alanı** — analiz edilecek prompt/kural/skill buraya bırakılır. `examples/`'dan farkı: `examples/` küratörlü, kalıcı bir referans; `src/` geçici bir çalışma alanı. Alt klasörü `src/analysis/` **çıktı** alanıdır — `{ai_adı}_v{numara}.md` formatında analiz sonuçları buraya yazılır. Bkz. `.agents/rules/analysis-output.md`.
