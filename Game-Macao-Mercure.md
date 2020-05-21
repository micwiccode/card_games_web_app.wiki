# Mercure do nasłuchiwania

## /gameInfo/{id}

Możliwości:

- Na start gry:

`start`: [`cards` => lista userów z ich kartami,
`turn` => aktualny gracz]

- Na zagranie kart:

`play`:[
`action` => zagrana akcja (opiszę to niżej),
`isEnd` => czy jest koniec gry
]

- Na dobranie kart:

`draw`:[
`userId` => id usera który dobiera,
`username` => username ktory dobiera,
`newCards`=> ilosc kart które dobrał, po to, żeby można zaktualizować grafikę
]

- Na następnego usera:

`next`:[
'userId` => id następnego usera,
`username` => username
]


## Wyjaśnienie `action`

`action` to obiekt z 4 polami `type`, `content`, `text`, `target`

- `type` - typ akcji, przyjmuje 6 możliwych wartości "Draw", "Stop", "Request", "Color change", "Nothing", "Draw previous"
Od tego zależy jaka akcja jest przeprowadzona
- 'content` - ilość kart/rodzaj karty, zależy od typu, dla "Draw" będzie to ilość kart do pociągnięcia, dla "Stop" ilość kolejek do stania, dla "Request" będzie to wartość karty do żadania, "Color change" to kolor do żadania, "Nothing" to nic nie będzie, a "Draw previous" jest dla króla pik
- `text` - komunikat który można wyświetlić userowi
- `target` - gracz którego to dotyczy

