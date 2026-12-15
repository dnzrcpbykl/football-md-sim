# Football Match-Day Simulator

<img src="docs/gorseller/kapak.png" alt="Football Match-Day Simulator. Yeşil futbol sahası çizgileri üzerinde bir simülasyon skor tabelası." width="100%">

Gerçek fikstür verisini API-Football'dan çekip PostgreSQL'e kaydeden, planlanmış maçları simüle eden ve sonuçları bir web arayüzünde gösteren tam yığın bir prototip.

**Node.js · Express · PostgreSQL · Next.js · Prototip aşamasında**

Simülasyon şimdilik skorları rastgele üretiyor; takım gücüne dayalı bir model sıradaki adım.

## Öne çıkan özellikler

| Bölüm | İçerik |
| --- | --- |
| **Fikstür içe aktarma** | Türkiye 1. Lig 2023/24 sezonunun tüm maçları; takımlar, fikstür ve maç kayıtları tek işlemde (transaction) yazılır |
| **Maç simülasyonu** | Durumu planlanmış olan maçlara ilk yarı ve maç sonu skoru üretir |
| **Maç detayı** | Skor, devre sonucu ve maç olayları; sayfa 5 saniyede bir kendini yeniler |
| **Gerçek istatistikler** | Seçilen maçın istatistikleri API-Football'dan anlık çekilir |

## Nasıl çalışır

```mermaid
flowchart LR
    API[(API-Football)] -- fikstür --> IMP[importFixtures.ts]
    IMP --> DB[(PostgreSQL<br/>teams · fixtures · matches)]
    DB <--> BE[Express API<br/>:4000]
    API -- istatistik --> BE
    BE <--> FE[Next.js<br/>:3000]
```

| Yöntem | Yol | Açıklama |
| --- | --- | --- |
| `GET` | `/api/fixtures` | Tüm fikstür, tarih sırasıyla |
| `GET` | `/api/match/:id` | Maç skoru ve takımlar |
| `GET` | `/api/match/:id/stats` | Maç istatistikleri (API-Football) |
| `POST` | `/api/simulate` | Planlanmış maçları simüle eder |
| `GET` | `/api/ping` | Sağlık kontrolü |

## Yol haritası

- [ ] Takım gücüne ve geçmiş sonuçlara dayalı simülasyon modeli
- [ ] Puan durumu tablosu
- [ ] Veritabanı şeması için migration dosyası
- [ ] Arayüz tasarımı ve backend adresinin ortam değişkeninden okunması

<details>
<summary><b>Geliştirme</b></summary>

<br>

**Gereksinimler:** Node.js 20+, PostgreSQL ve bir [API-Football](https://www.api-football.com/) anahtarı

`backend/.env.example` dosyasını `backend/.env` olarak kopyalayıp doldur:

| Değişken | Açıklama |
| --- | --- |
| `PORT` | Sunucu portu (varsayılan `4000`) |
| `DATABASE_URL` | PostgreSQL bağlantı adresi |
| `API_FOOTBALL_KEY` | API-Football anahtarı |

```bash
# Backend
cd backend
npm install
npx ts-node src/importFixtures.ts   # fikstürü bir kez içe aktar
npm run dev                         # http://localhost:4000

# Frontend (ayrı terminalde)
cd frontend
npm install
npm run dev                         # http://localhost:3000
```

Veritabanında `teams`, `fixtures` ve `matches` tabloları bulunmalı; sütunlar `importFixtures.ts` içindeki sorgularda görülebilir.

</details>

---

<sub>**English** · A full-stack prototype: an Express + TypeScript backend imports Turkish 1. Lig 2023/24 fixtures from API-Football into PostgreSQL, `POST /api/simulate` fills in scores for scheduled matches (random for now), and a Next.js frontend lists fixtures and shows match details with live statistics.</sub>

<sub>Geliştirici: [Namo Yazılım](https://github.com/dnzrcpbykl)</sub>
