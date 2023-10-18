# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ 
# ESCOLA POLITÉCNICA


Processo de compras no mercado 


## Equipe (engenheiro e desenvolvedores):		
   Prof. Radamés Pereira
   Estudante. Willian Lucas Soares 

	
### Chapecó, 15 de outubro de 2023.


# 1. Introdução
## 1.1	Resumo do Projeto

O projeto de código para o processo de compras em um mercado propõe a criação de um sistema eficiente e simplificado para aquisição de produtos. Inspirado nas funcionalidades de um Sistema Gerenciador de Agendamentos, o sistema de compras visa facilitar a experiência dos clientes, oferecendo uma interface amigável e acessível em diferentes dispositivos. Por meio de funcionalidades de pesquisa e visualização, os usuários podem encontrar facilmente os itens desejados, revisar suas escolhas e finalizar as compras de forma conveniente.

 

## 1.2	Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software)
O desenvolvimento do Sistema Gerenciador de Agendamentos utilizará as seguintes tecnologias e ferramentas:

Linguagem de Programação: Node.js e TypeScript serão as linguagens principais para o desenvolvimento, proporcionando um código mais robusto e de fácil manutenção.
Framework de Front-End: Vue.js será empregado para criar a interface do sistema, aproveitando sua capacidade de construir interfaces de usuário interativas.
Framework de Back-End: Express.js será utilizado como o framework do lado do servidor para facilitar o desenvolvimento das API's e lógica de negócios.
Banco de Dados: O PostgreSQL será o sistema de gerenciamento de banco de dados escolhido para armazenar e gerenciar os dados do sistema.
Ferramentas de Desenvolvimento: Para a gestão do código-fonte e colaboração entre a equipe, serão usadas ferramentas de controle de versão, como Git e GitHub.

## 1.3	Os usuários do Processo de Compras em um Mercado terão a facilidade de acessar a plataforma a partir de uma variedade de dispositivos, como computadores, tablets e smartphones. Eles poderão utilizar o sistema por meio de navegadores da web em computadores de mesa, bem como em dispositivos móveis, garantindo flexibilidade e acessibilidade para todos os usuários.

Além disso, o sistema será projetado para ser compatível com os principais sistemas operacionais, abrangendo Windows, macOS, Linux, Android e iOS. Isso permitirá que os usuários desfrutem da funcionalidade completa do sistema, independentemente do dispositivo que estejam utilizando.

## 1.5	Perspectiva do produto

### 1.5.1	Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
O projeto terá diversos modos de operação, permitindo flexibilidade de acesso e uso. Estes modos incluem:

Front-End Web: Os usuários poderão acessar o sistema a partir de navegadores web em seus dispositivos, seja em computadores ou dispositivos móveis.
Aplicativo Móvel: Está prevista a disponibilização de um aplicativo móvel para sistemas Android e iOS, proporcionando uma experiência otimizada em dispositivos móveis.
Acesso Stand-Alone: O sistema também será acessível de forma autônoma, não exigindo necessariamente uma conexão constante à internet para funcionalidade básica. Os dados podem ser sincronizados quando a conexão estiver disponível.

## 1.6	Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
O Processo de Compras em um Mercado desempenhará as seguintes funções principais:

R1.1 - Gestão e Modificação de Pedidos: Os usuários devem ser capazes de criar e modificar pedidos de forma intuitiva e eficiente no sistema de compras.
R1.2 - Atribuição de Fornecedores e Inventário: O sistema deve permitir a alocação de fornecedores e controle de inventário para os pedidos e produtos relacionados.
R1.3 - Alertas e Notificações de Pedido: Os usuários devem receber alertas e notificações sobre o status dos pedidos, incluindo confirmações de entrega e atualizações de estoque.
R1.4 - Integração com Sistemas de Gerenciamento de Estoque: O sistema deve ser capaz de sincronizar com sistemas de gerenciamento de estoque existentes para garantir uma visão precisa dos níveis de inventário e demanda.
R1.5 - Visualização e Busca de Produtos: Os usuários devem ser capazes de visualizar o catálogo de produtos e buscar por itens específicos, levando em consideração preços, disponibilidade e especificações.
R1.6 - Detecção de Conflitos de Pedido: O sistema deve ajudar na detecção de conflitos potenciais, como atrasos na entrega, pedidos duplicados ou problemas de disponibilidade de produtos, facilitando a resolução proativa de problemas.

## 1.7	Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
As características dos usuários esperados para o Sistema Gerenciador de Agendamentos variarão, incluindo:

Cargo ou Função: Os usuários podem ser profissionais de diversos campos, como executivos, médicos, professores, estudantes, etc.
Permissão de Acesso: A permissão de acesso pode variar, com alguns usuários tendo privilégios administrativos e outros apenas de visualização e edição de suas agendas.
Frequência de Uso: A frequência de uso pode variar de uso diário a esporádico, dependendo das necessidades dos usuários.
Nível de Instrução: Os usuários podem variar desde níveis de ensino médio até doutorado.
Proficiência no Processo de Negócio: A proficiência no uso do sistema pode variar de iniciantes a especialistas no gerenciamento de agendas.
Proficiência em Informática: Os usuários podem ter diferentes níveis de habilidade em tecnologia da informação, desde iniciantes até especialistas em informática.

