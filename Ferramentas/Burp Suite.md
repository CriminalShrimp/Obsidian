**Sumário**
	**Tags:** #Ferramentas #BlueTeam #RedTeam #Redes
	**Conteúdo:**
		https://portswigger.net - Burp Suite.
		portswigger.net/web-security/all-materials - Treinamento Burp Suite.
		www.caido.io - Caido.
		
----

**Burp Suite** é a ferramenta mais famosa e consolidada no mercado para a realização de teste em aplicações web, que é quando são realizados diversos procedimentos na tentativa de encontra alguma falha em um site. Existe também o **Caido**, uma outra ferramenta que vem crescendo como um solução mais moderna para realização desses testes.

Existem diversos laboratórios e treinamentos para usar a ferramenta. Depois de iniciar um projeto temos a tela inicial, nela estão presentes os menus com as principais funções da ferramenta como **Target**, **Proxy**, **Intruder**, e **Repeater**.

<figure style="text-align: center;">
  <img src="Burp Suite interface.png" style="margin: 0 auto;">
  <figcaption>Interface do Burp Suite</figcaption>
</figure>

As diversas funções dentro do Burp Suite se completam e conversam entre elas mesma, algumas são simples de serem usadas, como o **Decoder**, que como o próprio nome já diz serve para decodificar textos, em **Proxy** já temos algo mais difícil de usar e entender, e também como o nome também já diz seu uso ele criar um [[Proxy]] para realização de testes.

Um comunicação funciona com uma pagina web funciona com **HTTP Request** e **HTTP Response**, cada um deles tem campos com dados específicos. 

### Target

Usado para analisar e mapear o site, ajudando a visualizar paramentos, domínios, arquivos, etc. A partir daqui que normalmente encaminhamos os HTTP Request/Response para as outras ferramentas do Brup Suit.

### Proxy

Para usar essa função é necessário configurar o proxy em um navegador, ou utiliza o que esta presente na própria ferramenta. Aqui podemos interceptar a cominação que esta acontecendo entre a nossa maquina e o servidor, respectivamente o HTTP Request e o HTTP Response, e também é podemos encaminhar o Request para o **Repeater**.

### Intruder

Aqui enviamos valores no **payload** (em poucas palavras é um "campo com o dado") do protocolo para realizar um ataque, existem 4 tipos, cada um com um proposito especifico, sendo eles:

- **Sniper**: Comumente o mais usado, ele passa por todos os payloads e os e os insere um por vez na requisição com os dados desejados em cada campo.
- **Battering Ram**: Diferente do Sniper esse ataque manda todos os payloads ao mesmo tempo em seus respectivos campos.
- **Pitchfork**: Aqui é possível testar diversos payloads em diferentes posições, ou em posições especificas.
- **Cluster Bomb**: Uma mistura entre o Sniper e o Pitchfork, realiza um ataque igual o do Sniper porém pode testa simultaneamente todos os payloads. 

### Repeater

Aqui é possível alterar campos e então envia-los para o servidor, nessa pagina é onde normalmente acontece os ataques.