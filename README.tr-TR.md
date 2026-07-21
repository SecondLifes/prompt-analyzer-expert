# 🚀 Prompt Analyzer Expert AI Spec-Kit

<div align="center">

**Herhangi bir AI kodlama aracına beş-mercekli, kanıt-temelli prompt/kural/skill denetimi getirmek için kural, *skill* ve *steering*'lerden oluşan bir ekosistem.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Ready-blue?logo=github)](https://github.com/features/copilot)
[![Cursor](https://img.shields.io/badge/Cursor-Rules-purple)](https://cursor.sh)
[![Claude](https://img.shields.io/badge/Claude-Code-brown?logo=anthropic)](https://claude.ai)
[![Gemini](https://img.shields.io/badge/Gemini-Skills-orange?logo=google)](https://gemini.google.com)
[![Kiro](https://img.shields.io/badge/Kiro-Steering-teal)](https://kiro.dev)
[![Qwen](https://img.shields.io/badge/Qwen-AGENTS.md-purple)](https://chat.qwen.ai)
[![Kimi](https://img.shields.io/badge/Kimi-AGENTS.md-lightgrey)](https://kimi.moonshot.cn)

*[🇬🇧 English](README.md) · [Katkıda Bulunma](CONTRIBUTING.tr-TR.md) · [Davranış Kuralları](CODE_OF_CONDUCT.md) · [Güvenlik](SECURITY.tr-TR.md)*

![Genel Bakış](docs/images/overview.png)

</div>

## 📋 İçindekiler

- [Bu proje nedir?](#-bu-proje-nedir)
- [Neden kullanmalı?](#-neden-kullanmalı)
- [Desteklenen AI Araçları](#-desteklenen-ai-araçları)
- [AI'ya Öğretilen Ana Kurallar](#-aiya-öğretilen-ana-kurallar)
- [Kit Yapısı](#-kit-yapısı)
- [Ön Koşullar](#-ön-koşullar)
- [Hızlı Başlangıç](#-hızlı-başlangıç)
- [Örnek Prompt'lar](#-örnek-promptlar)
- [Örnek Uygulama](#-örnek-uygulama)
- [Katkıda Bulunma](#-katkıda-bulunma)

---

## 💡 Bu proje nedir?

**Prompt Analyzer Expert AI Spec-Kit**, bir kod framework'ü değil — **beş-mercekli prompt/kural/skill denetim metodolojisinin** taşınabilir, bağımsız bir kopyasıdır. Herhangi bir AI asistanına, bir prompt, kural dosyası, skill veya sistem mimarisini analiz ederken/tasarlarken/denetlerken beş uzmanlık merceğini (Prompt Engineer & Analyst, Repo Auditor, DevOps/Config Engineer, Systems Forensics Analyst, Context Engineer) aynı anda üstlenmeyi öğretir:

- ✅ **Kanıt gösterir** — dosya/satır/komut atfı olmayan bulgu, bulgu sayılmaz
- ✅ **Tutarlı sınıflandırır** — birleşik denetim için Missing/Critical/Error/Warning/Advisory; tek-prompt görevi için Critical/Important/Optional
- ✅ **"Analiz et" derken kendiliğinden yeniden yazmaz** — Analysis modu sorunları raporlar; yeniden yazma yalnızca açıkça istendiğinde olur
- ✅ **Bir düzeltmeyi, yeniden uygulamadan doğrulanmış saymaz**

> Bu kit olmadan, "bu prompt'u incele" isteği genelde belirsiz, çürütülemez geri bildirim üretir ("bu daha net olabilir") — kanıt izi yok, şiddet sıralaması yok, gerçekten bozuk bir talimatı stil tercihinden ayırt etme yolu yok.

---

## 🤔 Neden kullanmalı?

| Spec-Kit Olmadan | Spec-Kit İle |
|---|---|
| Kanıtsız "bu iyi görünüyor" | Her bulgu bir dosya/satır/komut atfı taşır |
| Tek bir AI'nin görüşü, olduğu gibi kabul edilir | Birden fazla AI'nin analizleri `analysis-base-prompt.md`'nin uzlaştırma süreciyle bir araya getirilir, anlaşmazlıklar çoğunluk oyuyla değil kanıt yeniden kontrolüyle çözülür |
| Belirsiz bulgular kendinden emin görünsün diye şişirilir | `PARTIALLY_VERIFIED`, `VERIFIED`'a şişirilmeden açıkça kalır; desteklenmeyen iddialar sessizce atılmaz, `DISCARDED`'a taşınır |
| "İncele" isteği sessizce yeniden yazmaya dönüşür | Analysis modu ile Correction/Optimization modu açıkça ayrı |
| Çalıştırmalar arası tutarsız çıktı dosya adlandırması | `src/analysis/` içinde `{yapay_zeka_adı}_v{numara}.md`, versiyonlu, asla üzerine yazılmaz |

---

## 🤖 Desteklenen AI Araçları

| Araç | Yapılandırma Dosyası | Nasıl Çalışır |
|---|---|---|
| **GitHub Copilot** | `.github/copilot-instructions.md` | Workspace/Chat'e enjekte edilen ön-prompt |
| **Cursor** | `.cursor/rules/*.md` (üretilmiş) | Bağlama göre yüklenen kurallar |
| **Claude Code** | `.claude/` (kurallar üretilmiş, skill'ler paylaşımlı) | Bağlama göre kurallar ve terminalde skill'ler |
| **Codex CLI** | `AGENTS.md` | Doğrudan okur, özel klasöre gerek yok |
| **Google Gemini / Antigravity** | `.gemini/rules/project-rules.md` | `AGENTS.md` gibi özetlenmiş kurallar |
| **Kiro AI** | `.kiro/steering/*.md` | Stack ve mimari kısıtlamaları |
| **Qwen / Kimi** | `AGENTS.md` (manuel) | Native otomatik keşif yok — yukarıdaki araçların aksine, `AGENTS.md`'yi elle göstermeniz gerekir |
| **Herhangi bir AI** | `AGENTS.md` | Evrensel kurallar (proje kökü) |
| **Yukarıdakilerin hepsi** | `.agents/skills/*/SKILL.md` | Paylaşımlı skill'ler — Agent Skills açık standardı, her araç için tek kopya |

> Kurallar ve komutların tek kaynağı `.agents/rules/` ve `.agents/commands/`'tır;
> `.claude/rules`, `.cursor/rules` ve `.claude/commands` oradan
> `tools/generate-ai-configs.ps1` ile üretilir — bkz.
> `.agents/rules/sync-workflow.md`.

---

## 🌟 AI'ya Öğretilen Ana Kurallar

![Temel Özellikler](docs/images/core-features.png)

### Kanıt, Otoriteden Önce Gelir

```
Bir iddia — bu konuşmanın önceki bir turundaki kendi sonucunuz veya başka
bir AI'nin analizi dahil — bu oturumda mevcut dosyaya karşı bizzat kontrol
edilene kadar doğrulanmamıştır.
```

### Birleşik Bulgu Sınıflandırması (birleşik sistem denetimi)

| Seviye | Anlamı |
|---|---|
| Missing | İddia edilmiş veya yapısal olarak gerekli ama gerçekte yok |
| Critical | Yanlış/güvensiz/ciddi biçimde yanıltıcı, temel bir vaadi bozuyor |
| Error | Gerçeklere aykırı içerik veya tekrarlanabilir bir hata |
| Warning | Bugün çalışıyor ama kırılgan, tutarsız veya sürüklenmeye yatkın |
| Advisory | Netlik/bakım iyileştirmesi, kusur yok |

### Analiz ≠ Yeniden Yazma

`"İncele"`, `"kontrol et"`, `"değerlendir"` veya `"analiz et"` tek başına
**Analysis modu** demektir — sorunları raporla, yeniden yazma. Yeniden
yazma yalnızca Design/Correction/Optimization/Compression/Refactoring
altında, açıkça istendiğinde olur.

Tam kurallar: `.agents/skills/rad-prompt-studio/SKILL.md` ve `references/*.md`.

---

## 📂 Kit Yapısı

```
prompt-analyzer-expert/
│
├── AGENTS.md                        # 🌐 Evrensel kurallar (Codex, Copilot, Kiro, Antigravity, Gemini)
│
├── .agents/                         # 📦 TEK KAYNAK — sadece burada düzenle
│   ├── rules/
│   │   ├── sync-workflow.md         # Bu çoklu-araç kurulumunun senkron mantığı — önce bunu oku
│   │   └── analysis-output.md       # src/ (girdi) → src/analysis/ (çıktı) akışı, {ai_adı}_v{numara}.md kuralı
│   ├── commands/
│   │   └── review.md                # Slash-komut kaynağı: /review
│   └── skills/
│       ├── rad-prompt-studio/         # ⭐ Bu kitin ana skill'i — beş-mercek metodolojisinin kendisi
│       │   ├── SKILL.md             # Giriş noktası — beş-mercek kimliği, bu kitin kullanım şekli
│       │   └── references/          # Kökte SADECE mercekler var — sayı/isim sabit değil, bkz. SKILL.md Step 1
│       │       ├── prompt-engineer-analyst.md   # Prompt tasarım/analiz/düzeltme/optimizasyon
│       │       ├── repo-auditor.md              # "Bu iddia şu an doğru mu?" — VERIFICATION PROTOCOL
│       │       ├── devops-config-engineer.md    # Senkron/üretici mimari doğruluğu
│       │       ├── systems-forensics-analyst.md # "Hangi kopya güncel / ne oldu" — salt-okunur
│       │       ├── context-engineer.md          # Runtime'da modelin bağlam penceresine ne giriyor
│       │       ├── design/                      # Alt klasörler asla mercek sayılmaz, kaç dosya olursa olsun
│       │       │   └── prompt-patterns.md        # Sadece Design-modu: isimlendirilmiş prompt yapıları (RTF, CoT, RISEN...)
│       │       └── prompts/
│       │           └── analysis-base-prompt.md  # ASIL STANDART: 10-kategorili taksonomi, bulgu formatı, süreç —
│       │                                         # tek dosya/klasör, meta-denetim ve çoklu-AI uzlaştırma dahil hepsi için
│       ├── rad-skill-finder/        # Bundle — sıfırdan yazmadan önce mevcut skill'leri arar
│       ├── rad-python/              # Bundle — AI'nin burada çalışırken yazdığı yardımcı script'ler için
│       └── rad-web-scraping/        # Bundle — web scraping / yapılandırılmış veri çıkarma
│
├── tools/
│   └── generate-ai-configs.ps1      # .claude/rules, .cursor/rules, .claude/commands'ı yeniden üretir
│
├── .claude/                         # Claude Code — CLAUDE.md, üretilmiş kurallar/komutlar
├── .github/                         # GitHub Copilot ön-prompt'u
├── .cursor/                         # Cursor — üretilmiş kurallar
├── .gemini/                         # Gemini/Antigravity özeti
├── .kiro/                           # Kiro steering dokümanları
├── .specify/                        # AI-destekli spec şablonları — docs/prompt-analyzer-expert-analysis.md'deki
│                                     # Warning bulgusuna bakın: hâlâ katmanlı uygulama koduna göre şekillenmiş, gevşek kullanın
│
├── docs/
│   ├── proje-haritasi.md            # "Her dosya ne işe yarar" haritası (insan-odaklı)
│   ├── ai-ignore-strategy.md        # AI bağlam dahil etme/hariç tutma stratejisi
│   └── prompt-analyzer-expert-analysis.md  # Bu kitin beş-mercekli öz-denetimi
│
├── examples/                        # Gerçek bir örnek: kusurlu bir prompt + gerçek beş-mercek analizi
│
└── src/                             # 🎯 Girdi alanı — analiz edilecek prompt/kural/skill'i buraya bırak
    ├── README.md
    └── analysis/                    # 🎯 Çıktı — her analiz çalıştırmasında {ai_adı}_v{numara}.md buraya düşer
        └── README.md
```

---

## 🔧 Ön Koşullar

- **Dosya erişimi olan herhangi bir AI kodlama aracı** (Claude Code, Cursor, Codex CLI, GitHub Copilot, Gemini/Antigravity, Kiro) — ya da `AGENTS.md`'nin içeriği elle gösterildiğinde Qwen/Kimi.
- **PowerShell 7+ (`pwsh`)** — `tools/generate-ai-configs.ps1`'i çalıştırmak için gerekli.
- **Node.js / `npx`** — sadece paketlenmiş `rad-skill-finder` skill'inin birincil arama yolu için gerekli. Bu kitin çekirdek metodolojisini kullanmak için şart değil; yoksa `rad-skill-finder` web-tabanlı arama adımlarına düşer.

---

## ⚡ Hızlı Başlangıç

### 1. Kiti projenin köküne kopyala

```
ProjenBu/
├── (kendi dosyaların)
├── AGENTS.md                 ← kökten kopyala
├── .agents/                  ← klasörü kopyala (tek kaynak: kurallar, komutlar, skill'ler)
├── tools/                    ← klasörü kopyala (generate-ai-configs.ps1)
├── .claude/                  ← klasörü kopyala (üretilmiş kurallar/komutlar zaten dahil)
├── .github/                  ← klasörü kopyala
├── .cursor/                  ← klasörü kopyala (üretilmiş kurallar zaten dahil)
├── .gemini/                  ← klasörü kopyala
├── .kiro/                    ← klasörü kopyala
└── .specify/                 ← klasörü kopyala (opsiyonel — yukarıdaki Kit Yapısı notuna bakın)
```

`.agents/rules/` veya `.agents/commands/` altında sonradan bir dosya
ekler/düzenlersen, proje kökünden `pwsh tools/generate-ai-configs.ps1`
komutunu yeniden çalıştırarak `.claude/rules`, `.cursor/rules` ve
`.claude/commands`'ı tazele.

### 2. `src/`'e analiz edilecek bir şey bırak

Bir prompt, bir kural dosyası veya tam bir skill klasörü.

### 3. Analizi iste

AI aracını bu projeye göster (kuralları nasıl devraldığı için yukarıdaki
Desteklenen AI Araçları'na bakın), sonra `.agents/skills/rad-prompt-studio/`'ı
üstlenip `src/`'teki içeriği analiz etmesini iste. Sonuçlar
`src/analysis/{ai_adı}_v1.md` olarak düşer.

### 4. (Opsiyonel) Birden fazla AI'da çalıştırıp uzlaştır

Aynı analizi birkaç araçta çalıştırıp sonuçları tek, kanıt-doğrulanmış bir
rapora uzlaştırmak için
`.agents/skills/rad-prompt-studio/references/prompts/analysis-base-prompt.md`'ye
bakın.

> **Ek yapılandırma gerekmez.** Projeyi aç, tercih ettiğin AI'yı kullan ve farkı gör.

---

## 💬 Örnek Prompt'lar

### Kimliği üstlenme — hepsi çalışır

Hiçbirinin kelimesi kelimesine aynı olmasına gerek yok — `.agents/skills/rad-prompt-studio/`'ın
ne yaptığına uyan herhangi bir istek, AI aracınız kendi birincil dosyasını
yükledikten sonra bunu otomatik tetikler (yukarıdaki Desteklenen AI
Araçları'na bakın).

1. Konuşmaya "rad-prompt-studio" kişiliklerine bürün.
2. Sen artık bir prompt-analyzer'sin.
3. Sen kıdemli bir prompt analizersin.
4. Şimdi bu beş rolün bakış açısıyla, `skills/rad-prompt-studio/references/`
   altındaki beş dosyayı (`prompt-engineer-analyst.md`, `repo-auditor.md`,
   `devops-config-engineer.md`, `systems-forensics-analyst.md`,
   `context-engineer.md`) incele.

Beş mercek dosyasının kendisinin meta-denetimi için, veya birden fazla
AI'nin aynı hedefi analiz ettiği sonuçları uzlaştırmak için, bkz.
`.agents/skills/rad-prompt-studio/references/prompts/analysis-base-prompt.md`
— bu kitin ürettiği her analiz için tek standart taksonomi ve format.

### Analiz çalıştırma

| Söylediğiniz | Ne olur |
|---|---|
| "Analiz yap" | `src/`'te bekleyen her şeyi analiz eder |
| "Analiz et" (`src/` boş) | Sorar: "Ne analiz etmemi istersiniz?" |
| `Analiz yap "c:\yol\prompt.md"` | O dosyayı direkt analiz eder, staging gerekmez |
| `Analiz et "c:\yol\bir-klasor\"` | O klasörü direkt analiz eder |

Tam çözümleme sırası için bkz. `.agents/rules/analysis-output.md`.

### Qwen / Kimi için (native otomatik keşif yok)

Bu araçlar `AGENTS.md`'yi kendiliğinden okumaz — proje klasörü görünür/eklenmiş
olarak, başka bir şey yapmadan önce şunu yapıştırın:

```
Bu klasörü referans alarak .agents/skills/rad-prompt-studio/ klasöründeki
SKILL.md'yi oku, sonra references/ kökünde (alt klasörler hariç) bulunan
her dosyayı oku — kaç tane olduğu önemli değil, hepsi bir uzmanlık
merceği — ve hepsini aynı anda tek bir birleşik kimlik olarak üstlen.

Bir analiz yapman istendiğinde, references/prompts/analysis-base-prompt.md
dosyasını da oku ve oradaki on-kategorili taksonomi (OVERALL/CRITICAL/BUG/
ERROR/MISSING/WARNING/ADVISORY/ADDITION/REMOVAL/MERGE/DISCARDED) ile
Standard Finding Format'ı kullanarak analiz üret.

Analiz edilecek hedef için: isteğimde açık bir dosya/klasör yolu
belirtirsem onu direkt kullan; belirtmezsem src/ içindekini analiz et;
src/ de boşsa ne analiz etmemi istediğimi sor.
```

Kendi birincil dosyasını otomatik yükleyen araçlar (Codex CLI'nin
`AGENTS.md`'si, Claude Code'un `.claude/CLAUDE.md`'si vb.) buna ihtiyaç
duymaz — sadece projeyi açmanız yeterli.

---

## 💡 Örnek Uygulama

`examples/sample-prompt.md`, kısa ve kasıtlı olarak eksik-tanımlanmış bir
destek-bileti-önceliklendirme prompt'u. `examples/sample-analysis.md`,
onun üzerine gerçek bir Analysis-modu raporu — çıktı formatı belirtilmemiş,
belirsiz bir "önceliklendir" talimatı ve güven sinyali olmayan sessiz-tahmin
yedeği, her biri somut bir düzeltme önerisiyle birlikte. RESPONSE FORMAT'ın
gerçek içeriğe uygulandığında neye benzediğini görmek için bakın.

---

![Tasarım ve Felsefe](docs/images/design-philosophy.png)

## 🚫 AI Ignore / Bağlam Kontrol Listesi

Bu proje, AI ajanlarının neyi indeksleyip bağlam olarak kullanacağını kontrol eden çok katmanlı bir strateji uygular. PR göndermeden önce:

- [ ] Temel talimat dosyaları (`AGENTS.md`, kurallar, skill'ler, örnekler) **DIŞLANMAMIŞ**
- [ ] `.vscode/settings.json` dışlamaları yeni artifact türleri için güncel
- [ ] Hiçbir sır (`*.key`, `*.pfx`, `.env`) commit edilmemiş veya referans verilmemiş

> Tam gerekçe ve bakım rehberi için [docs/ai-ignore-strategy.md](docs/ai-ignore-strategy.md)'ye bak.

---

## 🤝 Katkıda Bulunma

Pull Request'ler memnuniyetle karşılanır! Tam rehber (hata bildirimi, PR
süreci, teknik standartlar) için [CONTRIBUTING.tr-TR.md](CONTRIBUTING.tr-TR.md)'ye,
topluluk beklentileri için [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)'ye bakın.
Bunun yerine bir güvenlik açığı mı buldunuz? [SECURITY.tr-TR.md](SECURITY.tr-TR.md)'ye
bakın — bunun için herkese açık bir issue açmayın.

Kısa versiyon — metodolojiyi genişletmek istiyorsan ekle:

1. **Yeni bir mercek** → mevcut merceklerin ROLE/PRIORITIES/WORK MODES/RESPONSE FORMAT şeklini takip eden yeni bir `.agents/skills/rad-prompt-studio/references/<mercek-adı>.md`, sonra `SKILL.md`'nin Step 1 tablosunu ve Step 3'ün birleşik taksonomi eşlemesini güncelle.
2. **Yeni bir kural** → `.agents/rules/konu-adin.md`, sonra `.claude/rules/` ve `.cursor/rules/`'ı yeniden üretmek için `pwsh tools/generate-ai-configs.ps1` çalıştır — bu iki klasörü **elle düzenleme**.
3. **Yeni bir örnek** → `sample-prompt.md`/`sample-analysis.md`'nin şeklini takip eden, gerçek kusurlu bir prompt + gerçek analizi, `examples/`'a.

### Nasıl katkıda bulunulur

```bash
# Fork'la ve klonla, açıklayıcı bir branch oluştur
git checkout -b feat/bir-sey-ekle

# Commit ve Pull Request
git commit -m "feat: bir sey ekle"
git push origin feat/bir-sey-ekle
```

---

## 🗣️ Kullanabileceğiniz AI Komutları

**Bu kit'in kendisini** çalışma klasörü olarak herhangi bir desteklenen AI CLI ile açın (Claude Code, Codex, Gemini/Antigravity, Cursor) — aşağıdaki komutlar, pakete gömülü `rad-prompt-studio` skill'i ve kit'in kendi `AGENTS.md`'si üzerinden yerel çalışır:

| Siz derseniz | Ne olur |
|---|---|
| `Sistemi analiz et` | Bu kit'in kendi sistem katmanını analiz eder (`.agents/skills/`, `.agents/rules/`, `.agents/commands/`, `AGENTS.md`, `.claude/CLAUDE.md`) — `examples/`, `docs/`, `src/`, `tools/` siz istemedikçe kapsam dışıdır. Rapor kit'in kendi `analysis/result/{ai}_v{n}.md` klasörüne düşer — yerel bir çalışma dosyasıdır, bilerek gitignore'lanmıştır; uygulanan düzeltmelerin kalıcı kaydı git geçmişi + issue'lar + CHANGELOG'dur. |
| `Değerlendir` | `analysis/result/` içindeki mevcut raporları güncel içerikle karşılaştırıp not verir (`STILL_VALID`/`STALE`/`REFUTED`...), düzeltme listesini sunar ve onayınızı bekler. |
| `Düzelt: <hedef>` | Onay-kapılı düzenleme: analiz → eski raporların değerlendirmesi → açık onayınız → düzenleme. Düzenlenen dosya paylaşılan gömülü bir skill (`rad-*`) ise ve bu kit, üst AI-Spec-Kits-Maker workspace'inin içindeyse, aynı düzeltme üstteki master kopyaya da uygulanır — iki taraf hep güncel kalır. |
| `<konu> için skill var mı?` | Gömülü `rad-skill-finder` yerel → `npx skills` ekosistemi → dizinler → web sırasıyla arar; onayınız olmadan asla kurulum yapmaz. |

---

<div align="center">

Kanıt-temelli prompt mühendisliği için ❤️ ile yapıldı.

*[🇬🇧 English](README.md) · [Katkıda Bulunma](CONTRIBUTING.tr-TR.md) · [Davranış Kuralları](CODE_OF_CONDUCT.md) · [Güvenlik](SECURITY.tr-TR.md) · [Lisans](LICENSE)*

*Bu kit sana yardımcı olduysa, repoya bir ⭐ bırak!*

</div>
