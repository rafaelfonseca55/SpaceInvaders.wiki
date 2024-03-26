# Licenciatura em Engenharia Informática e de Computadores (LEIC) 2023/24

## Space Invaders Game - Projeto de Laboratório de Informática e Computadores

## 1 - Descrição

Pretende-se implementar o jogo Invasores Espaciais ( _Space Invaders Game_ ) utilizando um PC e periféricos para interação com
o jogador. Neste jogo, os invasores espaciais são representados por números entre 0 e 9, e a nave espacial realiza mira sobre o
primeiro invasor da fila eliminando-o, se no momento do disparo os números da mira e do invasor coincidirem. O jogo termina
quando os invasores espaciais atingirem a nave espacial. Para se iniciar um jogo é necessário um crédito, obtido pela introdução
de moedas. O sistema só aceita moedas de 1,00€, que correspondem a dois créditos.
O sistema de jogo é constituído por: um teclado de 1 2 teclas; um moedeiro ( _Coin Acceptor_ ); um mostrador _Liquid Cristal Display_
( _LCD_ ) de duas linhas com 16 caracteres; um mostrador de pontuação ( _Score Display_ ) e uma chave de manutenção designada
por _M_ , para colocação do sistema em modo de Manutenção. O diagrama de blocos do jogo Invasores Espaciais é apresentado na
Figura 1.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/80457924-34ce-47b3-8905-0aca9b31579b" alt="Figura 1"/>
</p>
<p align="center">
  <strong>Figura 1:</strong> Diagrama de blocos do jogo Invasores Espaciais ( Space Invaders Game )
</p>

Sobre o sistema proposto podem realizar-se as seguintes ações em modo de Jogo:

- **Jogo –** O jogo inicia-se quando for premida a tecla ‘ **_#_** ’ e existirem créditos disponíveis. Os Invasores Espaciais aparecem
    do lado direito do _LCD_ , em ambas as linhas. Ao premir a tecla ‘*’ a mira do canhão da nave permuta de linha, utilizando
    as teclas numéricas (0-9) efetua-se a mira sobre o invasor sendo este eliminado após a realização do disparo que é
    executado quando for premida a tecla ‘ **_#_** ’. O jogo termina quando os invasores atingirem a nave espacial. A pontuação
    final é determinada pelo acumular dos pontos realizados durante o jogo, estes são obtidos através da eliminação dos
    invasores.
- **Visualização da Lista de Pontuações –** Esta ação é realizada sempre que o sistema está modo de espera de início de
    um novo jogo e após a apresentação, por 10 segundos da mensagem de identificação do jogo.

No modo Manutenção podem realizar-se as seguintes ações sobre o sistema:

- **Teste** – Permite realizar um jogo, sem créditos e sem a pontuação do jogo ser contabilizada para a Lista de Pontuações.
- **Consultar os contadores de moedas e jogos** – Carregando na tecla ‘ **_#_** ’ permite-se a listagem dos contadores de moedas
    e jogos realizados.
- **Iniciar os contadores de moedas e jogos –** Premindo a tecla ‘ **_#_** ’ e em seguida a tecla ‘ **_*_** ’, o sistema de gestão coloca
    os contadores de moedas e jogos a zero, iniciando um novo ciclo de contagem.
- **Desligar –** Permite desligar o sistema, que encerra apenas após a confirmação do utilizador, ou seja, o programa termina
    e as estruturas de dados, contendo a informação dos contadores e da Lista de Pontuações, são armazenadas de forma
    persistente em dois ficheiros de texto, por linha e com os campos de dados separados por “;”. O primeiro ficheiro deverá
    conter o número de jogos realizados e o número de moedas guardadas no cofre do moedeiro. O segundo ficheiro deverá
    conter a Lista de Pontuações, que compreende as 20 melhores pontuações e o respetivo nome do jogador. Os dois
    ficheiros devem ser carregados para o sistema no seu processo de arranque.
***
## 2 - Arquitetura do sistema

O sistema será implementado numa solução híbrida de _hardware_ e _software_ , como apresentado no diagrama de blocos da Figura

