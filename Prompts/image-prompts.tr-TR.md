# AI Görsel Prompt'ları — README Banner'ları

Bu kit'in `README.md` / `README.tr-TR.md`'si için üç banner görseli.
Herhangi bir yetenekli görsel modeliyle (Nano Banana Pro, Midjourney v7,
Flux, GPT-Image vb.) **geniş 16:9 banner oranında** üret, PNG olarak
`docs/images/` altına kaydet (`overview.png`, `core-features.png`,
`design-philosophy.png` — aşırı büyük çıktıyı önce
kit içinde bu işe özel bir script bulunmaz, elindeki herhangi bir görsel aracını kullan). `README.md`/`README.tr-TR.md`'deki
görsel etiketleri zaten açık; dosyalar yerine iner inmez resimler görünür.

Bu dosya **kendi başına yeterlidir** — artık paylaşılan bir temel prompt
yok. Her spec-kit tamamen kendine ait bir görsel dünyaya sahiptir; bu kit
başka bir kitin paletini, merkez nesnesini veya metaforunu asla yeniden
kullanmaz.

> **Not:** Prompt metinlerinin kendisi bilinçli olarak İngilizce
> bırakıldı — görsel üretim modelleri İngilizce'de daha tutarlı sonuç
> veriyor.

## Sanat yönetimi — "Spektrum Odası"

Bu kitin felsefesi *"Varsayılmış değil, doğrulanmış"*tır: ham metin
girer, beş uzman mercek onu aynı anda inceler ve yalnızca her mercekten
sağ çıkan şey bulgu sayılır. Görsel dil: **ışığın parçalarına ayrılıp
kanıtlandığı karanlık bir optik gözlemevi**, hacimsel ışıklı, şık ve
minimal bilim-kurgu olarak. Robot yok, maskot yok, klavye yok — saf
optik.

- **Dünya:** uçsuz karanlık bir gözlemevi odası — kristal prizmalar,
  pirinç mercek aygıtları, havada asılı cam paneller, canlı ışık
  demetleri.
- **Palet:** derin indigo/siyaha yakın boşluk; mora-cyan'a açılan
  spektruma bölünen tek bir beyaz ışın (bu kitin klasik gradyanı).
- **Stil:** şık minimal bilim-kurgu illüstrasyonu, güçlü hacimsel ışık
  hüzmeleri, cam/kristal kırılmaları, zarif negatif alan.
- **Tutarlılık:** üç görsel de aynı dünyayı ve paleti paylaşır; her biri
  farklı çekim tipi ve kamera açısı kullanır.

## Negatif Prompt (her üretime aynen yapıştır)

```
text, letters, readable words, logos, watermark, low quality, blurry,
humans, faces, robots, mascots, cartoon style, computers, screens,
keyboards, cluttered composition, rainbow of more than five colors,
different art style between images
```

## Görsel 1 — Overview (`docs/images/overview.png`)

**Yeri:** README'nin en üstü, başlık/rozetlerin altı.
**Çekim:** oda içinden geniş tanıtım planı.

**Prompt:**
```
A wide cinematic shot inside a vast dark observatory chamber: through a
narrow slit high in the domed ceiling, a single beam of white light —
woven from faintly flowing ribbon-like strands, as if made of unread
manuscript — descends and strikes a great crystal prism floating at the
chamber's center. The prism splits the beam into exactly five clean
rays across the violet-to-cyan spectrum, and each ray lands on its own
floating pane of glass, lighting up delicate etched patterns inside
that pane. Deep indigo darkness everywhere else, elegant negative
space, strong volumetric light, sleek minimal sci-fi illustration,
wide 16:9 banner composition, highly detailed refractions.
```

## Görsel 2 — Core Features (`docs/images/core-features.png`)

**Yeri:** "Temel İlkeler" bölümünün başı.
**Çekim:** prizmanın etrafında yakın yörünge planı, hafif diyagonal.

**Prompt:**
```
A close diagonal shot orbiting the floating crystal prism: five spectrum
rays leave it, and each ray passes through its own floating brass
instrument suspended in the dark — a magnifying lens that sharpens its
ray into fine detail (close analysis), a two-pan balance whose pans are
small mirrors weighing two light fragments (impartial evaluation), a
drafting compass drawing a perfect luminous arc (precise design), a
fingerprint whorl etched in glass through which the ray reveals hidden
ridge patterns (forensic reconstruction), and a small loom weaving
several thin strands of light into one strong braided thread (context
woven together). Violet-to-cyan spectrum against deep indigo, each
instrument clearly distinct in silhouette, sleek minimal sci-fi
illustration, volumetric light, wide 16:9 banner composition, highly
detailed.
```

## Görsel 3 — Design & Philosophy (`docs/images/design-philosophy.png`)

**Yeri:** "Tasarım & Felsefe" bölümünün başı.
**Çekim:** dramatik makro yakın plan, sığ alan derinliği.

**Prompt:**
```
A dramatic macro close-up: an articulated brass lens-arm holds a single
sheet of glowing manuscript up into the dark, and a stack of five
crystal lenses aligned in front of it focuses the page's scattered,
blurry shimmer into one razor-sharp point of white light on the far
side — everything that failed the lenses falls away as dim, defocused
haze around the edges of the frame. The sharp focal point is the
brightest thing in the image: clarity earned, not assumed. Deep indigo
darkness, violet-to-cyan refractions along the lens edges, shallow
depth of field, sleek minimal sci-fi illustration, wide 16:9 banner
composition, highly detailed.
```
