# 🎵 Interactive MIDI Sheet Music Reader — Proje Planı

## Proje Özeti

Kullanıcıların MIDI dosyalarını seçerek notalarını görebildiği, senkronize enstrüman sesi ile çalabildiği ve otomatik sayfa çevirme özelliği olan interaktif bir web uygulaması.

---

## Tech Stack

### Frontend
| Katman | Teknoloji | Neden |
|--------|-----------|-------|
| UI Framework | **React + TypeScript** | Component mimarisi, tip güvenliği |
| Bundler | **Vite** | Hızlı geliştirme, küçük bundle |
| Styling | **Tailwind CSS** | Hızlı UI, responsive |
| State Yönetimi | **Zustand** | Hafif, basit global state |

### Müzik & Nota Render
| Görev | Teknoloji | Neden |
|-------|-----------|-------|
| Dosya Formatı | **MusicXML (.musicxml / .xml)** | MIDI'ye kıyasla daha zengin nota ve porte bilgisi (slurs, staves, dynamics) |
| Nota Render | **OpenSheetMusicDisplay (OSMD)** | MusicXML'i doğrudan okuyup (VexFlow tabanlı) kusursuz render eder |
| Ses Sentezi | **Tone.js + Soundfont-Player** | Gerçekçi enstrüman sesi |
| Zamanlama | **Web Audio API** (Tone.js üzerinden) | Düşük gecikme, precis zamanlama |

### Backend (Opsiyonel - Faz 2)
| Katman | Teknoloji | Neden |
|--------|-----------|-------|
| API | **Node.js + Express** veya **Next.js API Routes** | MIDI dosya yönetimi, kullanıcı koleksiyonu |
| Veritabanı | **SQLite / PostgreSQL** | Şarkı metadata, kullanıcı tercihleri |
| Dosya Depolama | **Local FS veya S3** | MIDI dosyaları |

### AI Entegrasyonu (Claude API)
| Görev | Model | Kullanım |
|-------|-------|---------|
| Parça analizi | `claude-sonnet-4-20250514` | Şarkı hakkında teori analizi, zorluk tahmini |
| Parmak pozisyonu önerisi | `claude-sonnet-4-20250514` | Kullanıcının enstrümanına göre fingering önerisi |
| Pratik önerisi | `claude-sonnet-4-20250514` | Hangi bölümü tekrar çalışmalısın? |

---

## Mimari Diyagram