2. A arquitetura proposta é constituída por cinco módulos principais: _i_ ) um leitor de teclado, designado por _Keyboard Reader_ ;
_ii_ ) um módulo de interface com o _LCD_ , designado por _Serial LCD Controller_ ( _SLCDC_ ); _iii_ ) um módulo de interface com o
mostrador de pontuação ( _Score Display_ ), designado por _Serial Score Controller_ ( _SSC_ ); _iv_ ) um moedeiro, designado por _Coin
Acceptor_ ; e _v_ ) um módulo de controlo, designado por _Control_. Os módulos _i_ ), _ii_ ) e _iii_ ) deverão ser implementados em _hardware,_
o moedeiro deverá ser simulado, enquanto o módulo de controlo deverá ser implementado em _software_ a executar num PC
usando linguagem _Kotlin_.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/4b67e23e-4ee1-4a55-ad91-0763f6b62577" alt="Figura 2"/>
</p>
<p align="center">
  <strong>Figura 2:</strong> Arquitetura do sistema que implementa o jogo Invasores Espaciais ( Space Invaders Game )
</p>

O módulo _Keyboard Reader_ é responsável pela descodificação do teclado matricial de 1 2 teclas, determinando qual a tecla
pressionada e disponibilizando o seu código, com quatro bits, ao módulo _Control_. Caso este não esteja disponível para o receber
imediatamente, o código da tecla é armazenado até ao limite de dez códigos. O módulo _Control_ processa os dados e envia a
informação a apresentar no _LCD_ através do módulo _SLCDC_. O mostrador de pontuação é atuado pelo módulo _Control_ , através
do módulo _SSC_. Por razões de ordem física, e por forma a minimizar o número de interligações, a comunicação entre o módulo
_Control_ e os módulos _SLCDC e SSC_ é realizada através de um protocolo série síncrono.

### 2.1 Keyboard Reader

O módulo _Keyboard Reader_ é constituído por três blocos principais: _i_ ) o descodificador de teclado ( _Key Decode_ ); _ii_ ) o bloco de
armazenamento (designado por _Ring Buffer_ ); e _iii_ ) o bloco de entrega ao consumidor (designado por _Output Buffer_ ). Neste caso
o módulo _Control_ , implementado em _software_ , é a entidade consumidora.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/1881f74c-c3a4-4b65-a36e-7ec3d812afe9" alt="Figura 3"/>
</p>
<p align="center">
  <strong>Figura 3:</strong> Diagrama de blocos do Keyboard Reader
</p>

**_2.1.1 Key Decode_**

O bloco _Key Decode_ deverá implementar um descodificador de um teclado matricial 4x 3 por _hardware_ , sendo constituído por
três sub-blocos: _i)_ um teclado matricial de 4x3; _ii)_ o bloco _Key Scan,_ responsável pelo varrimento do teclado; e _iii)_ o bloco _Key
Control_ , que realiza o controlo do varrimento e o controlo de fluxo, conforme o diagrama de blocos representado na Figura 4 a.
O controlo de fluxo de saída do bloco _Key Decode_ (para o bloco _Ring Buffer_ ) define que o sinal _Kval_ é ativado quando é detetada
a pressão de uma tecla, sendo também disponibilizado o código dessa tecla no barramento _K0: 3_. Apenas é iniciado um novo ciclo
de varrimento ao teclado quando o sinal _Kack_ for ativado e a tecla premida for libertada. O diagrama temporal do controlo de
fluxo está representado na Figura 4 b.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/a9662494-f89d-4a13-a3e1-11543bc3081c" alt="Figura 4"/>
</p>
<p align="center">
  <strong>Figura 4:</strong> Bloco Key Decode
</p>

O bloco _Key Scan_ deverá ser implementado de acordo com um dos diagramas de blocos representados na Figura 5 , enquanto o
desenvolvimento e a implementação do bloco _Key Control_ ficam como objeto de análise e estudo, devendo a sua arquitetura ser
proposta pelos alunos.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/acab3c20-06c6-46e3-a2aa-d2daaabba56f" alt="Figura 5"/>
</p>
<p align="center">
  <strong>Figura 5:</strong> Diagrama de blocos do bloco Key Scan
</p>

**_2.1.2 Ring Buffer_**

