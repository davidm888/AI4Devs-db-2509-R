# Plan de Ejecución - Actualización del Modelo de Datos LTI

## Objetivo
Actualizar la base de datos con las nuevas entidades que permitan operar el flujo completo de aplicación para diversas posiciones, basándose en el ERD proporcionado.

---

## Fase 1: Análisis y Diseño

### 1.1 Análisis del ERD Actual vs. Modelo Existente
- ✅ **Modelo Actual**: Candidate, Education, WorkExperience, Resume
- 🆕 **Nuevas Entidades a Agregar**:
  - COMPANY
  - EMPLOYEE
  - POSITION
  - INTERVIEW_FLOW
  - INTERVIEW_STEP
  - INTERVIEW_TYPE
  - APPLICATION
  - INTERVIEW

### 1.2 Mapeo de Relaciones del ERD
- COMPANY → EMPLOYEE (1:N)
- COMPANY → POSITION (1:N)
- POSITION → INTERVIEW_FLOW (N:1)
- INTERVIEW_FLOW → INTERVIEW_STEP (1:N)
- INTERVIEW_STEP → INTERVIEW_TYPE (N:1)
- POSITION → APPLICATION (1:N)
- CANDIDATE → APPLICATION (1:N)
- APPLICATION → INTERVIEW (1:N)
- INTERVIEW_STEP → INTERVIEW (1:N)
- EMPLOYEE → INTERVIEW (1:N)

### 1.3 Diseño de Índices (Buenas Prácticas)
**Índices Únicos:**
- `Company.name` (si debe ser único)
- `Employee.email` (único por empresa o global)
- `Position.title` + `company_id` (composite, si aplica)

**Índices para Búsquedas Frecuentes:**
- `Position.status` (para filtrar posiciones activas)
- `Position.is_visible` (para mostrar solo visibles)
- `Application.status` (para filtrar por estado)
- `Application.application_date` (para ordenar por fecha)
- `Interview.interview_date` (para ordenar entrevistas)
- `Position.company_id` (FK index automático)
- `Application.position_id` (FK index automático)
- `Application.candidate_id` (FK index automático)

**Índices Compuestos:**
- `(position_id, status)` en APPLICATION
- `(application_id, interview_date)` en INTERVIEW

### 1.4 Normalización y Mejoras
- ✅ Validar tipos de datos apropiados (String, Text, Numeric, Date, Boolean)
- ✅ Agregar campos `createdAt` y `updatedAt` para auditoría
- ✅ Definir valores por defecto donde aplique
- ✅ Agregar constraints de validación (CHECK constraints)
- ✅ Considerar campos nullable vs. required según lógica de negocio

---

## Fase 2: Conversión del ERD a Schema Prisma

### 2.1 Definición de Tipos y Enums
Crear enums para:
- `PositionStatus`: DRAFT, PUBLISHED, CLOSED, CANCELLED
- `ApplicationStatus`: PENDING, REVIEWING, SHORTLISTED, REJECTED, ACCEPTED
- `InterviewResult`: PENDING, PASSED, FAILED, CANCELLED
- `EmploymentType`: FULL_TIME, PART_TIME, CONTRACT, INTERNSHIP, REMOTE
- `EmployeeRole`: RECRUITER, HIRING_MANAGER, INTERVIEWER, ADMIN

### 2.2 Modelos a Crear/Actualizar

#### Modelo COMPANY
```prisma
model Company {
  id        Int       @id @default(autoincrement())
  name      String    @unique @db.VarChar(255)
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  
  employees Employee[]
  positions Position[]
  
  @@index([name])
}
```

#### Modelo EMPLOYEE
```prisma
model Employee {
  id         Int      @id @default(autoincrement())
  companyId  Int
  name       String   @db.VarChar(255)
  email      String   @db.VarChar(255)
  role       String   @db.VarChar(50) // o usar enum
  isActive   Boolean  @default(true)
  createdAt  DateTime @default(now())
  updatedAt  DateTime @updatedAt
  
  company    Company   @relation(fields: [companyId], references: [id], onDelete: Cascade)
  interviews Interview[]
  
  @@unique([companyId, email])
  @@index([companyId])
  @@index([email])
  @@index([isActive])
}
```

