# BLOB ROLL - Game Design Document

## 1. Concept (1 cümle)
Jöle gibi sallanan bir topu parmak sürtmesiyle deliklere yuvarlayarak seviyeleri tamamla.

## 2. Core Loop
- Top sürekli hareket eder (sağa doğru sabit hız)
- Parmağı sürükleyerek topun hızını/yönünü kontrol et (friction-based)
- Platformda dönen delikler var - doğru sırayla deliklere düş
- Tüm deliklere düş = seviye tamam ✓
- Yanlış delik = can kaybı ❌
- 3 can = oyun biter

## 3. Session Loop
- Her seviye: 30-60 saniye
- Hız kademeli artar
- 10 seviyede 1 boss (dönen platform hızlanır)

## 4. Monetization
- Reklam: 1 can = 30sn izle
- Deste göster (opsiyonel)

## 5. Retention
- Günlük ödül (1 ücretsiz can)
- Seviye atlama basamakları
- Leaderboard

## 6. UI/UX
- Minimalist neon-sıvı hissi
- Blob: şeffaf jöle, içinde parçacıklar
- Arka plan: koyu grid + neon parçacıklar
- Delik: parlak halka, doğru sırada yanacak

## 7. Controls
- Desktop: Mouse drag
- Mobile: Touch drag
- Yatay sürtme = hız kontrolü
- Dikey açı = yön kontrolü

## 8. Tech
- Engine: Unity 2022 LTS (3D)
- Build: Android + iOS
- Assets: MinIO s3://assets3d/asset-library/blob-roll/
- Resolution: 1080x1920 (portrait)

## 9. Asset List
| File | Description |
|------|-------------|
| blob.glb | Ana jöle top (şeffaf jel material) |
| hole.glb | Düşülecek delik (döner platform üstünde) |
| platform.glb | Döner platform parçası |
| bg_particle.png | Arka plan parçacık dokusu |
| blob_trail.png | Jöle izi efekti |

## 10. Scene Structure
- MainMenu.unity
- GamePlay.unity
- GameOver.unity
