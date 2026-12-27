---
layout: post
categories: [tools]
title: VscodeVim kullanimi
date: '2025-06-26'
redirect_from: ['/blog/tech/vscodevim-notlari/']
tags: ['vim', 'vscode', 'vim-surround']
excerpt: VscodeVim eklentilerini etkili kullanmak
---

- `vim-surround`'ta satıra html etiketi girmek için `y s $ <` tuş kombinasyonuna basarak açılan popup'a gireceğimiz etiketi yazabiliriz.
bir tane örnek yapalım: bu satırın başına ve sonuna yorum etiketlerini girerek sayfada görüntülenmesini engellemek için `!--` yazdım ve aşağıdaki gibi bir satır oluşturdu:
<!-->bir tane örnek yapalım:</!-->
Daha sonra editleyip başındaki ve sonunda düzenleme yapıyorum. Yani tam bir çözüm değil, ama şimdilik bulabildiğim en iyi çözüm diyebilirim.
- `vim-easymotion`'da asagi ve yukari dogru arama icin: `<leader><leader> j/k <char>`
