## 1. Introdução

Este documento descreve os requisitos para o desenvolvimento do sistema **Lokei**, uma aplicação que conecta pessoas que precisam de ferramentas temporariamente e proprietários com equipamentos ociosos.

### Definições, Acrônimos e Abreviações
- **DRS:** Documento de Requisitos de Software  
- **RN:** Regra de Negócio  
- **RNF:** Requisito Não Funcional  

Para a elaboração dos requisitos do sistema, primeiramente, foi feito uma avaliação do mercado atual. Posteriormente foi realizado uma pesquisa com usuários para relevar a importância do problema e validar o interesse no serviço. A visão geral do produto e como se deu a identificação do problema e solução pode ser consultado no [documento de visão](https://github.com/Dev-Rhuan/Lokei-project/wiki/Documento-de-Vis%C3%A3o).

---

## 2. Visão geral dos requisitos funcionais

O projeto utiliza **Histórias de Usuário**.

| ID | Título | Valor de Negócio | Prioridade | Estimativa | Dependência |
|----|--------|------------------|-----------|------------|-------------|
| HU-01 | Cadastro e autenticação de usuários | Alto |  |  | Nenhuma |
| HU-02 | Cadastro e gerenciamento de anúncios | Alto |  |  | US-001 |
| HU-03 | Busca e filtragem de anúncios | Alto |  |  | US-002 |
| HU-04 | Visualização da página de detalhes | Alto |  |  | US-002 |
| HU-05 | Solicitação de aluguel com seleção de período | Alto |  |  | US-001, US-004 |
| HU-06 | Gerenciamento de solicitações de aluguel | Alto |  |  | US-005 |
| HU-07 | Processamento de pagamento | Alto |  |  | US-006 |
| HU-08 | Painel de acompanhamento de aluguéis | Alto |  |  | US-006 |
| HU-09 | Chat vinculado ao aluguel | Alto |  |  | US-006 |
| HU-10 | Avaliação mútua ao final do aluguel | Alto |  |  | US-007 |
| HU-11 | Gerenciamento da logística de entrega | Alto |  |  | US-007 |

---

## 3. Especificação dos requisitos funcionais

<details>
<summary><strong>HU01 - Cadastro e autenticação de usuários</strong></summary>

**Descrição:** Como um novo usuário (locador/locatário), quero me cadastrar e fazer login na plataforma para que eu possa alugar ou anunciar ferramentas.

**Critérios de aceite:**
- UC-01: Dado que sou um usuário com dados validos, quando eu preencho o formulário de cadastro e envio, então minha conta é criada, e sou direcionado a página de login do sistema. 
- UC-02: Dado que sou um usuário tentando me cadastrar, quando informo um e-mail que já possui conta no sistema, então o sistema exibe a mensagem de erro e o cadastro não é concluído.
- UC-03: Dado que sou um usuário já cadastrado, quando informo meu e-mail e senha corretos então sou autenticado e redirecionado para a página inicial.
- UC-04: Dado que sou um usuário já cadastrado, quando informo minha senha errada ou esqueço, então o sistema exibe mensagem de erro e deve conter a opção de recuperar senha.
</details>

<details>
<summary><strong>HU02 - Busca e filtragem de anúncios</strong></summary>
 
**Descrição:** Como um locatário, quero buscar ferramentas por nome, categoria e localização, para que eu encontre rapidamente o equipamento ideal próximo a mim.

**Critérios de aceite:**
- UC-01: Dado que estou na página inicial, quando digito "Furadeira" na barra de busca, então o sistema exibe uma lista de anúncios ativos cujo título ou descrição contenha a palavra "Furadeira".
- UC-02: Dado que procuro por uma ferramenta, quando digito um termo que não possui nenhum anúncio ativo correspondente, então o sistema exibe a mensagem informando que nenhuma ferramenta foi encontrada. 
</details>

<details>
<summary><strong>HU03 - Visualização da página de detalhes</strong></summary>

**Descrição:** Como um locatário, quero visualizar todos os detalhes de um anúncio (fotos, descrição, preço e perfil do locador) para que eu tenha informações suficientes antes de tomar a decisão de alugar.

**Critérios de aceite:**
- UC-01: Dado que encontrei uma "Furadeira" na busca, quando clico no anúncio, então sou redirecionado para a página de detalhes exibindo as fotos, descrição, preço da diária e a avaliação do locador.
- UC-02: Dado que estou na página de detalhes, quando verifico o calendário da ferramenta, então visualizo as datas que já estão bloqueadas por outros aluguéis.
</details>

<details>
<summary><strong>HU04 - Solicitação de aluguel com seleção de período</strong></summary>

**Descrição:** Como um locatário, quero solicitar a reserva de uma ferramenta selecionando as datas de início e fim, para garantir sua disponibilidade no período em que preciso.

**Critérios de aceite:**
- UC-01: Dado que estou na página de detalhes, quando seleciono um período de 3 dias disponíveis e clico em "Solicitar", então um pedido é enviado ao locador e o status da solicitação fica "Pendente".
- UC-02: Dado que tento selecionar datas, quando escolho um dia que já está reservado por outro usuário, então o sistema bloqueia a ação.  
</details>

<details>
<summary><strong>HU05 - Gerenciamento de solicitações de aluguel</strong></summary>

**Descrição:** Como um locador, quero aceitar ou recusar solicitações de aluguel recebidas, para que eu tenha controle sobre quem utiliza a minha ferramenta

**Critérios de aceite:**
- UC-01: Dado que recebi um pedido de aluguel, quando clico em "Aceitar", então o status muda para "Aguardando Pagamento" e o locatário recebe uma notificação.
- UC-02: : Dado que recebi um pedido, quando seleciono "Recusar" e informo o motivo, então a solicitação é cancelada e as datas voltam a ficar livres no calendário do anúncio.
</details>

<details>
<summary><strong>HU06 - Processamento de pagamento</strong></summary>
 
**Descrição:** Como um locatário, quero realizar o pagamento do aluguel de forma segura pela plataforma, para que a reserva seja confirmada e o locador tenha garantia de recebimento.

**Critérios de aceite:**
- UC-01: Dado que minha solicitação foi aceita, quando realizo o pagamento com cartão de crédito válido, então a transação é processada, o status do aluguel muda para "Confirmado". 
</details>

<details>
<summary><strong>HU07 - Painel de acompanhamento de aluguéis</strong></summary>

**Descrição:** Como um usuário (locatário/locador), quero visualizar um painel com meus aluguéis organizados por status, para que eu possa acompanhar de forma clara o andamento de cada transação.

**Critérios de aceite:**
- UC-01: Dado que acesso a área logada, quando clico em "Meus Aluguéis", então visualizo listas separadas por "Pendentes", "Confirmados", "Em andamento" e "Concluídos".
</details>

<details>
<summary><strong>HU08 - Chat vinculado ao aluguel</strong></summary>

**Descrição:** Como um usuário envolvido em um aluguel, quero trocar mensagens com a outra parte dentro da plataforma, para combinar detalhes práticos sem precisar usar meios de contato externos.

**Critérios de aceite:**
- UC-01: Dado que tenho um aluguel "Confirmado", quando acesso a página da reserva, então posso abrir o chat e enviar mensagens que ficam salvas no histórico.
- UC-02: Dado que recebo uma mensagem no chat do aluguel, quando eu não estiver com a tela aberta, então recebo uma notificação visual no painel do Lokei. 
</details>

<details>
<summary><strong>HU09 - Avaliação mútua ao final do aluguel</strong></summary>

**Descrição:** Como um usuário (locatário/locador), quero avaliar a outra parte com uma nota e comentário após a devolução, para ajudar a manter a confiança e a segurança da comunidade.

**Critérios de aceite:**
- UC-01: Dado que um aluguel atingiu o status "Concluído", quando acesso ao sistema, então sou alertado para deixar uma nota (1 a 5) e um comentário obrigatório sobre a experiência.
- UC-02: Dado que recebi uma avaliação, quando ela é salva pelo sistema, então a minha média geral de estrelas no perfil é recalculada e atualizada.  
</details>

<details>
<summary><strong>HU10 - Gerenciamento da logística de entrega</strong></summary>

**Descrição:** Como um locatário, quero optar pela entrega por meio de parceiros logísticos, para não precisar me deslocar fisicamente para retirar ou devolver a ferramenta.

**Critérios de aceite:**
- UC-01: Dado que estou solicitando o aluguel, quando escolho a opção "Entrega", então o sistema calcula automaticamente o valor do frete baseado no endereço e o adiciona ao valor total.
- UC-02: Dado que o aluguel está em andamento, quando o entregador parceiro retira a ferramenta, então o sistema atualiza o status para "Em trânsito". 
</details>

---

## 4. Lista de regras de negócio

<details>
<summary><strong>RN-001 - Período mínimo de aluguel</strong></summary>

**Descrição:** O período de aluguel de qualquer ferramenta não pode ser inferior a 1 dia.  
**Fonte/autoridade:** Política de Locação  
**Impacto:** US-05 Solicitação de aluguel com seleção de período  
</details>

<details>
<summary><strong>RN-002 – Período máximo de aluguel</strong></summary>

**Descrição:** O período máximo de aluguel de qualquer ferramenta não pode exceder o limite de 30 dias contínuos.  
**Fonte/autoridade:** Política de Locação  
**Impacto:** US-05 Solicitação de aluguel com seleção de período  
</details>

<details>
<summary><strong>RN-003 – Retenção de Taxa da Plataforma e Repasse</strong></summary>

**Descrição:** A plataforma deve reter uma taxa de 15% sobre o valor total do aluguel pela conexão entre os usuários, repassando os 85% restantes de forma integral para o locador.  
**Fonte/autoridade:** Modelo de Monetização  
**Impacto:** US-07 Processamento de pagamento  
</details>

<details>
<summary><strong>RN-004 – Prazo para Cancelamento de Aluguel</strong></summary>

**Descrição:** O cancelamento de um aluguel deve ser efetuado com antecedência no prazo máximo de até 24 horas após a confirmação da reserva.  
**Fonte/autoridade:** Política de Cancelamento  
**Impacto:** US-06 Gerenciamento de solicitações de aluguel; US-08 Painel de acompanhamento de aluguéis  
</details>

<details>
<summary><strong>RN-005 – Tempo de Expiração da Reserva</strong></summary>

**Descrição:** A reserva de uma ferramenta deve ser mantida por um período máximo de 30 minutos aguardando o pagamento. Caso o pagamento não seja efetuado neste prazo, a reserva é cancelada automaticamente pelo sistema.  
**Fonte/autoridade:** Regras de Transação  
**Impacto:** US-07 Processamento de pagamento; US-05 Solicitação de aluguel com seleção de período  
</details>

<details>
<summary><strong>RN-006 – Multiplicidade de Papéis do Usuário</strong></summary>

**Descrição:** Um mesmo usuário cadastrado no sistema pode atuar simultaneamente nos papéis de locador (ofertando ferramentas) e locatário (alugando ferramentas).  
**Fonte/autoridade:** Política de Contas  
**Impacto:** US-01 Cadastro e autenticação de usuários; US-08 Painel de acompanhamento de aluguéis  
</details>

<details>
<summary><strong>RN-007 – Termo de Zelo pela Ferramenta</strong></summary>

**Descrição:** O sistema deve disponibilizar um "Termo de zelo pela ferramenta" estabelecendo os cuidados e responsabilidades sobre o equipamento, que deve estar acessível durante o processo de aluguel.  
**Fonte/autoridade:** Termos de Uso e Responsabilidade  
**Impacto:** US-05 Solicitação de aluguel com seleção de período; US-04 Visualização da página de detalhes  
</details>

---

## 5. Lista de requisitos não funcionais

<details>
<summary><strong>RNF-001 – Desempenho: Tempo de Resposta de Busca</strong></summary>

**Descrição:** O sistema deve retornar resultados de busca de ferramentas em até 2 segundos para bases de até 500 anúncios ativos.  
**Classificação:** Eficiência de desempenho  
**Método de verificação:** Teste de carga simulando buscas no banco de dados  
**Critério de aceitação:** Relatório de testes demonstra tempo de resposta ≤ 2s no percentil 90 das requisições  
</details>

<details>
<summary><strong>RNF-002 – Segurança: Conformidade com a LGPD</strong></summary>

**Descrição:** O sistema deve estar em conformidade com a Lei Geral de Proteção de Dados (LGPD) no tratamento dos dados dos usuários.  
**Classificação:** Segurança  
**Método de verificação:** Auditoria de segurança e revisão dos termos de consentimento  
**Critério de aceitação:** Todos os dados sensíveis possuem termo de consentimento aceito e políticas de anonimização ou exclusão validadas pela auditoria  
</details>

<details>
<summary><strong>RNF-003 – Eficiência: Suporte a Usuários Simultâneos</strong></summary>

**Descrição:** O sistema deve suportar até 100 usuários simultâneos acessando e realizando transações sem degradação perceptível de desempenho.  
**Classificação:** Eficiência de desempenho  
**Método de verificação:** Teste de estresse usando ferramenta como JMeter com perfil de 100 usuários virtuais  
**Critério de aceitação:** O tempo de carregamento das páginas não deve ultrapassar 3 segundos e a taxa de falha deve ser de 0% sob a carga máxima  
</details>

<details>
<summary><strong>RNF-004 – Portabilidade e Usabilidade: Aplicação Web Responsiva</strong></summary>

**Descrição:** O sistema deve ser disponibilizado como aplicação web, sem necessidade de instalação, e ser responsivo, adaptando seu layout para uso em diversos dispositivos (celulares, tablets e desktops).  
**Classificação:** Portabilidade e Usabilidade  
**Método de verificação:** Teste de interface em múltiplos navegadores e resoluções de tela  
**Critério de aceitação:** A interface se adapta corretamente e mantém 100% das funcionalidades operacionais em resoluções mobile até monitores desktop  
</details>

<details>
<summary><strong>RNF-005 – Usabilidade: Mensagens de Erro Claras</strong></summary>

**Descrição:** O sistema deve apresentar mensagens de erro em linguagem clara, evitando jargões técnicos para os usuários.  
**Classificação:** Usabilidade  
**Método de verificação:** Teste de usabilidade focado em fluxos de erro (ex: falha no pagamento ou omissão de campos obrigatórios)  
**Critério de aceitação:** Pelo menos 85% dos usuários testados compreendem a causa do erro e sabem como corrigi-lo  
</details>

<details>
<summary><strong>RNF-006 – Segurança: Criptografia de Senhas</strong></summary>

**Descrição:** O sistema deve armazenar senhas de todos os usuários de forma criptografada.  
**Classificação:** Segurança  
**Método de verificação:** Auditoria de banco de dados e testes de segurança automatizados  
**Critério de aceitação:** Nenhuma senha legível ou descriptografável é encontrada nas tabelas do banco de dados  
</details>