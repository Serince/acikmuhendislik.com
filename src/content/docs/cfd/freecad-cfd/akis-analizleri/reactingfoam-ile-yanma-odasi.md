---
title: "Combustion Chamber with reactingFoam"
description: "FreeCAD CfdOF ile reactingFoam kullanarak yanma odası ve karşı akışlı metan alevi simülasyonu."
youtube: "T-i3XaKMYY8"
sidebar:
  order: 11
yazar: "Hakan Kıranşal"
yazarKanal: "https://www.youtube.com/@haknkransal"
yazilim: "FreeCAD CfdOF"
tarih: 2026-12-24
ozet: "Bu derste, FreeCAD ortamında CfdOF eklentisi ve OpenFOAM reactingFoam çözücüsü kullanılarak bir yanma odası simülasyonu kurulmaktadır. Karşı akışlı (counter-flow) düzende metan alevi modellenir: yakıt ve oksitleyici akışları karşıt yönlerden odaya beslenir ve kimyasal tepkimeyle oluşan alev yapısı incelenir. Geometri, mesh, tür ve enerji denklemleri ile reaksiyon şeması adım adım tanımlanır. Dersin çalıştırılabilir OpenFOAM case dosyası GitHub deposunda (counterFlowFlame2D) sunulmaktadır."
teaser: "Kimyasal tepkimeyle çalışan akışı, karşı karşıya iki akışın ortasında tutuşan metan alevini sanal ortamda izleyin."
---
## Ders notları

FreeCAD CfdOF içinde OpenFOAM'ın reactingFoam çözücüsüyle yanma odası simülasyonu kurulur. Karşı akışlı düzende bir taraftan metan (CH4), diğer taraftan oksidant (O2 + N2) beslenir; tür denklemleri, sıkıştırılabilir gaz termofiziği ve reaksiyon şeması tanımlanarak alev yapısı çözülür.

### Dosyalar

Dersin OpenFOAM case'i GitHub deposunda yer alır: [haknkransal/hknktutorials](https://github.com/haknkransal/hknktutorials) — `counterFlowFlame2D.rar` arşivini indirip açmanız yeterlidir.

### Bağlantılar

- Ders videosu: <https://www.youtube.com/watch?v=T-i3XaKMYY8>
- Case dosyaları: <https://github.com/haknkransal/hknktutorials>

## Sıradaki adımlar

- ← **Önceki ders:** [MoorDyn ile Mooring Analizi](./moorydyn-ile-mooring-analizi/)
