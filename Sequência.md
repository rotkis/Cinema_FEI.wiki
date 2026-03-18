Diagrama de sequência



## UC 01 – Gerenciar os filmes
```mermaid
sequenceDiagram
    actor admin as Administrador
    participant Filme
    participant ANCINE as Serviço ANCINE

    admin->>ANCINE: ObterListaOFC_ANCINE()
    activate ANCINE

    alt Comunicação com ANCINE bem-sucedida
        ANCINE-->>admin: Lista oficial de filmes
        deactivate ANCINE

        alt Adicionar filme da lista ANCINE
            admin->>Filme: Cadastrar()
            activate Filme
            Filme-->>admin: Confirmar cadastro?
            admin->>Filme: confirmar()
            Filme-->>admin: Sucesso! Filme registrado.
            deactivate Filme

        else Editar filme existente
            admin->>Filme: Gerenciar() [editar dados]
            activate Filme
            Filme-->>admin: Sucesso! Dados atualizados.
            deactivate Filme

        else Remover filme
            admin->>Filme: Gerenciar() [remover]
            activate Filme
            Filme->>Filme: verificarSessoesFuturas()
            alt Sem sessões futuras vinculadas
                Filme-->>admin: Sucesso! Filme removido.
            else Com sessões futuras vinculadas
                Filme-->>admin: Erro: remoção bloqueada (sessões futuras existentes).
            end
            deactivate Filme
        end

    else Falha na comunicação com ANCINE
        ANCINE-->>admin: Erro: falha na comunicação. Tente novamente mais tarde.
    end
```


## UC 02 – Cadastrar os filmes
```mermaid
sequenceDiagram
    actor admin as Administrador
    participant Filme

    admin->>Filme: Cadastrar(titulo, sinopse, genero, duracao, classificacao, elenco, ...)
    activate Filme

    Filme->>Filme: validarCamposObrigatorios()

    alt Dados válidos
        Filme->>Filme: registrarNoBancoDeDados()
        Filme-->>admin: Sucesso! Filme cadastrado.
    else Campos obrigatórios não preenchidos
        Filme-->>admin: Erro: preencha os campos obrigatórios destacados.
    end

    deactivate Filme
```
    
    

## UC 03 – Gerar relatório
```mermaid
sequenceDiagram
    actor admin as Administrador
    participant Relatorio
    participant Cinema
    participant Filme

    admin->>Relatorio: GerarRelatorio(periodo, filme, sala, cinema, tipo)
    activate Relatorio

    Relatorio->>Cinema: Disponibilidade()
    activate Cinema
    Cinema-->>Relatorio: Dados do cinema
    deactivate Cinema

    Relatorio->>Filme: Disponibilidade()
    activate Filme
    Filme-->>Relatorio: Dados do filme
    deactivate Filme

    Relatorio->>Relatorio: consultarDados()

    alt Dados encontrados
        Relatorio-->>admin: Exibe relatório (opções: exportar PDF / CSV)
        opt Administrador solicita envio para ANCINE
            admin->>Relatorio: EnviarRelatorio_ANCINE()
            Relatorio-->>admin: Relatório enviado com sucesso!
        end
    else Nenhum dado encontrado para os filtros
        Relatorio-->>admin: Aviso: nenhum dado encontrado para o período/filtro selecionado.
    end

    deactivate Relatorio

    Note over Relatorio: Fluxo alternativo – geração automática pós-sessão
    Relatorio->>Relatorio: CompartilhamentoAUTO()
    Note over Relatorio: Relatório resumido gerado e armazenado automaticamente ao encerrar sessão.
```


