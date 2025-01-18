
# Esquema
```mermaid
flowchart LR
    ard(["Arduinos"])
    pi("`Pi <br> node-red`")
    ds[["Daslight"]]

    ard <-- mqtt --> pi
    linkStyle 0 stroke:cyan

    pi -- "`<b>/osc/ds/...</b> <br> port:7000`" --> ds
    ds -- "`<b>/osc/pi/...</b> <br> port:7001`" --> pi



    style ard fill:blue,color:white
    style pi fill:red,color:white
    
```

# Links Wiki
- ### [Lista de topicos MQTT](mqtt-topicos)
- ### [Lista Comandos OSC](commandos-osc)


# IPs
## Ip de Epiphany
Ip | Sistema
--- | ---
192.168.1.75 |	Control Epiphany
192.168.1.118| 	Audio
192.168.1.119| 	Regulador de Luz
192.168.1.120| 	Mesa de las Runas
192.168.1.121| 	Boton Play
192.168.1.122| 	Boton Stop
192.168.1.123| 	Juego Armario
192.168.1.124| 	Solenoide Wifi
192.168.1.125| 	Muñeca MP3
192.168.1.126| 	Tele Casita Munecas
192.168.1.127| 	Node Hall Casita Munecas
192.168.1.129| 	WatchDog Runas

## Kasbeel
Ip | Sistema
--- | ---
192.168.1.80 |	Kasbeel




# Esquema Basico

## Alimentacion NodemCUS
![Esquema basico](https://github.com/LogicProps-Kasbeel/KasbeelDocs/blob/main/esquemas_electricos/alimentacion.svg)

# Utiles MQTT

**Subscribirse a un topico**

```bash
mosquitto_sub -d -u kasbeel -P kasbeel -t dev/test
```

**Publicar a un topico**

```bash
mosquitto_pub -d -u kasbeel -P kasbeel -t dev/test -m "Hello, World!"
```
