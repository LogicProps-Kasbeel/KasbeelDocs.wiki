
# Topicos Comunes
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
    "lib_version":"1.0.0",
    "topic_header":"juegos/macetas",
    "subscribed":["restart"],
    "keepalive":5000
}
```
</td>
    <td>Información de version de la libreria iot_utils </td>
  </tr>
  <tr>
    <td><code>fw_version</code></td>
    <td>"1.0"</td>
    <td>Versión FW del programa</td>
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

### Esquema
![Macetas](https://github.com/LogicProps-Kasbeel/KasbeelDocs/blob/main/esquemas_electricos/macetas.svg)


</details>

