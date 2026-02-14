<html>
<body>
<p>En çok sorulan soruların cevapları burada!</p>
</blockquote>
<hr>
<h2>📑 İçindekiler</h2>
<ul>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-genel-sorular">Genel Sorular</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-kurulum-sorunlar%C4%B1">Kurulum Sorunları</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-izin-sorunlar%C4%B1">İzin Sorunları</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-grup-sorunlar%C4%B1">Grup Sorunları</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-eylem-sorunlar%C4%B1">Eylem Sorunları</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-performans-sorunlar%C4%B1">Performans Sorunları</a></li>
<li><a href="https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-uyumluluk-sorunlar%C4%B1">Uyumluluk Sorunları</a></li>
</ul>
<hr>
<h2>🌟 Genel Sorular</h2>
<h3>GULCE Permissions nedir?</h3>
<p>GULCE Permissions, Minecraft veri paketleri için geliştirilmiş profesyonel bir izin yönetim sistemidir. Oyuncu yetkilerini, grup sistemlerini ve otomatik eylemleri yönetmenizi sağlar.</p>
<p><strong>Özellikler:</strong></p>
<ul>
<li>✅ Grup tabanlı izin sistemi</li>
<li>✅ 14 farklı eylem türü</li>
<li>✅ Zamanlama sistemi</li>
<li>✅ Grafik menü arayüzü</li>
</ul>
<hr>
<h3>Hangi Minecraft versiyonlarında çalışır?</h3>
<p><strong>Desteklenen versiyonlar:</strong></p>
<ul>
<li>Minecraft 1.21.6</li>
<li>Minecraft 1.21.7+</li>
<li>Pack Format: 94</li>
<li>Minimum Format: 81</li>
</ul>
<hr>
<h3>Ücretsiz mi?</h3>
<p>Evet! Tamamen ücretsiz ve açık kaynak kodludur (MIT Lisansı).</p>
<hr>
<h3>Forge/Fabric mod gerektirir mi?</h3>
<p>Hayır! Tamamen vanilla Minecraft veri paketi olarak çalışır. Hiçbir mod gerektirmez.</p>
<hr>
<h3>Sunucu ve tek oyuncuda çalışır mı?</h3>
<p>Evet! Hem multiplayer sunucularda hem de singleplayer dünyalarda kullanılabilir.</p>
<hr>
<h2>🔧 Kurulum Sorunları</h2>
<h3>Datapack yüklenmiyor!</h3>
<p><strong>Çözümler:</strong></p>
<ol>
<li><strong>Doğru klasöre yerleştirin:</strong></li>
</ol>
<pre><code>world/
└── datapacks/
    └── glc_permissions-v1_0_20/
        ├── pack.mcmeta
        └── data/
</code></pre>
<ol start="2">
<li>
<p><strong>Pack.mcmeta dosyası var mı kontrol edin</strong></p>
</li>
<li>
<p><strong>Reload komutu çalıştırın:</strong></p>
</li>
</ol>
<pre><code class="language-mcfunction">/reload
</code></pre>
<ol start="4">
<li><strong>Datapack listesini kontrol edin:</strong></li>
</ol>
<pre><code class="language-mcfunction">/datapack list
</code></pre>
<ol start="5">
<li><strong>Manuel aktifleştirme:</strong></li>
</ol>
<pre><code class="language-mcfunction">/datapack enable "file/glc_permissions-v1_0_20"
</code></pre>
<hr>
<h3>"Sistem yüklendi" mesajı görünmüyor!</h3>
<p><strong>Kontrol listesi:</strong></p>
<ul>
<li>[ ] <code>/reload</code> komutunu çalıştırdınız mı?</li>
<li>[ ] Chat'te mesajları görebiliyor musunuz?</li>
<li>[ ] Datapack enabled durumda mı? (<code>/datapack list</code>)</li>
<li>[ ] Pack.mcmeta dosyası doğru formatlanmış mı?</li>
</ul>
<hr>
<h3>Eski versiyondan güncelleme nasıl yapılır?</h3>
<pre><code class="language-mcfunction"># 1. Eski versiyonu devre dışı bırak
/datapack disable "file/glc_permissions-v1_0_19"

