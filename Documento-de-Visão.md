## 1. Introdução

Este documento tem como objetivo apresentar uma visão geral do sistema a ser desenvolvido, descrevendo seus objetivos, motivação e proposta de solução.

A **Lokei** é um projeto de construção de um novo software do tipo *marketplace*. Trata-se de um sistema multicliente, sem vínculo com cliente externo específico, desenvolvido para atender a um problema real identificado no cotidiano. Atualmente, o projeto não possui fins lucrativos.

A motivação surgiu da necessidade recorrente de utilizar ferramentas para atividades momentâneas como uma furadeira para fixar um quadro e situações nas quais a compra do equipamento não é financeiramente a melhor opção. Ao mesmo tempo, muitas pessoas possuem ferramentas paradas que poderiam gerar uma renda extra.

A Lokei tem como propósito conectar essas duas partes de forma simples, acessível e confiável.

---

## 2. Contexto de Negócio

O modelo tradicional de acesso a ferramentas é baseado na posse definitiva e individual. Quando uma pessoa precisa de uma ferramenta específica, suas opções geralmente são:

- Comprar a ferramenta (alto custo para uso pontual);
- Pedir emprestado (limitado à rede de contatos);
- Contratar um profissional (custo ainda maior);
- Alugar em lojas físicas (nem sempre próximas).

Ferramentas se tornam caras de mais considerando o período de uso, resultando no desuso após a utilização.

A população urbana é o principal mercado-alvo desse sistema pois ele depende do acesso a internet e nessas regiões é onde é realizada a maior parte de pequenas manutenções domesticas. Para relevar a importância desse problema foi realizado uma pesquisa com 20 participantes:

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

---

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

---

## 4. Partes Interessadas

| Nome | Descrição | Responsabilidades |
|------|-----------|-------------------|
| Locatários | Usuários que alugam ferramentas | Buscar, pagar, utilizar corretamente e registrar devolução |
| Locadores (PF) | Pessoas físicas | Cadastrar ferramentas e gerenciar disponibilidade |
| Locadores (Empresas) | Lojas | Gerenciar inventário profissional |
| Administradores | Equipe interna | Moderação, mediação e suporte |
| Parceiros Logísticos | Transportadores | Realizar entrega segura |

---

## 5. Visão Geral do Produto

### 5.1 Funcionalidades

| Necessidade | Funcionalidade | Prioridade |
|------------|----------------|------------|
| Acesso seguro | Cadastro e autenticação | Alta |
| Disponibilizar ferramentas | CRUD de anúncios | Alta |
| Encontrar ferramentas | Busca por geolocalização | Alta |
| Comunicação | Chat interno | Média |
| Segurança | Upload de fotos + seguro | Alta |
| Reputação | Avaliações | Média |

---

### 5.2 Requisitos Não Funcionais

| Requisito | Prioridade |
|-----------|------------|
| Responsividade | Alta |
| Segurança de dados e pagamentos | Alta |
| Desempenho no upload de imagens | Média |
