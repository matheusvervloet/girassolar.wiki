![Foto Real](http://i.imgur.com/5pyr0sR.jpg)

#Esquemático
Esquemático do projeto feito utilizando o site [schematics.com](http://schematics.com).  
Os objetos utilizados foram criados manualmente com as ferramentas do site para representarem o mais próximo possível a realidade.

![Esquemático](https://raw.githubusercontent.com/matheusvervloet/girassolar/master/Esquematicos/esquematico.png)

#Implementação
O projeto foi implementado utilizando o [Intel Edison](http://www.intel.com/content/www/us/en/do-it-yourself/edison.html), o [Starter Kit do Grove](http://www.seeedstudio.com/wiki/Grove_-_Starter_Kit_v3), um Stepper Motor(PM55L) e o ULN2003A para interface com o Stepper Motor e uma fonte externa(5V 3A fixo) para alimentação do motor.

#Componentes
###LCD
![LCD](http://www.seeedstudio.com/wiki/images/thumb/0/03/Serial_LEC_RGB_Backlight_Lcd.jpg/400px-Serial_LEC_RGB_Backlight_Lcd.jpg)  
Utilizamos o LCD do Starter Kit do Grove, para controle utilizamos a biblioteca [pyupm_i2clcd](http://iotdk.intel.com/docs/master/upm/python/pyupm_i2clcd.html).  
[Exemplo de uso](https://github.com/matheusvervloet/girassolar/blob/master/Exemplos/lcd.py)  
[Exemplo de uso com sensor de luz](https://github.com/matheusvervloet/girassolar/blob/master/Exemplos/lcd_lightsensor.py)

###Relay
![Relay](http://www.seeedstudio.com/wiki/images/thumb/3/34/Twig-Relay.jpg/400px-Twig-Relay.jpg)  
Utilizamos o relay do Starter Kit do Grove para cortar o fornecimento do painel solar, para controle utilizamos a biblioteca [pyupm_grove](http://iotdk.intel.com/docs/master/upm/python/pyupm_grove.html).  
[Exemplo de uso](https://github.com/matheusvervloet/girassolar/blob/master/Exemplos/relay.py)

###Botão
![Botão](http://www.seeedstudio.com/wiki/images/thumb/9/93/Button1.jpg/400px-Button1.jpg)  
Botão simples do Starter Kit do Grove.

###Sensor de Luz
![Sensor de Luz](http://www.seeedstudio.com/wiki/images/thumb/a/a9/Grove_-_Light_Sensor_photo.jpg/400px-Grove_-_Light_Sensor_photo.jpg)   
Sensor de luz do Starter Kit do Grove, utilizado para encontrar a direção da fonte de luz mais forte e então apontar o painel solar para ela. Para controle utilizamos a biblioteca [mraa.Aio](http://iotdk.intel.com/docs/master/mraa/python/mraa.html#aio).  
[Exemplo de uso](https://github.com/matheusvervloet/girassolar/blob/master/Exemplos/lightsensor.py)  

###Painel Solar
![Painel Solar](http://i.imgur.com/TzZegZe.jpg)  
Painel solar comprado na internet.  
Mais informações [Painel Solar](https://github.com/matheusvervloet/girassolar/wiki/Painel-Solar).

###Stepper Motor
![Stepper Motor](http://i.imgur.com/jUZ3M7X.jpg)  
Stepper Motor(Motor de passo) de 4 bobinas do Laboratório 1 do Departamento de Computação.  
Possui 5 fios, 4 para bobinas e 1 comum.  
Mais informações [Stepper Motor](https://github.com/matheusvervloet/girassolar/wiki/Stepper-Motor).

###ULN2003A
![ULN2003A](http://i.imgur.com/36mWvAl.jpg)  
CI para interface com Stepper Motor do Laboratório 1 do Departamento de Computação.  
Mais informações [Stepper Motor](https://github.com/matheusvervloet/girassolar/wiki/Stepper-Motor).  
#####Pinout
![Pinout](https://upload.wikimedia.org/wikipedia/commons/b/b0/The_ULN2003_pinout.jpg)  
