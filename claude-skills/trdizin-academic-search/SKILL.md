---
name: trdizin-academic-search
description: Search Turkish academic publications, journals, authors, and institutions using TR Dizin API. Use when searching for Turkish research papers, finding publications by Turkish scholars, exploring journals indexed in Turkey, or analyzing Turkish academic output across all disciplines — social sciences, natural sciences, engineering, medicine, humanities, and more.
---

# TR Dizin Academic Search

## Overview

TR Dizin (Turkish Index) is Turkey's national academic database indexing peer-reviewed journals and publications across all disciplines. This skill enables searching Turkish academic literature through the TR Dizin API for publications, journals, authors, and institutions.

## When to Use This Skill

Use this skill when:
- User asks about Turkish academic publications or research
- User needs to find articles by Turkish authors or in Turkish journals
- User wants to explore Turkish academic literature on specific topics
- User mentions TR Dizin, Turkish journals, or Turkish academic research
- User needs Turkish-language academic sources
- User is researching topics with significant Turkish scholarship

## Quick Start

### Basic Publication Search

```bash
# Search for publications on any topic
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=yapay+zeka&order=relevance-DESC&page=1&limit=20"
```

### Search with Filters

```bash
# Recent open-access engineering articles in Turkish
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=makine+öğrenmesi&facet-database=SCIENCE&facet-subject=Fen+>+Mühendislik+>+Bilgisayar+Bilimleri,+Yazılım+Mühendisliği&facet-publicationLanguage=TUR&facet-accessType=OPEN&facet-publication_year=2024&order=publicationYear-DESC&page=1&limit=20"
```

## Search Workflows

### Workflow 1: Topic-Based Literature Search

When user asks: "Find Turkish research on [topic]"

1. **Construct search query**
   - Convert topic to Turkish keywords if needed
   - Use `q` parameter for search terms
   - Set `facet-database=SOCIAL` for social sciences or `SCIENCE` for natural sciences
   - Set `order=relevance-DESC` for most relevant results

2. **Apply relevant filters**
   - `facet-publicationLanguage=TUR` for Turkish-only
   - `facet-publication_year=YYYY` for recent publications
   - `facet-publicationType=RESEARCH` for research articles only
   - `facet-accessType=OPEN` for open access

3. **Execute search and parse results**
   - Extract title, authors, year, journal, abstract
   - Note citation counts for impact assessment
   - Provide DOI links when available

4. **Present results with context**
   - Summarize key findings
   - Highlight most cited or recent publications
   - Group by year or journal if helpful

### Workflow 2: Author Publication Search

When user asks: "Find publications by [Turkish author name]"

1. **Construct author search**
   - Use `facet-authorName=FirstName+LastName` parameter
   - Leave `q` empty or add specific topic
   - Set `order=publicationYear-DESC` for chronological view

2. **Execute and analyze**
   - Count total publications
   - Identify research areas (from subjects)
   - Note collaboration patterns (co-authors)
   - Calculate h-index if citation data available

3. **Present author profile**
   - Publication count and years active
   - Main research topics
   - Most cited works
   - Recent publications

### Workflow 3: Journal Exploration

When user asks about Turkish journals in a field:

1. **Search journals by subject**
   - Use `/journal/` endpoint
   - Apply `facet-subject` for field
   - Set `facet-publicationLanguage` if needed

2. **Analyze journal metadata**
   - Publication frequency
   - Subject coverage
   - Language(s) of publication
   - ISSN/e-ISSN numbers

3. **Present journal information**
   - Journal names and subjects
   - Access information (open vs. closed)
   - Publication patterns

### Workflow 4: Institutional Research Output

When analyzing university or institution research:

1. **Search by institution**
   - Use `facet-facetauthorInstitution` parameter
   - Combine with subject filters if needed
   - Sort by citation count for impact

2. **Analyze patterns**
   - Publication volume by year
   - Subject distribution
   - Collaboration networks
   - Citation impact

## Core Parameters Reference

### Required Parameters (All Searches)
- `order` - Sort order (required)
- `page` - Page number starting at 1 (required)
- `limit` - Results per page, max 100 (required)

