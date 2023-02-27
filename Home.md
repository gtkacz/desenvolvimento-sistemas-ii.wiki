# Cenário de negócio / Concepção:

 _1._ O problema ou oportunidade percebida: O problema percebido é a falta de uma plataforma digital que permita que jogadores amadores encontrem e agendem partidas de futebol com facilidade.

 _2._ A razão ou justificativa para esta demanda: A justificativa para a demanda é que muitos jogadores de futebol amador encontram dificuldades em encontrar outras pessoas para jogar, muitas vezes tendo que recorrer a grupos de WhatsApp ou Facebook para organizar partidas.

 _3._ A descrição sucinta do produto de software que será produzido: O produto de software será um aplicativo de celular que permitirá que jogadores amadores encontrem outros jogadores para jogar futebol, criem e se inscrevam em partidas, e também permitirá que organizadores de partidas gerenciem suas partidas.

 _4._ Identifique os clientes, usuários e demais envolvidos/impactados com o produto: Os clientes e usuários principais do aplicativo serão jogadores de futebol amador que buscam jogar partidas em grupo. Outros envolvidos incluem organizadores de partidas e possivelmente locais onde as partidas serão realizadas.

 _5._ Identifique os principais critérios de qualidade para o produto: Os principais critérios de qualidade para o produto incluem facilidade de uso, confiabilidade, disponibilidade, segurança dos dados dos usuários e escalabilidade para lidar com uma grande quantidade de usuários e partidas.


***


# Modelo de caso de uso

 _1. Casos de uso por ator: _

 | Jogador                    | Organizador de partida        |
 |:--:                        |:--:                           |
 |Encontrar partidas          | Criar uma partida             |
 |Se inscrever em uma partida | Gerenciar a lista de jogadores|
 |Criar uma partida           | Cancelar uma partida          |
 |Avaliar jogadores           |


 _2. Descrições resumidas dos casos de uso:_

* **Encontrar partidas:** o jogador visualiza uma lista de partidas disponíveis próximas à sua localização.
* **Se inscrever em uma partida:** o jogador se inscreve em uma partida existente, fornecendo seus dados e confirmando sua presença.
* **Criar uma partida:** o jogador cria uma nova partida, definindo local, horário e número de jogadores necessários.
* **Avaliar jogadores:** o jogador avalia outros jogadores com base em sua habilidade, fair play, etc.

* **Criar uma partida:** o organizador de partida cria uma nova partida, definindo local, horário e número de jogadores necessários.
* **Gerenciar a lista de jogadores:** o organizador de partida gerencia a lista de jogadores inscritos em uma partida, confirmando ou rejeitando inscrições.
* **Cancelar uma partida:** o organizador de partida cancela uma partida existente.


 _3. Caso de uso crítico: Se inscrever em uma partida_

**Descrição completa:**
 O jogador inicia o aplicativo e procura por partidas disponíveis próximas à sua localização. Ele seleciona uma partida e verifica se há vagas disponíveis. Se houver, ele fornece suas informações e confirma sua inscrição. O sistema envia uma notificação ao organizador da partida, que pode confirmar ou rejeitar a inscrição. Se a inscrição for confirmada, o jogador é adicionado à lista de jogadores inscritos na partida e recebe uma confirmação. Caso contrário, o jogador é informado da rejeição e pode procurar outras partidas disponíveis.