## UC 04 – Consultar Filmes
```mermaid
sequenceDiagram
    actor c as Cliente
    actor cf as Cliente Fidelidade
    participant Cliente
    participant Filme
    participant Sessao

    c->>Cliente: ConsultarFilmes(filtros)
    activate Cliente
    cf->>Cliente: ConsultarFilmes(filtros)

    alt Cliente não aplica filtros
        Note over Cliente: Exibe sessões do dia atual por padrão.
    end

    Cliente->>Filme: Disponibilidade(filtros)
    activate Filme
    Filme->>Sessao: Disponibilidade()
    activate Sessao

    alt Sessões encontradas
        Sessao-->>Filme: Lista de sessões disponíveis
        deactivate Sessao
        Filme-->>Cliente: Lista de filmes com horários, sala e disponibilidade
        deactivate Filme
        Cliente-->>c: Exibe filmes e sessões
        Cliente-->>cf: Exibe filmes e sessões
    else Nenhuma sessão encontrada
        Sessao-->>Filme: Lista vazia
        deactivate Sessao
        Filme-->>Cliente: Sem resultados
        deactivate Filme
        Cliente-->>c: Aviso: nenhum filme em cartaz para os critérios selecionados.
        Cliente-->>cf: Aviso: nenhum filme em cartaz para os critérios selecionados.
    end

    deactivate Cliente
```


   

## UC 05 – Reservar assentos
```mermaid
sequenceDiagram
    actor c as Cliente
    participant Cliente
    participant Filme
    participant Cinema
    participant Sessao
    participant Sala
    participant Assento

    c->>Cliente: FzrReserva()
    activate Cliente

    Cliente->>Filme: Disponibilidade()
    activate Filme
    Filme->>Cinema: Disponibilidade()
    activate Cinema
    Cinema->>Sessao: Disponibilidade()
    activate Sessao
    Sessao->>Sala: Disponibilidade()
    activate Sala
    Sala->>Assento: listarAssentos()
    activate Assento
    Assento-->>Sala: Mapa de assentos (livres/ocupados)
    deactivate Assento
    Sala-->>Sessao: Mapa disponível
    deactivate Sala
    Sessao-->>Cinema: Ok
    deactivate Sessao
    Cinema-->>Filme: Ok
    deactivate Cinema
    Filme-->>Cliente: Mapa da sala
    deactivate Filme

    Cliente-->>c: Exibe mapa de assentos

    c->>Cliente: selecionarAssentos(assentos[])
    Cliente->>Assento: Reserva()
    activate Assento

    alt Assento(s) disponível(is)
        Assento->>Assento: bloquearTemporariamente(15min)
        Assento-->>Cliente: Reserva provisória confirmada (15 min)
        deactivate Assento
        Cliente-->>c: Prossiga para o pagamento.
    else Assento(s) não disponível(is)
        Assento-->>Cliente: Erro: assento(s) já ocupado(s).
        deactivate Assento
        Cliente-->>c: Assentos indisponíveis. Selecione outros no mapa atualizado.
    end

    deactivate Cliente
  
```
## UC 06 – Autenticar de Meia Entrada
```mermaid

sequenceDiagram
    actor c as Cliente
    actor cf as Cliente Fidelidade
    participant Cliente
    participant Ingresso

    c->>Cliente: Compra() [solicita meia-entrada]
    activate Cliente
    cf->>Cliente: Compra() [solicita meia-entrada]

    Cliente->>Ingresso: ValidacaoMeia(categoria, documento)
    activate Ingresso

    Ingresso->>Ingresso: validarDocumento()

    alt Documento válido e comprovado
        Ingresso-->>Cliente: Validado. Desconto aplicado ao ingresso.
        deactivate Ingresso
        Cliente-->>c: Meia-entrada confirmada.
        Cliente-->>cf: Meia-entrada confirmada.
    else Documento inválido ou não comprovado
        Ingresso-->>Cliente: Falha na validação do documento.
        deactivate Ingresso
        alt Cliente opta por tentar novamente
            Cliente-->>c: Envie outro documento comprobatório.
            Cliente-->>cf: Envie outro documento comprobatório.
        else Cliente prossegue com ingresso inteiro
            Cliente-->>c: Prosseguindo com valor integral.
            Cliente-->>cf: Prosseguindo com valor integral.
        end
    end

    deactivate Cliente
    
    
```

