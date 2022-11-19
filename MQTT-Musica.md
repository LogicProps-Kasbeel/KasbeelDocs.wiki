# Estructura General MQTT

Cabecera MQTT: `tipo / grupo / nombre / args`

Campo        | Descripción
------------ | ---------------------------------------
**_tipo_**   | juego, luz, musica, puerta, efecto
**_grupo_**  | Nombre que agrupa varios esp8266
**_nombre_** | Nombre unico de cada esp8266
**_args_**   | Argumentos dependientes de cada esp8266

**estado** Todos los esp8266 publican al topico estado peridociamente cada 5 seg

## Informacion de Conexion

Campo    | Descripción
-------- | -------------
Ip mqtt  | 192.168.1.XXX
Usuario  | kasbeel
Contr    | kasbeel
WiFi usr |
WiFi pss |

--------------------------------------------------------------------------------

# Musica Efectos

- **Cabecera**: `musica/efectos/efectos`
- **Codigo**: [Link a la carpeta de codigo](https://github.com/LogicProps-Kasbeel/codigos-esp8266/tree/main/musica/musica_efectos)
- **Esquema Electrico**: TODO

**Resumen**

Topico                      | P/S | Descripción
--------------------------- | --- | -----------
[`/estado`](#efectosestado) | Pub | Info estado
[`/play`](#efectosplay)     | Sub | play
[`/stop`](#efectosstop)     | Sub | stop
[`/vol`](#efectosvol)       | Sub | volumen

## `efectos/estado`

- **KeepAlive**: 15 seg
- **Publica:** json

```javascript
[
  {
    "id":0,   // Id de la sala
    "cmd":61, // Numero comando mp3
    "data":1  // Data del comando
  }
]
```

## `efectos/play`

- **Subscribe** arry de json
- Play a la pista que quieras en el mp3 efectos indicado

```javascript
[
{
  "id":0,     // Id de la sala
  "folder":1, // Numero de la carpeta
  "file":3    // Numero de la pista
}
]
```

### Estructura de la SD

```
+-+- 01
  |   + 001-Happy_Dance.mp3
  |   + 002-O_Sole_Mio.mp3
  |
  +- 02
  |   + 003-Humpty_Dumpty.mp3
  |   + 004-Incy_Wincy_Spider.mp3
  |   + 005-Grand_Duke.mp3
  |
  +- 03
      + 006-Fernando.mp3
      + 007-Mamma_Mia.mp3
```

## `efectos/stop`

- **Subscribe** arry de json
- Stopal mp3 efectos indicado

```javascript
[
{
  "id":0,     // Id de la sala
}
]
```

## `efectos/vol`

- **Subscribe** arry de json
- Volumen al mp3 efectos indicado

```javascript
[
{
  "id":0,     // Id de la sala
  "vol":30    // Volumen del 1 al 30
}
]
```
