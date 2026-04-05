# AI Goodies 🧰

**Tools, skills, prompts, and workflows for AI-powered academic life.**

A growing collection of resources for Claude Cowork, Claude Code, and beyond. Built by an academic, for academics.

[🇹🇷 Türkçe](#türkçe)

---

## What's Inside

### `claude-skills/` — Custom Skills for Claude

Drop-in skill folders that extend Claude's capabilities. Copy into `.claude/skills/` and go.

| Skill | Description |
|-------|-------------|
| [**trdizin-academic-search**](claude-skills/trdizin-academic-search/) | Search Turkey's national academic database (TR Dizin) — publications, authors, journals, institutions. Real data, not hallucinations. |
| *more coming soon* | Exam generation, literature review, study guides... |

### `prompts/` — Curated Prompts *(coming soon)*

Reusable prompt templates for academic workflows — literature review, paper writing, peer review, course design.

### `lists/` — Curated Lists *(coming soon)*

Handpicked resources — AI tools for academics, MCP servers, useful datasets, Turkish academic resources.

---

## Quick Start

### Installing a Claude Skill

1. Clone this repo (or download the folder you need)
2. Copy the skill folder into your project's `.claude/skills/` directory
3. Open Claude Desktop → Cowork mode, or use Claude Code in terminal
4. Claude automatically detects the skill — just start prompting

```
your-project/
├── .claude/
│   └── skills/
│       └── trdizin-academic-search/
│           ├── SKILL.md
│           └── references/
│               └── api_reference.md
└── ...
```

### How Skills Work

Skills are structured instruction files that teach Claude how to use specific tools or APIs. No code runs on your machine — Claude reads the skill and makes API calls from its sandbox. Think of it as a detailed prompt with domain knowledge baked in.

Each skill folder contains:

- `SKILL.md` — workflows, parameters, and examples
- `references/` — detailed API docs, response formats

### Requirements

- Claude Desktop (Cowork mode) or Claude Code
- Claude Pro, Team, or Enterprise plan

---

## Featured: TRDizin Academic Search

Search Turkey's national academic database directly from Claude. No API key needed.

**What it does:**

- Topic-based literature search with filters (year, language, access type, field)
- Author publication lookup (by name or ORCID)
- Journal exploration by discipline
- Institutional research output analysis
- Psychology-specific subject paths built in

**Example prompts:**
```
"TRDizin'de bilişsel davranışçı terapi konusunda son 5 yılın makalelerini ara"
"Find Turkish publications on trauma therapy, open access only"
"Türk Psikoloji Dergisi'ndeki 2024 makalelerini listele"
```

→ [Full documentation](claude-skills/trdizin-academic-search/)

---

## Contributing

Found a bug? Have a skill idea? Want to add a prompt template? Open an issue or PR. Contributions welcome.

## License

MIT License — use freely, attribution appreciated.

---

## Türkçe

# AI Goodies 🧰

**AI destekli akademik hayat için araçlar, skill'ler, promptlar ve iş akışları.**

Claude Cowork, Claude Code ve ötesi için büyüyen bir kaynak koleksiyonu. Bir akademisyen tarafından, akademisyenler için.

---

### Neler Var?

#### `claude-skills/` — Claude İçin Özel Skill'ler

Claude'un yeteneklerini genişleten hazır klasörler. `.claude/skills/` dizinine kopyalayın, kullanmaya başlayın.

| Skill | Açıklama |
|-------|----------|
| [**trdizin-academic-search**](claude-skills/trdizin-academic-search/) | TRDizin'de makale, yazar, dergi ve kurum araması. Gerçek veri, uydurma referans değil. |
| *yakında* | Sınav oluşturma, literatür taraması, çalışma kılavuzları... |

#### `prompts/` — Hazır Prompt Şablonları *(yakında)*

Akademik iş akışları için tekrar kullanılabilir promptlar — literatür tarama, makale yazım, hakemlik, ders tasarımı.

#### `lists/` — Derlenmiş Listeler *(yakında)*

Seçilmiş kaynaklar — akademisyenler için AI araçları, MCP sunucuları, faydalı veri setleri, Türkçe akademik kaynaklar.

---

### Hızlı Başlangıç

#### Skill Kurulumu

1. Bu repo'yu klonlayın (veya ihtiyacınız olan klasörü indirin)
2. Skill klasörünü projenizin `.claude/skills/` dizinine kopyalayın
3. Claude Desktop → Cowork mode açın veya terminalde Claude Code kullanın
4. Claude skill'i otomatik algılar — doğrudan kullanmaya başlayın

```
proje-klasörünüz/
├── .claude/
│   └── skills/
│       └── trdizin-academic-search/
│           ├── SKILL.md
│           └── references/
│               └── api_reference.md
└── ...
```

#### Skill'ler Nasıl Çalışıyor?

Skill'ler, Claude'a belirli araçları veya API'leri nasıl kullanacağını öğreten yapılandırılmış talimat dosyalarıdır. Bilgisayarınızda kod çalışmaz — Claude talimatı okur ve API çağrılarını kendi sandbox'ından yapar. İçine alan bilgisi gömülmüş detaylı bir prompt gibi düşünebilirsiniz.

#### Gereksinimler

- Claude Desktop (Cowork mode) veya Claude Code
- Claude Pro, Team veya Enterprise planı

---

### Öne Çıkan: TRDizin Akademik Arama

Türkiye'nin ulusal akademik veritabanında doğrudan Claude üzerinden arama yapın. API anahtarı gerekmez.

**Ne yapıyor:**

- Konu bazlı literatür taraması (yıl, dil, erişim tipi, alan filtreleri)
- Yazar bazlı yayın arama (isim veya ORCID ile)
- Disipline göre dergi keşfi
- Kurumsal araştırma çıktısı analizi
- Psikoloji için hazır konu yolları

**Örnek kullanım:**
```
"TRDizin'de depresyon konusunda son 3 yılın Türkçe makalelerini bul"
"Mehmet Yılmaz'ın tüm yayınlarını getir"
"Sosyal bilimler alanındaki açık erişimli dergileri listele"
```

→ [Detaylı dokümantasyon](claude-skills/trdizin-academic-search/)

---

### Katkıda Bulunma

Hata mı buldunuz? Skill fikriniz mi var? Prompt şablonu eklemek mi istiyorsunuz? Issue veya PR açın.

### Lisans

MIT Lisansı — özgürce kullanın, atıf verilmesi takdir edilir.

---

**Made by [Tarık Gandur](https://gandurian.com)** · [@drgandur](https://youtube.com/@drgandur)
