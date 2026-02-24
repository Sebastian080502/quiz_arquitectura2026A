# ADR-001: [Título de la decisión]
## Contexto
## Decisión
## Consecuencias
## Alternativas consideradas


---

## 3) `ADR/001-template.md` (completado en contenido, listo para pegar)



```md
# ADR-001: Refactorización del módulo de autenticación por violaciones críticas de seguridad y Clean Code

## Contexto
El sistema expone endpoints de autenticación y registro (por ejemplo `/login` y `/register`) con el objetivo de validar credenciales y crear usuarios. Durante la auditoría del código se identificaron riesgos críticos de seguridad y mantenibilidad, especialmente alrededor del manejo de credenciales, acceso a base de datos desde capas indebidas y validaciones insuficientes.  
Los hallazgos incluyen indicios de consultas SQL construidas por concatenación (riesgo de SQL Injection), exposición de información sensible en respuestas de login, y prácticas débiles de manejo de contraseñas (almacenamiento/validación insegura o validación superficial). Adicionalmente, la lógica de autenticación se encuentra acoplada a controladores o clases con múltiples responsabilidades, dificultando pruebas, cambios y evolución.  
Estos problemas son urgentes porque un bypass de login o filtración de datos impacta directamente a usuarios y al negocio, y porque la deuda técnica reduce la velocidad del equipo y aumenta el costo de mantenimiento. La decisión debe priorizar seguridad “por defecto”, contratos de API consistentes y separación clara de responsabilidades.

## Decisión
1. **Eliminar SQL Injection reemplazando construcción manual de SQL por consultas parametrizadas.**  
   Se migrará cualquier uso de `Statement`/concatenación hacia `PreparedStatement` (o el mecanismo equivalente del framework/driver), asegurando que los parámetros de entrada (`u`, `p`, etc.) nunca se interpolen como SQL. Esto mitiga bypass de autenticación y ataques de exfiltración.
2. **Rediseñar el contrato del endpoint `/login` para mínima exposición.**  
   El login no debe retornar entidades completas ni campos sensibles. Se retornará únicamente un resultado de autenticación (idealmente un token) y un perfil mínimo necesario para UI/cliente (ej. `username`, `role`), evitando `password`, `hash`, detalles internos y mensajes de error que permitan enumeración.
3. **Fortalecer manejo de contraseñas y validaciones del registro.**  
   Se aplicará hashing robusto con salt (BCrypt/Argon2) y se ampliará la validación de contraseñas más allá de longitud mínima: reglas de complejidad, evitar contraseñas comunes y mensajes de error seguros.  
4. **Separación de responsabilidades (SRP/DIP) en el módulo de autenticación.**  
   Se moverá la lógica de autenticación a un `AuthService` (caso de uso) y el acceso a datos a un `UserRepository` (puerto/adaptador), dejando al controlador como orquestador de request/response. Esto reduce acoplamiento, mejora testabilidad y habilita cambios futuros (por ejemplo, JWT, OAuth, etc.).

> Arquitectura objetivo (alto nivel):
> `AuthController -> AuthService -> UserRepository (parametrizado) -> DB`
> y DTOs explícitos para request/response.

## Consecuencias

### Consecuencias positivas
- Reducción inmediata del riesgo de bypass de login (SQL Injection) y filtración de datos.
- Contratos de API más claros y consistentes; menor exposición de información sensible.
- Mejor mantenibilidad: clases pequeñas, responsabilidades claras y código testeable.
- Base sólida para evolucionar autenticación (tokens, expiración, roles, auditoría).

### Consecuencias / riesgos
- Requiere tiempo de refactoring y pruebas de regresión (posibles cambios en respuestas para clientes existentes).
- Puede introducir deuda técnica temporal si se migra por partes (convivencia de código viejo/nuevo).
- Se necesita ajustar tests y documentación para el nuevo contrato de login/registro.

## Alternativas consideradas
1. **Reescribir el módulo desde cero.**  
   Descartado porque el tiempo del quiz es limitado y aumenta el riesgo de romper flujos existentes sin cobertura de pruebas suficiente.
2. **Corregir solo la seguridad sin refactorizar estructura (nombres/SRP).**  
   Descartado porque “parchar” únicamente SQLi/contraseñas sin separar responsabilidades mantiene el sistema frágil y difícil de extender; la deuda reaparece en el siguiente cambio.