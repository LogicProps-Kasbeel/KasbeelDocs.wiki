Welcome to the KasbeelDocs wiki!

# Estructura General MQTT

Cabecera MQTT: `tipo / grupo / nombre / args`

Campo        | Descripción
------------ | ---------------------------------------
**_tipo_**   | juego, luz, musica, puerta, efecto
**_grupo_**  | Nombre que agrupa varios esp8266
**_nombre_** | Nombre unico de cada esp8266
**_args_**   | Argumentos dependientes de cada esp8266

# Utiles MQTT

**Subscribirse a un topico**

```bash
mosquitto_sub -d -u kasbeel -P kasbeel -t dev/test
```

**Publicar a un topico**

```bash
mosquitto_pub -d -u kasbeel -P kasbeel -t dev/test -m "Hello, World!"
```
