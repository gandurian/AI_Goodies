# TR Dizin API Reference

## Base URLs

- **Web Interface**: `https://search.trdizin.gov.tr`
- **API Endpoint**: `https://search.trdizin.gov.tr/api/defaultSearch/{dataType}/`
- **JSON Data**: Append `</>JSON` button or use API endpoint

## Data Types

- `publication` - Research articles and papers
- `journal` - Academic journals
- `author` - Author profiles
- `institution` - Academic institutions

## Core Query Structure

```
https://search.trdizin.gov.tr/api/defaultSearch/{dataType}/?q={query}&order={order}&page={page}&limit={limit}
```

**Required parameters**: `order`, `page`, `limit`

## Common Parameters (All Data Types)

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `q` | string | Search query | `q=makine+öğrenmesi` |
| `page` | integer | Page number (starts at 1) | `page=1` |
| `limit` | integer | Results per page (max 100) | `limit=20` |

## Publication Search Parameters

### Basic Filters

| Parameter | Values | Description |
|-----------|--------|-------------|
| `facet-documentType` | `PAPER`, `PROJECT` | Document type filter |
| `facet-database` | `SOCIAL`, `SCIENCE` | Database filter (Social Sciences / Natural Sciences) |
| `facet-accessType` | `OPEN`, `CLOSE` | Open access vs closed access |

### Content Filters

| Parameter | Format | Description | Example |
|-----------|--------|-------------|---------|
| `facet-authorName` | `FirstName+LastName` | Filter by author | `facet-authorName=Ayşe+Yılmaz` |
| `facet-publication_year` | YYYY | Publication year | `facet-publication_year=2024` |
| `facet-publicationLanguage` | `ENG`, `TUR`, `GER`, `FRE`, `ARA`, `OTH`, `RUS`, `ITA`, `SPA` | Language | `facet-publicationLanguage=TUR` |
| `facet-journalName` | Journal+Name | Journal name filter | `facet-journalName=Türkiye+Klinikleri` |

### Publication Type

| Parameter | Values |
|-----------|--------|
| `facet-publicationType` | `RESEARCH`, `COMPILATION`, `FACT_PRESENTATION`, `OTHER`, `BOOK_PRESENTATION`, `CORRECTION`, `EDITORIAL`, `LETTER`, `LETTER_TO_EDITOR`, `MEETING_SUMMARY`, `REPORT`, `SHORT_REPORT`, `TRANSLATION`, `RETRACTED` |

### Geographic Filters

| Parameter | Format | Description |
|-----------|--------|-------------|
| `facet-facetauthorInstitution` | Institution+Name | Author's institution |
| `facet-facetauthorCountry` | Country name | Author's country |
| `facet-facetauthorCity` | City name (UPPERCASE) | Author's city |

### Subject Classification

| Parameter | Format | Description | Example |
|-----------|--------|-------------|---------|
| `facet-subject` | Category+>+Subcategory | Subject hierarchy | `Sosyal+>+Sosyal+>+İktisat` |

**Subject Path Structure**: `Database > Branch > Field`

#### Social Sciences Subject Paths (SOCIAL database)

