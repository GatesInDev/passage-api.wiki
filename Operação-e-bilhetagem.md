Todos os perfis autenticados podem consultar rotas e viagens. O gestor planeja a operação, o bilheteiro registra a venda e o fiscal pode consultar uma passagem individual.

```mermaid
flowchart LR
 U[Usuário autenticado]
 A[Administrador]
 G[Gestor de frota]
 B[Bilheteiro]
 F[Fiscal]
 subgraph api["Operação e bilhetagem"]
 R(["Consultar rotas e viagens"])
 P(["Gerenciar rotas e viagens"])
 T(["Registrar, listar e alterar passagens"])
 C(["Consultar passagem por ID"])
 X(["Excluir passagem"])
 D(["Emitir ou reprocessar documento fiscal"])
 K(["Cancelar documento fiscal"])
 end
 U --- R
 A --- P
 G --- P
 A --- T
 B --- T
 A --- C
 B --- C
 F --- C
 A --- X
 A --- D
 B --- D
 A --- K
```

A consulta individual permite ao fiscal conferir um bilhete. A listagem de passagens é reservada a administradores e bilheteiros.

[Voltar ao índice](https://github.com/GatesInDev/passage-api/wiki)