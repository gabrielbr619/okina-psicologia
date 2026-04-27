# OKINA Psicologia

> Plataforma completa de agendamento e gestão para clínicas de psicologia.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS%204-06B6D4?logo=tailwindcss&logoColor=white)

> ⚠️ Este repositório é um **showcase**. O código-fonte é proprietário e não está disponível publicamente.

---

## Sobre o projeto

### [OKINA](https://okina.vercel.app)

<img width="1838" height="942" alt="image" src="https://github.com/user-attachments/assets/d1cc5b89-96fb-4831-b2bf-5fce445d0eb9" />


OKINA é um sistema web completo para clínicas de psicologia, desenvolvido do zero em um dia. A plataforma permite que pacientes agendem consultas online com qualquer profissional da clínica, enquanto os psicólogos gerenciam suas agendas e o administrador tem visão completa de toda a operação.

O nome é inspirado na máscara *Okina* do teatro Noh japonês — símbolo de sabedoria e experiência.

---

## Funcionalidades

### Para pacientes (público)
- Página inicial com apresentação da clínica e especialidades
- Página de equipe com perfil individual de cada psicólogo
- Agendamento online em 3 etapas: escolha do profissional → data/hora → dados pessoais
- Confirmação automática por e-mail

### Agendamento inteligente
- Calendário dinâmico com disponibilidade em tempo real
- Lógica de slots baseada em templates semanais por profissional
- Suporte a sobrescritas de disponibilidade (feriados, horários especiais, folgas)
- Prevenção de double-booking com constraints no banco de dados

### Portal do psicólogo
- Login com autenticação Supabase
- Visualização da agenda pessoal e próximos atendimentos
- Gerenciamento de disponibilidade semanal e exceções

### Painel administrativo
- Visão geral de todos os psicólogos e agendamentos da clínica
- Gerenciamento completo de perfis de profissionais
- Configuração de disponibilidade por profissional

---

## Arquitetura

```
┌─────────────────────────────────────┐
│     Next.js 16 App Router           │
│  React Server Components + Actions  │
│  Tailwind CSS 4 · react-day-picker  │
└─────────────┬───────────────────────┘
              │ Server Actions
┌─────────────▼───────────────────────┐
│           Supabase                  │
│  PostgreSQL · Auth · Row Level Security │
│  4 tabelas · RLS policies · Indexes │
└─────────────────────────────────────┘
              │
┌─────────────▼───────────────────────┐
│   Resend (e-mail transacional)      │
└─────────────────────────────────────┘
```

### Modelo de dados

| Tabela                   | Função                                      |
|--------------------------|---------------------------------------------|
| `psychologists`          | Perfis dos profissionais                    |
| `availability_templates` | Disponibilidade recorrente por dia da semana|
| `appointments`           | Agendamentos com dados do paciente          |
| `availability_overrides` | Exceções pontuais na agenda                 |

---

## Stack

| Camada       | Tecnologia                                         |
|--------------|----------------------------------------------------|
| Framework    | Next.js 16 (App Router)                            |
| UI           | React 19, TypeScript, Tailwind CSS 4               |
| Backend      | Next.js Server Actions                             |
| Banco        | Supabase (PostgreSQL) com RLS                      |
| Auth         | Supabase Auth                                      |
| E-mail       | Resend                                             |
| Calendário   | react-day-picker                                   |
| Deploy       | Vercel                                             |

---

## Destaque

> Projeto completo (frontend, backend, banco de dados, autenticação, e-mail) desenvolvido e colocado em produção em **1 dia**.

---

## Autor

**Gabriel Lara** — [github.com/gabrielbr619](https://github.com/gabrielbr619)