# 2. Yeni versiyonu aktifleştir
/datapack enable "file/glc_permissions-v1_0_20"

# 3. Reload
/reload
</code></pre>
<blockquote>
<p>⚠️ <strong>Önemli:</strong> Güncelleme öncesi yedek alın!</p>
</blockquote>
<hr>
<h2>🔐 İzin Sorunları</h2>
<h3>İzinler çalışmıyor!</h3>
<p><strong>Adım adım kontrol:</strong></p>
<ol>
<li><strong>Tag kontrolü:</strong></li>
</ol>
<pre><code class="language-mcfunction">/tag @s list
</code></pre>
<ol start="2">
<li><strong>İzin doğru tanımlanmış mı:</strong></li>
</ol>
<pre><code class="language-mcfunction">/data get storage mc:handler data.permissions
</code></pre>
<ol start="3">
<li><strong>Tag yenileme:</strong></li>
</ol>
<pre><code class="language-mcfunction">/function custom_admin:group/tag_refresh
</code></pre>
<ol start="4">
<li><strong>Sistem yeniden yükleme:</strong></li>
</ol>
<pre><code class="language-mcfunction">/reload
</code></pre>
<hr>
<h3>İzin verdim ama oyuncu alamıyor!</h3>
<p><strong>Olası nedenler:</strong></p>
<ol>
<li><strong>Oyuncu adı yanlış yazılmış</strong></li>
</ol>
<pre><code class="language-mcfunction"># Doğru
/function custom_admin:add/permission {player:"Notch",permission:"test",id:"test",level:3}

# Yanlış
/function custom_admin:add/permission {player:"notch",permission:"test",id:"test"}
</code></pre>
<ol start="2">
<li><strong>İzin adı hatalı</strong></li>
</ol>
<pre><code class="language-mcfunction"># Doğru format
permission:"category.action"

