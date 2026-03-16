---
## Plataforma de Reserva de Passagens Aéreas

---
-----
# Plataforma de Reserva de Passagens Aéreas (FlyHigh)

---
## 1. Visão Geral do Produto  

### 1.1 Declaração do Problema e Oportunidade de Negócio  

O setor de turismo e viagens aéreas tem crescido significativamente nos últimos anos, impulsionado pela digitalização dos serviços e pela popularização das plataformas online de reserva. No entanto, um dos principais problemas enfrentados pelos viajantes é a **dificuldade em comparar preços e opções de voos entre diferentes companhias aéreas e agências de viagem**. Cada empresa possui seu próprio site, com diferentes formatos de busca, políticas de preços e regras de tarifas, o que torna o processo de encontrar a melhor opção demorado e confuso.

Esse problema ocorre porque os dados de voos, preços e disponibilidade estão distribuídos entre múltiplos sistemas e plataformas. Além disso, os preços podem variar rapidamente devido a fatores como demanda, promoções e disponibilidade de assentos. Como consequência, os usuários precisam visitar diversos sites ou aplicativos para comparar opções, aumentando o tempo necessário para planejar uma viagem.

Nesse contexto, surge a oportunidade de desenvolver uma plataforma que **centralize a busca e comparação de voos**, oferecendo uma experiência mais eficiente e transparente para os viajantes. A plataforma FlyHigh busca resolver esse problema ao reunir voos de diferentes agências e companhias aéreas em um único sistema, permitindo que o usuário compare preços, horários e serviços adicionais de forma rápida e simples.

Do ponto de vista de negócio, esse tipo de solução possui grande potencial de mercado, pois atende tanto viajantes individuais quanto agências de viagem que desejam ampliar sua presença digital. A plataforma pode gerar receita por meio de taxas sobre reservas realizadas, parcerias com agências e serviços adicionais oferecidos aos usuários.

Com o aumento da competitividade proporcionado pela plataforma FlyHigh, **agências menores que oferecem preços competitivos ou condições atrativas podem ganhar maior visibilidade no mercado**. Em modelos tradicionais, grandes agências tendem a dominar o mercado devido ao investimento em marketing e presença digital. No entanto, em uma plataforma agregadora, todas as ofertas aparecem em uma mesma lista de resultados.

### 1.2 Perspectiva do Produto  

A FlyHigh será uma **plataforma digital de busca e reserva de passagens aéreas, funcionando como um intermediário entre viajantes e agências de viagem**. O sistema será integrado a serviços externos de reservas aéreas, sistemas de pagamento online e serviços de envio de e-mails para confirmação de reservas.

#### Público-alvo

O sistema atende principalmente dois tipos de usuários:

**Viajantes**

- Pessoas que desejam pesquisar, comparar e reservar passagens aéreas de forma rápida e segura.
    
- Usuários que buscam encontrar o melhor preço e as melhores opções de voo para suas viagens.
    

**Administradores de Agências de Viagem**

- Representantes de agências que desejam disponibilizar seus voos e ofertas dentro da plataforma.
    
- Usuários responsáveis por gerenciar reservas, preços e relatórios de vendas.
    

#### Proposta de Valor

A FlyHigh oferece valor aos usuários ao centralizar a busca e comparação de voos em uma única plataforma, eliminando a necessidade de acessar vários sites diferentes. Entre os principais benefícios estão:

- **Comparação rápida de voos de diferentes agências**.
    
- **Interface simples para pesquisa e reserva de passagens**.
    
- **Filtros avançados para encontrar a melhor opção de voo**.


  
### 1.3 Capacidades do Produto  

A plataforma FlyHigh oferecerá um conjunto de funcionalidades que permitem aos usuários pesquisar, comparar e reservar passagens aéreas de forma eficiente.

#### Principais Funcionalidades

**Busca de voos**  
O sistema permitirá que os usuários pesquisem voos informando origem, destino, datas da viagem e número de passageiros. Os resultados incluirão voos de diferentes agências disponíveis na plataforma.

**Filtros de pesquisa**  
Os usuários poderão aplicar filtros para refinar os resultados, como preço, horário de partida ou chegada, duração do voo e número de escalas.

**Comparação de voos**  
Todas as opções disponíveis serão apresentadas em uma única tela, permitindo ao viajante comparar rapidamente diferentes voos de diferentes agências.

**Reserva de passagens**  
O usuário poderá selecionar um voo, informar os dados dos passageiros e prosseguir com a reserva. Durante o processo de reserva, será possível adicionar serviços extras, como bagagem adicional ou escolha de assento.

