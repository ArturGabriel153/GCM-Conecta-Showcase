![GCM Conecta](preview.jpg)

# GCM Conecta

**O mensageiro da empresa, dentro da empresa.**

Em uso, com mais de 40 máquinas conectadas. [Ver a página](https://arturgabriel153.github.io/GCM-Conecta-Showcase/), [ver o portfólio](https://portifolio-pessoal-puce-chi.vercel.app).

## O problema

A conversa de trabalho acontecia no celular pessoal ou numa ferramenta paga e pesada. Arquivo se perdia, gente que saía da empresa continuava no grupo e nada ficava com a empresa.

## A solução

Um mensageiro próprio com conversas, grupos, departamentos e diretório de pessoas. Instala como aplicativo, avisa com o navegador fechado e guarda tudo no servidor da empresa.

| 119 | 5 → 1 | 40+ |
|:---:|:---:|:---:|
| testes de regra | processos no servidor | máquinas conectadas |

## Telas

Telas do próprio sistema, com dados fictícios.

<img src="imagens/02.jpg" alt="Grupos, conversas diretas e departamentos">

*Grupos, conversas diretas e departamentos*

<img src="imagens/03.jpg" alt="Recursos do dia a dia">

*Recursos do dia a dia*

<img src="imagens/04.jpg" alt="Diretório de pessoas">

*Diretório de pessoas*

<img src="imagens/05.jpg" alt="Instalado no celular">

*Instalado no celular*

<img src="imagens/06.jpg" alt="Tema claro">

*Tema claro*

## O que ele faz

- **Conversas e grupos.** Mensagens diretas, grupos e departamentos com menções.
- **Reações, respostas e mensagens fixadas.** Aquilo que faz a pessoa largar o aplicativo antigo.
- **Busca sem acento.** Procurar "reuniao" encontra "reunião".
- **Aplicativo instalável.** PWA com notificação Web Push no computador e no celular.
- **Acesso com regra.** Uso fora da empresa controlado por rede e por horário.
- **Tema claro e escuro.** Cada pessoa escolhe o seu.

## O caminho

```mermaid
flowchart LR
    e0["Pessoa entra"] --> e1
    e1["Abre a conversa"] --> e2
    e2["Banco confere a permissão"] --> e3
    e3["Mensagem entregue"] --> e4
    e4["Aviso no aparelho"]
```

## Decisões de projeto

### Quem isola é o banco

A segurança por linha do PostgreSQL decide o que cada pessoa lê. Um erro no código da tela não abre a conversa de outra pessoa.

### De cinco processos para um

A fila, o servidor de tempo real, o cache e o banco dedicado saíram do desenho. Menos peças para manter no ar, com o mesmo resultado para quem conversa.

### Testes na regra, não na aparência

As verificações automáticas insistem em quem pode ler, escrever e administrar.

## Tecnologias

Next.js 15, Prisma, PostgreSQL RLS, Web Push, PWA, Docker.

## Sobre este repositório

Aqui está só a página de apresentação, em HTML, CSS e JavaScript puro. Para ver no computador, abra o `index.html`. O código do sistema é privado, e nenhum dado mostrado é real.

Feito por [Artur Gabriel](https://portifolio-pessoal-puce-chi.vercel.app).