# Yanlış format
permission:"category action"
permission:"category/action"
</code></pre>
<ol start="3">
<li><strong>Grup önceliği düşük</strong></li>
</ol>
<ul>
<li>Başka bir grup aynı izni engelliyorsa öncelik değerlerini kontrol edin</li>
</ul>
<hr>
<h3>Joker (*) izinler çalışıyor mu?</h3>
<p>Hayır, şu anda joker izin desteği yoktur. Her izni manuel olarak tanımlamanız gerekir.</p>
<p><strong>Gelecek güncellemede planlanıyor:</strong></p>
<pre><code class="language-mcfunction"># Yakında
permission:"admin.*"  # admin.* altındaki tüm izinler
</code></pre>
<hr>
<h2>👥 Grup Sorunları</h2>
<h3>Grup oluşturuluyor ama görünmüyor!</h3>
<p><strong>Kontrol:</strong></p>
<ol>
<li><strong>Grup listesini görüntüle:</strong></li>
</ol>
<pre><code class="language-mcfunction">/function custom_admin:group/list_all
</code></pre>
<ol start="2">
<li><strong>Storage kontrol:</strong></li>
</ol>
<pre><code class="language-mcfunction">/data get storage mc:handler data.groups
</code></pre>
<ol start="3">
<li><strong>Grup bilgileri:</strong></li>
</ol>
<pre><code class="language-mcfunction">/function custom_admin:group/info {id:"grup_id"}
</code></pre>
<hr>
<h3>Oyuncu gruba eklendi ama izinleri yok!</h3>
<p><strong>Çözüm:</strong></p>
<ol>
<li><strong>Gruba izin eklendi mi kontrol edin:</strong></li>
</ol>
<pre><code class="language-mcfunction">/function custom_admin:group/info {id:"grup_id"}
</code></pre>
<ol start="2">
<li><strong>Tag yenileme:</strong></li>
</ol>
<pre><code class="language-mcfunction">/function custom_admin:group/tag_refresh
</code></pre>
<ol start="3">
<li><strong>Manuel tag kontrolü:</strong></li>
</ol>
<pre><code class="language-mcfunction">/tag OyuncuAdi list
</code></pre>
<hr>
<h3>Öncelik sistemi nasıl çalışır?</h3>
<p><strong>Öncelik kuralı:</strong></p>
<ul>
<li>Yüksek öncelik = Daha güçlü</li>
<li>0-100 arası değer</li>
<li>Çakışma olduğunda yüksek öncelik kazanır</li>
</ul>
<p><strong>Örnek:</strong></p>
<pre><code class="language-mcfunction">Admin grubu (priority:100)
Mod grubu (priority:75)
VIP grubu (priority:50)
Üye grubu (priority:0)
</code></pre>
<p>Bir oyuncu hem VIP hem Mod ise → Mod izinleri geçerlidir (75 &gt; 50)</p>
<hr>
<h2>⚡ Eylem Sorunları</h2>
<h3>Eylemler tetiklenmiyor!</h3>
<p><strong>Kontrol listesi:</strong></p>
<ol>
<li><strong>İzin var mı:</strong></li>
</ol>
<pre><code class="language-mcfunction">execute if entity @s[tag=perm.your.permission] run say İzin var!
</code></pre>
<ol start="2">
<li><strong>Cooldown kontrolü:</strong></li>
</ol>
<pre><code class="language-mcfunction">/scoreboard players get @s gulce.used
</code></pre>
<ol start="3">
<li><strong>Manuel çalıştırma testi:</strong></li>
</ol>
<pre><code class="language-mcfunction">/function custom_admin:execute/action {permission:"your.permission"}
</code></pre>
<ol start="4">
<li><strong>Eylem tanımlı mı:</strong></li>
</ol>
<pre><code class="language-mcfunction">/data get storage mc:handler data.actions
</code></pre>
<hr>
<h3>Cooldown nasıl sıfırlanır?</h3>
<p><strong>Manuel sıfırlama:</strong></p>
<pre><code class="language-mcfunction">/scoreboard players set @s gulce.used 0
</code></pre>
<p><strong>Tüm oyuncular için:</strong></p>
<pre><code class="language-mcfunction">/scoreboard players set @a gulce.used 0
</code></pre>
<hr>
<h3>Give eylemi item vermiyor!</h3>
<p><strong>Kontroller:</strong></p>
<ol>
<li><strong>Item ID doğru mu:</strong></li>
</ol>
<pre><code class="language-mcfunction"># Doğru
item:"diamond_sword"

# Yanlış
item:"diamondsword"
item:"Diamond Sword"
</code></pre>
<ol start="2">
<li><strong>NBT formatı doğru mu:</strong></li>
</ol>
<pre><code class="language-mcfunction"># Doğru
nbt:'{Enchantments:[{id:"sharpness",lvl:5}]}'

# Yanlış
nbt:"{Enchantments:[{id:'sharpness',lvl:5}]}"
</code></pre>
<ol start="3">
<li><strong>Count değeri pozitif mi:</strong></li>
</ol>
<pre><code class="language-mcfunction">count:1  # Doğru
count:0  # Yanlış - item vermez
</code></pre>
<hr>
<h3>Teleport eylemi çalışmıyor!</h3>
<p><strong>Kontrol:</strong></p>
<pre><code class="language-mcfunction"># Koordinatlar doğru mu?
x:0, y:100, z:0