O bloco _Ring Buffer_ a desenvolver deverá ser uma estrutura de dados para armazenamento de teclas com disciplina FIFO ( _First
In First Out_ ), com capacidade de armazenar até oito palavras de quatro bits.
A escrita de dados no _Ring Buffer_ inicia-se com a ativação do sinal DAV ( _Data Available_ ) pelo sistema produtor, neste caso pelo
_Key Decode_ , indicando que tem dados para serem armazenados. Logo que tenha disponibilidade para armazenar informação, o
_Ring Buffer_ escreve os dados D0:3 em memória. Concluída a escrita em memória ativa o sinal DAC ( _Data Accepted_ ) para informar
o sistema produtor que os dados foram aceites. O sistema produtor mantém o sinal DAV ativo até que DAC seja ativado. O _Ring
Buffer_ só desativa DAC depois de DAV ter sido desativado.
A implementação do _Ring Buffer_ deverá ser baseada numa memória RAM ( _Random Access Memory_ ). O endereço de
escrita/leitura, selecionado por 𝑝𝑢𝑡&𝑔𝑒𝑡&&&&, deverá ser definido pelo bloco _Memory Address Control_ (MAC) composto por dois
registos, que contêm o endereço de escrita e leitura, designados por _putIndex_ e _getIndex_ respetivamente. O MAC suporta assim
ações de _incPut_ e _incGet_ , gerando informação se a estrutura de dados está cheia ( _Full_ ) ou se está vazia ( _Empty_ ). O bloco _Ring
Buffer_ procede à entrega de dados à entidade consumidora, sempre que esta indique que está disponível para receber, através do
sinal _Clear To Send_ (CTS). Na Figura 6 é apresentado o diagrama de blocos para uma estrutura do bloco _Ring Buffer_.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/9d9b924f-91f9-45e5-aff4-a6f82b7b224a" alt="Figura 6"/>
</p>
<p align="center">
  <strong>Figura 6:</strong> Diagrama de blocos do bloco Ring Buffer
</p>

**_2.1.3 Output Buffer_**

O bloco _Output Buffer_ do _Keyboard Reader_ é responsável pela interação com o sistema consumidor, neste caso o módulo
_Control_. O _Output Buffer_ indica que está disponível para armazenar dados através do sinal _OBfree_. Assim, nesta situação o sistema
produtor pode ativar o sinal _Load_ para registar os dados. O _Control_ quando pretende ler dados do _Output Buffer_ , aguarda que o
sinal _Dval_ fique ativo, recolhe os dados e ativa o sinal _ACK_ indicando que estes já foram consumidos. O _Output Buffer_ , logo que
o sinal _ACK_ seja ativado, deve invalidar os dados baixando o sinal _Dval_ e sinalizar que está novamente disponível para entregar
dados ao sistema consumidor, ativando o sinal _OBfree_. Na Figura 7 , é apresentado o diagrama de blocos do _Output Buffer_.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/736ddaa5-f7fa-4a33-905b-4c2963467867" alt="Figura 7"/>
</p>
<p align="center">
  <strong>Figura 7:</strong> Diagrama de blocos do bloco Output Buffer
</p>

Sempre que o bloco emissor _Ring Buffer_ tenha dados disponíveis e o bloco de entrega _Output Buffer_ esteja disponível ( _OBfree_
ativo), o _Ring Buffer_ realiza uma leitura da memória e entrega os dados ao _Output Buffer_ ativando o sinal _Wreg_. O _Output Buffer_
indica que já registou os dados desativando o sinal _OBfree_.

### 2.2 Coin Acceptor

O módulo _Coin Acceptor_ implementa a interface com o moedeiro, sinalizando ao módulo _Control_ que o moedeiro recebeu uma
moeda através da ativação do sinal _Coin_. A entidade consumidora informa o _Coin Acceptor_ que já contabilizou a moeda ativando
o sinal _accept_ , conforme apresentado no diagrama temporal da Figura 8.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/2098b475-a0cb-40c6-a4f7-186500394e9c" alt="Figura 8"/>
</p>
<p align="center">
  <strong>Figura 8:</strong> Módulo Coin Acceptor
</p>

### 2.3 Serial LCD Controller

O módulo _Serial LCD Controller_ ( _SLCDC_ ) implementa a interface com o _LCD_ , fazendo a receção em série da informação
enviada pelo módulo de controlo e entregando-a posteriormente ao _LCD_ , conforme representado na Figura 9.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/3403be12-4928-4330-b06e-77b6d5bc796a" alt="Figura 9"/>
</p>
<p align="center">
  <strong>Figura 9:</strong> Diagrama de blocos do módulo Serial LCD Controller
</p>