### Common Filters
- `q` - Search query (keywords)
- `facet-database` - `SOCIAL` or `SCIENCE`
- `facet-publication_year` - Year (YYYY)
- `facet-publicationLanguage` - `TUR`, `ENG`, etc.
- `facet-accessType` - `OPEN` or `CLOSE`
- `facet-publicationType` - `RESEARCH`, `COMPILATION`, etc.

### Subject Paths by Discipline

#### Social Sciences (facet-database=SOCIAL)

| Field | Subject Path |
|-------|-------------|
| Education | `Sosyal+>+Sosyal+>+Eğitim,+Eğitim+Araştırmaları` |
| History | `Sosyal+>+Sosyal+>+Tarih` |
| Economics | `Sosyal+>+Sosyal+>+İktisat` |
| Business | `Sosyal+>+Sosyal+>+İşletme` |
| Law | `Sosyal+>+Sosyal+>+Hukuk` |
| Literature | `Sosyal+>+Sosyal+>+Edebiyat` |
| Psychology | `Sosyal+>+Sosyal+>+Psikoloji` |
| Political Science | `Sosyal+>+Sosyal+>+Siyasi+Bilimler` |
| Religious Studies | `Sosyal+>+Sosyal+>+Din+Bilimi` |
| Public Administration | `Sosyal+>+Sosyal+>+Kamu+Yönetimi` |
| Sociology | `Sosyal+>+Sosyal+>+Sosyoloji` |
| Linguistics | `Sosyal+>+Sosyal+>+Dil+ve+Dil+Bilim` |
| Humanities | `Sosyal+>+Sosyal+>+Beşeri+Bilimler` |
| Philosophy | `Sosyal+>+Sosyal+>+Felsefe` |
| International Relations | `Sosyal+>+Sosyal+>+Uluslararası+İlişkiler` |
| Communication | `Sosyal+>+Sosyal+>+İletişim` |
| Business Finance | `Sosyal+>+Sosyal+>+İşletme+Finans` |
| Hospitality & Tourism | `Sosyal+>+Sosyal+>+Otelcilik,+Konaklama,+Spor+ve+Turizm` |
| Nursing | `Sosyal+>+Sosyal+>+Hemşirelik` |
| Archaeology | `Sosyal+>+Sosyal+>+Arkeoloji` |
| Social Work | `Sosyal+>+Sosyal+>+Sosyal+Çalışma` |
| Art | `Sosyal+>+Sosyal+>+Sanat` |
| Behavioral Sciences | `Sosyal+>+Sosyal+>+Davranış+Bilimleri` |
| Environmental Studies | `Sosyal+>+Sosyal+>+Çevre+Çalışmaları` |
| Criminology | `Sosyal+>+Sosyal+>+Kriminoloji+ve+Ceza+Bilimi` |
| Geography | `Sosyal+>+Sosyal+>+Coğrafya` |
| Women's Studies | `Sosyal+>+Sosyal+>+Kadın+Araştırmaları` |
| Ethics | `Sosyal+>+Sosyal+>+Etik` |
| Anthropology | `Sosyal+>+Sosyal+>+Antropoloji` |
| Urban Studies | `Sosyal+>+Sosyal+>+Kentsel+Çalışmalar` |
| Family Studies | `Sosyal+>+Sosyal+>+Aile+Çalışmaları` |

#### Natural Sciences & Medicine (facet-database=SCIENCE)

