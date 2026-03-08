<div align="center">

<img src="src/assets/logo.png" width="120" alt="KurtCleaner Logo" />

# KurtCleaner 🐺

**Windows için modern, taşınabilir sistem temizleme aracı**  
*A modern, portable system cleaner for Windows*

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)](https://python.org)
[![PyQt6](https://img.shields.io/badge/UI-PyQt6-green?style=flat-square)](https://pypi.org/project/PyQt6/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-lightgrey?style=flat-square&logo=windows)](https://microsoft.com/windows)
[![License](https://img.shields.io/badge/License-MIT-red?style=flat-square)](LICENSE)

</div>

---

## 📸 Özellikler / Features

| | Özellik | Feature |
|---|---|---|
| ⚡ | Hızlı & Derin Tarama | Quick & Deep Scan |
| 🛡 / ⚡ | Güvenli & Agresif Mod | Safe & Aggressive Mode |
| 🧠 | RAM Temizleme | RAM Cleaning |
| 💾 | SSD Optimizasyonu (TRIM) | SSD Optimization (TRIM) |
| 🚀 | Başlangıç Programı Yöneticisi | Startup Manager |
| 📁 | Büyük & Eski Dosya Bulucu | Large & Old File Finder |
| 📦 | Kurulu Uygulama Listesi | Installed App Browser |
| 🌍 | Türkçe / English | Turkish / English |
| 🎨 | Dark Mode UI | Dark Mode UI |

---

## 🔍 Tarama Modları / Scan Modes

### 🛡 Güvenli Mod (Safe)
Çalışan uygulamaların dosyalarına ve sistem kritik klasörlere dokunmaz. Günlük kullanım için önerilir.

- Windows Temp klasörleri (`%TEMP%`, `C:\Windows\Temp`)
- Tarayıcı önbellekleri (Chrome, Firefox, Edge, Opera)
- Son kullanılan dosyalar listesi
- Prefetch, thumbnail cache, icon cache, log dosyaları *(Derin Taramada)*

### ⚡ Agresif Mod (Aggressive)
Daha derin temizlik yapar. Çökme dökümleri (crash dumps), Delivery Optimization cache ve WinSxS temp dahil olur.

> **Not:** Agresif modda "silmeden önce sor" onayını açıp kapatabilirsiniz.

---

## 🚀 Kurulum ve Çalıştırma

### Hazır Exe (Önerilen)

Releases sayfasından `KurtCleaner.exe` dosyasını indirin ve çalıştırın. Python gerektirmez.

```
KurtCleaner.exe   ← tek dosya, taşınabilir
```

### Kaynak Koddan Çalıştırma

```bash
# 1. Depoyu klonla
git clone https://github.com/kullaniciadi/KurtCleaner.git
cd KurtCleaner

# 2. Bağımlılıkları yükle
pip install PyQt6 psutil

# 3. Çalıştır
cd src
python main.py
```

### Exe Build Etme

```bash
# Ek bağımlılık
pip install pyinstaller pillow

# Build
python -m PyInstaller KurtCleaner.spec --clean --noconfirm

# Çıktı: dist/KurtCleaner.exe
```

veya tek komutla:

```bash
build.bat
```

---

## 🗂 Proje Yapısı

```
KurtCleaner/
├── src/
│   ├── main.py                   # Giriş noktası
│   ├── gui/
│   │   ├── main_window.py        # Ana pencere
│   │   ├── sidebar.py            # Navigasyon
│   │   ├── scan_results.py       # Tarama sonuçları paneli
│   │   ├── large_files.py        # Büyük dosya bulucu
│   │   ├── unused_apps_panel.py  # Uygulama listesi
│   │   ├── startup_manager.py    # Başlangıç yöneticisi
│   │   ├── tools_panels.py       # RAM / SSD panelleri
│   │   ├── settings.py           # Ayarlar
│   │   ├── language_dialog.py    # Dil seçimi
│   │   └── components.py         # Ortak widget'lar, renkler
│   ├── cleaners/
│   │   ├── temp_cleaner.py       # Temp / sistem dosyaları
│   │   ├── browser_cleaner.py    # Tarayıcı önbellekleri
│   │   ├── ram_cleaner.py        # RAM temizleme
│   │   ├── ssd_optimizer.py      # TRIM komutu
│   │   ├── startup_manager.py    # Registry başlangıç girdileri
│   │   ├── large_files.py        # Büyük dosya tarayıcı
│   │   └── unused_apps.py        # Kurulu uygulama tespiti
│   ├── utils/
│   │   ├── config.py             # config.json okuma/yazma
│   │   ├── helpers.py            # Boyut formatı, locale, yardımcılar
│   │   └── logger.py             # Loglama
│   └── assets/
│       └── logo.png
├── locales/
│   ├── tr.json                   # Türkçe çeviriler
│   └── en.json                   # English translations
├── KurtCleaner.spec              # PyInstaller yapılandırması
├── build.bat                     # Windows build scripti
└── README.md
```

---

## ⚙️ Gereksinimler

| Gereksinim | Versiyon |
|---|---|
| Python | 3.10+ |
| PyQt6 | 6.4+ |
| psutil | 5.9+ |
| Windows | 10 / 11 |
| PyInstaller *(build için)* | 6.0+ |

---

## 🔒 Güvenlik Notları

- **Kalıcı silme:** Dosyalar Geri Dönüşüm Kutusu'na gitmez, doğrudan silinir.
- **Şifreler korunur:** Tarayıcı kayıtlı şifrelerine hiçbir zaman dokunulmaz.
- **Oturum cookie'leri:** `Ayarlar > Tarayıcı oturumlarını koru` seçeneği ile korunabilir.
- **Kilitli dosyalar:** Başka bir uygulama tarafından kullanılan dosyalar sessizce atlanır, hata üretmez.
- **PyInstaller güvenliği:** Uygulama kendi `_MEI*` geçici klasörlerine asla dokunmaz.
- **UAC:** RAM temizleme, SSD optimizasyonu ve sistem kayıt defteri erişimi için Windows yönetici izni istenir.

---

## 📋 Konfigürasyon

`config.json` dosyası uygulama ile aynı klasörde otomatik oluşturulur:

```json
{
  "language": "tr",
  "ask_before_delete": true,
  "keep_sessions": true,
  "unused_days": 30,
  "min_file_size_mb": 100,
  "min_file_age_days": 30
}
```

---

## 🤝 Katkıda Bulunma

Pull request'ler memnuniyetle karşılanır. Büyük değişiklikler için önce bir issue açarak tartışalım.

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/yenilik`)
3. Değişikliklerinizi commit edin (`git commit -m 'feat: yeni özellik'`)
4. Branch'i push edin (`git push origin feature/yenilik`)
5. Pull Request açın

---

## 📄 Lisans

[MIT](LICENSE) — Kerim, 2026
