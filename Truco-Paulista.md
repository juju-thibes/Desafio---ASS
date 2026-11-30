Desafio - Truco Paulista,
Alunos:
Ana Julia Thibes dos Santos - RA145108,
Munir Berg Shehadeh - RA145103


1. Descrição geral do sistema
Nome do sistema: Truco Paulista Online.
Objetivo: Desenvolver um site que permita ao usuário jogar partidas de Truco Paulista contra três bots, seguindo as regras tradicionais da modalidade.
Funcionamento geral:
A partida será composta por quatro jogadores, divididos em duas duplas.
O usuário será um dos jogadores da partida.
Os outros três jogadores serão controlados por inteligência artificial (bots).
Cada jogador receberá três cartas por rodada.
O sistema deverá controlar a distribuição das cartas, as jogadas, a pontuação e as solicitações de truco.
Os jogadores poderão pedir truco, aceitar, correr ou aumentar a aposta.
A partida será disputada até que uma das duplas alcance 12 pontos.


2. Casos de uso
UC01 — Iniciar partida
Ator: Jogador.
Objetivo: Iniciar uma nova partida de Truco Paulista.
Pré-condição: O usuário deve estar na página inicial do site.
Fluxo principal:
O jogador acessa o site.
O sistema apresenta a opção de iniciar uma partida.
O jogador seleciona a opção.
O sistema cria uma partida com quatro participantes.
O sistema distribui os jogadores em duas duplas.
O sistema embaralha e distribui três cartas para cada jogador.
A partida é iniciada.
Pós-condição: Uma nova partida está em andamento.

UC02 — Visualizar regras
Ator: Jogador.
Objetivo: Consultar as regras do Truco Paulista.
Pré-condição: O usuário deve estar acessando o site.
Fluxo principal:
O jogador seleciona a opção de regras.
O sistema apresenta as instruções do jogo.
O jogador consulta as informações sobre cartas, pontuação, truco e funcionamento das rodadas.
O jogador retorna à página anterior.
Pós-condição: As regras são exibidas ao jogador.

UC03 — Visualizar cartas
Ator: Jogador.
Objetivo: Visualizar as cartas recebidas durante a partida.
Pré-condição: Uma partida deve estar em andamento.
Fluxo principal:
O sistema apresenta as três cartas recebidas pelo jogador.
O jogador visualiza suas cartas.
O sistema mantém ocultas as cartas dos adversários.
Pós-condição: As cartas do jogador permanecem disponíveis para consulta durante sua vez.

UC04 — Jogar carta
Ator: Jogador / Bot.
Objetivo: Realizar uma jogada durante a rodada.
Pré-condição: A partida deve estar em andamento e ser a vez do participante.
Fluxo principal:
O sistema identifica o jogador da vez.
O jogador seleciona uma carta para jogar.
O sistema verifica a validade da jogada.
A carta é apresentada na mesa.
O sistema registra a jogada.
O próximo participante realiza sua jogada.
Após as quatro jogadas, o sistema determina qual dupla venceu a mão.
Fluxos alternativos:
Se for a vez de um bot, o sistema seleciona automaticamente uma carta de acordo com sua estratégia.
Se a jogada for inválida, o sistema informa o jogador e solicita outra carta.
Pós-condição: A carta é registrada e a partida avança.

UC05 — Pedir truco
Ator: Jogador / Bot.
Objetivo: Aumentar o valor da mão em disputa.
Pré-condição: A partida deve estar em andamento e o pedido de truco deve ser permitido pelas regras.
Fluxo principal:
O jogador seleciona a opção de pedir truco.
O sistema verifica se o pedido é válido.
O sistema altera o valor da mão de 1 para 3 pontos.
O sistema apresenta o pedido aos adversários.
O sistema aguarda a resposta da dupla adversária.
Fluxos alternativos:
O adversário pode aceitar o truco.
O adversário pode recusar o truco.
O adversário pode aumentar a aposta para 6 pontos.
Pós-condição: O pedido de truco fica registrado e aguarda uma resposta.

UC06 — Aceitar pedido de truco
Ator: Jogador / Bot.
Objetivo: Aceitar o aumento do valor da mão.
Pré-condição: Deve existir um pedido de truco pendente.
Fluxo principal:
O sistema apresenta a solicitação de truco.
O jogador seleciona a opção de aceitar.
O sistema confirma a aceitação.
O valor da mão passa a ser 3 pontos (ou o valor correspondente à aposta atual).
A partida continua normalmente.
Pós-condição: A mão continua em disputa pelo valor aceito.

