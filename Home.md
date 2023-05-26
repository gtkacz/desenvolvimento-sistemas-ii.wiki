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
| **Pós-condição** | O jogador foi inscrito na partida selecionada. O organizador da partida recebeu uma notificação sobre a inscrição do jogador. |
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
    ListaJogadores "1..*" o-- "*" Jogador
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


**Frame 1:** Na tela inicial o usuário pode buscar jogos públicos e ao selecionar um desses jogos é
direcionado para a página onde mostra diversas informações referentes à essa partida, além
disso, no header da página, é possível selecionar a opção de criar uma partida, buscar por uma
partida e uma opção que vai para o perfil do usuário.

**Frame 2:** Na tela de criação de partida, o usuário pode criar um jogo semanal contendo nome
do jogo, endereço, data, horário, tipo de jogo, duração, número de vagas e a idade mínima
para participar do jogo.

**Frame 3:** Esta tela é responsável por mostrar para o usuário a lista de jogadores da sua partida
criada, fazendo assim com que fique responsável por aceitar ou recusar a entrada desses
jogadores amadores, além de ter o poder de ver o perfil das pessoas selecionadas.

**Frame 4:** Tela de perfil do usuário, responsável por mostrar os jogos agendados mensalmente
como também os jogos avulsos tendo a opção de criar uma partida, além da foto de perfil do
usuário e suas habilidades que vão aumentando a cada jogo que o usuário participa.

**Frame 5:** Também na tela de perfil do usuário porem com o botão arena ativo, essa tela é
responsável por mostrar para o usuário arenas que podem ser reservadas utilizando o sistema,
direcionando o usuário para uma tela que mostre as informações referentes à arena
selecionada.

**Frame 6:** Esta tela também é responsável por mostrar para o usuário a lista de jogadores da sua
partida criada, recebendo uma notificação de jogador aceito.

**Frame 7:** Esta tela também é responsável por mostrar para o usuário a lista de jogadores da sua
partida criada, recebendo uma notificação de jogador recusado.

**Frame 8:** Tela que vai mostrar para o usuário todas as informações a respeito da partida
selecionada para jogar, contendo o nome da partida, localização, número de jogadores
restantes para completar a partida, data e horário além de ter uma descrição rápida realizada
pelo organizador sobre a partida, contendo um botão com a função de se inscrever para
participar desta partida de futebol.

**Frame 9:** Tela que vai mostrar para o usuário uma lista de jogadores amadores que participarão
de uma determinada partida, podendo visualizar o perfil desses outros jogadores, além disso,
essa tela conta com um botão que tem a função de compartilhar a lista de jogadores com
outros jogadores e um botão com a função de convidar outras pessoas para participarem.

**Frame 10:** Mesma tela que o frame 8 porem com o botão de quero jogar já previamente
selecionado, esse botão agora tem a função de cancelar a inscrição do usuário para a partida,
assim deixando sua vaga livre para outros possíveis jogadores.

**Frame 11:** Tela de informações sobre a partida criada pelo fundador de uma partida, com um
botão com a função de cancelar totalmente uma partida já criada.

**Frame 12:** tela a qual o usuário é direcionado após escolher por cancelar uma partida, nesta
tela, é disponibilizado para o usuário, um campo de texto livre onde é explicado o motivo do
cancelamento da partida, além de um “checkbox” confirmando o usuário que deseja cancelar
totalmente uma partida, fazendo assim com que os jogadores já inscritos, recebem uma
notificação referente ao cancelamento.

**Frame 13:** Essa tela é responsável por mostrar o perfil do usuário, contendo sua foto e algumas
informações básicas como seu nome, sua posição em campo, cidade onde vive, idade e uma
caixa para escreve uma breve descrição à respeito de si mesmo. 

***

# Levantamento e especificação de requisitos
https://docs.google.com/document/d/1KVj15TS8QifxF37lOlHEeZdBuWXGfxx5VSlFeaEav9g/edit?usp=sharing

