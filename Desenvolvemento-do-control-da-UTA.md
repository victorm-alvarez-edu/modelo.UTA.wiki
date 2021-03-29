# Desenvolvemento informático do control do modelo didáctico de UTA.
### Scripts para os ESP8266
Como se mencionou máis arriba, o control lévase a cabo mediante unha RaspberryPi (https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) que actúa como UC e que se comunica por WiFi con varias tarxetas ESP8266 (https://www.wemos.cc/en/latest/) (unha por módulo funcional da UTA). Cada un dos ESP8266 vai conectado fisicamente a un ou varios sensores/actuadores e encárgase de recoller a información dos mesmos (sensores) ou transmitir as ordes (actuadores). A programación de cada ESP8266 é en principio diferente, atendendo aos sensores ou actuadores en cada módulo particular. Aínda que inicialmente se prantexou programar cada ESP8266 de cada módulo por separado, valoráronse as vantaxes de unificar todos os scripts nun só e finalmente así se fixo. Desta maneira facilítase o posterior mantemento do script en termos de futuras melloras, inclusión de novos módulos ou mesmo modificacións internas dos módulos existentes da UTA.
O script global está dispoñible no repositorio a través desta URL: https://github.com/victorm-alvarez-edu/modelo.UTA/blob/main/modelo.UTA.todos.modulos.funcionais.ino

<img width="720" alt="Probas modulo recuperador" src="https://user-images.githubusercontent.com/26594148/112761173-4361a200-8ffa-11eb-8692-39779902bacf.jpeg">


Probas do módulo recuperador, onde se observan os tres sensores DHT11 (temperatura e humidade relativa), así como o ESP8266, montados nunha placa de probas. O da esquerda e outro ESP8266 configurado para un dos módulos de comportas.

### Preparación da RaspberryPi
Para configurar a RaspberryPi como UC do modelo de UTA, preparamos unha tarxeta microSD coa última actualización do SO Raspbian, na maneira habitual:
  * descarga da ISO na URL: https://downloads.raspberrypi.org/rpd_x86/images/rpd_x86-2021-01-12/2021-01-11-raspios-buster-i386.iso
  * gravación da ISO na tarxeta microSD con: 'sudo dd if="rpd_x86-2021-01-12/2021-01-11-raspios-buster-i386.iso" of=\dev\disk2 bs=1024'
  * unha vez feita a intalación do SO, configuralo do xeito habitual con 'sudo raspi-config'. Particularmente habilitar o servidor SSH e instalar un servidor VNC a fin de poderse conectar ao equipo en remoto, sen necesidade do monitor.
  * configurar as interfaces de rede da RaspberryPi para poder acceder en remoto desde varios locales, así como preparala como Access Point (AP), fin de que ela mesma xenere unha rede á que se poden conectar os diferentes ESP8266.
  * actualizar con sistemas con: 'sudo apt-get update && sudo apt-get upgrade' a fin de contar coas últimas versións das aplicacións que integran o SO.

Feitas as comprobacións previas de funcionamento óptimo do SO en remoto, pasamos a instalar os sevidores MQTT e Node-Red:
* instalación do servidor MQTT na súa versión mosquitto, aproveitamos para instalar tamén o cliente mosquitto: 'sudo apt-get install -y mosquitto mosquitto-clients'
* para instalar o servidor Node-Red seguimos as indicacións da documentación de 'nodered.org', específicas para o SO Raspbian (https://nodered.org/docs/getting-started/raspberrypi); executamos: 'bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)' e deixamos que actúe o auto-instalador (demora un ratiño).

Como nota importante: as indicacións que dá a páxina de nodered para facer que o servidor se execute automaticamente como un servizo do SO, dan problemas. Polo menos na nosa experiencia. Despois de moitas probas, optamos por facer que o servidor se execute en cada novo arranque do sistema, usando o servizo cron de Raspbian. Para iso editamos o 'crontab' como usuario 'pi' (crontab -e) e engadimos a seguinte liña ao arquivo: '@reboot /usr/bin/node-red-pi --max-old-space-size=256 >> /home/pi/.node-red/execucions.log'. O arquivo 'execucions.log' rexistra todas as mensaxes do servidor unha vez arrancado, a fin de poder facer un seguemento dos logs en caso de mal funcionamento do sistema.
Desta maneira, o servidor arranca en cada novo encendido da RaspberryPi e 'escoita' no porto 1880. Podemos acceder desde a propia RaspberryPi cun navegador calquera na URL: localhost:1880. Para acceder desde calquera outro equipo conectado á rede local, é preciso sustituír 'localhost' pola IP da Raspberry. O aspecto dos fluxos desenvolvidos aparecen na imaxe a seguir.

<img width="720" alt="Servidor NodeRed" src="https://user-images.githubusercontent.com/26594148/112761902-b6b8e300-8ffd-11eb-9316-d7e135192bda.png">
