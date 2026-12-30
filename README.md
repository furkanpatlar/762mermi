# 762mermi · 7.62mm Sniper Oyunu

Tarayıcıda çalışan, kurulum gerektirmeyen bir sniper nişan oyunu. Three.js (r128, CDN) ile prosedürel 3D, Web Audio API ile prosedürel ses.

## Kontroller
- Basılı tut: dürbün (zoom) + sürükle nişan
- ~0.4 sn sabit kalınca: ODAK (nefes tutma) halkası dolar, salınım azalır
- Bırak: ateş
- Sağ tık veya İPTAL alanına sürükleme: ateş etmeden kapat

## Çalıştırma (Live Server)
1. VS Code + Live Server eklentisi ile `index.html` dosyasına sağ tık → "Open with Live Server".
2. Veya herhangi bir statik sunucu ile `D:\762mermi` klasörünü servis et.

## GitHub Pages
Repo ayarlarından Pages → Source: `main` branch / root. Yayınlandıktan sonra `https://furkanpatlar.github.io/762mermi/` adresinden oynanır.

## Skorlar
`localStorage` anahtarları: `762mermi_best_classic`, `762mermi_best_timed`.
