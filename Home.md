“Acerca de”

Propósito de la app (IMC, registro/login, histórico, accesibilidad).

Capturas de pantalla (Login, Registro, Dashboard con gráfica, Historial con fetch).

Prueba 1

![Prueba 1](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%201.png)


Prueba 2

![Prueba 2](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%202.png)


Prueba 3

![Prueba 3](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%203.png)

Prueba 4

![Prueba 4](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%204.png)

Prueba 5

![Prueba 5](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%205.png)

Prueba 6

![Prueba 6](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%206.png)

Prueba 7

![Prueba 7](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%207.png)

Prueba 8

![Prueba 8](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%208.png)

Prueba 9

![Prueba 9](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%209.png)


“Proyecto”

Arquitectura MVC (diagrama simple).

Clases por capa (modelo: User, Measurement; repos; servicios; controladores).

Seguridad: rutas protegidas, PasswordEncoder.

Base de datos: diagrama (users–measurements 1:N) + razones (validaciones, normalización).

Endpoints REST:

GET /api/measurements → 200 JSON/XML (lista MeasurementDTO con links)

GET /api/measurements.csv → 200 text/csv (opcional)

(si expones POST/DELETE REST, documéntalos también)

Hipermedia: ejemplo de payload con self/delete.

“Guías”

Instalación

Requisitos (JDK 11, Maven)

mvn clean package -DskipTests

java -jar target/consultorio-citas-1.0.0.jar

Uso

Registro (validaciones: edad ≥15, estatura 1.00–2.50)

Login

Nueva medición (peso > 0)

Dashboard (tarjeta + gráfica)

Historial (llenado vía REST)

Export CSV (si lo agregas)

Pruebas REST (cURL) (incluye ejemplos JSON/XML)

Ramas y flujo Git (nombres de features, PR a develop, tag en master)