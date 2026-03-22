## 1. Introdução

Este documento tem como objetivo apresentar uma visão geral do sistema a ser desenvolvido, descrevendo seus objetivos, motivação e proposta de solução. A Lokei é um projeto de construção de um novo software. Trata-se de um sistema multicliente e sem vínculo com cliente externo específico, desenvolvido para atender a um problema real do cotidiano. Atualmente, o projeto não possui fins lucrativos. 

A motivação surgiu da necessidade recorrente de utilizar ferramentas para atividades momentâneas como uma furadeira para fixar um quadro e situações nas quais a compra do equipamento não é financeiramente a melhor opção. Ao mesmo tempo, muitas pessoas possuem ferramentas paradas que poderiam gerar uma renda extra. A Lokei tem como propósito conectar essas duas partes de forma simples, acessível e confiável.

## 2. Contexto de Negócio

O modelo atual de acesso a ferramentas é baseado na posse definitiva e individual. Quando uma pessoa precisa de uma ferramenta específica, suas opções geralmente são: Comprar a ferramenta o que gera um alto custo para quem vai usar para uma atividade momentânea, pedir emprestado, mas se limita à rede de contatos, contratar um profissional, no entanto gera ainda mais gastos se comparado ao comprar uma ferramenta e alugar em lojas físicas.
Ferramentas se tornam caras demais considerando o período de uso, resultando no desuso após a utilização. A população urbana é o principal mercado-alvo desse sistema pois ele depende do acesso à internet e nessas regiões é onde é realizada a maior parte de pequenas manutenções domésticas. Para relevar a importância desse problema foi realizado uma pesquisa com 20 participantes:

- **78%** precisaram de uma ferramenta que não possuíam nos últimos 12 meses;

- Ferramentas mais citadas:
  - Furadeira (57%)
  - Parafusadeira (29%)
  - Lixadeira (7%)

Diante da necessidade:
- 43% pediram emprestado;
- 21% desistiram da tarefa;
- 14% compraram;
- 14% contrataram profissional.

Entre os que compraram:
- 100% utilizaram apenas mais 1 ou 2 vezes.

Entre os que pediram emprestado:
- 43% relataram constrangimento.

Quanto ao interesse em um serviço de aluguel:
- 54% atribuíram nota 4 ou 5 (escala de 1 a 5).

Esses dados reforçam a viabilidade da solução proposta.

### Benchmarking

| Solução | Pontos Fortes | Pontos Fracos | Oportunidades |
|---------|---------------|---------------|--------------|
| **OLX** | Grande base de usuários | Foco principal em vendas | Criar sistema especializado em aluguel com avaliação |
| **Facebook Marketplace** | Alto alcance e facilidade de anúncio | Ausência de mediação e segurança específica | Implementar sistema estruturado de confiança |
| **Casa do Construtor** | Estrutura profissional consolidada | Não permite modelo P2P | Adotar modelo peer-to-peer |
| **Peerby** | Conceito semelhante | Não atua no Brasil | Explorar lacuna no mercado nacional |

## 3. Posicionamento

### 3.1 Declaração do Problema

| Elemento | Descrição |
|----------|------------|
| **O problema de** | Falta de opções seguras e práticas para aluguel pontual de ferramentas |
| **Afeta** | Pessoas que precisam de ferramentas temporariamente e proprietários com equipamentos ociosos |
| **Impacto** | Gasto desnecessário e desperdício de recursos |
| **Solução ideal deveria** | Conectar usuários com segurança, logística facilitada e garantia patrimonial |

### 3.2 Declaração da Visão do Software

| Elemento | Descrição |
|----------|------------|
| **Para** | Pessoas que precisam alugar ferramentas e proprietários que desejam gerar renda |
| **Que** | Buscam praticidade, segurança e logística simplificada |
| **O** | Lokei |
| **É um** | Marketplace de aluguel de ferramentas |
| **Que** | Conecta pessoas de forma prática e segura |
| **Diferente de** | OLX, Facebook e lojas físicas |
| **Nosso produto** | Foca em aluguel estruturado, pagamento interno, entrega por parceiros e proteção patrimonial |

