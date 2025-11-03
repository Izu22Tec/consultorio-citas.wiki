“Acerca de”

Propósito de la app (IMC, registro/login, histórico, accesibilidad).

Capturas de pantalla (Login, Registro, Dashboard con gráfica, Historial con fetch).

![Prueba 1](https://github.com/Izu22Tec/consultorio-citas/blob/main/Prueba%201.png)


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