**Gerenciamento de reservas**  
Os usuários poderão visualizar suas reservas, solicitar cancelamentos ou alterações conforme as regras da tarifa.

**Painel administrativo para agências**  
Administradores poderão cadastrar voos, definir preços, configurar taxas de serviço e visualizar relatórios de vendas.
#### Características de Qualidade

**Usabilidade**  
A interface deve ser simples e intuitiva, permitindo que os usuários encontrem e reservem voos facilmente e rapidamente, mesmo sem ter tido contato com o sistema antes.

**Segurança**  
O sistema deve proteger informações sensíveis, como dados pessoais e informações de pagamento.

**Confiabilidade**  
O sistema deve verificar a disponibilidade de voos e atualizar os preços antes da confirmação da compra, reduzindo erros causados por mudanças de disponibilidade.

**Disponibilidade**  
A plataforma deve estar disponível continuamente, permitindo que os usuários pesquisem e realizem reservas a qualquer momento.

**Manutenibilidade**  
A arquitetura do sistema deve permitir atualizações e integrações futuras com novos serviços de reservas.

#### Wireframes de Baixa Resolução

**Tela de busca de voos**

![[Tela_busca.png]]



**Tela de resultados**

![[Tela_resultado_busca.png]]


---
## 2. Descrição dos Usuários  


| **Atributo**              | **Descrição**                                                                          |
| ------------------------- | -------------------------------------------------------------------------------------- |
| **Usuário ID**            | USER-001                                                                               |
| **Nome do Perfil**        | Administrador da Plataforma                                                            |
| **Descrição**             | Usuário responsável pela manutenção e supervisão geral da plataforma FlyHigh.          |
| **Experiência Técnica**   | Alta; conhecimento avançado em TI e banco de dados.                                    |
| **Frequência de Uso**     | Alta, acessando recursos e logs do sistema.                                            |
| **Principais Objetivos**  | Gerenciar permissões de usuários, monitorar logs e garantir a integridade do sistema.  |
| **Desafios**              | Necessidade de acesso rápido a informações críticas e manter a integridade do sistema. |
| **Restrições**            | Responsável pela segurança do sistema, exige autenticação reforçada.                   |
| **Requisitos Principais** | Painel de administração detalhado, relatórios avançados e logs de auditoria.           |

| **Atributo**              | **Descrição**                                                                                                                |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Usuário ID**            | USER-002                                                                                                                     |
| **Nome do Perfil**        | Viajante                                                                                                                     |
| **Descrição**             | Usuário final da plataforma que busca, compara e reserva passagens aéreas para suas viagens.                                 |
| **Experiência Técnica**   | Baixa a média; familiaridade com navegação em sites e aplicativos de compra online.                                          |
| **Frequência de Uso**     | Ocasional, é usado principalmente durante planejamento de viagens.                                                           |
| **Principais Objetivos**  | Encontrar passagens com o melhor preço, comparar horários de voos e realizar reservas de forma simples e rápida.             |
| **Desafios**              | Comparar muitas opções de voos e entender regras de tarifas.                                                                 |
| **Restrições**            | Deve acessar voos disponíveis e somente as suas próprias reservas.                                                           |
| **Requisitos Principais** | Interface simples de busca de voos, filtros de comparação, processo de reserva intuitivo e confirmação da compra por e-mail. |

| **Atributo**              | **Descrição**                                                                                                              |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Usuário ID**            | USER-003                                                                                                                   |
| **Nome do Perfil**        | Administrador da Agência                                                                                                   |
| **Descrição**             | Representante de uma agência de viagem responsável por cadastrar e gerenciar voos e reservas dentro da plataforma.         |
| **Experiência Técnica**   | Média a alta; experiência com sistemas de gerenciamento e plataformas de reservas.                                         |
| **Frequência de Uso**     | Frequente, acessando o sistema para gerenciar e cadastrar voos, reservas e relatórios de vendas.                           |
| **Principais Objetivos**  | Cadastrar voos disponíveis, definir preços, acompanhar reservas, cancelamentos e analisar desempenho de vendas da agência. |
| **Desafios**              | Manter preços e disponibilidade atualizados e gerenciar cancelamentos ou alterações de reservas.                           |
| **Restrições**            | Pode acessar apenas informações e reservas relacionadas à sua própria agência.                                             |
| **Requisitos Principais** | Painel de gerenciamento de voos, ferramentas para atualização de preços, relatórios de vendas e gestão de reservas.        |

---
## 3. Restrições do Projeto e do Produto  
  
