# Cenário de negócio / Concepção:

 1. O problema ou oportunidade percebida: O problema percebido é a falta de uma plataforma digital que permita que jogadores amadores encontrem e agendem partidas de futebol com facilidade.

 2. A razão ou justificativa para esta demanda: A justificativa para a demanda é que muitos jogadores de futebol amador encontram dificuldades em encontrar outras pessoas para jogar, muitas vezes tendo que recorrer a grupos de WhatsApp ou Facebook para organizar partidas.

 3. A descrição sucinta do produto de software que será produzido: O produto de software será um aplicativo de celular que permitirá que jogadores amadores encontrem outros jogadores para jogar futebol, criem e se inscrevam em partidas, e também permitirá que organizadores de partidas gerenciem suas partidas.

 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto: Os clientes e usuários principais do aplicativo serão jogadores de futebol amador que buscam jogar partidas em grupo. Outros envolvidos incluem organizadores de partidas e possivelmente locais onde as partidas serão realizadas.

 5. Identifique os principais critérios de qualidade para o produto: Os principais critérios de qualidade para o produto incluem facilidade de uso, confiabilidade, disponibilidade, segurança dos dados dos usuários e escalabilidade para lidar com uma grande quantidade de usuários e partidas.


***


# Modelo de caso de uso

###  1. Casos de uso por ator: 

***

 | Jogador                    | Organizador de partida        |
 |:--:                        |:--:                           |
 |Encontrar partidas          | Criar uma partida             |
 |Se inscrever em uma partida | Gerenciar a lista de jogadores|
 |Criar uma partida           | Cancelar uma partida          |
 |Avaliar jogadores           |

***


###  2. Descrições resumidas dos casos de uso:

* **Encontrar partidas:** O jogador abre o aplicativo e clica na opção "Encontrar Partidas". O aplicativo exibe uma lista de partidas disponíveis próximas à localização do jogador. O jogador filtra a lista de partidas por data, horário, número de jogadores e/ou distância. O jogador seleciona uma partida da lista e visualiza mais informações sobre a partida, como horário, local, número de jogadores inscritos e avaliação dos jogadores. Se o jogador estiver interessado em participar da partida, ele clica em "Inscrever-se". 

* **Se inscrever em uma partida:** Após o jogador se interessar em participar da partida, ele clica em "Inscrever-se". O aplicativo solicita que o jogador confirme sua presença na partida. O jogador confirma sua presença e envia suas informações, como nome, telefone e posição no campo, para o organizador da partida. O organizador da partida recebe a confirmação da inscrição do jogador e adiciona o jogador à lista de jogadores da partida.

* **Criar uma partida:** O usuário abre o aplicativo e clica na opção "Criar Partida". O aplicativo solicita que o usuário preencha informações sobre a partida, como local, horário, número de jogadores necessários e tipo de jogo. O jogador preenche as informações e envia a solicitação de criação da partida. O aplicativo confirma a criação da partida e exibe uma mensagem informando que a partida foi criada com sucesso. O usuário é redirecionado para a tela de gerenciamento da partida recém-criada, onde pode visualizar a lista de jogadores inscritos, gerenciar as inscrições e cancelar a partida se necessário.

* **Avaliar jogadores:** O jogador abre o aplicativo e acessa a lista de partidas em que ele participou. O jogador seleciona a partida em que deseja avaliar outros jogadores. O aplicativo exibe a lista de jogadores que participaram da partida selecionada. O jogador clica no botão de avaliação ao lado do nome do jogador que deseja avaliar. O aplicativo solicita que o jogador atribua uma nota ao jogador avaliado, indicando sua habilidade, fair play, comportamento etc. O jogador atribui a nota e confirma a avaliação. O aplicativo confirma a avaliação e atualiza a pontuação do jogador avaliado. O jogador pode visualizar a pontuação atualizada do jogador avaliado na lista de jogadores da partida.

