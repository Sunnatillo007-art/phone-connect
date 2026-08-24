# 📱 Phone Connect

Ikki telefon orasida real-time ulanish, ekran ulashish va fayl yuborish imkoniyatini beruvchi web-aplikacija.

## ✨ Xususiyatlari

- 🔐 **Kod orqali ulanish** - Unikal kod bilan telefonlarni bog'lash
- 🖥️ **Ekran ulashish** - Ekranni boshqa telefonga real-time ko'rsatish
- 📁 **Fayl yuborish** - Tez va xavfsiz fayl almashinuvi
- 🌐 **WebRTC** - Internet orqali to'g'ridan-to'g'ri ulanish
- 📱 **Mobil-friendly** - Barcha qurilmada ishlaydi

## 🚀 Ishlatish

### 1. Online (Tez)
```
https://Sunnatillo007-art.github.io/phone-connect/
```

### 2. Lokal (O'z kompyuterda)

**Python bilan:**
```bash
cd phone-connect
python -m http.server 8000
```

Keyin brauzerda oching:
```
http://localhost:8000
```

**Node.js bilan:**
```bash
npx http-server
```

## 📖 Qanday ishlata olish?

1. **Birinchi telefonda** - Kodingiz avtomatik ko'rinadi (masalan: `abc123def`)
2. **Ikkinchi telefonda** - O'sha kodni kiriting va "🔗 Ulanish" tugmasini bosing
3. **Ekran ulashish:**
   - "🖥️ Ekranimni ulashish" tugmasini bosing
   - Boshqa telefon ruxsat berilsa, ekran ko'rinadi
4. **Fayl yuborish:**
   - Fayl tanlang va "📤 Fayl yuborish" tugmasini bosing
   - Boshqa telefonda yuklab olish havolasi paydo bo'ladi

## 🔧 Texnologiyalar

- **PeerJS** - WebRTC wrapper
- **HTML5** - Media Capture API
- **Vanilla JavaScript** - Frameworksiz

## ⚙️ O'z serveri ornatish (Optional)

### Node.js TURN/STUN serveri

```bash
npm install peer
node_modules/.bin/peerjs --port 9000
```

Keyin `index.html` da shuni o'zgartiring:
```javascript
peer = new Peer({
    host: 'localhost',
    port: 9000,
    path: '/'
});
```

## 🐳 Docker orqali

```dockerfile
FROM node:16-alpine
WORKDIR /app
RUN npm install peer
EXPOSE 9000
CMD ["node_modules/.bin/peerjs", "--port", "9000"]
```

## 📝 Litsenziya

MIT License - Erkin foydalanishingiz mumkin

## 👨‍💻 Muallif

[Sunnatillo007-art](https://github.com/Sunnatillo007-art)

---

**Masalalar yoki takliflar bo'lsa, issue oching!** 🎉
