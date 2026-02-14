<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GULCE Permissions System - Wiki</h1>
<p><strong>Version:</strong> 1.0.20<br>
<strong>Minecraft:</strong> 1.21.5+<br>
<strong>License:</strong> MIT</p>
<p>Gelişmiş İzin ve Eylem Yönetim Sistemi</p>
<hr>
<h2>İçindekiler</h2>
<ul>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#genel-bak%C4%B1%C5%9F">Genel Bakış</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#kurulum">Kurulum</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#%C3%B6zellikler">Özellikler</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#izin-sistemi">İzin Sistemi</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#grup-sistemi">Grup Sistemi</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#eylem-sistemi">Eylem Sistemi</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#zamanlama-sistemi">Zamanlama Sistemi</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#men%C3%BC-sistemi">Menü Sistemi</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#komutlar">Komutlar</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#yap%C4%B1land%C4%B1rma">Yapılandırma</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#api-ve-entegrasyonlar">API ve Entegrasyonlar</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#sorun-giderme">Sorun Giderme</a></li>
</ul>
<hr>
<h2>Genel Bakış</h2>
<p><strong>GULCE Permissions System</strong>, Minecraft veri paketleri için tasarlanmış profesyonel bir izin ve eylem yönetim sistemidir. Sunucunuzda oyuncu yetkilerini, grup sistemlerini ve otomatik eylemleri yönetmenizi sağlar.</p>
<h3>Neden GULCE?</h3>
<p><strong>Güçlü Özellikler:</strong></p>
<ul>
<li>Grup tabanlı izin sistemi</li>
<li>14 farklı eylem türü</li>
<li>Zamanlama ve otomasyon</li>
<li>Sürükle-bırak menü arayüzü</li>
</ul>
<p><strong>Performans:</strong></p>
<ul>
<li>Optimize edilmiş loop sistemi</li>
<li>Hafif ve hızlı</li>
<li>Minimum TPS etkisi</li>
<li>Büyük sunuculara uygun</li>
</ul>
<h3>Teknik Özellikler</h3>
<ul>
<li><strong>Pack Format:</strong> 94 (Minecraft 1.21.5+)</li>
<li><strong>Desteklenen Versiyonlar:</strong> 1.21.x - 1.21.5+</li>
<li><strong>Namespace'ler:</strong> custom_admin, glc_menu, glc_permissions, main</li>
<li><strong>Toplam Dosya:</strong> 149+ function ve JSON dosyası</li>
<li><strong>Lisans:</strong> MIT License</li>
</ul>
<hr>
<h2>Kurulum</h2>
<h3>Adım 1: İndirme ve Yerleştirme</h3>
<p>Datapack'i world/datapacks klasörüne kopyalayın:</p>
<pre><code>world/
└── datapacks/
    └── glc_permissions-v1_0_20/
