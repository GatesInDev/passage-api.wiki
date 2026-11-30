O fluxo acompanha um gestor autenticado que solicita `PATCH /api/v1/companies/{id}`. O IAM fornece a identidade por meio de `IamApi.currentUser()`. O Fleet compara a empresa solicitada com a empresa do gestor.

```mermaid
sequenceDiagram
 actor G as Gestor
 participant S as Spring Security
 participant F as Fleet
 participant I as IAM
 participant D as PostgreSQL
 G->>S: Atualizar empresa com token Bearer
 S->>S: Validar JWT e carregar usuário e autoridades
 S->>S: Verificar papel permitido
 S->>F: Encaminhar atualização
 F->>I: currentUser()
 I-->>F: Identidade, papel e empresa
 alt Empresa do gestor
 F->>D: Consultar cadastro e verificar CNPJ
 D-->>F: Resultado da consulta
 F->>D: Salvar alteração válida
 F-->>G: Empresa atualizada
 else Empresa fora do escopo
 F-->>G: Acesso negado
 end
```

Para o administrador, a operação também é permitida sobre empresas diferentes. A identidade usada na decisão vem do contexto autenticado da requisição.

[Voltar ao índice](https://github.com/GatesInDev/passage-api/wiki)