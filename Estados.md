Diagrama de estados

## Assento
```mermaid
stateDiagram-v2
    [*] --> Disponível
    
    state "Disponível" as Disp {
        entry / VerificarDisponibilidade()
    }
    note right of Disp: vago = true
    
    state "Reservado" as Res {
        entry / IniciarTimer(15min)
        entry / BloquearSelecaoOutros()
        exit / LiberarAssento()
    }
    note right of Res: Bloqueio temporário durante checkout
    
    state "Vendido" as Vend {
        entry / AtualizarRendaSessao()
        entry / MarcarVagoFalse()
    }
    note right of Vend: Pagamento confirmado
    
    Disp --> Res : SelecionarAssento [vago == true] / BloquearParaCheckout()
    Res --> Vend : ConfirmarPagamento / EmitirIngresso()
    Res --> Disp : TimerEsgotado / LiberarAssento()
    Res --> Disp : CancelarReserva / LiberarAssento()
    Vend --> [*] : SessaoEncerrada()
```

## Sessão
```mermaid
stateDiagram-v2
    [*] --> Programada
    
    state "Programada" as Prog {
        entry / RegistrarSalasFilmes()
        note right: Criada pelo Administrador
    }
    
    state "VendasAbertas" as Venda {
        entry / DisponibilizarAssentos()
        entry / AtivarRegraFidelidade()
        note right: Vendas liberadas (ex: 3 dias antes)
    }
    
    state "EmExibição" as Exib {
        entry / BloquearNovasVendas()
        entry / IniciarControleAcesso()
        note right: Cliente escaneia ingresso
    }
    
    state "Encerrada" as Enc {
        entry / GerarRelatorioAutomatico()
        entry / CalcularRendaFinal()
        note right: Dispara relatório ANCINE
    }
    
    Prog --> Venda : AbrirVendas [antecedencia >= 2d] / LiberarAssentos()
    Venda --> Exib : IniciarSessao / BloquearVendas()
    Exib --> Enc : TerminarExibicao / ConsolidaDados()
    Prog --> [*] : CancelarSessao / NotificarClientes()
    Venda --> [*] : CancelarSessao / ReembolsarIngressos()
    Enc --> [*] : ArquivarDados()
```

## Pagamento

```mermaid
stateDiagram-v2
    [*] --> Pendente
    
    state "Pendente" as Pend {
        entry / GerarTransacaoID()
        entry / ValidarRegraMeiaEntrada()
        note right: Aguardando confirmação bancária
    }
    
    state "Aprovado" as Aprob {
        entry / ConfirmarVenda()
        entry / AtualizarFidelidadePontos()
        note right: Gateway retorna OK
    }
    
    state "Recusado" as Recus {
        entry / RegistrarMotivoFalha()
        note right: Saldo insuficiente / Erro
    }
    
    state "EmEstorno" as Est {
        entry / SolicitarGateway()
        note right: Cancelamento solicitado
    }
    
    Pend --> Aprob : ReceberConfirmacao / LiberarAssentoDefinitivo()
    Pend --> Recus : FalhaGateway / NotificarCliente()
    Recus --> Pend : TentarNovamente / RecalcularTaxas()
    Aprob --> Est : SolicitarReembolso [dentroPolitica == true] / ValidarJustificativa()
    Est --> [*] : ConfirmarEstorno / LiberarAssento()
    Aprob --> [*] : ProcessoFinanceiroFechado()
```

## Ingresso
```mermaid
stateDiagram-v2
    [*] --> Emitido
    
    state "Emitido" as Emit {
        entry / GerarCodigoQR()
        entry / VincularAssentoCliente()
        note right: Pós-pagamento
    }
    
    state "Valido" as Valid {
        entry / AtivarScaner()
        note right: Pronto para uso na data/hora
    }
    
    state "Utilizado" as Uso {
        entry / RegistrarCheckin()
        entry / InvalidarQR()
        note right: Acesso concedido
    }
    
    state "Expirado" as Exp {
        entry / InvalidarAcesso()
        note right: Sessão já iniciou ou passou
    }
    
    Emit --> Valid : InicioSessaoProximo [data == hoje] / AtivarValidade()
    Valid --> Uso : EscanearQRCode [codigoValido == true] / MarcarUsado()
    Valid --> Exp : SessaoIniciada / BloquearEntrada()
    Emit --> Exp : CancelarSessao / NotificarCliente()
    Uso --> [*] : SessaoEncerrada()
    Exp --> [*] : DescartarRegistro()
```
## Relatório

```mermaid
stateDiagram-v2
    [*] --> AguardandoGeracao
    
    state "AguardandoGeracao" as Ag {
        entry / ColetarDadosSessao()
        note right: Trigger automático ao encerrar sessão
    }
    
    state "Gerado" as Ger {
        entry / ConsolidarVendasRenda()
        entry / SepararMeiaEntradaCategoria()
        note right: Dados estruturados prontos
    }
    
    state "Revisado" as Rev {
        entry / ValidarAdministrador()
        note right: Auditoria interna (opcional)
    }
    
    state "EnviadoANCINE" as ANC {
        entry / TransmitirListaOFICIAL()
        entry / SalvarComprovanteEnvio()
        note right: Integração com API ANCINE
    }
    
    Ag --> Ger : ProcessarDados / CalcularTotais()
    Ger --> Rev : SolicitarAprovacao / FlagRevisaoManual()
    Ger --> ANC : EnvioAutomatico [tipoObrigatorio == true] / AssinarDigital()
    Rev --> ANC : AprovarAdmin / TransmitirDados()
    ANC --> [*] : ConfirmarRecebimentoANCINE()
    Rev --> [*] : ArquivarSemEnvio()
```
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