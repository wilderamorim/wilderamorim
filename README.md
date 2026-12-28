<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/result-dark-still.svg">
  <source media="(prefers-reduced-motion: reduce) and (min-width: 601px) and (prefers-color-scheme: light)" srcset="assets/result-light-still.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/result-dark-narrow.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/result-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/result-dark.svg">
  <img src="assets/result-light.svg" width="100%" alt="A search result for Wilder Amorim, software developer at Uebi in Visconde do Rio Branco, Brazil. Lines join each fact to its property in the JSON-LD beside it: name, jobTitle, worksFor, sameAs and address.">
</picture>
</p>

I'm a software developer in Visconde do Rio Branco, Brazil. I write PHP packages and run [Uebi](https://uebi.com.br), an agency that builds websites and systems and manages Google profiles and ads for small and medium businesses.

<p align="center"><a href="https://github.com/wilderamorim/structured-data"><picture><source media="(max-width: 1263px) and (prefers-color-scheme: dark)" srcset="assets/structured-data-dark-narrow.svg"><source media="(max-width: 1263px) and (prefers-color-scheme: light)" srcset="assets/structured-data-light-narrow.svg"><source media="(max-width: 1295px) and (prefers-color-scheme: dark)" srcset="assets/structured-data-dark-mid.svg"><source media="(max-width: 1295px) and (prefers-color-scheme: light)" srcset="assets/structured-data-light-mid.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/structured-data-dark.svg"><img src="assets/structured-data-light.svg" alt="structured-data 1.0.0. Labels the facts on a page so search engines can read them. An elephant with its ear, eye, tusk and trunk labelled."></picture></a><a href="https://github.com/wilderamorim/cookie"><picture><source media="(max-width: 1263px) and (prefers-color-scheme: dark)" srcset="assets/cookie-dark-narrow.svg"><source media="(max-width: 1263px) and (prefers-color-scheme: light)" srcset="assets/cookie-light-narrow.svg"><source media="(max-width: 1295px) and (prefers-color-scheme: dark)" srcset="assets/cookie-dark-mid.svg"><source media="(max-width: 1295px) and (prefers-color-scheme: light)" srcset="assets/cookie-light-mid.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/cookie-dark.svg"><img src="assets/cookie-light.svg" alt="cookie 3.0.0. Secure cookies for plain PHP, signed or encrypted when you need it. An elephant holding a bitten cookie."></picture></a><a href="https://github.com/wilderamorim/favicon"><picture><source media="(max-width: 1263px) and (prefers-color-scheme: dark)" srcset="assets/favicon-dark-narrow.svg"><source media="(max-width: 1263px) and (prefers-color-scheme: light)" srcset="assets/favicon-light-narrow.svg"><source media="(max-width: 1295px) and (prefers-color-scheme: dark)" srcset="assets/favicon-dark-mid.svg"><source media="(max-width: 1295px) and (prefers-color-scheme: light)" srcset="assets/favicon-light-mid.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/favicon-dark.svg"><img src="assets/favicon-light.svg" alt="favicon 2.0.0. One Artisan command makes the icons, one Blade directive prints the tags. The elephant as an icon at 512, 192, 180 and 32 pixels."></picture></a><a href="https://github.com/wilderamorim/social-share"><picture><source media="(max-width: 1263px) and (prefers-color-scheme: dark)" srcset="assets/social-share-dark-narrow.svg"><source media="(max-width: 1263px) and (prefers-color-scheme: light)" srcset="assets/social-share-light-narrow.svg"><source media="(max-width: 1295px) and (prefers-color-scheme: dark)" srcset="assets/social-share-dark-mid.svg"><source media="(max-width: 1295px) and (prefers-color-scheme: light)" srcset="assets/social-share-light-mid.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/social-share-dark.svg"><img src="assets/social-share-light.svg" alt="social-share 3.0.0. Share links for eleven networks, with no JavaScript. Eleven lines spread from an elephant's trunk."></picture></a></p>

All four need PHP 8.3 or newer. Install them from Packagist with `composer require elephpant/` and the name on the card. structured-data also has a [documentation site](https://wilderamorim.github.io/structured-data/).

## The code behind the picture

The JSON-LD at the top is the output of this script, indented:

```php
use ElePHPant\StructuredData\{
    Schema,
    StructuredData,
};

$address = Schema
    ::postalAddress()
    ->addressLocality(
        'Visconde do Rio Branco',
    )
    ->addressCountry('BR');

$linkedin =
    'https://www.linkedin.com'
    . '/in/wilderamorim/';

$instagram =
    'https://www.instagram.com'
    . '/wilderamorim/';

$me = StructuredData::person()
    ->name('Wilder Amorim')
    ->jobTitle(
        'Software developer',
    )
    ->worksFor(
        'Uebi',
        'https://uebi.com.br',
    )
    ->sameAs(
        $linkedin,
        $instagram,
    )
    ->with(
        fn ($person) => $person
            ->address($address),
    );

$page = StructuredData
    ::profilePage()
    ->mainEntity($me);

echo $page;
```

Google reads a person as the subject of a profile page, so the `Person` sits inside a `ProfilePage`. The `validate()` method finds no errors, only warnings for recommended properties I left out, such as `image`.

[Uebi](https://uebi.com.br) · [LinkedIn](https://www.linkedin.com/in/wilderamorim/) · [Instagram](https://www.instagram.com/wilderamorim/)