| Field (EN) | Field (TR) | Subject Path |
|------------|------------|-------------|
| Education | Eğitim | `Sosyal+>+Sosyal+>+Eğitim,+Eğitim+Araştırmaları` |
| History | Tarih | `Sosyal+>+Sosyal+>+Tarih` |
| Economics | İktisat | `Sosyal+>+Sosyal+>+İktisat` |
| Business | İşletme | `Sosyal+>+Sosyal+>+İşletme` |
| Law | Hukuk | `Sosyal+>+Sosyal+>+Hukuk` |
| Literature | Edebiyat | `Sosyal+>+Sosyal+>+Edebiyat` |
| Psychology | Psikoloji | `Sosyal+>+Sosyal+>+Psikoloji` |
| Political Science | Siyasi Bilimler | `Sosyal+>+Sosyal+>+Siyasi+Bilimler` |
| Religious Studies | Din Bilimi | `Sosyal+>+Sosyal+>+Din+Bilimi` |
| Public Administration | Kamu Yönetimi | `Sosyal+>+Sosyal+>+Kamu+Yönetimi` |
| Sociology | Sosyoloji | `Sosyal+>+Sosyal+>+Sosyoloji` |
| Linguistics | Dil ve Dil Bilim | `Sosyal+>+Sosyal+>+Dil+ve+Dil+Bilim` |
| Literary Theory & Criticism | Edebi Teori ve Eleştiri | `Sosyal+>+Sosyal+>+Edebi+Teori+ve+Eleştiri` |
| Humanities | Beşeri Bilimler | `Sosyal+>+Sosyal+>+Beşeri+Bilimler` |
| Health Policy & Services | Sağlık Politikaları ve Hizmetleri | `Sosyal+>+Sosyal+>+Sağlık+Politikaları+ve+Hizmetleri` |
| Philosophy | Felsefe | `Sosyal+>+Sosyal+>+Felsefe` |
| International Relations | Uluslararası İlişkiler | `Sosyal+>+Sosyal+>+Uluslararası+İlişkiler` |
| Communication | İletişim | `Sosyal+>+Sosyal+>+İletişim` |
| Folklore | Folklor | `Sosyal+>+Sosyal+>+Folklor` |
| Business Finance | İşletme Finans | `Sosyal+>+Sosyal+>+İşletme+Finans` |
| Hospitality & Tourism | Otelcilik, Konaklama, Spor ve Turizm | `Sosyal+>+Sosyal+>+Otelcilik,+Konaklama,+Spor+ve+Turizm` |
| Nursing | Hemşirelik | `Sosyal+>+Sosyal+>+Hemşirelik` |
| Archaeology | Arkeoloji | `Sosyal+>+Sosyal+>+Arkeoloji` |
| Cultural Studies | Kültürel Çalışmalar | `Sosyal+>+Sosyal+>+Kültürel+Çalışmalar` |
| Social Work | Sosyal Çalışma | `Sosyal+>+Sosyal+>+Sosyal+Çalışma` |
| Art | Sanat | `Sosyal+>+Sosyal+>+Sanat` |
| Behavioral Sciences | Davranış Bilimleri | `Sosyal+>+Sosyal+>+Davranış+Bilimleri` |
| Environmental Studies | Çevre Çalışmaları | `Sosyal+>+Sosyal+>+Çevre+Çalışmaları` |
| Criminology | Kriminoloji ve Ceza Bilimi | `Sosyal+>+Sosyal+>+Kriminoloji+ve+Ceza+Bilimi` |
| Geography | Coğrafya | `Sosyal+>+Sosyal+>+Coğrafya` |
| Women's Studies | Kadın Araştırmaları | `Sosyal+>+Sosyal+>+Kadın+Araştırmaları` |
| Ethics | Etik | `Sosyal+>+Sosyal+>+Etik` |
| Anthropology | Antropoloji | `Sosyal+>+Sosyal+>+Antropoloji` |
| Urban Studies | Kentsel Çalışmalar | `Sosyal+>+Sosyal+>+Kentsel+Çalışmalar` |
| Family Studies | Aile Çalışmaları | `Sosyal+>+Sosyal+>+Aile+Çalışmaları` |

#### Natural Sciences, Medicine & Engineering Subject Paths (SCIENCE database)

