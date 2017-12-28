O TeamBridge utilizou o [VRPN](https://github.com/vrpn/vrpn) oficial, nesse caso ele pode utilizar qualquer driver que ele possui, no entanto pode ser necessária a criação de um interpretador, o driver do Kinect V1, por exemplo, envia os dados de tracking, no KinectGestures existem vários métodos para interpretar os pontos e identificar gestos. Caso o dispositivo trabalhe de forma semelhante ao Kinect, entregando pontos do corpo, a mesma classe para interpretação poderá ser utilizada, basta criar um novo mapa para o esqueleto.

A variável **skeletonMapV2** é um novo mapa que reaproveita o mapa do Kinect V1 adicionando os pontos do Kinect V2. Caso alguma parte desejada ainda não exista crie uma **constante** e adicione no **struct Skeleton** dentro do arquivo **Skeleton.h**.

Atualmente o TeamBridge foi testado com:
* Kinect V1, V2
* Leap Motion
* NEDGlove (UFRN)
* Physiohappy (UFRN) (Driver de mouse comum)
* Teclado comum
* Mouse comum