| **Campo**                            | **Descrição**                                                                                                                                              |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-001                                                                                                                                                     |
| Título                               | Cadastro de Agências de Viagem                                                                                                                             |
| Descrição                            | O sistema deve permitir o cadastro de agências de viagem parceiras na plataforma.                                                                          |
| Origem                               | Requisitos de negócio da plataforma FlyHigh                                                                                                                |
| Critérios de verificação e validação | a. O administrador deve conseguir registrar uma nova agência no sistema.b. As informações da agência devem ser armazenadas corretamente no banco de dados. |
| Relacionamento com outros requisitos | a. Permite que voos cadastrados sejam associados a uma agência (FR03).                                                                                     |

| **Campo**                            | **Descrição**                                                                                                              |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-002                                                                                                                     |
| Título                               | Pesquisa de Voos                                                                                                           |
| Descrição                            | O sistema deve permitir que usuários pesquisem voos informando origem, destino e datas da viagem.                          |
| Origem                               | Necessidade dos viajantes                                                                                                  |
| Critérios de verificação e validação | a. O usuário deve inserir origem, destino e data.b. O sistema deve retornar voos correspondentes aos critérios informados. |
| Relacionamento com outros requisitos | a. Exibe voos cadastrados pelas agências (FR01, FR03).                                                                     |

| **Campo**                            | **Descrição**                                                                                          |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| Restrição ID                         | FR-003                                                                                                 |
| Título                               | Exibição de Voos de Diferentes Agências                                                                |
| Descrição                            | O sistema deve mostrar voos disponíveis provenientes de diferentes agências cadastradas na plataforma. |
| Origem                               | Modelo de negócio da plataforma                                                                        |
| Critérios de verificação e validação | a. A busca deve retornar voos de múltiplas agências.b. Cada voo deve indicar a agência responsável.    |
| Relacionamento com outros requisitos | a. Depende do cadastro de agências (FR01).                                                             |

| **Campo**                            | **Descrição**                                                                                                                                                    |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-004                                                                                                                                                           |
| Título                               | Filtros de Busca de Voos                                                                                                                                         |
| Descrição                            | O sistema deve permitir filtrar resultados de voos por preço, horário e número de escalas.                                                                       |
| Origem                               | Experiência do usuário                                                                                                                                           |
| Critérios de verificação e validação | a. O usuário deve aplicar filtros de preço.b. O usuário deve aplicar filtros de horário e escalas.c. O sistema deve atualizar os resultados conforme os filtros. |
| Relacionamento com outros requisitos | a. Aplica-se aos resultados da busca de voos (FR02).                                                                                                             |

| **Campo**                            | **Descrição**                                                                                                                           |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-005                                                                                                                                  |
| Título                               | Visualização de Detalhes do Voo                                                                                                         |
| Descrição                            | O sistema deve mostrar informações detalhadas do voo, como duração, escalas e bagagem incluída.                                         |
| Origem                               | Necessidade do viajante para tomada de decisão                                                                                          |
| Critérios de verificação e validação | a. O usuário deve conseguir acessar uma tela com detalhes do voo.b. Informações como duração e bagagem devem ser exibidas corretamente. |
| Relacionamento com outros requisitos | a. Exibido após a busca de voos (FR02).                                                                                                 |

| **Campo**                            | **Descrição**                                                                                                    |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-006                                                                                                           |
| Título                               | Seleção de Voo e Informações do Passageiro                                                                       |
| Descrição                            | O sistema deve permitir selecionar um voo e informar os dados dos passageiros para realizar a reserva.           |
| Origem                               | Processo de reserva                                                                                              |
| Critérios de verificação e validação | a. O usuário deve selecionar um voo disponível.b. O sistema deve solicitar e armazenar os dados dos passageiros. |
| Relacionamento com outros requisitos | a. Depende da busca de voos (FR02).                                                                              |

| **Campo**                            | **Descrição**                                                                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-007                                                                                                                          |
| Título                               | Adição de Serviços Extras                                                                                                       |
| Descrição                            | O sistema deve permitir que o usuário adicione serviços extras, como bagagem adicional ou escolha de assento.                   |
| Origem                               | Serviços oferecidos pelas companhias aéreas                                                                                     |
| Critérios de verificação e validação | a. O sistema deve permitir selecionar serviços adicionais.b. O valor da reserva deve ser atualizado após a inclusão do serviço. |
| Relacionamento com outros requisitos | a. Realizado durante o processo de reserva (FR06).                                                                              |