## UC 07 – Consultar Salas e Locais
```mermaid

sequenceDiagram
    actor c as Cliente
    actor cf as Cliente Fidelidade
    participant Cliente
    participant Cinema
    participant Sala
    participant Sessao

    c->>Cliente: ConsultarLugares()
    activate Cliente
    cf->>Cliente: ConsultarLugares()

    alt Busca por localização (CEP ou cidade)
        c->>Cliente: buscarPorLocalizacao(cepOuCidade)
        Cliente->>Cinema: Disponibilidade(localizacao)
    else Navega pela lista geral
        Cliente->>Cinema: Disponibilidade()
    end

    activate Cinema
    Cinema->>Sala: Disponibilidade()
    activate Sala
    Sala->>Sessao: Disponibilidade()
    activate Sessao
    Sessao-->>Sala: Programação atual da sala
    deactivate Sessao

    alt Cinemas/salas encontrados
        Sala-->>Cinema: Lista de salas (numero, tipo tela, capacidade, comodidades)
        deactivate Sala
        Cinema-->>Cliente: Lista de cinemas e salas com programação
        deactivate Cinema
        Cliente-->>c: Exibe cinemas, salas e locais
        Cliente-->>cf: Exibe cinemas, salas e locais
    else Nenhum cinema ou sala encontrado
        Sala-->>Cinema: Lista vazia
        deactivate Sala
        Cinema-->>Cliente: Sem resultados
        deactivate Cinema
        Cliente-->>c: Aviso: nenhum cinema cadastrado na região.
        Cliente-->>cf: Aviso: nenhum cinema cadastrado na região.
    end

    deactivate Cliente
    
```

## UC 08 – Comprar Ingresso

```mermaid
sequenceDiagram
    actor c as Cliente
    actor cf as Cliente Fidelidade
    participant Cliente
    participant Ingresso
    participant Pagamento
    actor api as API de Pagamento

    c->>Cliente: Compra(metodoPag)
    activate Cliente
    cf->>Cliente: Compra(metodoPag)

    Note over Cliente: UC 04 – Consultar Filmes (embutido)
    Note over Cliente: UC 05 – Reservar Assentos (embutido)
    Note over Cliente: UC 06 – Autenticar Meia Entrada (embutido, se aplicável)

    Cliente-->>c: Exibe resumo da compra e opções de pagamento
    Cliente-->>cf: Exibe resumo da compra e opções de pagamento

    Cliente->>Pagamento: MetodosPag(metodoPag, dados)
    activate Pagamento

    alt Pagamento via Cartão (crédito/débito)
        Pagamento->>api: requisicaoPagamento(dados)
        activate api
        api-->>Pagamento: Confirmação de pagamento
        deactivate api

    else Pagamento via Pix
        Pagamento->>api: gerarQRCode()
        activate api
        api-->>Cliente: Exibe QR Code e código Pix
        Note over api: Aguarda confirmação via webhook
        api-->>Pagamento: Confirmação de pagamento (webhook)
        deactivate api
    end

    alt Pagamento confirmado
        Pagamento-->>Cliente: Pagamento confirmado
        deactivate Pagamento
        Cliente->>Ingresso: Consulta() [gerar ingresso digital]
        activate Ingresso
        Ingresso-->>Cliente: Ingressos gerados (UC 11)
        deactivate Ingresso
        Cliente-->>c: Sucesso! Ingressos disponíveis.
        Cliente-->>cf: Sucesso! Ingressos disponíveis.
    else Pagamento recusado
        Pagamento-->>Cliente: Erro: pagamento recusado.
        deactivate Pagamento
        Cliente-->>c: Pagamento recusado. Tente outro método. Assentos ainda reservados.
        Cliente-->>cf: Pagamento recusado. Tente outro método. Assentos ainda reservados.
    end

    deactivate Cliente

```

## UC 09 – Reservar os melhores assentos

