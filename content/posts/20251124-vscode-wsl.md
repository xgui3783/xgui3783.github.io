---
title: "Setting up nerdfont on new WSL machine"
date: 2025-11-24
tags:
- vscode
- nerdfont
- wsl
layout: layouts/post.njk
---

For not very interesting reasons, I had to setup a new machine for development. At the time of writing, my current setup is:

- [oh-my-posh](https://ohmyposh.dev/)
- [CaskaydiaCove nerd font](https://www.programmingfonts.org/#cascadia-code)
- WSL
- vscode in wsl
- windows terminal

Setting it up CaskaydiaCove in windows terminal is easy enough. Download the zip, either copy paste the `*.ttl` file to `C:\Windows\Fonts\` or opening the ttl file in font preview, and click install. 

Setting it up in the intergrated terminal in vscode in wsl was a little trickier. In `/etc/fonts/fonts.conf`, I could see 

```xml
        <dir>/usr/share/fonts</dir>
        <dir>/usr/local/share/fonts</dir>
```

I needed to extract the `*.ttl` files into one of these directories, and they become available in vscode.