UC07 — Recusar pedido de truco
Ator: Jogador / Bot.
Objetivo: Recusar o aumento do valor da mão.
Pré-condição: Deve existir um pedido de truco pendente.
Fluxo principal:
O sistema apresenta a solicitação de truco.
O jogador seleciona a opção de recusar.
O sistema encerra a mão.
A dupla que solicitou o truco recebe a pontuação correspondente à última aposta aceita.
Pós-condição: A mão é encerrada e a pontuação é atualizada.

UC08 — Aumentar aposta do truco
Ator: Jogador / Bot.
Objetivo: Aumentar ainda mais o valor da mão.
Pré-condição: Deve existir um pedido de truco pendente.
Fluxo principal:
O jogador recebe uma solicitação de truco.
O jogador seleciona a opção de aumentar a aposta.
O sistema verifica se o aumento é válido.
O valor da mão é atualizado para a próxima aposta.
O sistema encaminha a nova solicitação à dupla adversária.
Pós-condição: Uma nova solicitação de aposta fica pendente.

UC09 — Visualizar pontuação
Ator: Jogador.
Objetivo: Acompanhar a pontuação das duas duplas.
Pré-condição: Uma partida deve estar em andamento.
Fluxo principal:
O jogador acessa a área de pontuação.
O sistema apresenta os pontos acumulados por cada dupla.
O sistema atualiza a pontuação após cada mão.
Pós-condição: A pontuação atual é apresentada.

UC10 — Encerrar partida
Ator: Sistema.
Objetivo: Finalizar a partida quando uma dupla atingir 12 pontos.
Pré-condição: Uma dupla deve alcançar ou ultrapassar 12 pontos, respeitando as regras de encerramento da partida.
Fluxo principal:
O sistema verifica a pontuação após cada mão.
O sistema identifica se alguma dupla atingiu 12 pontos.
O sistema encerra a partida.
O sistema apresenta a dupla vencedora.
Pós-condição: A partida é encerrada e o resultado é apresentado.

UC11 — Jogar novamente
Ator: Jogador.
Objetivo: Iniciar outra partida após o encerramento da anterior.
Pré-condição: Uma partida deve ter sido encerrada.
Fluxo principal:
O sistema apresenta a opção de jogar novamente.
O jogador seleciona a opção.
O sistema reinicia o estado da partida.
O sistema embaralha e distribui novas cartas.
Uma nova partida é iniciada.
Pós-condição: Uma nova partida está em andamento.

UC12 — Abandonar partida
Ator: Jogador.
Objetivo: Sair de uma partida em andamento.
Pré-condição: Uma partida deve estar em andamento.
Fluxo principal:
O jogador seleciona a opção de abandonar.
O sistema solicita confirmação.
O jogador confirma o abandono.
O sistema encerra a partida atual.
O sistema retorna à página inicial.
Pós-condição: A partida é encerrada sem necessariamente existir um vencedor.

2.1. Regras de negócio consideradas nos casos de uso
Para que os casos de uso funcionem corretamente, é importante definir algumas regras do jogo:
ID
Regra de negócio
RN01
A partida deve possuir quatro jogadores, organizados em duas duplas.

RN02
Cada jogador deve receber três cartas por mão.

RN03
O baralho deve possuir 40 cartas, sem 8, 9, 10 e curingas.

RN04
A carta virada na mesa (vira) determina a manilha da mão, sendo ela a carta de valor imediatamente superior.

RN05
A ordem de força das cartas, da maior para a menor, deve respeitar as regras do Truco Paulista.

RN06
A mão normal vale 1 ponto.

RN07
Ao pedir truco, o valor da mão passa para 3 pontos.

RN08
As apostas podem aumentar para 6, 9 e 12 pontos.

RN09
Quando uma dupla recusar uma aposta, a dupla adversária recebe os pontos correspondentes à última aposta aceita.

RN10
Cada mão é composta por até três rodadas de comparação de cartas (vazas).

RN11
A dupla que vencer duas vazas vence a mão, observadas as regras de empate.

RN12
A partida termina quando uma dupla atingir 12 pontos.

RN13
Os bots devem jogar automaticamente quando chegar sua vez.

RN14
Os bots devem respeitar as mesmas regras e limitações aplicadas ao jogador humano.

RN15
As cartas dos adversários devem permanecer ocultas até serem reveladas durante as jogadas.


3. Requisitos funcionais (RF)
Os requisitos funcionais descrevem o que o sistema deve fazer, ou seja, as funcionalidades que deverão estar disponíveis para o usuário.
ID
Requisito funcional
RF01
O sistema deve disponibilizar uma página inicial com a opção de iniciar uma partida.

