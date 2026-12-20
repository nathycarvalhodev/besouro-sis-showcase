[Português](README.md) | [English](README.en.md)

<div align="center">

# 🪲 Besouro SIS

### Gestão educacional, empresarial e de pessoas em um só lugar

![Print do sistema](print.png)


<p>
  <img src="https://img.shields.io/badge/React-18-2563eb?style=for-the-badge&logo=react&logoColor=white" alt="React 18" />
  <img src="https://img.shields.io/badge/TypeScript-5-7c3aed?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Vite-5-6d28d9?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-0ea5e9?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3" />
</p>

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-banco_de_dados-1d4ed8?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/API-REST-7c3aed?style=flat-square" alt="API REST" />
  <img src="https://img.shields.io/badge/48-p%C3%A1ginas-2563eb?style=flat-square" alt="48 páginas" />
  <img src="https://img.shields.io/badge/status-demonstra%C3%A7%C3%A3o_p%C3%BAblica-7c3aed?style=flat-square" alt="Demonstração pública" />
</p>

**[▶️ Testar a demonstração](https://nathycarvalhodev.github.io/besouro-sis/)**

*Feito por Nathália Carvalho, engenheira de software e desenvolvedora fullstack e professora de Biologia.*

</div>

---

<a id="como-ler"></a>

## 📖 Como ler este manual

Eu escrevi este README como um manual de verdade, não como uma página rápida.
Se você tem pouco tempo, leia só a primeira parte e clique na demonstração.
Se você quer entender o sistema inteiro, siga a ordem das seções.
Eu explico o que é, para quem é, qual problema resolve e como cada área funciona.
Também mostro os fluxos mais importantes passo a passo, do jeito que a pessoa usa.
No meio do caminho, tem uma galeria de telas com legenda, para ver antes de testar.
Depois dos fluxos, conto os resultados e o impacto, sem inventar número nenhum.
No final, conto a stack, a arquitetura e o meu papel no projeto, sem enfeite.

| Se você é... | Comece por aqui |
| --- | --- |
| Recrutador ou recrutadora | O que é, mapa das áreas e meu papel no projeto |
| Coordenação de projeto social | Problema, área educacional e fluxos passo a passo |
| Facilitador ou facilitadora | Área do facilitador e fluxo de frequência |
| Pessoa de RH | Área de RH e mapa de perfis |
| Pessoa desenvolvedora | Stack, arquitetura e como testar |

---

<a id="sumario"></a>

## 📑 Sumário

1. [Como ler este manual](#como-ler)
2. [O que é o Besouro SIS](#o-que-e)
3. [Mapa das áreas por perfil](#mapa-das-areas)
4. [Galeria de telas](#galeria-de-telas)
5. [Área educacional em detalhe](#area-educacional)
6. [Área empresarial em detalhe](#area-empresarial)
7. [Área do facilitador em detalhe](#area-do-facilitador)
8. [Área de RH em detalhe](#area-de-rh)
9. [Páginas públicas em detalhe](#paginas-publicas)
10. [Tickets, manual e videoaulas](#tickets-manual-videoaulas)
11. [Fluxos passo a passo](#fluxos)
12. [Resultados e impacto](#resultados-e-impacto)
13. [Stack que eu usei](#stack)
14. [Meu papel no projeto](#meu-papel)
15. [Como testar](#como-testar)
16. [Observações honestas](#observacoes)

---

<a id="o-que-e"></a>

## 🌱 O que é o Besouro SIS

O Besouro SIS é um sistema de gestão pensado para uma agência de fomento social.
Ele junta, em um só lugar, três mundos que normalmente vivem separados.
O primeiro mundo é o educacional, com cursos, turmas, matrículas e certificados.
O segundo mundo é o empresarial, com clientes, holdings, filiais e contratos.
O terceiro mundo é o de pessoas, com equipe, cargos, setores e permissões.
Além disso, existe a área do facilitador, que é quem está na sala de aula.
E existem as páginas públicas, que o aluno acessa sem precisar de login.

Na prática, a ideia é simples de explicar e difícil de fazer bem.
Uma turma nasce dentro de um projeto, ligada a um curso e a um cliente.
O aluno se inscreve por um link público, sem a equipe digitar tudo na mão.
A equipe acompanha presença, pesquisas e satisfação ao longo do caminho.
No fim, o sistema ajuda a fechar o ciclo com resultado final e certificado.
Tudo isso com relatório para prestar contas a quem financiou o projeto.

Eu gosto de resumir assim: o Besouro SIS acompanha a vida inteira da turma.
Ele não é só uma lista de alunos, nem só um formulário bonito.
Ele guarda a história completa, da pré-inscrição até o resultado final.
E ele faz isso respeitando quem pode ver o quê, conforme o perfil de acesso.

### Para quem ele foi feito

| Perfil | O que essa pessoa faz no sistema |
| --- | --- |
| Coordenação educacional | Cria projetos, cursos e turmas, acompanha matrículas e relatórios |
| Equipe administrativa | Organiza alunos, formulários, certificados e auditoria |
| Facilitador | Vê suas turmas, lança frequência e responde dúvidas dos alunos |
| RH | Cadastra pessoas, cargos e setores, e controla permissões |
| Gestão empresarial | Acompanha clientes, holdings, filiais e contratos |
| Aluno ou aluna | Se inscreve e responde pesquisas por links públicos |
| Cliente ou financiador | Recebe relatórios e evidências do andamento do projeto |

### O problema que ele resolve

Quem já trabalhou com projeto social conhece essa cena de cor.
A inscrição chega por formulário solto, a presença fica numa planilha.
A pesquisa de satisfação fica em outro link, esquecida numa pasta.
O certificado é montado na mão, um por um, na correria do fim do curso.
E quando o financiador pede o relatório, começa a caça aos arquivos.
Cada pessoa da equipe guarda um pedaço da informação num lugar diferente.
No fim, ninguém tem certeza de qual número é o número certo.

O Besouro SIS foi feito para acabar com essa caça.
A informação nasce uma vez só e é reaproveitada em todas as telas.
O aluno que se inscreve já aparece na lista da turma.
A presença lançada pelo facilitador já alimenta o relatório.
A pesquisa respondida já vira gráfico no painel da turma.
Assim, a equipe gasta menos tempo copiando dado e mais tempo cuidando de gente.
E a prestação de contas deixa de ser um susto no fim do projeto.

> 💡 **A ideia central:** cada turma tem um ciclo completo dentro do sistema.
> São 7 áreas que contam a história da turma, do começo ao fim.
> Eu detalho esse ciclo mais abaixo, porque ele é o coração do projeto.

---

<a id="mapa-das-areas"></a>

## 🗺️ Mapa das áreas por perfil

O sistema tem 48 páginas, organizadas em módulos com menu próprio.
Cada perfil entra e enxerga só o que faz sentido para o seu trabalho.
Isso deixa a tela mais limpa e protege dado sensível de aluno e de equipe.

| Área | Quem usa | O que encontra ali |
| --- | --- | --- |
| 🎓 Educacional | Coordenação e administração | Dashboard, projetos, cursos, turmas, matrículas, formulários, certificados, relatórios e auditoria |
| 🏢 Empresarial | Gestão e comercial | Holding, clientes, filiais e contratos |
| 🧑‍🏫 Facilitador | Quem dá aula | Dashboard, agenda, minhas turmas, frequência, alunos, comunicados, dúvidas e pesquisas |
| 👥 RH | Recursos humanos | Pessoas, cargos, setores e permissões de acesso |
| 🌐 Público | Aluno sem login | Inscrição, pesquisa de entrada, satisfação, saída e ficha de marca |
| 🎫 Tickets | Toda a equipe | Pedidos, dúvidas e solicitações em quadro Kanban |
| 📚 Apoio | Toda a equipe | Manual online, videoaulas e troca de senha |

### Como a navegação funciona

Ao entrar, a pessoa cai no módulo do seu perfil.
Um seletor de módulos permite trocar de área quando o perfil tem acesso.
A busca global ajuda a encontrar turma, aluno ou cliente sem caçar no menu.
O caminho da página aparece no topo, para ninguém se perder.
Existe também um tour guiado para quem está chegando agora.
E existe a página de sem permissão, que explica com calma quando algo é bloqueado.
Nada de tela de erro seca jogando a pessoa para fora sem explicação.

---

<a id="galeria-de-telas"></a>

## 🖼️ Galeria de telas

Antes de entrar no detalhe de cada área, vale ver o sistema com os próprios olhos.
As imagens abaixo são da demonstração pública, com dados de exemplo.
Nenhum nome, documento ou contato real aparece em nenhuma delas.
Repare como cada módulo tem cor e menu próprios.
Isso ajuda a pessoa a saber onde está sem precisar pensar muito.
A ordem das figuras segue a ordem de uso: chegar, enxergar, organizar e cuidar de gente.

### Figura 1: a porta de entrada

![Tela inicial do Besouro SIS, com boas-vindas e botão para acessar o sistema](inicio.png)

*A tela inicial apresenta o sistema e convida a entrar. É a primeira impressão de quem chega, então ela é direta: uma frase sobre o propósito e um botão claro para acessar.*

### Figura 2: o painel educacional

![Dashboard educacional do Besouro SIS, com cartões de indicadores e turmas recentes](print.png)

*O dashboard educacional resume o dia da coordenação em cartões: turmas, projetos, matrículas e certificação. Logo abaixo, as turmas recentes mostram onde a operação está acontecendo agora. É a mesma imagem que abre este manual, aqui com a explicação do que olhar.*

### Figura 3: as turmas em cartões

![Tela de gestão de turmas do Besouro SIS, com busca, filtros e cartões de turmas de exemplo](turmas.png)

*Na gestão de turmas, cada turma vira um cartão com projeto, data, local e status. A busca e os filtros no topo ajudam a achar uma turma específica sem rolar a lista inteira. O botão de ver turma leva direto ao ciclo completo daquela turma.*

### Figura 4: matrículas consolidadas

![Tela de matrículas do Besouro SIS, com filtros por projeto e turma e lista de alunos de exemplo](matriculas.png)

*A tela de matrículas junta os alunos de todos os projetos numa visão só, com filtro por projeto, turma e classificação. Os cartões no topo resumem alunos, matrículas, projetos e turmas. Também é daqui que a equipe importa uma planilha quando o dado já existe fora do sistema.*

### Figura 5: pessoas e permissões no RH

![Tela de gestão de pessoas do Besouro SIS, no módulo de RH, com lista de colaboradores de exemplo](pessoas.png)

*No módulo de RH, a gestão de pessoas lista a equipe com status, setor e cargo. É a partir daqui que o RH convida uma pessoa nova e define o que ela pode ver. Repare que o menu muda inteiro: quem está no RH não se perde no meio das telas de aula.*

> 💡 **Como ler a galeria:** as cinco telas contam a história do sistema.
> A pessoa chega pela tela inicial, a coordenação enxerga pelo dashboard.
> As turmas e as matrículas organizam o trabalho educacional.
> E o RH cuida de quem tem acesso a cada parte dessa história.

---

<a id="area-educacional"></a>

## 🎓 Área educacional em detalhe

Esta é a área mais completa do sistema e a que eu mais gosto de mostrar.
É aqui que a coordenação enxerga o projeto inteiro sem abrir planilha.

### Dashboard educacional

O dashboard abre com os números que importam no dia a dia.
Projetos ativos, turmas em andamento, alunos matriculados e pendências.
Os cartões de indicadores usam animação suave para chamar o olho certo.
Os gráficos mostram distribuição e evolução, sem precisar exportar nada.
A ideia é a coordenação bater o olho e saber onde precisa agir hoje.

### Projetos

Cada projeto guarda suas turmas, seu cliente e seu período.
A lista de projetos permite criar, buscar e abrir o detalhe de cada um.
Dentro do projeto existe um dashboard próprio, com perfil demográfico.
Esse perfil ajuda a contar para o financiador quem foi atendido.
Idade, território e outras leituras aparecem de forma visual e simples.
Também é no projeto que os pedidos da equipe se ligam aos tickets.

### Cursos

O cadastro de cursos organiza nome, carga horária e descrição.
Um curso pode ter várias turmas, em cidades e períodos diferentes.
Assim, a equipe não recadastra a mesma informação toda vez.
Quando o curso muda, a mudança vale para as próximas turmas.

### Turmas e o ciclo de 7 áreas

A turma é a unidade central do Besouro SIS.
Criar uma turma é um passo a passo guiado, em etapas curtas.
A pessoa informa curso, projeto, facilitador, datas e local.
Depois de criada, a turma ganha sua página de perfil e suas 7 áreas.
Cada área representa uma fase da vida daquela turma.

| Área | Fase da turma | O que acontece ali |
| --- | --- | --- |
| 1. Pré-inscrição | Antes da aula | Formulário público de inscrição e lista de interessados |
| 2. Pesquisa de entrada | Começo | Questionário socioeconômico e perfil de quem chegou |
| 3. Presenças | Durante | Frequência por aula, com importação de planilha quando precisa |
| 4. Satisfação | Durante e no fim | Pesquisa de satisfação com painel de respostas |
| 5. Consultoria | Durante | Acompanhamento de consultoria e seus registros |
| 6. Pesquisa de saída | Fim | Como o aluno sai, comparado com como ele entrou |
| 7. Resultado final | Fechamento | Síntese do ciclo, análise de impacto e evidências |

Além das 7 áreas, a turma tem gerenciamento de aulas.
Tem também a ficha de marca, que registra a identidade do projeto.
Cada área tem seus indicadores no topo e suas ações próprias.
Dá para ver respostas em quadro, filtrar por classificação e importar planilha.
Importar planilha foi um pedido real da operação, e eu levei isso a sério.
Quando a equipe já tem o dado numa planilha, ela sobe o arquivo e pronto.
O sistema lê, organiza e mostra o resultado na tela da área.

### Matrículas e gestão de alunos

A tela de matrículas mostra quem entrou, quem está ativo e quem saiu.
Clicar num aluno abre uma gaveta lateral com a ficha completa dele.
Ali aparecem dados pessoais, turma, presença e histórico.
O histórico do aluno junta a trajetória dele no sistema inteiro.
A gestão de alunos permite buscar, filtrar e corrigir cadastro.
Tudo sem sair da tela e sem perder o contexto da lista.

### Formulários de inscrição

Nem todo projeto pede as mesmas perguntas na inscrição.
Por isso, o sistema tem um construtor de formulários dinâmicos.
A equipe monta as perguntas, escolhe o tipo de cada campo e publica.
Dá para criar regra condicional, do tipo: se respondeu sim, mostre esta pergunta.
O formulário publicado vira o link público da turma.
As respostas caem direto na área de pré-inscrição, já organizadas.

### Certificados

O modelo de certificado é configurado uma vez e reaproveitado.
A equipe ajusta o modelo e gera os certificados da turma no fechamento.
Isso acaba com o trabalho manual de montar um arquivo por aluno.
O certificado sai padronizado, com a identidade do projeto.

### Relatórios e auditoria

A área de relatórios reúne as leituras que a coordenação precisa entregar.
Tem relatório de alunos, relatório institucional e painéis por turma.
Os dados podem ser exportados para planilha quando alguém pede o arquivo.
A auditoria registra acessos e ações importantes no sistema.
Assim, se algo muda, dá para saber quem fez e quando fez.
Isso traz segurança para a equipe e confiança para o financiador.

---

<a id="area-empresarial"></a>

## 🏢 Área empresarial em detalhe

Projeto social também tem contrato, cliente e conta para fechar.
A área empresarial cuida dessa parte sem misturar com a sala de aula.

| Tela | Para que serve |
| --- | --- |
| Holding | Agrupa empresas do mesmo grupo e organiza a visão geral |
| Clientes | Cadastro de clientes que financiam ou contratam os projetos |
| Filiais | Unidades de cada cliente, com seus dados próprios |
| Contratos | Contratos ligados aos clientes, com criação, edição e exclusão controlada |

Os cartões de indicadores no topo mostram o resumo da operação.
Criar e editar contrato acontece em janela própria, sem perder a lista.
Excluir pede confirmação, para ninguém apagar nada por acidente.
Essa área conversa com a educacional pelo projeto.
Um projeto sabe de qual cliente e de qual contrato ele nasceu.
Na hora do relatório, essa ligação faz toda a diferença.

---

<a id="area-do-facilitador"></a>

## 🧑‍🏫 Área do facilitador em detalhe

O facilitador é quem está com o aluno toda semana.
A área dele foi pensada para ser rápida, porque ele tem pouco tempo.
Ele entra e vê só as turmas dele, nada de menu gigante.

| Tela | Para que serve |
| --- | --- |
| Dashboard | Resumo das turmas, próximas aulas e pendências |
| Agenda | Compromissos e aulas marcadas |
| Minhas turmas | Lista das turmas sob responsabilidade dele |
| Visão geral da turma | Painel rápido da turma escolhida |
| Frequência | Lançamento de presença aula a aula |
| Alunos | Lista de alunos com perfil de cada um |
| Comunicados | Avisos para as turmas |
| Caixinha de dúvidas | Dúvidas enviadas pelos alunos |
| Pesquisas | Pesquisas da turma para acompanhar e compartilhar |
| Meu perfil | Dados pessoais e foto |

Clicar num aluno abre o perfil dele em janela sobre a tela.
Assim o facilitador consulta sem perder a lista de frequência.
A caixinha de dúvidas aproxima o aluno tímido, que não pergunta em voz alta.
Eu sou professora e sei o valor disso numa sala de verdade.

---

<a id="area-de-rh"></a>

## 👥 Área de RH em detalhe

A área de RH cuida das pessoas que fazem o sistema funcionar.
Ela é simples de propósito, porque RH precisa de clareza, não de enfeite.

| Tela | Para que serve |
| --- | --- |
| Pessoas | Cadastro da equipe, com convite de novo usuário |
| Cargos | Cargos da organização, com criação e edição |
| Setores | Setores e áreas da organização |
| Meu perfil | Dados da própria pessoa logada |

Ao convidar alguém, o RH já define o papel daquela pessoa.
As permissões são ajustadas por usuário, módulo a módulo e página a página.
Também dá para redefinir senha de quem esqueceu o acesso.
Editar uma pessoa acontece em janela própria, com os campos organizados.
É essa área que garante que cada perfil só veja o que deve ver.

---

<a id="paginas-publicas"></a>

## 🌐 Páginas públicas em detalhe

O aluno não precisa de conta para participar das etapas principais.
Ele recebe um link e responde pelo celular, de forma simples.

| Página pública | Quando o aluno usa |
| --- | --- |
| Inscrição | Para se inscrever numa turma aberta |
| Pesquisa de entrada | No começo do curso, contando quem ele é |
| Pesquisa de satisfação | Para avaliar a experiência do curso |
| Pesquisa de saída | No fim, contando o que mudou para ele |
| Ficha de marca | Para registrar a relação dele com a marca do projeto |

Essas páginas foram pensadas para celular primeiro.
Texto grande, campo claro e botão fácil de tocar.
Quem responde pesquisa em projeto social, muitas vezes, só tem o celular.
Se a página travar ou confundir, a resposta simplesmente não vem.
Por isso, simplicidade aqui não é detalhe, é requisito.

---

<a id="tickets-manual-videoaulas"></a>

## 🎫 Tickets, manual e videoaulas

Toda equipe tem pedido, dúvida e urgência no meio do caminho.
A área de tickets organiza isso num quadro Kanban visual.
Cada ticket é um cartão que anda pelas colunas conforme o andamento.
Clicar no cartão abre o detalhe, com conversa e histórico.
Na demonstração pública, é pelo botão de Tickets que você fala comigo.
Se testar e quiser pedir acesso, ajuste ou uma conversa, é só abrir um ticket.

O manual online explica o sistema dentro do próprio sistema.
As videoaulas mostram o uso em vídeo, para quem aprende melhor assistindo.
Eu fiz questão disso porque sistema bom é sistema que a equipe consegue usar.
Não adianta a tela ser bonita se ninguém sabe onde clicar.

---

<a id="fluxos"></a>

## 🔄 Fluxos passo a passo

Aqui eu conto os caminhos mais importantes do jeito que eles acontecem.
Leia como se você estivesse usando o sistema pela primeira vez.

### Fluxo 1: da inscrição até o certificado

1. A coordenação cria o projeto e liga ele ao cliente e ao contrato.
2. Dentro do projeto, ela cria o curso ou escolhe um curso já cadastrado.
3. Ela cria a turma no passo a passo guiado, com datas e facilitador.
4. Ela monta ou escolhe o formulário de inscrição daquela turma.
5. O sistema gera o link público de inscrição da turma.
6. A equipe compartilha o link por mensagem, rede social ou cartaz.
7. O aluno abre o link no celular e preenche a inscrição.
8. A resposta cai na área 1 da turma, a pré-inscrição, já organizada.
9. A coordenação confere a lista e confirma as matrículas.
10. No começo das aulas, o aluno responde a pesquisa de entrada.
11. Essa resposta alimenta a área 2 e o perfil socioeconômico da turma.
12. Durante o curso, o facilitador lança a presença de cada aula.
13. A presença aparece na área 3 e nos indicadores da turma.
14. No meio e no fim, o aluno responde a pesquisa de satisfação.
15. Se houver consultoria, os registros entram na área 5.
16. No fim do curso, o aluno responde a pesquisa de saída.
17. A coordenação abre a área 7 e vê o resultado final do ciclo.
18. Ela gera os certificados usando o modelo já configurado.
19. Por fim, ela exporta o relatório e presta contas ao financiador.

Repare que ninguém digitou o nome do aluno dez vezes.
O dado nasceu na inscrição e foi reaproveitado até o certificado.
É esse reaproveitamento que economiza o tempo da equipe.

### Fluxo 2: facilitador lançando frequência

1. O facilitador entra com seu login e cai no dashboard dele.
2. Ele vê as turmas dele e as aulas mais próximas.
3. Ele clica em minhas turmas e escolhe a turma do dia.
4. Ele abre a tela de frequência daquela turma.
5. A lista de alunos aparece pronta, sem ele montar nada.
6. Ele marca quem veio e quem faltou, aluno por aluno.
7. Se precisar conferir alguém, ele abre o perfil do aluno ali mesmo.
8. Ele salva e o sistema confirma o lançamento.
9. A presença já entra no painel da turma na área educacional.
10. A coordenação enxerga o mesmo número, sem pedir planilha ao facilitador.

Se a equipe já lançou a presença numa planilha, também tem caminho.
Na área de presenças da turma, dá para importar o arquivo.
O sistema lê a planilha e organiza os registros na tela.

### Fluxo 3: gerando um relatório para o financiador

1. A coordenação abre a área educacional e entra no projeto.
2. Ela olha o dashboard do projeto e o perfil demográfico.
3. Ela abre a turma e passa pelas áreas do ciclo.
4. Na área 2, ela confere quem entrou no curso.
5. Na área 3, ela confere a frequência ao longo das aulas.
6. Na área 4, ela confere a satisfação dos alunos.
7. Na área 6, ela compara a saída com a entrada.
8. Na área 7, ela vê a síntese e a análise de impacto.
9. Ela abre a tela de relatórios e escolhe a leitura que precisa.
10. Se o financiador pedir arquivo, ela exporta para planilha.
11. O relatório sai com dado que veio da operação, não de memória.

### Fluxo 4: RH dando acesso a uma pessoa nova

1. O RH abre a área de pessoas e clica para convidar.
2. Ele informa os dados básicos e o cargo da pessoa.
3. Ele define o setor e o papel dela no sistema.
4. Ele ajusta as permissões por módulo e por página.
5. A pessoa recebe o convite e cria o próprio acesso.
6. Ao entrar, ela vê só os módulos liberados para ela.
7. Se um dia ela esquecer a senha, o RH redefine em poucos cliques.

### Fluxo 5: aluno respondendo pesquisa pelo celular

1. A equipe compartilha o link da pesquisa da turma.
2. O aluno abre o link, sem precisar de login nem de senha.
3. Ele responde pergunta por pergunta, em tela simples.
4. Ao enviar, ele vê a confirmação de que deu certo.
5. A resposta entra direto no painel da área correspondente.
6. A coordenação acompanha as respostas chegando em tempo real.

---

<a id="resultados-e-impacto"></a>

## 🌟 Resultados e impacto

Aqui eu preciso ser honesta com você, como seria numa entrevista.
Eu não vou inventar percentual de economia nem número de alunos atendidos.
Impacto de verdade, neste projeto, se mede pelo que deixou de ficar espalhado.
Então eu descrevo o resultado do jeito que ele aparece no dia a dia da equipe.
Se um dia a operação quiser medir com número, o sistema já guarda o dado para isso.

### Três mundos registrados no mesmo lugar

O resultado mais visível é o fim da informação picotada.
O educacional, o empresarial e o de pessoas moram no mesmo sistema.
A turma sabe de qual projeto nasceu, e o projeto sabe de qual cliente veio.
O contrato que financia a turma não fica perdido numa pasta separada.
E a pessoa da equipe que cuida da turma tem cargo, setor e permissão registrados.
Quando alguém pergunta quem faz o quê, para quem e com qual turma, a resposta está ali.

| Antes, no improviso | Com o Besouro SIS | Quem sente a diferença |
| --- | --- | --- |
| Inscrição num formulário solto | Inscrição por link público, caindo direto na turma | Aluno e equipe administrativa |
| Presença numa planilha do facilitador | Frequência lançada na tela e vista pela coordenação | Facilitador e coordenação |
| Pesquisa de satisfação esquecida numa pasta | Resposta virando painel dentro da área da turma | Coordenação |
| Certificado montado na mão, um por um | Modelo configurado uma vez e gerado para a turma | Equipe administrativa e aluno |
| Contrato e cliente em arquivo separado | Cliente, filial e contrato ligados ao projeto | Gestão empresarial |
| Acesso combinado no boca a boca | Permissão por módulo e por página, cuidada pelo RH | RH e toda a equipe |
| Relatório montado na correria, de memória | Relatório nascendo do dado lançado na operação | Coordenação e financiador |

### Da inscrição ao certificado, sem redigitar

O segundo resultado é o ciclo completo da turma dentro de um lugar só.
A história começa na pré-inscrição e termina no resultado final.
No caminho, a pesquisa de entrada mostra quem chegou.
A frequência mostra quem permaneceu, aula a aula.
A satisfação mostra como a experiência foi vivida.
E a pesquisa de saída mostra como o aluno sai, comparado com como entrou.
O certificado fecha esse ciclo com o nome que nasceu lá na inscrição.
Ninguém precisa digitar o mesmo nome de novo a cada etapa.
Menos redigitação significa menos erro de nome, de documento e de turma.
E significa mais tempo da equipe para acompanhar gente, não arquivo.

### Relatório para o financiador, com evidência

O terceiro resultado aparece na hora de prestar contas.
Quem financia um projeto social quer saber quem foi atendido e o que mudou.
No Besouro SIS, essa resposta não depende da memória de ninguém.
O perfil de quem entrou está na pesquisa de entrada.
A permanência está na frequência lançada pelo facilitador.
A avaliação do curso está na pesquisa de satisfação.
A mudança percebida está na comparação entre entrada e saída.
E a ligação com cliente e contrato está registrada no projeto.
A coordenação abre as áreas da turma, confere cada leitura e exporta o que precisa.
A auditoria ainda mostra quem acessou e quem alterou o quê.
Isso transforma a prestação de contas num ato de conferência, não de caça ao arquivo.
Para o financiador, é confiança. Para a equipe, é alívio no fim do projeto.

### O impacto que não aparece em gráfico

Tem um impacto mais silencioso, que eu faço questão de registrar.
O aluno responde pelo celular, sem conta e sem senha para esquecer.
O facilitador lança a frequência numa tela só dele, sem menu gigante.
A pessoa nova da equipe entra e vê só o que o trabalho dela pede.
E quem se perde tem manual, videoaula e tour guiado dentro do próprio sistema.
Sistema que a equipe consegue usar sozinha é sistema que continua vivo.
No fim, o Besouro SIS não substitui o cuidado humano com o aluno.
Ele tira a burocracia do caminho para esse cuidado acontecer melhor.

---

<a id="stack"></a>

## 🛠️ Stack que eu usei

Eu escolhi ferramentas conhecidas, estáveis e boas de manter.
Nada de tecnologia da moda só para parecer moderno no currículo.

| Camada | Tecnologia | Por que eu usei |
| --- | --- | --- |
| Interface | React 18 | Componentes reutilizáveis e ecossistema maduro |
| Linguagem | TypeScript 5 | Tipo certo evita erro bobo antes de ir para produção |
| Build | Vite 5 | Sobe rápido no desenvolvimento e gera pacote leve |
| Estilo | Tailwind CSS 3 | Visual consistente sem brigar com arquivo de estilo gigante |
| Componentes | Radix e shadcn | Acessibilidade e comportamento prontos e bem testados |
| Rotas | React Router | Navegação por módulo, com rota protegida por permissão |
| Dados na tela | TanStack Query | Cache, recarregamento e estado de servidor sob controle |
| Formulários | React Hook Form e Zod | Validação clara, com mensagem de erro que a pessoa entende |
| Gráficos | Recharts | Painéis e indicadores legíveis para a coordenação |
| Banco de dados | PostgreSQL | Dado relacional sério, com regra de acesso por linha |
| Integração | API REST | Comunicação clara entre a tela e o banco |
| Arquivos | jsPDF e XLSX | Certificado em PDF e relatório em planilha |
| Ícones | Lucide | Ícone limpo e consistente em todas as telas |

### Arquitetura em linguagem simples

Pense no sistema em três camadas que conversam entre si.
A primeira camada é a tela, feita em React com TypeScript.
Ela é dividida por módulo: educacional, empresarial, facilitador e RH.
Cada módulo tem seu menu, suas páginas e seus componentes próprios.
Componentes que se repetem ficam numa pasta comum e são reaproveitados.

A segunda camada é a comunicação, feita por API REST.
A tela pede o dado, a API responde, e a tela mostra.
O TanStack Query cuida do cache para a tela não ficar pedindo à toa.
Quando algo muda, a tela atualiza sem a pessoa precisar recarregar a página.

A terceira camada é o banco de dados PostgreSQL.
É lá que moram alunos, turmas, contratos, pessoas e respostas.
A regra de acesso por linha protege o dado conforme o perfil.
Ou seja, a permissão não vive só no botão escondido da tela.
Ela vive também no banco, que é onde a proteção precisa estar.
A autenticação garante que só entra quem tem conta e convite.
As páginas públicas são a exceção controlada, só para responder formulário.

```text
Aluno no celular --► página pública --► API REST --► PostgreSQL
Equipe logada   --► tela React     --► API REST --► PostgreSQL
                                          |
                                          `-► PDF, planilha e relatório
```

Na organização do código, eu separei página, componente e regra.
Página monta a tela, componente é a peça reutilizável.
Contexto guarda o estado global, como usuário logado e tema.
Hook guarda a lógica que se repete em mais de uma tela.
Essa separação é o que permite o sistema crescer sem virar bagunça.
Com 48 páginas, organização não é luxo, é sobrevivência.

---

<a id="meu-papel"></a>

## 👩🏾‍💻 Meu papel no projeto

Eu sou a Nathália Carvalho, engenheira de software e desenvolvedora fullstack júnior.
Também sou professora de Biologia, e isso muda o jeito que eu programo.
Na Territorialize, de agosto de 2025 a maio de 2026, eu liderei a equipe júnior.
Nosso trabalho era automação e inteligência artificial aplicadas à operação.
O Besouro SIS nasceu dentro dessa realidade de agência de fomento social.

Meu papel juntou três frentes ao mesmo tempo.
A primeira frente foi entender a operação de verdade, ouvindo a equipe.
Eu perguntei onde a planilha quebrava e onde o retrabalho morava.
A segunda frente foi desenhar o fluxo do sistema a partir dessa escuta.
Foi daí que saiu o ciclo de 7 áreas da turma, que é o coração do projeto.
A terceira frente foi construir e evoluir o sistema com a equipe.
Eu organizei as entregas, priorizei o que destravava a operação primeiro.
E cuidei para a tela falar a língua de quem usa, não a língua do programador.

Ser professora me ajudou em cada decisão de tela.
Quem já deu aula sabe que instrução confusa gera pergunta repetida.
Por isso o sistema tem manual online, videoaulas e tour guiado.
Por isso o formulário público é simples e pensado para celular.
Por isso a mensagem de erro explica o que fazer, em vez de só reclamar.
Tecnologia boa, para mim, é tecnologia que a pessoa consegue usar sozinha.

Também foi a sala de aula que me ensinou a olhar para o ciclo inteiro.
Professor não pensa só na aula de hoje, pensa no ano do aluno.
No Besouro SIS, eu pensei do mesmo jeito com a turma.
Não basta inscrever, tem que acompanhar, ouvir e fechar bem.
A pesquisa de entrada e a de saída existem por causa desse olhar.
Comparar como o aluno chegou e como ele saiu é prestar contas com verdade.

### O que eu aprendi construindo

| Aprendizado | Como ele aparece no sistema |
| --- | --- |
| Ouvir antes de codar | O ciclo de 7 áreas veio da operação, não da minha cabeça |
| Permissão é regra de negócio | Acesso por módulo, página e linha do banco |
| Planilha não morre de um dia para o outro | Importação de planilha nas áreas da turma |
| Celular é a tela principal do aluno | Páginas públicas simples e diretas |
| Relatório nasce na operação | Dado lançado uma vez alimenta todas as leituras |
| Equipe júnior cresce com processo | Entrega organizada, prioridade clara e revisão constante |

---

<a id="como-testar"></a>

## 🧪 Como testar

A forma mais rápida de conhecer o Besouro SIS é a demonstração pública.
Ela roda com dados de exemplo, feitos só para você navegar sem medo.
Nenhum dado real de aluno ou de cliente aparece ali.

**[▶️ Abrir a demonstração](https://nathycarvalhodev.github.io/besouro-sis/)**

### Roteiro sugerido de teste

1. Abra a demonstração e olhe a tela inicial com calma.
2. Entre no módulo educacional e passe pelo dashboard.
3. Abra um projeto e veja o dashboard e o perfil demográfico dele.
4. Abra uma turma e navegue pelas 7 áreas do ciclo.
5. Veja a lista de matrículas e abra a ficha de um aluno de exemplo.
6. Passe pela área empresarial e abra clientes e contratos.
7. Entre na área do facilitador e veja agenda e minhas turmas.
8. Abra a tela de frequência e imagine o lançamento da aula.
9. Passe pela área de RH e veja pessoas, cargos e setores.
10. Abra os tickets e veja o quadro Kanban funcionando.
11. Se quiser falar comigo, abra uma solicitação pelo botão de Tickets.

### Rodando o projeto no seu computador

Se você é pessoa desenvolvedora e quer rodar localmente, o caminho é este.
Você precisa do Node.js instalado e de um banco PostgreSQL configurado.
As variáveis de ambiente ficam num arquivo próprio, fora do código.
Nunca coloque chave ou senha direto no código-fonte.

```bash
# 1. Instalar as dependências
npm install

# 2. Configurar as variáveis de ambiente
# copie o arquivo de exemplo e preencha com os seus valores
cp .env.example .env

# 3. Subir o ambiente de desenvolvimento
npm run dev

# 4. Gerar a versão de produção
npm run build

# 5. Conferir a versão gerada
npm run preview
```

| Comando | O que ele faz |
| --- | --- |
| `npm run dev` | Sobe o sistema em modo de desenvolvimento |
| `npm run build` | Gera a versão otimizada para publicação |
| `npm run preview` | Mostra a versão gerada, do jeito que vai ao ar |
| `npm run lint` | Confere padrão e qualidade do código |

---

<a id="observacoes"></a>

## 📝 Observações honestas

Eu prefiro ser transparente aqui, como eu seria numa entrevista.
A demonstração pública usa dados de exemplo, criados para navegação.
Ela serve para você conhecer as telas e os fluxos do sistema.
O ambiente real de operação, com dado de verdade, não fica exposto.
Isso é cuidado com aluno, com cliente e com a equipe.

Este repositório apresenta o projeto e a sua documentação completa.
O código completo da operação permanece protegido, como deve ser.
Em entrevista, eu apresento a arquitetura e trechos selecionados com prazer.
Eu explico cada decisão, inclusive as que eu faria diferente hoje.
Sistema real tem troca, tem limite e tem aprendizado, e eu não escondo isso.

Também vale dizer o que este projeto não tenta ser.
Ele não é um sistema financeiro completo, nem folha de pagamento.
Ele não substitui o trabalho humano de acompanhar o aluno de perto.
Ele organiza a informação para esse trabalho humano acontecer melhor.
Ferramenta nenhuma faz o vínculo que um bom facilitador faz em sala.
O que a ferramenta faz é tirar a burocracia do caminho desse vínculo.

Se você chegou até aqui, obrigada pela leitura e pelo tempo.
Se testar a demonstração, me conta o que achou pelo botão de Tickets.
Crítica boa me ajuda a crescer como desenvolvedora e como professora.
E se você está contratando, eu adoraria conversar sobre o seu time.

---

<div align="center">

### 🪲 Besouro SIS

*Da pré-inscrição ao certificado, a vida inteira da turma num só lugar.*

**Nathália Carvalho** · Desenvolvedora fullstack · Professora de Biologia

[LinkedIn](https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque/) · [Testar a demonstração](https://nathycarvalhodev.github.io/besouro-sis/)

</div>
