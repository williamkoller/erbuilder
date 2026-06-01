# ERBuilder

## O ERBuilder é uma ferramenta profissional de modelagem de banco de dados 100% web, construída com React 19 + TypeScript e React Flow.

### Canvas interativo

- Drag-and-drop de tabelas no canvas com grid de pontos
- Pan e zoom com mouse wheel ou gestos de touch
- MiniMap no canto inferior direito para navegação rápida
- Seleção múltipla com Shift + drag

### Tabelas e Colunas

- Criar tabelas via botão "New Table" ou atalho Ctrl+N
- Adicionar colunas com tipos de dados específicos por banco
- Constraints visuais: PK (chave dourada), FK (link verde), NN (ponto), UQ (estrela), AI (seta)
- Editar nome da tabela com double-click
- Propriedades no sidebar direito: nome, schema, comentário, cor

### Relacionamentos

- Ferramenta de relacionamento (atalho R): clique na tabela origem → clique na tabela destino
- Tipos: 1:1 e 1:N com marcadores de cardinalidade (crow's foot)
- Configurar ON DELETE e ON UPDATE (CASCADE, SET NULL, RESTRICT)

### Bancos de Dados Suportados

| Banco      | Atalho                            |
| ---------- | --------------------------------- |
| PostgreSQL | SERIAL, JSONB, UUID, TEXT         |
| MySQL      | AUTO\_INCREMENT, JSON, ENGINE     |
| Oracle     | NUMBER, VARCHAR2, comentários     |
| SQL Server | IDENTITY(1,1), NVARCHAR, XML      |
| SQLite     | INTEGER PRIMARY KEY AUTOINCREMENT |

### Geração de SQL

- Botão "Generate SQL" (atalho Ctrl+G) gera o DDL completo
- Two-phase approach: CREATE TABLE → ALTER TABLE ADD FOREIGN KEY
- Editor Monaco com syntax highlighting e tema escuro customizado
- Modo Diff/Compare para ver mudanças entre versões
- Copy e Download do SQL gerado

### Mais Funcionalidades

- 4 Templates prontos: User Management, E-Commerce, Blog, Library
- Auto-layout com dagre para organizar tabelas automaticamente
- Undo/Redo com padrão Command (50 níveis)
- Exportar/Importar diagramas em JSON
- Exportar imagem PNG do canvas
- Atalhos de teclado completos (? para ver todos)
- Persistência no localStorage (auto-save a cada 3s)

### Stack Tecnológico

- React 19 + TypeScript + Vite
- @xyflow/react (React Flow v12) — canvas de diagramação
- Zustand + Immer — gerenciamento de estado
- Monaco Editor — editor de SQL com syntax highlighting
- dagre — algoritmo de auto-layout
- Tailwind CSS v3 + shadcn/ui — estilização
- Geist — tipografia moderna