O módulo _SLCDC_ recebe em série uma mensagem constituída por nove (9) bits de informação e um (1) bit de paridade. A
comunicação com este módulo realiza-se segundo o protocolo ilustrado na Figura 10 , em que o bit _RS_ é o primeiro bit de
informação e indica se a mensagem é de controlo ou dados. Os seguintes oito (8) bits contêm os dados a entregar ao _LCD_. O
último bit contém a informação de paridade par, utilizada para detetar erros de transmissão.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/3cfd1065-5e47-44e4-ab41-fe578b9bc75f" alt="Figura 10"/>
</p>
<p align="center">
  <strong>Figura 10:</strong> Protocolo de comunicação com o módulo Serial LCD Controller
</p>

O emissor, realizado em _software,_ quando pretende enviar uma trama para o módulo S _LCDC_ promove uma condição de início
de trama ( _Start_ ), que corresponde a uma transição descendente na linha 𝐿𝐶𝐷&&&&&&!"#&&&. Após a condição de início, o módulo S _LCDC_
armazena os bits de dados da trama nas transições ascendentes do sinal _SCLK_.

**_2.3.1 Serial Receiver_**

O bloco _Serial Receiver_ do módulo S _LCDC_ é constituído por quatro blocos principais: _i_ ) um bloco de controlo; _ii_ ) um bloco
conversor série paralelo; _iii_ ) um contador de bits recebidos; e _iv_ ) um bloco de validação de paridade, designados por _Serial
Control, Shift Register_ , _Counter_ e _Parity Check_ respetivamente. O bloco _Serial Receiver_ deverá ser implementado com base no
diagrama de blocos apresentado na Figura 11.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/8db3d44e-20f7-4864-9491-c1f8dde5756e" alt="Figura 11"/>
</p>
<p align="center">
  <strong>Figura 11:</strong> Diagrama de blocos do bloco Serial Receiver
</p>

**_2.3.2 LCD Dispatcher_**

O bloco _LCD Dispatcher_ é responsável pela entrega das tramas válidas recebidas pelo bloco _Serial Receiver_ ao _LCD_ , através da
ativação do sinal _WrL_. A receção de uma trama válida é sinalizada pela ativação do sinal _Dval_.
O processamento das tramas recebidas pelo _LCD_ respeita os comandos definidos pelo fabricante, não sendo necessário esperar
pela sua execução para libertar o canal de receção série. Assim, o bloco _LCD Dispatcher_ pode ativar, prontamente, o sinal _done_
para notificar o bloco _Serial Receiver_ que a trama já foi processada.

### 2.4 Serial Score Controller

O módulo _Serial Score Controller_ ( _SSC_ ) implementa a interface com o mostrador de pontuação ( _Score Display_ ), realizando a
receção em série da informação enviada pelo módulo de controlo e entregando-a posteriormente ao mostrador de pontuação,
conforme representado na Figura 12.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/eec128c3-d6be-430e-bebb-d229f7071147" alt="Figura 12"/>
</p>
<p align="center">
  <strong>Figura 12:</strong> Diagrama de blocos do módulo Serial Score Controller
</p>

O módulo _SSC_ recebe em série uma mensagem composta por sete (7) bits de informação e um (1) bit de paridade par, segundo
o protocolo de comunicação ilustrado na Figura 13. Os três primeiros bits de informação, indicam o comando a realizar no
mostrador de pontuação, segundo a Tabela 1. Os restantes quatro bits identificam o campo de dados. Tal como acontece com o
_SLCDC_ , o canal de receção série pode ser libertado após a receção da trama recebida pelo _Score Display_ , não sendo necessário
esperar pela sua execução do comando correspondente. Assim, o bloco _Score Dispatcher_ pode ativar, prontamente, o sinal _done_
para informar o bloco _Serial Receiver_ que a trama já foi processada.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/46b9a635-4a2a-42ba-97ac-713afb25e0d0" alt="Figura 13"/>
</p>
<p align="center">
  <strong>Figura 13:</strong> Protocolo de comunicação do módulo Serial Score Controller
</p>

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/cc47a463-a34e-4479-b09e-ec1e15a32160" alt="Tabela 1"/>
</p>
<p align="center">
  <strong>Tabela 1:</strong> Comandos do módulo Score Display
</p>

**_2.4.1 Serial Receiver_**

O bloco _Serial Receiver_ do módulo _SSC_ deve ser implementado adotando, com as devidas adaptações, uma arquitetura similar
à do bloco _Serial Receiver_ do módulo _SLCDC_ , neste caso adaptando a estrutura para a receção de sete (7) bits de informação em
vez de nove (9) bits.

**_2.4.2 Score Dispatcher_**

