Uma viagem combina rota, ônibus e motorista. Cada passagem referencia a viagem e o assento físico. As linhas contínuas representam associações JPA do Fleet. As tracejadas representam referências por UUID entre módulos.

```mermaid
erDiagram
 Company ||--o{ Bus : opera
 Company ||--o{ Driver : emprega
 Bus ||--o{ Seat : possui
 Company |o..o{ User : companyUuid
 Company ||..o{ Route : companyUuid
 Company ||..o{ Trip : companyUuid
 Company ||..o{ Ticket : companyUuid
 Company ||..o{ FiscalDocument : companyUuid
 Route ||..o{ Trip : routeId
 Bus ||..o{ Trip : busId
 Driver ||..o{ Trip : driverId
 Trip ||..o{ Ticket : tripId
 Seat ||..o{ Ticket : seatId
 Ticket ||..o{ FiscalDocument : ticketId
```

O mesmo assento físico pode aparecer em passagens de viagens diferentes. A capacidade do ônibus corresponde à contagem de assentos ativos. A entidade `User` representa a conta de acesso, enquanto `Ticket` guarda o nome e o documento do passageiro.

[Voltar ao índice](https://github.com/GatesInDev/passage-api/wiki)