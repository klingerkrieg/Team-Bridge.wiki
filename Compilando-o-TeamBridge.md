1 - Primeiramente instale o Visual Studio Community 2017 para C++ - https://www.visualstudio.com/pt-br/downloads/.

2 - Para compilar o TeamBridge é necessário baixar os projetos dos quais ele depende, segue os links para as dependências:

* VRPN - https://github.com/vrpn/vrpn
* MysqlConnector C++ 1.1.9 - https://dev.mysql.com/downloads/connector/cpp/
* boost_1_65_1 - http://www.boost.org/users/history/version_1_65_1.html
* Leap Motion SDK Orion - https://developer.leapmotion.com/get-started/
* Kinect SDK 1.7 para Kinect V1 - https://www.microsoft.com/en-us/download/details.aspx?id=36996
* Kinect SDK 2.0 para Kinect V2 - https://www.microsoft.com/en-us/download/details.aspx?id=44561

Somente o módulo de terapia depende do MysqlConnector, o módulo de compatibilidade pode ser compilado sem o módulo de terapia, basta comentar a constante THERAPY_MODULE em "VariabilitiesConfig.h"


3 - Abra o projeto do VRPN com o Visual Studio 2017, atualizando todo o projeto para essa versão, após a atualização deverá ser possível compilar sem erros, compile o projeto de nome "vrpn".

4 - Faça a compilação do boost pelo arquivo bootstrap.bat e crie uma variável de ambiente chamada **BOOST** que aponte para a pasta raiz do boost.

5 - Após instalar o MysqlConnector C++ crie uma variável de ambiente chamada **MYSQL_CONNECTORCPP** que aponte para o diretório raiz do Mysql Connector C++.

6 - Crie uma variável de ambiente chamada **VRPN** que aponte para o diretório raiz do VRPN.

A instalação da SDK do Kinect e do Leap Motion deverão criar automaticamente as variáveis de ambiente **KINECTSDK10_DIR**, **KINECTSDK20_DIR** e **LEAP_SDK**, caso isso não ocorra a criação delas será necessária.

7 - Após essa configuração a compilação do team-bridge-server e team-bridge-client deverá ocorrer sem erros.

### Arquitetura

O diagrama abaixo apresenta as classes responsáveis pelo armazenamento das informações, no caso quando a variabilidade está desativada as classes Db, Storage e FileParser não são compiladas.

![Armazenamento](https://raw.githubusercontent.com/klingerkrieg/Team-Bridge/master/uml/cliente-storage.png)

O diagrama abaixo apresenta as mesmas classes mais detalhadas:

![Armazenamento](https://raw.githubusercontent.com/klingerkrieg/Team-Bridge/master/uml/keymapdetail.png)