1. Requisitos funcionais  
&nbsp;1.1. Cadastro, autenticação e autorização: o sistema deve permitir que os usuários
criem contas, inserindo informações pessoais, como nome, e-mail e senha,
além de permitir o login através de redes sociais, como Facebook e Google.
Ademais, o sistema deve permitir que os usuários criem contas e
autentiquem-se com segurança, além de garantir que apenas os usuários  
autorizados possam criar partidas e se inscrever em partidas.  
&nbsp;1.2. Busca de partidas: o sistema deve permitir que os usuários pesquisem partidas
disponíveis com base em filtros, como data, horário de início e fim, número de
jogadores, distância, tipo de jogo, quantidade de pessoas.  
&nbsp;1.3. Criação de partidas: o sistema deve permitir que os usuários criem partidas e
forneçam informações detalhadas sobre a partida, informando o endereço, data
do jogo, horário de início e fim, tipo de jogo, número de vagas e a idade
mínima para participar do jogo.  
&nbsp;1.4. Gerenciamento de partidas: o sistema deve permitir que os organizadores
gerenciem a lista de jogadores inscritos, aceitando, rejeitando, adicionando e
removendo jogadores, além de permitir o cancelamento de partidas. Também
deve permitir a manipulação de dados da partida em si, como lugar, data e
hora.  
&nbsp;1.5. Inscrição em partidas: o sistema deve permitir que os usuários se inscrevam
em partidas e enviem suas informações, como nome, telefone e posição no
campo, para os organizadores de partidas aceitarem ou recusarem a
solicitação.  
&nbsp;1.6. Avaliação de jogadores: o sistema deve permitir que os usuários avaliem
outros jogadores com base em critérios como habilidade, fair play e
comportamento, e atualizar a pontuação do jogador avaliado, podendo também
fazer comentários a respeito dos jogadores.  
&nbsp;1.7. Comunicação: o sistema deve permitir que os usuários se comuniquem entre
si, como para confirmar presença em partidas ou para discutir detalhes da
partida. Ademais, o sistema deve permitir que os usuários recebam
notificações sobre novas partidas, inscrições, atualizações e outras informações relevantes.  
&nbsp;1.8. Casos de uso  
&nbsp;&nbsp;1.8.1. Encontrar partidas  
&nbsp;&nbsp;Este caso de uso descreve a funcionalidade de encontrar partidas disponíveis próximas à localização do jogador. O ator primário é o jogador.
&nbsp;&nbsp;&nbsp;1.8.1.1. Fluxo básico  
&nbsp;&nbsp;&nbsp;O jogador abre o aplicativo. O jogador clica na opção "bússola"
localizada na parte superior da tela. O sistema exibe uma lista
de partidas disponíveis próximas à localização do jogador. O
jogador filtra a lista de partidas informando o endereço, data do
jogo, horário de início e fim, tipo de jogo, número de vagas e a
idade mínima para participar do jogo. O jogador seleciona uma
partida da lista. O sistema exibe mais informações sobre a
partida, como horário, local, número de jogadores inscritos e
avaliação dos jogadores.
&nbsp;&nbsp;&nbsp;1.8.1.2. Fluxo alternativo I  
&nbsp;&nbsp;&nbsp;Se não houver partidas disponíveis próximas à localização atual
do jogador, o sistema exibe uma mensagem informando ao
jogador.
&nbsp;&nbsp;&nbsp;1.8.1.3. Fluxo alternativo II  
&nbsp;&nbsp;&nbsp;Usuário opta por criar uma nova partida. Se o usuário não
estiver satisfeito com as partidas disponíveis, ele pode optar por
criar uma nova partida. Nesse caso, o sistema redireciona o
usuário para o caso de uso "Criar uma partida".
&nbsp;&nbsp;1.8.2. Inscrever-se em uma partida  
&nbsp;&nbsp;Este caso de uso descreve a funcionalidade de inscrever-se em uma
partida. O ator primário é o jogador.
&nbsp;&nbsp;&nbsp;1.8.2.1. Fluxo básico  
&nbsp;&nbsp;&nbsp;O jogador encontra uma partida de interesse. O jogador clica
em “quero jogar”. O sistema solicita que o jogador confirme
sua presença na partida. O jogador confirma sua presença e
envia suas informações, como nome, telefone e posição no
campo, para o organizador da partida.
&nbsp;&nbsp;&nbsp;1.8.2.2. Fluxo alternativo  
&nbsp;&nbsp;&nbsp;O jogador decide cancelar a inscrição e retorna à tela anterior.
&nbsp;&nbsp;1.8.3. Criar uma partida  
&nbsp;&nbsp;Este caso de uso descreve a funcionalidade de criar uma partida. O ator
primário é o jogador.
&nbsp;&nbsp;&nbsp;1.8.3.1. Fluxo básico  
&nbsp;&nbsp;&nbsp;O jogador abre o aplicativo. O jogador clica no ícone + na parte
superior da tela. O sistema solicita que o jogador preencha
informações sobre a partida como o endereço, data do jogo,
horário de início e fim, tipo de jogo, número de vagas e a idade
mínima para participar do jogo. O jogador preenche as
informações e envia a solicitação de criação da partida. O
sistema confirma a criação da partida e exibe uma mensagem
informando que a partida foi criada com sucesso.
&nbsp;&nbsp;&nbsp;1.8.3.2. Fluxo alternativo  
&nbsp;&nbsp;&nbsp;O jogador decide cancelar a criação da partida e retorna à tela
anterior.
&nbsp;&nbsp;1.8.4. Avaliar jogadores  
&nbsp;&nbsp;Este caso de uso descreve a funcionalidade de avaliar outros jogadores
em uma partida. O ator primário é o jogador.
&nbsp;&nbsp;&nbsp;1.8.4.1. Fluxo básico  
&nbsp;&nbsp;&nbsp;O jogador abre o aplicativo. O jogador acessa a lista de partidas
em que ele participou. O jogador seleciona a partida em que
deseja avaliar outros jogadores. O sistema exibe a lista de
jogadores que participaram da partida selecionada. O jogador
clica no perfil do usuário que deseja avaliar. O sistema solicita
que o jogador atribua a nota ao jogador avaliado. O Jogador
atribui a nota e confirma.
&nbsp;&nbsp;&nbsp;1.8.4.2. Fluxo alternativo  
&nbsp;&nbsp;&nbsp;Jogador não consegue avaliar outro jogador e retorna para lista
de jogadores.
2. Requisitos não funcionais  
&nbsp;2.1. Segurança: o sistema deve garantir a segurança dos dados dos usuários, como
informações de contato e dados de pagamento, e proteger contra ataques
cibernéticos.  
&nbsp;&nbsp;2.1.1. O aplicativo deve proteger as informações pessoais dos usuários,
incluindo nome, telefone e endereço de e-mail.  
&nbsp;&nbsp;2.1.2. O aplicativo deve implementar medidas de segurança para proteger
contra ameaças cibernéticas, como ataques de phishing e injeções
SQL.  
&nbsp;&nbsp;2.1.3. O aplicativo deve proteger as informações de pagamento dos usuários,
incluindo dados de cartão de crédito e conta bancária.  
&nbsp;2.2. Desempenho: o sistema deve ser capaz de lidar com uma grande quantidade de
usuários e partidas simultâneas sem diminuir o desempenho ou causar falhas.
&nbsp;&nbsp;2.2.1. O aplicativo deve ter um tempo de resposta máximo de 2 segundos
para todas as solicitações do usuário.  
&nbsp;&nbsp;2.2.2. O tempo de carregamento do aplicativo não deve exceder 5 segundos.  
&nbsp;&nbsp;2.2.3. O aplicativo deve suportar muitos usuários simultaneamente sem
diminuição significativa no desempenho.  
&nbsp;2.3. Usabilidade: o sistema deve ser fácil de usar e intuitivo, com uma interface de
usuário agradável e amigável.  
&nbsp;&nbsp;2.3.1. O aplicativo deve ser fácil de navegar e usar para usuários com
diferentes níveis de habilidade.  
&nbsp;&nbsp;2.3.2. O aplicativo deve seguir as diretrizes de design de interface do usuário
para garantir a clareza e a consistência.  
&nbsp;&nbsp;2.3.3. O aplicativo deve ser responsivo e adaptar-se a diferentes tamanhos de
tela e dispositivos.  
&nbsp;2.4. Confiabilidade: o sistema deve ser capaz de funcionar continuamente sem
falhas e garantir que as partidas sejam organizadas conforme programado.  
&nbsp;&nbsp;2.4.1. O aplicativo deve estar disponível para uso 24 horas por dia, 7 dias por
semana, com tempo de inatividade mínimo para manutenção e
atualizações.  
&nbsp;&nbsp;2.4.2. O aplicativo deve ter backup e recuperação de dados para garantir a
integridade dos dados do usuário em caso de falha do sistema.  
&nbsp;&nbsp;2.4.3. O aplicativo deve ter um sistema de monitoramento e notificação para
detectar falhas e alertar a equipe de suporte técnico em tempo hábil.  
&nbsp;2.5. Disponibilidade: o sistema deve estar disponível 24 horas por dia, 7 dias por
semana, para que os usuários possam acessá-lo a qualquer momento.  
&nbsp;2.6. Escalabilidade: o sistema deve ser escalável para lidar com um grande número
de usuários e partidas.  
3. Regras de negócio  
&nbsp;3.1. Apenas usuários cadastrados podem criar partidas ou se inscrever em partidas
criadas por outros usuários.  
&nbsp;3.2. Cada usuário só pode ter uma conta no sistema.  
&nbsp;3.3. Usuários menores de idade devem ter a autorização dos pais ou responsáveis
para criar uma conta no sistema.  
&nbsp;3.4. O número mínimo de jogadores necessários para que uma partida seja
realizada deve ser definido pelo organizador da partida no momento da
criação.  
&nbsp;3.5. Os jogadores inscritos em uma partida devem confirmar sua presença no prazo
máximo de 24 horas após a inscrição, caso contrário, sua inscrição será
automaticamente cancelada.  
&nbsp;3.6. Os jogadores inscritos em uma partida devem pagar pela sua inscrição 3 dias
antes do inicio da partida, para que seja possível o organizador confirmar a
partida.  
&nbsp;3.7. Os organizadores de partidas têm o direito de rejeitar a inscrição de um
jogador na partida, desde que justifiquem a recusa.  
&nbsp;3.8. Os jogadores devem comparecer ao local e horário da partida pontualmente. O
atraso de mais de 15 minutos pode resultar na exclusão do jogador da partida.  
&nbsp;3.9. Os jogadores devem tratar os demais participantes da partida com respeito e
fair play, evitando comportamentos desrespeitosos ou antidesportivos.  
&nbsp;3.10. Os jogadores podem avaliar outros jogadores após cada partida, fornecendo
uma pontuação baseada em critérios como habilidade, fair play e
comportamento.  
&nbsp;3.11. Os jogadores que receberem avaliações negativas podem ser impedidos de se
inscrever em futuras partidas, a critério do organizador da partida.  
&nbsp;3.12. Os organizadores de partidas têm o direito de cancelar a partida a qualquer
momento, desde que justifiquem o cancelamento e notifiquem todos os
jogadores inscritos na partida.  


