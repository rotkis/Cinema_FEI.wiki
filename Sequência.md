Diagrama de sequência



## UC 01 – Gerenciar os filmes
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


## UC 02 – Cadastrar os filmes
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
    deactivate Filme
    Administrador-->>administrador: Sucesso!
    deactivate Administrador
```
    
    

## UC 03 – Gerar relatório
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


## UC 04 – Consultar Filmes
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


   

## UC 05 – Reservar assentos
```mermaid
sequenceDiagram

   
    actor Cliente
    participant cliente
    participant Filme
    participant Cinema
    participant Sessão
    participant Sala
    participant Assento
    
    Cliente->>cliente: FzrReserva()
    Activate cliente
    cliente->>Filme: Disponibilidade()
    Activate Filme
    
    Filme->>Cinema: Disponibilidade()
    Activate Cinema
    
    Cinema->>Sessão: Disponibilidade()
    Activate Sessão
    

    Sessão->>Sala: Disponibilidade()
    Activate Sala
    
    
    Sala->>Assento: Reserva()
    Activate Assento
    Assento-->>Sala: Lista de itens disponíveis
    Deactivate Assento

    Sala-->>Sessão: Lista de itens disponíveis
    Deactivate Sala
    Sessão-->>Cinema: Lista de itens disponíveis
    Deactivate Sessão
    Cinema-->>Filme: Lista de itens disponíveis
    Deactivate Cinema
    Filme-->>cliente: Lista de itens disponíveis
    Deactivate Filme

    cliente-->>Cliente: Exibe assentos
    
    Deactivate cliente
    
    
  
```
## UC 06 – Autenticar de Meia Entrada
```mermaid

sequenceDiagram

    actor ClienteFidelidade
    actor Cliente
    participant cliente
    participant Ingresso
    
    Cliente->>cliente: Compra()
    activate cliente
    ClienteFidelidade->>cliente: Compra()
    cliente->>Ingresso: ValidaçãoMeia()
    activate Ingresso
    Ingresso-->>cliente: Validado
    deactivate Ingresso
    cliente-->>Cliente: Validado
    cliente-->>ClienteFidelidade: Validado
    deactivate cliente
    
    
```

## UC 07 – Consultar Salas e Locais
```mermaid

sequenceDiagram

    actor ClienteFidelidade
    actor Cliente
    participant cliente
    participant Filme
    participant Cinema
    participant Sessão
    participant Sala
    
    
    Cliente->>cliente: ConsultarLugares()
    Activate cliente
    ClienteFidelidade->>cliente: ConsultarLugares()
   
    cliente->>Filme: Disponibilidade()
    Activate Filme
    
    Filme->>Cinema: Disponibilidade()
    Activate Cinema
    
    Cinema->>Sessão: Disponibilidade()
    Activate Sessão
    

    Sessão->>Sala: Disponibilidade()
    Activate Sala
    
    
    
    Sala-->>Sessão: Lista de itens disponíveis
    Deactivate Sala
    Sessão-->>Cinema: Lista de itens disponíveis
    Deactivate Sessão
    Cinema-->>Filme: Lista de itens disponíveis
    Deactivate Cinema
    Filme-->>cliente: Lista de itens disponíveis
    Deactivate Filme

    cliente-->>Cliente: Exibe salas e locais
    cliente-->>ClienteFidelidade: Exibe salas e locais
    Deactivate cliente
    
```

## UC 08 – Comprar Ingresso

```mermaid
sequenceDiagram

    actor ClienteFidelidade
    actor Cliente
    participant cliente
    participant Pagamento
    actor PagamentoAPI

    Cliente ->>cliente: Compra(metodoPag)
    activate cliente
    ClienteFidelidade ->>cliente: Compra(metodoPag)
    cliente ->>Pagamento: MetodoPag()
    activate Pagamento 
    Pagamento -->> PagamentoAPI: Requsição de metodo de Pagamento
    PagamentoAPI ->> Pagamento: ValidacaoPag()
    Pagamento -->> PagamentoAPI: confirmação de Pagamento
    Pagamento -->> cliente: confirmação de Pagamento
    deactivate Pagamento
    cliente -->> Cliente: confirmação de Pagamento
    cliente -->> ClienteFidelidade: confirmação de Pagamento 
    
    
       
    deactivate cliente
   
    

```

## UC 09 – Reservar os melhores assentos

```mermaid
sequenceDiagram

    actor ClienteFidelidade
    participant ProgramaFidelidade
    participant cliente
    participant Filme
    participant Cinema
    participant Sessão
    participant Sala
    participant Assento
    
    ClienteFidelidade->>ProgramaFidelidade: EntrarFidelidade()
    

    Activate ProgramaFidelidade
    ProgramaFidelidade->>cliente: Melhores Assentos()
    Activate cliente
    cliente->>Filme: Disponibilidade()
    Activate Filme
    
    Filme->>Cinema: Disponibilidade()
    Activate Cinema
    
    Cinema->>Sessão: Disponibilidade()
    Activate Sessão
    

    Sessão->>Sala: Disponibilidade()
    Activate Sala
    
    
    Sala->>Assento: Reserva()
    Activate Assento
    Assento-->>Sala: Lista de itens disponíveis
    Deactivate Assento

    Sala-->>Sessão: Lista de itens disponíveis
    Deactivate Sala
    Sessão-->>Cinema: Lista de itens disponíveis
    Deactivate Sessão
    Cinema-->>Filme: Lista de itens disponíveis
    Deactivate Cinema
    Filme-->>cliente: Lista de itens disponíveis
    Deactivate Filme

    cliente-->>Cliente: Exibe assentos
    cliente-->>ProgramaFidelidade: Exibe Melhores Assesntos
    Deactivate cliente
    ProgramaFidelidade-->>ClienteFidelidade: Exibe Melhores Assentos
    
    Deactivate ProgramaFidelidade

```

## UC 10 – Validar o ingresso aniversário

```mermaid


```

## UC 11 – Obter ingresso

```mermaid


```

## UC 12 – Gerenciar Salas e Assentos

```mermaid


```



