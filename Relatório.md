# Introdução
Este relatório documenta o desenvolvimento do sistema Avalia Simples, realizado no âmbito da disciplina de Projeto Final de Programação. O Avalia Simples foi projetado com o objetivo de analisar documentos e identificar aqueles com melhor clareza e compreensão para os usuários. O sistema é composto por duas partes principais: uma voltada para os usuários, onde são respondidas perguntas sobre seu perfil e a compreensão do documento; e outra para os avaliadores, que atribuem notas às respostas fornecidas. Esse processo visa fornecer insumos para auxiliar redatores de textos jurídicos na adoção de uma linguagem simples, para que o texto seja acessível e de fácil entendimento para o leitor, promovendo uma comunicação mais eficaz.

# Descrição e Objetivos gerais do Sistema
A adoção de uma linguagem simples em documentos jurídicos e administrativos é uma prática cada vez mais valorizada, pois permite aumentar o entendimento dos leitores sobre conteúdos técnicos e especializados. Contudo, a avaliação de documentos para verificar se estão em linguagem simples ainda carece de ferramentas que tornem esse processo mais fácil e eficaz para avaliadores.

Pensando nisso, o sistema "Avalia Simples" foi desenvolvido para auxiliar na avaliação de documentos, verificando a compreensão do leitor. Consiste em uma ferramenta de avaliação de documentos voltada para a análise qualitativa e quantitativa de questionários. Sua principal função é permitir o gerenciamento completo de questionários associados a documentos em PDF e a avaliação detalhada das respostas fornecidas pelos usuários. 

O sistema permite a criação, organização e avaliação de questionários por meio de:

1. Cadastro de Conteúdo e Estrutura:
    - Permite o cadastro de perguntas sobre o perfil do usuário. (ainda sem interface)
    - Criação de questionários com listas de PDFs e perguntas associados, nome e controle de abertura/fechamento de  para respostas. (ainda sem interface)

2. Navegação e Respostas dos Usuários:
    - Usuários podem responder questionários abertos e navegar entre diferentes questionários, acessando um PDF aleatório associado a cada um.
    - As respostas ficam organizadas por perfil do usuário, permitindo uma análise segmentada.

3. Avaliação:
    - Avaliadores acessam uma tabela com o nome de cada questionário, status (fechado ou em andamento), quantidade de respostas e informações sobre a avaliação.
    - A possibilidade de busca por nome do questionário e filtros por status facilita a gestão dos questionários e acompanhamento do progresso de avaliação.
    - Função de pontuação de respostas, onde o avaliador pode atribuir notas de 1 a 5 estrelas podendo salvar para continuar o depois ou enviar uma avaliação final quando o questionário estiver fechado.

4. Análise e Controle:
    - O sistema inclui gráficos de avaliação com filtros baseados nas características de perfil dos usuários, permitindo uma análise mais detalhada e segmentada.
    - Com esses filtros, é possível explorar padrões de compreensão e acessibilidade que variam conforme o perfil do respondente, auxiliando na adaptação dos documentos para uma linguagem mais inclusiva.

O sistema foi projetado para atender redatores de documentos, pesquisadores e avaliadores que lidam com coleta de feedback e validação de conteúdo em contextos como estudos de usabilidade, pesquisas de satisfação ou validação de materiais informativos. 

O Avalia Simples é uma ferramenta utilitária em fase de desenvolvimento com funcionalidades concluídas para o cadastro, resposta e avaliação de questionários. O sistema é uma prova de conceito parcial com funcionalidades essenciais implementadas, mas pode estar sujeito a ajustes e aprimoramentos futuros conforme feedback dos usuários.

Como o sistema encontra-se na versão inicial, possui algumas ressalvas, como: atualmente não está responsivo, sendo possível utilizá-lo apenas no computador; como ainda não tem uma interface de login, qualquer usuário pode acessar a área do avaliador; e para o cadastro de questionários e perguntas do perfil do usuário não tem interface, sendo necessário mexer direto no banco.

# Especificação de requisitos do Sistema
Considerando o contexto de avaliação de documentos para verificação da linguagem simples e os objetivos do Avalia Simples, foram definidos os requisitos necessários para o desenvolvimento do software. Nesta seção, são apresentados os requisitos funcionais e não-funcionais do sistema.

