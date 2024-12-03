# Ambiente

***
## Softwares necessários

### Visual Studio Code
* Se ainda não tiver, segue documentação para [download](https://code.visualstudio.com)
### Python (De preferencia o mais atual)
* Segue link para downloads de [Python](https://www.python.org/downloads/)

## Instalação do projeto
Para esse projeto serão utilizados:
* Uma tela TFT de 2.4 polegadas que utiliza o driver [ST7789](https://www.alldatasheet.com/view.jsp?Searchword=St7789v&gad_source=1&gclid=CjwKCAiA9bq6BhAKEiwAH6bqoH5pmgKEpXWYo24bwdLp8rDlGunasJWnlxBtT3amckxvikAjhWIGDBoCq0gQAvD_BwE).
* Um sensor [DY50 ](https://cdn.awsli.com.br/945/945993/arquivos/FPM10A-DY50.pdf) para Biometria.
* Um sensor [PN532 ](https://www.nxp.com/docs/en/user-guide/141520.pdf) para copia e emulação de cartões NFCs.
* Um leitor e escritor de cartão NFC.
* Um Arduino Uno R3 e um Arduino Uno Mega 2560.
* Uma Protoboard não é necessária mas ajuda e muito a organizar o projeto
### Imagem da montagem do projeto
![circuit_image](https://github.com/user-attachments/assets/47c1d475-b9f7-43a1-8dac-acaa0637e84d)

Caso tenha quais quer duvidas a respeito da pinagem segue o link para o Cirkit onde poderá de maneira interativa clicar e arrastar os componentes para maior facilidade de interpretação: https://app.cirkitdesigner.com/project/01b08c48-bc71-42dc-8175-0d017ce1d7f0

## Configuração VS Code

* Ao Abrir o VS Code clique na aba de bibliotecas e instale o PlarformIO.

![image](https://github.com/user-attachments/assets/813cb6c7-4824-4450-b806-b3dbec7b72da)

* Assim que for aberto pela primeira vez o projeto no PlatformIO, pode ser que ele retorne alguns erros dizendo que não foi possivel localizar a biblioteca, porem clicando no botão abaixo o PlatformIO baixará e instalará quaisquer dependências que não estiverem no projeto

![image](https://github.com/user-attachments/assets/8d93d02d-7b28-4d94-b677-741c10f684fb)