</code></pre>
<h3>Adım 2: Sistemi Başlatma</h3>
<pre><code class="language-mcfunction">/reload
</code></pre>
<p>veya</p>
<pre><code class="language-mcfunction">/datapack enable "file/glc_permissions-v1_0_20"
</code></pre>
<p><strong>İlk Kurulum Sonrası:</strong></p>
<p>Sistem otomatik olarak şunları oluşturur:</p>
<ul>
<li>glc.loop scoreboard'u</li>
<li>gulce.used kullanım takip sistemi</li>
<li>mc:handler storage alanı</li>
<li>Loop konfigürasyonları</li>
</ul>
<p>Başarılı yükleme mesajı:</p>
<pre><code>[Gulce's Permissions] Sistem yüklendi!
</code></pre>
<h3>Adım 3: İlk Admin Ayarları</h3>
<pre><code class="language-mcfunction"># Kendinize admin yetkisi verin
/tag @s add gulce_admin

# Menü açıcı item'i alın
/function glc_menu:handler/utils/give_menu_opener
</code></pre>
<hr>
<h2>Özellikler</h2>
<h3>1. İzin Yönetimi</h3>
<p><strong>Sistem İzinleri:</strong></p>
<ul>
<li><code>gulce_admin</code> - Tam yönetici erişimi</li>
<li><code>gulce_moderator</code> - Orta seviye yetkiler</li>
<li><code>gulce_builder</code> - İnşa yetkileri</li>
<li><code>gulce_vip</code> - VIP oyuncu yetkileri</li>
</ul>
<p><strong>Özel İzinler:</strong></p>
<ul>
<li>Sınırsız özel izin tanımlama</li>
<li>Grup bazlı izin atama</li>
<li>Oyuncu bazlı izin yönetimi</li>
<li>Öncelik tabanlı izin sistemi</li>
</ul>
<h3>2. Grup Sistemi</h3>
<p><strong>Özellikler:</strong></p>
<ul>
<li>Sınırsız grup tanımlama</li>
<li>Öncelik sistemi</li>
<li>Üye yönetimi</li>
<li>İzin paketleri</li>
<li>Tag entegrasyonu</li>
</ul>
<h3>3. Eylem Sistemi</h3>
<p><strong>Desteklenen Eylem Türleri (14 Adet):</strong></p>

Eylem | Açıklama
-- | --
command | Komut çalıştırma
message | Mesaj gönderme
teleport | Işınlanma
give | Item verme
effect | Efekt verme
sound | Ses çalma
particle | Parçacık efekti
gamemode | Oyun modu değiştir
clear | Envanter temizle
title | Başlık göster
function | Function çağır
summon | Mob çağır


<h3>Performans İpuçları</h3>
<p><strong>Yapılması Gerekenler:</strong></p>
<ul>
<li>Cooldown sürelerini uygun ayarlayın</li>
<li>Loop değerlerini optimize edin</li>
<li>Gereksiz zamanlamaları temizleyin</li>
<li>İzin sayısını makul tutun</li>
</ul>
<p><strong>Yapılmaması Gerekenler:</strong></p>
<ul>
<li>Loop value'yi 1'e düşürmeyin</li>
<li>Çok fazla aynı anda eylem çalıştırmayın</li>
<li>Her tick kontrol gerektiren sistemler oluşturmayın</li>
</ul>
<hr>
<h2>Güncelleme ve Bakım</h2>
<h3>Versiyon Yükseltme</h3>
<pre><code class="language-mcfunction"># Mevcut versiyonu kontrol et
/data get storage mc:handler version

# Backup al
/datapack disable "file/glc_permissions-v1_0_20"

# Yeni versiyonu ekle
/datapack enable "file/glc_permissions-v1_x_xx"
</code></pre>
<h3>Veri Yedekleme</h3>
<pre><code class="language-mcfunction"># Storage backup
/data modify storage mc:backup groups set from storage mc:handler data.groups
/data modify storage mc:backup permissions set from storage mc:handler data.permissions
/data modify storage mc:backup schedules set from storage mc:handler data.schedules

# Scoreboard backup
/scoreboard objectives add backup.loop dummy
/execute as @a run scoreboard players operation @s backup.loop = @s glc.loop
</code></pre>
<hr>
<h2>Katkıda Bulunma</h2>
<h3>Geliştirme Ortamı</h3>
<pre><code># Repository'yi klonlayın
git clone https://github.com/ToolkitMC/glc_permissions

# Namespace yapısı
data/
├── custom_admin/     # Ana izin sistemi
├── glc_menu/         # Menü arayüzü
├── glc_permissions/  # Core sistem
└── main/             # Loop yönetimi
</code></pre>
<h3>Hata Bildirimi</h3>
<p>GitHub Issues üzerinden bildirin:</p>
<ul>
<li>Bug raporu</li>
<li>Özellik önerisi</li>
<li>Dokümantasyon iyileştirmesi</li>
<li>Soru ve destek</li>
</ul>
<p><strong>Issues:</strong> https://github.com/ToolkitMC/glc_permissions/issues</p>
<hr>
<h2>Destek ve İletişim</h2>
<p><strong>GitHub:</strong> https://github.com/ToolkitMC<br>
<strong>Wiki:</strong> https://github.com/ToolkitMC/glc_permissions/wiki<br>
<strong>Issues:</strong> https://github.com/ToolkitMC/glc_permissions/issues</p>
<hr>
<h2>Sürüm Notları</h2>
<h3>v1.0.20 (Mevcut)</h3>
<p><strong>Yenilikler:</strong></p>
<ul>
<li>14 farklı eylem türü desteği</li>
<li>Grup öncelik sistemi</li>
<li>Gelişmiş zamanlama motoru</li>
<li>Sürükle-bırak menü arayüzü</li>
<li>Macro desteği</li>
<li>Overlay sistem entegrasyonu</li>
</ul>
<p><strong>İyileştirmeler:</strong></p>
<ul>
<li>Loop performans optimizasyonu</li>
<li>Storage yönetimi iyileştirmesi</li>
<li>Tag refresh mekanizması</li>
<li>Memory kullanım optimizasyonu</li>
</ul>
<hr>
<h2>Lisans</h2>
<p><strong>MIT License</strong></p>
<p>Copyright (c) 2026 ToolkitMC</p>
<p>Bu yazılım MIT lisansı altında dağıtılmaktadır. Detaylar için LICENSE dosyasına bakınız.</p>
<hr>
<h2>Teşekkürler</h2>
<p>Bu projeyi geliştirirken katkıda bulunan herkese teşekkürler:</p>
<ul>
<li>Minecraft veri paketi topluluğu</li>
<li>Test edilmesine yardımcı olan oyuncular</li>
<li>Geri bildirim sağlayan sunucu sahipleri</li>
<li>Açık kaynak katkıda bulunanlar</li>
</ul>
<hr>
<p><strong>Made with ❤️ by ToolkitMC</strong></p>
<p><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#gulce-permissions-system---wiki">Başa Dön</a></p></body></html><!--EndFragment-->
</body>
</html># GULCE Permissions System - Wiki

**Version:** 1.0.20  
**Minecraft:** 1.21.5+  
**License:** MIT

Gelişmiş İzin ve Eylem Yönetim Sistemi

---

## İçindekiler

- [[Genel Bakış](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#genel-bak%C4%B1%C5%9F)](#genel-bakış)
- [[Kurulum](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#kurulum)](#kurulum)
- [[Özellikler](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#%C3%B6zellikler)](#özellikler)
- [[İzin Sistemi](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#izin-sistemi)](#izin-sistemi)
- [[Grup Sistemi](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#grup-sistemi)](#grup-sistemi)
- [[Eylem Sistemi](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#eylem-sistemi)](#eylem-sistemi)
- [[Zamanlama Sistemi](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#zamanlama-sistemi)](#zamanlama-sistemi)
- [[Menü Sistemi](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#men%C3%BC-sistemi)](#menü-sistemi)
- [[Komutlar](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#komutlar)](#komutlar)
- [[Yapılandırma](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#yap%C4%B1land%C4%B1rma)](#yapılandırma)
- [[API ve Entegrasyonlar](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#api-ve-entegrasyonlar)](#api-ve-entegrasyonlar)
- [[Sorun Giderme](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#sorun-giderme)](#sorun-giderme)

---

## Genel Bakış

**GULCE Permissions System**, Minecraft veri paketleri için tasarlanmış profesyonel bir izin ve eylem yönetim sistemidir. Sunucunuzda oyuncu yetkilerini, grup sistemlerini ve otomatik eylemleri yönetmenizi sağlar.

### Neden GULCE?

**Güçlü Özellikler:**
- Grup tabanlı izin sistemi
- 14 farklı eylem türü
- Zamanlama ve otomasyon
- Sürükle-bırak menü arayüzü

**Performans:**
- Optimize edilmiş loop sistemi
- Hafif ve hızlı
- Minimum TPS etkisi
- Büyük sunuculara uygun

### Teknik Özellikler

- **Pack Format:** 94 (Minecraft 1.21.5+)
- **Desteklenen Versiyonlar:** 1.21.x - 1.21.5+
- **Namespace'ler:** custom_admin, glc_menu, glc_permissions, main
- **Toplam Dosya:** 149+ function ve JSON dosyası
- **Lisans:** MIT License

---

## Kurulum

### Adım 1: İndirme ve Yerleştirme

Datapack'i world/datapacks klasörüne kopyalayın:

```
world/
└── datapacks/
    └── glc_permissions-v1_0_20/
```

### Adım 2: Sistemi Başlatma

```mcfunction
/reload
```

veya

```mcfunction
/datapack enable "file/glc_permissions-v1_0_20"
```

**İlk Kurulum Sonrası:**

Sistem otomatik olarak şunları oluşturur:
- glc.loop scoreboard'u
- gulce.used kullanım takip sistemi
- mc:handler storage alanı
- Loop konfigürasyonları

Başarılı yükleme mesajı:
```
[Gulce's Permissions] Sistem yüklendi!
```

### Adım 3: İlk Admin Ayarları

```mcfunction
# Kendinize admin yetkisi verin
/tag @s add gulce_admin

# Menü açıcı item'i alın
/function glc_menu:handler/utils/give_menu_opener
```

---

## Özellikler

### 1. İzin Yönetimi

**Sistem İzinleri:**
- `gulce_admin` - Tam yönetici erişimi
- `gulce_moderator` - Orta seviye yetkiler
- `gulce_builder` - İnşa yetkileri
- `gulce_vip` - VIP oyuncu yetkileri

**Özel İzinler:**
- Sınırsız özel izin tanımlama
- Grup bazlı izin atama
- Oyuncu bazlı izin yönetimi
- Öncelik tabanlı izin sistemi

### 2. Grup Sistemi

**Özellikler:**
- Sınırsız grup tanımlama
- Öncelik sistemi
- Üye yönetimi
- İzin paketleri
- Tag entegrasyonu

### 3. Eylem Sistemi

**Desteklenen Eylem Türleri (14 Adet):**

| Eylem | Açıklama |
|-------|----------|
| command | Komut çalıştırma |
| message | Mesaj gönderme |
| teleport | Işınlanma |
| give | Item verme |
| effect | Efekt verme |
| sound | Ses çalma |
| particle | Parçacık efekti |
| gamemode | Oyun modu değiştir |
| clear | Envanter temizle |
| title | Başlık göster |
| function | Function çağır |
| summon | Mob çağır |

**Eylem Özellikleri:**
- Cooldown sistemi
- Şartlı çalıştırma
- Macro desteği

### 4. Zamanlama Sistemi

**Özellikler:**
- Periyodik çalıştırma
- Tek seferlik görevler
- Döngüsel sistemler
- Duraklatma/Devam
- İstatistik takibi

---

## İzin Sistemi

### İzin Verme

```mcfunction
# Oyuncuya izin ver
/function custom_admin:add/permission {player:"PlayerName",permission:"custom.permission"}

# Gruba izin ver
/function custom_admin:group/add_permission {id:"vip",permission:"custom.fly"}
```

### İzin Kaldırma

```mcfunction
# Oyuncudan izin kaldır
/function custom_admin:remove/permission {player:"PlayerName",permission:"custom.permission"}

# Gruptan izin kaldır
/function custom_admin:group/remove_permission {id:"vip",permission:"custom.fly"}
```

### İzin Kontrolü

```mcfunction
# İzin var mı kontrol et
execute if entity @s[tag=perm.custom.permission] run say İzin var!

# Grubun izinlerini kontrol et
function custom_admin:group/check {id:"vip"}
```

---

## Grup Sistemi

### Grup Oluşturma

```mcfunction
/function custom_admin:group/create {id:"moderator",name:"Moderatör",priority:50}
```

**Parametreler:**
- `id` - Benzersiz grup kimliği (string)
- `name` - Görünür grup adı (string)
- `priority` - Öncelik değeri (integer, 0-100)

### Üye Yönetimi

```mcfunction
# Gruba oyuncu ekle
/function custom_admin:group/add_member {group:"moderator",player:"PlayerName"}

# Gruptan oyuncu çıkar
/function custom_admin:group/remove_member {group:"moderator",player:"PlayerName"}
```

### Grup Bilgileri

```mcfunction
# Tüm grupları listele
/function custom_admin:group/list_all

# Grup detaylarını göster
/function custom_admin:group/info {id:"moderator"}
```

### Grup Silme

```mcfunction
/function custom_admin:group/delete {id:"moderator"}
```

**Dikkat:** Grup silindiğinde, üyelerin izinleri ve tag'leri otomatik olarak güncellenir.

---

## Eylem Sistemi

### Eylem Ekleme Örnekleri

#### 1. Command Eylemi

```mcfunction
/function custom_admin:add/action_command {
  permission:"custom.heal",
  command:"effect give @s regeneration 10 2"
}
```

#### 2. Message Eylemi

```mcfunction
/function custom_admin:add/action_message {
  permission:"custom.welcome",
  message:"Hoş geldiniz!"
}
```

#### 3. Teleport Eylemi

```mcfunction
/function custom_admin:add/action_teleport {
  permission:"custom.spawn",
  x:0,
  y:100,
  z:0
}
```

#### 4. Give Eylemi

```mcfunction
/function custom_admin:add/action_give {
  permission:"custom.kit",
  item:"diamond_sword",
  count:1,
  nbt:'{Enchantments:[{id:"sharpness",lvl:5}]}'
}
```

#### 5. Effect Eylemi

```mcfunction
/function custom_admin:add/action_effect {
  permission:"custom.speed",
  effect:"speed",
  duration:30,
  amplifier:1
}
```

#### 6. Sound Eylemi

```mcfunction
/function custom_admin:add/action_sound {
  permission:"custom.levelup",
  sound:"entity.player.levelup",
  volume:1.0,
  pitch:1.0
}
```

### Cooldown Ekleme

```mcfunction
/function custom_admin:add/add_cooldown {
  permission:"custom.heal",
  cooldown:60
}
```

**Not:** Cooldown değeri saniye cinsindendir. 60 = 1 dakika

### Eylem Çalıştırma

```mcfunction
# Manuel çalıştırma
execute as @a[tag=perm.custom.heal] run function custom_admin:execute/action {permission:"custom.heal"}

# Otomatik çalıştırma (trigger ile)
scoreboard players set @s gulce.used 1
```

---

## Zamanlama Sistemi

### Zamanlanmış Eylem Ekleme

```mcfunction
/function custom_admin:schedule/add {
  permission:"custom.daily_reward",
  delay:86400,
  repeat:true
}
```

**Parametreler:**
- `permission` - Çalıştırılacak izin/eylem
- `delay` - Gecikme süresi (saniye)
- `repeat` - Tekrarlansın mı? (true/false)

### Zamanlama Örnekleri

```mcfunction
# Her gün ödül ver
/function custom_admin:schedule/add {
  permission:"daily.reward",
  delay:86400,
  repeat:true
}

# 1 saat sonra mesaj gönder
/function custom_admin:schedule/add {
  permission:"reminder.message",
  delay:3600,
  repeat:false
}

# Her 5 dakikada bir temizlik
/function custom_admin:schedule/add {
  permission:"cleanup.task",
  delay:300,
  repeat:true
}
```

### Zamanlamaları Görüntüleme

```mcfunction
# Tüm zamanlanmış görevleri listele
/function custom_admin:schedule/list

# Belirli bir görevi göster
/function custom_admin:schedule/get_by_index {index:0}
```

### Zamanlama Yönetimi

```mcfunction
# Hemen çalıştır
/function custom_admin:schedule/run_action {index:0}

# Zamanlamayı sıfırla
/function custom_admin:schedule/reset_delay {index:0}

# Zamanlamayı kaldır
/function custom_admin:schedule/remove_current {index:0}

# Tüm zamanlamaları temizle
/function custom_admin:schedule/clear_all
```

---

## Menü Sistemi

### Menü Açma

```mcfunction
# Oyuncuya menü item'i ver
/function glc_menu:handler/utils/give_menu_opener

# Menüyü aç
/function glc_menu:open/menu
```

### Menü Özellikleri

**Ana Menü:**
- İzin listesi
- Eylem yönetimi
- Grup listesi
- İstatistikler

**Yönetim:**
- Sürükle-bırak düzenleme
- Hızlı düzenleme
- Silme onayı
- Toplu işlemler

### Menü Dialog'ları

Sistem şu dialog türlerini destekler:

1. **Loading Dialog** - Yükleme ekranı
2. **Permission Dialog** - İzin yok mesajı
3. **Edit Dialog** - Düzenleme formu
4. **Confirm Dialog** - Onay ekranı

---

## Komutlar

### Admin Komutları

| Komut | Açıklama | Kullanım |
|-------|----------|----------|
| `/function custom_admin:player` | Oyuncu bilgileri | `{player:"Name"}` |
| `/function custom_admin:group/list_all` | Tüm gruplar | - |
| `/function custom_admin:schedule/list` | Zamanlamalar | - |
| `/function custom_admin:handler/timer` | Zamanlayıcı durumu | - |
| `/function glc_menu:handler/stats` | İstatistikler | - |

### Yardımcı Komutlar

```mcfunction
# Sistemi yeniden yükle
/reload

# Tag yenileme
/function custom_admin:group/tag_refresh

# Menü ayarlarını sıfırla
/function glc_menu:handler/utils/reset_settings

# Oyuncu seviyelerini sıfırla
/function glc_menu:handler/utils/reset_levels
```

---

## Yapılandırma

### Loop Sistemi

`glc:loops` storage'da loop yapılandırması:

```json
{
  "config": [
    {"name": "main", "value": 6},
    {"name": "glc", "value": 9}
  ]
}
```

**Loop Değerleri:**
- `value` - Kaç tick'te bir çalışacağı (düşük = hızlı)
- Minimum: 1 (her tick)
- Önerilen: 6-10 (performans dengesi)

### Özelleştirme

```mcfunction
# Loop hızını değiştir
data modify storage glc:loops config[{name:"main"}].value set value 10

# Cooldown çarpanını ayarla
scoreboard players set #cooldown_multiplier gulce_id 20

# Menü cooldown süresini ayarla
scoreboard players set @s glc.menu_cd 40
```

---

## API ve Entegrasyonlar

### Storage API

```mcfunction
# Grup verilerini oku
data get storage mc:handler data.groups

# İzin verilerini oku
data get storage mc:handler data.permissions

# Eylem verilerini oku
data get storage mc:handler data.actions

# Zamanlama verilerini oku
data get storage mc:handler data.schedules
```

### Tag API

```mcfunction
# İzin tag'i kontrol et
execute if entity @s[tag=perm.custom.permission] run ...

# Grup tag'i kontrol et
execute if entity @s[tag=group.vip] run ...

# Admin tag'i kontrol et
execute if entity @s[tag=gulce_admin] run ...
```

### Scoreboard API

```mcfunction
# Loop durumu
scoreboard players get @s glc.loop

# Item kullanımı
scoreboard players get @s gulce.used

# Grup sayısı
scoreboard players get #group_count gulce_id
```

### Function Tag'leri

Sisteme entegrasyon için function tag'leri:

```json
{
  "values": [
    "#custom_admin:execute",
    "#custom_admin:add_perm",
    "#custom_admin:edit_action",
    "#glc_menu:menu"
  ]
}
```

---

## API Kullanım Örnekleri

### Özel İzin Sistemi Entegrasyonu

```mcfunction
# Kendi namespace'inizde izin kontrolü
execute if entity @s[tag=perm.mypack.custom] run function mypack:custom_action

# Dinamik izin ekleme
function custom_admin:add/permission with storage mypack:data player_perm
```

### Grup Tabanlı Sistemler

```mcfunction
# Grup üyelerini hedefle
execute as @a[tag=group.moderator] run function mypack:mod_actions

# Grup bazlı eylem tetikle
execute if data storage mc:handler data.groups[{id:"vip"}] run function mypack:vip_features
```

### Zamanlama ile Entegrasyon

```mcfunction
# Kendi sisteminizden zamanlama ekle
data modify storage mc:handler data.schedules append value {
  permission:"mypack.scheduled",
  delay:300,
  repeat:true,
  added_by:"mypack"
}
```

---

## Sorun Giderme

### Sık Karşılaşılan Sorunlar

**İzinler çalışmıyor:**

Çözüm:
1. Tag'lerin doğru atandığını kontrol edin: `/tag @s list`
2. Grup tag'lerini yenileyin: `/function custom_admin:group/tag_refresh`
3. Sistemi yeniden yükleyin: `/reload`

**Menü açılmıyor:**

Çözüm:
1. `gulce_admin` tag'ine sahip olduğunuzdan emin olun
2. Menü item'ini yeniden alın: `/function glc_menu:handler/utils/give_menu_opener`
3. Cooldown süresini kontrol edin: `/scoreboard players get @s glc.menu_cd`

**Eylemler çalışmıyor:**

Çözüm:
1. İzin adının doğru olduğundan emin olun
2. Cooldown kontrolü yapın
3. Eylemi manuel çalıştırın: `/function custom_admin:execute/action {permission:"..."}`

**Zamanlamalar çalışmıyor:**

Çözüm:
1. Zamanlama tick sisteminin aktif olduğunu kontrol edin
2. Zamanlamaları listeleyin: `/function custom_admin:schedule/list`
3. Storage'ı kontrol edin: `/data get storage mc:handler data.schedules`

### Debug Modları

```mcfunction
# Detaylı log açma
/gamerule sendCommandFeedback true
/gamerule commandBlockOutput true

# Test modunu etkinleştir
/function main:test
```

---

## Performans ve Optimizasyon

### Önerilen Ayarlar

| Sunucu Boyutu | Loop Value | Öneriler |
|---------------|------------|----------|
| Küçük (1-10) | 6 | Standart ayarlar |
| Orta (10-50) | 8 | Cooldown artırımı |
| Büyük (50+) | 10 | Batch işlemler |

### Performans İpuçları

**Yapılması Gerekenler:**
- Cooldown sürelerini uygun ayarlayın
- Loop değerlerini optimize edin
- Gereksiz zamanlamaları temizleyin
- İzin sayısını makul tutun

**Yapılmaması Gerekenler:**
- Loop value'yi 1'e düşürmeyin
- Çok fazla aynı anda eylem çalıştırmayın
- Her tick kontrol gerektiren sistemler oluşturmayın

---

## Güncelleme ve Bakım

### Versiyon Yükseltme

```mcfunction
# Mevcut versiyonu kontrol et
/data get storage mc:handler version

# Backup al
/datapack disable "file/glc_permissions-v1_0_20"

# Yeni versiyonu ekle
/datapack enable "file/glc_permissions-v1_x_xx"
```

### Veri Yedekleme

```mcfunction
# Storage backup
/data modify storage mc:backup groups set from storage mc:handler data.groups
/data modify storage mc:backup permissions set from storage mc:handler data.permissions
/data modify storage mc:backup schedules set from storage mc:handler data.schedules

# Scoreboard backup
/scoreboard objectives add backup.loop dummy
/execute as @a run scoreboard players operation @s backup.loop = @s glc.loop
```

---

## Katkıda Bulunma

### Geliştirme Ortamı

```
# Repository'yi klonlayın
git clone https://github.com/ToolkitMC/glc_permissions

# Namespace yapısı
data/
├── custom_admin/     # Ana izin sistemi
├── glc_menu/         # Menü arayüzü
├── glc_permissions/  # Core sistem
└── main/             # Loop yönetimi
```

### Hata Bildirimi

GitHub Issues üzerinden bildirin:
- Bug raporu
- Özellik önerisi
- Dokümantasyon iyileştirmesi
- Soru ve destek

**Issues:** https://github.com/ToolkitMC/glc_permissions/issues

---

## Destek ve İletişim

**GitHub:** https://github.com/ToolkitMC  
**Wiki:** https://github.com/ToolkitMC/glc_permissions/wiki  
**Issues:** https://github.com/ToolkitMC/glc_permissions/issues

---

## Sürüm Notları

### v1.0.20 (Mevcut)

**Yenilikler:**
- 14 farklı eylem türü desteği
- Grup öncelik sistemi
- Gelişmiş zamanlama motoru
- Sürükle-bırak menü arayüzü
- Macro desteği
- Overlay sistem entegrasyonu

**İyileştirmeler:**
- Loop performans optimizasyonu
- Storage yönetimi iyileştirmesi
- Tag refresh mekanizması
- Memory kullanım optimizasyonu

---

## Lisans

**MIT License**

Copyright (c) 2026 ToolkitMC

Bu yazılım MIT lisansı altında dağıtılmaktadır. Detaylar için LICENSE dosyasına bakınız.

---

## Teşekkürler

Bu projeyi geliştirirken katkıda bulunan herkese teşekkürler:

- Minecraft veri paketi topluluğu
- Test edilmesine yardımcı olan oyuncular
- Geri bildirim sağlayan sunucu sahipleri
- Açık kaynak katkıda bulunanlar

---

**Made with ❤️ by ToolkitMC**

[[Başa Dön](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#gulce-permissions-system---wiki)](#gulce-permissions-system---wiki)