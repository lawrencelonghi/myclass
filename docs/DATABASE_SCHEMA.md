# Mero rascunho do Banco de Dados


## Entidades

### Professor
```prisma
model Professor {
  id        String   @id @default(uuid())
  nome      String
  email     String   @unique
  senha     String
  telefone  String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  alunos    Aluno[]
  aulas     Aula[]
}
```

### Aluno
```prisma
model Aluno {
  id           String      @id @default(uuid())
  nome         String
  tipoAula     TipoAula    // PRESENCIAL | ONLINE
  telefone     String
  email        String?
  
  // Responsável (opcional)
  nomeResponsavel     String?
  telefoneResponsavel String?
  emailResponsavel    String?
  
  // Endereço (se presencial)
  rua          String?
  numero       String?
  complemento  String?
  cidade       String?
  
  duracaoAula  Int         // em minutos
  
  professorId  String
  professor    Professor   @relation(fields: [professorId], references: [id], onDelete: Cascade)
  
  aulas        Aula[]
  
  createdAt    DateTime    @default(now())
  updatedAt    DateTime    @updatedAt
}

enum TipoAula {
  PRESENCIAL
  ONLINE
}
```

### Aula
```prisma
model Aula {
  id              String      @id @default(uuid())
  data            DateTime
  resumo          String      @db.Text
  tarefaSemana    String      @db.Text
  status          StatusAula  @default(REALIZADA)
  mensagemEnviada Boolean     @default(false)
  
  alunoId         String
  aluno           Aluno       @relation(fields: [alunoId], references: [id], onDelete: Cascade)
  
  professorId     String
  professor       Professor   @relation(fields: [professorId], references: [id], onDelete: Cascade)
  
  createdAt       DateTime    @default(now())
  updatedAt       DateTime    @updatedAt
}

enum StatusAula {
  AGENDADA
  REALIZADA
  CANCELADA
}
```