```mermaid
sequenceDiagram
    actor cf as Cliente Fidelidade
    participant ProgramaFidelidade
    participant Cliente
    participant Filme
    participant Cinema
    participant Sessao
    participant Sala
    participant Assento

    cf->>ProgramaFidelidade: EntrarFidelidade()
    activate ProgramaFidelidade
    ProgramaFidelidade->>ProgramaFidelidade: validarMembroFidelidade()

    ProgramaFidelidade->>Cliente: MelhoresAssentos()
    activate Cliente

    Note over Cliente: UC 04 – Consultar Filmes (embutido)

    Cliente->>Sessao: verificarAntecedencia()
    activate Sessao

    alt Sessão ocorre em até 2 dias
        Sessao-->>Cliente: Sessão dentro do prazo permitido
        deactivate Sessao

        Cliente->>Filme: Disponibilidade()
        activate Filme
        Filme->>Cinema: Disponibilidade()
        activate Cinema
        Cinema->>Sessao: Disponibilidade()
        activate Sessao
        Sessao->>Sala: Disponibilidade()
        activate Sala
        Sala->>Assento: listarMelhoresAssentos()
        activate Assento
        Assento-->>Sala: Lista de melhores assentos disponíveis
        deactivate Assento
        Sala-->>Sessao: Ok
        deactivate Sala
        Sessao-->>Cinema: Ok
        deactivate Sessao
        Cinema-->>Filme: Ok
        deactivate Cinema
        Filme-->>Cliente: Mapa com melhores assentos destacados
        deactivate Filme

        Cliente-->>ProgramaFidelidade: Exibe melhores assentos
        cf->>Assento: Reserva() [seleciona assento preferencial]
        activate Assento
        Assento->>Assento: bloquearTemporariamente(15min)
        Assento-->>Cliente: Reserva provisória confirmada
        deactivate Assento
        ProgramaFidelidade-->>cf: Assentos reservados. Prossiga para a compra (UC 08).

    else Sessão com mais de 2 dias de antecedência
        Sessao-->>Cliente: Benefício não disponível para esta sessão.
        deactivate Sessao
        Cliente-->>ProgramaFidelidade: Benefício bloqueado.
        ProgramaFidelidade-->>cf: Aviso: melhores assentos disponíveis apenas para sessões em até 2 dias.
    end

    deactivate Cliente
    deactivate ProgramaFidelidade
```

## UC 10 – Validar o ingresso aniversário

```mermaid
sequenceDiagram
    participant Sistema
    actor cf as Cliente Fidelidade
    participant ProgramaFidelidade
    participant Cliente
    participant Ingresso

    loop Verificação diária
        Sistema->>ProgramaFidelidade: Aniversario()
        activate ProgramaFidelidade
        ProgramaFidelidade->>ProgramaFidelidade: verificarAniversariantesDoMes()

        alt Cliente é aniversariante do mês
            ProgramaFidelidade->>Cliente: adicionarCupomGratuito()
            activate Cliente
            Cliente-->>cf: Notificação: cupom de ingresso gratuito disponível (via e-mail/sistema).
            deactivate Cliente
        end
        deactivate ProgramaFidelidade
    end

    cf->>Cliente: Compra() [usa cupom de aniversário]
    activate Cliente
    Cliente->>Ingresso: ValidacaoMeia() [validar cupom aniversário]
    activate Ingresso

    Ingresso->>Ingresso: verificarDataNascimento()

    alt Data de nascimento do documento coincide com a cadastrada
        Ingresso->>Ingresso: verificarSessaoPermitida()

        alt Sessão comum (permitida pelo cupom)
            Ingresso-->>Cliente: Cupom válido. Ingresso gratuito aplicado.
            deactivate Ingresso
            Cliente-->>cf: Ingresso gratuito confirmado!
        else Sessão especial (não permitida pelo cupom)
            Ingresso-->>Cliente: Aviso: cupom não válido para sessões especiais.
            deactivate Ingresso
            Cliente-->>cf: Cupom inválido para esta sessão. Escolha outra sessão ou pague o valor integral.
        end

    else Data de nascimento não coincide
        Ingresso-->>Cliente: Erro: validação negada. Dados inconsistentes.
        deactivate Ingresso
        Cliente-->>cf: Não foi possível validar o cupom. Verifique seus dados cadastrais.
    end

    deactivate Cliente

```

