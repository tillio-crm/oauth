# tillio-crm/oauth-client

Oficjalny klient PHP OAuth2 do logowania przez Tillio CRM.

Pozwala dowolnej zewnętrznej aplikacji PHP zalogować użytkownika kontem Tillio CRM
(Single Sign-On). Wystarczą `client_id` i `client_secret`, które dostajesz z panelu
Tillio.

[![Latest Version](https://img.shields.io/packagist/v/tillio-crm/oauth-client.svg)](https://packagist.org/packages/tillio-crm/oauth-client)
[![Total Downloads](https://img.shields.io/packagist/dt/tillio-crm/oauth-client.svg)](https://packagist.org/packages/tillio-crm/oauth-client)
[![PHP Version](https://img.shields.io/badge/php-%5E8.3-blue)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Flow: OAuth 2.0 Authorization Code z PKCE (S256), na bazie
[`league/oauth2-client`](https://oauth2-client.thephpleague.com/).

---

## Spis treści

- [Wymagania](#wymagania)
- [Instalacja](#instalacja)
- [Szybki start](#szybki-start)
- [Konfiguracja](#konfiguracja)
  - [Development w Dockerze](#development-w-dockerze)
- [Własny storage sesji](#wlasny-storage-sesji)
- [API](#api)
  - [Klasa `Client`](#klasa-client)
  - [Klasa `TillioResourceOwner`](#klasa-tillioresourceowner)
  - [Wyjątki](#wyjatki)
- [Aktywacja integracji bez wklejania klucza](#aktywacja-integracji-bez-wklejania-klucza)
- [Bezpieczeństwo](#bezpieczenstwo)
- [Testy](#testy)
- [Wersjonowanie](#wersjonowanie)
- [Troubleshooting](#troubleshooting)
- [Zgłaszanie błędów i pull requesty](#zglaszanie-bledow-i-pull-requesty)
- [Credits](#credits)
- [Licencja](#licencja)

---

## Wymagania

- PHP `^8.3`
- rozszerzenia: `ext-curl`, `ext-json`
- Composer

## Instalacja

```bash
composer require tillio-crm/oauth-client
```

## Szybki start

Minimalna aplikacja to trzy pliki: `index.php`, `login.php`, `callback.php`. Redirect
URI musi być dokładnie taki sam jak zarejestrowany w panelu Tillio.

```php
<?php
// index.php
require __DIR__ . '/vendor/autoload.php';
session_start();

$client = new TillioCrm\OAuth\Client\Client([
    'clientId'     => 'YOUR-CLIENT-ID',
    'clientSecret' => 'YOUR-CLIENT-SECRET',
    'redirectUri'  => 'https://app.example.com/callback.php',
]);

if (isset($_GET['logout'])) {
    $client->logout();
    header('Location: /');
    exit;
}

if (!$client->isAuthenticated()) {
    header('Location: /login.php');
    exit;
}

$user = $client->user();
echo "Witaj, " . htmlspecialchars($user->getName() ?? $user->getEmail() ?? 'użytkowniku') . '!';
```

```php
<?php
// login.php
require __DIR__ . '/vendor/autoload.php';
session_start();

$client = new TillioCrm\OAuth\Client\Client([/* ... jak wyżej */]);
$client->redirectToLogin();
```

```php
<?php
// callback.php
require __DIR__ . '/vendor/autoload.php';
session_start();

$client = new TillioCrm\OAuth\Client\Client([/* ... jak wyżej */]);

try {
    $client->handleCallback();
    header('Location: /');
    exit;
} catch (TillioCrm\OAuth\Client\Exception\TillioOAuthException $e) {
    http_response_code(400);
    echo 'Błąd logowania: ' . htmlspecialchars($e->getMessage());
}
```

Pełna działająca wersja z Dockerem jest w katalogu [`examples/`](examples/).

> Integrujesz przez asystenta AI (Claude, Cursor, Copilot)? Wklej mu
> [`docs/AI_INTEGRATION.md`](docs/AI_INTEGRATION.md). Znajdziesz tam gotowy prompt,
> szkielet trzech stron, adaptery do Symfony i Laravela oraz listę typowych pułapek.

## Konfiguracja

| Klucz            | Wymagany | Domyślna wartość                                | Opis                                                              |
|------------------|----------|-------------------------------------------------|-------------------------------------------------------------------|
| `clientId`       | tak      | brak                                            | ID klienta z panelu Tillio.                                       |
| `clientSecret`   | tak      | brak                                            | Secret klienta.                                                   |
| `redirectUri`    | tak      | brak                                            | URL, pod który Tillio odeśle użytkownika po logowaniu.            |
| `server`         | nie      | `https://auth.tillio.app`                       | Base URL serwera, używany do redirectu przeglądarki (authorize).  |
| `internalServer` | nie      | wartość `server`                                | Base URL dla wywołań server-to-server (token, user, profile, revoke). |
| `scopes`         | nie      | `['profile','email','openid','offline_access']` | Zakres uprawnień, patrz [Scope'y](#scopey).                       |
| `usePkce`        | nie      | `true`                                          | PKCE (RFC 7636, S256). Wyłączaj tylko gdy naprawdę musisz.        |

### Scope'y

Serwer Tillio udostępnia dane zależnie od przyznanego scope. Dana sekcja pojawia się
w odpowiedzi `/api/v1/auth/user` oraz `/api/v1/auth/user/profile` tylko wtedy, gdy
token ma odpowiedni scope. Domyślny zestaw jest minimalny, więc np. `workspace` nie
wróci, dopóki go nie zażądasz.

| Scope             | Stała `TillioProvider::`  | Co odblokowuje                                        |
|-------------------|---------------------------|-------------------------------------------------------|
| `openid`          | `SCOPE_OPENID`            | Identyfikator OIDC.                                    |
| `profile`         | `SCOPE_PROFILE`           | `first_name`, `last_name`, `avatar_url`, `post`, `settings`. |
| `email`           | `SCOPE_EMAIL`             | `email` (adres logowania).                             |
| `offline_access`  | `SCOPE_OFFLINE_ACCESS`    | Refresh token (sesja bez ponownego logowania).         |
| `workspace`       | `SCOPE_WORKSPACE`         | Sekcja `workspace` (id, slug, nazwa, domena, logo).    |
| `acl`             | `SCOPE_ACL`               | `acl`, `is_workspace_superadmin`, `role_ids`.          |
| `organization`    | `SCOPE_ORGANIZATION`      | `organization`, czyli dane rejestrowe firmy (nazwa, NIP, adres). Wymaga uprawnień w Tillio; bez nich zwraca `null`. |
| `profile_contact` | `SCOPE_PROFILE_CONTACT`   | `profile_contact`, czyli telefon i e-mail kontaktowy.  |
| `tillio_client`   | `SCOPE_TILLIO_CLIENT`     | Działania w CRM w imieniu użytkownika, który jest zalogowany i korzysta z aplikacji, m.in. zakładanie kluczy API v2 (`createApiKey()`). Nigdy w zadaniach w tle (patrz „Sesja CRM i `tillio_client`”). |
| `app_storage`     | `SCOPE_APP_STORAGE`       | Storage proxy apki: dokumenty (`/api/v1/apps/storage/*`) i pliki (`/api/v1/apps/files/*`). Prywatna przestrzeń apki w danym workspace, bez dostępu do danych CRM ani innych apek. |
| `install_app`     | `SCOPE_INSTALL_APP`       | Zgoda na instalację apki w workspace (flow onboardingowy). Token z tym scope pozwala wywołać `POST /api/v1/apps/install`. Przyznawany tylko klientowi onboardingowemu i tylko gdy user jest administratorem workspace. |
| `apps_admin`      | `SCOPE_APPS_ADMIN`        | API techniczne admin.tillio.app (instalacje, połączenia, własne aplikacje). Przyznawany wyłącznie klientowi admin.tillio.app. |

`tillio_id` wraca zawsze, jako identyfikator konta (odpowiednik `sub`).

`app_storage` działa w dwóch przypadkach:

- **apka marketplace (klient ze slugiem):** tylko w workspace z aktywną instalacją apki; token z tym scope, ale
  bez instalacji, dostanie `401 access_denied` na endpointach storage. Z tej samej przestrzeni korzystają zadania
  w tle apki (token jobowy z tillio-apps);
- **własna aplikacja workspace (klient założony w admin.tillio.app, bez sluga):** przestrzeń `wsc_{client_id}` w
  workspace użytkownika, wyłącznie tokenem użytkownika (bez tokenu jobowego). Dane zostają po wyłączeniu klienta
  i są trwale usuwane po karencji (domyślnie 30 dni) od usunięcia klienta.

Magazyn ma kwoty na przestrzeń (liczba dokumentów, łączny rozmiar, adresy uploadu na dobę, rozmiar pliku).
Przekroczenie daje `413` albo `429` z `Retry-After` i `_error.reason = quota_exceeded`.

### Sesja CRM i `tillio_client`

Token `tillio_client` działa w CRM na sesji z logowania użytkownika. Zasady (decyzja Tillio, wiążąca):

1. `tillio_client` służy wyłącznie akcjom użytkownika, który jest zalogowany i aktywny w aplikacji. Zadania w tle
   (nocne, cykliczne, kolejki) używają **wyłącznie klucza API v2** (`createApiKey()` zakłada go raz, przy użytkowniku).
   `offline_access` odnawia tokeny Tillio, ale nie daje dostępu do CRM w tle.
2. Sesję CRM podtrzymuje serwer Tillio sam, z aktywności użytkownika (wywołania proxy i `/api/v1/auth/user*`).
   Aplikacja niczego nie woła w tym celu. Odświeżenie tokenu nie przedłuża sesji CRM.
3. Gdy sesja CRM wygaśnie, proxy oddaje `401` z `error = crm_session_expired` (`IdentityProviderException` z kodem
   401). Odeślij wtedy użytkownika do ponownego logowania: `$client->redirectToLogin($scopes, ['prompt' => 'login'])`.
   Tokenów Tillio nie trzeba kasować. Po dłuższej przerwie Tillio samo poprosi o hasło przy wejściu do aplikacji
   z tym scope.

`install_app` obsługuje onboarding apki. Klient onboardingowy loguje usera, prosi
o ten scope, a otrzymany token przekazuje do `POST /api/v1/apps/install`, żeby
zainstalować apkę w workspace usera. Serwer wymaga, żeby token niósł `install_app`,
nie był zrewokowany, a user był administratorem workspace. Bez tego scope instalacja
kończy się kodem `403`.

```php
use TillioCrm\OAuth\Client\TillioProvider;

$client->redirectToLogin([
    TillioProvider::SCOPE_OPENID,
    TillioProvider::SCOPE_PROFILE,
    TillioProvider::SCOPE_EMAIL,
    TillioProvider::SCOPE_WORKSPACE,
    TillioProvider::SCOPE_ACL,
]);
```

### Development w Dockerze

Jeśli API OAuth działa lokalnie na hoście (np. `localhost:8080`), a Twoja aplikacja
PHP siedzi w kontenerze, to przeglądarka i kontener widzą ten serwer pod różnymi
adresami:

```php
return [
    // ...
    'server'         => 'http://localhost:8080',            // browser -> authorize
    'internalServer' => 'http://host.docker.internal:8080', // kontener -> token/user/...
];
```

## Własny storage sesji

Domyślnie biblioteka trzyma stan w superglobali `$_SESSION` (klasa
`NativeSessionStorage`). Żeby użyć np. sesji Symfony/Laravela albo Redisa,
zaimplementuj `SessionStorageInterface`:

```php
use TillioCrm\OAuth\Client\Session\SessionStorageInterface;

final class RedisSession implements SessionStorageInterface {
    public function get(string $key, mixed $default = null): mixed { /* ... */ }
    public function set(string $key, mixed $value): void          { /* ... */ }
    public function has(string $key): bool                         { /* ... */ }
    public function remove(string $key): void                      { /* ... */ }
    public function clear(): void                                  { /* ... */ }
    public function regenerate(): void                             { /* ... */ }
}

$client = new TillioCrm\OAuth\Client\Client($config, new RedisSession());
```

Metoda `regenerate()` powinna rotować identyfikator sesji, żeby chronić przed atakiem
session fixation. Jeśli Twój storage tego nie potrzebuje (np. identyfikator żyje po
stronie aplikacji), zostaw pustą implementację.

## API

### Klasa `Client`

| Metoda                                         | Opis                                                                                      |
|------------------------------------------------|-------------------------------------------------------------------------------------------|
| `redirectToLogin(array $scopes = [])`          | Wysyła `302` do Tillio. Zapisuje `state` (i `pkce_verifier`) w sesji, po czym kończy skrypt. |
| `getAuthorizationUrl(array $scopes = [])`      | Zwraca URL logowania bez redirectu (np. do AJAX-u).                                       |
| `handleCallback(): TillioResourceOwner`        | Weryfikuje `state`, wymienia `code` na token, rotuje ID sesji i pobiera dane użytkownika. |
| `isAuthenticated(): bool`                      | Czy w sesji jest ważny albo możliwy do odświeżenia token.                                 |
| `user(): TillioResourceOwner`                  | Podstawowe dane z `/api/v1/auth/user`. Cache w sesji, token odświeżany automatycznie.     |
| `profile(): array`                             | Rozszerzone dane z `/api/v1/auth/user/profile`. Zawsze odpytuje serwer.                   |
| `accessToken(): string`                        | Zwraca ważny access token (odświeża go, jeśli wygasa).                                    |
| `refreshUser(): TillioResourceOwner`           | Wymusza ponowne pobranie danych użytkownika z serwera.                                    |
| `createApiKey(string $name, ?string $description = null): array` | Zakłada klucz API v2 na koncie CRM zalogowanego administratora. Wymaga scope `tillio_client`. |
| `deleteApiKey(int $keyId): void`               | Kasuje klucz API v2 w CRM, np. przy usuwaniu instancji integracji.                        |
| `listApiKeys(): array`                         | Lista kluczy API v2 tenanta, bez samych kluczy. Do sprawdzenia, czy nazwa jest wolna.     |
| `logout(): void`                               | Kończy sesję OAuth na serwerze (`/api/v1/auth/logout`) i czyści sesję lokalną.            |
| `endSessionUrl(?string $redirect, ?string $state): string` | URL przeglądarkowego wylogowania OIDC dla tej aplikacji.                     |
| `getProvider(): TillioProvider`                | Dostęp do bazowego providera `league/oauth2-client`, gdy potrzebujesz czegoś spoza tego API. |

### Klasa `TillioResourceOwner`

| Metoda              | Zwraca    | Źródłowe pole             |
|---------------------|-----------|---------------------------|
| `getId()`           | `?string` | `id`                      |
| `getPublicId()`     | `?string` | `public_id`               |
| `getTillioId()`     | `?string` | `tillio_id`               |
| `getFirstName()`    | `?string` | `first_name`              |
| `getLastName()`     | `?string` | `last_name`               |
| `getName()`         | `?string` | `first_name + last_name`  |
| `getEmail()`        | `?string` | `email`                   |
| `getAvatarUrl()`    | `?string` | `avatar_url`              |
| `getWorkspace()`    | `?array`  | `workspace` (scope `workspace`) |
| `toArray()`         | `array`   | surowa odpowiedź serwera  |

### Klasa `TillioProfile`

Typowany wrapper na `Client::profile()`. Samo `profile()` nadal zwraca surowy `array`,
a `TillioProfile` go owija, żebyś nie grzebał po kluczach:

```php
use TillioCrm\OAuth\Client\TillioProfile;

$profile = new TillioProfile($client->profile());

if ($profile->isWorkspaceSuperAdmin()) {
    $nip = $profile->getOrganization()['tax_id'] ?? null;
}
```

Gettery zwracają `null`, `[]` albo `false`, gdy danej sekcji nie ma w odpowiedzi (bo
scope nie został przyznany albo user nie ma uprawnień).

| Metoda                      | Zwraca    | Wymagany scope    |
|-----------------------------|-----------|-------------------|
| `getTillioId()`             | `?string` | brak (zawsze)     |
| `getFirstName()`            | `?string` | `profile`         |
| `getLastName()`             | `?string` | `profile`         |
| `getName()`                 | `?string` | `profile`         |
| `getPost()`                 | `?string` | `profile`         |
| `getAvatarUrl()`            | `?string` | `profile`         |
| `getSettings()`             | `array`   | `profile`         |
| `getEmail()`                | `?string` | `email`           |
| `getWorkspace()`            | `?array`  | `workspace`       |
| `getAcl()`                  | `array`   | `acl`             |
| `isWorkspaceSuperAdmin()`   | `bool`    | `acl`             |
| `getRoleIds()`              | `list<int>` | `acl`           |
| `getOrganization()`         | `?array`  | `organization`    |
| `getContact()`              | `?array`  | `profile_contact` |
| `toArray()`                 | `array`   | surowa odpowiedź  |

## Aktywacja integracji bez wklejania klucza

Usługa łącząca się z CRM przez API v2 potrzebuje klucza API. Zamiast prosić administratora,
żeby wyklikał go w panelu (Ustawienia → Publiczne API) i wkleił u Ciebie, możesz założyć go
sam — w imieniu administratora, który właśnie zalogował się przez Tillio. Uprawnienia
sprawdza CRM, więc użytkownik bez roli administratora niczego nie założy.

Wymagany scope: `tillio_client`.

```php
use League\OAuth2\Client\Provider\Exception\IdentityProviderException;

try {
    $key = $client->createApiKey('Tillio Calls ' . $tenantSlug, 'Integracja Tillio Calls');
} catch (IdentityProviderException $e) {
    // 403 — użytkownik nie jest administratorem CRM; pokaż ręczne wklejenie klucza.
    // 409 — klucz o tej nazwie już istnieje; dobierz inną albo sprawdź listApiKeys().
    throw $e;
}

// Klucz jest jawny TYLKO w tej odpowiedzi — zapisz go od razu.
$instance->save([
    'apiKey'       => $key['apiKey'],       // nagłówek X-Api-Key
    'tenantDomain' => $key['tenantDomain'], // nagłówek X-Tenant-Domain
    'tenantId'     => $key['tenantId'],     // nagłówek X-Tenant-Id
    'keyId'        => $key['keyId'],        // potrzebne do skasowania klucza
]);
```

Dalej wołasz API v2 normalnie, trzema nagłówkami z zapisanych wartości. Gdy użytkownik
usuwa integrację, skasuj klucz, żeby nie zostawiać w CRM martwego dostępu:

```php
$client->deleteApiKey($instance->keyId);
```

## Wylogowanie

### Przycisk „Wyloguj” musi wołać `logout()` (wymóg)

Wylogowanie w aplikacji to wywołanie `$client->logout()`. Samo skasowanie sesji aplikacji
(`session_destroy()`, usunięcie ciasteczka) **nie wylogowuje użytkownika w Tillio**. Serwer
Tillio o niczym wtedy nie wie, więc:

- access token i refresh token tej osoby działają dalej, do limitu sesji jej workspace,
- na ekranie „Wybierz konto” konto zostaje oznaczone „Zalogowany” i wchodzi do aplikacji
  jednym kliknięciem, bez hasła, także gdy przy komputerze siedzi już ktoś inny.

Wystarczy przycisk, który wysyła żądanie do Twojego backendu, a backend woła `logout()`.
Metoda sama unieważnia tokeny tej osoby na serwerze Tillio, kasuje jej sesję tej aplikacji
i czyści sesję lokalną:

```html
<form method="post" action="/logout">
  <input type="hidden" name="_csrf" value="...">
  <button type="submit">Wyloguj</button>
</form>
```

```php
// logout.php (POST, po sprawdzeniu tokenu CSRF)
$client->logout();
header('Location: ' . $client->endSessionUrl('https://twoja-app.example/wylogowano'));
exit;
```

Nie zastępuj `logout()` własnym czyszczeniem sesji i nie wołaj go dopiero po nim: metoda
potrzebuje tokenu z sesji, żeby wskazać serwerowi osobę. Bez SDK odpowiednikiem jest
`POST /api/v1/auth/logout` z backendu aplikacji (uwierzytelnienie klienta i token użytkownika).

### Trzy operacje serwera

Serwer Tillio ma trzy różne operacje wylogowania i łatwo je pomylić:

| Endpoint                  | Co robi                                                                                     | Kiedy używać |
|---------------------------|---------------------------------------------------------------------------------------------|--------------|
| `POST /api/v1/auth/revoke`| Rewokuje tylko przekazany token. Refresh token dalej działa, sesja OAuth zostaje.           | Rzadko, do punktowego unieważnienia jednego tokena. |
| `POST /api/v1/auth/logout`| Rewokuje access oraz wszystkie refresh tokeny pary (user, client) i kasuje sesję OAuth.      | Normalne wylogowanie z aplikacji. Tego używa `Client::logout()`. |
| `GET /auth/logout`        | OIDC end_session: wylogowanie z przeglądarki, per aplikacja. Nie rusza sesji SSO Tillio.     | Gdy chcesz domknąć logout także po stronie Tillio. |

```php
$client->logout();                     // rewokuje tokeny, kasuje sesję OAuth i czyści sesję lokalną

// Opcjonalnie: domknij logout w przeglądarce
header('Location: ' . $client->endSessionUrl('https://twoja-app.example/wylogowano'));
exit;
```

Uwaga: `post_logout_redirect_uri` jest walidowane po originie (scheme, host, port)
względem URI zarejestrowanych dla klienta. Niepasujący adres kończy się stroną błędu
po stronie Tillio.

Adres z `endSessionUrl()` niesie tylko `client_id` (do tego `post_logout_redirect_uri`
i `state`), bez tokenu. Pełny URL zapisują logi żądań serwera i historia przeglądarki,
więc token w adresie zostawałby tam ważny. Osobę wskazuje serwerowi `logout()`, wywołane
wcześniej, więc ten adres zwykle tylko przekierowuje na podany adres. Jeśli w tej
przeglądarce jakieś konto ma jeszcze sesję tej aplikacji, serwer wylogowuje je z niej,
a gdy takich kont jest kilka, pokazuje ekran z pytaniem, które wylogować. Dlatego
`endSessionUrl()` nie zastępuje `logout()`, a `id_token_hint` nie jest potrzebny (Tillio nie wydaje
ID tokenów, hintem byłby access token). `TillioProvider::getEndSessionUrl()` pomija ten
parametr, gdy go podasz, i w zamian dokłada `client_id` z konfiguracji.

`logout()` nie wylogowuje użytkownika z innych aplikacji, sesja SSO Tillio zostaje
nietknięta. To celowe: logout działa per aplikacja.

### Wyjątki

Wszystkie wyjątki biblioteki dziedziczą po `TillioOAuthException`, więc łapiąc klasę
bazową złapiesz każdy błąd.

| Wyjątek                          | Kiedy rzucany                                                    |
|----------------------------------|------------------------------------------------------------------|
| `TillioOAuthException`           | Bazowy. Rzucany m.in. przy błędnej konfiguracji i błędach HTTP.  |
| `InvalidStateException`          | `state` z callbacku nie pasuje do zapisanego w sesji (CSRF).     |
| `AuthorizationDeniedException`   | Użytkownik kliknął „Odmów" na ekranie logowania Tillio.          |
| `NotAuthenticatedException`      | Brak tokena albo refresh token wygasł lub został odwołany.       |

Odpowiedzi serwera z wywołań API (`createApiKey()`, `listApiKeys()`, `deleteApiKey()`) przychodzą jako
`League\OAuth2\Client\Provider\Exception\IdentityProviderException` z kodem HTTP. Dwa przypadki warto obsłużyć osobno:

- `401` z `error = crm_session_expired`: sesja CRM wygasła, użytkownik loguje się ponownie (`prompt=login`), tokeny
  zostają;
- `403` z `error = access_suspended`: dostęp wstrzymany polityką (klient, workspace albo tenant wyłączony). To nie
  jest koniec sesji, ponowne logowanie nic nie da.

Przykład łapania konkretnych przypadków:

```php
use TillioCrm\OAuth\Client\Exception;

try {
    $client->handleCallback();
} catch (Exception\AuthorizationDeniedException) {
    // user kliknął "Odmów"
} catch (Exception\InvalidStateException) {
    // CSRF, zacznij flow od nowa
} catch (Exception\TillioOAuthException $e) {
    // wszystko inne
}
```

## Bezpieczeństwo

- PKCE (S256) włączone domyślnie, chroni kod autoryzacyjny przed przechwyceniem (RFC 7636).
- `state` (CSRF) jest generowane i weryfikowane automatycznie, przez `hash_equals`.
- Po udanym logowaniu ID sesji jest rotowane (`session_regenerate_id(true)`), co chroni przed session fixation.
- `refresh_token` nigdy nie opuszcza sesji ani storage'u.
- `logout()` woła endpoint `/api/v1/auth/logout` i dopiero potem czyści sesję.
- Access token jest odświeżany 60 sekund przed wygaśnięciem.

Po Twojej stronie zadbaj o:

- HTTPS w produkcji.
- Bezpieczne flagi cookie sesji, ustawione przed `session_start()`:
  ```php
  session_set_cookie_params([
      'secure'   => true,   // tylko HTTPS
      'httponly' => true,   // niedostępne z JS
      'samesite' => 'Lax',
  ]);
  ```

Jeśli znajdziesz lukę bezpieczeństwa, nie zgłaszaj jej publicznie. Napisz na
`pomoc@tillio.pl`.

## Testy

```bash
composer install
./vendor/bin/phpunit
```

## Wersjonowanie

Pakiet stosuje [SemVer 2.0](https://semver.org/lang/pl/). Do wersji `1.0.0` API może
się zmieniać między wydaniami `0.x`. Od `1.0.0` breaking changes trafią wyłącznie do
wersji major.

## Troubleshooting

`redirect_uri mismatch`

Adres w panelu Tillio musi być identyczny z `redirectUri` w konfigu: protokół, host,
port, ścieżka i końcowy slash.

`OAuth2 state mismatch. Possible CSRF attempt.`

Sesja PHP zgubiła się między requestami. Sprawdź `session_start()`, domenę cookie,
proxy i ustawienia `session.cookie_*`. W produkcji potrzebne jest `secure` i HTTPS;
na `http://` w innej przeglądarce cookie bywa odrzucane.

`Failed to exchange authorization code`

Zwykle `clientSecret` nie pasuje do `clientId` albo redirect URI jest zarejestrowany
inaczej. Rzadziej: `code` został już wymieniony (kody są jednorazowe).

Docker, `Connection refused` przy wymianie tokena

Kontener nie widzi `localhost`. Ustaw `internalServer` na
`http://host.docker.internal:8080` (patrz [Development w Dockerze](#development-w-dockerze)).

## Zgłaszanie błędów i pull requesty

Issues i PR-y: [github.com/tillio-crm/oauth-client/issues](https://github.com/tillio-crm/oauth-client/issues).

Rozwój lokalny:

```bash
git clone https://github.com/tillio-crm/oauth-client.git
cd oauth-client
composer install
./vendor/bin/phpunit
```

## Credits

Pod spodem działa [`league/oauth2-client`](https://oauth2-client.thephpleague.com/)
(MIT), który obsługuje niskopoziomowy flow OAuth 2.0.

## Licencja

MIT, zobacz plik [LICENSE](LICENSE). Każdy może używać, modyfikować i rozpowszechniać,
także komercyjnie.