# Dimension kontrolü
# Teleport sadece aynı dimension içinde çalışır
</code></pre>
<hr>
<h2>📊 Performans Sorunları</h2>
<h3>Sunucu lagliyor!</h3>
<p><strong>Optimizasyon adımları:</strong></p>
<ol>
<li><strong>Loop değerini artırın:</strong></li>
</ol>
<pre><code class="language-mcfunction"># Daha yavaş ama performanslı
/data modify storage glc:loops config[{name:"main"}].value set value 10
</code></pre>
<ol start="2">
<li><strong>Gereksiz zamanlamaları temizleyin:</strong></li>
</ol>
<pre><code class="language-mcfunction">/function custom_admin:schedule/list
/function custom_admin:schedule/clear_all
</code></pre>
<ol start="3">
<li><strong>Aktif olmayan izinleri silin:</strong></li>
</ol>
<pre><code class="language-mcfunction">/function custom_admin:remove/permission {player:"InaktifOyuncu",permission:"*"}
</code></pre>
<hr>
<h3>TPS düşüyor!</h3>
<p><strong>TPS optimizasyonu:</strong></p>

Sunucu Boyutu | Önerilen Loop Value
-- | --
1-10 oyuncu | 6
10-50 oyuncu | 8
50+ oyuncu | 10


<p><strong>Cooldown'ları artırın:</strong></p>
<pre><code class="language-mcfunction"># Kısa cooldown (kötü)
cooldown:5

# Uzun cooldown (iyi)
cooldown:60
</code></pre>
<hr>
<h3>Bellek kullanımı yüksek!</h3>
<p><strong>Temizlik komutları:</strong></p>
<pre><code class="language-mcfunction"># Kullanılmayan verileri temizle
/data remove storage mc:handler unused_data

# Eski zamanlamaları sil
/function custom_admin:schedule/clear_all

# Tag yenileme
/function custom_admin:group/tag_refresh
</code></pre>
<hr>
<h2>🔄 Uyumluluk Sorunları</h2>
<h3>Başka datapack ile çakışıyor!</h3>
<p><strong>Olası çözümler:</strong></p>
<ol>
<li><strong>Namespace kontrolü:</strong></li>
</ol>
<ul>
<li>GULCE: <code>custom_admin</code>, <code>glc_menu</code>, <code>glc_permissions</code>, <code>main</code></li>
<li>Bu namespace'leri kullanan başka datapack varsa çakışma olur</li>
</ul>
<ol start="2">
<li><strong>Scoreboard çakışması:</strong></li>
</ol>
<pre><code class="language-mcfunction"># GULCE scoreboards
glc.loop
gulce.used
gulce_id
glc.menu_cd
</code></pre>
<ol start="3">
<li><strong>Storage çakışması:</strong></li>
</ol>
<pre><code class="language-mcfunction"># GULCE storage
mc:handler
glc:loops
</code></pre>
<hr>
<h3>Mod/Plugin ile birlikte çalışır mı?</h3>
<p><strong>Uyumlu:</strong></p>
<ul>
<li>✅ Vanilla Minecraft</li>
<li>✅ Paper/Spigot (veri paketi olarak)</li>
<li>✅ Fabric (veri paketi olarak)</li>
</ul>
<p><strong>Uyumsuz olabilir:</strong></p>
<ul>
<li>⚠️ Kendi izin sistemi olan pluginler</li>
<li>⚠️ Command bloklayıcı pluginler</li>
<li>⚠️ Scoreboard yöneten modlar</li>
</ul>
<hr>
<h3>Realm'de çalışır mı?</h3>
<p>Evet! Minecraft Realms'da veri paketi olarak yüklenebilir.</p>
<p><strong>Kurulum:</strong></p>
<ol>
<li>Realm'i indir</li>
<li>Datapack'i ekle</li>
<li>Realm'e yükle</li>
<li>Oyuna gir ve <code>/reload</code> çalıştır</li>
</ol>
<hr>
<h2>💾 Veri Yönetimi</h2>
<h3>Veriler kaybolur mu?</h3>
<p><strong>Veri kaydedilir:</strong></p>
<ul>
<li>✅ Gruplar</li>
<li>✅ İzinler</li>
<li>✅ Eylemler</li>
<li>✅ Zamanlamalar</li>
</ul>
<p><strong>Veri kaybolur:</strong></p>
<ul>
<li>❌ <code>/reload</code> sonrası geçici veriler</li>
<li>❌ Datapack kaldırılırsa tüm veriler</li>
</ul>
<hr>
<h3>Yedek nasıl alınır?</h3>
<p><strong>Manuel yedek:</strong></p>
<pre><code class="language-mcfunction"># Storage'ı kopyala
/data modify storage mc:backup groups set from storage mc:handler data.groups
/data modify storage mc:backup permissions set from storage mc:handler data.permissions
/data modify storage mc:backup actions set from storage mc:handler data.actions
</code></pre>
<p><strong>Dünya yedeği:</strong></p>
<ul>
<li>World klasörünü kopyalayın (önerilir)</li>
</ul>
<hr>
<h2>🆘 Hala Çözülmedi?</h2>
<h3>Debug modu nasıl açılır?</h3>
<pre><code class="language-mcfunction"># Detaylı log
/gamerule sendCommandFeedback true
/gamerule commandBlockOutput true

