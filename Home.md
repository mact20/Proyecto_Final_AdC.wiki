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
Asignamos una variable para las lecturas del sensor.  
```python
print("getting temp")
humidity, ambientTemp = Adafruit_DHT.read_retry(humiditySensor,4)
targetTime = time.time() + repeatTime
```
Actualizamos el valor de la temperatura.  
```python
print("Humedad")
draw.text((x, top),       "Humedad",  font=font, fill=255)
draw.text((x, top+8),     str(humidity),  font=font, fill=255)
draw.text((x, top+16),    "Temperatura Ambiente",  font=font, fill=255)
draw.text((x, top+25),    str(ambientTemp),  font=font, fill=255)
```
Desplegamos el resultado en la pantalla OLED.  

**3. Acelerómetro**  
```python
mpu = mpu6050(0x68)
```
El acelerómetro y giroscopio van a usar el mismo sensor; por lo tanto, su dirección en i2c va a ser la misma.
```python
accel_data = mpu.get_accel_data()
```
Actualizamos los valores del acelerometro.  
```python
print("Acelerometro")
draw.text((x, top),       "Acelerometro",  font=font, fill=255)
draw.text((x, top+8),     "X: " + str("%.2f" % accel_data['x']),  font=font, fill=255)
draw.text((x, top+16),    "Y: " + str("%.2f" % accel_data['y']),  font=font, fill=255)
draw.text((x, top+25),    "Z: " + str("%.2f" % accel_data['z']),  font=font, fill=255)
```
Desplegamos estos resultados en la pantalla OLED.  

