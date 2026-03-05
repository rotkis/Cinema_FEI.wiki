Diagrama de casos de uso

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
| Identificação | UC 09 – Reservar os melhores assentos |
|---------------|-----------------------------|
| Função | Permite que clientes do programa de fidelidade reservem assentos preferenciais (ex: centrais, com melhor visão) com até dois dias de antecedência. |
| Atores | Cliente Fidelidade |
| Pré-condição | O cliente deve estar logado e ser membro do programa de fidelidade. |
| Pós-condição |O cliente reserva assentos preferenciais com antecedência. |
| Fluxo principal |1. O cliente acessa a consulta de filmes (UC 04).<br>2. O sistema identifica que o cliente é membro do programa de fidelidade.<br>3. O cliente seleciona uma sessão que ocorrerá em até 2 dias.<br>4. O sistema exibe o mapa da sala, destacando os assentos preferenciais disponíveis.<br>5. O cliente seleciona os assentos desejados.<br>6. O sistema reserva os assentos (bloqueio temporário).<br>7. O cliente prossegue para a compra (UC 08). |
| Fluxo Alternativo | 3a. Sessão com mais de 2 dias:<br>O sistema não habilita o benefício; os melhores assentos só podem ser reservados por clientes comuns na data da sessão (sujeito à disponibilidade). |
| Fluxo Exceção | |

---

### UC 10 – Validar o ingresso aniversário
| Identificação | UC 10 – Validar o ingresso aniversário |
|---------------|------------------------------|
| Função | Permite que o sistema identifique clientes aniversariantes e aplique o benefício do ingresso gratuito. |
| Atores | Cliente Fidelidade |
| Pré-condição | O cliente deve estar logado e ser membro do programa de fidelidade. |
| Pós-condição | O cliente recebe um ingresso gratuito para usar no mês de seu aniversário. |
| Fluxo principal |1. O sistema verifica diariamente a data de aniversário dos clientes cadastrados.<br>2. Ao identificar um aniversariante do mês, o sistema adiciona automaticamente um cupom de ingresso gratuito à conta do cliente.<br>3. O cliente é notificado (por e-mail ou no sistema) sobre o benefício.<br>4. Ao comprar um ingresso, o cliente pode optar por usar o cupom de aniversário (válido para uma sessão comum, sujeito a regras). |
| Fluxo Alternativo | 4a. Cliente tenta usar o benefício em uma sessão não permitida:<br>O sistema informa que o cupom não é válido para aquela sessão (ex: sessões especiais). |
| Fluxo Exceção | Caso a data de nascimento do documento não coincida com a cadastrada a validação será negada  |

---

### UC 11 – Obter ingresso
| Identificação | UC 11 – Obter ingresso |
|---------------|------------------------|
| Função | Permite que o cliente visualize e receba seus ingressos após a confirmação da compra. |
| Atores |  Cliente |
| Pré-condição | O cliente deve ter concluído uma compra com sucesso. |
| Pós-condição | O ingresso é disponibilizado ao cliente em formato digital (e opção de impressão). |
| Fluxo principal | 1. Após a confirmação do pagamento (UC 08), o sistema redireciona o cliente para a página de ingressos.<br>2. O sistema exibe os ingressos comprados, com código QR, filme, sala, horário e assento.<br>3. O cliente pode baixar o PDF ou imprimir o ingresso.<br>4. O sistema também envia os ingressos por e-mail.|
| Fluxo Alternativo | 1a. Acesso posterior:<br>O cliente acessa a área "Meus Ingressos" no sistema e visualiza os ingressos de compras passadas e futuras. |
| Fluxo Exceção |  |


### UC 12 – Gerenciar Salas e Assentos
| Identificação | UC 12 – Gerenciar Salas e Assentos |
|---------------|------------------------|
| Função | Permite que administradores realizem operações de cadastro, edição e remoção de salas e de suas configurações de assentos, incluindo a definição de quais assentos são considerados "melhores assentos" para o programa de fidelidade. |
| Atores |  Administrador |
| Pré-condição | O administrador deve estar autenticado no sistema. |
| Pós-condição | O cadastro de salas e a configuração dos assentos (incluindo os "melhores assentos") são atualizados conforme a operação realizada. |
| Fluxo principal |1. O administrador acessa a funcionalidade "Gerenciar Salas".<br>2. O sistema exibe a lista de salas cadastradas.<br>3. O administrador seleciona a opção "Nova Sala".<br>4. O sistema exibe um formulário para informações gerais da sala (identificador, tipo de tela, etc.).<br>5. O administrador preenche os dados e confirma.<br>6. O sistema solicita a configuração do mapa de assentos da nova sala.<br>7. O administrador define o layout da sala (número de fileiras e assentos por fileira).<br>8. O administrador seleciona, no mapa gerado, quais assentos devem ser marcados como "melhores assentos" (ex: centrais, com melhor visão) para serem usados pelo UC 09.<br>9. O administrador confirma o layout e as marcações.<br>10. O sistema registra a nova sala, seu mapa de assentos e a classificação dos "melhores assentos" no banco de dados.<br>11. O sistema exibe mensagem de sucesso.|
| Fluxo Alternativo |3a. Editar sala existente (incluindo "melhores assentos"):<br>3a.1. O administrador seleciona uma sala na lista e escolhe a opção "Editar".<br>3a.2. O sistema permite alterar dados gerais da sala e/ou modificar o layout de assentos.<br>3a.3. O administrador pode redefinir a classificação dos "melhores assentos", marcando ou desmarcando assentos como preferenciais para o benefício.<br>3a.4. O administrador confirma as alterações.<br>3a.5. O sistema atualiza o registro da sala, o mapa e a classificação dos assentos.<br><br><br>3b. Remover sala:<br>3b.1. O administrador seleciona uma sala cadastrada e escolhe "Remover".<br>3b.2. O sistema verifica se há sessões futuras programadas para aquela sala.<br>3b.3. Se não houver, o sistema remove a sala e sua configuração de assentos. Se houver, impede a remoção e informa o administrador. |
| Fluxo Exceção | 10a. Inconsistência no layout dos assentos:<br>Durante a edição, se o administrador tentar reduzir o número de fileiras ou assentos e isso afetar assentos (incluindo os "melhores assentos") que já possuem reservas para sessões futuras, o sistema exibe uma mensagem de erro, informa sobre o conflito e impede a alteração. |