## Requisitos funcionais
- [RF1] O sistema deve permitir o cadastro de perguntas de perfil do usuário com atributos específicos (título, nome para filtro e opções de resposta);
- [RF2]O sistema deve permitir o cadastro de questionários, incluindo nome, lista de PDFs com URLs, lista de perguntas e status de abertura/fechamento;
- [RF3] O sistema deve permitir que usuários respondam a perguntas de perfil e a questionários abertos, exibindo um PDF aleatório para cada resposta;
- [RF4] O sistema deve possibilitar que o usuário navegue entre diferentes questionários ao responder;
- [RF5] O sistema deve registrar as respostas dos usuários e associá-las ao questionário, PDF visualizado e usuário correspondente;
- [RF6] O sistema deve permitir que o avaliador visualize uma tabela de questionários com o nome, status (em andamento ou fechado), quantidade de respostas e status de avaliação (avaliado, salvo, ou não avaliado);
- [RF7] O sistema deve permitir que o avaliador visualize, para cada questionário, todos os PDFs, todas as perguntas, de todas as respostas (agrupadas por pergunta, independente do PDF visualizado);
- [RF8] O sistema deve permitir que o avaliador atribua notas de 1 a 5 para cada resposta, utilizando uma interface de avaliação com estrelas clicáveis;
- [RF9] O sistema deve permitir que o avaliador salve as avaliações parciais, podendo retomá-las posteriormente;
- [RF10] O sistema deve possibilitar o envio de uma avaliação final para um questionário (apenas se todas as respostas tiverem sido avaliadas e o questionário estiver fechado);
- [RF11] O sistema deve incluir filtros por status e busca pelo nome do questionário na tabela de avaliações e notas;
- [RF12] O sistema deve exibir gráficos com filtros baseados em características do perfil dos usuários para análise dos resultados de avaliação.

## Requisitos não-funcionais
- [RNF1] O sistema deve garantir a integridade dos dados, especialmente das respostas e avaliações dos usuários;
- [RNF2] O sistema deve ser garantir que a navegação entre questionários e PDFs ocorra sem atrasos significativos;
- [RNF3] O sistema deve ser escalável, permitindo a adição de novos questionários, perguntas e PDFs sem afetar o desempenho;
- [RNF4] O sistema deve ser facilmente extensível e de fácil manutenção, para que novos tipos de filtros e critérios de avaliação possam ser incorporados conforme necessário;
- [RNF5] O sistema deve seguir as melhores práticas de UX/UI para proporcionar uma interface intuitiva, facilitando o uso tanto para respondentes quanto para avaliadores;
- [RNF6] O sistema deve ser desenvolvido de forma modular, para que componentes possam ser atualizados ou substituídos sem impacto negativo na funcionalidade geral.

# Manual de Utilização para Usuários Contemplados
Este manual foi elaborado para auxiliar os diferentes tipos de usuários do sistema Avalia Simples, descrevendo as funcionalidades disponíveis e o fluxo de utilização para cada perfil de usuário. Ele está organizado em tópicos que abordam cada funcionalidade, fornecendo orientações para que o usuário possa explorar todas as capacidades do sistema de forma eficiente e intuitiva.

Todos os registros dessa seção que mencionam o banco de dados serão detalhado em na Seção 5. Ela mostrará como os dados são organizados e utilizados no sistema.

## Pesquisadores/Redatores/Partes interessadas na avaliação de Documentos - Registro de questionários
O sistema permite que você registre os elementos necessários para configurar e administrar os questionários, garantindo que estejam prontos para coleta e avaliação de dados. Ainda não há uma interface visual para este registro, sendo necessário utilizar o banco de dados do sistema, que é o _firebase_. 
1.  Perguntas sobre o perfil do usuário (utilizadas para coletar características dos respondentes para verificar os resultados posteriormente). Cada pergunta de perfil deve conter um identificador único, o título breve da pergunta, o completo da pergunta, um nome para filtro (que será utilizado para aplicar filtros nos gráficos) e lista de respostas possíveis (opcional; pode ser vazia ou conter várias opções - depende como o usuário preferir);
2. Perguntas que serão utilizadas nos questionários. Cada pergunta deve conter um identificador único e o texto da pergunta;
3. PDFs dos documentos que serão avaliados nos questionários. Cada PDF deve conter um identificador único e o link para o documento previamente cadastrado no banco de dados;  
4. Os questionários que serão vistos pelos usuários. Cada questionário deve conter seu título ou breve descrição, valor _booleano_ indicando se o questionário está aberto para respostas, lista contendo os identificadores de 2 a n PDFs cadastrados na tabela de PDFs, lista contendo os identificadores de 2 a n perguntas cadastradas na tabela de perguntas.

