# 🚀 [Proje Adı] AI Spec-Kit

<div align="center">

**[FILL IN: dil/stack] geliştirmeyi Yapay Zeka ile en üst seviyeye taşımak için kural, *skill* ve *steering*'lerden oluşan bir ekosistem.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Ready-blue?logo=github)](https://github.com/features/copilot)
[![Cursor](https://img.shields.io/badge/Cursor-Rules-purple)](https://cursor.sh)
[![Claude](https://img.shields.io/badge/Claude-Code-brown?logo=anthropic)](https://claude.ai)
[![Gemini](https://img.shields.io/badge/Gemini-Skills-orange?logo=google)](https://gemini.google.com)
[![Kiro](https://img.shields.io/badge/Kiro-Steering-teal)](https://kiro.dev)
[![Qwen](https://img.shields.io/badge/Qwen-AGENTS.md-purple)](https://chat.qwen.ai)
[![Kimi](https://img.shields.io/badge/Kimi-AGENTS.md-lightgrey)](https://kimi.moonshot.cn)

*[🇬🇧 English](README.md) · [Katkıda Bulunma](CONTRIBUTING.tr-TR.md) · [Davranış Kuralları](CODE_OF_CONDUCT.md) · [Güvenlik](SECURITY.tr-TR.md)*

</div>

## 📋 İçindekiler

- [Bu proje nedir?](#-bu-proje-nedir)
- [Neden kullanmalı?](#-neden-kullanmalı)
- [Desteklenen AI Araçları](#-desteklenen-ai-araçları)
- [AI'ya Öğretilen Ana Kurallar](#-aiya-öğretilen-ana-kurallar)
- [Desteklenen Framework'ler](#️-desteklenen-frameworkler-ve-kütüphaneler)
- [Kit Yapısı](#-kit-yapısı)
- [Ön Koşullar](#-ön-koşullar)
- [Hızlı Başlangıç](#-hızlı-başlangıç)
- [İyi Uygulama Örnekleri](#-iyi-uygulama-örnekleri)
- [Katkıda Bulunma](#-katkıda-bulunma)

---

## 💡 Bu proje nedir?

**[Proje Adı] AI Spec-Kit**, bir kod framework'ü değil — favori yapay zeka aracın için bir **davranış kuralları** setidir. Asistana [FILL IN: stack] kodunu şu niteliklerle yazmayı "öğretir":

- ✅ **Temiz** — [FILL IN: bu stack'in kaçınılması gereken #1 anti-pattern'i]
- ✅ **Güvenli** — [FILL IN: bu stack'in kaynak/bellek güvenliği pratiği]
- ✅ **Test edilebilir** — [FILL IN: test framework'ü], fake/mock'lar, gerçek altyapıdan izole
- ✅ **Mimarili** — SOLID, katmanlı/temiz mimari, Repository/Service pattern

> [FILL IN: bu kit olmadan bu stack'te kötü AI-üretimi kodun neye benzediğine dair akılda kalıcı bir cümle]

---

## 🤔 Neden kullanmalı?

| Spec-Kit Olmadan | Spec-Kit İle |
|---|---|
| AI, UI katmanında iş mantığı üretir | AI katmanları doğru izole eder |
| Temizlenmeyen kaynaklar/nesneler oluşturulur | Kaynak yönetimi altın standardı her zaman uygulanır |
| Testler gerçek veritabanına bağımlı | Interface üzerinden fake'ler, hızlı ve izole testler |
| Tutarsız isimlendirme | Her yerde tutarlı isimlendirme zorunlu kılınır |
| [FILL IN: bu stack'in #1 kod kokusu] | Kod kokuları proaktif olarak engellenir |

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

> [FILL IN: bu kitin zorunlu kıldığı her ana konvansiyon için 2-4 alt bölüm
> — örn. kaynak yönetimi, test disiplini, SOLID/mimari, isimlendirme.
> `AGENTS.md`'deki ilgili bölümleri kısa bir kod örneğiyle birlikte yansıt.]

---

## 🛠️ Desteklenen Framework'ler ve Kütüphaneler

| Framework/Kütüphane | Alan | Dahil Edilen Kurallar |
|---|---|---|
| [FILL IN] | [FILL IN] | [FILL IN] |

---

## 📂 Kit Yapısı

```
[proje-adı]-spec-kit/
│
├── AGENTS.md                        # 🌐 Evrensel kurallar (Codex, Copilot, Kiro, Antigravity, Gemini)
│
├── .agents/                         # 📦 TEK KAYNAK — sadece burada düzenle
│   ├── rules/                       # Konu-özel kurallar (konu başına bir dosya)
│   │   └── sync-workflow.md         # Bu çoklu-araç kurulumunun senkron mantığı — önce bunu oku
│   ├── commands/
│   │   └── review.md                # Slash-komut kaynağı: /review
│   └── skills/                      # Talep üzerine yüklenen skill'ler (klasör başına SKILL.md) — Claude Code,
│       │                             # Cursor, Codex CLI, Copilot ve Gemini/Antigravity tarafından native okunur
│       ├── rad-skill-finder/        # Bundle — sıfırdan yazmadan önce mevcut skill'leri arar
│       ├── rad-python/              # Bundle — AI'nin burada çalışırken yazdığı yardımcı script'ler için
│       ├── rad-prompt-engineer/     # Bundle — beş-mercek prompt/sistem denetimi
│       └── rad-web-scraping/        # Bundle — web scraping / yapılandırılmış veri çıkarma (araç seçimi, keşif önceliği)
│                                     # (stack'e özgü skill'ler burada, stack doldurulurken eklenir — bkz. Step 7/8)
│
├── tools/
│   └── generate-ai-configs.ps1      # .claude/rules, .cursor/rules, .claude/commands'ı .agents/'tan
│                                     # yeniden üretir — .agents/rules|commands altında değişiklikten sonra çalıştır
│
├── .claude/
│   ├── CLAUDE.md                    # 🧠 Claude için ana sistem prompt'u
│   ├── settings.json                # İzin ayarları
│   ├── commands/                    # ⚙️ .agents/commands'tan ÜRETİLMİŞ — elle düzenleme
│   │   └── review.md
│   └── rules/                       # ⚙️ .agents/rules'tan ÜRETİLMİŞ — elle düzenleme
│
├── .github/
│   └── copilot-instructions.md      # 🤖 GitHub Copilot ön-prompt'u (elle yazılır, AGENTS.md'ye referans verir)
│
├── .cursor/
│   └── rules/                       # ⚙️ .agents/rules'tan ÜRETİLMİŞ — elle düzenleme
│
├── .gemini/
│   └── rules/
│       └── project-rules.md         # Elle yazılan özet, AGENTS.md ile aynı rolde ama Gemini'ye özel
│
├── .kiro/
│   └── steering/
│       ├── product.md               # Ürün vizyonu
│       ├── tech.md                  # Teknoloji yığını
│       ├── structure.md             # Katman mimarisi
│       └── frameworks.md            # Framework rehberleri
│
├── .specify/                        # AI-destekli spec şablonları
│   ├── constitution.md              # Proje anayasası ve kısıtlar
│   ├── plan-template.md             # Uygulama planı şablonu
│   ├── spec-template.md             # Özellik spesifikasyonu şablonu
│   └── tasks-template.md            # Görev kırılımı şablonu
│
├── docs/
│   ├── proje-haritasi.md            # "Her dosya ne işe yarar" haritası (insan-odaklı)
│   └── ai-ignore-strategy.md        # AI bağlam dahil etme/hariç tutma stratejisi
│
└── examples/                        # Tam, derlenebilir örnek kod
                                      # (boş — stack doldurulurken buraya gerçek örnekler eklenir)
```

---

## 🔧 Ön Koşullar

- **PowerShell 7+ (`pwsh`)** — `tools/generate-ai-configs.ps1`'i çalıştırmak için gerekli.
- **Node.js / `npx`** — sadece paketlenmiş `rad-skill-finder` skill'inin
  birincil arama yolu (`npx skills find <konu>`) için gerekli. Kitin
  kendisini kullanmak için şart değil; yoksa `rad-skill-finder` web-tabanlı
  arama adımlarına düşer — bkz. `.agents/skills/rad-skill-finder/SKILL.md`.
- [FILL IN: bu stack'in kendi runtime/toolchain ön koşulları]

---

## ⚡ Hızlı Başlangıç

### 1. Kiti klonla veya indir

```bash
git clone [FILL IN: repo URL]
```

### 2. Projenin köküne kopyala

```
ProjeniZ/
├── [FILL IN: projenizin giriş noktası]
├── AGENTS.md          ← kökten kopyala
├── .agents/            ← klasörü kopyala (tek kaynak: kurallar, komutlar, skill'ler)
├── tools/               ← klasörü kopyala (generate-ai-configs.ps1)
├── .claude/            ← klasörü kopyala (üretilmiş kurallar/komutlar zaten dahil)
├── .github/             ← klasörü kopyala
├── .cursor/            ← klasörü kopyala (üretilmiş kurallar zaten dahil)
├── .gemini/             ← klasörü kopyala
├── .kiro/               ← klasörü kopyala
└── .specify/            ← klasörü kopyala (opsiyonel — spec şablonları)
```

`.agents/rules/` veya `.agents/commands/` altında sonradan bir dosya
ekler/düzenlersen, proje kökünden `pwsh tools/generate-ai-configs.ps1`
komutunu yeniden çalıştırarak `.claude/rules`, `.cursor/rules` ve
`.claude/commands`'ı tazele.

### 3. AI kuralları otomatik devralır

- **Claude Code** — `.claude/CLAUDE.md`'yi uygular, `.claude/rules/*.md`'yi (üretilmiş) ve `.agents/skills/*/SKILL.md`'yi doğrudan okur
- **Cursor** — `.cursor/rules/*.md`'yi (üretilmiş) bağlama göre otomatik okur
- **Codex CLI** — proje kökündeki `AGENTS.md`'yi, artı `.agents/skills/*/SKILL.md`'yi okur
- **GitHub Copilot** — workspace'teki `.github/copilot-instructions.md`'yi, artı `.agents/skills/*/SKILL.md`'yi okur
- **Antigravity / Gemini** — `.gemini/rules/project-rules.md`'yi, artı `.agents/skills/*/SKILL.md`'yi okur
- **Kiro** — `.kiro/steering/*.md`'yi sabit ürün bağlamı olarak okur

> **Ek yapılandırma gerekmez.** Projeyi aç, tercih ettiğin AI'yı kullan ve farkı gör.

---

## 💡 İyi Uygulama Örnekleri

> [FILL IN: bu stack'in katmanlı mimarisini, guard clause'ları ve
> fake-ile-test desenini gösteren 2-3 kısa kod örneği — `AGENTS.md`'nin
> ilgili bölümlerini yansıt.]

---

## 🚫 AI Ignore / Bağlam Kontrol Listesi

Bu proje, AI ajanlarının neyi indeksleyip bağlam olarak kullanacağını kontrol eden çok katmanlı bir strateji uygular. PR göndermeden önce:

- [ ] Yeni bir alt-projenin build çıktı klasörleri `.gitignore`'da kapsanıyor
- [ ] `.cursorignore` yeni ağır/binary yolları içeriyor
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

Kısa versiyon — favori framework'ün/kütüphanen için AI rehberi gerekiyorsa ekle:

1. **Kural** → `.agents/rules/framework-adin.md`, sonra `.claude/rules/` ve `.cursor/rules/`'ı yeniden üretmek için `pwsh tools/generate-ai-configs.ps1` çalıştır — bu iki klasörü **elle düzenleme**, bir sonraki çalıştırmada üzerine yazılır.
2. **Skill** → `.agents/skills/framework-adin/SKILL.md` (tek kopya, her desteklenen araç tarafından native okunur — üretilecek içerik yok, ama Claude Code'un eşleşen `/framework-adin` komut sarmalayıcısını da alması için sonrasında `pwsh tools/generate-ai-configs.ps1` çalıştır).
3. **Referans** → `AGENTS.md`'de (ve framework/veritabanı-özelse `.gemini/rules/project-rules.md`'de, mevcut girdilerle tutarlı şekilde) bahset.

### Nasıl katkıda bulunulur

```bash
# Fork'la ve klonla
git fork [FILL IN: repo URL]
git clone [FILL IN: fork'unun URL'i]

# Açıklayıcı bir branch oluştur
git checkout -b feat/bir-sey-ekle

# Commit ve Pull Request
git commit -m "feat: bir sey ekle"
git push origin feat/bir-sey-ekle
```

---

<div align="center">

**[FILL IN: topluluk adı]** topluluğu için ❤️ ile yapıldı.

*[🇬🇧 English](README.md) · [Katkıda Bulunma](CONTRIBUTING.tr-TR.md) · [Davranış Kuralları](CODE_OF_CONDUCT.md) · [Güvenlik](SECURITY.tr-TR.md) · [Lisans](LICENSE)*

*Bu kit sana yardımcı olduysa, repoya bir ⭐ bırak!*

</div>
