## ConfigEditor

A configuração pode ser feita através do ConfigEditor.
Basta fazer do download do [Node Webkit](https://nwjs.io/) (v0.11) e configurar o seu local no .bat do projeto.

## Estrutura do .json:

Para iniciar o cliente do TeamBridge você deve passar um arquivo .json que conterá o mapeamento de quais gestos irão acionar comandos.

Segue um exemplo de configuração:
```javascript
{
  "common": {
    //Essas informações gerais são opcionais
    "patientName": "", 
    "saveDir": "./SAVES/",
    "host": "",
    "database": "",
    "user": "",
    "passwd": ""
  },
//Dentro da chave keys poderá existir várias configurações
  "keys": [
    {
      "divClass": "handTop", //identifica o nome da classe no ConfigEditor
      "dev": "Tracker0@localhost", //configurado para o primeiro esqueleto
                                   // detectado pelo Kinect
      "key": "KINECT_RIGHT_HAND_TOP", //constante definida em KeymMap.h
      "x": 0, //parâmetros adicionais
      "coordinateMod": ">=",
      "handWidthInterval": 0.4, //Intervalo do eixo X para detecção de posição das mãos a figura a seguir exemplifica.
      "y": 3,
      "toKeyDown": "A", //Tecla que será acionada quando o gesto for iniciado
      "toKeyUp": "A", //Tecla que será liberada quando o gesto não estiver
                      //mais ocorrendo
      "saveData": "handPos" //Caso queira salvar os dados desse gesto no banco
    },
    {
      "divClass": "handTop",
      "dev": "Tracker1@localhost", //configurado para o segundo esqueleto
                                   //detectado pelo Kinect
      "key": "KINECT_RIGHT_HAND_TOP",
      "x": 0,
      "coordinateMod": ">=",
      "y": 3,
      "toKeyWhile": "B", //Irá repetir a chamada dessa tecla enquanto
                         // o gesto estiver ocorrendo
      "saveData": "handPos"

      //Caso seja necessário pode-se adicionar um novo parâmetro
      //e adicionar a sua leitura no construtor da classe KeyMap.h

    }
  ]
}
```

A propriedade "handWidthInterval": 0.4 só existe no tipo **handTop**, é o intervalo para detecção da posição das mãos no eixo X, é possível modificar o valor, mas o 0.4 foi identificado como valor ideal:

![Intervalo para mãos em X](https://github.com/klingerkrieg/Team-Bridge/blob/master/ConfigEditor/img/humanTopHandXInterval.png?raw=true)


