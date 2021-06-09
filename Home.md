**Equipo GPU:**

Marco Aurelio Cepeda Treviño         A00824947  
Carlos Madruga Coronado		     A01283205  
José Miguel Carrillo Hernández       A01197266
  
## Introducción
A lo largo del semestre en la clase hemos estado viendo y practicando distintos elementos los cuales nos pueden ayudar a entender los temas relacionados con la materia de Arquitectura de Computadoras. Vamos a aplicar estos elementos para realizar un sistema de monitoreo para una aplicación en específico.  

Este proyecto va a contar con la lectura de 3 variables físicas, en este caso vamos a hacer uso de los sensores de temperatura, humedad, acelerómetro y giroscopio. Tales lecturas van a aparecer en la pantalla OLED usada anteriormente y en la interfaz gráfica. Esta interfaz gráfica permitirá mostrar el monitoreo de estos sensores en cada segundo mediante el uso de una tabla o gráfica, este monitoreo solo aparece cuando haces la selección del sensor que quieras observar.  

La idea sobre la aplicación de este proyecto es hacer una clase de robot de rescate el cual pueda detectar temperaturas humanas y así localizarlo con el uso del acelerómetro.
## Desarrollo
### Uso de Sensores
Para poder empezar con la aplicación se necesita conocer como hacer uso de los sensores que vamos a utilizar:  

**1. Sensor de Temperatura a Objeto**  
```python
thermometer = MLX90614(bus, address=0x5A)
```
Asignamos el termómetro a la dirección de 0x5A para usarlo con el protocolo de i2c.  
```python
objTemperature = thermometer.get_obj_temp()
```
Se actualiza el valor de la temperatura.  
```python
print("Temperatura")
draw.text((x, top),       "Temperatura",  font=font, fill=255)
draw.text((x, top+8),     str(objTemperature) + " C",  font=font, fill=255)
draw.text((x, top+16),    "",  font=font, fill=255)
draw.text((x, top+25),    "",  font=font, fill=255)
```
Desplegamos el resultado en la pantalla OLED.

**2. Sensor de Humedad y Temperatura ambiental**  
```python
humiditySensor = Adafruit_DHT.DHT11
```
Asignamos una variable para las lecturas del sensor
```python
print("getting temp")
humidity, ambientTemp = Adafruit_DHT.read_retry(humiditySensor,4)
targetTime = time.time() + repeatTime
```
Actualizamos el valor de la temperatura.
**3. Acelerómetro**  
**4. Giroscopio**  
### GUi
Para la parte de la interfaz grafica usamos la herramienta "Qt Desginer" la cual nos permitió crear una interfaz grafica de manera sencilla, poder personalizar la interfaz a nuestras necesidades. Se le agregaron 3 botones diferentes, uno para cada sensor que se usa, además de un espacio para poder mostrar el valor de el sensor seleccionado al momento.  
![Exameple1](https://i.imgur.com/Ubnxpsi.png)  
Al ya tener el diseño listo en la plataforma de Qt Designer, se tiene que realizar los siguientes comandos en la terminal:
```
$ pyuic5 -x <nameOfQtProject>.ui -o <newFile>.py
```
Al correr ese comando, la herramienta "pyuic5" convierte al archivo .ui a un archivo .py con el que podamos trabajar en código para darle un funcionamiento especifico a cada uno de los elementos agregados. En nuestro caso, a cada uno de los botones se le agrego un parámetro para así, poder determinar cuando se presiona este. 
```python
QtWidgets.QPushButton(self.centralwidget, clicked= lambda: self.press_it(1))
```
Este segundo parámetro es el que va a determinar que botón se presiona, se manda a una rutina llamada "press_it" un valor diferente dependiente del botón que se presione, un 1 si se presiona el botón de la humedad, un 2 si se presiona el botón de la temperatura y un 3 si se presiona el botón de la aceleración.  
Posteriormente, dentro de la rutina ya mencionada, se determina la acción que se hará por cada botón. 
```python
def press_it(self, pressed):
        if pressed == 1:
            self.label.setText("HUMEDAD")
            self.hum.setStyleSheet("background-color: rgb(255, 170, 0);")
            self.temp.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.acc.setStyleSheet("background-color: rgb(170, 170, 255);")
        elif pressed == 2:
            self.label.setText("TEMPERATURA")
            self.temp.setStyleSheet("background-color: rgb(255, 170, 0);")
            self.hum.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.acc.setStyleSheet("background-color: rgb(170, 170, 255);")
        elif pressed == 3:
            self.label.setText("ACELERACIÓN")
            self.acc.setStyleSheet("background-color: rgb(255, 170, 0);")
            self.temp.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.hum.setStyleSheet("background-color: rgb(170, 170, 255);")
```
Como se puede ver, en la rutina recibe el valor que el botón manda al ser presionado, dentro de cada una de las condiciones, se hace cada una de las acciones diferentes para cada botón. Una acción que hacen todos los botones es, que al ser seleccionado el botón, cambia de color para poder así demostrar que ese es el valor que se esta mostrando actualmente en la pantalla. Además cuando uno de los botones se acciona, el valor del texto se cambia al valor de dicho sensor seleccionado, para poder ser mostrado en tiempo real. 
### Aplicación Iot
## Video de Funcionalidad
## Conclusión

***