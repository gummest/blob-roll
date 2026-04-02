# BLOB ROLL - Developer Handoff

## Proje Bilgisi
- **Proje:** blob-roll
- **Konum:** `/data/workspace/games/blob-roll/`
- **Tür:** Hyper Casual Mobile Game
- **Engine:** Unity 2022 LTS (3D)

## Oyun Özeti
Jöle gibi sallanan bir topu parmak sürtmesiyle deliklere yuvarlayarak seviyeleri tamamla.
- Top sürekli hareket eder (sağa doğru)
- Parmağı sürükleyerek hız/yön kontrolü
- Dönen platform üstünde delikler var
- Tüm deliklere doğru sırayla düş = seviye tamam
- Yanlış delik = can kaybı
- 3 can = oyun biter

## Assets (MinIO)
` s3://assets3d/asset-library/blob-roll/`

| Dosya | Açıklama |
|-------|----------|
| blob.glb | Ana jöle top (şeffaf jel) |
| hole.glb | Delik/çukur halkası |
| platform.glb | Platform parçası |
| bg_particle.png | Arka plan doku |
| blob_trail.png | İz efekti |

## GDD
`/data/workspace/games/blob-roll/GDD.md` adresinde.

## Görev Listesi

### 1. Unity Proje Scaffold
- Yeni Unity 3D projesi oluştur (Android + iOS)
- Projeyi `/data/workspace/games/blob-roll/` içine kur
- Asset import: MinIO'dan blob.glb, hole.glb, platform.glb indir → Assets/Models/
- Texture import: bg_particle.png, blob_trail.png → Assets/Textures/

### 2. Scene Oluştur
- MainMenu.unity
- GamePlay.unity  
- GameOver.unity

### 3. Script Yapısı
```
Assets/Scripts/
  BlobController.cs    - Jöle top kontrolü, sallanma efekti
  PlatformController.cs - Dönen platform, delik yönetimi
  GameManager.cs        - Seviye, can, skor yönetimi
  UIManager.cs          - UI (menü, oyun içi, game over)
  InputHandler.cs       - Touch/mouse input
  AudioManager.cs       - Ses efektleri (varsa)
```

### 4. İlk Build Hedefi
- Android APK build (minimum)
- iOS build (opsiyonel)

## Tech Notları
- Resolution: 1080x1920 (portrait)
- Target: Mobile (touch-first)
- Core loop: 30-60 sn / seviye

## İletişim
- Team Lead: `/data/workspace/team-lead/`
- Memory: `/data/workspace/team-lead/MEMORY.md`

---

**Başla:** Unity projesi kurulumu → GDD oku → Scripts yaz → Test scene → Build