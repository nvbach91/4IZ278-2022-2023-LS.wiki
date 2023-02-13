# Cvičení 01 - Legacy of the Code
## Povinná četba (na doma)
- https://github.com/4iz278/cviceni (01, 02)

## Náplň cvičení
- opakování `HTML + CSS + JS` viz https://4iz268.github.io
- princip a architektura webových aplikací
- vývojové prostředí - IDE ([VS Code](https://code.visualstudio.com/), Atom, Sublime, IntelliJ, NetBeans, ...), viz [návod](https://github.com/nvbach91/4IZ278-2022-2023-LS/wiki/P-Development-tools)
- lokální Apache server s PHP - [XAMPP](https://www.apachefriends.org/index.html), viz [návod](https://github.com/nvbach91/4IZ278-2022-2023-LS/wiki/P-Development-tools)
- rozchození serveru **`esotemp.vse.cz`** viz [návod](https://github.com/nvbach91/4IZ278-2022-2023-LS/wiki/P-esotemp.vse.cz)
- příklad programku v PHP, `echo`, `phpinfo()`,
- nahrávání souborů na server `esotemp.vse.cz` a [odevzdání úkolů přes Pull Request](https://github.com/nvbach91/4IZ278-2022-2023-LS/wiki/P-How-to-submit-assignments-via-Pull-Request),
- Syntaxe PHP, errory
- Komentáře, 
- Proměnné, 
- Datové typy - `Boolean`, `Integer`, `Float (Double)`, `String`, `Array`, `Object`, `NULL`,
- `var_dump()`
- Přetypování, implicitní, explicitní `intval()` `floatval()` `(string)`
- Vypisování,
- Operátory - `-` `=` `+` `-` `*` `/` `%` `**` `.` `+=` `-=` `*=` `/=` `.=` `++` `--`,
- Operátory - `!` `==` `!=` `===` `!==` `>` `<` `>=` `<=` `&&` `||`,
- Podmínky - `if` `elseif` `else`, zkrácená podmínka - ternární operátor,
- Cykly - `while` `for` `foreach`, řídící příkazy `break`, `continue`,
- Switch statement
- Funkce, návratová hodnota, parametry funkce, reference,
- KONSTANTY

## Zjednodušená architektura webových aplikací

![image](https://user-images.githubusercontent.com/20724910/218448407-ab152586-78cb-4567-ac74-d8c841c17e27.png)


## Bodovaná samostatná práce
- Vytvořte složku `cv01` a otevřete ji v IDE
- Zde vytvořte prázdný soubor `index.php`
- Do souboru `index.php` vložte základní HTML5 kostru
- Napište osobní či firemní vizitku v HTML a nastylujte ji (viz např. [zde](https://www.google.com/search?tbm=isch&q=business+card)). Vizitka bude obsahovat následující informace:
  - Avatar nebo Logo firmy
  - Příjmení
  - Jméno
  - Věk (výpočet z datumu narození)
  - Povolání nebo Pozice
  - Název firmy
  - Ulice
  - Číslo popisné
  - Číslo orientační
  - Město / Městská část
  - Telefon
  - Osobní e-mail / firemní e-mail
  - Webová stránka
  - Zda jste dostupný k pracovním nabídkám
- **Zparametrizujte svou vizitku podle výše uvedených informací pomocí proměnných v PHP**.
- Údaje na vizitce nahraťte těmito hodnotami, vypište hodnoty proměnných na jejich určené místo v HTML pomocí příkazu `echo`.
- Složku `cv01` nahrajte na server `esotemp.vse.cz`, [viz návod](https://github.com/nvbach91/4IZ278-2022-2023-LS/wiki/P-esotemp.vse.cz). Vaše vizitka by pak měla být dostupná na adrese `https://esotemp.vse.cz/~xname/cv01/`.
- Příklad řešení: 
  - https://esotemp.vse.cz/~nguv03/cv01/
  - https://github.com/nvbach91/4IZ278-2022-2023-LS/tree/master/www/nguv03/cv01
- 1 bod dostanete až po nahrání programu na GitHub přes PullRequest a jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2022-2023-LS/wiki/P-How-to-submit-assignments-via-Pull-Request)
- termín odevzdání do začátku příštího cvičení, ale dá se to stihnout na místě, pokud budete dávat pozor
