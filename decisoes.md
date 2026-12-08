# Decisões do projeto

## 001 - Clean Architecture pragmática na API

**Data:** 08/12/2026
**Status:** aceita

### Contexto

A v2 do portfólio é refeita do zero, com NestJS e Prisma. A v1 separava rotas,
controllers e services, com os services acessando o Prisma diretamente.

### Motivos

- Segregar responsabilidades.
- Treinar minha capacidade de decidir e modelar uma arquitetura.
- Tornar o código mais testável, reutilizável e fácil de manter.

### Opções consideradas

| Opção | Por que sim ou não |
|---|---|
| Nest padrão (controller, service, Prisma) | Rápido, mas prende as regras ao Prisma. |
| **Clean pragmática** | Isola as regras com um custo aceitável. Escolhida. |
| Clean estrita | Muito código repetitivo para um domínio pequeno. |

### Estrutura

    src/
    ├── modules/
    │   └── projects/
    │       ├── domain/        entidades e regras
    │       ├── application/   casos de uso e contratos de repositório
    │       ├── infra/         implementações (Prisma, armazenamento)
    │       ├── http/          controllers e DTOs
    │       └── projects.module.ts
    └── shared/                Prisma, guard de autenticação, erros

### Regras que vou seguir

1. `domain` não importa nada do Nest, do Prisma ou das outras camadas.
2. `application` importa só `domain`. Única exceção externa: `@Injectable()`.
3. `infra` e `http` dependem de `application` e `domain`, nunca o contrário.
4. Contratos de repositório são classes abstratas, ligadas no módulo.
5. Tipos gerados pelo Prisma não saem de `infra`.
6. Não criar camada ou arquivo vazio só para completar o desenho.

### Consequências

- Mais arquivos e conversões entre o registro do banco e a entidade.
- Casos de uso testáveis com um repositório em memória, sem banco.

### Como saber se está funcionando

- Os testes dos casos de uso rodam sem banco e sem subir o servidor.
- Trocar o provedor de armazenamento de imagens altera só `infra` e o módulo.

## 002 - Autenticação com sessões armazenadas no banco

**Data:** 08/12/2026
**Status:** aceita

### Contexto

Só eu faço login. A v1 usava JWT sem estado, que não podia ser revogado antes de
expirar. O front fica na Vercel e a API no Render, sem domínio próprio.

### Motivos

- Mais seguro: um token comprometido pode ser revogado na hora.
- Mais simples: dispensa refresh token. A renovação é só atualizar a data do
  último acesso.
- Auditoria: posso listar as sessões, ver origem e último acesso, e encerrá-las.

### Opções consideradas

| Opção | Por que sim ou não |
|---|---|
| JWT sem estado (v1) | Sem consulta ao banco, mas sem revogação. |
| JWT curto com refresh token | Permite revogar o refresh, com mais peças para manter. |
| **Sessão no banco** | Revogação imediata e fluxo único. Escolhida. |

### Regras

1. O token tem 32 bytes aleatórios. O banco guarda só o hash SHA-256.
2. O token vai em cookie `HttpOnly; Secure; SameSite=Lax; Path=/`, sem `Domain`,
   e nunca no corpo da resposta.
3. O navegador chama `/api/*` na Vercel, e o Next repassa para a API.
4. A sessão cai após 24 horas sem uso e dura no máximo 7 dias (`expires_at`).
5. `last_active_at` é atualizado no máximo a cada 5 minutos.
6. Sessão com `revoked_at`, vencida ou inativa é recusada. O logout preenche
   `revoked_at`.
7. Um guard global protege tudo. Só rotas com `@Public()` ficam abertas.
8. Rotas de escrita, incluindo o login, validam o cabeçalho `Origin`.
9. O login responde igual para e-mail ou senha errados e limita as tentativas.
10. Cada novo login apaga as sessões vencidas.

### Consequências

- Toda requisição autenticada consulta o banco.
- A tabela de sessões precisa de limpeza (regra 10).
- Preciso testar qual IP a API recebe pelo repasse antes de usá-lo em auditoria
  ou no limite de tentativas.
- Um limite apenas por e-mail permitiria a terceiros bloquear meu login.
