\# Introdução



\## Objetivo do Sistema



O \*\*Academo\*\* é uma plataforma web concebida para centralizar e otimizar o gerenciamento da rotina acadêmica dos estudantes, conferindo maior autonomia na organização da vida estudantil. O sistema busca elevar o rendimento e a produtividade acadêmica ao permitir a gestão estruturada de disciplinas, tarefas e notas, além de automatizar o cálculo de médias aritméticas e ponderadas e disponibilizar ferramentas nativas de aprendizagem ativa.



\## Problema que o sistema resolve



A rotina estudantil atual é fortemente impactada pela \*\*fragmentação de ferramentas educacionais\*\*, exigindo que o aluno alterne constantemente entre múltiplos aplicativos (como Google Calendar, Google Drive, Anki, Teams, Trello e Notion) para gerenciar seus compromissos. Essa dispersão provoca sobrecarga de informações e perda de foco. Somado a isso, como os prazos e avisos chegam por canais descentralizados (e-mails, videochamadas ou avisos verbais), os estudantes frequentemente enfrentam acúmulo de demandas, prazos curtos e desorganização, o que pode resultar em estresse e queda no rendimento escolar.



\## Público-Alvo



O público-alvo do sistema é composto por um grupo heterogêneo de \*\*estudantes\*\*, englobando desde alunos do ensino básico e médio até estudantes do ensino superior (universitários), independentemente do seu vínculo formal com instituições de ensino. A solução é voltada para pessoas que necessitam de uma interface simples para organizar suas atividades, acompanhar rapidamente seu desempenho em cada disciplina e manter o controle de prazos e prioridades.



\## Funcionalidades Disponíveis



\- \*\*Gerenciamento de Matérias e Grupos:\*\* Cadastro individual de disciplinas e organização em grupos temáticos para uma visão estruturada do cronograma.

\- \*\*Controle de Atividades e Prazos:\*\* Registro de trabalhos, provas e tarefas vinculadas a tipos de atividades (com pesos específicos), com acompanhamento por calendário interativo e painel de entregas futuras.

\- \*\*Cálculo Automático de Notas e Médias:\*\* Apuração automatizada do desempenho do estudante via média aritmética ou ponderada, com suporte a notas de exame de recuperação.

\- \*\*Estudo Ativo via Flashcards:\*\* Módulo nativo para criação e estudo interativo de cartões de memorização dinâmicos, com classificação por nível de dificuldade (Fácil, Médio, Difícil e Muito Difícil) e filtros por matéria ou grupo. \_(Funcionalidade exclusiva do plano PREMIUM\_\*)\*

\- \*\*Gerenciamento de Arquivos em Nuvem:\*\* Upload, download e listagem organizada de materiais de estudo (como resumos, apostilas e listas de exercícios) vinculados às matérias. \_(Funcionalidade exclusiva do plano PREMIUM\_\*)\*

\- \*\*Autenticação e Perfil do Estudante:\*\* Gestão de cadastro, login seguro, recuperação de senha por e-mail e personalização de dados cadastrais.

\- \*\*Gestão de Assinaturas (Planos FREE e PREMIUM):\*\* Sistema de planos com suporte a assinaturas mensais (R$ 17,90) ou anuais (R$ 149,90).



\## Escopo do Projeto



O escopo do projeto contempla o desenvolvimento de uma solução web completa baseada em arquitetura \*\*Single Page Application (SPA)\*\* composta por:



\- \*\*Front-end:\*\* Interface construída com o framework \*\*Angular\*\* e estilizada com \*\*Bootstrap\*\* para assegurar responsividade e navegação fluida sem recarregamento de página.

\- \*\*Back-end:\*\* API RESTful desenvolvida em \*\*Java 21\*\* utilizando o framework \*\*Spring Boot\*\* (versão 3.5) para gerenciamento da lógica de negócios e injeção de dependências.

\- \*\*Banco de Dados e Persistência:\*\* Sistema de Gerenciamento de Banco de Dados relacional \*\*PostgreSQL\*\* versionado com a ferramenta \*\*Liquibase\*\*, além do banco em memória \*\*H2\*\* configurado para testes.

\- \*\*Integrações em Nuvem:\*\* Uso do \*\*Supabase Storage\*\* (via AWS SDK/S3) para armazenamento de arquivos, plataforma \*\*Resend\*\* para mensageria transacional de e-mails e gateway \*\*ASAAS\*\* para cobrança e processamento assíncrono de webhooks de pagamento.

\- \*\*Testes Automáticos:\*\* Testes unitários na camada de serviço utilizando \*\*JUnit\*\* e \*\*Mockito\*\* para garantia de integridade das regras de negócio.



\## Limitações Conhecidas



\- \*\*Cota de Armazenamento e Tamanho por Arquivo:\*\* O upload de arquivos possui limite máximo de \*\*1 MB por arquivo\*\* (com tempo limite de transferência de até 10 segundos) e cota total de armazenamento de \*\*300 MB por estudante\*\*.

\- \*\*Extensões de Arquivos Suportadas:\*\* A plataforma aceita estritamente arquivos nas extensões JPG, PNG, XLS, XLSX, PDF, DOC, DOCX, CSV e TXT.

\- \*\*Restrições da Conta FREE:\*\* Estudantes no plano gratuito possuem acesso apenas às funcionalidades essenciais de organização, sendo impedidos de realizar upload de arquivos e utilizar a área de estudo de flashcards.

\- \*\*Regras de Pagamento e Assinatura:\*\* O pagamento do plano PREMIUM é realizado exclusivamente via \*\*cartão de crédito\*\* sem renovação automática (exigindo que o estudante efetue manualmente um novo pagamento a cada período); em caso de vencimento, a conta é rebaixada automaticamente para o plano FREE. O sistema bloqueia a criação de múltiplos links de pagamento, permitindo apenas um link ativo por vez.

\- \*\*Validade de Tokens e Sessão:\*\* A autenticação utiliza tokens \*\*JWT com validade fixa de 3 horas\*\*, e o token de ativação de conta enviado por e-mail expira em \*\*15 minutos\*\*.

\- \*\*Faixa de Validação de Notas:\*\* O sistema valida e exige que todas as notas numéricas registradas estejam compreendidas estritamente no intervalo entre \*\*0 e 10\*\*.

