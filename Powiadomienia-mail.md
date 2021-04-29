## Konfiguracja skrzynki
W opcji **Administration - Setup** wypełnić pola
* _SMTP host_ -  nazwa serwera SMTP, np. mail.madar.mobi:587
* _login_ - nazwa użytkownika np. admin.madar.mobi
* _mailfrom_ - adres email użytkownika np. admin@madar.mobi
* _autoryzacja_ - wybrać [TLS]
* _hasło_ - hasło użytkownika poczty

Więcej informacji [BLOG: Wysyłanie poczty e-mail z Madara - konfiguracja ](http://poznajmadar.blogspot.com/2013/11/wysyanie-poczty-e-mail-z-madara.html)

## Adres, na który ma być wysyłany email
Zdefiniować operatora w opcji **Administration - Users** i wprowadzić adres, na który ma być wysyłana wiadomość w polu _E-mail_.

## Konfiguracja czujnika
W opcji **Sensor** - dla danego czujnika ustawić:
* _Opiekun_ - wybrać operatora z adresem email

Ustawić wartości graniczne - zakładka [parametry] - sekcja `value`

## Mechanizm powiadamiania

1. Alarmy zapisywane są w **alarm.log**
2. system sprawdza alarmy co **1 minutę**, co **30 min** sprawdza ustawienia alarmów.
3. Jeżeli jest nieobecny (**disconnect**) to sprawdza co 6h (jak się pojawi to informuje od razu)
4. Jeżeli jest krótka przerwa to sprawdza co **15 min**.
3. Jeżeli alarm się nie zmienil to to wysyła co **5min**.
