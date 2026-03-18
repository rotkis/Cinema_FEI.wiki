Diagrama de Classes




![Diagrama](https://raw.githubusercontent.com/rotkis/Cinema_FEI/main/Diagramadeclasses.drawio.png)


```mermaid
 classDiagram
    class Administrador {
        +String id
        +String nome
        +String Cargo
        +VisuCadastros()
        +VisuReservas()
        +ConsultarLugares()
        +VisuFidelidade()
        +GerenciarFilmes()
        +CadastroFilmes()
        +CriarSessao()
        +CadastroMelhorLugar()
        +GerenciarRelatorio()
        +ObterListaOFC_ANCINE()
        +EnviarRelatorio_ANCINE()
        +VerRelatorio()
    }
    class Relatorio {
        +Cinema cinema
        +Filme filme
        +GerarRelatorio()
        +CompartilhamentoAUTO()
    }
    class Cinema {
        +String id
        +String Local
        +Disponibilidade()
    }
    class Filme {
        +String id
        +String Titulo
        +String Classificacao
        +String Genero
        +Disponibilidade()
        +Gerenciar()
        +Cadastrar()
    }
    class Sessao {
        +String id
        +String Titulo
        +String Tipo
        +String Horario
        +Disponibilidade()
    }
    class Sala {
        +int Numero
        +String Tipo
        +Filmes()
        +Capacidade()
        +Disponibilidade()
    }
    class Assento {
        +String localizacao
        +Boolean Especial
        +Boolean vago
        +Boolean Melhor
        +Reserva()
    }
    class Ingresso {
        +String Codigo
        +String Tipo
        +Consulta()
        +ValidacaoMeia()
    }
    class Cliente {
        +String id
        +String nome
        +Date dataNascimento
        +String email
        +Cadastro()
        +FzrReserva()
        +ConsultarLugares()
        +EntrarFidelidade()
        +Compra()
        +ConsultarFilmes()
    }
    class ProgramaFidelidade {
        +int id
        +Aniversario()
        +Preferencia()
        +MelhoresAssentos()
    }
    class Pagamento {
        +Boolean Confirmacao
        +String Metodo
        +ValidacaoPag()
        +MetodosPag()
    }

    Administrador "1" --> "0..*" Relatorio : Gera
    Administrador "1" --> "1" Cinema : Gerencia
    Administrador "1" --> "1" Filme : Gerencia
    Relatorio "1" --> "1" Cinema
    Cinema "1" --> "0..*" Sessao
    Sessao "1" --> "1" Filme
    Sessao "1" --> "1..*" Sala
    Sala "1" --> "0..*" Assento
    Ingresso "0..1" -- "0..1" Cliente
    Cliente "1" --> "1" ProgramaFidelidade : Registro
    Cliente "0..1" --> "0..1" Assento
    ProgramaFidelidade "0..1" --> "0..1" Assento
    Assento "0..1" --> "1" Pagamento

```