Após a receção de uma trama válida (proveniente do bloco _Serial Receiver_ ), o bloco _Score Dispatcher_ , deverá proceder à atuação
do comando recebido sobre o mostrador de pontuação.

### 2.5 Control

A implementação do módulo _Control_ deverá ser realizada em _software_ , usando a linguagem _Kotlin_ e seguindo a arquitetura
lógica apresentada na Figura 14. As assinaturas das principais classes a desenvolver são apresentadas nas próximas secções. As
restantes são objeto de análise e decisão livre.

<p align="center">
  <img src="https://github.com/rafaelfonseca55/SpaceInvaders/assets/62186306/20e483db-ec0d-4472-83ef-c98d146c36b9" alt="Figura 14"/>
</p>
<p align="center">
  <strong>Figura 14:</strong> Diagrama lógico do Jogo Invasores Espaciais ( Space Invaders Game )
</p>

**_2.5.1 HAL_**

```kotlin
object HAL {
    // Virtualiza o acesso ao sistema UsbPort
    // Inicia a classe
    fun init() ...
    // Retorna true se o bit tiver o valor lógico ‘1’
    fun isBit(mask: Int): Boolean ...
    // Retorna os valores dos bits representados por mask presentes no UsbPort
    fun readBits(mask: Int): Int ...
    // Escreve nos bits representados por mask os valores dos bits correspondentes em value
    fun writeBits(mask: Int, value: Int) ...
    // Coloca os bits representados por mask no valor lógico ‘1’
    fun setBits(mask: Int) ...
    // Coloca os bits representados por mask no valor lógico ‘0’
    fun clrBits(mask: Int) ...
}
```

**_2.5.2 KBD_**

```kotlin
object KBD {
    // Ler teclas. Métodos retornam ‘0’..’9’,’#’,’*’ ou NONE.
    const val NONE = 0;
    // Inicia a classe
    fun init() ...
    // Retorna de imediato a tecla premida ou NONE se não há tecla premida.
    fun getKey(): Char ...
    // Retorna a tecla premida, caso ocorra antes do ‘timeout’ (representado em milissegundos), ou NONE caso contrário.
    fun waitKey(timeout: Long): Char ...
}
```

**_2.5.3 LCD_**

```kotlin
object LCD {
    // Escreve no LCD usando a interface a 8 bits.
    private const val LINES = 2, COLS = 16 // Dimensão do display.
    private const val SERIAL_INTERFACE = false // Define se a interface é Série ou Paralela
    
    // Escreve um byte de comando/dados no LCD em paralelo
    private fun writeByteParallel(rs: Boolean, data: Int) ...
    // Escreve um byte de comando/dados no LCD em série
    private fun writeByteSerial(rs: Boolean, data: Int) ...
    // Escreve um byte de comando/dados no LCD
    private fun writeByte(rs: Boolean, data: Int) ...
    // Escreve um comando no LCD
    private fun writeCMD(data: Int) ...
    // Escreve um dado no LCD
    private fun writeDATA(data: Int) ...
    // Envia a sequência de iniciação para comunicação a 8 bits.
    fun init() ...
    // Escreve um caráter na posição corrente.
    fun write(c: Char) ...
    // Escreve uma string na posição corrente.
    fun write(text: String) ...
    // Envia comando para posicionar cursor (‘line’:0..LINES-1 , ‘column’:0..COLS-1)
    fun cursor(line: Int, column: Int) ...
    // Envia comando para limpar o ecrã e posicionar o cursor em (0,0)
    fun clear() ...
}
```


**_2.5.4 SerialEmitter_**

```kotlin
object SerialEmitter {
    // Envia tramas para os diferentes módulos Serial Receiver.
    enum class Destination { LCD, SCORE }
    // Inicia a classe
    fun init() ...
    // Envia uma trama para o SerialReceiver identificado o destino em addr,os bits de dados em ‘data’ e em size o número de bits a enviar.
    fun send(addr: Destination, data: Int, size : Int) ...
}
```

**_2.5.5 ScoreDisplay_**

```kotlin
object ScoreDisplay {
    // Controla o mostrador de pontuação.
    // Inicia a classe, estabelecendo os valores iniciais.
    fun init() ...
    // Envia comando para atualizar o valor do mostrador de pontuação
    fun setScore(value: Int) ...
    // Envia comando para desativar/ativar a visualização do mostrador de pontuação
    fun off(value: Boolean) ...
}
```