* **Gerenciar a lista de jogadores:** O organizador de partida abre o aplicativo e acessa a lista de partidas que ele criou. O organizador de partida seleciona a partida em que ele deseja gerenciar a lista de jogadores. O aplicativo exibe a lista de jogadores inscritos para participar da partida selecionada. O organizador de partida pode visualizar as informações dos jogadores, como nome, foto, habilidades e dados de contato. O organizador de partida pode confirmar a inscrição de um jogador clicando em um botão de confirmação ao lado do nome do jogador. O organizador de partida pode rejeitar a inscrição de um jogador clicando em um botão de rejeição ao lado do nome do jogador. O organizador de partida pode adicionar um novo jogador à lista de inscritos clicando em um botão de adição e fornecendo as informações do jogador. O organizador de partida pode remover um jogador da lista de inscritos clicando em um botão de remoção ao lado do nome do jogador. O aplicativo confirma as alterações na lista de jogadores e notifica os jogadores sobre a confirmação ou rejeição de suas inscrições.

* **Cancelar uma partida:** O organizador de partida acessa a lista de partidas criadas por ele. O organizador de partida seleciona a partida que deseja cancelar. O organizador de partida confirma que deseja cancelar a partida. O sistema notifica os jogadores inscritos na partida que a mesma foi cancelada. O sistema remove a partida cancelada da lista de partidas.

***

###  3. Caso de uso crítico: Encontrar Partidas

| **Especificação de caso de uso** | |
|--|--|
| **Identificador** | UC01 |
| **Nome** | Encontrar Partidas |
| **Atores** | Jogador |
| **Sumário** | Permitir que o jogador encontre partidas de futebol amador próximas à sua localização. |
| **Pré-condição** | O jogador deve estar logado na plataforma. O GPS do celular do jogador deve estar habilitado. Deve haver partidas disponíveis na plataforma. |
| **Pós-condição** | O jogador está inscrito na partida selecionada. O organizador da partida recebeu uma notificação sobre a inscrição do jogador. |
| **Pontos de Inclusão** |  |
| **Pontos de Extensão** |  |

***

| **Fluxo Principal** |  |
|--|--|
| Ações do Ator | Ações do Sistema |
|1. O jogador abre o aplicativo e seleciona a opção "Encontrar Partidas". | |
| |2. O sistema acessa a localização atual do jogador por meio do GPS do celular.|
| |3. O sistema exibe uma lista de partidas de futebol amador próximas à localização atual do jogador.|
|4. O jogador pode filtrar a lista de partidas por data, horário, localização ou nível de habilidade.| |
|5. O jogador seleciona a partida desejada para obter mais detalhes.| |
| |6. O sistema exibe informações detalhadas da partida, incluindo data, horário, localização, número de jogadores necessários, nível de habilidade e avaliação dos jogadores.|
|7. O jogador pode optar por se inscrever na partida, fornecendo seus dados e confirmando sua presença.| |
| | 8. O sistema confirma a inscrição do jogador na partida e envia uma notificação ao organizador da partida.|

***

**Fluxo Alternativo 1:** Não há partidas disponíveis|  
|--|
| Se não houver partidas disponíveis próximas à localização atual do jogador, o sistema exibe uma mensagem informando ao jogador. |  

**Fluxo Alternativo 2:** Usuário opta por criar uma nova partida|
|--|
| Se o usuário não estiver satisfeito com as partidas disponíveis, ele pode optar por criar uma nova partida. Nesse caso, o sistema redireciona o usuário para o caso de uso "Criar uma partida". |

***

|  **Fluxo de Exceção 1:** O jogador não consegue se conectar ao servidor | |
|--|--|
| **Ações do Ator** | **Ações do Sistema** |
|1.1 O jogador recebe uma mensagem de erro indicando que não foi possível se conectar ao servidor. | |
| | 1.2 O sistema oferece a opção de tentar se conectar novamente. |


|  **Fluxo de Exceção 2:** Não há partidas disponíveis próximas à localização do jogador | |
|--|--|
| **Ações do Ator** | **Ações do Sistema** |
| 2.1 O jogador recebe uma mensagem indicando que não há partidas disponíveis próximas à sua localização. | |
| |2.2 O sistema oferece a opção de procurar partidas em outra localidade ou de criar uma nova partida.|