#### Modelo INTERVIEW_TYPE
```prisma
model InterviewType {
  id          Int       @id @default(autoincrement())
  name        String    @unique @db.VarChar(100)
  description String?   @db.Text
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  
  interviewSteps InterviewStep[]
  
  @@index([name])
}
```

#### Modelo INTERVIEW_FLOW
```prisma
model InterviewFlow {
  id          Int       @id @default(autoincrement())
  description String?   @db.VarChar(500)
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  
  positions      Position[]
  interviewSteps InterviewStep[]
}
```

#### Modelo INTERVIEW_STEP
```prisma
model InterviewStep {
  id              Int            @id @default(autoincrement())
  interviewFlowId Int
  interviewTypeId Int
  name            String         @db.VarChar(255)
  orderIndex      Int
  createdAt       DateTime       @default(now())
  updatedAt       DateTime       @updatedAt
  
  interviewFlow   InterviewFlow  @relation(fields: [interviewFlowId], references: [id], onDelete: Cascade)
  interviewType   InterviewType  @relation(fields: [interviewTypeId], references: [id])
  interviews      Interview[]
  
  @@unique([interviewFlowId, orderIndex])
  @@index([interviewFlowId])
  @@index([interviewTypeId])
}
```

#### Modelo POSITION
```prisma
model Position {
  id                  Int          @id @default(autoincrement())
  companyId           Int
  interviewFlowId      Int
  title               String       @db.VarChar(255)
  description         String?      @db.Text
  status              String       @default("DRAFT") @db.VarChar(50) // o enum
  isVisible           Boolean      @default(false)
  location            String?      @db.VarChar(255)
  jobDescription      String?      @db.Text
  requirements        String?      @db.Text
  responsibilities    String?      @db.Text
  salaryMin           Decimal?     @db.Decimal(10, 2)
  salaryMax           Decimal?     @db.Decimal(10, 2)
  employmentType      String?      @db.VarChar(50) // o enum
  benefits            String?      @db.Text
  companyDescription  String?      @db.Text
  applicationDeadline DateTime?
  contactInfo         String?      @db.VarChar(500)
  createdAt           DateTime     @default(now())
  updatedAt           DateTime     @updatedAt
  
  company        Company      @relation(fields: [companyId], references: [id], onDelete: Cascade)
  interviewFlow  InterviewFlow @relation(fields: [interviewFlowId], references: [id])
  applications   Application[]
  
  @@index([companyId])
  @@index([interviewFlowId])
  @@index([status])
  @@index([isVisible])
  @@index([status, isVisible])
}
```

#### Modelo APPLICATION (Actualizar CANDIDATE existente)
```prisma
model Application {
  id             Int       @id @default(autoincrement())
  positionId     Int
  candidateId    Int
  applicationDate DateTime @default(now())
  status         String    @default("PENDING") @db.VarChar(50) // o enum
  notes          String?   @db.Text
  createdAt      DateTime  @default(now())
  updatedAt      DateTime  @updatedAt
  
  position   Position   @relation(fields: [positionId], references: [id], onDelete: Cascade)
  candidate  Candidate  @relation(fields: [candidateId], references: [id], onDelete: Cascade)
  interviews Interview[]
  
  @@unique([positionId, candidateId]) // Un candidato solo puede aplicar una vez por posición
  @@index([positionId])
  @@index([candidateId])
  @@index([status])
  @@index([applicationDate])
  @@index([positionId, status])
}
```

#### Modelo INTERVIEW
```prisma
model Interview {
  id              Int       @id @default(autoincrement())
  applicationId   Int
  interviewStepId Int
  employeeId      Int
  interviewDate   DateTime
  result          String?   @default("PENDING") @db.VarChar(50) // o enum
  score           Int?
  notes           String?   @db.Text
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
  
  application    Application  @relation(fields: [applicationId], references: [id], onDelete: Cascade)
  interviewStep  InterviewStep @relation(fields: [interviewStepId], references: [id])
  employee       Employee     @relation(fields: [employeeId], references: [id])
  
  @@index([applicationId])
  @@index([interviewStepId])
  @@index([employeeId])
  @@index([interviewDate])
  @@index([result])
  @@index([applicationId, interviewDate])
}
```

