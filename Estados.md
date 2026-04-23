Diagrama de estados

## Administrador 
![Administrador](https://www.plantuml.com/plantuml/png/ZP71IWCn48RlUOgX9nNw0WjAHT6BKB17yH2IiGnaCsKcUr5yTpDBLbq8fNlQVFF_7nEoq-AbJ6DozQSWtCUHCcaH7rdWoq7ztcxUORkzWqVKm1b3gJCRhC2SUFWz3I3e4trwUU4ZvQjhA_pDLxvMI7pagNIJ1qmOYBFFaVSd51-yDNJ1iZzLqghTi5cUKJ07Clv4QKIj2hOYtCBcOoQRYmq7LEMrGWrTuZ3sYiaN5kB_1bdWxEWiR09xZW42vv0cadRfpcRdikiDMd80MP158hUySzzkXpbEO_e1)

## Relatorio
![Relatorio](https://www.plantuml.com/plantuml/png/JO-n2i9038RtUugChL3S7QIAuYgkuX3QI0_kBfAc3ehlRdeUnPl2vSlt9-seA3h5uAnGWWi5L1RFy7PWxxgwGTDiuHZtWgbZs40d7gMgv_RodPcp4ALkeDHdZ0EP-u0zZuN-0_B0YGGpU_S9WtyjsjB8mUdfVn3DbImBLZMiBIG-KDI70ICbvTsaN1nbC4li2lTnhGNRfLy0)


## Cliente
![Cliente](https://www.plantuml.com/plantuml/png/XP11ZXCn44NtFeKbDe0qOeOH8B50qvFkIDcmI9PH5aMx25RSTbHL7QIiE0GNu2pSX9DGRZbHDosHJMJdl__xVp-n04dV1Ri87gEWuOEFHo3ex4P0y1dQmvvI7zqYXKJsHLCj7-jcXYLoI0LvV7vVFpoCa8eeVP-B8tybGlvBBxXCKGhvziEx-_jgIluV-BUi44HMIOSPyHBGrXxsIe9rQ1iMS8djdny_TJqmu_KHpFRrpjxTVRAV8It00GifQipaQZzQ_NbZOTy3EQ2Yf9UlfjmGr7GNMMshw5iFPDlobp4ZkQGU2J6stv3gN58pHqWEhCIVChnrmuZJxr_1ws6drb4HKx3Ij4Lce8rdmGvK7jGXReqG_1cYIsjaf1EePtccSfcWgmWbj4REnxmaHO4He--dUXDR9BhAPlwHKemnOEjJ1AgOCOfMdyFJsHhvrLEdu_FaosrK-9OVj5p8TcCkYqgReUscvoD6pab5dlWrVLYUnHkhdp2wlWlcBm00)

## Cinema
![Cinema](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuG8oIb8Ld3FpKdCJ5Qgv580WMYjMGLVNJi4pBoMpk20_BxCiDGSaWI80Lk62u5ef92OLPHPfQ89L8YGG9Y5KfgKcPoJYKEgQwvkOLrgIcfUSc0zKcfcNcPoPM8GGW-X2KORfbEJylEISqanKRRLS3gbvAK0_0m00)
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
![Cinema](https://www.plantuml.com/plantuml/png/VP31IiD048Rl-nG3NbGeMcXLF4ZJs8W7GP1wAJsCsJ4itUoMsGc29n_29_H9t8GDXaPw6_R__c-MMGH1bgQsAkoCsoDZ3I-2GaiiTnNxnkdSMyzmihegfiLoX7dMn0cPtioBR3v0CcR_yN-O-fa8cxT6gF1E4dcPpsRN-I5v33Zyh32w42DoeiI89RWtM4KIGHEiWg3s0Nw-lY6t60B1ewkOGl1ARSwtC9dSGLOro1gTzW_4M6ACHazm2zh31L3O4oC_OuKrEV6dPsEsaxQpRckRVSz2wTsxuJg-RvLAGFBcteN62aPV2bh9gZPYEgYRU9Zbw4godQAVMQdKwBMlQ8rk__H49hhxk1EinLZpsGaInq1E63KcxjYYDFsjOgfCY6rEIJfF3oPPlBbI_UPnTnrY9UN3oeASRchx2m00)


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