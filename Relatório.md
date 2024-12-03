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