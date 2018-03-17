# Team Bridge

## Projeto de mestrado de Alan Klinger
## UFRN - IMD - Instituto Metrópole Digital


O TeamBridge é um middleware que utiliza o VRPN para facilitar a utilização de jogos terapêuticos com dispositivos de entrada.

O objetivo geral deste trabalho é simplificar o desenvolvimento de games e controles terapêuticos, com a definição de uma arquitetura que permita o maior desacoplamento entre as ferramentas. Esse desacoplamento permitirá que qualquer dispositivo com driver para este projeto, possa controlar qualquer game sem a necessidade de criar um novo código de controle para cada game.

Por se tratar de dispositivos para a área terapêutica, foi adotada uma estrutura de apoio à terapia. Além de realizar a compatibilidade dos dispositivos, o middleware proposto também deverá recolher dados em relação ao seu uso.

A figura a seguir apresenta a arquitetura do projeto:
![Arquitetura](https://raw.githubusercontent.com/klingerkrieg/Team-Bridge/master/uml/arquitetura.png)

Ela utiliza o [https://github.com/vrpn/vrpn](VRPN) oficial, dessa forma é necessário um cliente e servidor, nesse caso o servidor estará conectado ao dispositivo de entrada e o cliente será responsável por entender os gestos, chamar os comandos de teclado ou mouse e armazenar os dados capturados.

O diagrama UML abaixo dá uma visão geral das classes do projeto:
![Visão geral](https://raw.githubusercontent.com/klingerkrieg/Team-Bridge/master/uml/cliente-hook.png)

A figura acima mostra a interação entre as classes desenvolvidas nessa pesquisa e as classes do VRPN. A linha em vermelho é o primeiro passo a ser executado, a leitura do arquivo de configuração e a criação da tabela de comandos a serem convertidos.