***

# Diagrama de sequência de projeto - Caso de Uso Encontrar Partidas

```mermaid

sequenceDiagram
participant Jogador
participant telaJogador
participant UsuarioController
participant OrganizadorController
participant ListaJogadoresController
participant LocalController
participant PartidaController
participant ListaPartidasController
participant DetalhesPartidaController

telaJogador->>+UsuarioController: seleciona opção "Encontrar Partidas"

UsuarioController->>+ListaPartidasController: buscarPartidasProximas(localizacaoJogador: LocalizacaoJogador)

ListaPartidasController-->>-telaJogador: retornaListaPartidas(partidas: List<Partida>)

telaJogador->>+UsuarioController: filtraListaPartidas(partidas: List<Partida>): List<Partida>

UsuarioController->>+DetalhesPartidaController: buscarDetalhesPartida(partidaId: int): DetalhesPartida

DetalhesPartidaController->>+PartidaController: getPartida(partidaId: int): Partida

PartidaController-->>-UsuarioController: retornaPartida(partida: Partida)

telaJogador->>+UsuarioController: optaPorInscricao(partida: Partida)

UsuarioController->>+PartidaController: solicitarFormularioInscricao(partida: Partida): FormularioInscricao

telaJogador->>+UsuarioController: preencheFormularioInscricao(formulario: FormularioInscricao)

UsuarioController->>+PartidaController: inscreverJogador(partidaId: int, formulario: FormularioInscricao): boolean

PartidaController->>+ListaJogadoresController: adicionarJogador(partidaId: int, jogadorId: int): boolean

ListaJogadoresController->>+PartidaController: confirmarAdicaoJogador(partidaId: int, jogadorId: int): boolean

PartidaController->>+LocalController: verificarDisponibilidade(localizacao: Localizacao): boolean

LocalController-->>-PartidaController: retornaDisponibilidade(disponivel: boolean)

PartidaController->>+OrganizadorController: notificarOrganizador(partidaId: int, jogadorId: int): boolean

OrganizadorController-->>-PartidaController: retornaConfirmacaoNotificacao(confirmado: boolean)

UsuarioController-->>-telaJogador: exibirMensagemConfirmacaoInscricao(msg: String)


```

