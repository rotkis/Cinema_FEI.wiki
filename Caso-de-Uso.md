Diagrama de casos de uso
https://drive.google.com/file/d/1IJXIKOvdViA-Lag7SyTDw8SwYtSTs_jC/view?usp=sharing

![Diagrama](https://raw.githubusercontent.com/rotkis/Cinema_FEI/main/Cinema_fei.png)

## Descrição dos Casos de Uso 

### UC 01 – Gerenciar os filmes
| Identificação | UC 01 – Gerenciar os filmes |
|---------------|-----------------------|
| Função | Permite que administradores realizem operações de cadastro, edição e remoção de filmes no sistema, com base na lista oficial da ANCINE. |
| Atores | Administrador |
| Pré-condição | O administrador deve estar autenticado no sistema. |
| Pós-condição | O catálogo de filmes é atualizado conforme a operação realizada (inclusão, alteração ou exclusão de um filme). |
| Fluxo principal | 1. O administrador acessa a funcionalidade "Gerenciar Filmes".<br>2. O sistema exibe a lista de filmes já cadastrados e a opção de importar a lista oficial da ANCINE.<br>3. O administrador seleciona um filme da lista oficial da ANCINE para adicionar.<br>4. O sistema solicita a confirmação da operação.<br>5. O administrador confirma.<br>6. O sistema registra o filme no banco de dados, vinculando-o à lista oficial da ANCINE.<br>7. O sistema exibe mensagem de sucesso. |
| Fluxo Alternativo |  3a. Editar filme existente:<br>3a.1. O administrador seleciona um filme já cadastrado e escolhe a opção "Editar".<br>3a.2. O sistema permite alterar dados como sinopse, classificação indicativa, gênero, etc.<br>3a.3. O administrador confirma as alterações.<br>3a.4. O sistema atualiza o registro. <br>3b. Remover filme:<br>3b.1. O administrador seleciona um filme cadastrado e escolhe "Remover".<br>3b.2. O sistema verifica se há sessões futuras vinculadas ao filme.<br>3b.3. Se não houver, o sistema remove o filme. Se houver, impede a remoção e informa o administrador.|
| Fluxo Exceção | 6a. Falha na comunicação com o serviço da ANCINE:<br> O sistema exibe mensagem de erro e sugere tentar novamente mais tarde. O fluxo é encerrado. |

---

### UC 02 – Cadastrar os filmes
| Identificação | UC 02 – Cadastrar os filmes |
|---------------|-------------------------|
| Função | Permite que administradores adicionem um filme ao sistema, conforme esteja disponível na lista oficial da ANCINE. |
| Atores | Administrador e ANCINE |
| Pré-condição | O administrador deve estar autenticado no sistema. |
| Pós-condição | Um novo filme é cadastrado no sistema com todos os dados fornecidos. |
| Fluxo principal | 1. O administrador acessa a funcionalidade "Cadastrar Filme".<br>2. O sistema exibe um formulário com campos: título, sinopse, gênero, duração, classificação indicativa, data de lançamento, elenco, direção, etc.<br>3. O administrador preenche os campos obrigatórios.<br>4. O administrador confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema registra o filme no banco de dados.<br>7. O sistema exibe mensagem de sucesso. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Campos obrigatórios não preenchidos:<br>O sistema exibe mensagem de erro destacando os campos faltantes e retorna ao passo 2. |

---

### UC 03 – Gerar relatório
| Identificação | UC 03 – Gerar relatório |
|---------------|--------------------------------|
| Função |Permite que administradores gerem relatórios gerenciais e obrigatórios (para a ANCINE) sobre vendas, renda e meia-entrada. |
| Atores | Administrador e ANCINE |
| Pré-condição | O administrador deve estar autenticado no sistema. |
| Pós-condição | O sistema exibe ou exporta o relatório conforme os filtros aplicados. |
| Fluxo principal | 1. O administrador acessa a funcionalidade "Relatórios".<br>2. O sistema exibe opções de filtro: período, filme, sala, cinema, tipo de relatório (vendas, renda, meia-entrada, auditoria).<br>3. O administrador seleciona os filtros desejados.<br>4. O sistema consulta os dados e gera o relatório.<br>5. O sistema exibe o relatório na tela, com opção de exportar (PDF, CSV). |
| Fluxo Alternativo |  4a. Geração automática pós-sessão:<br>O sistema gera automaticamente um relatório resumido da sessão assim que ela é encerrada, armazenando-o para consulta futura.|
| Fluxo Exceção | 4b. Nenhum dado encontrado para os filtros:<br>O sistema exibe mensagem informando que não há dados para o período/filtro selecionado. |

---

### UC 04 –  Consultar Filmes
| Identificação | UC 04 –  Consultar Filmes |
|---------------|-------------------------------|
| Função | Permite que clientes consultem a programação de filmes em cartaz, incluindo horários, salas e locais. |
| Atores | Cliente e Cliente Fidelidade |
| Pré-condição | O sistema deve estar disponível (não requer login). |
| Pós-condição | O sistema exibe a lista de filmes e sessões disponíveis conforme os critérios de busca. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Filmes em Cartaz".<br>2. O sistema exibe um campo de busca e filtros por cinema, data, gênero, etc.<br>3. O cliente aplica os filtros desejados (ou deixa em branco para ver tudo).<br>4. O sistema consulta as sessões disponíveis.<br>5. O sistema exibe a lista de filmes com título, horários, sala e disponibilidade de assentos. |
| Fluxo Alternativo | 3a. Cliente não aplica filtros:<br>O sistema exibe todas as sessões do dia atual. |
| Fluxo Exceção |4a. Nenhuma sessão encontrada:<br>O sistema exibe mensagem informando que não há filmes em cartaz para os critérios selecionados. |

---

### UC 05 – Reservar assentos
| Identificação | UC 05 – Reservar assentos |
|---------------|-------------------------------------------|
| Função | Permite que clientes reservem assentos para uma sessão específica. |
| Atores | Cliente e Cliente Fidelidade |
| Pré-condição | O cliente deve estar logado.<br>O cliente deve ter selecionado um filme e uma sessão (a partir da consulta). |
| Pós-condição | Os assentos selecionados são temporariamente bloqueados para outros clientes, aguardando a confirmação da compra. |
| Fluxo principal | 1. O cliente seleciona uma sessão na lista de filmes.<br>2. O sistema exibe o mapa da sala com os assentos disponíveis (livres) e ocupados.<br>3. O cliente seleciona um ou mais assentos.<br>4. O sistema verifica se os assentos ainda estão disponíveis.<br>5. O sistema bloqueia os assentos temporariamente (ex: 15 minutos) e os adiciona à reserva do cliente.<br>6. O sistema confirma a reserva provisória e solicita que o cliente prossiga para o pagamento ou confirmação. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 4a. Assento(s) não disponível(is):<br>Se durante a seleção algum assento for ocupado por outro cliente, o sistema informa quais assentos não estão mais disponíveis e atualiza o mapa. O fluxo retorna ao passo 2. |

---

### UC 06 – Autenticar de Meia Entrada
| Identificação | UC 06 – Autenticar de Meia Entrada |
|---------------|----------------------------------------|
| Função | Permite que o sistema valide o direito do cliente à meia-entrada, com base na categoria informada (estudante, idoso, professor). |
| Atores | Cliente |
| Pré-condição | O cliente deve estar logado.<br>O cliente deve estar no processo de reserva/compra de ingressos. |
| Pós-condição | O sistema registra a categoria de meia-entrada para o ingresso, se válida, e aplica o desconto. |
| Fluxo principal | 1. Durante a seleção de ingressos, o cliente informa que deseja meia-entrada e seleciona a categoria (estudante, maior de 65 anos, professor).<br>2. O sistema solicita o documento comprobatório (upload ou número de documento).<br>3. O cliente fornece o documento.<br>4. O sistema valida o documento (simulação ou integração futura com bases oficiais).<br>5. O sistema confirma a validação e aplica o desconto ao ingresso. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 4a. Documento inválido ou não comprovado:<br>O sistema informa que a validação falhou e pergunta se o cliente deseja tentar novamente ou prosseguir com ingresso inteiro. |

---

### UC 07 – Consultar Salas e Locais
| Identificação | UC 07 – Consultar Salas e Locais |
|---------------|-----------------------------|
| Função | Permite que clientes consultem as informações detalhadas das salas de exibição e dos locais (cinemas) disponíveis na rede. |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível (não requer login).|
| Pós-condição | O sistema exibe a lista de cinemas e salas com suas respectivas características. |
| Fluxo principal |1. O cliente acessa a funcionalidade "Cinemas e Salas".<br>2. O sistema exibe uma lista com todos os cinemas da rede, incluindo endereço e contato.<br>3. O cliente seleciona um cinema de interesse.<br>4. O sistema exibe as salas disponíveis naquele cinema, com informações como: número da sala, capacidade total, tipo de tela (ex: 2D, 3D, IMAX), e comodidades (ex: som Dolby, acessibilidade).<br>5. O sistema também pode exibir a programação atual da sala, se disponível.|
| Fluxo Alternativo | 3a. Busca por localização:<br>O cliente pode buscar cinemas próximos a um CEP ou cidade informados.|
| Fluxo Exceção | 4a. Nenhum cinema ou sala encontrado:<br>O sistema exibe mensagem informando que não há cinemas cadastrados na região ou no momento. |

---

### UC 08 – Comprar Ingresso
| Identificação | UC 08 – Comprar Ingresso |
|---------------|----------------------------------------|
| Função | Permite que o cliente realize a compra completa de um ou mais ingressos, desde a escolha da sessão até o pagamento. |
| Atores | Cliente e API de Pagamento |
| Pré-condição | O cliente estar logado. |
| Pós-condição | O cliente possui ingressos confirmados para a sessão escolhida. |
| Fluxo principal | 1. O cliente consulta filmes (UC 04).<br>2. O cliente seleciona uma sessão.<br>3. O cliente escolhe os assentos (UC 05).<br>4. O cliente informa se há meia-entrada e valida (UC 06).<br>5. O sistema exibe o resumo da compra e as opções de pagamento (cartão de crédito, débito, Pix).<br>6. O cliente escolhe a forma de pagamento e fornece os dados necessários.<br>7. O sistema se comunica com o gateway de pagamento para processar a transação.<br>8. O gateway confirma o pagamento.<br>9. O sistema registra a venda, confirma a ocupação dos assentos e gera os ingressos (digitais).<br>10. O sistema exibe mensagem de sucesso e disponibiliza os ingressos para o cliente (UC 11). |
| Fluxo Alternativo | 6a. Pagamento via Pix:<br>O sistema exibe QR Code e código para pagamento. Após a confirmação do pagamento (via webhook), segue para o passo 9. |
| Fluxo Exceção | 8a. Pagamento recusado: <br>O sistema informa o cliente e oferece a opção de tentar novamente com outro método. Os assentos permanecem reservados temporariamente. |

---

### UC 09 – Reservar os melhores assentos
| Identificação | UC 09 – Avaliar Ferramenta |
|---------------|-----------------------------|
| Função | Permite que clientes avaliem as ferramentas após o uso. |
| Atores | Cliente |
| Pré-condição | O cliente deve estar logado.<br>O cliente deve ter realizado o aluguel da ferramenta. |
| Pós-condição | O sistema armazena e disponibiliza a avaliação vinculada à ferramenta. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Avaliar Ferramenta".<br>2. O sistema exibe um formulário de avaliação (com estrelas e comentários). <br>3. O cliente preenche os campos obrigatórios. <br>4. O cliente confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema registra a avaliação. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 3a. Se o cliente não preencher os campos obrigatórios, o sistema exibe uma mensagem de erro destacando os campos faltantes.<br>O fluxo retorna ao passo 2 do fluxo principal. |

---

### UC 10 – Devolver Ferramenta
| Identificação | UC 10 – Devolver Ferramenta |
|---------------|------------------------------|
| Função | Permite que clientes registrem a devolução de ferramentas. |
| Atores | Cliente e API dos Correios |
| Pré-condição | O cliente deve estar logado.<br>O cliente deve ter realizado o aluguel da ferramenta.<br>O cliente deve ter recebido a ferramenta. |
| Pós-condição | O sistema registra a devolução. <br>O sistema envia uma mensagem notificando o fornecedor. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Devolução". <br>2. O sistema exibe as ferramentas alugadas e ainda não devolvidas. <br>3. O sistema consulta a API dos Correios e exibe opções de devolução (agendar coleta em domicílio ou gerar código de postagem para a agência). <br>4. O cliente seleciona opção desejada. <br>5. O sistema registra a solicitação de devolução. <br> 6. A API dos Correios retorna o protocolo/código de postagem ou data de coleta.<br> 7. O sistema exibe essas informações para o cliente. <br> 8. O fornecedor é notificado da devolução agendada. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Se o cliente não tiver alugado nenhuma ferramenta, o sistema exibe uma mensagem informando que não há devoluções. |

---

### UC 11 – Aplicar Juros
| Identificação | UC 11 – Aplicar Juros |
|---------------|------------------------|
| Função | Permite que o sistema aplique automaticamente juros sobre o valor do aluguel atrasado. |
| Atores | API de Pagamento e Cliente |
| Pré-condição | O cliente deve ter um aluguel ativo com data de devolução vencida.<br>O cliente deve ter um cartão de crédito cadastrado no sistema. |
| Pós-condição | O sistema registra a cobrança de juros no pedido do cliente.<br>O sistema envia notificação ao cliente informando a cobrança realizada. |
| Fluxo principal | 1. O sistema identifica que a data de devolução da ferramenta foi ultrapassada.<br>2. O sistema calcula automaticamente o valor dos juros com base nas regras de cobrança (valor fixo por atraso).<br>3. O sistema envia os dados da cobrança (valor original + juros) para a API de Pagamento.<br>4. A API processa a cobrança no cartão do cliente.<br>5. O sistema registra a cobrança no histórico do pedido.<br>6. O sistema notifica o cliente informando a cobrança e o novo saldo devido. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 4a. Se a cobrança no cartão de crédito do cliente falhar ou for recusada, o sistema notifica o cliente e solicita atualização dos dados de pagamento. |
