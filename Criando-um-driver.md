## C++ - Lado servidor

Para criar um novo driver siga o exemplo dos drivers para NEDGlove, LeapMotion ou Kinect criados dentro do projeto team-bridge-server. Mas antes escolha o melhor tipo de dado para o seu dispositivo.

Os tipos de dados são do VRPN:
 * Tracker - Posição em um ambiente 3D. Utilizado no Leap Motion e Kinect.
 * Analog - São canais onde será passada uma informação numérica. Utilizado no Leap Motion e NEDGlove.
 * Button - Passa informação quando um botão é pressionado. Não houve necessidade de criação de um driver para isso, o Physiohappy usa o driver de mouse que utiliza esse tipo de dado. Teclado também utiliza esse tipo de dado.


O Analog foi utilizado no Leap Motion para que a informação de mão fechada ou movimento de pinça fosse reaproveitado da sua própria SDK. Dessa forma Tem-se canal 0 para fechar mão e canal 1 para movimento de pinça.

É possível a utilização de mais de um tipo de dado. Além do Analog, o Leap Motion também envia informações do tipo Tracker sobre cada ponto capturado.

A figura a seguir apresenta o UML da parte servidor, onde estarão os drivers:
![Lado servidor](https://raw.githubusercontent.com/klingerkrieg/Team-Bridge/master/uml/server3.png)


Após a criação das classes do driver é necessário incluí-la na classe **vrpn_Generic_server_object**.

O arquivo **vrpn.cfg** deverá conter a configuração para o novo driver:

`vrpn_NEDGlove Analog0	3	115200`

## C++ - Lado cliente

Caso o seu driver utilize dados do tipo Analog ou Tracker pode ser necessária a criação de uma classe no lado cliente que interprete os dados recebidos.

O diagrama abaixo apresenta uma visão geral da família de classes responsáveis pelos gestos:
![Classes de gestos](https://raw.githubusercontent.com/klingerkrieg/Team-Bridge/master/uml/observer.png)

Seguindo e exemplo do interpretador do NEDGlove.

1 - A configuração da tradução de um gesto para uma tecla está presente nos arquivos .json, [conheça a estrutura do json](https://github.com/klingerkrieg/Team-Bridge/wiki/Configurando-arquivo-.json).

2 - Crie uma constante dentro de **KeyMap.h** para cada gesto que você pretende interpretar. Adicione a constante criada dentro do método **create_configToScanCode**.

Caso seja um novo dispositivo, crie também uma constante para o DevType, modifique a constante **DEVTYPE_STR**
e modifique o método **setDevType(std::string devType)** ainda do **KeyMap.h**.

3 - Um gesto pode conter configurações adicionais como, ângulo ou força que o jogador deve realizar. Já existem vários parâmetros pré-definidos, recomenda-se a utilização dos parâmetros já existentes. Porém caso necessário, é possível criar um novo parâmetro. Para isso insira a leitura desse parâmetro dentro do método construtor do KeyMap **KeyMap(json js)**. Lembre-se de também modificar o método **KeyMap::toString()** para que seja possível verificar se a leitura do .json foi feita da forma correta.

4 - Deverá ser criada uma classe dentro do pacote **GestureRecognizer** para essa interpretação.

2 - Essa classe deve obrigatoriamente estender a classe **AbstractGestureRecognizer**. Ela até poderá estender outras, porém a AbstractGestureRecognizer deve ser a primeira.

3 - A AbstractGestureRecognizer possui um método abstrato: `assignChecker(CheckerSubject *checker, KeyMap *keyMap)`
Esse método serve para indicar qual método é responsável pela constante que foi definida no **KeyMap.h**.

4 - Deve-se criar o método que irá interpretar os dados e dizer se o gesto está ocorrendo ou não, esse método deve conter uma das seguintes assinaturas: **int nomeDoMetodo(SkeletonPart skelPart, KeyMap * keyMap);** caso seja do tipo Tracker, **int nomeDoMetodo(vrpn_ANALOGCB a, KeyMap * keyMap);** ou **int nomeDoMetodo(vrpn_BUTTONCB b, KeyMap * keyMap);**

O método deverá retornar um inteiro:
* -1 - Não é possível identificar (Normalmente quando o dado não é referente ao gesto)
* 0 - Não está ocorrendo
* 1 - Está ocorrendo


5 - Por último basta configurar um arquivo .json para utilizar esse gesto.

## ConfigEditor (Editor do .json)

O Editor de configurações foi construído para o NODE.JS, node-webkit-v0.11.5. O arquivo run.bat executa a aplicação.

Recomenda-se a criação da configuração no ConfigEditor, para isso:

Crie uma div dentro do **teamOptions.html**.

Essa div deverá ter obrigatoriamente:
* Um campo hidden com o devType
* Um campo com a key

Por fim modifique a variável em **main.js** com o nome da classe da div que você criou e o título que aparecerá na caixa de opções de gestos:


```
var teamActions = [{class:"nedGloveGrab", title:"[NEDGlove] Fechar mão"},
                    {class:"nedGlovePinch", title:"[NEDGlove] Movimento de pinça"}];
```

O diagrama abaixo apresenta as mesmas classes de gestos detalhadas:
![Classes de gestos](https://raw.githubusercontent.com/klingerkrieg/Team-Bridge/master/uml/gestures.png)