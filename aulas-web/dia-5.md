# Dia 5

git log -> lista todas as fotos existentes do seu repositório, todos os commits


comandos inicias importantes do Git (comandos que não necessitam de conexão a internet).

funcionalidade "Local History" do VS Code, história dos sistemas de versionamento, sistemas de versionamento centralizados vs. distribuídos, ferramenta de listagem de arquivos (`ls`).

## Sumário

- [Onde fica o "Git"? E como era feito antes disso?](#onde-fica-git-como-era-feito-antes-disso)
- [Git Log (e o Jogo dos 7 Erros)](#git-log-jogo-sete-erros)
- [Git Commit (e a Escada Infinita)](#git-commit-escada-infinita)
- [Git Diff e Amend (e a Viagem no Tempo)](#git-diff-amend-viagem-tempo)

## <a id="onde-fica-git-como-era-feito-antes-disso">Onde fica o "Git"? E como era feito antes disso?</a>

O VS Code possui um recurso chamado **Local History**. Na árvore de arquivos (`Explorer`), existe a seção `TIMELINE`, que registra todas as alterações feitas em um arquivo — independentemente do tempo transcorrido ou de você ter fechado e aberto o editor. Ao clicar em um item dessa lista, o VS Code abre uma versão anterior do arquivo (com a data correspondente) e destaca as diferenças em relação à versão atual. Ao clicar com o botão direito (`RIGHT CLICK`) em qualquer item da timeline, várias opções são exibidas, incluindo a possibilidade de deletar entradas — útil caso alguma alteração registrada contenha informações sensíveis.

Antes de existirem sistemas modernos de controle de versão, a prática comum era simplesmente **duplicar a pasta inteira** que continha o projeto e renomeá-la com o número da versão. Esse método funcionava apenas para alterações feitas por uma única pessoa. Mas como lidar quando **duas ou mais pessoas** modificavam os mesmos arquivos — você com a sua cópia na sua máquina, e outra pessoa com a cópia dela na máquina dela — e agora vocês precisam unir esse código? Como lembrar **quais** arquivos foram alterados? Como evitar sobrescrever o trabalho de outra pessoa? Esse tipo de abordagem rapidamente se tornava caótica.

Para resolver esse problema surgiu algo fundamental: o **versionamento de código**. O primeiro sistema digital desse tipo foi o **SCCS (Source Code Control System)**, criado em 1972 pela Bell Labs. Depois vieram outros: **RCS (1982)**, **CVS (1986)**, **SVN (2000)**, até chegarmos ao **Git**, criado em 2005 por Linus Torvalds para atender às necessidades de um melhor versionamento para o Linux.

Todos esses sistemas anteriores ao Git eram **centralizados**. Havia um único repositório principal em um servidor, e as pessoas "alugavam" (faziam checkout de) arquivos para poder editá-los. Enquanto um arquivo estava alugado por alguém, ele ficava **bloqueado para alterações** para outras pessoas — ainda que todos pudessem visualizá-lo. O repositório central funcionava como um hotel: os arquivos saíam dele, mas só podiam ser alterados por quem havia feito o checkout. Isso podia gerar problemas como, por exemplo, algúem esquecer de fazer check-in antes de sair de férias, criando cenários nada produtivos.

Essa trava existia para evitar o maior vilão dos sistemas antigos: o **merge** — a junção de alterações feitas em paralelo por pessoas diferentes no mesmo arquivo. A lógica era simples: se duas pessoas não podem editar o mesmo arquivo ao mesmo tempo, **não existe conflito**. Porém, esse modelo gerava gargalos enormes, especialmente em equipes grandes ou em situações emergenciais.

Com o avanço dos algoritmos de merge, essa abordagem foi superada, e o controle passou a ser **distribuído**. Em sistemas distribuídos, como o Git, **todas as pessoas têm uma cópia completa do repositório**, podendo trabalhar livremente sem bloquear ninguém. Se duas pessoas modificarem o mesmo arquivo, o Git tenta automaticamente mesclar as alterações. Se não conseguir, um **merge conflict** é criado, exigindo intervenção manual.

Esses conflitos acontecem, por exemplo, quando duas pessoas editam a mesma linha, quando blocos inteiros são movidos, ou quando um arquivo é deletado enquanto outra pessoa ainda faz alterações baseadas nele. A resolução do conflito é feita localmente, ou em plataformas como GitHub, e somente depois as alterações são integradas ao repositório principal.

Esse comportamento distribuído fica claro quando observamos o repositório `clone-tabnews`: ele existe simultaneamente no GitHub, no Codespaces, na sua máquina local e em qualquer outro lugar onde for clonado. A palavra **clone** nẽo é figurativa — esses repositórios são cópias completas do repositório principal.

Todo os dados necessários para o versionamento de código ficam armazenados na sua máquina, em um diretório oculto chamado **.git**. É esse diretório que permite executar a maior parte dos comandos do Git sem depender da internet, pois eles interagem diretamente com ele — e não com servidores externos. A presença do diretório **.git** dentro de uma pasta é o que transforma essa pasta em um repositório Git.

Foi utilizada a ferramenta de listagem `ls` para mostrar a presença do diretório **.git**, por meio do comando `ls -la`.

## <a id="git-log-jogo-sete-erros">Git Log (e o Jogo dos 7 Erros)</a>



## <a id="git-commit-escada-infinita">Git Commit (e a Escada Infinita)</a>

## <a id="git-diff-amend-viagem-tempo">Git Diff e Amend (e a Viagem no Tempo)</a>

---

### ⬅️ [Voltar para Dia 5 no README](../README.md#dia-5)