| Field | Subject Path |
|-------|-------------|
| General & Internal Medicine | `Fen+>+Tıp+>+Genel+ve+Dahili+Tıp` |
| Biology | `Fen+>+Temel+Bilimler+>+Biyoloji` |
| Pathology | `Fen+>+Tıp+>+Patoloji` |
| Experimental Medical Research | `Fen+>+Tıp+>+Tıbbi+Araştırmalar+Deneysel` |
| Oncology | `Fen+>+Tıp+>+Onkoloji` |
| Cardiovascular | `Fen+>+Tıp+>+Kalp+ve+Kalp+Damar+Sistemi` |
| Surgery | `Fen+>+Tıp+>+Cerrahi` |
| Microbiology | `Fen+>+Tıp+>+Mikrobiyoloji` |
| Pediatrics | `Fen+>+Tıp+>+Pediatri` |
| Obstetrics & Gynecology | `Fen+>+Tıp+>+Kadın+Hastalıkları+ve+Doğum` |
| Agricultural Engineering | `Fen+>+Ziraat+>+Ziraat+Mühendisliği` |
| Veterinary | `Fen+>+Veterinerlik+>+Veterinerlik` |
| Neuroscience | `Fen+>+Tıp+>+Nörolojik+Bilimler` |
| Plant Sciences | `Fen+>+Ziraat+>+Bitki+Bilimleri` |
| Environmental Sciences | `Fen+>+Temel+Bilimler+>+Çevre+Bilimleri` |
| Mathematics | `Fen+>+Temel+Bilimler+>+Matematik` |
| Computer Science & Software Eng. | `Fen+>+Mühendislik+>+Bilgisayar+Bilimleri,+Yazılım+Mühendisliği` |
| Ophthalmology | `Fen+>+Tıp+>+Göz+Hastalıkları` |
| Public & Environmental Health | `Fen+>+Tıp+>+Halk+ve+Çevre+Sağlığı` |
| Biochemistry & Molecular Biology | `Fen+>+Tıp+>+Biyokimya+ve+Moleküler+Biyoloji` |
| Food Science & Technology | `Fen+>+Mühendislik+>+Gıda+Bilimi+ve+Teknolojisi` |
| Dentistry | `Fen+>+Diş+Hekimliği+>+Diş+Hekimliği` |
| Statistics & Probability | `Fen+>+Temel+Bilimler+>+İstatistik+ve+Olasılık` |
| Psychiatry | `Fen+>+Tıp+>+Psikiyatri` |
| Civil Engineering | `Fen+>+Mühendislik+>+İnşaat+Mühendisliği` |
| Materials Science | `Fen+>+Mühendislik+>+Malzeme+Bilimleri,+Özellik+ve+Test` |
| Electrical & Electronics Eng. | `Fen+>+Mühendislik+>+Mühendislik,+Elektrik+ve+Elektronik` |
| Emergency Medicine | `Fen+>+Tıp+>+Acil+Tıp` |
| Radiology & Nuclear Medicine | `Fen+>+Tıp+>+Radyoloji,+Nükleer+Tıp,+Tıbbi+Görüntüleme` |
| Architecture | `Fen+>+Mühendislik+>+Mimarlık` |
| Chemistry | `Fen+>+Temel+Bilimler+>+Kimya,+Tıbbi` |
| Pharmacology & Pharmacy | `Fen+>+Eczacılık+>+Eczacılık+ve+Farmakoloji` |

### Sort Options
- `relevance-DESC` - By relevance (default for keyword search)
- `publicationYear-DESC` - Newest first
- `publicationYear-ASC` - Oldest first
- `orderCitationCount-DESC` - Most cited first

## Advanced Features

### Multiple Filter Application
Same parameter can be repeated for multiple selections:

```bash
# Multiple years
...&facet-publication_year=2023&facet-publication_year=2024&...

# Multiple authors
...&facet-authorName=Ali+Yılmaz&facet-authorName=Ayşe+Demir&...
```

### Direct Access by ID
When you have a specific publication, journal, or author ID:

```bash
# Publication detail
https://search.trdizin.gov.tr/tr/yayin/detay/{publicationId}

# JSON format
https://search.trdizin.gov.tr/api/public/yayin/doi?doi={doiValue}
```

### ORCID/ISSN Lookup
```bash
# Author by ORCID
https://search.trdizin.gov.tr/api/public/yazar/orcid?orcid=0000-0001-2345-6789

# Journal by ISSN
https://search.trdizin.gov.tr/api/public/dergi/issn?issn=1234-5678
```

## Best Practices

### Search Strategy
1. Start broad, then narrow with filters
2. Use Turkish keywords for better recall
3. Apply year filters for recent research
4. Filter by database (SOCIAL/SCIENCE) early
5. Use `facet-accessType=OPEN` to prioritize accessible content

