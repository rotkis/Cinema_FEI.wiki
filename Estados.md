Diagrama de estados

@startuml
[*] --> Consultando : Consultar ingresso (Pós-Compra)
[*] --> Comprando : Comprar ingresso (Pré-Compra)
Comprando : Compra()

Consultando: Consultar()
Consultando --> [*]
Consultando --> GerandoIngresso: Gerar ingresso
GerandoIngresso: GerarQRCode()
GerandoIngresso --> [*]

Comprando --> ValidandoMeia : Validando meia entrada
Comprando --> ValidandoAniversario : Validando ingresso aniversario
ValidandoMeia: ValidacaoMeia()
ValidandoAniversario: ValidacaoAniversario()
ValidandoMeia --> Consultando: Consultar ingresso
ValidandoAniversario --> Consultando : Consultar ingresso
@enduml