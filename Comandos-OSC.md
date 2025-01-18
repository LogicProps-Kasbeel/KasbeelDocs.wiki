> [!NOTE]
> Listado de comandos OSC usados en Kasbeel

# Estructura

El ordenador donde corre el **Daslight** abre el puerto 7000 para recibir comandos. Estos comandos han de empezar como `/osc/ds/...`

La **raspberry pi** abre el puerto 7001 para recibir comandos osc, y solo escucha a los que empiecen con `/osc/pi/...`

> [!WARNING]
> Todos los comandos han de tener argumento (por ejemplo un numero fijo) pero no se usa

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

# Comandos Daslight

# Comandos Pi


