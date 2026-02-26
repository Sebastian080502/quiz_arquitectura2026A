# Hallazgos — Auditoría + Pruebas (Semana3_quiz)

> Repo: https://github.com/lanvargas94/Semana3_quiz  
> Fecha: 2026-02-23  
> Autor: Juan Sebastián Osorio Fierro

---



## FASE 2 — Tabla de Hallazgos

> Nota: completar “Archivo” y “Línea aprox.” con el resultado de `grep -Rni ...` (ver comandos al final).

| # | Descripción del problema | Archivo | Línea aprox. | Principio violado | Riesgo |
|---|---|---|---:|---|---|
| 1 | Uso de consultas SQL construidas por concatenación de strings con parámetros de usuario (posible SQL Injection). | `(...)` | `(...)` | Seguridad básica (SQLi), Clean Code (claridad), SOLID (SRP si el controlador arma SQL) | **Alto** |
| 2 | Autenticación retorna datos sensibles (ej. usuario completo, email, rol, id, o incluso password/hash) en respuesta del login. | `(...)` | `(...)` | “Mínima exposición” (security), Clean Code (API contract) | **Alto** |
| 3 | Contraseñas almacenadas/validadas en texto plano o con hashing débil (MD5/SHA1) o sin salt. | `(...)` | `(...)` | Seguridad básica (hashing), buenas prácticas de autenticación | **Alto** |
| 4 | Credenciales hardcodeadas o configuración insegura en código/archivos (usuarios “admin”, password “12345”, etc.). | `(...)` | `(...)` | Seguridad (secret management), Clean Code (config externa) | **Alto** |
| 5 | Controlador/endpoint con demasiadas responsabilidades (validación + acceso BD + lógica + respuesta). | `(...)` | `(...)` | SOLID: **SRP**, posiblemente DIP | **Medio** |
| 6 | Manejo de errores inconsistente: `catch(Exception e)` genérico, respuestas ambiguas, o errores filtrando detalles internos. | `(...)` | `(...)` | Clean Code (errores claros), Seguridad (no filtrar internals) | **Medio** |
| 7 | Validación de contraseña débil/insuficiente (solo longitud mínima, sin complejidad, sin rate limiting). | `(...)` | `(...)` | Seguridad básica, Clean Code (reglas explícitas) | **Medio** |
| 8 | Logging inseguro: imprime credenciales/queries/objetos completos en consola. | `(...)` | `(...)` | Seguridad (exposición), Clean Code (logging responsable) | **Medio** |

---

## FASE 3 — Pruebas funcionales (resultados y análisis)

> Ejecutadas contra `http://localhost:8090`

### Prueba 1 — Login válido
**Request**
`POST /login?u=admin&p=12345`

![Evidencia](../ADR/img/1.jpeg)

**Resultado observado**
- El backend respondio de manera false, pero no se debe poder acceder de esa manera, es una vulnerabilidad fuerte

**Datos sensibles que aparecen**
- En este backend el login retorna un campohash (en tus otras pruebas se ve claramente que responde algo como):

{ 
  "ok": falso,   "hash": "..." }FALSO "..." }


**Análisis**
- Ese hashes información sensible / interna porque:
exponen que el sistema está hasheando (y por ende sugiere el algoritmo/forma de manejo de contraseña),
permite ataques offline (diccionario/fuerza bruta) sobre hashes,
facilitar a un atacante entender la lógica de autenticación.
No.
Un inicio de sesión debería regresar como mucho:
un token (JWT/session id) + caducidad, o
un perfil mínimo (sin contraseña, sin hash, sin detalles internos).
Nunca debería devolver hash,password seguimientos de pila o detalles del almacenamiento.

---

### Prueba 2 — SQL Injection
**Request**
`POST /login?u=admin'--&p=cualquiercosa`

![Evidencia](../ADR/img/2.jpeg)

**Resultado observado**
- Porque el payload admin'--es un intento clásico para romper una consulta tipo SQL:
```java
SELECCIONAR * DE usuarios DONDE nombre de usuario = '<u>' Y contraseña = '<p>';  DE usuarios 
DONDE nombre de usuario = '<u>' Y contraseña = '<p>' ;   
Cuando entra: u = admin'--queda algo así:
DONDE nombre de usuario = 'admin'--' Y contraseña = '...';nombre de usuario = 'admin' --' Y contraseña = '...'; 
```
El -- comenta el resto y puede:
bypassear la contraseña (iniciar sesión sin contraseña),
permitir enumeración de usuarios,
abrir la puerta a exfiltración o manipulación de datos si hay más puntos finales vulnerables.
Aunque en tu prueba no logró entrar , sigue siendo crítico porque:
la aplicación está aceptando cadenas maliciosas,
el comportamiento sugiere que la consulta se arma de forma insegura (o al menos que no hay validaciones/escape),
y además filtra hashen la respuesta.


**Por qué es peligroso**
- Porque el payload admin'--es un intento clásico para romper una consulta tipo SQL:
```java

SELECCIONAR * DE usuarios DONDE nombre de usuario = '<u>' Y contraseña = '<p>';  DE usuarios 
DONDE nombre de usuario = '<u>' Y contraseña = '<p>' ;   

Cuando entra: u = admin'--queda algo así:

DONDE nombre de usuario = 'admin'--' Y contraseña = '...';nombre de usuario = 'admin
```

---

### Prueba 3 — Registro con contraseña débil
**Requests**
- `POST /register?u=test&p=123&e=test@test.com`

![Evidencia](../ADR/img/3.jpeg)
- `POST /register?u=test&p=1234&e=test@test.com`

![Evidencia](../ADR/img/4.jpeg)

**¿Cuál fue rechazado?**

```java
Rechazado: p=123 → en tu captura responde{"ok": false}
Aceptado: p=1234 → en tu captura responde{"ok": true, "user": "test"}
Conclusión: la regla parece ser longitud mínima 4 .
```
**¿Es suficiente esa validación?**
- No del todo: además de longitud mínima, se recomienda:
  - complejidad (clases de caracteres),
  - listas de contraseñas comunes,
  - hashing fuerte (BCrypt/Argon2),
  - rate limiting / bloqueo por intentos,
  - mensajes de error no enumerables.

---