|  **Fluxo de Exceção 3:** O jogador não tem permissão para visualizar as partidas | |
|--|--|
| **Ações do Ator** | **Ações do Sistema** |
| 3.1 O jogador recebe uma mensagem de erro indicando que não tem permissão para visualizar as partidas. | |
| | 3.2 O sistema oferece a opção de entrar em contato com o suporte para obter mais informações. |

***

###  4. Diagrama de caso de uso UML

![UseCaseDiagram1](https://user-images.githubusercontent.com/101228927/226142394-04db2e79-b68c-46b3-a1b0-74397c700345.jpg)

***


# Modelagem de negócio e prototipação


###  1. Modelo de Domínio: 


```mermaid
classDiagram
    class Usuario{
        -nome : str
        -telefone : str
        -partidas : array[Partida]
    }
    class Jogador{
        -localizacao : str
        -posicao : str
    }
    class Organizador{
    }
    class Partida{
        -localizacao : str
        -horario : DateTime
        -status : bool
        -jogadores : array[Jogador]
        -organizador : Organizador
    }
    class ListaJogadores{
        -jogadores: array[Jogador]
    }
    class Local{
        -nome: str
        -endereco: str
        -latitude: float
        -longitude: float
        -partidas: array[Partida]
    }
    Usuario <|-- Jogador
    Usuario <|-- Organizador
    Jogador "2..*" -- "1" Partida : participa de
    Organizador "1" -- "1" Partida : organiza
    Organizador "1" -- "1" ListaJogadores : gerencia
    ListaJogadores "1..*" -- "*" Jogador : contém
    Local "1" -- "1" Partida : ocorre em
```

A modelagem foi realizada levando em consideração os requisitos do sistema e os principais casos de uso identificados.

Inicialmente, foi definida a classe Usuario que representa um usuário do sistema e que possui atributos comuns a jogadores e organizadores, como nome e telefone. A partir daí, foram definidas as classes Jogador e Organizador, que herdam os atributos da classe Usuario e adicionam atributos específicos de cada tipo de usuário.

A classe Partida representa uma partida que pode ser organizada por um Organizador e na qual podem participar um ou mais Jogadores. A classe Partida tem uma relação de associação com a classe Jogador, indicando que um jogador pode participar de várias partidas e uma partida pode ter vários jogadores. A classe Partida também tem uma relação de associação com a classe Organizador, indicando que um organizador pode organizar várias partidas e uma partida é organizada por apenas um organizador.

A classe ListaJogadores foi criada para gerenciar a lista de jogadores de uma partida. Essa classe tem uma relação de associação com a classe Jogador, indicando que uma lista de jogadores pode conter vários jogadores e um jogador pode estar em várias listas de jogadores.

Para aprimorar a modelagem, a classe Local foi adicionada, representando um local onde as partidas podem ocorrer. Essa classe tem atributos como nome, endereço, coordenadas de latitude e longitude, e uma lista de partidas que podem ocorrer no local. A classe Local tem uma relação de associação com a classe Partida, indicando que uma partida pode ocorrer em vários locais e um local pode ter várias partidas ocorrendo nele.

Por fim, a modelagem foi refinada e aprimorada levando em consideração padrões de análise e práticas recomendadas de modelagem de objetos, como a separação de responsabilidades e a coesão entre as classes. Foram definidos os métodos necessários em cada classe para realizar as operações requeridas pelo sistema, como criar partidas, adicionar e remover jogadores, entre outras.






***
# Prototipação

![Captura de Tela (1)](https://user-images.githubusercontent.com/101228927/224986771-b3913942-8831-47e5-8061-4c26787c1a6f.png)


### Link: https://www.figma.com/proto/GHHIyuJPwRW3tXJI8y4Ja3/Untitled?node-id=1%3A4&scaling=scale-down&page-id=1%3A3&starting-point-node-id=1%3A4
***


