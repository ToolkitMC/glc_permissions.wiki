# ⚡ Hızlı Başlangıç

<div align="center">

<img src="https://via.placeholder.com/600x100/4CAF50/ffffff?text=Quick+Start+Guide" alt="Quick Start" width="100%">

</div>

<br>

> 5 dakikada GULCE Permissions System'i kurun ve kullanmaya başlayın!

---

## 📦 Kurulum (2 Dakika)

### Adım 1: İndirin
```bash
# Repository'den indirin
wget https://github.com/ToolkitMC/glc_permissions/releases/latest/download/glc_permissions.zip
```

### Adım 2: Kurun
```bash
# World klasörünüze kopyalayın
world/
└── datapacks/
    └── glc_permissions-v1_0_20/
```

### Adım 3: Aktifleştirin
```mcfunction
/function glc_permissions:setup
```

✅ Kurulum tamamlandı! Şu mesajı görmelisiniz:
```
[Gulce's Permissions] Sistem yüklendi!
```

---

## 🎮 İlk Kullanım (3 Dakika)

### 1. Admin Olun
```mcfunction
/tag @s add gulce_admin
```

### 2. Menüyü Alın
```mcfunction
/function glc_menu:handler/utils/give_menu_opener
```

### 3. Menüyü Açın
Sağ tıklayın veya:
```mcfunction
/function glc_menu:open/menu
```

---

## 🚀 İlk İzninizi Oluşturun

### Basit Bir İzin
```mcfunction
/function custom_admin:add/permission {
  player:"OyuncuAdi",
  permission:"vip.fly"
}
```

### İzinli Eylem Ekleyin
```mcfunction
/function custom_admin:add/action_command {
  permission:"vip.fly",
  command:"effect give @s levitation 999999 1 true"
}
```

### Cooldown Ekleyin
```mcfunction
/function custom_admin:add/add_cooldown {
  permission:"vip.fly",
  cooldown:60
}
```

---

## 👥 İlk Grubunuzu Oluşturun

### 1. Grup Oluştur
```mcfunction
/function custom_admin:group/create {
  id:"vip",
  name:"VIP",
  priority:50
}
```

### 2. İzin Ekle
```mcfunction
/function custom_admin:group/add_permission {
  id:"vip",
  permission:"vip.fly"
}
```

### 3. Üye Ekle
```mcfunction
/function custom_admin:group/add_member {
  group:"vip",
  player:"OyuncuAdi"
}
```

---

## 🎯 Popüler Kullanım Senaryoları

### Senaryo 1: Spawn'a ışınlanma
```mcfunction
# Eylem oluştur
/function custom_admin:add/action_teleport {
  permission:"spawn.tp",
  x:0,
  y:100,
  z:0
}

# Cooldown ekle (5 dakika)
/function custom_admin:add/add_cooldown {
  permission:"spawn.tp",
  cooldown:300
}

# Oyuncuya ver
/function custom_admin:add/permission {
  player:"OyuncuAdi",
  permission:"spawn.tp"
}
```

### Senaryo 2: Günlük Ödül
```mcfunction
# Ödül eylemi
/function custom_admin:add/action_give {
  permission:"daily.reward",
  item:"diamond",
  count:5
}

# Zamanlama ekle (24 saat)
/function custom_admin:schedule/add {
  permission:"daily.reward",
  delay:86400,
  repeat:true
}
```

### Senaryo 3: Moderatör Grubu
```mcfunction
# Grup oluştur
/function custom_admin:group/create {
  id:"mod",
  name:"Moderatör",
  priority:75
}

# İzinler ekle
/function custom_admin:group/add_permission {id:"mod",permission:"mod.kick"}
/function custom_admin:group/add_permission {id:"mod",permission:"mod.mute"}
/function custom_admin:group/add_permission {id:"mod",permission:"mod.warn"}

# Üye ekle
/function custom_admin:group/add_member {
  group:"mod",
  player:"ModeratorAdi"
}
```

---

## 🔍 Sık Sorulan Sorular

### Menü açılmıyor?
```mcfunction
# 1. Admin tag'iniz var mı?
/tag @s add gulce_admin

# 2. Item'i yeniden alın
/function glc_menu:handler/utils/give_menu_opener

# 3. Cooldown kontrol edin
/scoreboard players get @s glc.menu_cd
```

### İzinler çalışmıyor?
```mcfunction
# Tag'leri kontrol edin
/tag @s list

# Tag'leri yenileyin
/function custom_admin:group/tag_refresh

# Sistemi yeniden yükleyin
/reload
```

### Eylemler tetiklenmiyor?
```mcfunction
# İzin kontrolü
execute if entity @s[tag=perm.your.permission] run say İzin var!

# Manuel çalıştırma
/function custom_admin:execute/action {permission:"your.permission"}

# Cooldown sıfırla
/scoreboard players set @s gulce.used 0
```

---

## 📚 Sonraki Adımlar

Sistemi öğrenmeye devam edin:

1. **[[İzin Sistemi](https://claude.ai/chat/Permission-System)](Permission-System)** - Detaylı izin yönetimi
2. **[[Grup Sistemi](https://claude.ai/chat/Group-System)](Group-System)** - Grup yapılandırması
3. **[[Eylem Sistemi](https://claude.ai/chat/Action-System)](Action-System)** - Tüm eylem türleri
4. **[[Zamanlama](https://claude.ai/chat/Scheduling)](Scheduling)** - Otomatik görevler
5. **[[API Referansı](https://claude.ai/chat/API-Reference)](API-Reference)** - Entegrasyon
6. **[[Örnekler](https://claude.ai/chat/Examples)](Examples)** - Hazır yapılandırmalar

---

## 🎓 Video Rehberler

> 📹 Yakında eklenecek!

---

## 💬 Yardım

Sorunuz mu var?

- 📖 [[Tam Dokümantasyon](https://claude.ai/chat/Home)](Home)
- 🐛 [[Sorun Giderme](https://claude.ai/chat/Troubleshooting)](Troubleshooting)
- 💡 [[GitHub Issues](https://github.com/ToolkitMC/glc_permissions/issues)](https://github.com/ToolkitMC/glc_permissions/issues)
- 💬 [[Discussions](https://github.com/ToolkitMC/glc_permissions/discussions)](https://github.com/ToolkitMC/glc_permissions/discussions)

---

<div align="center">

**Hazırsınız! İyi kullanımlar! 🚀**

[[🔙 Ana Sayfa](https://claude.ai/chat/Home)](Home) | [[📖 Tam Dokümantasyon](https://claude.ai/chat/Documentation)](Documentation)

</div>