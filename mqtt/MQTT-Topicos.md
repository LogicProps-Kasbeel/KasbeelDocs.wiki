
# Topicos Comunes
> [!IMPORTANT]
> `http://:ip` te devuelve la informacion de lib_info
> 
> Desde `http://:ip/update` se puede actualizar el FW 

### Publicados
<table>
<thead>
  <tr>
    <th>Topico</th>
    <th>Ejemplo</th>
    <th>Descripcion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><code>lib_info</code></td>
    <td>
        
```json
{
  "fw_version":1,
  "fw_subversion":0,
  "lib_version":"1.0.0",
  "topic_header":"juegos/macetas",
  "subscribed":["restart"],
  "keepalive":5000
}
```
</td>
    <td>Información de version de la libreria iot_utils y version firmware del dispositivo</td>
  </tr>
  <tr>
    <td><code>keepalive</code></td>
    <td>1250</td>
    <td>Tiempo desde inicio que se publica cada 5segundos</td>
  </tr>
  <tr>
    <td><code>ip</code></td>
    <td>"192.168.1.52"</td>
    <td>Ip del dispositivo</td>
  </tr>

</tbody>
</table>




### Subscritos

Topico | Ejemplo | Descripcion
--- | --- | ---
`restart` | 1 | Reinicia el chip si recibe este topico
`cmd/reqinfo` | 1 | Pide la información de versión y fw al dispositivo










# Devices

<details><summary>

## macetas
</summary>

**Nombre**: `devices/macetas/`

### Publicados

Topico | Ejemplo | Descripcion
---- | ---- | ---
`halls` | [true,false,true] | Lista true/false del estado de cada hall magentico <br> true colocado / false no colocado 
`resuelto` | 1/0 | `1` si todos los halls colocados

### Subscritos

### HTTP
- `ip/update`: Actualizar fw
- `ip/estado`: JSON del estado

### Esquema
![Macetas](https://github.com/LogicProps-Kasbeel/KasbeelDocs/blob/main/esquemas_electricos/macetas.svg)

</details>





-------------------------------------------------------------------------------------------------------------------------

<details><summary>

## puertas con rfid
</summary>

- La tarjeta master (`0xFF`) es para abrir la puerta
- La tarjeta toggle (`0xFE`) es para cambiar el estado de la puerta

### Publicados

| Topico | Ejemplo | Descripcion                                                             |
|--------|---------|-------------------------------------------------------------------------|
| puerta | 1 / 0   | Publica **`1`** si la puerta esta **abierta** <br> Publica **`0`** si la puerta esta **cerrada** |

### Subscritos

<table><thead>
  <tr>
    <th>Topico</th>
    <th>Ejemplo</th>
    <th>Descripcion</th>
  </tr></thead>
<tbody>
  <tr>
    <td>cmd/abrir</td>
    <td>1</td>
    <td>Abre la puerta</td>
  </tr>
  <tr>
    <td>cmd/cerrar</td>
    <td>1</td>
    <td>Cierra la puerta</td>
  </tr>
  <tr>
    <td>cmd/abrir_cerrar</td>
    <td>

```json
{
    "tiempo":100
}
```
</td>
    <td>Abre la puerta el tiempo indicado y la vuelve a cerrar<br>Tiempo en milisegundos</td>
  </tr>
</tbody>
</table>



</details>

-------------------------------------------------------------------------------------------------------------------------


<details><summary>

## rayoled
</summary>

**Nombre**: `devices/rayoled/`

**IP**: `http://devices-rayoled.local` 

### Publicados

Topico | Ejemplo | Descripcion
---- | ---- | ---
| estado  | `{"estado":"OFF"}` | Publica el estado string en un objeto    |

Estados:
- `"OFF"`
- `"TEST"` *no implementado*
- `"READY"`
- `"PLAYING"`
- `"DONE"`


### Subscritos

<details><summary><code>/cmd/start</code></summary>

**Cuerpo:**
```javascript
{
  "led_speed": 15,      // Cada cuantos ms se actualiza el rayo
  "led_skipped": 2,     // Cuantos leds avanza en cada actualizacion
  "len_rayo": 12,       // longitud del rayo
  "color":[100, 0, 255],// color RGB
  "flip_leds": true     // si ir del reves
}
```
Si el campo no esta presente se dejara los valores por defectos

</details>

<details><summary><code>/cmd/test</code></summary>

**Cuerpo:**
```javascript
{
  "led_index": 5, // Indice a testear 
  "color": [255,255,255], // Color RGB
}
```

</details>


### HTTP
- `ip/update`: Actualizar fw
- `ip/estado`: JSON del estado
- `ip/cmd/start`: Empieza el efecto


</details>
