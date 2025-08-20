# DOM XSS Sömürü Raporu – DVWA (Damn Vulnerable Web Application)

-------------------
# Hedef
- Uygulama: DVWA  
- Modül: XSS (DOM-Based)  
- Güvenlik Seviyesi: Low, Medium, High (Üç Seviye Analizi)

-------------------

# Kullanılan Araçlar
- Kali Linux  
- Web Browser (Firefox veya Chrome)
- Burp Suite Community Edition

-------------------

# Genel Açıklama

DOM XSS (Document Object Model tabanlı XSS), kullanıcıdan alınan girdinin sunucuya gitmeden tarayıcı tarafındaki JavaScript tarafından işlenip doğrudan DOM'a eklenmesiyle ortaya çıkan bir güvenlik açığıdır.  

DVWA uygulamasında bu zafiyet Low, Medium ve High seviyelerde farklı kontrol mekanizmaları ile simüle edilmiştir. Aşağıda her seviye için tespit ve sömürü detayları verilmiştir.

-------------------

# Seviyelere Göre Sömürü ve Analiz

## Low Seviyesi

- Filtreleme: Yok  
- Davranış: Kullanıcıdan gelen `default` parametresi doğrudan DOM'a yazdırılıyor.  
- Sonuç:
  - Klasik `<script>alert(1)</script>` payload'u başarılı şekilde çalıştı.
  - DOM manipülasyonu tamamen savunmasız.

-------------------

## Medium Seviyesi

- Filtreleme:
  - `<script>` etiketleri kontrol edilip engelleniyor.
  - Ancak diğer HTML tag’leri ve event attribute’leri filtrelenmiyor.
- Davranış:
  - Yardım kısmındaki yönergede belirtildiği gibi `<select>` bloğundan çıkıp img etiketi ile XSS tetiklendi.
  - Kullanılan payload:
    ```html
    English>/option></select><img src='x' onerror='alert(1)'>
    ```
- Sonuç:
  - Basit script tag filtrelemesi yetersiz.
  - Event attribute ve HTML injection ile XSS kolayca yapılabiliyor.

-------------------

## High Seviyesi

- Filtreleme:
  - Sunucu tarafında `default` parametresi sadece `English`, `French`, `German` ve `Spanish` değerlerini kabul eden bir whitelist kontrolünden geçiyor.
  - Script tag veya diğer HTML tag’leri whitelist yüzünden query parametresinden enjekte edilemiyor.
- Davranış:
  - `#` (hash) üzerinden payload denemeleri yapıldı. Ancak `<script>` etiketi çalışmadı.
  - `<img onerror>` ve `<svg onload>` gibi payloadlar da çalıştırılamadı.
  - Whitelist ve JavaScript yapısı nedeniyle High seviyede DOM XSS başarılı şekilde sömürülemedi.
- Sonuç:
  - High seviyede DOM XSS engellenmiş durumda.
  - Parametre whitelist yaklaşımı etkili bir koruma sağlıyor.

-------------------

# Güvenlik Önerileri

- Regex veya basit filtreleme yerine bağlama duyarlı (context-aware) input validation yapılmalı.
- DOM manipülasyonlarında `innerHTML` yerine `textContent` veya `innerText` kullanılmalı.
- Kullanıcı girdileri DOM içine eklenmeden önce encode edilmelidir.

-------------------

# Hazırlayan
**Ad Soyad:** Ahmet Yasin YILMAZ  
**Tarih:** 02.08.2025  
**Araçlar:** Kali Linux – DVWA  