## Padrões GRASP aplicados, descritos e seus motivos de utilização

Criador: o padrão Criador foi aplicado ao objeto PartidaController, que é responsável por criar e gerenciar objetos do tipo Partida. O motivo é que a criação de uma Partida só pode ser realizada por este objeto, uma vez que ele possui as informações necessárias para criá-la, como o local e o organizador da partida.

Especialista na Informação: o padrão Especialista na Informação foi aplicado ao objeto DetalhesPartidaController, que é responsável por solicitar e gerenciar as informações detalhadas de uma partida. O motivo é que este objeto possui as informações necessárias para executar esta tarefa de forma eficiente, como o acesso às informações de uma partida específica.

Acoplamento Baixo: o padrão Acoplamento Baixo foi aplicado para minimizar a dependência entre os objetos, evitando que a mudança em um objeto afete o funcionamento de outros. Isso foi feito através da utilização de interfaces entre os objetos, como a InterfaceJogador e o UsuarioController, reduzindo o acoplamento e aumentando a flexibilidade do sistema.

Controlador: o padrão Controlador foi aplicado aos objetos UsuarioController, ListaPartidasController, ListaJogadoresController, LocalController e OrganizadorController, que são responsáveis por gerenciar a interação entre as interfaces do sistema e as entidades do domínio. O motivo é que esses objetos agem como intermediários, controlando o fluxo de informação e garantindo que as operações sejam executadas corretamente.

