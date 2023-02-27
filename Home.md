# Cenário de negócio / Concepção:

 1. O problema ou oportunidade percebida: O problema percebido é a falta de uma plataforma digital que permita que jogadores amadores encontrem e agendem partidas de futebol com facilidade.

 2. A razão ou justificativa para esta demanda: A justificativa para a demanda é que muitos jogadores de futebol amador encontram dificuldades em encontrar outras pessoas para jogar, muitas vezes tendo que recorrer a grupos de WhatsApp ou Facebook para organizar partidas.

 3. A descrição sucinta do produto de software que será produzido: O produto de software será um aplicativo de celular que permitirá que jogadores amadores encontrem outros jogadores para jogar futebol, criem e se inscrevam em partidas, e também permitirá que organizadores de partidas gerenciem suas partidas.

 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto: Os clientes e usuários principais do aplicativo serão jogadores de futebol amador que buscam jogar partidas em grupo. Outros envolvidos incluem organizadores de partidas e possivelmente locais onde as partidas serão realizadas.

 5. Identifique os principais critérios de qualidade para o produto: Os principais critérios de qualidade para o produto incluem facilidade de uso, confiabilidade, disponibilidade, segurança dos dados dos usuários e escalabilidade para lidar com uma grande quantidade de usuários e partidas.


***


# Modelo de caso de uso

 1. Casos de uso por ator: 

 | Jogador                    | Organizador de partida        |
 |:--:                        |:--:                           |
 |Encontrar partidas          | Criar uma partida             |
 |Se inscrever em uma partida | Gerenciar a lista de jogadores|
 |Criar uma partida           | Cancelar uma partida          |
 |Avaliar jogadores           |


 2. Descrições resumidas dos casos de uso:

* **Encontrar partidas:** o jogador visualiza uma lista de partidas disponíveis próximas à sua localização.
* **Se inscrever em uma partida:** o jogador se inscreve em uma partida existente, fornecendo seus dados e confirmando sua presença.
* **Criar uma partida:** o jogador cria uma nova partida, definindo local, horário e número de jogadores necessários.
* **Avaliar jogadores:** o jogador avalia outros jogadores com base em sua habilidade, fair play, etc.

* **Criar uma partida:** o organizador de partida cria uma nova partida, definindo local, horário e número de jogadores necessários.
* **Gerenciar a lista de jogadores:** o organizador de partida gerencia a lista de jogadores inscritos em uma partida, confirmando ou rejeitando inscrições.
* **Cancelar uma partida:** o organizador de partida cancela uma partida existente.


 3. Caso de uso crítico: Se inscrever em uma partida

**Descrição completa:**
 O jogador inicia o aplicativo e procura por partidas disponíveis próximas à sua localização. Ele seleciona uma partida e verifica se há vagas disponíveis. Se houver, ele fornece suas informações e confirma sua inscrição. O sistema envia uma notificação ao organizador da partida, que pode confirmar ou rejeitar a inscrição. Se a inscrição for confirmada, o jogador é adicionado à lista de jogadores inscritos na partida e recebe uma confirmação. Caso contrário, o jogador é informado da rejeição e pode procurar outras partidas disponíveis.

 4. ![Diagrama de caso de uso](https://i.imgur.com/ewTZmyF.png)
```plantuml
@startuml
    left to right direction

    actor Jogador
    actor "Organizador de partida" as Organizador

    Jogador --> (Encontrar partidas)
    Jogador --> (Inscrever em uma partida)
    Jogador --> (Avaliar jogadores)

    Jogador --> (Criar uma partida)
    
    Organizador --> (Criar uma partida)
    Organizador --> (Gerenciar a lista de jogadores)
    Organizador --> (Cancelar uma partida)
@enduml
```