| **Campo**                            | **Descrição**                                                                                                                |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-008                                                                                                                       |
| Título                               | Processamento de Pagamento Online                                                                                            |
| Descrição                            | O sistema deve processar pagamentos online para confirmar a reserva do voo.                                                  |
| Origem                               | Processo de compra da plataforma                                                                                             |
| Critérios de verificação e validação | a. O usuário deve informar um método de pagamento válido.b. O sistema deve confirmar a transação com o serviço de pagamento. |
| Relacionamento com outros requisitos | a. Depende da reserva realizada pelo usuário (FR06).                                                                         |

| **Campo**                            | **Descrição**                                                                                                             |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-009                                                                                                                    |
| Título                               | Envio de Confirmação de Reserva                                                                                           |
| Descrição                            | O sistema deve enviar um e-mail de confirmação contendo o código da reserva após a compra ser concluída.                  |
| Origem                               | Processo de atendimento ao cliente                                                                                        |
| Critérios de verificação e validação | a. Após pagamento aprovado, o sistema deve gerar um código de reserva.b. O usuário deve receber um e-mail de confirmação. |
| Relacionamento com outros requisitos | a. Executado após o processamento do pagamento (FR08).                                                                    |

| **Campo**                            | **Descrição**                                                                                                                       |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | FR-010                                                                                                                              |
| Título                               | Cancelamento de Reserva                                                                                                             |
| Descrição                            | O sistema deve permitir o cancelamento de reservas conforme as regras da tarifa associada ao voo.                                   |
| Origem                               | Políticas das companhias aéreas                                                                                                     |
| Critérios de verificação e validação | a. O usuário deve solicitar cancelamento da reserva.b. O sistema deve verificar regras da tarifa antes de confirmar o cancelamento. |
| Relacionamento com outros requisitos | a. Relacionado ao processo de reserva e pagamento (FR06, FR08).                                                                     |

| **Campo**                            | **Descrição**                                                                                                                            |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | NFR-001                                                                                                                                  |
| Título                               | Capacidade de Usuários                                                                                                                   |
| Descrição                            | O sistema deve suportar entre 2.000 e 10.000 usuários ativos por mês.                                                                    |
| Origem                               | Estimativa de uso do sistema                                                                                                             |
| Critérios de verificação e validação | a. Testes de carga devem simular o número esperado de usuários.b. O sistema deve manter desempenho adequado durante o acesso simultâneo. |
| Relacionamento com outros requisitos | a. Afeta funcionalidades de busca de voos (FR02) e reserva (FR06).                                                                       |

| **Campo**                            | **Descrição**                                                                                                                           |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | NFR-002                                                                                                                                 |
| Título                               | Volume de Dados                                                                                                                         |
| Descrição                            | O sistema deve suportar o armazenamento de aproximadamente 20.000 reservas no primeiro ano de operação.                                 |
| Origem                               | Planejamento de crescimento da plataforma                                                                                               |
| Critérios de verificação e validação | a. O banco de dados deve armazenar reservas sem perda de desempenho.b. Testes de inserção de dados devem validar a capacidade prevista. |
| Relacionamento com outros requisitos | a. Relacionado ao armazenamento de reservas (FR06, FR08).                                                                               |

| **Campo**                            | **Descrição**                                                                                                                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | NFR-003                                                                                                                                                                         |
| Título                               | Segurança e Proteção de Dados                                                                                                                                                   |
| Descrição                            | O sistema deve garantir segurança básica, incluindo autenticação de usuários, controle de acesso para administradores e proteção de dados sensíveis.                            |
| Origem                               | Segurança da informação                                                                                                                                                         |
| Critérios de verificação e validação | a. Usuários devem realizar login com usuário e senha.b. Administradores só devem acessar dados de sua própria agência.c. Dados sensíveis devem ser armazenados de forma segura. |
| Relacionamento com outros requisitos | a. Relacionado à gestão de usuários e reservas (FR01, FR06).                                                                                                                    |

| **Campo**                            | **Descrição**                                                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Restrição ID                         | NFR-004                                                                                                                  |
| Título                               | Disponibilidade do Sistema                                                                                               |
| Descrição                            | O sistema deve possuir alta disponibilidade para permitir que usuários pesquisem e comprem passagens a qualquer momento. |
| Origem                               | Necessidade operacional da plataforma                                                                                    |
| Critérios de verificação e validação | a. O sistema deve estar acessível continuamente.b. Monitoramento de uptime deve indicar alta disponibilidade.            |
| Relacionamento com outros requisitos | a. Impacta diretamente a busca de voos (FR02) e reservas (FR06).                                                         |