Coesão Alta: o padrão Coesão Alta foi aplicado para garantir que cada objeto tenha uma única responsabilidade bem definida. Isso foi feito através da definição clara das responsabilidades de cada objeto, como a responsabilidade do objeto LocalController em verificar a disponibilidade do local para a realização da partida.

Polimorfismo: o padrão Polimorfismo foi aplicado através da utilização de interfaces, permitindo que diferentes objetos possam ser tratados de forma polimórfica. Isso foi feito através da InterfaceJogador, que permite que diferentes tipos de jogadores possam interagir com o sistema de forma transparente.

Fabricação: o padrão Fabricação foi aplicado ao objeto PartidaController, que é responsável por criar e gerenciar objetos do tipo Partida. O motivo é que a criação de uma Partida requer a combinação de várias entidades do domínio, como o local, os jogadores e o organizador, e este objeto é o responsável por realizar essa tarefa de forma eficiente.

Indireção: o padrão Indireção foi aplicado para evitar a dependência direta entre objetos, permitindo a utilização de intermediários para a comunicação entre eles. Isso foi feito através dos objetos de controle, como o UsuarioController e o OrganizadorController, que atuam como intermediários entre as interfaces do sistema e as entidades do domínio.

Variações Protegidas: o padrão Variações Protegidas foi aplicado para proteger o sistema de variações em objetos externos, isolando o sistema dessas variações através da utilização de interfaces. Isso foi feito através da implementação da classe InterfaceJogador, que atua como uma interface entre o sistema e o jogador, protegendo o sistema de possíveis variações no objeto jogador.