## 4. Partes Interessadas

| Nome | Descrição | Responsabilidades |
|------|-----------|-------------------|
| Locatários | Usuários que alugam ferramentas | Buscar, pagar, utilizar corretamente e registrar devolução |
| Locadores (PF) | Pessoas físicas | Cadastrar ferramentas e gerenciar disponibilidade |
| Locadores (Empresas) | Lojas | Gerenciar inventário profissional |
| Administradores | Equipe interna | Moderação, mediação e suporte |
| Parceiros Logísticos | Transportadores | Realizar entrega segura |

## 5. Visão Geral do Produto

### 5.1 Funcionalidades

| Necessidade | Funcionalidade | Prioridade |
|------------|---------------|-----------|
| Pessoas interessadas em alugar ou anunciar ferramentas precisam se registrar na plataforma para realizar transações com segurança | Cadastro e autenticação de usuários | Alta |
| Proprietários de ferramentas ociosas precisam divulgá-las para que possam ser encontradas e alugadas por outras pessoas | Cadastro e gerenciamento de anúncios de ferramentas | Alta |
| Pessoas que precisam de uma ferramenta para uso pontual precisam encontrar rapidamente o que está disponível próximo a elas | Busca e filtragem de anúncios por nome, categoria e localização | Alta |
| O locatário precisa de informações suficientes sobre a ferramenta e o anunciante antes de tomar a decisão de alugar | Visualização da página de detalhes do anúncio | Alta |
| O locatário precisa reservar uma ferramenta por um período específico, garantindo sua disponibilidade nas datas desejadas | Solicitação de aluguel com seleção de período | Alta |
| O anunciante precisa ter controle sobre quem utiliza sua ferramenta, podendo aceitar ou recusar pedidos de aluguel | Gerenciamento de solicitações de aluguel pelo anunciante | Alta |
| Ambas as partes precisam acompanhar o andamento dos aluguéis em que estão envolvidas | Painel de acompanhamento de aluguéis por status | Alta |
| Após a conclusão de um aluguel, as partes precisam registrar sua experiência para ajudar a comunidade a identificar usuários confiáveis | Avaliação mútua entre locatário e anunciante ao final do aluguel | Alta |
| O locatário precisa de um meio seguro e rastreável para pagar pelo aluguel, e o anunciante precisa ter garantia de recebimento antes de ceder sua ferramenta | Processamento de pagamento do aluguel entre locatário e anunciante | Alta |
| As partes precisam combinar detalhes práticos do aluguel — como local e horário de entrega — de forma direta e registrada dentro da plataforma | Chat entre locatário e anunciante vinculado ao aluguel | Alta |
| O locatário precisa receber a ferramenta no local combinado e devolvê-la ao término do período, sem depender de acordos informais fora da plataforma | Gerenciamento da logística de entrega e devolução da ferramenta | Média |

### 5.2 Requisitos Não Funcionais

| Requisito não funcional | Prioridade |
|------------------------|-----------|
| O sistema deve ser disponibilizado como aplicação web, acessível por navegador, sem necessidade de instalação pelo usuário | Alta |
| O sistema deve estar em conformidade com a Lei Geral de Proteção de Dados (LGPD) | Alta |
| O sistema deve retornar resultados de busca de ferramentas em até 2 segundos para bases de até 500 anúncios ativos | Alta |
| O sistema deve suportar até 100 usuários simultâneos sem degradação perceptível de desempenho | Média |
| O sistema deve preservar os dados de aluguéis e avaliações em caso de falha, sem perda de registros | Alta |
| O sistema deve ser responsivo, adaptando seu layout para uso em diversos dispositivos | Alta |
| O sistema deve apresentar mensagens de erro em linguagem clara | Média |
| O sistema deve armazenar senhas de usuários de forma criptografada | Alta |
| O sistema deve encerrar sessões automaticamente após período de inatividade | Média |
