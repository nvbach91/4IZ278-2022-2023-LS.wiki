### Návod k použití serveru esotemp.vse.cz

0. Přístup k serveru **esotemp.vse.cz** je možný pouze ze školní sítě. Pokud se připojujete z domova, musíte se přihlásit do školní VPN pomocí Cisco Any Connect, viz https://internet.vse.cz/vpn/nastaveni-vpn/
1. Spusťte program [WinSCP/FileZilla](https://github.com/nvbach91/4IZ278-2022-2023-LS/wiki/P-Development-tools) a připojte se pomocí:
    - Host name: **esotemp.vse.cz**
    - User name: **XNAME**
    - Password: **heslo do InSISu**
    - Pokud se Vám to nepodaří, může to být tím, že na serveru eso nemáte založený účet, v tom případě požádejte správce o jeho založení, viz https://esotemp.vse.cz/faq/
2. Zde uvidíte složku `public_html` (symlink na složku `/home/httpd/html/users/xname/`). Do této složky budete nahrávat své zdrojové kódy. 
    - např. jestli tam nahrajete složku `cv01` obsahující soubor `index.php`, tak tato stránka bude dostupná na adrese https://esotemp.vse.cz/~xname/cv01/
    - odpovídá to tedy tomuto path `/home/httpd/html/users/xname/cv01/index.php`
    - Nesmíte své soubory nahrávat mimo této složky `public_html` a také nesmíte manipulovat se soubory a složkami mimo této složky.
3. Vedle složky **public_html** uvidíte soubor **mysql-heslo.txt**, ve kterém najdete **heslo** do své MySQL databáze a do phpmyadmin **http://esotemp.vse.cz/myadmin**

![image](https://user-images.githubusercontent.com/20724910/218310318-5e830962-1185-4674-a96a-767e91fc1a4b.png)

### Troubleshoot
- https://esotemp.vse.cz/