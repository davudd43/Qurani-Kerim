# Qurani-Kərim

Qurani-Kərimi oxumaq, axtarmaq və həm ərəbcə, həm də Azərbaycanca səsli tərcümə ilə dinləmək üçün sadə və sürətli veb tətbiq.

**Canlı versiya:** https://davudd43.github.io/Qurani-Kerim/

## Xüsusiyyətlər

- 114 surə üzrə sürətli axtarış (ad, nömrə və ya `2:255` formatında birbaşa ayəyə keçid).
- Surə üzrə lazy loading və yaddaş keşi.
- İki Azərbaycanca tərcümə: Əlixan Musayev və Bünyadov-Məmmədəliyev.
- Ərəbcə tilavət üçün 5 qari seçimi, sürət tənzimləməsi, təkrar və avtomatik sürüşmə.
- 114 surənin lokal `audio/` qovluğundan Azərbaycanca səsli tərcüməsi (qaldığı saniyədən davam etmə ilə).
- Qaldığın yerdən davam etmə, əlfəcinlər, ayə kopyalama və paylaşılabilən URL hash (`#2:255`).
- Tema seçimi (Sistem, Açıq, Qaranlıq, Sepia) və `Amiri` ərəb şrifti.
- Media Session API (kilid ekranı idarəsi), klaviatura qısayolları (`Space`, ox düymələri) və surə daxili axtarış.
- PWA dəstəyi: tətbiq kimi quraşdırmaq və əvvəlcədən açılmış surələri internetsiz oxumaq mümkündür.

## Mənbələr

- **Mətn, tərcümə və qari səsləri:** [AlQuran Cloud API](https://api.alquran.cloud/v1) (`quran-uthmani`, `az.musayev`, `az.mammadaliyev` və qari audio axınları).
- **Azərbaycanca səsli tərcümə:** Repoda `audio/` qovluğundakı 114 MP3 faylı.

## Lokal işə salma

Build addımı tələb olunmur. Sadə statik server ilə aça bilərsiniz (Service Worker üçün `http://localhost` lazımdır):

```bash
python -m http.server 8000
```

Daha sonra brauzerdə `http://localhost:8000` ünvanına daxil olun.
