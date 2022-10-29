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

# Juegos

## Colores Reactivos

**Cabecera** `juego/coloresReact/coloresReact`

**Resumen**

Topico     | Descripción
---------- | -------------------------------
`/estado`  | publica el estado
`/boton`   | publica el ultimo boton pulsado
`/comando` | Se subscribe a comandos

### `/estado`

- Publica Json cada cambio y keepAlive
- Informacion de boton, estado y leds

```javascript
{
  /* Color del ultimo boton: red, green, o blue*/
  "btn":"red",

  /* Mod: idle, standby o active*/
  "modo":"idle",

  /* Estado de los leds [red, green, blue]*/
  "led":[0,0,0]
}
```

### `/boton`

- Publica string del boton pulsado

```javascript
"red" | "green" | "blue"
```

### `/comando`

- Subscribe para comandos de cambiar de modo

```javascript
{
  /* Color del ultimo boton: red, green, o blue*/
  "modo":"idle" | "active" | "standby" ,
}
```

Modo      | Descripción
--------- | ---------------------------------------------------
`idle`    | Leds apagados y botones no hacen nada
`standby` | Leds encendidos y parpadean, pero juego desactivado
`active`  | Leds encendidos y juego activado

--------------------------------------------------------------------------------

## Plantitas

**Cabecera:** `juego/plantitas/plantitas`

**Resumen**

Topico    | Descripción
--------- | -----------------
`/estado` | publica el estado

### `/estado`

- Publica Json
- Publica cada vez que hay un cambio
- Publica cada KeepAlive (15seg)

```javascript
{
  /* Array con bool de si el hall esta colocado */
  "halls":{0,0,1}
}
```