# Test modu
/function main:test
</code></pre>
<hr>
<h3>Destek nereden alınır?</h3>
<p><strong>Resmi kanallar:</strong></p>
<ul>
<li>📖 <a href="https://claude.ai/chat/Home">Dokümantasyon</a></li>
<li>🐛 <a href="https://github.com/ToolkitMC/glc_permissions/issues">GitHub Issues</a></li>
<li>💬 <a href="https://github.com/ToolkitMC/glc_permissions/discussions">Discussions</a></li>
</ul>
<p><strong>Yardım isterken şunları ekleyin:</strong></p>
<ol>
<li>Minecraft versiyonu</li>
<li>Datapack versiyonu</li>
<li>Hata mesajı (varsa)</li>
<li>Kullandığınız komutlar</li>
<li><code>/datapack list</code> çıktısı</li>
</ol>
<hr>
<h2>🔗 İlgili Sayfalar</h2>
<ul>
<li><a href="https://claude.ai/chat/Quick-Start">Hızlı Başlangıç</a></li>
<li><a href="https://claude.ai/chat/Troubleshooting">Sorun Giderme</a></li>
<li><a href="https://claude.ai/chat/Command-Reference">Komut Referansı</a></li>
<li><a href="https://claude.ai/chat/Examples">Örnekler</a></li>
</ul>
<hr>
&lt;div align="center"&gt;
<p><strong>Sorunuz cevapsız kaldı mı?</strong></p>
<p><a href="https://github.com/ToolkitMC/glc_permissions/discussions/new">💬 Soru sorun!</a></p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html># ❓ Sık Sorulan Sorular (FAQ)

<div align="center">

<img src="https://via.placeholder.com/600x100/607D8B/ffffff?text=Frequently+Asked+Questions" alt="FAQ" width="100%">

</div>

<br>

> En çok sorulan soruların cevapları burada!

---

## 📑 İçindekiler

