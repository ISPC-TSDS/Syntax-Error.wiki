# Modelo de Secuencia

> 📄 **Documento de referencia:** [Modelado EA 6](https://docs.google.com/document/d/1V-YodAQ1NsEdtZeyp6yJ7YEmFt1J1fmBBydJKR42IZY/edit?tab=t.0)

***
[Modelado EA 6.pdf](https://github.com/user-attachments/files/33646612/Modelado.EA.6.pdf)
## Participantes del Flujo (Reserva de Sala)

| Participante | Responsabilidad |
| :--- | :--- |
| **Cliente (Frontend Angular)** | Origina las peticiones y repite el intento si la reserva falla. Es el único elemento fuera del backend. |
| **ReservaListCreateAPIView** | Recibe el POST, delega la validación en el serializer y arma la respuesta HTTP (201 o 400). |
| **ReservaSerializer** | Valida que existan `usuarioId` y `salaId`, que `fin` sea posterior a `inicio` y que no haya solapamiento. Después crea la reserva. |
| **Reserva (modelo)** | En `save()` ejecuta `full_clean()` y vuelve a validar el solapamiento antes de insertar. |
| MySQL | Resuelve las consultas de usuario, sala y solapamientos, y guarda la reserva. |

## Diagrama de Secuencia

* Ver diagrama de secuencia en Draw.io: [diagrama_secuencia.drawio](https://drive.google.com/file/d/11b8yrfGmgTAMXJGe6nrPQ4tMCGoRvkiv/view?usp=sharing)