```
┌─────────────────────────────────────────────────┐
│                  React App                       │
│                                                  │
│  ┌──────────┐   ┌──────────┐   ┌─────────────┐ │
│  │ Song     │   │ Sheet    │   │ Playback    │ │
│  │ Library  │──▶│ Viewer   │◀──│ Controller  │ │
│  └──────────┘   └────┬─────┘   └──────┬──────┘ │
│                      │                │         │
│              ┌───────▼──────┐  ┌──────▼──────┐  │
│              │  VexFlow     │  │  Tone.js    │  │
│              │  (Notalar)   │  │  (Ses)      │  │
│              └───────┬──────┘  └──────┬──────┘  │
│                      │                │         │
│              ┌───────▼────────────────▼──────┐  │
│              │     @tonejs/midi Parser        │  │
│              │   + Auto-Scroll Engine         │  │
│              └───────────────────────────────┘  │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │         Claude API (AI Asistan)          │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

---

## Özellikler & Kilometre Taşları

### 🏁 Faz 1 — Temel (MVP)
**Hedef: Çalışan bir demo**

- [ ] **1.1** Proje kurulumu (Vite + React + TypeScript + Tailwind)
- [x] **1.2** MusicXML dosyası yükleme ve render etme (`OpenSheetMusicDisplay`)
- [x] **1.3** Nota render — Çok sesli / çift porte (OSMD otomatik halleder)
- [x] **1.4** Şarkı çalma — OSMD imlecini temel alarak ses sentezi (`Tone.js` + piano soundfont)
- [x] **1.5** Aktif notayı highlight etme (OSMD cursor ile)
- [x] **1.6** Play / Pause / Stop kontrolleri

**Çıktı:** MusicXML yükle → Notaları gör → Çal → Cursor track

---

### 🚀 Faz 2 — Sayfa Takibi & UX
**Hedef: Otomatik sayfa çevirme + güzel UI**

- [ ] **2.1** Çok sayfalı nota render (uzun parçalar için sayfalama)
- [ ] **2.2** **Auto-scroll engine** — aktif notanın konumunu takip et
- [ ] **2.3** **Otomatik sayfa çevirme** — sayfa sonuna gelince smooth geçiş
- [ ] **2.4** Tempo (BPM) kontrolü — yavaşlat/hızlandır
- [ ] **2.5** Şarkı kütüphanesi UI (seçim ekranı, kategoriler)
- [ ] **2.6** Treble + Bass clef (piyano için iki porte)
- [ ] **2.7** **Pratik Modu (Follow Me)** — Mikrofon girişiyle pitch detection yap ve doğru nota çalınana kadar bekle.

**Çıktı:** Kullanıcı çalarken uygulama onu takip eder

---

### 🎼 Faz 3 — Enstrüman & Gelişmiş Özellikler
**Hedef: Çok enstrümanlı destek + pratik modu**

- [ ] **3.1** Birden fazla enstrüman sesi (violin, guitar, flute, vs.)
- [ ] **3.2** Transpoz kontrolü (tonu değiştirme)
- [ ] **3.3** Loop bölgesi — belirli bölümü tekrar çalma
- [ ] **3.4** Metronom görseli
- [ ] **3.5** Nota isimlerini göster/gizle toggle
- [ ] **3.6** Zorluk seviyesi göstergesi

---

### 🤖 Faz 4 — Claude AI Entegrasyonu
**Hedef: Akıllı müzik asistanı**

- [ ] **4.1** Parça analizi — Claude ile teori analizi (tonalite, form, ritim)
- [ ] **4.2** Zorluk tahmini — hangi bölümler zor?
- [ ] **4.3** Parmak pozisyonu (fingering) önerisi
- [ ] **4.4** Pratik planı — "Bu bölümü tekrar çalış" önerisi
- [ ] **4.5** Sohbet arayüzü — kullanıcı soru sorabilir

---

## Kritik Teknik Notlar

### Auto-Scroll Mantığı
```
1. Her nota render edildiğinde VexFlow'dan piksel koordinatı al
2. Tone.js Transport'un current time'ını izle (requestAnimationFrame)
3. Aktif notanın Y koordinatını hesapla
4. Sayfa yüksekliğinin %75'ini geçtiyse → sayfa çevir (smooth scroll)
5. Geçiş animasyonu: CSS transition ile yumuşak
```

### Data Pipeline
```
MusicXML File (.xml / .mxl / .musicxml)
    ↓ OpenSheetMusicDisplay (OSMD)
OSMD internal GraphicSheet
    ↓ OSMD Renderer
SVG output in browser
    ↓
Tone.js Audio Pipeline reads Playback Events from OSMD
```

### Claude API Kullanım Örneği
```javascript
// Parça analizi için
const response = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "claude-sonnet-4-20250514",
    max_tokens: 1000,
    messages: [{
      role: "user",
      content: `Bu MIDI parçasını analiz et: ${JSON.stringify(midiData.summary)}`
    }]
  })
});
```

---

## Dosya Yapısı (Hedef)

```
src/
├── components/
│   ├── SheetViewer/       # VexFlow nota render
│   ├── Player/            # Playback kontrolleri
│   ├── Library/           # Şarkı listesi
│   └── AIAssistant/       # Claude chat arayüzü
├── hooks/
│   ├── useMidi.ts         # MIDI parsing
│   ├── usePlayback.ts     # Tone.js playback
│   └── useAutoScroll.ts   # Sayfa takibi
├── lib/
│   ├── midiParser.ts      # @tonejs/midi wrapper
│   ├── noteMapper.ts      # MIDI → VexFlow dönüşümü
│   └── claudeApi.ts       # Claude API client
├── store/
│   └── playerStore.ts     # Zustand global state
└── data/
    └── songs/             # Örnek MIDI dosyaları
```

---

## Başlangıç Adımı

**İlk olarak Faz 1.1'den başlayacağız:**

```bash
npm create vite@latest midi-reader -- --template react-ts
cd midi-reader
npm install @tonejs/midi tone vexflow zustand
npm install -D tailwindcss
```

---

## Notlar

- VexFlow v4+ kullanılmalı (modern API)
- Tone.js v14+ (Web Audio API uyumlu)
- Soundfont dosyaları CDN'den yüklenebilir (MIDI.js soundfonts)
- Claude API key frontend'de kullanılmamalı → proxy route üzerinden
