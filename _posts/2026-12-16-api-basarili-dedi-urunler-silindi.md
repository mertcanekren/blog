---
layout: post
title: "API \"başarılı\" dedi, senkron 1299 ürünü sildi"
date: 2026-12-16 21:00:00 +0300
description: Bir stok senkronunda dış API'ye güvenmenin bedeli, kök neden ve kalıcı çözüm.
categories: php
---

Bakımını yaptığım bir e-ticaret sisteminde, tedarikçinin stok listesini her saat çeken bir senkron vardı. Mantık çoğu projede olduğu gibiydi:

1. Tedarikçi API'sinden ürün listesini al.
2. Gelen ürünleri ekle ya da güncelle.
3. Listede **olmayan** ürünleri sil.

Uzun süre sorunsuz çalışan türden bir kod. Bir gün sitede ürünlerin büyük kısmı yok oldu. Tek bir çalışmada **1299 ürün** silinmişti.

## Ne oldu?

Logları geriye doğru okuyunca tablo netleşti. API o gün `success: true` dönmüştü. Ama liste ya neredeyse boştu ya da tek, bozuk bir kayıttan ibaretti.

Senkron da kendisine söyleneni yaptı: "Tedarikçide bu ürünler yok, o zaman sil." Kodda hata yoktu. Hata, varsayımdaydı:

> API "başarılı" diyorsa, gelen liste eksiksizdir.

Bu varsayım dış bir servis için hiçbir zaman doğru değil. Sunucu yeniden başlarken, veritabanı zaman aşımına düşerken ya da sayfalama bozulduğunda API yine `200 OK` ve `success: true` dönebilir.

## Neden fark edilmedi?

Çünkü kimse bakmıyordu. Senkronda üç şey eksikti:

- **Tekrar deneme yoktu.** API bir kez hata verince o çalışma boşa gidiyordu.
- **Silme koruması yoktu.** Boş liste ile dolu liste arasında kod açısından fark yoktu.
- **Görünür bir log yoktu.** Kaç ürün geldiği, kaç ürün silindiği hiçbir yere yazılmıyordu.

Ayrıca aynı sistemde ikinci, daha sinsi bir sorun çıktı. Cron, "son 1 saatte çalıştım mı?" kontrolünü PHP tarafında hesaplıyordu. PHP UTC'de, MySQL ise +3'te çalışıyordu. Aradaki fark yüzünden kontrol yanlış sonuç veriyor ve **her ikinci turu atlıyordu**. Farkı PHP'de değil, doğrudan SQL'de `TIMESTAMPDIFF` ile hesaplayınca düzeldi. Küçük bir detay, ama "cron çalışıyor" sandığın bir sistemin yarı yarıya çalıştığı anlamına geliyor.

## Kalıcı çözüm

Silinen ürünleri geri getirmek ayrı bir işti. Asıl önemli olan, bunun bir daha olmamasıydı. Senkrona şu katmanları ekledik:

1. **Asgari kayıt sayısı.** Gelen liste belirli bir sayının altındaysa silme yapılmaz.
2. **Toplam sayı kontrolü.** API kendi `total_count` değerini veriyorsa, gelen kayıt sayısıyla karşılaştırılır. Tutmuyorsa yanıt yarımdır.
3. **Silme oranı sınırı.** Tek bir çalışma, mevcut ürünlerin belirli bir oranından fazlasını silemez.
4. **Tekrar deneme.** API çağrısı birkaç kez denenir, ancak sonra vazgeçilir.
5. **Tek transaction ve kilit.** Silmeler tek transaction içinde yapılır. `GET_LOCK` ile iki senkronun aynı anda çalışması engellenir.
6. **Her çalışmanın logu.** Gelen, eklenen, silinen kayıt sayısı ve süre yazılır.

En önemli fikir şu: **ekleme ve güncelleme her zaman güvenlidir, sadece silme korunmalıdır.** Yanlış bir yanıt en kötü ihtimalle birkaç ürünü eski bırakır. Ama yanlış bir silme siteyi boşaltır.

## Bunu bir kütüphane yaptım

Bu korumayı başka projelerde de kullanabilmek için küçük bir PHP kütüphanesine dönüştürdüm: **[safe-sync-guard](https://github.com/mertcanekren/safe-sync-guard)**.

İki sınıf, sıfır bağımlılık, PHP 7.4 ve üzeri. Paylaşımlı hostingte de çalışır.

```php
use SafeSyncGuard\SyncGuard;

$guard = new SyncGuard(10, 0.2, 0.5);
$decision = $guard->evaluate($yerelSkular, $gelenSkular, $yanit['total_count'] ?? null);

// Ekleme ve güncelleme burada, her zaman güvenli.

if ($decision->isSafe()) {
    urunleriSil($decision->toDelete());
} else {
    error_log('Silme atlandı: ' . implode(' ', $decision->reasons()));
}
```

Boş liste, tek kayıt, yarım sayfa ya da ani düşüş görürse silmeyi reddeder ve nedenini söyler.

## Not

Kök nedeni bulma ve düzeltme sürecinde bir AI kodlama ajanıyla birlikte çalıştım. Logları taramak, olası nedenleri sıralamak ve düzeltmeyi test etmek çok hızlandı. Ama "silme neden korunmalı" kararı hâlâ işin sahibine ait.

Kısacası: dış bir API'nin "başarılı" demesine güvenme. Sayısına bak, oranına bak, logla. Ve silmeden önce iki kez düşün.
