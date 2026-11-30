O login identifica a conta. O papel define as operações disponíveis e o vínculo empresarial delimita os registros acessíveis ao gestor.

```mermaid
flowchart LR
 A[Administrador]
 G[Gestor de frota]
 B[Bilheteiro]
 U[Titular de conta]
 subgraph api["IAM e Fleet"]
 L(["Entrar com e-mail e senha"])
 P(["Gerenciar usuários"])
 E(["Consultar e atualizar empresa"])
 X(["Excluir empresa"])
 F(["Gerenciar ônibus e motoristas"])
 S(["Configurar assentos"])
 V(["Consultar assentos"])
 end
 U --- L
 A --- P
 G --- P
 A --- E
 G --- E
 A --- X
 A --- F
 G --- F
 A --- S
 G --- S
 A --- V
 G --- V
 B --- V
```

O gestor atua no escopo da sua empresa e não pode atribuir o papel `ADMIN`. Na versão documentada, a criação de empresa está bloqueada por `@PreAuthorize("denyAll()")`.

[Voltar ao índice](https://github.com/GatesInDev/passage-api/wiki)