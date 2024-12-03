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
## Pesquisadores/Redatores/Partes interessadas na avaliação de Documentos - Registro de questionários

<img src="(https://github.com/rachelszenberg/projeto-final-programacao/blob/master/public/images/avaliar-1.png)" alt="Todas opções fechadas" width="50%" />
![Todas opções fechadas](https://github.com/rachelszenberg/projeto-final-programacao/blob/master/public/images/avaliar-1.png)