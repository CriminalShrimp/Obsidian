**Sumário**
	**Tags:** #Ferramentas #BlueTeam #RedTeam #Redes
	**Conteúdo:**
		https://portswigger.net - Burp Suite.
		portswigger.net/web-security/all-materials - Treinamento Burp Suite.
		www.caido.io - Caido.
		
----

**Burp Suite** é a ferramenta mais famosa e consolidada no mercado para a realização de teste em aplicações web, que é quando são realizados diversos procedimentos na tentativa de encontra alguma falha em um site. Existe também o **Caido**, uma outra ferramenta que vem crescendo como um solução mais moderna para realização desses testes.

## Burp Suite

Existem diversos laboratórios e treinamentos para usar a ferramenta. Depois de iniciar um projeto temos a tela inicial, nela estão presentes os menus com as principais funções da ferramenta como **Target**, **Proxy**, **Intruder**, e **Repeater**.

<figure style="text-align: center;">
  <img src="Burp Suite interface.png" style="margin: 0 auto;">
  <figcaption>Interface do Burp Suite</figcaption>
</figure>

As diversas funções dentro do Burp Suite se completam e conversam entre elas mesma, algumas são simples de serem usadas, como o **Decoder**, que como o próprio nome já diz serve para decodificar textos, em **Proxy** já temos algo mais difícil de usar e entender, e também como o nome também já diz seu uso ele criar um [[Proxy]] para realização de testes.

Um comunicação funciona com uma pagina web funciona com **HTTP Request** e **HTTP Response**, cada um deles tem campos com dados específicos. 

### Target



### Proxy

Para usar essa função é necessário configurar o proxy em um navegador, ou utiliza o que esta presente na própria ferramenta. Aqui podemos interceptar a cominação que esta acontecendo entre a nossa maquina e o servidor, respectivamente o HTTP Request e o HTTP Response, e também é podemos encaminhar o Request para o **Repeater**.

### Intruder



### Repeater

Aqui é possível alterar campos e então envia-los para o servidor, nessa pagina é onde normalmente acontece os ataques.