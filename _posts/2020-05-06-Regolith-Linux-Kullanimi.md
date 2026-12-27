---
layout: post
categories: [tools]
title: Regolith Linux Kullanımı
date: '2020-05-06'
redirect_from: ['/blog/tutorials/Regolith-Linux-Kullanimi/']
tags: ['regolith', 'linux', 'i3wm', 'gnome']
excerpt: Regolith Linux ile verimli bir çalışma ortamı oluşturma
---

Kısaca [Regolith](https://regolith-linux.org/) dağıtımından bahsetmek
istiyorum. Dağıtımı tercih etme sebebim, hiçbir ayar yapmadan, Gnome masaüstü ortamında
[i3](https://i3wm.org/) tiling window manager'i kullanmayı sağlayabilmesi.
Ancak zamanla sağladığı diğer özellikleri de sevmeye başladım. Eğer Ubuntu
kullanıyorsanız [PPA repo'su](https://regolith-linux.org/download/)nu ekleyerek
kullanmaya başlayabilirsiniz.

#### Tekrar masaüstü kullanmak

Tiling window manager kullanmaya başladığımdan beri hayatımdan masaüstü kavramı
çıkmıştı. Ubuntu 20.04 Focal ile masaüstü kullanma imkanına kavuştum.
masaüstüne duvar kağıdı koymak kullanıma görsellik katıyor, ayrıca PWA
kısayollarını da çağırmada kolaylık sağlıyor.

Kullanma pratiğim; masaüstünü scratchpad'e atıyorum, gerektiğinde çağırıyorum.
Açılışta aktif olması ve wallpaper atayabilmek için aşağıdaki ayarları yapmak
gerekiyor;
```bash
gsettings set org.gnome.gnome-flashback desktop true
echo "gnome.wallpaper: RESIM_DOSYASI" >> ~/.config/regolith/Xresources
xrdb -merge ~/.config/regolith/Xresources
```

* i3bar'da layout'u görüntüleyebilmek için
```bash
sudo apt install i3xrocks-keyboard-layout
```
layout gecisleri icin `alt-super-backspace`


~~Kurulumdan sonra eklediğim paketler;~~

~~sudo apt install i3xrocks-memory i3xrocks-time poppler-utils~~

~~Remontorie'yi çalıştırdığımda sadece keybinding penceresi geliyor, bunun
  yerine menüyü görüntüleyebilmek için;~~

~~/usr/bin/remontoire -c /etc/regolith/i3/config 2>/dev/null &~~