### Citation and Attribution
- Always include DOI when available
- Cite as: Author(s). (Year). Title. *Journal Name*. DOI: xxx
- Note if publication is in Turkish with abstract in English
- Mention TR Dizin as the source database

### Error Handling
- If no results: try broader keywords, remove filters
- If too many results: add year range, publication type
- For Turkish authors: try variations (with/without middle names)
- Check spelling for Turkish characters (ç, ğ, ı, ö, ş, ü)

### URL Encoding
- Spaces: use `+` not `%20`
- Special characters in subject paths: `>` separators, `+` for spaces
- Turkish characters: properly UTF-8 encoded
- Case-sensitive: match exact parameter names

## Resources

### references/api_reference.md
Comprehensive API documentation with:
- Complete parameter reference
- All data types and their options
- Query examples for common scenarios
- Response format specifications
- Subject classification paths for all disciplines

**When to read:** For detailed parameter options, complex queries, or unfamiliar data types.

## Common Use Cases

### Use Case 1: Social Sciences Literature Review
Find Turkish research on educational technology published in the last 3 years:

```bash
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=eğitim+teknolojisi&facet-database=SOCIAL&facet-subject=Sosyal+>+Sosyal+>+Eğitim,+Eğitim+Araştırmaları&facet-publication_year=2022&facet-publication_year=2023&facet-publication_year=2024&facet-publicationLanguage=TUR&facet-publicationType=RESEARCH&order=orderCitationCount-DESC&page=1&limit=20"
```

### Use Case 2: Medical Research Search
Find recent oncology publications:

```bash
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=kanser+tedavi&facet-database=SCIENCE&facet-subject=Fen+>+Tıp+>+Onkoloji&facet-publication_year=2024&facet-publicationType=RESEARCH&order=relevance-DESC&page=1&limit=20"
```

### Use Case 3: Engineering & Technology
Find computer science publications on artificial intelligence:

```bash
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=yapay+zeka&facet-database=SCIENCE&facet-subject=Fen+>+Mühendislik+>+Bilgisayar+Bilimleri,+Yazılım+Mühendisliği&facet-publication_year=2023&facet-publication_year=2024&order=orderCitationCount-DESC&page=1&limit=20"
```

### Use Case 4: Verify Author's Publications
Retrieve all publications by a specific Turkish researcher:

```bash
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=&facet-authorName=Mehmet+Yavuz&order=publicationYear-DESC&page=1&limit=50"
```

### Use Case 5: Identify Journals in Any Field
Find law journals indexed in TR Dizin:

```bash
curl "https://search.trdizin.gov.tr/api/defaultSearch/journal/?q=&facet-subject=Sosyal+>+Sosyal+>+Hukuk&order=title-ASC&page=1&limit=50"
```

### Use Case 6: Cross-Disciplinary Search
Find publications on AI ethics spanning both social and natural sciences:

```bash
# Social sciences perspective
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=yapay+zeka+etik&facet-database=SOCIAL&order=relevance-DESC&page=1&limit=20"

# Natural sciences perspective
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=yapay+zeka+etik&facet-database=SCIENCE&order=relevance-DESC&page=1&limit=20"
```

### Use Case 7: Compare Open vs Closed Access
Analyze accessibility of recent research in any field:

```bash
# Open access
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=&facet-database=SCIENCE&facet-subject=Fen+>+Mühendislik+>+İnşaat+Mühendisliği&facet-publication_year=2024&facet-accessType=OPEN&order=relevance-DESC&page=1&limit=100"

# Closed access
curl "https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=&facet-database=SCIENCE&facet-subject=Fen+>+Mühendislik+>+İnşaat+Mühendisliği&facet-publication_year=2024&facet-accessType=CLOSE&order=relevance-DESC&page=1&limit=100"
```

## Important Notes

- TR Dizin includes Turkish and international journals published in Turkey
- Not all Turkish research is in TR Dizin (consider also Web of Science, Scopus)
- Citation counts may be lower than international databases
- Many publications have Turkish text with English abstracts
- Open access status indicates immediate availability
- Response includes both Turkish and English metadata when available
- The database covers 60+ subject areas across SOCIAL and SCIENCE databases
- Subject paths use Turkish terminology — refer to the tables above for exact paths