#### Actualizar Modelo CANDIDATE
```prisma
model Candidate {
  id                Int               @id @default(autoincrement())
  firstName         String            @db.VarChar(100)
  lastName          String            @db.VarChar(100)
  email             String            @unique @db.VarChar(255)
  phone             String?           @db.VarChar(15)
  address           String?           @db.VarChar(100)
  createdAt         DateTime          @default(now())
  updatedAt         DateTime          @updatedAt
  
  educations        Education[]
  workExperiences   WorkExperience[]
  resumes           Resume[]
  applications      Application[]     // NUEVA RELACIÓN
  
  @@index([email])
}
```

---

## Fase 3: Implementación

### 3.1 Actualizar schema.prisma
1. Abrir `backend/prisma/schema.prisma`
2. Agregar los nuevos modelos según el diseño
3. Actualizar el modelo Candidate para incluir la relación con Application
4. Verificar sintaxis con `npx prisma format`

### 3.2 Crear Migración
1. Ejecutar: `npx prisma migrate dev --name add_lti_recruitment_entities`
2. Revisar el SQL generado en `backend/prisma/migrations/`
3. Verificar que la migración sea correcta

### 3.3 Generar Cliente Prisma
1. Ejecutar: `npx prisma generate`
2. Verificar que no haya errores

---

## Fase 4: Verificación y Testing

### 4.1 Verificación con PGAdmin
1. **Conectar a la base de datos:**
   - Host: localhost
   - Port: 5432 (o el definido en .env)
   - User: postgres (o el definido en .env)
   - Password: password (o el definido en .env)
   - Database: mydatabase (o el definido en .env)

2. **Verificar estructura:**
   - ✅ Verificar que todas las tablas existen
   - ✅ Verificar relaciones (Foreign Keys)
   - ✅ Verificar índices creados
   - ✅ Verificar constraints

3. **Probar inserción de datos:**
   ```sql
   -- Insertar una compañía
   INSERT INTO "Company" (name, "createdAt", "updatedAt")
   VALUES ('Tech Corp', NOW(), NOW());
   
   -- Insertar un empleado
   INSERT INTO "Employee" ("companyId", name, email, role, "isActive", "createdAt", "updatedAt")
   VALUES (1, 'John Doe', 'john@techcorp.com', 'RECRUITER', true, NOW(), NOW());
   
   -- Insertar un tipo de entrevista
   INSERT INTO "InterviewType" (name, description, "createdAt", "updatedAt")
   VALUES ('Technical', 'Technical skills assessment', NOW(), NOW());
   
   -- Insertar un flujo de entrevista
   INSERT INTO "InterviewFlow" (description, "createdAt", "updatedAt")
   VALUES ('Standard technical interview flow', NOW(), NOW());
   
   -- Insertar un paso de entrevista
   INSERT INTO "InterviewStep" ("interviewFlowId", "interviewTypeId", name, "orderIndex", "createdAt", "updatedAt")
   VALUES (1, 1, 'Technical Screening', 1, NOW(), NOW());
   
   -- Insertar una posición
   INSERT INTO "Position" ("companyId", "interviewFlowId", title, status, "isVisible", "createdAt", "updatedAt")
   VALUES (1, 1, 'Senior Developer', 'PUBLISHED', true, NOW(), NOW());
   
   -- Insertar un candidato
   INSERT INTO "Candidate" ("firstName", "lastName", email, phone, address, "createdAt", "updatedAt")
   VALUES ('Jane', 'Smith', 'jane.smith@email.com', '123456789', '123 Main St', NOW(), NOW());
   
   -- Insertar una aplicación
   INSERT INTO "Application" ("positionId", "candidateId", "applicationDate", status, "createdAt", "updatedAt")
   VALUES (1, 1, NOW(), 'PENDING', NOW(), NOW());
   
   -- Insertar una entrevista
   INSERT INTO "Interview" ("applicationId", "interviewStepId", "employeeId", "interviewDate", result, "createdAt", "updatedAt")
   VALUES (1, 1, 1, '2024-12-20 10:00:00', 'PENDING', NOW(), NOW());
   ```

