# 01 — Grupos

## Propósito
Definir creación, gestión y membresía de grupos de jugadores.

## Reglas de negocio
- R1. Un grupo tiene entre 3 y 10 miembros activos.
- R2. El nombre del grupo tiene entre 3 y 30 caracteres.
- R3. Cada grupo tiene un `invite_code` único de 6 letras mayúsculas generado automáticamente.
- R4. El usuario que crea el grupo es el `creador` y no puede abandonar el grupo mientras tenga otros miembros.
- R5. Un usuario puede pertenecer a múltiples grupos simultáneamente.
- R6. Mínimo 3 miembros son necesarios para iniciar una temporada.

## Operaciones

### Crear grupo
**DADO** un usuario autenticado con un nombre de grupo válido  
**CUANDO** ejecuta `createGroup(name)`  
**ENTONCES** el sistema:
- Crea un grupo con el usuario como creador
- Genera automáticamente un `invite_code` único de 6 letras mayúsculas
- Retorna `{group_id, name, invite_code, creator_id, created_at}`

### Unirse a grupo
**DADO** un usuario autenticado y un `invite_code` válido  
**CUANDO** ejecuta `joinGroup(invite_code)`  
**ENTONCES** el sistema:
- Valida que el `invite_code` existe
- Valida que el usuario no es ya miembro
- Valida que el grupo no tiene 10 miembros
- Agrega al usuario como miembro
- Retorna `{group_id, name, member_count}`

### Abandonar grupo
**DADO** un miembro de un grupo  
**CUANDO** ejecuta `leaveGroup(group_id)`  
**ENTONCES** el sistema:
- Si es el creador y hay otros miembros: ERROR `CANNOT_LEAVE`
- Si no: remueve al usuario del grupo
- Retorna `{success: true}`

### Listar grupos del usuario
**DADO** un usuario autenticado  
**CUANDO** ejecuta `getUserGroups()`  
**ENTONCES** retorna la lista de grupos donde es miembro:
`[{group_id, name, member_count, is_creator, invite_code}]`

## Validaciones
- **Nombre**: entre 3 y 30 caracteres, cualquier carácter Unicode válido
- **Invite code**: exactamente 6 letras mayúsculas A-Z, único en el sistema
- **Membresía**: máximo 10 miembros por grupo

## Errores
- `GROUP_FULL` — intentar unirse a un grupo con 10 miembros
- `ALREADY_MEMBER` — intentar unirse a un grupo donde ya sos miembro  
- `INVALID_CODE` — invite_code que no existe en el sistema
- `NAME_TOO_SHORT` — nombre menor a 3 caracteres
- `NAME_TOO_LONG` — nombre mayor a 30 caracteres
- `CANNOT_LEAVE` — el creador intenta abandonar el grupo con otros miembros activos

## Fuera de alcance
- Autenticación de usuarios (asumida como resuelta)
- Iniciar temporadas (ver spec-02)
- Eliminar grupos (no permitido)
- Cambiar nombre de grupo (no permitido una vez creado)
- Transferir rol de creador (no permitido)
- Regenerar invite codes (no permitido)

## Casos límite
- C1. Un grupo con solo el creador puede ser abandonado → el grupo queda vacío pero persiste
- C2. Generar invite_code cuando hay colisión → reintentar hasta encontrar uno único
- C3. Usuario intenta unirse con invite_code válido pero grupo fue eliminado → ERROR `INVALID_CODE`

## Ejemplos
- Given usuario con nombre "Los Detectives", When createGroup, Then grupo creado con invite_code tipo "ABCDEF"
- Given invite_code "ABCDEF" válido y grupo no lleno, When joinGroup, Then usuario agregado como miembro
- Given creador en grupo con 3 miembros, When leaveGroup, Then ERROR `CANNOT_LEAVE`
