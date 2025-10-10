---
title: "Laravel"
nav_order: 3
---

# Laravel – Začínáme s vývojem

## 🔧 Framework

Laravel je moderní PHP framework pro vývoj webových aplikací.

🔗 Laravel GitHub Repository [https://github.com/laravel](https://github.com/laravel)

---

## 📚 Dokumentace

Oficiální dokumentace Laravelu:

- 🔗 Laravel Docs na GitHubu [https://github.com/laravel/docs](https://github.com/laravel/docs)
- 🔗 Laravel Docs na webu [https://laravel.com/docs/](https://laravel.com/docs/)

---

## 🚀 Tutoriály

Skvělý průvodce pro první aplikaci:

- 🔗 Začínáme s Laravelem – oficiální tutoriál [https://laravel.com/learn/getting-started-with-laravel](https://laravel.com/learn/getting-started-with-laravel)
- 🔗 Laravel Bootcamp na GitHubu [https://github.com/laravel/bootcamp](https://github.com/laravel/bootcamp)


## 🪟 Jak si nainstalovat prostředí

## 🪟 WINDOWS PowerShell Script

> Spusť jako administrátor. Příkaz nainstaluje PHP, Composer a Laravel installer.
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.4'))
```
> Příkaz nainstaluje PHP, Composer, a Laravel installer 

---

## 🚀 Vývoj nové aplikace
🧪 zalození nové aplikace:
laravel new example-app
🧪 Spuštění vývojového serveru:
cd example-app
npm install && npm run build
composer run dev
🌐 Web bude dostupný na lokální stanici: [http://localhost:8000](http://localhost:8000) 

---

## 💻 Vývojové prostředí

- Doporučeno: **Visual Studio Code**
- Rozšíření pro kontrolu kódu: `@enabled laravel`
- Tip: Vyzkoušej **Laravel Boost** – AI asistenci pro vývoj

---

## ☁️ Prostředí pro běh aplikace v internetu:

- 🔗 Laravel Cloud [https://cloud.laravel.com/](https://cloud.laravel.com/) 
- 📺 Video průvodce na YouTube [https://youtu.be/cXVVoaekqT8](https://youtu.be/cXVVoaekqT8) 

---

## 🗄️ Práce s databází

Pomocí Artisan Tinker:
php artisan tinker
DB::select('SELECT ......')
exit

---

## 📺 YouTube kanál

- 🔗 LaravelPHP na YouTube [https://www.youtube.com/@LaravelPHP](https://www.youtube.com/@LaravelPHP) 

---

## 📦 Alternativní vývojové prostředí

- 🔗 Laravel Homestead - připravený Vagrant box  [Laravel Homestead](https://github.com/laravel/homestead) 
