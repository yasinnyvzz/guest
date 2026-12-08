# EJDERHA kaydırmalı gönderi (Fokus+ kolaj)

**Haber:** ASELSAN: EJDERHA seri üretimde, 2027'de TSK envanterine girecek
**Kaynak:** ASELSAN Genel Müdürü Ahmet Akyol'un Al Jazeera Net röportajı (8 Aralık)
**Kanca sorusu:** Mermisi yok. Dronu nasıl düşürüyor?
**Cevap (son slayt):** Elektromanyetik dalgayla, dronun elektroniğini hedefleyerek. Atış başına maliyeti neredeyse sıfır.

8 slayt, her biri 1080 × 1350. Çerçeveleri yan yana, aralarında boşluk bırakmadan diz. 2→3 ve 4→5 geçişlerinde birer kâğıt şerit iki slayta taşsın, kaydırmayı çeksin.

---

## 1. Hazırlık: gerçek fotoğraflar (ChatGPT'ye ÇİZDİRİLMEZ)

| # | Ne | Nereden | Hangi slayt |
|---|----|---------|-------------|
| F1 | EJDERHA sistemi, 51. yıl gösterim sahasında | ASELSAN basın görseli (haberdeki 1. foto) | 1, 3 |
| F2 | Ahmet Akyol, EJDERHA anteni önünde | ASELSAN basın görseli (haberdeki 2. foto) | 2 |
| F3 | KORKUT namlulu hava savunma sistemi | ASELSAN basın görseli | 4 |

Her fotoğrafa aynı işlem: Figma'ya at → "Remove background" → Doygunluk −100, Kontrast +20 → üstüne Kütüphane'deki halftone PNG (Multiply, %40) → 8 px krem kontur + gölge (Y 12, bulanıklık 24, siyah %30).

Önce İndirilenler › Envanter Tasarım Kütüphanesi'ne bak: dron, radar, ok, halka kesikleri hazırsa yeniden üretme.

---

## 2. ChatGPT komutları

Her komutun başındaki `[STYLE]` yerine şu bloğu aynen yapıştır:

```
STYLE: editorial paper-collage in the style of Vox explainers. Flat matte construction-paper backgrounds in muted cream (#EFE6D2), dusty blue (#3E6E8E), mustard (#D9A532) and brick red (#B8432F). Torn paper edges with visible white fibres, subtle paper grain, halftone dot texture, faint blueprint grid lines and crosshair marks. Black-and-white halftone photo cutouts with a thin cream sticker border and a soft drop shadow. No gradients, no 3D render, no glossy look, no text, no letters, no logos, no watermarks.
```

### Zemin plakaları (4 tane, 8 slayta yeter)

**Z1, kapak + slayt 2:**
```
[STYLE] Create a vertical 4:5 background plate (1080x1350) for a carousel slide about a microwave weapon that stops drones without bullets. Layered torn paper sheets: dusty blue top two thirds like an evening sky, cream torn band at the bottom, a brick-red torn strip running down the right edge, a large mustard circle half hidden behind paper on the left. Faint concentric wave rings radiating from the lower centre, drawn as thin pencil arcs. Keep the top 25% and the centre mostly empty for headline text and cutouts. No objects in the foreground.
```

**Z2, slayt 3 + 4 (nasıl çalışır / maliyet):**
```
[STYLE] Create a vertical 4:5 background plate (1080x1350) for an explainer slide about radar detection range. Cream paper base with a faint blueprint grid, three large thin concentric range circles drawn in dusty blue pencil centred low in the frame, a mustard torn paper strip across the top, a small brick-red torn corner at bottom left. Keep the top 25% and the centre mostly empty for headline text and cutouts. No objects in the foreground.
```

**Z3, slayt 5 + 6 (kablolu dron / kronoloji):**
```
[STYLE] Create a vertical 4:5 background plate (1080x1350) for a carousel slide about fibre-optic guided drones. Mustard paper base, a cream torn sheet covering the middle diagonally, a dusty blue torn band at the bottom, a thin brick-red torn line running horizontally across the middle like a timeline. Only a faint silhouette hint of a field with a tree line in the background. Keep the top 25% and the centre mostly empty for headline text and cutouts. No objects in the foreground.
```

**Z4, slayt 7 + 8 (ASTRALINK / kapanış):**
```
[STYLE] Create a vertical 4:5 background plate (1080x1350) for a carousel slide about a military satellite constellation. Dark charcoal paper base (#2B2B2B) with a faint white star speckle, a dusty blue torn arc at the bottom like the curve of the Earth, thin cream pencil orbit lines crossing the frame, a small mustard circle at top left. Keep the top 25% and the centre mostly empty for headline text and cutouts. No objects in the foreground.
```

### Kesik sayfaları (şeffaf PNG)

**K1, dronlar ve savunma:**
```
[STYLE] Create a sticker sheet on a fully TRANSPARENT background, 1254x1254 PNG. Separate, non-overlapping paper cutouts with clear space between them, each with a thin white cut edge: 1) small generic quadcopter drone seen from below, 2) the same quadcopter tilted and falling with a little smoke puff, 3) a group of five tiny generic quadcopters flying in formation, 4) a generic ground radar dish on a tripod, 5) a coil of thin fibre-optic cable on a spool, 6) a set of three curved wave arcs like a radio signal. Black-and-white halftone photo style, no text.
```

