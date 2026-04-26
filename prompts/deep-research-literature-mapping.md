# Deep Research: Literatür Haritalama Prompt'u

**Amaç:** Herhangi bir araştırma sorusu için keşif amaçlı literatür haritası oluşturma.  
**Kullanım:** Claude Deep Research, ChatGPT Deep Research, Gemini Deep Research veya benzeri araçlarda kullanılabilir.  
**Dil:** Türkçe (çıktı dili araştırma sorusunun diline göre değiştirilebilir)

---

## Prompt

```
Aşağıdaki araştırma sorusu için Deep Research kullanarak yalnızca keşif amaçlı bir literatür haritalaması yap.

ARAŞTIRMA SORUSU:
[Buraya kendi sorunu yaz]

Şu yapıda çalış:

1. Bu konuda son yıllardaki ana temaları (5–7 tema) çıkar.

2. Sık atıf alan veya etkili görünen araştırmacıları / ekipleri listele.

3. Öne çıkan metodolojik yaklaşımları ayır:
   - nicel
   - nitel
   - derleme / meta-analiz
   - deneysel çalışmalar

4. Bu alan için "araştırma boşlukları" olabilecek potansiyel konuları öner.

5. Her kaynak için şunları ver:
   - Tam başlık
   - Yazar(lar)
   - Yıl
   - Dergi
   - DOI (varsa zorunlu ekle)
   - URL veya yayıncı bağlantısı

Kritik kural:
- Hiçbir kaynak uydurma üretme.
- DOI'sinden emin olmadığın hiçbir makaleyi ekleme.
- Emin değilsen "belirsiz" diye işaretle.

Literatür review yazma.
Makale yazma.
Benim yerime sentezleyip sonuç üretme.

Bunun yerine sadece:
- keşif haritası üret
- okunacak çekirdek kaynak havuzu öner
- alanın dilini ve yapısını görünür kıl

En sonda şu başlıkla ayrı bölüm ver:

"Verification Checklist"
Bu kaynakları DOI / Crossref / publisher üzerinden doğrulamak için nasıl kontrol etmem gerektiğini adım adım yaz.
```

---

## Kullanım Notları

- `[Buraya kendi sorunu yaz]` kısmını kendi araştırma sorunuzla değiştirin.
- İngilizce araştırma için prompt'u İngilizce'ye çevirmeniz daha iyi sonuç verebilir.
- Prompt, AI'ın sentez/yorum üretmesini engelleyerek **sadece harita** çıkarmasını sağlar.
- "Verification Checklist" bölümü, AI halüsinasyonlarına karşı doğrulama adımları sunar.

## Neden Bu Yapı?

| Özellik | Neden |
|---------|-------|
| Tema çıkarma | Alanın büyük resmini görmek için |
| Araştırmacı listesi | Kimi takip etmeli, kiminle işbirliği potansiyeli var |
| Metodolojik ayrım | Kendi çalışmanızın metodolojik boşluğunu bulmak için |
| Araştırma boşlukları | Tez/makale konusu keşfi için |
| DOI zorunluluğu | Uydurma referans riskini azaltmak için |
| Sentez yasağı | AI'ın sizin yerinize düşünmesini engellemek için |
| Verification Checklist | Her kaynağı bağımsız doğrulama alışkanlığı için |

---

*Bu prompt [AI Goodies](https://github.com/gandurian/AI_Goodies) koleksiyonunun bir parçasıdır.*


---
Annotations: 0,2537 SHA-256 3c826e0d47aab736522da836e82db5cbc0e983513b9be9f4e22d85f1c1edf2c0
&Claude: 0,2537
...