- [[Genel Sorular](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-genel-sorular)](#-genel-sorular)
- [[Kurulum Sorunları](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-kurulum-sorunlar%C4%B1)](#-kurulum-sorunları)
- [[İzin Sorunları](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-izin-sorunlar%C4%B1)](#-izin-sorunları)
- [[Grup Sorunları](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-grup-sorunlar%C4%B1)](#-grup-sorunları)
- [[Eylem Sorunları](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-eylem-sorunlar%C4%B1)](#-eylem-sorunları)
- [[Performans Sorunları](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-performans-sorunlar%C4%B1)](#-performans-sorunları)
- [[Uyumluluk Sorunları](https://claude.ai/chat/0a381e11-17ba-4439-8e10-398fcf8a6e61#-uyumluluk-sorunlar%C4%B1)](#-uyumluluk-sorunları)

---

## 🌟 Genel Sorular

### GULCE Permissions nedir?

GULCE Permissions, Minecraft veri paketleri için geliştirilmiş profesyonel bir izin yönetim sistemidir. Oyuncu yetkilerini, grup sistemlerini ve otomatik eylemleri yönetmenizi sağlar.

**Özellikler:**
- ✅ Grup tabanlı izin sistemi
- ✅ 14 farklı eylem türü
- ✅ Zamanlama sistemi
- ✅ Grafik menü arayüzü

---

### Hangi Minecraft versiyonlarında çalışır?

**Desteklenen versiyonlar:**
- Minecraft 1.21.x
- Minecraft 1.21.5+
- Pack Format: 94
- Minimum Format: 81

---

### Ücretsiz mi?

Evet! Tamamen ücretsiz ve açık kaynak kodludur (MIT Lisansı).

---

### Forge/Fabric mod gerektirir mi?

Hayır! Tamamen vanilla Minecraft veri paketi olarak çalışır. Hiçbir mod gerektirmez.

---

### Sunucu ve tek oyuncuda çalışır mı?

Evet! Hem multiplayer sunucularda hem de singleplayer dünyalarda kullanılabilir.

---

## 🔧 Kurulum Sorunları

### Datapack yüklenmiyor!

**Çözümler:**

1. **Doğru klasöre yerleştirin:**
```
world/
└── datapacks/
    └── glc_permissions-v1_0_20/
        ├── pack.mcmeta
        └── data/
```

2. **Pack.mcmeta dosyası var mı kontrol edin**

3. **Reload komutu çalıştırın:**
```mcfunction
/reload
```

4. **Datapack listesini kontrol edin:**
```mcfunction
/datapack list
```

5. **Manuel aktifleştirme:**
```mcfunction
/datapack enable "file/glc_permissions-v1_0_20"
```

---

### "Sistem yüklendi" mesajı görünmüyor!

**Kontrol listesi:**
- [ ] `/reload` komutunu çalıştırdınız mı?
- [ ] Chat'te mesajları görebiliyor musunuz?
- [ ] Datapack enabled durumda mı? (`/datapack list`)
- [ ] Pack.mcmeta dosyası doğru formatlanmış mı?

---

### Eski versiyondan güncelleme nasıl yapılır?

```mcfunction
# 1. Eski versiyonu devre dışı bırak
/datapack disable "file/glc_permissions-v1_0_19"

# 2. Yeni versiyonu aktifleştir
/datapack enable "file/glc_permissions-v1_0_20"

# 3. Reload
/reload
```

> ⚠️ **Önemli:** Güncelleme öncesi yedek alın!

---

## 🔐 İzin Sorunları

### İzinler çalışmıyor!

**Adım adım kontrol:**

1. **Tag kontrolü:**
```mcfunction
/tag @s list
```

2. **İzin doğru tanımlanmış mı:**
```mcfunction
/data get storage mc:handler data.permissions
```

3. **Tag yenileme:**
```mcfunction
/function custom_admin:group/tag_refresh
```

4. **Sistem yeniden yükleme:**
```mcfunction
/reload
```

---

### İzin verdim ama oyuncu alamıyor!

**Olası nedenler:**

1. **Oyuncu adı yanlış yazılmış**
```mcfunction
# Doğru
/function custom_admin:add/permission {player:"Notch",permission:"test"}

# Yanlış
/function custom_admin:add/permission {player:"notch",permission:"test"}
```

2. **İzin adı hatalı**
```mcfunction
# Doğru format
permission:"category.action"

# Yanlış format
permission:"category action"
permission:"category/action"
```

3. **Grup önceliği düşük**
- Başka bir grup aynı izni engelliyorsa öncelik değerlerini kontrol edin

---

### Joker (*) izinler çalışıyor mu?

Hayır, şu anda joker izin desteği yoktur. Her izni manuel olarak tanımlamanız gerekir.

**Gelecek güncellemede planlanıyor:**
```mcfunction
# Yakında
permission:"admin.*"  # admin.* altındaki tüm izinler
```

---

## 👥 Grup Sorunları

### Grup oluşturuluyor ama görünmüyor!

**Kontrol:**

1. **Grup listesini görüntüle:**
```mcfunction
/function custom_admin:group/list_all
```

2. **Storage kontrol:**
```mcfunction
/data get storage mc:handler data.groups
```

3. **Grup bilgileri:**
```mcfunction
/function custom_admin:group/info {id:"grup_id"}
```

---

### Oyuncu gruba eklendi ama izinleri yok!

**Çözüm:**

1. **Gruba izin eklendi mi kontrol edin:**
```mcfunction
/function custom_admin:group/info {id:"grup_id"}
```

2. **Tag yenileme:**
```mcfunction
/function custom_admin:group/tag_refresh
```

3. **Manuel tag kontrolü:**
```mcfunction
/tag OyuncuAdi list
```

---

### Öncelik sistemi nasıl çalışır?

**Öncelik kuralı:**
- Yüksek öncelik = Daha güçlü
- 0-100 arası değer
- Çakışma olduğunda yüksek öncelik kazanır

**Örnek:**
```mcfunction
Admin grubu (priority:100)
Mod grubu (priority:75)
VIP grubu (priority:50)
Üye grubu (priority:0)
```

Bir oyuncu hem VIP hem Mod ise → Mod izinleri geçerlidir (75 > 50)

---

## ⚡ Eylem Sorunları

### Eylemler tetiklenmiyor!

**Kontrol listesi:**

1. **İzin var mı:**
```mcfunction
execute if entity @s[tag=perm.your.permission] run say İzin var!
```

2. **Cooldown kontrolü:**
```mcfunction
/scoreboard players get @s gulce.used
```

3. **Manuel çalıştırma testi:**
```mcfunction
/function custom_admin:execute/action {permission:"your.permission"}
```

4. **Eylem tanımlı mı:**
```mcfunction
/data get storage mc:handler data.actions
```

---

### Cooldown nasıl sıfırlanır?

**Manuel sıfırlama:**
```mcfunction
/scoreboard players set @s gulce.used 0
```

**Tüm oyuncular için:**
```mcfunction
/scoreboard players set @a gulce.used 0
```

---

### Give eylemi item vermiyor!

**Kontroller:**

1. **Item ID doğru mu:**
```mcfunction
# Doğru
item:"diamond_sword"

# Yanlış
item:"diamondsword"
item:"Diamond Sword"
```

2. **NBT formatı doğru mu:**
```mcfunction
# Doğru
nbt:'{Enchantments:[{id:"sharpness",lvl:5}]}'

# Yanlış
nbt:"{Enchantments:[{id:'sharpness',lvl:5}]}"
```

3. **Count değeri pozitif mi:**
```mcfunction
count:1  # Doğru
count:0  # Yanlış - item vermez
```

---

### Teleport eylemi çalışmıyor!

**Kontrol:**
```mcfunction
# Koordinatlar doğru mu?
x:0, y:100, z:0

# Dimension kontrolü
# Teleport sadece aynı dimension içinde çalışır
```

---

## 📊 Performans Sorunları

### Sunucu lagliyor!

**Optimizasyon adımları:**

1. **Loop değerini artırın:**
```mcfunction
# Daha yavaş ama performanslı
/data modify storage glc:loops config[{name:"main"}].value set value 10
```

2. **Gereksiz zamanlamaları temizleyin:**
```mcfunction
/function custom_admin:schedule/list
/function custom_admin:schedule/clear_all
```

3. **Aktif olmayan izinleri silin:**
```mcfunction
/function custom_admin:remove/permission {player:"InaktifOyuncu",permission:"*"}
```

---

### TPS düşüyor!

**TPS optimizasyonu:**

| Sunucu Boyutu | Önerilen Loop Value |
|---------------|---------------------|
| 1-10 oyuncu | 6 |
| 10-50 oyuncu | 8 |
| 50+ oyuncu | 10 |

**Cooldown'ları artırın:**
```mcfunction
# Kısa cooldown (kötü)
cooldown:5

# Uzun cooldown (iyi)
cooldown:60
```

---

### Bellek kullanımı yüksek!

**Temizlik komutları:**

```mcfunction
# Kullanılmayan verileri temizle
/data remove storage mc:handler unused_data

# Eski zamanlamaları sil
/function custom_admin:schedule/clear_all

# Tag yenileme
/function custom_admin:group/tag_refresh
```

---

## 🔄 Uyumluluk Sorunları

### Başka datapack ile çakışıyor!

**Olası çözümler:**

1. **Namespace kontrolü:**
- GULCE: `custom_admin`, `glc_menu`, `glc_permissions`, `main`
- Bu namespace'leri kullanan başka datapack varsa çakışma olur

2. **Scoreboard çakışması:**
```mcfunction
# GULCE scoreboards
glc.loop
gulce.used
gulce_id
glc.menu_cd
```

3. **Storage çakışması:**
```mcfunction
# GULCE storage
mc:handler
glc:loops
```

---

### Mod/Plugin ile birlikte çalışır mı?

**Uyumlu:**
- ✅ Vanilla Minecraft
- ✅ Paper/Spigot (veri paketi olarak)
- ✅ Fabric (veri paketi olarak)

**Uyumsuz olabilir:**
- ⚠️ Kendi izin sistemi olan pluginler
- ⚠️ Command bloklayıcı pluginler
- ⚠️ Scoreboard yöneten modlar

---

### Realm'de çalışır mı?

Evet! Minecraft Realms'da veri paketi olarak yüklenebilir.

**Kurulum:**
1. Realm'i indir
2. Datapack'i ekle
3. Realm'e yükle
4. Oyuna gir ve `/reload` çalıştır

---

## 💾 Veri Yönetimi

### Veriler kaybolur mu?

**Veri kaydedilir:**
- ✅ Gruplar
- ✅ İzinler
- ✅ Eylemler
- ✅ Zamanlamalar

**Veri kaybolur:**
- ❌ `/reload` sonrası geçici veriler
- ❌ Datapack kaldırılırsa tüm veriler

---

### Yedek nasıl alınır?

**Manuel yedek:**
```mcfunction
# Storage'ı kopyala
/data modify storage mc:backup groups set from storage mc:handler data.groups
/data modify storage mc:backup permissions set from storage mc:handler data.permissions
/data modify storage mc:backup actions set from storage mc:handler data.actions
```

**Dünya yedeği:**
- World klasörünü kopyalayın (önerilir)

---

## 🆘 Hala Çözülmedi?

### Debug modu nasıl açılır?

```mcfunction
# Detaylı log
/gamerule sendCommandFeedback true
/gamerule commandBlockOutput true

# Test modu
/function main:test
```

---

### Destek nereden alınır?

**Resmi kanallar:**
- 📖 [[Dokümantasyon](https://claude.ai/chat/Home)](Home)
- 🐛 [[GitHub Issues](https://github.com/ToolkitMC/glc_permissions/issues)](https://github.com/ToolkitMC/glc_permissions/issues)
- 💬 [[Discussions](https://github.com/ToolkitMC/glc_permissions/discussions)](https://github.com/ToolkitMC/glc_permissions/discussions)

**Yardım isterken şunları ekleyin:**
1. Minecraft versiyonu
2. Datapack versiyonu
3. Hata mesajı (varsa)
4. Kullandığınız komutlar
5. `/datapack list` çıktısı

---

## 🔗 İlgili Sayfalar

- [[Hızlı Başlangıç](https://claude.ai/chat/Quick-Start)](Quick-Start)
- [[Sorun Giderme](https://claude.ai/chat/Troubleshooting)](Troubleshooting)
- [[Komut Referansı](https://claude.ai/chat/Command-Reference)](Command-Reference)
- [[Örnekler](https://claude.ai/chat/Examples)](Examples)

---



**Sorunuz cevapsız kaldı mı?**

[[💬 Soru sorun!](https://github.com/ToolkitMC/glc_permissions/discussions/new)](https://github.com/ToolkitMC/glc_permissions/discussions/new)

</div>