## UC 11 – Obter ingresso

```mermaid
sequenceDiagram
    actor c as Cliente
    participant Cliente
    participant Ingresso

    alt Acesso imediato após compra (UC 08)
        Note over Cliente: Sistema redireciona automaticamente após pagamento confirmado.
        Cliente->>Ingresso: Consulta() [gerar ingressos]
        activate Ingresso
        Ingresso->>Ingresso: gerarQRCode()
        Ingresso-->>Cliente: Ingressos com QR Code, filme, sala, horário e assento
        deactivate Ingresso
        Cliente-->>c: Exibe ingressos digitais

        opt Cliente deseja baixar ou imprimir
            c->>Cliente: baixarPDF() ou imprimir()
            Cliente-->>c: Arquivo PDF gerado.
        end

        Cliente->>c: Envia ingressos por e-mail.

    else Acesso posterior – "Meus Ingressos"
        c->>Cliente: acessarMeusIngressos()
        activate Cliente
        Cliente->>Ingresso: Consulta() [listar ingressos do cliente]
        activate Ingresso
        Ingresso-->>Cliente: Lista de ingressos (passados e futuros)
        deactivate Ingresso
        Cliente-->>c: Exibe histórico de ingressos com QR Code e detalhes.
        deactivate Cliente
    end

```

## UC 12 – Gerenciar Salas e Assentos

```mermaid

sequenceDiagram
    actor admin as Administrador
    participant Cinema
    participant Sala
    participant Assento

    admin->>Cinema: acessarGerenciarSalas()
    activate Cinema
    Cinema-->>admin: Lista de salas cadastradas
    deactivate Cinema

    alt Criar nova sala
        admin->>Sala: cadastrarSala(id, tipo, capacidade, comodidades)
        activate Sala
        Sala-->>admin: Dados gerais registrados. Configure o mapa de assentos.

        admin->>Assento: definirLayout(fileiras, assentosPorFileira)
        activate Assento
        Assento-->>admin: Mapa de assentos gerado.

        admin->>Assento: marcarMelhoresAssentos(assentos[])
        Assento->>Assento: classificarComoPreferencial()
        Assento-->>admin: Melhores assentos marcados. Confirmar?
        deactivate Assento

        admin->>Sala: confirmar()
        Sala->>Sala: registrarSalaEAssentos()
        Sala-->>admin: Sucesso! Sala, mapa e melhores assentos registrados.
        deactivate Sala

    else Editar sala existente
        admin->>Sala: editarSala(idSala)
        activate Sala
        Sala-->>admin: Dados atuais da sala e mapa de assentos

        admin->>Assento: atualizarLayout(novaConfiguracao)
        activate Assento
        Assento->>Assento: verificarConflitosReservas()

        alt Sem conflito com reservas futuras
            admin->>Assento: redefinirMelhoresAssentos(assentos[])
            Assento-->>admin: Layout e melhores assentos atualizados.
            deactivate Assento
            admin->>Sala: confirmar()
            Sala->>Sala: atualizarRegistro()
            Sala-->>admin: Sucesso! Sala atualizada.
            deactivate Sala
        else Conflito: assentos alterados possuem reservas futuras
            Assento-->>admin: Erro: layout impossível. Assentos com reservas futuras foram afetados.
            deactivate Assento
            Sala-->>admin: Alteração bloqueada. Resolva os conflitos antes de prosseguir.
            deactivate Sala
        end

    else Remover sala
        admin->>Sala: removerSala(idSala)
        activate Sala
        Sala->>Sala: verificarSessoesFuturas()

        alt Sem sessões futuras programadas
            Sala->>Assento: removerAssentos()
            activate Assento
            Assento-->>Sala: Assentos removidos.
            deactivate Assento
            Sala-->>admin: Sucesso! Sala e assentos removidos.
        else Com sessões futuras programadas
            Sala-->>admin: Erro: remoção bloqueada. Existem sessões futuras para esta sala.
        end
        deactivate Sala
    end
```



