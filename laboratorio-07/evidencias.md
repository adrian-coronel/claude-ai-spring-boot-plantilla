# Laboratorio 07 · Person API: evidencias

Laboratorio con las misiones marcadas: [laboratorio-person-api.html](laboratorio-person-api.html) (descárgalo y ábrelo en el navegador).

## 1. Servicios levantados (misión 2)

Los tres contenedores en estado **healthy**.

![Los tres contenedores en estado healthy](img/1-docker-ps.webp)

## 2. JWT decodificado (misión 3)

Respuesta del token, sin mostrarlo:

![Respuesta del endpoint de token](img/2-token.png)

Carga decodificada:

```json
{
  "sub": "person-client",
  "aud": "person-api",
  "scope": "persons.read persons.write",
  "iss": "http://person-api",
  "exp": 1798500042,
  "iat": 1798496442,
  "jti": "527dcf0d-7122-4a3a-849d-3219e278b180"
}
```

Duración: `exp − iat` = 3600 s (1 hora).

## 3. Códigos de error (misión 5)

`$TOKEN` es un token normal y `$RO`, uno de solo lectura (`scope=persons.read`).

| Código | Motivo | Comando |
|---|---|---|
| **401** | Sin token | `curl -i localhost:8080/api/v1/persons` |
| **400** | Datos inválidos | `curl -i -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' localhost:8080/api/v1/persons -d '{"firstName":"","lastName":"X","email":"no-es-email"}'` |
| **403** | Token de solo lectura | `curl -i -H "Authorization: Bearer $RO" -H 'Content-Type: application/json' localhost:8080/api/v1/persons -d '{"firstName":"C","lastName":"D","email":"c@example.com"}'` |
| **404** | La persona no existe | `curl -i -H "Authorization: Bearer $TOKEN" localhost:8080/api/v1/persons/999` |
| **409** | Email repetido (Ada ya existe) | `curl -i -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' localhost:8080/api/v1/persons -d '{"firstName":"A","lastName":"B","email":"ADA@EXAMPLE.COM"}'` |
| **429** | Intento 11 con secreto incorrecto | `for i in $(seq 1 11); do curl -s -o /dev/null -w '%{http_code} ' -u person-client:incorrecta -d grant_type=client_credentials localhost:8080/oauth2/token; done` |

## 4. Grafana y Loki (misión 6)

### Dashboard filtrado por WARN

![Dashboard con Level = WARN](img/3-dashboard-warn.png)

### Consulta que devuelve 10

```logql
sum(count_over_time({app="person-api"} |= "Token request rejected" [$__range]))
```

![Consulta en Explore con las 10 líneas contadas](img/4-consulta-10.webp)

Rango: 28/12/2026, de 18:34 a 18:35. Abajo se ven las 10 líneas contadas. Son 10 y no 11 porque el último intento se bloqueó con 429, que no escribe log.

## 5. Test roto a propósito (misión 10)

Cambio: `max-failed-attempts` de 5 a 3 en `application-test.yml`.

```text
PersonApiTests.bruteForceIsRateLimited:111 Status expected:<401> but was:<429>
```

**Explicación:** el test hace cinco intentos con un secreto incorrecto y espera 401 en todos. Con el límite en 3, la IP queda bloqueada tras el tercer fallo y el cuarto intento recibe 429. El código no tiene ningún error: lo que rompió el test fue el cambio de configuración.
