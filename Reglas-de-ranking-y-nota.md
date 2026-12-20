El ranking ordena por puntaje y, cuando hay empate, por fecha y hora de envío. La nota depende solo de la posición: baja de 5.00 hacia 3.50 según el número de grupos inscritos en el curso, y es 0.00 para quien no envía o saca 0 puntos.

**Orden del ranking**

1. Grupos que enviaron el reto con más de 0 puntos, de mayor a menor puntaje (máximo 100).
2. A igual puntaje, va primero el grupo que envió antes, según la fecha y hora de envío que guarda el servidor.
3. Al final, los grupos que no enviaron o que enviaron con 0 puntos, con nota 0.00.

**Nota por posición**

Con N = número de grupos inscritos en el curso y p = posición del grupo en el ranking (1 = el mejor):

```
Nota = 5 - 1.5 * (p-1)/(N-1)
```

La nota se redondea a dos decimales y solo se aplica a los grupos que enviaron con más de 0 puntos; si N = 1, ese grupo obtiene 5.00. Como N cuenta todos los grupos inscritos, el último con puntaje solo llega a 3.50 cuando todos los grupos enviaron con más de 0 puntos. Ejemplo con 6 grupos inscritos y 5 envíos:

| Posición | Grupo | Puntaje | Envío | Nota |
| --- | --- | --- | --- | --- |
| 1 | Alfa | 92 | 10:15:22 | 5.00 |
| 2 | Beta | 85 | 10:20:47 | 4.70 |
| 3 | Gamma | 85 | 10:31:09 | 4.40 |
| 4 | Delta | 70 | 10:18:03 | 4.10 |
| 5 | Épsilon | 40 | 10:44:56 | 3.80 |
| 6 | Zeta | sin entrega | sin entrega | 0.00 |

Beta y Gamma empatan en puntaje; Beta queda arriba porque envió 10 minutos antes.
