Diagrama de sequência

https://drive.google.com/file/d/1DGXRnVokTe5ese4IXIUw6BoRvhULiEhm/view?usp=drive_link

UC-01
```mermaid
sequenceDiagram
    actor administrador
    participant Administrador
    participant Filme

    administrador->>Administrador: ObterListaOFC_ANCINE()
    activate Administrador
    Administrador-->>administrador: exibir lista de filmes e opção de importar ANCINE
    deactivate Administrador
    administrador->>Administrador:GerenciarFilmes()
    activate Administrador
    
    Administrador->>Filme: Gerenciar()
    activate Filme
    Filme-->>Administrador: Sucesso!
    deactivate Filme
    Administrador-->>administrador: Sucesso!
    deactivate Administrador
```


UC-02
```mermaid
sequenceDiagram
    actor administrador
    participant Administrador
    participant Filme

    administrador->>Administrador: ObterListaOFC_ANCINE()
    activate Administrador
    Administrador-->>administrador: exibir lista de filmes e opção de importar ANCINE
    deactivate Administrador
    administrador->>Administrador:CadastrarFilmes()
    activate Administrador
    Administrador->>Filme: Cadrastrar()
    activate Filme
    Filme-->>Administrador: Sucesso!
    Administrador-->>administrador: Sucesso!
    deactivate Administrador
```
    
    

UC-03
```mermaid
sequenceDiagram
    
    actor administrador
    participant Administrador
    participant Relatorio

    administrador->>Administrador: VerRelatorio()
    activate Administrador
    Administrador->>Relatorio: GerarRelatorio()
    activate Relatorio
    Relatorio-->>Administrador: Sucesso!
    deactivate Relatorio
    Administrador-->>administrador: Visto!
    deactivate Administrador
    
    administrador->>Administrador: EnviarRelatorio_ANCINE()
    activate Administrador
    Administrador->>Relatorio: GerarRelatorio()
    activate Relatorio
    Relatorio-->>Administrador: Sucesso!
    deactivate Relatorio
    Administrador-->>administrador: Enviado!
    deactivate Administrador
```
UC-04
```mermaid
sequenceDiagram


    actor ClienteFidelidade
    actor Cliente
    participant cliente
    
    participant Filme

    
    Cliente->>cliente: ConsultarFilmes()
    Activate cliente
    ClienteFidelidade->>cliente: ConsultarFilmes()
    cliente->>Filme: Disponibilidade()
    Activate Filme
    Filme-->>cliente: Lista de filmes disponíveis
    Deactivate Filme
    cliente-->>Cliente: Exibe Filmes 
    cliente-->>ClienteFidelidade: Exibe Filmes 
    Deactivate cliente
```


   

UC-05




