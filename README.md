# 🚀 Enough-Samil

<p align="center">
  <img src="https://img.shields.io/github/stars/rxysagoluyor/Enough-Samil?style=for-the-badge&color=orange" alt="Stars">
  <img src="https://img.shields.io/github/forks/rxysagoluyor/Enough-Samil?style=for-the-badge&color=blue" alt="Forks">
</p>

---

## 📌 Proje Hakkında
**Enough-Samil**, Python dili ile geliştirilmiş, hızlı, kararlı ve etkili bir yönetim paneli/araç setidir. Tamamen mobil uyumlu olup Termux üzerinde sorunsuz çalışacak şekilde optimize edilmiştir.

## 🛠️ Sıfırdan Kurulum ve Çalıştırma

Termux üzerinde projeyi sıfırdan kurup çalıştırmak için aşağıdaki komutları sırasıyla terminale yapıştırın:

```bash
# Sistemi güncelleyin ve gerekli paketleri kurun
pkg update && pkg upgrade -y
pkg install git python -y

# Repoyu bilgisayarınıza/telefonunuza çekin
git clone [https://github.com/rxysagoluyor/Enough-Samil.git](https://github.com/rxysagoluyor/Enough-Samil.git)

# Proje dizinine giriş yapın
cd Enough-Samil

# Gerekli Python kütüphanelerini yükleyin
pip install -r requirements.txt

# Projeyi başlatın
python enough.py
