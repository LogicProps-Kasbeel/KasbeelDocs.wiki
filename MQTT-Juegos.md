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

# Colores Conductivos

- **Cabecera** `juego/coloresCond/coloresCond`
- **Codigo**: [Link a la carpeta codigo](https://github.com/LogicProps-Kasbeel/codigos-esp8266/tree/main/juegos/JuegoColores/colores_conductivos)
- **Esquema Electrico**: [Link al esquema electrico](https://github.com/LogicProps-Kasbeel/KasbeelDocs/blob/main/esquemas_electricos/colores_conductivos.png)

**Resumen**

Topico                            | P/S | Descripción
--------------------------------- | --- | ----------------------------------
[`/estado`](#coloresCondestado)   | Pub | Info estado
[`/mano`](#coloresCondmano)       | Pub | Ultima mano pulsada
[`/comando`](#coloresCondcomando) | Sub | Se subscribe a comandos
[`/debug/`](#coloresConddebug)    | Pub | Publica info debug si debug activo

## `coloresCond/estado`

- **KeepAlive**: 5 seg
- **Publica:** json

```javascript
{
  /* Modo operacion*/
  "modo": "idle" | "standby" | "active" | "solved" ,

  /* Publicar informacion de debug? */
  "debug": true | false
}
```

## `coloresCond/mano`

- **Publica:** json
- **manoCorrecta** y **sec_cnt** solo estan en modo **"active"**

```javascript
{
  /* Ultima mano pulsada */
  "mano": "red" | "green" | "blue",

  /* La mano correcta en la Secuencia  */
  "manoCorrecta": "red" | "green" | "blue",

  /* Contador de la secuencia */
  "sec_cnt":1
}
```

## `coloresCond/comando`

- **Subscribe** a json

```javascript
{
  /* Modo de operacion */
  "modo":"idle" | "active" | "standby" | "solved" ,

  /* Publicar informacion de debug? */
  "debug": true | false
}
```

Modo      | Descripción
--------- | ---------------------------------------------------
`idle`    | Leds apagados y botones no hacen nada
`standby` | Leds encendidos y parpadean, pero juego desactivado
`active`  | Leds encendidos y juego activado
`solved`  | Leds apagados y juego resuelto

## `coloresCond/debug/`

- **Publica** un topico para cada mano con el valor analogico de la lectura

  - `coloresCond/debug/red`
  - `coloresCond/debug/green`
  - `coloresCond/debug/blue`

- Valor entre 0 y 1025

- Se activa desde **comando**

--------------------------------------------------------------------------------

# Plantitas

- **Cabecera:** `juego/coloresCond/plantitas`
- **Codigo**: [Link a la carpeta codigo](https://github.com/LogicProps-Kasbeel/codigos-esp8266/tree/main/juegos/JuegoColores/plantitas)
- **Esquema Electrico**: [Link al esquema electrico](https://github.com/LogicProps-Kasbeel/KasbeelDocs/blob/main/esquemas_electricos/plantitas.png)

**Resumen**

Topico                        | P/S | Descripción
----------------------------- | --- | -----------------
[`/estado`](#plantitasestado) | Pub | publica el estado

## `plantitas/estado`

- Publica cada vez que hay un cambio
- **KeepAlive** 5 seg
- **Publica** json

```javascript
{
  /* Array con bool de si el hall esta colocado */
  "halls":{0,0,1}
}
```
