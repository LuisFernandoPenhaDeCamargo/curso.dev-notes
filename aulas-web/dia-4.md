# Dia 4

## Sumário

- [Protocolos e rodando o site de forma local](#protocolos-rodando-site-forma-local),
- [Página inicial](#pagina-inicial),
- [Um desafio importante](#desafio-importante).

## <a id="protocolos-rodando-site-forma-local">Protocolos e rodando o site de forma local</a>

Protocolos:

- HTTP: Hyper**t**ext Transfer Protocol — hypertext representa documentos que contém referências para outros documentos. O HTTP é um protocolo que define regras para a transferência desses documentos,
- FTP: File Transfer Protocol — protocolo voltado para transferência de arquivos,
- SMTP: Simple Mail Transfer Protocol — um dos padrões utilizados para envio de mensagens de e-mail.

Um **protocolo** é essencialmente um acordo, um conjuto de regras conhecidas entre duas partes que desejam se comunicar. Ele define, por exemplo: como iniciar uma conversa, em que lugar eu preencho o que eu quero de informação, como interpretar o que chega, onde começa e onde termina cada pedaço de dado.

**A Analogia do "Telefone sem Fio"**

Pense em um protocolo como a brincadeira "telefone sem fio". Essa brincadeira é, na prática, um protocolo definido entre crianças: a informação deve ser sussurada no ouvido da próxima criança até chegar à última.

O "protocolo", porém, não possui um algoritmo de conferência de erro — não há verificação para garantir que a mensagem (o payload) é transmitido de forma integral entre os proxies (entre as crianças) e essa era a graça da brincadeira.

**Perca de Informações e o Papel do TCP**

A mesma "perda" acontece na internet: nem tudo o que é transmitido chega ao destino. Por isso, o protocolo **TCP** possui um mecanismo de Error Recovery. Se um pacote não chega ao destino, o TCP detecta o problema e solicita o reenvio — repetindo o processo até que todas as partes saibam que a informação foi transmitida com integridade.

**Protocolos sobre Protocolos**

Um protocolo pode ser construído sobre o outro. Por exemplo:

- **HTTP** define como informações web são trocadas entre cliente e servidor,
- Essas informações podem ser transmitidas sobre o **TCP**, que garante a integridade dos dados,
- Para que esses dados trafeguem fisicamente pelos "túneis" da internet, utiliza-se o **IP** — **Internet Protocol**.

**Nem Sempre Usar TCP é Obrigatório**

Em cima do protocolo IP **não é obrigatório** usar TCP. A garantia que o TCP oferece tem um custo: a comunicação fica mais lenta, pois exige confirmações, verificações e retransmissões — como um seguro. E nem sempre você quer pagar por esse "seguro".

Exemplo: em uma chamada no Zoom ou Skype, perder um frame não é problema. É melhor perder um ou outro frame do que pausar tudo para reenviar dados atrasados — esse fram perdido já se tornou informação velha. Nesses casos, é muito comum usar o **UDP**.

**UDP — User Datagram Protocol**

Datagram significa um pedaço de informação autocontido: cada pacote é independente e não depende de negociações ou conferência entre as partes.

Em jogos, o UDP é muito comum. Quando ocorre perda de pacotes, aplica-se **interpolação**: se o jogador estava em um ponto e pula para outro, o jogo tenta "preencher" o caminho entre as posições. É isso que faz alguns jogadores "teleportarem", o famoso lag.

O HTTP é o protocolo que o nosso servidor web utilizará para transmitir os dados das páginas — e é exatamente o mesmo protocolo que o navegador entende e sabe interpretar.

Os scripts definidos no arquivo de manisfesto funcionam, na prática, como atalhos para comandos do projeto.

## <a id="pagina-inicial">Página inicial</a>

Criação dos arquivos de página e da página inicial dentro do projeto.

O Next.js usa um sistema chamado **File-Based Routing** (Roteamento Baseado em Arquivos). Isso significa que **todo arquivo JavaScript ou TypeScript colocado dentro do diretório pages automaticamente se transforma em uma rota**.

O nome "index" é uma convenção importante. Ele significa "índice", como o índice de um livro. Essa convenção se tornou um padrão tão grande que praticamente qualquer servidor web interpretará index como a página padrão de um diretório, servindo como porta de entrada para outras páginas.

```
⌄ pages
    ⌄ produtos
        index.js ————————→ site.com/produtos
    index.js ————————————→ site.com/
    recuperar-senha.js ——→ site.com/recuperar-senha
    sobre.js ————————————→ site.com/sobre
```

**Como o Next.js Entegra Páginas ao Mundo**

O Next.js cuida da conexão entre o navegador e o servidor, gerenciando as rotas e transformando cada função dentro de cada arquivo da pasta **pages** em um componente React — é isso que efetivamente é entregue ao cliente.

É uma convenção componentes React utilizarem PascalCase.

Dentro de um arquivo JavaScript/TyperScript podem existir várias funções, mas o Next.js precisa saber **qual delas deve ser usada para renderizar a página**. Para isso utilizamos: `export default` — indica qual componente principal será renderizado, como se fosse um índice de funções/componentes. Esse componente pode chamar outros, formando o layout, links, botões e toda a estrutura visual da página.

**Codespaces — sobre Portas Encaminhadas (Forwarded Ports)**

Quando um aplicativo em execução em um codespace imprime a saída para o terminal que contém uma URL do localhost, como `http://localhost:PORT` ou `http://127.0.0.1:PORT`, a porta é encaminhada automaticamente. Isso acontece porque o sistema fica analisando a saída do terminal em busca desses endereços, e quando encontra, cria o redirecionamento.

Esse encaminhamento torna possível que serviços rodando no seu ambiente privado sejam acessados pela internet através de um endereço seguro gerado pelo Codespaces.

Caso o encaminhamento automático falhe, também foi explicado como **encaminhar portas manualmente**.

Mesmo com o encaminhamento automático, é necessário **tornar usa visibilidade pública** para que outras pessoas consigam acessar seu serviço web.

Além disso, sempre que você salva uma alteração no código, o servidor é recompilado automaticamente e a página é atualizada em tempo real — sem que você precise recarregá-la manualmente.

## <a id="desafio-importante">Um desafio importante</a>

Foi proposto um único desafio: **impactar alguém**, provocar alguma reação em outra pessoa. O objetivo é alinhar o conhecimento para que você desenvolva uma mentalidade capaz de usar ferramentas, concluir projetos e gerar impacto.

Esse desafio será realizado por meio de um site cujo link deverá ser público — ele representará nosso "pequeno espaço" na internet. Vamos desenvolvê-lo com consciência e pragmatismo, "inspirando e expirando enquanto caminhamos, e não inspirando uma única vez no início, prendendo a respiração, saindo correndo e só respirando de novo no final".

---

### ⬅️ [Voltar para Dia 4 no README](../README.md#dia-4)