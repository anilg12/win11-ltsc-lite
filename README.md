<p align="center">
  <img src="poster.png" alt="Hafifletilmiş Windows 11 Enterprise LTSC" width="620">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=900&color=34E0C4&center=true&vCenter=true&width=720&lines=Hafifletilmi%C5%9F+Windows+11+LTSC;Bo%C5%9Fta+1.8+GB+RAM;2034'e+kadar+g%C3%BCvenlik+g%C3%BCncellemesi;%C5%9Eeffaf+ve+do%C4%9Frulanabilir" alt="typing">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Temel-Windows%2011%20LTSC%202024-2563EB?style=for-the-badge">
  <img src="https://img.shields.io/badge/Bo%C5%9Fta%20RAM-1.8%20GB-16A34A?style=for-the-badge">
  <img src="https://img.shields.io/badge/G%C3%BCncelleme-2034'e%20kadar-16A34A?style=for-the-badge">
  <img src="https://img.shields.io/badge/Olu%C5%9Fturuldu-NTLite-0EA5E9?style=for-the-badge">
  <img src="https://img.shields.io/badge/Mimari-x64-64748B?style=for-the-badge">
</p>

---

## Bu nedir?

Windows 11 Enterprise LTSC 2024 tabanlı, **NTLite ile hafifletilmiş** bir kurulum yapılandırması. Amaç: eski veya ikincil makinelerde gereksiz yük olmadan çalışan, telemetrisi kısılmış, yalın bir sistem.

**Bu repoda ISO yok**, Microsoft'un imajını yeniden dağıtmak lisansa aykırı. Onun yerine tarifi var: `preset.xml`. Bunu kendi resmi ISO'nuza uygulayıp aynı sonucu **kendiniz üretiyorsunuz**, yani bana güvenmenize gerek yok.

---

## Boşta RAM: 1.8 GB

<p align="center">
  <img src="ram-usage.png" alt="Boşta 1.8 GB RAM kullanımı" width="560">
</p>

<p align="center"><sub>Sanal makinede (4 GB atanmış), masaüstünde, arka plan servisleri açıkken ölçüldü. Gerçek donanımda önbellek davranışına göre rakam değişebilir.</sub></p>

---

## Neler değişti

- **94 bileşen kaldırıldı:** Xbox, Copilot, eski medya araçları ve benzerleri
- **Telemetri en alt seviyede (Security)**, izleme kapalı
- **Windows Update ve Güvenlik Duvarı yerinde**, LTSC olduğu için **2034'e kadar** güvenlik güncellemesi geliyor

> [!WARNING]
> Bu **agresif** bir sürüm. Hafif olsun diye **VPN istemcisi, Sistem Geri Yükleme ve Windows Defender arayüzü** de gitti. O yüzden ana iş makinesi için değil, **ikincil, kiosk, test ya da atölye** makineleri için düşündüm. Tam liste `preset.xml` içinde.

---

## Nasıl kendiniz üretirsiniz

1. **Resmi Windows 11 Enterprise LTSC 2024 ISO'sunu** indirin (Microsoft kaynağından).
2. [NTLite](https://www.ntlite.com)'ı kurun.
3. ISO'yu NTLite'a ekleyin, `install.wim` içindeki LTSC sürümünü yükleyin.
4. **Ön Ayarlar → İçe Aktar** ile bu repodaki `preset.xml` dosyasını yükleyin.
5. **Uygula → İşlemi Başlat** ile yeni ISO'nuzu oluşturun.

ISO sizin temiz kaynağınızdan, bu preset ile üretildiği için tamamen sizin kontrolünüzde.

---

## Doğrulama

| | |
|---|---|
| **Temel imaj** | Windows 11 Enterprise LTSC 2024, build 26100, resmi Microsoft imajı |
| **SHA-256** (ürettiğim ISO) | `381B1F33DCFD15B4FBA5A6451C8FE2B65648E3EFE8D115F44539A4E30F9F5B64` |
| **En güçlü doğrulama** | `preset.xml`'i **kendi** resmi ISO'nuza uygulayıp aynısını üretmeniz |

Paylaşılan bir ISO olmadığı için VirusTotal gibi bir tarama linki de yok. ISO'yu **kendi Microsoft kaynağınızdan** bu `preset.xml` ile **kendiniz üretiyorsunuz**; içine ne girdiğini `preset.xml` satır satır gösteriyor, SHA-256 de benim ürettiğim dosyayla karşılaştırmak için. Yine de kurmadan önce kendi antivirüsünüzle taramanızı öneririm.

---

## Yasal not

Microsoft Windows, Microsoft Corporation'ın tescilli ürünüdür ve telif hakkıyla korunur. Bu repo **hiçbir Windows imajını dağıtmaz**; yalnızca bir NTLite yapılandırma dosyası (`preset.xml`) içerir. Windows'u Microsoft'un kendi resmi kaynaklarından edinmek ve geçerli bir lisans kullanmak son kullanıcının sorumluluğundadır.

---

<p align="center">
  <sub>Anıl Gül · <a href="https://github.com/anilg12">github.com/anilg12</a></sub>
</p>
