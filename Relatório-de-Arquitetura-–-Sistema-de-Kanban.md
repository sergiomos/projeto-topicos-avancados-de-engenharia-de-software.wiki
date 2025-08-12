# 📄 Relatório de Arquitetura – Sistema de Kanban

## 1. Visão Geral  
O sistema de **Kanban** será desenvolvido com **arquitetura moderna e desacoplada**, explorando **reuso de componentes** para aumentar a produtividade e reduzir custos.  
- **Backend**: NestJS + Prisma  
- **Frontend**: NextJS com Minimal UI  
- **Banco de dados**: PostgreSQL (via Prisma ORM)  

---

## 2. Justificativa da Escolha dos Componentes

### **2.1. NestJS (Backend)**
- **Motivo da escolha**:
  - Estrutura modular e orientada a padrões (DI, decorators, módulos).
  - Escalabilidade e manutenção facilitada.
  - Ampla comunidade e suporte corporativo.
- **Benefícios para reuso**:
  - Permite criar módulos reutilizáveis para autenticação, autorização, serviços de API e integrações externas.

---

### **2.2. Prisma ORM**
- **Motivo da escolha**:
  - Sintaxe clara para modelagem de dados.
  - Geração automática de tipagem TypeScript.
  - Migrações seguras e rastreáveis.
- **Benefícios para reuso**:
  - Permite abstrair operações comuns (CRUD) em repositórios genéricos, reutilizáveis entre entidades.

---

### **2.3. NextJS (Frontend)**
- **Motivo da escolha**:
  - Renderização híbrida (SSR, SSG, ISR) para melhor SEO e performance.
  - Integração natural com APIs REST/GraphQL.
- **Benefícios para reuso**:
  - Componentização com React permite criar blocos reaproveitáveis para colunas, cartões e menus do Kanban.

---

### **2.4. Minimal UI**
- **Motivo da escolha**:
  - Biblioteca de componentes pronta, moderna e leve.
  - Baseada em Material UI, mas com design minimalista.
- **Benefícios para reuso**:
  - Componentes prontos (botões, diálogos, formulários) adaptáveis ao Kanban.

---

## 3. Impacto no Custo e Tempo de Desenvolvimento

| **Fator**                    | **Impacto** |
|------------------------------|-------------|
| Reuso de componentes         | Redução de até 30% no tempo de desenvolvimento. |
| Documentação e exemplos      | Menor curva de aprendizado |
| Estrutura modular (NestJS)   | Facilidade de manutenção |
| ORM tipado (Prisma)          | Menos erros em runtime |
| Minimal UI                   | Reduz tempo de criação de UI de semanas para dias. |

---

## 4. Avaliação dos Componentes  

| **Componente** | **Documentação** | **Frequência de Atualizações** | **Exemplos de Uso** | **Dependências** |
|----------------|------------------|--------------------------------|---------------------|------------------|
| **NestJS**     | Excelente (clara e completa) | Atualizações frequentes (mensais) | Vários exemplos oficiais e da comunidade | Express, TypeScript |
| **Prisma**     | Muito boa (inclui guia interativo) | Alta (semanal/mensal) | Exemplos no repositório oficial | Node.js, TypeScript |
| **NextJS**     | Excelente (guia + exemplos prontos) | Muito alta (constantes releases) | Vasta biblioteca de templates | React, Node.js |
| **Minimal UI** | Boa (focada em exemplos práticos) | Moderada (a cada meses) | Templates prontos no site oficial | Material UI, React |

---

## 5. Documentação dos Componentes
[NestJS](https://docs.nestjs.com)  
[Prisma](https://www.prisma.io/docs)  
[NextJS](https://nextjs.org/docs)  
[Minimal UI](https://minimal-kit-react.vercel.app/)  