| **Campo**                            | **Descrição**                                                                                                                      |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | INT-001                                                                                                                            |
| Título                               | Integração com Sistema de Reservas Aéreas                                                                                          |
| Descrição                            | O sistema deve integrar-se a sistemas externos de reservas aéreas para consultar voos disponíveis e confirmar reservas.            |
| Origem                               | Necessidade de acesso a dados de voos                                                                                              |
| Critérios de verificação e validação | a. O sistema deve consultar voos disponíveis em serviços externos.b. O sistema deve confirmar reservas através dessas integrações. |
| Relacionamento com outros requisitos | a. Pesquisa de voos (FR02).b. Reserva de voos (FR06).                                                                              |

| **Campo**                            | **Descrição**                                                                                                          |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | INT-002                                                                                                                |
| Título                               | Integração com Sistema de Pagamento                                                                                    |
| Descrição                            | O sistema deve integrar-se a um serviço externo de pagamento para processar compras de passagens aéreas.               |
| Origem                               | Processo de compra da plataforma                                                                                       |
| Critérios de verificação e validação | a. O sistema deve enviar dados de pagamento para o serviço externo.b. O sistema deve receber confirmação da transação. |
| Relacionamento com outros requisitos | a. Processamento de pagamento (FR08).                                                                                  |

| **Campo**                            | **Descrição**                                                                                                                |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Restrição ID                         | INT-003                                                                                                                      |
| Título                               | Envio de E-mails                                                                                                             |
| Descrição                            | O sistema deve utilizar um serviço externo de e-mail para enviar confirmações de reserva e lembretes de viagem aos usuários. |
| Origem                               | Comunicação com o usuário                                                                                                    |
| Critérios de verificação e validação | a. O sistema deve enviar e-mail após confirmação da reserva.b. O usuário deve receber a confirmação com o código da reserva. |
| Relacionamento com outros requisitos | a. Confirmação de reserva (FR09).                                                                                            |

---
## 4. Análise de Riscos e Mitigação

| **Campo**             | **Descrição**                                                                                           |
| --------------------- | ------------------------------------------------------------------------------------------------------- |
| ID do Risco           | RISCO-001                                                                                               |
| Descrição             | O preço do voo pode mudar entre a pesquisa e a confirmação do pagamento.                                |
| Categoria             | Técnico                                                                                                 |
| Probabilidade         | Média                                                                                                   |
| Impacto               | Alto                                                                                                    |
| Ação de Mitigação     | Verificar novamente o preço do voo no momento da confirmação da reserva antes de processar o pagamento. |
| Plano de Contingência | Informar o usuário sobre a alteração de preço e permitir que ele confirme ou cancele a reserva.         |

| **Campo**             | **Descrição**                                                                             |
| --------------------- | ----------------------------------------------------------------------------------------- |
| ID do Risco           | RISCO-002                                                                                 |
| Descrição             | O assento pode ser vendido por outro canal enquanto o viajante está escolhendo o voo.     |
| Categoria             | Técnico                                                                                   |
| Probabilidade         | Média                                                                                     |
| Impacto               | Alto                                                                                      |
| Ação de Mitigação     | Verificar a disponibilidade do assento no momento da confirmação da reserva.              |
| Plano de Contingência | Notificar o usuário que o voo não está mais disponível e apresentar novas opções de voos. |

| **Campo**             | **Descrição**                                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------------ |
| ID do Risco           | RISCO-003                                                                                                    |
| Descrição             | Dados incorretos dos passageiros podem impedir o embarque.                                                   |
| Categoria             | Operacional                                                                                                  |
| Probabilidade         | Média                                                                                                        |
| Impacto               | Alto                                                                                                         |
| Ação de Mitigação     | Implementar validações de dados no formulário de cadastro de passageiros.                                    |
| Plano de Contingência | Permitir a edição dos dados antes da confirmação final da reserva e alertar o usuário sobre possíveis erros. |

| **Campo**             | **Descrição**                                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| ID do Risco           | RISCO-004                                                                                                                |
| Descrição             | Diferenças nas regras de cancelamento e reembolso entre companhias aéreas podem causar erros na aplicação das políticas. |
| Categoria             | Externo                                                                                                                  |
| Probabilidade         | Média                                                                                                                    |
| Impacto               | Alto                                                                                                                     |
| Ação de Mitigação     | Implementar regras configuráveis de cancelamento associadas a cada companhia aérea ou tarifa.                            |
| Plano de Contingência | Encaminhar o caso para análise manual da agência responsável ou suporte ao cliente.                                      |
