### Construction

### Wiring

![Wiring](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/diagrams/granular/WifiDiagram.png)

Aside from power and ground the Huzzah Esp866 board requires only two other wires. Because we need a serial connection between the Huzzah and AboveWater Arduino the following two connections are made:

```
Green 14 (Huzzah) -> Rx (Arduino)
White Rx (Huzzah) -> Tx (Arduino)

Power:
Ground (-) -> GND
Power (+) -> V+
```

#### Software

After those few connections move on to [[ClientConnect]] software.