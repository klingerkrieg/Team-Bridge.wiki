O TeamBridge é uma aplicação cliente-servidor. Compile o team-bridge-server e o team-bridge-client. Configure o arquivo vrpn.cfg no team-bridge-server.

Um exemplo de configuração:
```
#driver			#nome		#id do esqueleto
vrpn_KinectV1 		Tracker0 	0  
```

O nome será utilizado pelo cliente, nesse caso se o cliente e servidor estiverem na mesma máquina o endereço será:
`Tracker0@localhost`. Se o servidor estiver em outra máquina, o endereço para ele será `Tracker0@[seu IP]`. Quanto à id do esqueleto, 0 é a primeira pessoa que aparecer na frente do Kinect.


Se for um dispositivo de tracking, pode ser testado com o VRPNViewer. Para isso abra o projeto **vrpnViewer** com o Unity e compile. Após ligar o servidor abra o VRPNViewer. Caso tenha mudado o nome do dispositivo configure corretamente no VRPNViewer.

Antes de utilizar o Team-Bridge-Client crie um arquivo com o mapeamento das teclas, você pode usar o ConfigEditor para criar esse arquivo. Após salvar o .json copie-o para a pasta onde o cliente foi compilado, para facilitar crie um .bat com o seguinte conteúdo:

```
team-bridge-client.exe -f [nomedoarquivo].json
```

Após isso, ele deverá imprimir as configurações que estão sendo utilizadas, confira para ver se está correto e pronto, os comando já estão sendo convertidos.