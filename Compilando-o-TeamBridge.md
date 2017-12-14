Primeiramente instale o Visual Studio Community 2017 para C++ - https://www.visualstudio.com/pt-br/downloads/.

Para compilar o TeamBridge é necessário baixar os projetos dos quais ele depende, segue os links para as dependências:

* VRPN - https://github.com/vrpn/vrpn
* MysqlConnector C++ 1.1.9 - https://dev.mysql.com/downloads/connector/cpp/
* boost_1_65_1 - http://www.boost.org/users/history/version_1_65_1.html

Somente o módulo de terapia depende do MysqlConnector, o módulo de compatibilidade pode ser compilado sem o módulo de terapia, basta comentar a constante THERAPY_MODULE em "VariabilitiesConfig.h"

Uma vez que o VRPN o boost_1_65_1 e o TeamBridge sejam baixados coloque-os dentro do mesmo diretório, exemplo:

``
d:/workspace/vrpn
d:/workspace/boost_1_65_1
d:/workspace/team-bridge
``

Renomeie o VRPN para "vrpn-master-2017-up" e abra o projeto com o Visual Studio 2017, atualizando todo o projeto para essa versão, após a atualização deverá ser possível compilar sem erros.

Faça a compilação do boost pelo arquivo bootstrap.bat

A solução do TeamBridge está configurada para encontrar essas dependências através do caminho relativo, por isso é importante que estejam no mesmo diretório com esses nomes nas pastas.

Após instalar o MysqlConnector C++ será necessário configurar o local de instalação em:

``
team-bridge-client >> Properties >> Linker >> General >> Aditional Library Directories
team-bridge-client >> Properties >> VC++ Directories >> Include Directories
``

Após a instalação da SDK do Leap Motion será necessário configurar o local de instalação em:

``
team-bridge-server >> Properties >> Linker >> General >> Aditional Library Directories
team-bridge-server >> Properties >> VC++ Directories >> Include Directories
``

A SDK do Kinect está configurada através da variável KINECTSDK10_DIR, então bastará instalar a SDK do Kinect.