| Field (EN) | Field (TR) | Subject Path |
|------------|------------|-------------|
| General & Internal Medicine | Genel ve Dahili Tıp | `Fen+>+Tıp+>+Genel+ve+Dahili+Tıp` |
| Biology | Biyoloji | `Fen+>+Temel+Bilimler+>+Biyoloji` |
| Pathology | Patoloji | `Fen+>+Tıp+>+Patoloji` |
| Experimental Medical Research | Tıbbi Araştırmalar Deneysel | `Fen+>+Tıp+>+Tıbbi+Araştırmalar+Deneysel` |
| Oncology | Onkoloji | `Fen+>+Tıp+>+Onkoloji` |
| Cardiovascular | Kalp ve Kalp Damar Sistemi | `Fen+>+Tıp+>+Kalp+ve+Kalp+Damar+Sistemi` |
| Surgery | Cerrahi | `Fen+>+Tıp+>+Cerrahi` |
| Microbiology | Mikrobiyoloji | `Fen+>+Tıp+>+Mikrobiyoloji` |
| Health Sciences & Services | Sağlık Bilimleri ve Hizmetleri | `Fen+>+Tıp+>+Sağlık+Bilimleri+ve+Hizmetleri` |
| Pediatrics | Pediatri | `Fen+>+Tıp+>+Pediatri` |
| Obstetrics & Gynecology | Kadın Hastalıkları ve Doğum | `Fen+>+Tıp+>+Kadın+Hastalıkları+ve+Doğum` |
| Agricultural Engineering | Ziraat Mühendisliği | `Fen+>+Ziraat+>+Ziraat+Mühendisliği` |
| Veterinary | Veterinerlik | `Fen+>+Veterinerlik+>+Veterinerlik` |
| Neuroscience | Nörolojik Bilimler | `Fen+>+Tıp+>+Nörolojik+Bilimler` |
| Plant Sciences | Bitki Bilimleri | `Fen+>+Ziraat+>+Bitki+Bilimleri` |
| Environmental Sciences | Çevre Bilimleri | `Fen+>+Temel+Bilimler+>+Çevre+Bilimleri` |
| Mathematics | Matematik | `Fen+>+Temel+Bilimler+>+Matematik` |
| Computer Science & Software Eng. | Bilgisayar Bilimleri, Yazılım Müh. | `Fen+>+Mühendislik+>+Bilgisayar+Bilimleri,+Yazılım+Mühendisliği` |
| Ophthalmology | Göz Hastalıkları | `Fen+>+Tıp+>+Göz+Hastalıkları` |
| Respiratory System | Solunum Sistemi | `Fen+>+Tıp+>+Solunum+Sistemi` |
| Public & Environmental Health | Halk ve Çevre Sağlığı | `Fen+>+Tıp+>+Halk+ve+Çevre+Sağlığı` |
| Biochemistry & Molecular Biology | Biyokimya ve Moleküler Biyoloji | `Fen+>+Tıp+>+Biyokimya+ve+Moleküler+Biyoloji` |
| Food Science & Technology | Gıda Bilimi ve Teknolojisi | `Fen+>+Mühendislik+>+Gıda+Bilimi+ve+Teknolojisi` |
| Horticulture | Bahçe Bitkileri | `Fen+>+Ziraat+>+Bahçe+Bitkileri` |
| Dentistry | Diş Hekimliği | `Fen+>+Diş+Hekimliği+>+Diş+Hekimliği` |
| Endocrinology & Metabolism | Endokrinoloji ve Metabolizma | `Fen+>+Tıp+>+Endokrinoloji+ve+Metabolizma` |
| Statistics & Probability | İstatistik ve Olasılık | `Fen+>+Temel+Bilimler+>+İstatistik+ve+Olasılık` |
| Medicinal Chemistry | Kimya, Tıbbi | `Fen+>+Temel+Bilimler+>+Kimya,+Tıbbi` |
| Psychiatry | Psikiyatri | `Fen+>+Tıp+>+Psikiyatri` |
| Civil Engineering | İnşaat Mühendisliği | `Fen+>+Mühendislik+>+İnşaat+Mühendisliği` |
| Orthopedics | Ortopedi | `Fen+>+Tıp+>+Ortopedi` |
| Materials Science | Malzeme Bilimleri | `Fen+>+Mühendislik+>+Malzeme+Bilimleri,+Özellik+ve+Test` |
| Radiology & Nuclear Medicine | Radyoloji, Nükleer Tıp | `Fen+>+Tıp+>+Radyoloji,+Nükleer+Tıp,+Tıbbi+Görüntüleme` |
| Electrical & Electronics Eng. | Elektrik ve Elektronik Müh. | `Fen+>+Mühendislik+>+Mühendislik,+Elektrik+ve+Elektronik` |
| Emergency Medicine | Acil Tıp | `Fen+>+Tıp+>+Acil+Tıp` |
| Urology & Nephrology | Üroloji ve Nefroloji | `Fen+>+Tıp+>+Üroloji+ve+Nefroloji` |
| Dermatology | Dermatoloji | `Fen+>+Tıp+>+Dermatoloji` |
| Architecture | Mimarlık | `Fen+>+Mühendislik+>+Mimarlık` |
| Pharmacology & Pharmacy | Eczacılık ve Farmakoloji | `Fen+>+Eczacılık+>+Eczacılık+ve+Farmakoloji` |

### Sort Options for Publications

| Parameter | Values | Description |
|-----------|--------|-------------|
| `order` | `relevance-DESC` | By relevance (default for text search) |
| | `publicationYear-DESC`, `publicationYear-ASC` | By publication year |
| | `orderCitationCount-DESC`, `orderCitationCount-ASC` | By citation count |
| | `title-DESC`, `title-ASC` | Alphabetical by title |

## Journal Search Parameters

| Parameter | Values/Format | Description |
|-----------|---------------|-------------|
| `facet-year` | YYYY | Journal year (4-digit) |
| `facet-publicationLanguage` | Same as publications | Language filter |
| `facet-subject` | Same as publications | Subject filter |
| `order` | `title-ASC`, `title-DESC`, `relevance-DESC` | Sort order |

## Author Search Parameters

| Parameter | Values | Description |
|-----------|--------|-------------|
| `facet-authorStatus` | `REAL`, `POOL` | Author status type |
| `order` | `title-ASC`, `title-DESC`, `orderCitationCount-ASC`, `orderCitationCount-DESC`, `orderPublicationCount-ASC`, `orderPublicationCount-DESC`, `relevance-DESC` | Sort by name, citations, publications, or relevance |

## Institution Search Parameters

