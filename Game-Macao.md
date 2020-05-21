# Endpointy

## /room/{id}/start

Startuje grę, w odpowiedzi dostajesz deck kart wszystkich zawodników w formacie userId, username, deck. W decku zawierają się karty z 2-znakowymi aliasami, od razu do pobrania obrazków

## /room/{id}/playCards

Zagrywa karty

Potrzebuje: tablica z aliasami zagranych kart jako `cards`

Dostajesz: true, bo całe zagranie leci na mercure (opisane w wiki mercure)

## /room/{id}/drawCards

Wykorzystywane do pobrania kart przy żądaniu oraz do pobierania 1 karty przy braku możliwości położenia

Potrzebuje: `cardsNumber` -> ilość kart do pobrania

Dostajesz: `cards` -> tablica kart które dostały pobrane, jako aliasy

## /room/{id}/nextPlayer

Wywoływane jeśli karta dobrana przez usera nie pasuje do rzucenia

Potrzebuje: nic

Dostajesz: też nic, bo idzie na mercure