## Público Alvo - Resposta aos Questionários
Ao acessar o sistema, você visualizará a tela (Figura 1a) com algumas perguntas sobre o seu perfil. Para responder, basta clicar no dropdown de cada uma delas (Figura 1b) e clicar na opção que tenha a resposta.

Algumas perguntas tem respostas que podem exigir um detalhe maior, o que fará com que apareça mais alguma pergunta específica sobre a resposta (Figura 1c). Ao responder todas as perguntas, o botão de ‘Responder questionário’ é habilitado (Figura 1d) direcionando você para o fluxo de resposta dos questionários (Figura 2).
![Figura1](https://github.com/rachelszenberg/projeto-final-programacao/blob/master/public/images/Figura1.png)

Após responder o seu perfil, o sistema apresentará a página de resposta aos questionários, na qual irá aparecer um questionário aberto por vez (Figura 2a). Nela são exibidas informações sobre o questionário cadastrado:
* metade esquerda da tela: um PDF aleatório da lista de PDFs associados (para todos os questionários a serem respondidos, sempre terá um - e apenas um - com a linguagem complexa)
* metade direita da tela, um bloco com:
  * cabeçalho do questionário, com o número do questionário que está sendo respondido / o número total de questionários a serem respondidos, o seu título e uma barra de progresso total das respostas;
  * perguntas com um campo de inserir as respostas;
  * botão/botões de fluxo do questionário

Todas as perguntas devem ser respondidas e o sistema tem prevenção ao erro indicando os campos que não forem respondidos (Figura 2b). Ao responder todas as perguntas do questionário que está sendo exibido, o botão de Próximo é habilitado e a barra de progresso avança (Figura 2c). AO clicar no botão de Próximo, o usuário é encaminhado ao questionário aberto seguinte.

Em todos os questionários (diferentes do primeiro), é possível voltar ao anterior a qualquer momento e as respostas são salvas, caso o usuário deseje fazer alguma alteração, ou verificar as respostas dadas. Para fazer isso, você clica no botão de Voltar no bloco da direita (Figura 2d).

Ao seguir o fluxo, no último questionário, o botão de salvar é substituído pelo botão de enviar (Figura 2e). Ao clicar neste botão, é aberto o modal da Figura 2f que mostra uma mensagem perguntando se o você confirma o envio. Se clicar em Sim, o questionário é enviado e, se clicar em Não, o modal apenas fecha. Se você confirmar o envio, uma tela de obrigado é exibida e você pode responder novamente aos questionários sem precisar responder o seu perfil de novo (Figura 2g).

Caso não tenha nenhum questionário aberto quando você abrir o sistema, você será automaticamente direcionado para a tela que explica isso (Figura 2h), sem nem precisar responder ao seu perfil.

![Figura2](https://github.com/rachelszenberg/projeto-final-programacao/blob/master/public/images/Figura2.png)

## Avaliadores - Avaliação às Respostas
A qualquer momento você pode ir para o fluxo de avaliação dos questionários, que mostra inicialmente uma tabela com o nome de cada questionário, o status se esta fechado ou em andamento (que vem do booleano aberto), a quantidade de respostas dadas e se ele já foi avaliado, salvo ou nem avaliado nem salvo por você (Figura 3a). É importante destacar que essa parte é única para cada avaliador, que terá o seu usuário único e seu progresso de avaliação será individual (Figura 3b). Essa tabela pode ser filtrada pelo nome do questionário (Figura 3c) ou pelo status (Figura 3d e 3e).

Ao clicar na linha referente ao questionário que deseja avaliar, você será direcionado para a tela de avaliação das respostas (Figura 3f). Nela são exibidas informações sobre o questionário cadastrado:
* metade esquerda da tela: todos os PDFs daquele questionário, podendo alternar entre eles pelas setas no topo esquerdo e direito do bloco;
* metade direita da tela, um bloco com:
  * cabeçalho do questionário com seu título e um texto se estiver aberto para respostas aindicando que não pode ser salvo;
  * todas as perguntas cadastradas e, para cada pergunta, todas as respostas dadas, independente do pdf que a pessoa visualizou para responder;
  * botão/botões de salvar ou enviar avaliação