RF02
O sistema deve permitir que o jogador inicie uma nova partida contra três bots.

RF03
O sistema deve organizar os quatro participantes em duas duplas adversárias.

RF04
O sistema deve embaralhar o baralho antes de cada mão.

RF05
O sistema deve distribuir três cartas para cada jogador no início de cada mão.

RF06
O sistema deve apresentar as cartas do jogador e ocultar as cartas dos adversários.

RF07
O sistema deve apresentar a carta vira e identificar a manilha da mão.

RF08
O sistema deve permitir que o jogador selecione e jogue uma de suas cartas quando for sua vez.

RF09
O sistema deve executar automaticamente as jogadas dos bots.

RF10
O sistema deve validar as jogadas realizadas pelos participantes.

RF11
O sistema deve determinar qual jogador ou dupla venceu cada vaza.

RF12
O sistema deve determinar qual dupla venceu cada mão.

RF13
O sistema deve permitir que o jogador solicite truco durante uma mão, quando permitido pelas regras.

RF14
O sistema deve permitir que o jogador aceite uma solicitação de truco.

RF15
O sistema deve permitir que o jogador recuse uma solicitação de truco.

RF16
O sistema deve permitir que o jogador aumente a aposta para 6, 9 ou 12 pontos, conforme a situação da partida.

RF17
O sistema deve permitir que os bots solicitem truco, aceitem, recusem ou aumentem apostas.

RF18
O sistema deve apresentar as solicitações de truco e as opções de resposta disponíveis.

RF19
O sistema deve atualizar automaticamente a pontuação das duplas após cada mão.

RF20
O sistema deve exibir a pontuação atualizada durante toda a partida.

RF21
O sistema deve identificar a dupla vencedora quando uma das equipes alcançar 12 pontos.

RF22
O sistema deve apresentar o resultado final da partida.

RF23
O sistema deve disponibilizar a opção de iniciar uma nova partida após o encerramento.

RF24
O sistema deve permitir que o jogador abandone uma partida em andamento.

RF25
O sistema deve disponibilizar uma seção com as regras e instruções do Truco Paulista.

RF26
O sistema deve indicar de forma visual qual participante está realizando sua jogada.

RF27
O sistema deve apresentar as cartas jogadas pelos participantes durante cada vaza.

RF28
O sistema deve informar quando uma mão ou partida for encerrada.


4. Requisitos não funcionais (RNF)
Os requisitos não funcionais descrevem como o sistema deve funcionar, estabelecendo critérios de qualidade, desempenho, segurança e usabilidade.
ID
Categoria
Requisito não funcional
RNF01
Usabilidade
O site deve possuir uma interface intuitiva e de fácil utilização, permitindo que jogadores iniciantes compreendam as funcionalidades.

RNF02
Usabilidade
As cartas, pontuações e opções de jogo devem ser apresentadas de maneira clara e organizada.

RNF03
Usabilidade
As ações disponíveis durante a partida devem ser facilmente identificáveis pelo jogador.

RNF04
Desempenho
O sistema deve processar as jogadas e atualizar a mesa sem atrasos perceptíveis.

RNF05
Desempenho
As decisões dos bots devem ser realizadas em tempo adequado para não prejudicar o andamento da partida.

RNF06
Compatibilidade
O site deve funcionar nos principais navegadores, como Google Chrome, Mozilla Firefox e Microsoft Edge.

RNF07
Responsividade
A interface deve se adaptar a diferentes tamanhos de tela, incluindo computadores, tablets e smartphones.

RNF08
Confiabilidade
O sistema deve garantir que as regras do jogo sejam aplicadas corretamente durante todas as partidas.

RNF09
Confiabilidade
O sistema deve impedir a distribuição de cartas repetidas dentro de uma mesma mão.

RNF10
Confiabilidade
O sistema deve manter a consistência da pontuação durante toda a partida.

RNF11
Segurança
O sistema deve impedir que o jogador visualize as cartas que pertencem aos bots antes de serem reveladas.

RNF12
Segurança
O sistema deve validar as ações realizadas pelo jogador antes de modificar o estado da partida.

RNF13
Manutenibilidade
O código deve ser organizado em módulos, facilitando futuras alterações nas regras, na interface e na inteligência dos bots.

RNF14
Manutenibilidade
O sistema deve permitir a inclusão de novas estratégias e níveis de dificuldade para os bots sem exigir alterações significativas nas demais funcionalidades.

RNF15
Disponibilidade
O site deve estar disponível para acesso sempre que estiver hospedado e seu servidor estiver funcionando.

RNF16
Acessibilidade
Os elementos da interface devem possuir contraste adequado e informações visuais compreensíveis.