**K2, maliyet ve süsler:**
```
[STYLE] Create a sticker sheet on a fully TRANSPARENT background, 1254x1254 PNG. Separate, non-overlapping paper cutouts with clear space between them, each with a thin white cut edge: 1) a short stack of US dollar banknotes seen at an angle with no readable text, 2) a single empty bullet casing, 3) a generic small missile silhouette, 4) a red paper arrow, 5) a red paper hand-drawn circle ring, 6) a blank torn cream paper label, 7) a blank round red rubber stamp. Black-and-white halftone photo style except the red items, no text.
```

**K3, uydu:**
```
[STYLE] Create a sticker sheet on a fully TRANSPARENT background, 1254x1254 PNG. Separate, non-overlapping paper cutouts with clear space between them, each with a thin white cut edge: 1) a generic small flat-panel satellite with two solar wings, 2) the same satellite from a three-quarter angle, 3) a rocket lifting off with a smoke trail, 4) a small ground station dish antenna. Black-and-white halftone photo style, no text.
```

Kesikler tek görselde gelirse Figma'da her birini kırp (Görüntü › Kırp). Arka plan şeffaf gelmediyse "Remove background" eklentisi.

---

## 3. Slayt slayt Figma tarifi

Tüm slaytlarda: sağ üstte Envanter "E" amblemi ≈90 px, aynı yerde. Yazılar kenardan 64 px içeride, alt 120 px boş. Yazı tipi Barlow Condensed (başlık ExtraBold 88–110 px, gövde SemiBold 40–46 px). Etiketler kelime kelime ayrı kutu, hafif eğik (−2° / +3°). Krem kutuda siyah harf, kırmızı (#E8112A) kutuda beyaz harf.

```
SLAYT 1 — Kapak (soru)
Zemin: Z1
Ana görsel: F1 (EJDERHA) ortada büyük, genişliğin ~%80'i, alt yarıda. Üstünde K1-1 dron, sağ üst köşeye yakın, K1-6 dalga arkları sistemden drona doğru.
Yazı: "MERMİSİ" · "YOK." / "DRONU" · "nasıl" · "DÜŞÜRÜYOR?"
Vurgu: YOK (kırmızı kutu)
Süs: sağ altta büyük kırmızı "?" damgası (K2-7 üstüne Figma'da "?"), drona K2-5 kırmızı halka.
```

```
SLAYT 2 — Haber
Zemin: Z1 (sağa kaydırılmış hâli, kırmızı şerit slayt 3'e taşsın)
Ana görsel: F2 (Akyol, anten önünde) sol alt, yüksekliğin ~%55'i.
Yazı: "EJDERHA" · "SERİ ÜRETİMDE" / "ASELSAN Genel Müdürü Akyol: 2027'de TSK envanterine girmesi planlanıyor."
Vurgu: 2027 (kırmızı kutu, gövdeden ayrı büyük etiket)
Süs: K2-6 krem etiket üstünde "AKYOL" küçük isim kartı, fotoğrafa K2-4 okla bağlı.
```

```
SLAYT 3 — Nasıl çalışır (Ürün düzeni)
Zemin: Z2
Ana görsel: F1 sol altta orta boy. Sağ üstte K1-1 dron.
Yazı: "NASIL" · "ÇALIŞIR?" / üç küçük numaralı etiket, oklarla sırayla:
  1 RADAR GÖRÜR · 2 KAMERA İZLER · 3 DALGA ELEKTRONİĞİ VURUR
Alt etiketler (range çemberlerinin üstüne): "TESPİT: 4,5–5 KM" ve "ETKİSİZLEŞTİRME: ~1 KM"
Vurgu: ~1 KM
Süs: K1-4 radar 1 numaranın yanında, K1-6 dalga arkları sistemden drona.
```

```
SLAYT 4 — Maliyet (Karşılaştırma düzeni)
Zemin: Z2, ortadan yırtık kâğıtla ikiye bölünmüş (sol krem, sağ dusty blue)
Ana görsel: Sol: F3 KORKUT + K1-1 dron + K2-1 dolar destesi. Sağ: F1 küçük + K1-6 dalga.
Yazı: Sol başlık "MERMİYLE" / "Bir dronu düşürmek: ~10 bin dolar". Sağ başlık "DALGAYLA" / "Mermi, füze bitmiyor."
Vurgu: NEREDEYSE SIFIR (sağ tarafta kırmızı büyük etiket)
Süs: K2-2 boş kovan solda, sağda üstü çizili "MÜHİMMAT" etiketi. Kırmızı şerit slayt 5'e taşsın.
```

```
SLAYT 5 — Kablolu dron (Sorun düzeni)
Zemin: Z3
Ana görsel: K1-1 dron ortada, arkasından yere uzanan K1-5 fiber kablo (Figma'da kalem aracıyla kabloyu uzat).
Yazı: "KABLOLU" · "DRON" / "Komutu kablodan alıyor, karıştırıcı işe yaramıyor. EJDERHA doğrudan devresini hedefliyor."
Vurgu: KARIŞTIRICI (üstü kalın kırmızı çizgiyle çizili etiket: "KARIŞTIRICI ~~ETKİLİ~~")
Süs: Altta küçük krem not: "Kasım gösterimi: 2 kablolu dron, ~1.000 m'den."
```

```
SLAYT 6 — Kronoloji (Liste düzeni)
Zemin: Z3 (kırmızı yatay şerit zaman çizgisi olur)
Ana görsel: Çizgi üstünde 4 küçük kesik, eşit aralıklı: F1 küçük · K1-3 dron sürüsü · K1-2 düşen dron · K2-7 kırmızı damga
Yazı: "GÖSTERİMDEN" · "SERİ ÜRETİME" / altlarında tek satır etiketler:
  EKİM — Ateş Serbest'te sahada
  15 KASIM — 51 dron, saniyeler içinde (ASELSAN açıklaması)
  23 KASIM — Erdoğan videoyu paylaştı
  8 ARALIK — Seri üretim açıklandı
Vurgu: 51 DRON
Süs: noktalar arası K2-4 küçük oklar.
```
Not: Ateş Serbest'in kesin günü haberde yok, o yüzden yalnızca "EKİM" yazıyor.

```
SLAYT 7 — Bonus: ASTRALINK (Ürün düzeni)
Zemin: Z4
Ana görsel: K3-1 ve K3-2 uydular yörünge çizgileri üstünde, sol altta K3-3 roket.
Yazı: "SIRADA" · "ASTRALINK" / "198 uyduluk askerî ağ. Fırlatmalar 2028'de başlıyor."
Vurgu: 198 UYDU
Süs: krem etiket "ŞİFRELİ · BAĞIMSIZ", K2-4 okla uyduya.
```

```
SLAYT 8 — Kapanış (cevap)
Zemin: Z4 koyu kömür kâğıt (uydu çizgileri silik)
Ana görsel: büyük kırmızı cevap damgası ortada, amblem ortada üstte.
Yazı: "CEVAP:" · "ELEKTROMANYETİK DALGA" / "Dronun elektroniğini hedefliyor. Atış başına maliyet neredeyse sıfır."
Alt: "Siz ne düşünüyorsunuz?" · "YORUMLARA YAZ"
Vurgu: NEREDEYSE SIFIR
Süs: kırmızı ENVANTER kelime markası + ENVANTERMEDYA.COM.
Künye (alt köşe, 18 px büyük harf): GÖRSEL: ASELSAN · ZEMİN VE ÇİZİMLER: YAPAY ZEKÂ
```

---

## 4. Caption

```
Mermisi yok, füzesi yok. Peki EJDERHA dronu nasıl düşürüyor? 👇

ASELSAN Genel Müdürü Ahmet Akyol, yüksek güçlü elektromanyetik İHA savunma sistemi EJDERHA'nın seri üretime geçtiğini ve 2027'de TSK envanterine girmesinin planlandığını açıkladı. Sistem dronları 4,5–5 km'den tespit ediyor, yaklaşık 1 km'den elektroniğini hedefleyerek etkisiz hâle getiriyor. Akyol'a göre atış başına maliyet neredeyse sıfır ve sistem fiber kablolu dronlara karşı da etkili.

Sizce elektromanyetik silahlar dron savaşının dengesini değiştirir mi? Yorumlara yazın.

Kaynak: Al Jazeera Net röportajı
Görsel: ASELSAN · Zemin ve çizimler: yapay zekâ

#ASELSAN #EJDERHA #SavunmaSanayii #HavaSavunma #İHA
```

---

## 5. Dikkat edilecekler (haberin verdiği sınırlar)

- "Dünyada ilk" iddiası Akyol'un sözü. Slayta koyarsan "Akyol'a göre" diye ver. Planda koymadım.
- 51 dron sonucu ASELSAN açıklaması, bağımsız test yok. Slayt 6'da parantez bunun için.
- Sipariş miktarı, teslimat takvimi ve hangi kuvvete gideceği açıklanmadı. Hiçbir slaytta rakam uydurma.
- İhracat sözleşmesi yok. "Yurt dışından talep var" denebilir, ülke adı yok.
- Ondalıkta virgül: 4,5 km. Türk bayraklı parça varsa aynalama.

## 6. Teslim kontrol listesi
- [ ] Kapakta soru, son slaytta cevap
- [ ] Her slayt tek fikir, ≤ 2 cümle
- [ ] EJDERHA, Akyol, KORKUT gerçek ASELSAN fotoğrafı; künye yazıldı
- [ ] ChatGPT görsellerinde yazı yok
- [ ] Amblem her slaytta aynı yerde
- [ ] Figma › tüm çerçeveler › Dışa aktar › PNG 1x, 01–08 adlandır
- [ ] Meta Business Suite'te planla (07:30 ya da 21:00), "Şimdi paylaş"a basma
