Diagrama de estados

## Administrador 
![Administrador](https://www.plantuml.com/plantuml/png/ZP71IWCn48RlUOgX9nNw0WjAHT6BKB17yH2IiGnaCsKcUr5yTpDBLbq8fNlQVFF_7nEoq-AbJ6DozQSWtCUHCcaH7rdWoq7ztcxUORkzWqVKm1b3gJCRhC2SUFWz3I3e4trwUU4ZvQjhA_pDLxvMI7pagNIJ1qmOYBFFaVSd51-yDNJ1iZzLqghTi5cUKJ07Clv4QKIj2hOYtCBcOoQRYmq7LEMrGWrTuZ3sYiaN5kB_1bdWxEWiR09xZW42vv0cadRfpcRdikiDMd80MP158hUySzzkXpbEO_e1)

## Relatorio
![Relatorio](https://www.plantuml.com/plantuml/png/JO-n2i9038RtUugChL3S7QIAuYgkuX3QI0_kBfAc3ehlRdeUnPl2vSlt9-seA3h5uAnGWWi5L1RFy7PWxxgwGTDiuHZtWgbZs40d7gMgv_RodPcp4ALkeDHdZ0EP-u0zZuN-0_B0YGGpU_S9WtyjsjB8mUdfVn3DbImBLZMiBIG-KDI70ICbvTsaN1nbC4li2lTnhGNRfLy0)


## Cliente
![Cliente](https://www.plantuml.com/plantuml/png/XP0zJWCn48Lxdy8b84Nq52XH4YGQYgICKepi8LZoJpJZtI8LX-02d8MRS1B6rYxULOeqAtlVzzw-jqlEGBaBNg-zmvXHgUooHxrnS288e2tghK0siVxz_18CcB7HXuUZNYoUzHkaDLZWJ88gDRlg9osFHmsd3iW23KgwkvzpDMWRHbbihz4P1wJDy4gf9e-fPqACvWDfKqfAPaDgu2gxli07MqVqFz_UoU4eraaHLR3Mr20pqDvnnW0YLxN6xH2ykq2qQOUCr8DuNYuqNAQej8SXT8DSZcL9YXacZFm_qRVH8D6_hAu-CXPZz6XSYa0hPenPgb_3yzaI-UueoFWoURormZVz8ELyiIlL5jKsjUs-upD6bgHHdlablIuluetLIuos2rxz0G00)

## Cinema
![Cinema](https://www.plantuml.com/plantuml/png/SoWkIImgAStDuG8oIb8Ld3FpKdCJ5Qgv580WMYjMGLVNJi4pBoMpk20_BxCiDGSaWI80Lk62u5ef92OLPHPfQ89L8YGG9Y5KfgKcPoJYKEgQwvkOLrgIcfUSc0zKcfcNcPoPM8GGW-X2KORfbEJylEISqanKRRLS3gbvAK0_0m00)
## Filme
![Filme](https://www.plantuml.com/plantuml/png/RO_12i8m44Jl-Oezja9_m8DKf7w07aiFQxA7XQQ1tLW4yTzDWe62pMd2l65sUeqeyUbdaqGakFBi2Tu6qXiF4tJT2IxeKAEW2t04-_j8qnPeOsPsyCEB7smniwWQBAFSIHL3qyAeHPqZhpYL-8R_gwB5aWXA9VORR-J3oYKWMLAzh1g5IblCn_IqkBJr2m00)

## Ingresso
![Ingresso](https://www.plantuml.com/plantuml/png/VP2_IWGn4CRxFCMKAXps5dAo7c8Xs9pDSSMm6SD0_XmpsSRAX_09VHAJaB32mdN3VB_lDo5xpIXv2TvapfxWcT491WHBS2YPJGg_tpymULGbU8rEI3KPSxexmsxt24zkGR4ORNeXmHbBj5d10zW4zq1wAGjvHuU1OautjrksIUjiQ-rq6IpCANwoXB8_6zE1xfrIrCLdBBuULCaXSEO6jKd-PnF6cNnJZ5cCwOsX_K3FjhxfZRYwHrm5nyoUlvgWSm8Kiw35mLqvrAVrb91ZBMtfIV-U0NPP-NDZnkLjzwYrikQZigTeb-3_0000)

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