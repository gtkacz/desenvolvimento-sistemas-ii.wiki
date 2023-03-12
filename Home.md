# Cenário de negócio / Concepção:

 1. O problema ou oportunidade percebida: O problema percebido é a falta de uma plataforma digital que permita que jogadores amadores encontrem e agendem partidas de futebol com facilidade.

 2. A razão ou justificativa para esta demanda: A justificativa para a demanda é que muitos jogadores de futebol amador encontram dificuldades em encontrar outras pessoas para jogar, muitas vezes tendo que recorrer a grupos de WhatsApp ou Facebook para organizar partidas.

 3. A descrição sucinta do produto de software que será produzido: O produto de software será um aplicativo de celular que permitirá que jogadores amadores encontrem outros jogadores para jogar futebol, criem e se inscrevam em partidas, e também permitirá que organizadores de partidas gerenciem suas partidas.

 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto: Os clientes e usuários principais do aplicativo serão jogadores de futebol amador que buscam jogar partidas em grupo. Outros envolvidos incluem organizadores de partidas e possivelmente locais onde as partidas serão realizadas.

 5. Identifique os principais critérios de qualidade para o produto: Os principais critérios de qualidade para o produto incluem facilidade de uso, confiabilidade, disponibilidade, segurança dos dados dos usuários e escalabilidade para lidar com uma grande quantidade de usuários e partidas.


***


# Modelo de caso de uso

###  1. Casos de uso por ator: 

 | Jogador                    | Organizador de partida        |
 |:--:                        |:--:                           |
 |Encontrar partidas          | Criar uma partida             |
 |Se inscrever em uma partida | Gerenciar a lista de jogadores|
 |Criar uma partida           | Cancelar uma partida          |
 |Avaliar jogadores           |


###  2. Descrições resumidas dos casos de uso:

* **Encontrar partidas:** O jogador abre o aplicativo e clica na opção "Encontrar Partidas". O aplicativo exibe uma lista de partidas disponíveis próximas à localização do jogador. O jogador filtra a lista de partidas por data, horário, número de jogadores e/ou distância. O jogador seleciona uma partida da lista e visualiza mais informações sobre a partida, como horário, local, número de jogadores inscritos e avaliação dos jogadores. Se o jogador estiver interessado em participar da partida, ele clica em "Inscrever-se". 

* **Se inscrever em uma partida:** Após o jogador se interessar em participar da partida, ele clica em "Inscrever-se". O aplicativo solicita que o jogador confirme sua presença na partida. O jogador confirma sua presença e envia suas informações, como nome, telefone e posição no campo, para o organizador da partida. O organizador da partida recebe a confirmação da inscrição do jogador e adiciona o jogador à lista de jogadores da partida.

* **Criar uma partida:** O usuário abre o aplicativo e clica na opção "Criar Partida". O aplicativo solicita que o usuário preencha informações sobre a partida, como local, horário, número de jogadores necessários e tipo de jogo. O jogador preenche as informações e envia a solicitação de criação da partida. O aplicativo confirma a criação da partida e exibe uma mensagem informando que a partida foi criada com sucesso. O usuário é redirecionado para a tela de gerenciamento da partida recém-criada, onde pode visualizar a lista de jogadores inscritos, gerenciar as inscrições e cancelar a partida se necessário.

* **Avaliar jogadores:** O jogador abre o aplicativo e acessa a lista de partidas em que ele participou. O jogador seleciona a partida em que deseja avaliar outros jogadores. O aplicativo exibe a lista de jogadores que participaram da partida selecionada. O jogador clica no botão de avaliação ao lado do nome do jogador que deseja avaliar. O aplicativo solicita que o jogador atribua uma nota ao jogador avaliado, indicando sua habilidade, fair play, comportamento etc. O jogador atribui a nota e confirma a avaliação. O aplicativo confirma a avaliação e atualiza a pontuação do jogador avaliado. O jogador pode visualizar a pontuação atualizada do jogador avaliado na lista de jogadores da partida.

* **Gerenciar a lista de jogadores:** O organizador de partida abre o aplicativo e acessa a lista de partidas que ele criou. O organizador de partida seleciona a partida em que ele deseja gerenciar a lista de jogadores. O aplicativo exibe a lista de jogadores inscritos para participar da partida selecionada. O organizador de partida pode visualizar as informações dos jogadores, como nome, foto, habilidades e dados de contato. O organizador de partida pode confirmar a inscrição de um jogador clicando em um botão de confirmação ao lado do nome do jogador. O organizador de partida pode rejeitar a inscrição de um jogador clicando em um botão de rejeição ao lado do nome do jogador. O organizador de partida pode adicionar um novo jogador à lista de inscritos clicando em um botão de adição e fornecendo as informações do jogador. O organizador de partida pode remover um jogador da lista de inscritos clicando em um botão de remoção ao lado do nome do jogador. O aplicativo confirma as alterações na lista de jogadores e notifica os jogadores sobre a confirmação ou rejeição de suas inscrições.

* **Cancelar uma partida:** O organizador de partida acessa a lista de partidas criadas por ele. O organizador de partida seleciona a partida que deseja cancelar. O organizador de partida confirma que deseja cancelar a partida. O sistema notifica os jogadores inscritos na partida que a mesma foi cancelada. O sistema remove a partida cancelada da lista de partidas.


###  3. Caso de uso crítico: Se inscrever em uma partida

**Descrição completa:**
 O jogador inicia o aplicativo e procura por partidas disponíveis próximas à sua localização. Ele seleciona uma partida e verifica se há vagas disponíveis. Se houver, ele fornece suas informações e confirma sua inscrição. O sistema envia uma notificação ao organizador da partida, que pode confirmar ou rejeitar a inscrição. Se a inscrição for confirmada, o jogador é adicionado à lista de jogadores inscritos na partida e recebe uma confirmação. Caso contrário, o jogador é informado da rejeição e pode procurar outras partidas disponíveis.

###  4. Diagrama de caso de uso UML

![Diagrama de caso de uso](https://i.imgur.com/ewTZmyF.png)