# Cvičení 06 - To a great mind, nothing is little

## Povinná četba (na doma)
- https://github.com/4iz278/cviceni (05, 06, 07)

## Náplň cvičení
- Připojení k databázi v PHP pomocí **`PDO`** a abstrakce OOP
- Posílání SQL příkazů do databáze pomocí `PDO prepared statement`
- Zpracování výsledků z databáze
- Návrh databáze pro e-shop
- SQL dotazy pro e-shop

## Obrázek ze cvičení (ERD, notace Barker's)
![image](https://user-images.githubusercontent.com/20724910/112614229-4ce3e200-8e21-11eb-8790-126a37945887.png)

## Jak nastavit itegritní omezení - reference pomocí cizího klíče
- Přes SQL příkaz: https://www.w3schools.com/sql/sql_foreignkey.asp
- Přes phpmyadmin rozhraní: 

![image](https://user-images.githubusercontent.com/20724910/227535952-21b75471-fab8-4d09-8a5c-36ce5a5729b8.png)


## Příklady dat

- products (1)

| product_id | name | price | category_id |
|-|-|-|-|
| 11 | Lenovo E15 Laptop | 100.00 | 21 |
| 12 | Harry Potter | 80.00 | 22 |
| 13 | Moby Dick | 110.00 | 22 |
| 14 | Table and chair | 150.00 | 24 |
| 15 | Adobe Illustrator | 120.00 | 23 |
| 16 | Wardrobe | 80.00 | 24 |

```sql
INSERT INTO `products` (`product_id`, `name`, `price`, `category_id`) VALUES
(11, 'Lenovo E15 Laptop', '49.90', 21),
(12, 'Harry Potter',      '60.90', 22),
(13, 'Moby Dick',         '47.90', 22),
(14, 'Table and chair',   '51.90', 24),
(15, 'Adobe Illustrator', '39.90', 23),
(16, 'Wardrobe',          '59.90', 24)
```

- categories (2)

| category_id | name |
|-|-|
| 21 | Computer |
| 22 | Book |
| 23 | Software |
| 24 | Furniture |

```sql
INSERT INTO `categories` (`category_id`, `name`) VALUES
(21, 'Computer'),
(22, 'Book'),
(23, 'Software'),
(24, 'Furniture')
```

- orders (3)

| order_id | date | discount | user_id |
|-|-|-|-|
| 31 | 2023-03-26 09:10:11 | 5 | 44 |
| 32 | 2023-03-26 15:59:00 | 10 | 41 |
| 33 | 2023-03-26 17:01:11 | 0 | 41 |
| 34 | 2023-03-26 18:19:11 | 0 | 43 |
| 35 | 2023-03-26 18:14:11 | 20 | 43 |
| 36 | 2023-03-26 21:30:11 | 15 | 42 |

- users (4)

| user_id | registration_date | name | email | phone | address |
|-|-|-|-|-|-|
| 41 | 2023-03-26 09:10:11 | Bruce Wayne | bw@outlook.com | 123456789 | Woodfield West |
| 42 | 2023-03-26 15:59:00 | Clark Kent | ck@outlook.com | 987654321 | Rhosddu Road |
| 43 | 2023-03-26 17:01:11 | Lana Lang | lang@outlook.com | 456789123 | Rutherford Poplars |
| 44 | 2023-03-26 18:19:11 | Lex Luthor | lx@outlook.com | 654987321 | Cock & Dolphin Yard |
| 45 | 2023-03-26 18:14:11 | Lois Lane | lois@outlook.com | 741258963 | Westcoombe Avenue |
| 46 | 2023-03-26 21:30:11 | Arthur Curry | arthur@outlook.com | 951847623 | Miles Mews |

- order_items (5)

| order_item_id | quantity | price | product_id | order_id |
|-|-|-|-|-|
| 51 | 2 | 100.00 | 11 | 31 |
| 52 | 3 | 110.00 | 13 | 31 |
| 53 | 1 | 120.00 | 15 | 32 |
| 54 | -1 | 100.00 | 11 | 33 |
| 55 | 5 | 150.00 | 14 | 33 |
| 56 | 10 | 120.00 | 15 | 33 |

## PDO - PHP Data Objects
- PHP extension
- Konzistentní API pro práci s databází
- Funguje s různými databázemi, MySQL, PostgreSQL, MS SQL, Oracle, ...
- OOP přístup
- Bezpečné & odolné vůči SQL injection díky prepared statement
- Prepared statement - předkompilované instrukce, custom šablony s parametry
- Obsahuje pomocné funkcionality pro usnadnění práce s databází
- Přepoužitelnost
- Snadné zacházení s chybami

## Bodovaná samostatná práce
- Vytvořte domovskou stránku pro e-shop, kde budou zobrazeny seznam kategorií, produkty a slider pro akční produkty podle dat v databázi.

## Návod
- V phpmyadmin nastavte svou databázi tak, aby měla vždy charset `utf8mb4` a collation `utf8mb4_unicode_ci` pro zajištění správného zobrazení dat.
- Stáhněte si Bootstrap HTML šablonu pro e-shop https://github.com/BlackrockDigital/startbootstrap-shop-homepage
- Z ní vystřihněte části produkty, kategorie, slider a umístěte je do samostatných souborů, např. ProductDisplay.php, CategoryDisplay.php, SlideDisplay.php.
- ====================
- V části produkty zparametrizujte název, cenu a obrázek, tj. nahraďte příslušné placeholdery s PHP bloky kódu.
- Vytvořte pole obsahující alespoň 7 produktů. Každý produkt obsahuje zmíněné 4 údaje `product_id`, `name`, `price`, `img`.
- Naimplementujte HTML komponentu pro zobrazení produktů, tj. pomocí cyklu vypište všechny produkty do HTML šablony.
```php
/**
 * File: ProductDisplay.php
 * + Requires File: ProductsDB.php
 */
<?php require_once __DIR__ . '/../db/ProductsDB.php'; ?>
<?php

// $products = [
//   ['name' => 'Tommy Atkins', 'price' => '49.90', 'img' => 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'],
//   ['name' => 'Ataulfo',      'price' => '60.90', 'img' => 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'],
//   ['name' => 'Kent',         'price' => '47.90', 'img' => 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'],
//   ['name' => 'Haden',        'price' => '51.90', 'img' => 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'],
//   ['name' => 'Keitt',        'price' => '39.90', 'img' => 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'],
//   ['name' => 'Francine',     'price' => '59.90', 'img' => 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu'],
// ];

// INSERT INTO `products` (`name`, `price`, `img`) VALUES
// ('Tommy Atkins', '40.90', 'https://www.mango.org/wp-content/uploads/2017/11/kent-variety.jpg'),
// ('Ataulfo',      '61.90', 'http://elbefruit.eu/wp-content/uploads/2018/07/tommy-variety-1.jpg'),
// ('Kent',         '48.90', 'https://media.mercola.com/assets/images/foodfacts/mango-nutrition-facts.jpg'),
// ('Haden',        '52.90', 'https://images-na.ssl-images-amazon.com/images/I/21jivLJsAeL.jpg'),
// ('Keitt',        '40.90', 'http://betterhomegardening.com/wp-content/uploads/2015/05/pakistan-Ataulfo-mango.jpg'),
// ('Francine',     '60.90', 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStvS-QHWIlsLILy-fIIGXcxlb2jUIrXNDjKXs4eLbSJt4gJKLu');

// třída ProductsDB je definována v souboru ProductsDB.php
$productsDB = new ProductsDB();
// custom metoda fetchAll pošle SQL dotaz do databáze a vrátí všechny produkty z databáze
$products = $productsDB->fetchAll();

?>

<div class="row">
  <?php foreach($products as $product): ?>
  <div class="col-lg-4 col-md-6 mb-4">
    <div class="card h-100 product">
      <a href="#">
        <img class="card-img-top product-image" src="<?php echo $product['img']; ?>" alt="mango-product-image">
      </a>
      <div class="card-body">
        <h4 class="card-title">
          <a href="#"><?php echo $product['name']; ?></a>
        </h4>
        <h5><?php echo number_format($product['price'], 2), ' ', GLOBAL_CURRENCY; ?></h5>
        <p class="card-text">...</p>
      </div>
      <div class="card-footer">
        <small class="text-muted">&#9733; &#9733; &#9733; &#9733; &#9734;</small>
      </div>
    </div>
  </div>
  <?php endforeach; ?>
</div>
```
- Tuto komponentu zapíchněte zpátky do hlavní HTML stránky pomocí `require`.
- Otevřete hlavní stránku a ověřte, že komponenta funguje správně.
- Nyní v rámci této komponenty budeme dotazovat na data produktů z databáze.
- Vytvořte tabulku `cv06_products` a do ní naimportujte všechny zmíněné produkty. U každého produktu evidujte 4 informace, tj. bude mít 4 sloupce:
  - ID - `product_id` (primární klíč, auto increment),
  - Název - `name` (varchar 255),
  - Cena - `price` (varchar 255),
  - Obrázek - `img` (text - bude to URL odkazující na nějaký obrázek na internetu).
- Vyzkoušejte SQL dotaz `SELECT * FROM products;` v phpmyadmin.
- Naimplementujte třídu `ProductsDB` pro práci s touto tabulkou:
  - V konstruktoru vytvořte novou instanci PDO pro připojení k databázi.
  - Naimplementujte vlastní metodu `fetchAll()` pro načtení všech produktů, která pošle zmíněný SQL dotaz do databáze a vrátí pole všech produktů z tabulky.
```php
SELECT * FROM products;
```
- Zavolejte tuto `fetchAll()` metodu a a výsledek volání uložte do proměnné ve vaší komponentě.
- v této proměnné by mělo být pole se záznamy z vaší tabulky, záznamy vyrendrujte do HTML
- ====================
- Tento postup zopakujte pro zbylé dvě komponenty (kategorie a slidy)
  - Tabulka `cv06_slides` bude mít sloupce `slide_id`, `img`, `title`.
  - Tabulka `cv06_categories` bude mít sloupce `category_id`, `number`, `name`.
    - z těchto dat o kategoriích vyrendrujte odkazy `<a href="...">`, které obsahují URL parametr `category_id` pro zobrazování produktů dané kategorie
    - např.: `/index.php?category_id=21`
    - naimplementujte metodu `fetchByCategory($category_id)` ve třídě `ProductsDB`
    - hodnotu `$category_id` předejte do této metody a jejím zavoláním získáte produkty dané kategorie, pokud URL obsahuje tuto informaci
- ====================
- **POZOR!** před nahráváním na GitHub nezapomeňte odstranit přístupové údaje (username a password) do databáze z konfiguračního souboru
- Ukázkové řešení: https://esotemp.vse.cz/~nguv03/cv06/
- 1 bod dostanete až po 
  - nahrání programu na GitHub přes PullRequest včetně odkazu https://esotemp.vse.cz/~xname/cv06/
  - jeho schválení viz [návod](https://github.com/nvbach91/4IZ278-2022-2023-LS/wiki/P-How-to-submit-assignments-via-Pull-Request)
- termín odevzdání do začátku příštího cvičení