### 2.2.1	Diagramas de casos de uso (Modelo UML de Casos de Uso)

![Screenshot_1](https://github.com/WillianSoaa/EngSoftl/assets/147007877/740fe5c0-5ed1-442d-b43b-003129eb8833)
@startuml

|Cliente|
start
:Planejamento das Compras;
:Deslocamento até o Mercado;
|Mercado|
:Entrada no Mercado;
:Obtenção de Carrinho de Compras;
while (Navegação pelos Corredores) is (Itens a comprar) do (sim)
    :Selecionar Item;
    :Comparar Preços e Marcas;
    :Adicionar Produto ao Carrinho;
    :Listar Item no Aplicativo;
    :Consultar Ofertas e Promoções;
    if (Necessário fazer decisões de última hora?) then (sim)
        :Pausar para Decisões;
    endif
endwhile
:Conclusão das Compras;
|Caixa|
:Passagem pelo Caixa;
:Escaneamento de Produtos;
:Pagamento;
:Embalagem dos Produtos;
:Recebimento do Comprovante;
|Mercado|
:Saída do Mercado;
end
:Retorno para Casa;
:Desembalagem e Armazenamento;
:Utilização dos Produtos;
|Cliente|
stop

@enduml





![part1](https://github.com/WillianSoaa/EngSoftl/assets/147007877/3707ce74-aeab-4c4c-bd5a-c000fb8c422a)
@startuml
title Modificar Pedido

|Cliente|
start
:Visualizar Pedidos;
:Selecionar Pedido;
if (Pedido Selecionado?) then (sim)
  :Modificar Detalhes do Pedido;
  if (Modificações Concluídas?) then (sim)
    :Confirmar Modificações;
  else (não)
    :Descartar Modificações;
  endif
else (não)
  :Selecionar Novo Pedido;
endif
|Cliente|
stop
@enduml

![part2](https://github.com/WillianSoaa/EngSoftl/assets/147007877/32fc793d-71a8-40b8-9be0-ae6546b9e48f)

@startuml
title Adicionar ao Carrinho

|Cliente|
start
:Buscar Produto;
if (Produto Encontrado?) then (sim)
  :Adicionar ao Carrinho;
  if (Outros Produtos Desejados?) then (sim)
    repeat
      :Buscar Outro Produto;
      if (Produto Encontrado?) then (sim)
        :Adicionar ao Carrinho;
      endif
    repeat while (Outros Produtos Desejados?)
  endif
endif
|Cliente|
stop
@enduml

![part3n](https://github.com/WillianSoaa/EngSoftl/assets/147007877/cf0c315c-09c4-4c27-982c-8909bed79243)
@startuml
title Buscar Produtos

|Cliente|
start
:Iniciar Pesquisa;
:Inserir Palavras-chave;
if (Resultados Encontrados?) then (sim)
  :Exibir Resultados;
  if (Produto Desejado?) then (sim)
    :Visualizar Detalhes do Produto;
  else (não)
    :Refinar Pesquisa;
  endif
else (não)
  :Exibir Mensagem de Não Encontrado;
endif
|Cliente|
stop
@enduml





### 2.2.2	Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)
Nesta seção, descreveremos os fluxos dos casos de uso para o Processo de Compras em um Mercado.

Diagrama de Atividades:
O diagrama de atividades representa o fluxo de trabalho ou o conjunto de ações que um usuário ou sistema segue para realizar uma tarefa ou função específica. Neste contexto do Processo de Compras em um Mercado, o diagrama de atividades demonstra o processo que um usuário segue ao interagir com o sistema para gerenciar seus compromissos e eventos.

Start (Início): Iniciar Processo de Compras: O processo começa com a iniciativa do usuário em buscar produtos para comprar no mercado.

Adicionar ao Carrinho: Esta ação permite ao usuário adicionar itens desejados ao carrinho de compras para uma possível aquisição.

Modificar Pedido: Se o usuário precisa ajustar detalhes de um pedido existente, o sistema permite modificações, como alterar a quantidade de produtos ou ajustar as preferências de entrega.

Cancelar Pedido: Se necessário, o usuário pode cancelar pedidos que não sejam mais necessários, com a opção de reembolso, se aplicável.

Receber Notificações e Lembretes: O sistema envia notificações e lembretes aos usuários para mantê-los informados sobre os produtos de sua preferencia. 

Receber Atualizações de Pedido: O sistema fornece atualizações e notificações ao usuário sobre o status do pedido, como confirmações de pagamento, envio e entrega.

Buscar Produtos: Os usuários têm a capacidade de pesquisar produtos específicos no catálogo do mercado, facilitando a localização de itens desejados.

Personalizar Preferências de Compra: Os usuários podem personalizar suas preferências de compra, como métodos de pagamento preferidos, opções de entrega e configurações de notificação.

Evitar Conflitos de Estoque: O sistema verifica automaticamente a disponibilidade de estoque dos produtos e notifica os usuários se algum item selecionado estiver esgotado ou indisponível.