***


# Modularização - Diagrama de componentes

![Diagrama de componentes](http://www.plantuml.com/plantuml/svg/X9JDSjey58RtN8M-i4aMYJVVgejE5QCGTy1uZDDEPZB3dCWde4H8L999qrvE5xc0NW8tLfaOd63pis56l3wFNiup_c8T65VCPUU_71-4GXA5e_Wc7P2PSmlxAGWCF5zCXPiLzuL5mxLogDm5r_CW1oLGFXNpEPh0HyuVf7x-_p78SObIBm9hU307eGA3LXU6emqKkiPZrLEH7ss3plOUuMYOZ68MPnDwartxxoYa6JlzUKOyUw4LAaTEXgk_UI4roP7GehoOuB1wNVtHT-fE-Um90KlckinCO1FWe4bt8AOpToaBR05UHN5lCgHPUCt6-u5CbN-60KCIC4xaO5kWk0bD5bMeGlSDecfXXodpDT_e-zcX4JMt1SkDg94LCNo15g0dnRJFZjVje_5bnE6wqohKg7kBqg-v1P-MRPC1lMNf0JXTWYpHN_KKScsmZGrlcSdZ9bEX4w6UsgnAaXqUNKZ1mOdb1tjWUqgw8mDgYhMZOvP-Yq9soD0ncgLOlHvHr9Oflkje0X8hJtQ0Wv57HQFu06oWEKZnQpzBLe4jAYlCZq8BYmrSRMChgzM82jFq7buQyrDV9kwt0-hzxwrIhNvTP2YiUqdrkn8zcj5BEbul9WS7zs2Hd5o2uklHFSZrXulVbxzCylAOT2jlwxTZdB7qYeQxQuwKG_C07DzF4fj3qlq-4-wTE3sMiBZ7ul3sz8oSdtycdKv3n7NRMi5rlTyTuZz7Nf5RpSo_oieO1s4eXg5xRz9RS0zKTO2_5GO48tUdIi6XlFoWh12xalrjZpndmQd7FYu25LNJsa12n01KYnea-n0wuHrz9Tz1pBCdU1pix2XVffqXiwTwkzi_X-dd7MnajtQwh_bVMcTtv9UiR7EmFU3A9WLylLaXQpmM9EHWW2jR0H3sbW2iIRsJDAvuC-QFtfQlg621xMdxpQ0VYsYMBWdeHENBLBo0XhG6Pi5kWdjwxAeNA_mXHEfO6KlDAmmGlGgcy4K6Y6y44X-FsPj9XrZqxCxV1uzeEQwUmw5Tpu_ByW80)

Código fonte: http://www.plantuml.com/plantuml/uml/X991Kjim58RtEOLADh00RxhgeZF24S6TnFOufXrccF4yv4SYSAHKaaDfZzC51-WHSh7AO9FWs26Rp2Y_tgS_x_kKuvsGI08_2g-I2LbOkp9VF4_3uzbSs4LvMnhKN4cBqfvnjVHoa0ABXtAvHEsvoEbTeHu_ttivhh5GAyzexYr1I4-ZKQNcQ3o9TkzQVIjmeuqt63JlyADf78KiJ3DwbLwwxy2dAJl-TK8SUwKaIakEffj_ULaeaYEXPVKmmM7plFchRkIDTDaZ0eOiLPN9e0bmK6Gu4VE5FIzAx01U1E4eczBKlsIpVY2JrP-XGPCOj1Kvc0ueDg5iLOTgz5WZoWwsdp1NyvNUp_Qrs78xi5oBBR8c-a_G0NIaa8xPntN7g5qPSRZkl0crwrvZuTRSWK-gjl64NhFa09okeQZGtzGSSgMnYmslcUo-pZJeMCY7BglYkCMZgq9mi6BzpXvuEoN3I8ESuzRH6Kk-1puxPEWCzLfidZzGr5GftdOqXW9hJrh0IUHGGHGUW4qKXqByxcSLTU0DbPRwPwc4mHQkiR6VrHZHXTdp7fxsvYUkJ3Zk1JJxxwdIhFwbo5GO-vIedH8Zcj9pEdjPJ0uMRi4WEJe7oLz6Zo1Nxnv-M_sIvTKn6TRUlWqBmfGb5zHlhpcG5lKTSDoT99f3Clon47P7d16BMJXYeNzzV49EJx-ImQ0bOYr9es2jn9y1SP__bPKn3i9G34FttgItu1wewW1_AmmLZDoTgW5_XTS4PMxihzgnywSYjMRho74Md7hiww9GMJLj3II407crg46IXzW9d-Wh-GJrFFS4ZyC-TfOlapDaxgcsERyEqyyU6DdQBeyj_qiBxexyafLjFhWzuCfEIi37inAmubYGa0S3NDaL20Xv2S0Qrpj8euetOtAzztmT5IomaRQEGRzJGxDqIK0dAYzJyG8QqXeO1Mk2ApqcRXGhV10YTwoAfUO51efU1LFu6WF5Dm8Jdylicia6iLpPdDiF3C5oJBs6KxjVdxTbU0C0

1.	O componente "Módulo de Autenticação" (modulo_autenticacao) está conectado ao serviço "Serviço de Autenticação" (servico_autenticacao) porque o módulo de autenticação depende do serviço de autenticação para realizar operações relacionadas à autenticação de usuários. Isso significa que o módulo de autenticação utiliza o serviço de autenticação para verificar a identidade dos usuários, validar suas credenciais (como nome de usuário e senha) e conceder acesso aos recursos do sistema apenas para usuários autenticados.

2.	O componente "Módulo de Encontrar Partidas" (modulo_encontrar_partidas) está conectado ao serviço "Serviço de Partidas" (servico_partidas) porque o módulo de encontrar partidas precisa do serviço de partidas para buscar e recuperar informações sobre as partidas disponíveis. Isso permite que o módulo de encontrar partidas consulte o serviço de partidas para obter dados como a lista de partidas em andamento, as informações dos jogadores participantes e outros detalhes relevantes para apresentar aos usuários opções de partidas disponíveis.

3.	O componente "Módulo de Encontrar Partidas" (modulo_encontrar_partidas) também está conectado ao serviço "Serviço de Localização" (servico_localizacao) porque o módulo de encontrar partidas utiliza o serviço de localização para obter informações sobre a localização dos jogadores e fornecer partidas relevantes com base nesses dados. Ao utilizar o serviço de localização, o módulo de encontrar partidas pode identificar a localização geográfica dos jogadores e usar essas informações para encontrar partidas próximas a eles, otimizando a experiência de jogo.

4.	O componente "Módulo de Criar Partida" (modulo_criar_partida) está conectado ao serviço "Serviço de Partidas" (servico_partidas) porque o módulo de criar partida depende do serviço de partidas para criar e armazenar informações sobre novas partidas. Isso significa que, ao utilizar o serviço de partidas, o módulo de criar partida pode registrar os detalhes de uma nova partida, como os jogadores envolvidos, as configurações do jogo e outras informações relevantes, garantindo que esses dados sejam armazenados de forma adequada para posterior referência e recuperação.

5.	O componente "Módulo de Gerenciar Partidas" (modulo_gerenciar_partidas) está conectado ao serviço "Serviço de Partidas" (servico_partidas) porque o módulo de gerenciar partidas utiliza o serviço de partidas para recuperar, atualizar e gerenciar informações sobre as partidas existentes. Com essa conexão, o módulo de gerenciar partidas pode obter dados sobre partidas em andamento, como o status atual, os jogadores envolvidos, os resultados parciais e outras informações relevantes. Além disso, o módulo de gerenciar partidas também pode atualizar essas informações, por exemplo, para registrar o progresso da partida ou modificar suas configurações.

6.	O componente "Módulo de Avaliar Jogadores" (modulo_avaliar_jogadores) está conectado ao serviço "Serviço de Avaliação" (servico_avaliacao) porque o módulo de avaliar jogadores utiliza o serviço de avaliação para coletar e armazenar avaliações e classificações dos jogadores. Ao se conectar ao serviço de avaliação, o módulo de avaliar jogadores permite que os jogadores sejam avaliados por outros participantes, registrando essas avaliações no serviço de avaliação para que possam ser consultadas posteriormente. Essas avaliações podem incluir feedback sobre o desempenho do jogador, comportamento adequado durante as partidas, entre outros critérios relevantes para a comunidade de jogadores.



***


# Descrição da arquitetura do sistema

![Diagrama de pacotes](https://www.plantuml.com/plantuml/svg/ZPBDIiGm483lVOgmztq5sRgAA2XUF2qUXcGimJGfqyIB-33YmGVOHyYBsQuOIMSJckjyyytFP3Tw81zwqmmWNw53iMa7eoN4x_ZbDkAz4TDBiJtqe40e5Er0EABrEJY_mwtrI2yWSUQUnX0_IRldK_oZAVaUi8j7gJDJmkxZKGNZJdM3H-kN3QRQUVYtQ2fSjbvRwQmd8F48vBM2aPavijg-9_sVniHPTBNp1WcjrBMEERBQthw1cHFlN0VA4NBvaiZSzLDVJGcPy709LheK-ligaw7mbyHsUy5lNONv-Qe9x2nLbcswBZ-xlUKuCyWtSswE0faFK81uvoMIjLm0TsXLwCqF)

Código fonte: https://www.plantuml.com/plantuml/svg/ZPBDIiGm483lVOgmztq5sRgAA2XUF2qUXcGimJGfqyIB-33YmGVOHyYBsQuOIMSJckjyyytFP3Tw81zwqmmWNw53iMa7eoN4x_ZbDkAz4TDBiJtqe40e5Er0EABrEJY_mwtrI2yWSUQUnX0_IRldK_oZAVaUi8j7gJDJmkxZKGNZJdM3H-kN3QRQUVYtQ2fSjbvRwQmd8F48vBM2aPavijg-9_sVniHPTBNp1WcjrBMEERBQthw1cHFlN0VA4NBvaiZSzLDVJGcPy709LheK-ligaw7mbyHsUy5lNONv-Qe9x2nLbcswBZ-xlUKuCyWtSswE0faFK81uvoMIjLm0TsXLwCqF