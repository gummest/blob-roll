# BLOB ROLL

Hyper casual game — Jelly ball rolling through holes

## Concept
Jöle gibi sallanan bir topu parmak sürtmesiyle deliklere yuvarlayarak seviyeleri tamamla.

## Core Loop
- Top sürekli hareket eder (sağa doğru sabit hız)
- Parmağı sürükleyerek topun hızını/yönünü kontrol et
- Platformda dönen delikler var - doğru sırayla deliklere düş
- Tüm deliklere düş = seviye tamam ✓
- Yanlış delik = can kaybı ❌
- 3 can = oyun biter

## Assets
Assets stored in MinIO: `s3://assets3d/asset-library/blob-roll/`

See `assets/assets.md` for manifest.

## Tech
- Engine: Unity 2022 LTS (3D)
- Build: Android + iOS
- Resolution: 1080x1920 (portrait)
