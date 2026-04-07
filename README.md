# TripBoard

Plataforma full stack para planejamento e organização de roteiros de viagem, desenvolvida como projeto de estudo e portfólio.

O objetivo do projeto é permitir que usuários criem boards de viagem, organizem destinos e lugares de interesse, adicionem anotações e compartilhem roteiros de forma pública ou privada.

---

## Preview do projeto

> Em breve: screenshots, link de deploy e GIF de navegação.

---

## Objetivo

Este projeto foi criado para praticar o desenvolvimento de uma aplicação full stack moderna utilizando uma arquitetura profissional, com foco em:

- construção de frontend e backend no mesmo projeto
- autenticação de usuários
- modelagem de banco relacional
- operações CRUD completas
- upload de arquivos
- organização de código escalável
- deploy e boas práticas de repositório

Além do aprendizado técnico, o projeto também foi pensado para compor portfólio profissional.

---

## Stack utilizada

### Frontend e backend
- [Next.js](https://nextjs.org/)
- [TypeScript](https://www.typescriptlang.org/)

### Banco de dados e ORM
- [PostgreSQL](https://www.postgresql.org/)
- [Prisma](https://www.prisma.io/)

### Auth, storage e realtime
- [Supabase](https://supabase.com/)

### Infra e DevOps
- Docker
- GitHub Actions

### Deploy
- Vercel ou Cloudflare

---

## Funcionalidades planejadas

### MVP
- [ ] cadastro e login de usuário
- [ ] logout
- [ ] dashboard do usuário
- [ ] criar board de viagem
- [ ] editar board
- [ ] excluir board
- [ ] listar meus boards
- [ ] adicionar destinos dentro de um board
- [ ] adicionar lugares dentro de um destino
- [ ] definir board como público ou privado
- [ ] página pública para explorar boards
- [ ] busca por título
- [ ] filtro por país
- [ ] upload de imagem de capa

### Próximas evoluções
- [ ] favoritos
- [ ] comentários
- [ ] orçamento total automático
- [ ] mapa com localizações
- [ ] colaboração em tempo real
- [ ] checklist de viagem

---

## Regras principais do sistema

- cada usuário pode gerenciar apenas os próprios boards
- boards privados não devem ser acessíveis publicamente
- cada board pode conter múltiplos destinos
- cada destino pode conter múltiplos lugares
- o sistema deve validar dados obrigatórios antes de persistir
- ao excluir um board, seus destinos e lugares associados também devem ser removidos

---