4. **Probar consultas:**
   ```sql
   -- Obtener todas las posiciones de una compañía
   SELECT * FROM "Position" WHERE "companyId" = 1;
   
   -- Obtener aplicaciones de un candidato
   SELECT a.*, p.title, p.status 
   FROM "Application" a
   JOIN "Position" p ON a."positionId" = p.id
   WHERE a."candidateId" = 1;
   
   -- Obtener entrevistas de una aplicación
   SELECT i.*, is.name as step_name, e.name as interviewer_name
   FROM "Interview" i
   JOIN "InterviewStep" is ON i."interviewStepId" = is.id
   JOIN "Employee" e ON i."employeeId" = e.id
   WHERE i."applicationId" = 1;
   ```

### 4.2 Verificación con Prisma Studio
1. Ejecutar: `npx prisma studio`
2. Verificar que todas las tablas aparecen
3. Probar crear registros desde la UI
4. Verificar relaciones

---

## Fase 5: Documentación y Entrega

### 5.1 Crear archivo prompts-iniciales.md
Crear `prompts/prompts-iniciales.md` con:
- Prompt inicial usado para la conversión del ERD
- Prompt para diseño de índices
- Prompt para normalización
- Cualquier otro prompt relevante usado

### 5.2 Preparar Pull Request
1. **Crear nueva rama:**
   ```bash
   git checkout -b db-iniciales
   ```

2. **Verificar cambios:**
   ```bash
   git status
   git diff
   ```

3. **Hacer commit:**
   ```bash
   git add backend/prisma/schema.prisma
   git add backend/prisma/migrations/
   git add prompts/prompts-iniciales.md
   git commit -m "feat: Add LTI recruitment entities to database schema"
   ```

4. **Push a remoto:**
   ```bash
   git push origin db-iniciales
   ```

5. **Crear Pull Request** desde la interfaz de GitHub

---

## Checklist Final

- [ ] Schema Prisma actualizado con todas las entidades
- [ ] Migración SQL creada y verificada
- [ ] Índices definidos según buenas prácticas
- [ ] Relaciones (Foreign Keys) correctamente definidas
- [ ] Campos de auditoría (createdAt, updatedAt) agregados
- [ ] Enums definidos donde aplica
- [ ] Verificación con PGAdmin completada
- [ ] Datos de prueba insertados y consultados
- [ ] Archivo `prompts-iniciales.md` creado
- [ ] Rama `db-iniciales` creada
- [ ] Commit realizado
- [ ] Push realizado
- [ ] Pull Request creado

---

## Notas Adicionales

### Consideraciones de Diseño
1. **Cascadas de eliminación:** Definir `onDelete: Cascade` donde tenga sentido (ej: eliminar Company elimina Employees y Positions)
2. **Valores por defecto:** Usar valores sensatos (ej: `isActive = true`, `status = 'PENDING'`)
3. **Tipos de datos:**
   - Usar `Decimal` para salarios (precisión monetaria)
   - Usar `DateTime` para fechas
   - Usar `Text` para campos largos (description, notes)
   - Usar `VarChar` con límites apropiados para campos cortos

### Mejoras Futuras (Opcional)
- Agregar soft deletes (campo `deletedAt`)
- Agregar versionado de posiciones
- Agregar historial de cambios de estado
- Agregar campos de metadata adicionales

---

## Comandos Útiles

```bash
# Formatear schema
npx prisma format

# Crear migración
npx prisma migrate dev --name nombre_migracion

# Aplicar migraciones
npx prisma migrate deploy

# Generar cliente
npx prisma generate

# Abrir Prisma Studio
npx prisma studio

# Resetear base de datos (CUIDADO: elimina todos los datos)
npx prisma migrate reset

# Ver estado de migraciones
npx prisma migrate status
```

