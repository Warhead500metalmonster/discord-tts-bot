# Discord Türkçe TTS Botu

Ses kanalına gelip, çağrıldığı yazı kanalına yazılan mesajları Türkçe sesli okuyan Discord botu.

- `ELEVENLABS_API_KEY` tanımlıysa **ElevenLabs** sesleriyle (varsayılan Eleven v3, Türkçe) okur; değilse Microsoft Edge'in **Emel** sesiyle.
- Seçilen ses olmazsa (kredi biterse vs.) sırayla Emel'e, o da olmazsa Google sesine geçer.
- ElevenLabs sesleri `bot.py` içindeki `ELEVEN_SESLER` listesinden gelir; yeni ses için oraya `"Ad": "voice_id"` ekle.
- Yazılan mesaj ~0,3 saniyede okunmaya başlar (bağlantı önceden açık tutulur, ses parça parça çalınır).
- Sadece botla aynı ses kanalında olanların yazdıkları okunur.
- Linkler "link geldi", dosyalar "dosya geldi" diye okunur; emojiler atlanır. Bir mesajdan en fazla 1000 karakter okunur.
- 300 karakterden uzun mesajlar ElevenLabs kredisi harcamasın diye Emel'le okunur.
- Kanalda kimse kalmayınca bot kendiliğinden çıkar; ses bağlantısı koparsa kendini yeniden bağlar.
- `/voice`, `/mode`, `/myvoice` ve `/block` seçimleri dosyaya kaydedilir, bot yeniden başlasa da kalır.

## Komutlar

| Komut | Ne yapar |
|---|---|
| `/join` | Bulunduğun ses kanalına gelir, komutu yazdığın kanala yazılanları okur |
| `/leave` | Ses kanalından çıkar |
| `/voice` | Okuma sesini değiştirir (sunucunun sesi) |
| `/myvoice` | Senin mesajlarının hangi sesle okunacağını seçer |
| `/mode` | ElevenLabs modunu seçer: Duygulu (v3, varsayılan) ya da Hızlı (Flash) |
| `/block` | (Admin) Seçilen kişi botu kullanamaz, mesajları okunmaz |
| `/unblock` | (Admin) Engeli kaldırır |
| `/blocklist` | (Admin) Engellenenleri listeler |
| `/skip` | Şu an okunan mesajı keser, sıradakine geçer |

## Kurulum (Windows)

1. Python 3.12 kur.
2. Klasörde:
   ```bash
   python -m venv .venv
   ```
   ```bash
   .venv\Scripts\python -m pip install -r requirements.txt
   ```
3. `.env.example` dosyasını `.env` olarak kopyala ve bot token'ını yaz.
4. [Discord Developer Portal](https://discord.com/developers/applications) → uygulaman → **Bot** sekmesinde **Message Content Intent**'i aç ve **Save Changes**'a bas.
5. Botu sunucuna ekle (`CLIENT_ID` yerine uygulama ID'sini yaz):
   `https://discord.com/oauth2/authorize?client_id=CLIENT_ID&scope=bot+applications.commands&permissions=3214336`
6. `baslat.bat`'a çift tıkla.

## Yasal ve gizlilik

- **Lisans:** Kod [MIT Lisansı](LICENSE) ile sunulur. Hiçbir garanti verilmez. `requirements.txt` içindeki paketler kendi lisanslarıyla gelir.
- **Okunan mesajlar nereye gider?** Bot bir mesajı seslendirmek için metnini seçilen sese göre **ElevenLabs**'a, **Microsoft**'a ya da **Google**'a gönderir. Kimin yazdığını göndermez. Bu şirketlerin gizlilik politikaları geçerlidir.
- **Ne saklanır?** Botun çalıştığı bilgisayarda sadece ses ve mod seçimleri, engellenen kişiler ve bunların Discord kimlik numaraları durur. Bot mesajları dosyaya kaydetmez.
- **Botu sunucuna ekliyorsan** üyelere mesajların seslendirilmek için bu servislere gönderildiğini söyle. Okunmasını istemeyen, bot varken o ses kanalında yazmamalı; yönetici `/block` ile birinin mesajlarını tamamen dışarıda bırakabilir.
- **Sesler:** Gerçek bir kişinin sesini kopyalayıp eklemek için o kişinin açık iznini al. Sesi birini kandırmak ya da taklit etmek için kullanma.
- **Servis şartları:** Microsoft Edge ve Google sesleri bu şirketlerin resmi bir API'si üzerinden alınmaz, her an kapanabilir. ElevenLabs için kendi hesabının şartları geçerlidir.
- **Markalar:** Resmi olmayan bir projedir. Discord, ElevenLabs, Microsoft ve Google ile bağlantısı yoktur. Adlar ve markalar sahiplerine aittir.