**4. Giroscopio**  
```python
gyro_data = mpu.get_gyro_data()
```
Actualizamos los valores del giroscopio.
```python
print("Giroscopio")
draw.text((x, top),       "Giroscopio",  font=font, fill=255)
draw.text((x, top+8),     "X: " + str("%.2f" % gyro_data['x']),  font=font, fill=255)
draw.text((x, top+16),    "Y: " + str("%.2f" % gyro_data['y']),  font=font, fill=255)
draw.text((x, top+25),    "Z: " + str("%.2f" % gyro_data['z']),  font=font, fill=255)
```
Vemos los resultados en la pantalla OLED.  
### GUi
Para la parte de la interfaz grafica usamos la herramienta "Qt Desginer" la cual nos permitió crear una interfaz grafica de manera sencilla, poder personalizar la interfaz a nuestras necesidades. Se le agregaron 3 botones diferentes, uno para cada sensor que se usa, además de un espacio para poder mostrar el valor de el sensor seleccionado al momento.  
![Exameple1](https://i.imgur.com/Ubnxpsi.png)  
Al ya tener el diseño listo en la plataforma de Qt Designer, se tiene que realizar los siguientes comandos en la terminal:
```
$ pyuic5 -x <nameOfQtProject>.ui -o <newFile>.py
```
Al correr ese comando, la herramienta "pyuic5" convierte al archivo .ui a un archivo .py con el que podamos trabajar en código para darle un funcionamiento especifico a cada uno de los elementos agregados. En nuestro caso, a cada uno de los botones se le agrego un parámetro para así, poder determinar cuando se presiona este. 
```python
QtWidgets.QPushButton(self.centralwidget, clicked= lambda: self.press_it(0))
```
Este segundo parámetro es el que va a determinar que botón se presiona, se manda a una rutina llamada "press_it" un valor diferente dependiente del botón que se presione, un 0 si se presiona el botón de la temperatura ambiental y humedad, un 1 si se presiona el botón de la temperatura de un objeto y un 2 si se presiona el botón de la aceleración y 4 si se presiona el botón del giroscopio.  
Posteriormente, dentro de la rutina ya mencionada, se determina la acción que se hará por cada botón. 
```python
def press_it(self, pressed):
        global seleccion
        seleccion = pressed
        
        if pressed == 0:
            self.hum.setStyleSheet("background-color: rgb(255, 170, 0);")
            self.temp.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.acc.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.giro.setStyleSheet("background-color: rgb(170, 170, 255);")
        elif pressed == 1:
            self.temp.setStyleSheet("background-color: rgb(255, 170, 0);")
            self.hum.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.acc.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.giro.setStyleSheet("background-color: rgb(170, 170, 255);")
        elif pressed == 2:
            self.acc.setStyleSheet("background-color: rgb(255, 170, 0);")
            self.temp.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.hum.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.giro.setStyleSheet("background-color: rgb(170, 170, 255);")
        elif pressed == 3:
            self.giro.setStyleSheet("background-color: rgb(255, 170, 0);")
            self.temp.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.hum.setStyleSheet("background-color: rgb(170, 170, 255);")
            self.acc.setStyleSheet("background-color: rgb(170, 170, 255);")
```
Como se puede ver, en la rutina recibe el valor que el botón manda al ser presionado y lo primero que hace la rutina es asignar el valor que manda el botón presionado y lo guarda en una variable para poder después usarlo para mostrar el valor seleccionado en la pantalla OLED y en el espacio dentro de la misma aplicación GUI. Después de esto, se tienen 4 diferentes condiciones, evaluadas con el mismo valor que cada botón envía, dentro de cada condición, se hace unos cambios en el diseño de la interfaz grafica, el botón seleccionado cambia de color y resetea el color del botón seleccionado anteriormente, para así, el usuario pueda distinguir el que botón esta presionado actualmente.  
Para poder mostrar el valor que se esta midiendo actualmente en la interfaz grafica se utiliza la variable a la que se le asigno el valor del botón presionado en la rutina anterior. Dependiendo de el valor recibido se actualiza el label con el valor que se necesita.  
Actualización de valor a temperatura ambiente y humedad:  
```python
self.label.setText(fechaHora + "\n"+"Humedad: " + str(humidity) + "\n" + "Temperatura Ambiente: " + str(ambientTemp))
```
Actualización de valor a temperatura de un objeto:  
```python
self.label.setText(fechaHora + "\n"+"Temperatura Objeto\n" + str(objTemperature))
```
Actualización de valor a acelerómetro:  
```python
self.label.setText(fechaHora + "\n"+"Acelerometro\nX: " + str("%.2f" % accel_data['x']) + "\n" + "Y: " + str("%.2f" % accel_data['y']) + "\nZ: " + str("%.2f" % accel_data['z']))
```
Actualización de valor a giroscopio:  
```python
self.label.setText(fechaHora + "\n"+"Giroscopio\nX: " + str("%.2f" % gyro_data['x']) + "\n" + "Y: " + str("%.2f" % gyro_data['y']) + "\nZ: " + str("%.2f" % gyro_data['z']))
```
### Aplicación IoT
La plataforma para la aplicación en IoT va a ser la de Blynk, la cual va a ser implementada mediante una aplicación en el celular. En esta aplicación debemos hacer el diseño de un dashboard el cual va a ser el frontend del proceso, usaremos labels para digitalizar los valores de los sensores. Se necesita primero hacer conexión al dispositivo creado en Blynk, para eso necesitamos hacer uso del Auth Token que no proporcionan para así establecer comunicación con la RaspBerry.
```python
import blynklib
BLYNK_AUTH = '-csCRO5lDH1S_Kuq7Cm-njpOOrCwtU4h'
blynk = blynklib.Blynk(BLYNK_AUTH)
```
Mediante el uso de como sacar los valores de las variables por los sensores, se van a hacer cambios a los labels encontrados en el dasboard de la aplicación.
```python
    blynk.virtual_write(0,objTemperature)
    
    blynk.virtual_write(1,accel_data['x'])
    blynk.virtual_write(2,accel_data['y'])
    blynk.virtual_write(3,accel_data['z'])
    
    blynk.virtual_write(4,gyro_data['x'])
    blynk.virtual_write(5,gyro_data['y'])
    blynk.virtual_write(6,gyro_data['z'])
    
    blynk.virtual_write(7,humidity)
    blynk.virtual_write(8,ambientTemp)
```
Aplicando esto veremos este resultado:
![](https://imgr.co/cache/img/ff4b255c1f0be87f6f3af51a73c75171.jpg)
### Diagrama de Conexiones
![](https://imgr.co/cache/img/42f576d30d0d49c1d36720bdb4cde6cf.jpg)
Tenemos de izquierda a derecha, la pantalla OLED, el Acelerómetro/Giroscopio, el sensor de Temperatura a distancia y el sensor de Temperatura y Humedad del ambiente.  
## Video de Funcionalidad
[Video Demostrativo](https://www.youtube.com/watch?v=QwAlFqjfx1w)
## Conclusión
Gracias a la realización de este proyecto pudimos ser capaces de realizar este tipo de aplicaciones usando una simple interfaz grafica por un Qt así como en una aplicación de IoT, también reforzamos nuestros conocimientos en el uso de la raspberry y la programación en python para el funcionamiento del proyecto. Esto fue posible gracias a las actividades y practicas realizadas a lo largo de todo el semestre en la materia de Arquitectura de Computadores, se pudo hacer uso de muchos elementos analizados en clase los cuales resultador ser de alta utilidad.
***