# ⚽ Football Match-Day Simulator

Gerçek fikstür verisini [API-Football](https://www.api-football.com/)'dan çekip PostgreSQL'e kaydeden, planlanmış maçları simüle eden ve sonuçları bir Next.js arayüzünde gösteren tam yığın (full-stack) bir prototip.

*A full-stack prototype that imports real fixtures from API-Football, simulates scheduled matches and shows them in a Next.js UI. — English summary below.*

> **Durum:** Prototip. Simülasyon şu an skorları rastgele üretiyor (0–4 gol) ve örnek bir olay ekliyor; takım gücüne dayalı bir model henüz yok.

## Özellikler

- **Fikstür içe aktarma** — Türkiye 1. Lig (lig ID `204`) 2023/24 sezonunun tüm maçlarını API-Football'dan çekip `teams`, `fixtures` ve `matches` tablolarına tek bir transaction içinde yazar.
- **Maç simülasyonu** — Durumu `SCHEDULED` olan maçlara ilk yarı ve maç sonu skoru üretir.
- **Maç detayı** — Skor ve takımlarla birlikte maç sayfası.
- **Gerçek istatistikler** — Bir maçın istatistiklerini API-Football'dan anlık çeker.

## Teknolojiler

| Katman | Kullanılanlar |
|---|---|
| Backend | Node.js, Express 5, TypeScript, `pg`, `axios`, `dotenv` |
| Veritabanı | PostgreSQL |
| Frontend | Next.js 16, React 19, Tailwind CSS 4 |
| Veri kaynağı | API-Football v3 |

## Proje yapısı

```
backend/
└── src/
    ├── index.ts           # Express sunucusu ve API uçları
    ├── db.ts              # PostgreSQL bağlantı havuzu
    ├── importFixtures.ts  # API-Football → veritabanı içe aktarma
    ├── simulate.ts        # Maç simülasyonu
    └── stats.ts           # Maç istatistiklerini API-Football'dan çekme
frontend/
└── app/
    ├── page.tsx           # Fikstür listesi + "Simüle et" butonu
    └── match/[id]/page.tsx  # Maç detay sayfası
```

## Kurulum

### Gereksinimler

- Node.js 20+
- PostgreSQL
- Bir [API-Football](https://www.api-football.com/) anahtarı

### 1. Backend

`backend/.env.example` dosyasını `backend/.env` olarak kopyalayıp doldur:

| Değişken | Açıklama |
|---|---|
| `PORT` | Sunucu portu (varsayılan `4000`) |
| `DATABASE_URL` | PostgreSQL bağlantı adresi, ör. `postgres://kullanici:sifre@localhost:5432/football` |
| `API_FOOTBALL_KEY` | API-Football anahtarın |

Veritabanında `teams`, `fixtures` ve `matches` tabloları bulunmalı (sütunlar `importFixtures.ts` içindeki sorgularda görülebilir).

```bash
cd backend
npm install
npx ts-node src/importFixtures.ts   # fikstürleri içe aktar (bir kez)
npm run dev                         # http://localhost:4000
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev                         # http://localhost:3000
```

Frontend, backend'e `http://localhost:4000` üzerinden bağlanır.

## API uçları

| Yöntem | Yol | Açıklama |
|---|---|---|
| `GET` | `/api/ping` | Sunucunun çalıştığını kontrol eder |
| `GET` | `/api/fixtures` | Tüm fikstürleri tarih sırasıyla döner |
| `GET` | `/api/match/:id` | Tek bir maçın skor ve takım bilgisi |
| `GET` | `/api/match/:id/stats` | Maç istatistikleri (API-Football) |
| `POST` | `/api/simulate` | Planlanmış maçları simüle eder |

## Yol haritası

- [ ] Takım gücüne / geçmiş sonuçlara dayalı simülasyon modeli
- [ ] Veritabanı şeması için migration dosyası
- [ ] Puan durumu tablosu
- [ ] Backend adresini ortam değişkeninden okuma (frontend)

---

## English

A full-stack prototype: an Express + TypeScript backend imports the 2023/24 Turkish 1. Lig fixtures from API-Football into PostgreSQL, a `POST /api/simulate` endpoint fills in scores for scheduled matches (currently random), and a Next.js frontend lists fixtures and shows match details with live statistics from API-Football. See the setup steps above: create `backend/.env` with `PORT`, `DATABASE_URL` and `API_FOOTBALL_KEY`, run the import once, then start the backend (`:4000`) and the frontend (`:3000`).
