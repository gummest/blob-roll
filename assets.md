# Blob Roll - Assets List

## 3D Models
- **Blob_Jelly:** Ana jöle top karakter (şeffaf jel material)
- **Hole_Target:** Düşülecek hedef delik (döner platform)
- **Platform_Rotating:** Dönen oyun platformu
- **Platform_Static:** Sabit platform parçaları
- **Particle_Internal:** Blob içindeki parçacıklar
- **UI_Hand:** Tutorial/el göstergesi

## Textures/Sprites
- **Blob_Material:** Şeffaf jöle shader texture
- **Hole_Glow:** Delik parlaklık halkası
- **Platform_Neon:** Neon grid texture
- **Background_Grid:** Koyu grid arka plan
- **Background_Particles:** Arka plan parçacık efekti
- **UI_Elements:** Can göstergesi, seviye UI
- **Trail_Effect:** Blob hareket izi

## Audio Files
- **SFX_Blob_Roll.wav** - Jöle yuvarlanma sesi
- **SFX_Blob_Squish.wav** - Blob ezilme/deformasyon
- **SFX_Hole_Enter.wav** - Deliğe düşme sesi
- **SFX_Hole_Wrong.wav** - Yanlış delik sesi
- **SFX_Level_Complete.wav** - Seviye tamamlama
- **SFX_Game_Over.wav** - Oyun bitiş
- **BGM_Ambient.mp3** - Neon ambient track
- **BGM_Fast.mp3** - Hızlanan tempo (ileri seviyeler)

## MinIO Path Plan
```
minio://game-assets/blob-roll/
├── models/
│   ├── blob/
│   ├── holes/
│   ├── platforms/
│   └── effects/
├── textures/
│   ├── blob_materials/
│   ├── platform_surfaces/
│   ├── backgrounds/
│   └── ui/
├── audio/
│   ├── sfx/
│   └── music/
└── levels/
    └── level_configs_001-050.json
```

## Asset Specifications
- **Models:** GLB format, blob uses vertex shader for jelly effect
- **Textures:** PNG, 512x512 for most, 256x256 for particles
- **Audio:** OGG for SFX, MP3 for music
- **Total Budget:** <15MB (includes 50 levels)

## Notes
- Engine: Unity 2022 LTS (per GDD) - migration to React Native + Three.js needed
- Resolution: 1080x1920 (portrait)
- Blob shader requires custom Three.js implementation