| Parameter | Values | Description |
|-----------|--------|-------------|
| `facet-type` | `DEVLETUNIVERSITE`, `VAKIFUNIVERSITE`, `KAMUKURULUS`, `DIGER`, `KURUMKURULUS`, `ASKERI`, `VOD` | Institution type |
| `facet-status` | `OZEL`, `KAMU`, `DIGER`, `YABANCI`, `STK` | Institution status |
| `facet-country` | Country name | Country filter |
| `facet-city` | City name (UPPERCASE) | City filter |
| `order` | `title-ASC`, `title-DESC`, `relevance-DESC` | Sort order |

## Direct Access URLs

### Web Interface

```
https://search.trdizin.gov.tr/{lang}/{dataType}/detay/{id}
```

| Data Type | ID Format | Example |
|-----------|-----------|---------|
| `yayin` | Publication code | `/tr/yayin/detay/101406` |
| `dergi` | Journal number | `/tr/dergi/detay/592` |
| `yazar` | Author code | `/tr/yazar/detay/762918` |
| `kurum` | Institution code (base64) | `/tr/kurum/detay/MzU1NTQ0` |

### API JSON Access

```
https://search.trdizin.gov.tr/api/public/{dataType}/{queryType}/{value}
```

| Data Type | Query Type | Parameter | Example |
|-----------|-----------|-----------|---------|
| `yazar` | `orcid` | `?orcid=xxxx-xxxx-xxxx-xxxx` | Get author by ORCID |
| `dergi` | `issn` | `?issn=xxxx-xxxx` | Get journal by ISSN |
| `dergi` | `eissn` | `?eissn=xxxx-xxxx` | Get journal by e-ISSN |
| `yayin` | `doi` | `?doi=xxxxxxxx` | Get publication by DOI |

## Query Examples

### Search Education Publications

```
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=eğitim+teknolojisi&facet-subject=Sosyal+>+Sosyal+>+Eğitim,+Eğitim+Araştırmaları&order=publicationYear-DESC&page=1&limit=20
```

### Search Medical Publications

```
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=kanser+tedavi&facet-database=SCIENCE&facet-subject=Fen+>+Tıp+>+Onkoloji&order=publicationYear-DESC&page=1&limit=20
```

### Search Engineering Publications

```
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=yapay+zeka&facet-database=SCIENCE&facet-subject=Fen+>+Mühendislik+>+Bilgisayar+Bilimleri,+Yazılım+Mühendisliği&order=publicationYear-DESC&page=1&limit=20
```

### Recent Open Access Articles

```
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=sürdürülebilirlik&facet-accessType=OPEN&facet-publication_year=2024&order=relevance-DESC&page=1&limit=20
```

### Publications by Specific Author

```
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=&facet-authorName=Ahmet+Yılmaz&order=publicationYear-DESC&page=1&limit=20
```

### Turkish Language Research Articles Only

```
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=iklim+değişikliği&facet-publicationLanguage=TUR&facet-publicationType=RESEARCH&facet-database=SCIENCE&order=relevance-DESC&page=1&limit=20
```

### Multiple Filters (Economics, 2023-2024, Turkish)

```
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=enflasyon&facet-subject=Sosyal+>+Sosyal+>+İktisat&facet-publication_year=2023&facet-publication_year=2024&facet-publicationLanguage=TUR&facet-database=SOCIAL&order=relevance-DESC&page=1&limit=20
```

### Cross-Disciplinary Search (AI Ethics)

```
# Social sciences perspective
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=yapay+zeka+etik&facet-database=SOCIAL&order=relevance-DESC&page=1&limit=20

# Natural sciences perspective
https://search.trdizin.gov.tr/api/defaultSearch/publication/?q=yapay+zeka+etik&facet-database=SCIENCE&order=relevance-DESC&page=1&limit=20
```

## Important Notes

1. **Case Sensitivity**: URLs are case-sensitive
2. **Multiple Facets**: Same parameter can be used multiple times for multiple selections
3. **URL Encoding**: Use `+` for spaces in query parameters
4. **Maximum Results**: `limit` parameter max value is 100
5. **Language Codes**: Use 3-letter codes for languages
6. **City Names**: Must be in UPPERCASE for filtering
7. **Subject Hierarchy**: Use `>` separators and `+` for spaces
8. **Subject Paths**: Always use Turkish terminology for subject filters (see tables above)

## Response Format

The API returns JSON with structure:

```json
{
  "data": [...],
  "page": 1,
  "size": 20,
  "totalElements": 150,
  "totalPages": 8
}
```

Each publication includes:
- `id` - Unique identifier
- `title` - Publication title
- `authors` - Author list
- `year` - Publication year
- `journalName` - Journal name
- `doi` - DOI (if available)
- `abstract` - Abstract text
- `citationCount` - Number of citations
- `keywords` - Keywords list
