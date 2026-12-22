# Demiurgo – Minecraft 26.3 (Forge)

Uma IA local que age como um deus no seu mundo: você pede, ela faz. Aperte **G** e escreva.

São duas versões do mesmo mod. **Use só uma por vez.**

| Arquivo | Para quê |
|---|---|
| `Demiurgo-NoMod-Friendly-26.3-3.0.0.jar` | Só você precisa do mod. Amigos sem mod nenhum entram no seu mundo LAN e veem tudo. |
| `Demiurgo-Mod-Friendly-26.3-3.0.0.jar` | Também cria texturas, modelos, itens, blocos e criaturas do zero. Quem joga junto precisa do mesmo mod. |

## Instalar

1. **Minecraft 26.3 com Forge 66** (testado na 66.1.13; usa Java 25, que o launcher já traz).
2. Copie **um** dos arquivos para a sua pasta `mods`.
3. Abra o llama-server na porta 8080 com `--jinja` (sem isso as ferramentas não funcionam) e pelo menos 32 mil tokens de contexto. Outro endereço: G → Ajustes → IA.
4. Entre num mundo e aperte **G**.

## O menu (tecla G)

| Aba | O que tem |
|---|---|
| Conversa | seus pedidos, as respostas e cada coisa que a IA fez |
| Grimório | todas as ferramentas, com busca |
| Ajustes | IA, personalidade, chat, permissões, mundo |
| Jogadores | quem pode usar a IA |
| Registro | o que ela pensou no último pedido |

A tecla muda em Opções → Controles.

## Jogar em LAN

- Abra o mundo para LAN como sempre. **O seu PC roda a IA para todos.**
- **Amigo sem mod:** pede com `/deus <pedido>` ou escrevendo `deus, <pedido>` no chat.
- **Amigo com o mod:** usa o menu com G. Não precisa ter IA no PC dele.
- Por padrão todos podem pedir. Para limitar: G → Jogadores, ou G → Ajustes → Permissões.
- Banir, dar op, mexer na configuração e no código do jogo é só para você e para quem você fez operador, mesmo que um convidado peça para a IA.
- O Minecraft exige conta original de quem entra por LAN; isso não é do mod.

## Pedidos

Pode exagerar. Estes foram testados de verdade, com um modelo pequeno (9B):

- "transforma a lua num queijo gigante que cai do céu, explode e vira um exército de galinhas de armadura de diamante montadas em zumbis"
- "cria um chefe final: um axolote de 10 blocos de altura com 500 de vida, 3 fases, que fala comigo no chat e dropa uma coroa que dá pra vestir"
- "faz o chão virar lava por onde eu passar, mas só enquanto eu segurar uma batata chamada Batata do Apocalipse, que me dá gravidade da lua"
- "quero uma loja na tela onde eu troco terra por diamante, e um botão que sorteia um castigo"
- "inverte a gravidade de todo mundo por 10 segundos, em câmera lenta e com as cores invertidas"

Quando nenhuma das ferramentas serve, a IA escreve os próprios comandos e scripts.

| Comando | O que faz |
|---|---|
| `/deus cancelar` | desiste do seu pedido e para a sua obra |
| `/deus parar` | encerra desastres, scripts e repetições seus |
| `/deus desfazer` | desfaz a última construção |
| `/deus permitir <nome>`, `/deus bloquear <nome>` | libera ou tira alguém (só você e operadores) |
| `/deus cancelar tudo` | para tudo, de todos (só você e operadores) |

## Bom saber

- Modelos maiores acertam mais nos pedidos longos. Com um de 9B, os pedidos acima levaram de 20 a 55 segundos.
- Blocos são desfeitos com `/deus desfazer`. Explosões e criaturas, não: faça cópia de um mundo de que você gosta.
- Memórias, regras e itens especiais ficam guardados com o mundo.
