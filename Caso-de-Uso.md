Diagrama de casos de uso
https://drive.google.com/file/d/1IJXIKOvdViA-Lag7SyTDw8SwYtSTs_jC/view?usp=sharing

![Diagrama](https://raw.githubusercontent.com/rotkis/Cinema_FEI/main/Cinema_fei.png)

## Descrição dos Casos de Uso 

### UC 01 – Gerenciar os filmes
| Identificação | UC 01 – Gerenciar os filmes |
|---------------|-----------------------|
| Função | Permite que os dados dos novos usuários (clientes ou fornecedores) sejam armazenados, criando assim uma conta no sistema. |
| Atores | Cliente e Fornecedor |
| Pré-condição | O sistema deve estar disponível para registro. |
| Pós-condição | O usuário (cliente ou fornecedor) é registrado na base de dados com os dados informados.<br>O usuário recebe confirmação do registro via sistema. |
| Fluxo principal | 1. O usuário acessa a funcionalidade "Cadastrar".<br>2. O sistema exibe um formulário solicitando nome, e-mail, CPF, senha, endereço, telefone.<br>3. O usuário preenche os campos obrigatórios.<br>4. O usuário confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema registra o usuário no banco de dados.<br>7. O sistema envia confirmação para o usuário. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se o usuário não preencher os campos obrigatórios (nome, e-mail, CPF, senha, endereço, telefone), o sistema exibe mensagem de erro destacando os campos faltantes.<br>O fluxo retorna ao passo 2 do fluxo principal.<br><br> 5b. Se o usuário já possuir cadastro, o sistema exibe mensagem de erro informando que os dados já foram armazenados.<br>O fluxo direciona para o UC 02. |

---

### UC 02 – Realizar Login
| Identificação | UC 02 – Realizar Login |
|---------------|-------------------------|
| Função | Permite que usuários (clientes ou fornecedores) cadastrados acessem o sistema de forma segura. |
| Atores | Cliente e Fornecedor |
| Pré-condição | O usuário (cliente ou fornecedor) deve ter cadastro válido. |
| Pós-condição | O sistema mantém a sessão ativa do usuário (cliente ou fornecedor) autenticado. |
| Fluxo principal | 1. O usuário acessa a funcionalidade "Login".<br>2. O sistema exibe formulário solicitando e-mail e senha.<br>3. O usuário preenche os campos obrigatórios.<br>4. O usuário confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema direciona o usuário à página inicial. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se o usuário não preencher ou preencher incorretamente os campos obrigatórios obrigatórios (e-mail e senha), o sistema exibe mensagem de erro destacando os campos faltantes. <br>O fluxo retorna ao passo 2 do fluxo principal.<br><br>5b. Se o usuário não possuir o cadastro, o sistema exibe mensagem de erro destacando que não encontrou o e-mail na base de dados.<br> O fluxo direciona para o UC 01. |

---

### UC 03 – Cadastrar Ferramentas
| Identificação | UC 03 – Cadastrar Ferramentas |
|---------------|--------------------------------|
| Função | Permite que fornecedores registrem novas ferramentas para aluguel. |
| Atores | Fornecedor |
| Pré-condição | O fornecedor deve estar logado. |
| Pós-condição | O sistema disponibiliza a ferramenta cadastrada no catálogo. |
| Fluxo principal | 1. O fornecedor acessa a funcionalidade "Cadastrar Ferramenta".<br>2. O sistema exibe formulário com preço, quantidade, descrição e imagem.<br>3. O fornecedor preenche os campos obrigatórios.<br>4. O fornecedor confirma o envio.<br>5. O sistema registra a ferramenta na base de dados.<br>6. O sistema envia confirmação. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 3a. Se o fornecedor não preencher os campos obrigatórios (preço, quantidade, descrição e imagem), o sistema exibe uma mensagem de erro destacando os campos faltantes. <br>O fluxo retorna ao passo 2 do fluxo principal. |

---

### UC 04 – Consultar Ferramentas
| Identificação | UC 04 – Consultar Ferramentas |
|---------------|-------------------------------|
| Função | Permite que clientes pesquisem ferramentas disponíveis para aluguel. |
| Atores | Cliente |
| Pré-condição | O cliente deve estar logado. |
| Pós-condição | O sistema exibe a lista de ferramentas filtradas. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Pesquisar".<br>2. O sistema exibe um campo de busca.<br>3. O cliente preenche o campo com o termo de pesquisa.<br>4. O sistema verifica as ferramentas equivalentes ao termo de pesquisa.<br>5. O sistema exibe uma lista de ferramentas compatíveis para o aluguel. |
| Fluxo Alternativo | 1a. O cliente navega pela página inicial ou pela página de uma ferramenta específica em vez de usar a busca. |
| Fluxo Exceção | 4a. Se o cliente pesquisar uma ferramenta que não está cadastrada, o sistema exibe uma mensagem informando que a ferramenta não foi encontrada. |

---

### UC 05 – Adicionar Ferramentas ao Carrinho
| Identificação | UC 05 – Adicionar Ferramentas ao Carrinho |
|---------------|-------------------------------------------|
| Função | Permite que clientes adicionem ferramentas ao carrinho de aluguel. |
| Atores | Cliente |
| Pré-condição | O cliente deve estar logado. |
| Pós-condição | O sistema mantém os itens selecionados no carrinho. |
| Fluxo principal | 1. O cliente acessa a funcionalidade “Catálogo”.<br>2. O sistema exibe as ferramentas disponíveis para o aluguel.<br>3. O sistema exibe um campo para selecionar a quantidade de ferramentas.<br>4. O cliente preenche o campo de quantidade de ferramentas.<br>5. O cliente clica no botão de “Adicionar ao Carrinho”.<br>6. O sistema confirma a adição do item ao carrinho. |
| Fluxo Alternativo | 1a. O cliente acessa a página de uma ferramenta específica e em seguida vai para o passo 3 do fluxo principal. |
| Fluxo Exceção | 4a. Se o cliente preencher uma quantidade inválida (vazia ou maior do que a quantidade disponível), o sistema exibe uma mensagem de erro informando que a quantidade está inválida. |

---

### UC 06 – Selecionar Endereço de Entrega
| Identificação | UC 06 – Selecionar Endereço de Entrega |
|---------------|----------------------------------------|
| Função | Permite que clientes definam o endereço para entrega. |
| Atores | Cliente e API dos Correios |
| Pré-condição | O cliente estar logado na conta.<br>O cliente ter itens adicionados ao carrinho. |
| Pós-condição | O sistema registra o endereço. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Endereço de Entrega".<br>2. O sistema exibe um formulário de endereço (CEP, Estado, Cidade, Bairro, Rua, Número e Complemento).<br>3. O cliente preenche os campos obrigatórios.<br>4. O cliente confirma o envio.<br>5. O sistema consulta a API dos Correios para validar endereço, calcular prazo e frete.<br>6. O sistema registra o endereço, prazo e frete. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se o cliente preencher com um endereço inválido, o sistema informará que o endereço está inválido.<br>O fluxo retorna ao passo 2 do fluxo principal.<br><br>5b. Se o cliente não preencher o endereço, o sistema exibe uma mensagem de erro. <br>O fluxo retorna ao passo 2 do fluxo principal. |

---

### UC 07 – Realizar Pagamento
| Identificação | UC 07 – Realizar Pagamento |
|---------------|-----------------------------|
| Função | Permite que clientes efetuem o pagamento do aluguel. |
| Atores | Cliente e API de Pagamento |
| Pré-condição | O cliente estar logado na conta.<br>O cliente ter concluído a seleção de endereço. |
| Pós-condição | O sistema registra o pagamento.<br>O cliente recebe uma confirmação do pagamento via sistema. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Pagamento". <br>2. O sistema exibe opções de pagamento via API<br>3. O cliente seleciona "Cartão de Crédito".<br>4. O cliente informa os dados do cartão de crédito.<br>5. O cliente confirma o pagamento. <br>6. O sistema registra o pagamento.<br>7. O sistema envia uma confirmação do pagamento para o cliente. |
| Fluxo Alternativo | 3a. O cliente seleciona “Pix”, o sistema exibe um QR Code e um código de transação.<br>O fluxo retorna para o passo 5 do fluxo principal. |
| Fluxo Exceção | 5a. Se o pagamento do cliente falhar ou não for autorizado, o sistema exibe mensagem de erro informando que o pagamento não foi concluído.<br>O fluxo retorna ao passo 1 do fluxo principal. |

---

### UC 08 – Acompanhar o Status do Pedido
| Identificação | UC 08 – Acompanhar o Status do Pedido |
|---------------|----------------------------------------|
| Função | Permitir que clientes acompanhem o andamento do pedido. |
| Atores | Cliente e API dos Correios |
| Pré-condição | O cliente estar logado na conta. <br> O cliente ter um pedido confirmado. |
| Pós-condição | O sistema exibe o status atualizado do pedido. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Acompanhar Pedido".<br>2. O sistema exibe uma lista de pedidos.<br>3. O cliente seleciona um pedido.<br>4. O sistema consulta a API e exibe status (em análise, enviado, entregue). |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Se o cliente não tiver nenhum pedido, o sistema exibe uma mensagem informando que não há pedidos. |

---

### UC 09 – Avaliar Ferramenta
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
