## C++ - Lado servidor

Para criar um novo driver siga o exemplo dos drivers para NEDGlove, LeapMotion ou Kinect criados dentro do projeto team-bridge-server. Mas antes escolha o melhor tipo de dado para o seu dispositivo.

Os tipos de dados são do VRPN:
 * Tracker - Posição em um ambiente 3D. Utilizado no Leap Motion e Kinect.
 * Analog - São canais onde será passada uma informação numérica. Utilizado no Leap Motion e NEDGlove.
 * Button - Passa informação quando um botão é pressionado. Não houve necessidade de criação de um driver para isso, o Physiohappy usa o driver de mouse que utiliza esse tipo de dado. Teclado também utiliza esse tipo de dado.


O Analog foi utilizado no Leap Motion para que a informação de mão fechada ou movimento de pinça fosse reaproveitado da sua própria SDK. Dessa forma Tem-se canal 0 para fechar mão e canal 1 para movimento de pinça.

É possível a utilização de mais de um tipo de dado. Além do Analog, o Leap Motion também envia informações do tipo Tracker sobre cada ponto capturado.

Após a criação das classes do driver é necessário incluí-la na classe **vrpn_Generic_server_object**.

O arquivo **vrpn.cfg** deverá conter a configuração para o novo driver:

`vrpn_NEDGlove Analog0	3	115200`

## C++ - Lado cliente

Caso o seu driver utilize dados do tipo Analog ou Tracker pode ser necessária a criação de uma classe no lado cliente que interprete os dados recebidos.

Seguindo e exemplo do interpretador do NEDGlove.

- A configuração da tradução de um gesto para uma tecla está presente nos arquivos .json, para conhecer a estrutura do arquivo entre aqui**.

- Insira uma constante dentro de **KeyMap.h** para cada gesto que você pretende interpretar.

- Caso haja algum novo parâmetro que seja necessário para identificar o gesto insira a leitura desse parâmetro dentro do método construtor do KeyMap `KeyMap(json js)`. Lembre-se de também modificar o método `KeyMap::toString()` para que seja possível verificar se a leitura foi feita da forma correta.

1 - Deverá ser criada uma classe dentro do pacote **GestureRecognizer** para essa interpretação.

2 - Essa classe deve obrigatoriamente estender a classe **AbstractGestureRecognizer**. Ela até poderá estender outras, porém a AbstractGestureRecognizer deve ser a primeira.

3 - A AbstractGestureRecognizer possui um método abstrato: `assignChecker(std::vector<KeyMap> &map)`
Esse método serve para indicar qual método é responsável por qual constante que foi definida no **KeyMap.h**.

4 - 
