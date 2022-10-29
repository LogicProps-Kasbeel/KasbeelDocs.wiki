# Estructura General MQTT

Cabecera MQTT: `tipo / grupo / nombre / args`

Campo        | Descripción
------------ | ---------------------------------------
**_tipo_**   | juego, luz, musica, puerta, efecto
**_grupo_**  | Nombre que agrupa varios esp8266
**_nombre_** | Nombre unico de cada esp8266
**_args_**   | Argumentos dependientes de cada esp8266

## Informacion de Conexion

Campo    | Descripción
-------- | -------------
Ip mqtt  | 192.168.1.XXX
Usuario  | kasbeel
Contr    | kasbeel
WiFi usr |
WiFi pss |

# Juegos

## Plantitas

**Cabecera:** `juego/plantitas/plantitas`

### Publica

#### `.../estado`

```javascript
{
  /* Array con bool de si el hall esta colocado */
  "halls":{0,0,1}
}
```

- Publica cada vez que hay un cambio
- Publica cada KeepAlive (15seg)

### Subscribe

## No se subscribre a nada
