# API do Portfólio v2 - decisões e regras

Atualizado em 08/12/2026. Os campos e relações do banco estão em `schema.dbml`.

## Forma de trabalho

O assistente atua como mentor: explica trade-offs, questiona propostas e mostra
trechos de código quando ajudam, sem entregar a implementação inteira por padrão.

## Stack e hospedagem

- Front: Next.js 16, na Vercel.
- API: NestJS 12 e Prisma 7, em Docker no Render.
- Banco: PostgreSQL na Neon.
- Armazenamento de imagens: a definir.

## 001 - Clean Architecture pragmática

**Status:** aceita

**Motivos:** segregar responsabilidades, treinar a capacidade de decidir e
modelar uma arquitetura, e ter código mais testável, reutilizável e fácil de manter.

**Opções:** Nest padrão (prende as regras ao Prisma), Clean estrita (repetitiva
demais para o domínio) e Clean pragmática por módulo (escolhida).

    src/
    ├── modules/<feature>/
    │   ├── domain/        entidades e invariantes
    │   ├── application/   casos de uso e ports
    │   ├── infra/         Prisma, armazenamento, mappers de persistência
    │   └── http/          controllers, DTOs, mappers de resposta
    └── shared/            só o que é transversal

**Regras:**

1. `domain` não importa Nest, Prisma, HTTP nem outras camadas.
2. `application` importa só `domain`. Única exceção externa: `@Injectable()`.
3. Ports são classes abstratas, ligadas à implementação no módulo.
4. Tipos do Prisma não saem de `infra`, e a API nunca os devolve.
5. DTO valida formato; a entidade protege as invariantes.
6. Controllers não têm regra de negócio.
7. Nenhuma camada, Service ou Mapper existe só por convenção.
8. Domínio em `camelCase`, banco em `snake_case`.

**Consequências:** mais arquivos e conversões; casos de uso testáveis sem banco.

## 002 - Sessões armazenadas no banco

**Status:** aceita

**Contexto:** só eu faço login. A v1 usava JWT sem estado, sem revogação.
Front e API ficam em sites diferentes, sem domínio próprio.

**Motivos:** revogação imediata, sem refresh token, e auditoria das sessões.

**Opções:** JWT sem estado, JWT com refresh token e sessão no banco (escolhida).

**Regras:**

1. Token de 32 bytes aleatórios; o banco guarda só o hash SHA-256.
2. Cookie `HttpOnly; Secure; SameSite=Lax; Path=/`, sem `Domain`.
3. O navegador chama `/api/*` na Vercel, e o Next repassa para a API.
4. Expira após 24 horas sem uso e dura no máximo 7 dias.
5. `last_active_at` é atualizado no máximo a cada 5 minutos.
6. Logout preenche `revoked_at`. Há suporte a vários dispositivos.
7. Guard global; só rotas com `@Public()` ficam abertas.
8. Rotas de escrita, incluindo o login, validam o `Origin`.
9. O login responde igual para e-mail ou senha errados e limita tentativas.
10. Cada novo login apaga as sessões vencidas.
11. Senha com bcrypt, atrás de um port `PasswordHasher`.

**Consequências:** consulta ao banco a cada requisição autenticada e limpeza de
sessões. A auditoria usa os dados da própria sessão, então o histórico se perde
quando ela é apagada.

## 003 - Transações e exclusão de arquivos

**Status:** aceita

**Contexto:** o armazenamento externo não participa da transação do banco.

**Decisão:**

- Operações compostas são tudo ou nada, por meio de um port `UnitOfWork`.
- Na exclusão ou troca de imagem, a transação altera o banco e grava a
  `storageKey` em `pending_file_deletions`.
- Depois do commit, a aplicação tenta apagar o arquivo. Se conseguir, remove a
  pendência.
- As pendências restantes são tentadas de novo no próximo login, sem impedir o
  login se falharem.
- Se uma criação com upload falhar, a pendência é gravada **fora** da transação
  desfeita. Se o próprio banco estiver indisponível, a chave vai para o log.
- Apagar um arquivo que já não existe conta como sucesso.

**Opções:** só registrar em log (depende de eu notar) e tabela de pendências
(escolhida: custa mais código, mas não depende de mim).

## 004 - Logs

**Status:** aceita

- `nestjs-pino`, em JSON na saída padrão, com um ID por requisição.
- Registrar logins (sucesso e falha), sessões revogadas, escritas, erros 500 e
  falhas no armazenamento.
- Nunca registrar senha, token, cookie ou hash. Ocultar `cookie`,
  `authorization` e `set-cookie`.
- Casos de uso registram eventos por um port `AppLogger`; `domain` não registra.

## Regras de negócio

| Regra | Descrição | Onde vive |
|---|---|---|
| RN01 | Experiência tem ao menos 1 bullet, e nenhum vazio | domain |
| RN02 | `finishedAt` nulo é experiência atual (pode haver várias); preenchido, é >= `startedAt` | domain |
| RN03 | Posição é única em experiências, projetos e tecnologias; item novo vai para o fim | application + banco |
| RN04 | Projeto tem ao menos 1 imagem e 1 tecnologia; com 2 ou mais imagens, há carrossel | domain (a tela cuida do carrossel) |
| RN05 | Tecnologia vinculada a algum projeto não pode ser excluída | application + banco |
| RN06 | Imagem externa tem só `externalUrl`; enviada tem só `storageKey` | domain |
| RN07 | Imagem não é reutilizada entre projetos ou tecnologias | application + banco |
| RN08 | Excluir ou trocar uma imagem apaga o registro e depois o arquivo (ver 003) | application |
| RN09 | Slug é manual, único, minúsculo e com hífens | domain (formato) + banco (único) |

Não há estados público/privado nem rascunho de projeto.

## Casos de uso

- **Experiências:** criar, atualizar, excluir, `ReorderExperiences`.
- **Projetos:** criar, atualizar, excluir, `ReorderProjects`,
  `CreateProjectWithTechnology`.
- **Tecnologias:** criar, atualizar, excluir, `ReorderTechnologies`.
- **Sessões:** login, logout, listar, revogar uma, revogar todas.
- **Portfólio:** leituras públicas com um modelo de leitura próprio, carregado
  sem N+1.

**Reordenação:** recebe a lista completa de IDs, rejeita repetidos ou
desconhecidos e roda em uma transação. Para não violar a unicidade no meio da
troca, grava primeiro posições temporárias negativas e depois as finais.

**`CreateProjectWithTechnology`:** cria a tecnologia e depois o projeto que a
inclui, reaproveitando as regras de criação de cada um. Tudo ou nada (ver 003).

## Pendências

1. Imagens: registrar antes e anexar depois, ou criar no mesmo fluxo?
2. Provedor de armazenamento.
3. Como revalidar o cache das páginas públicas.
4. Critério do limite de tentativas de login (testar o IP recebido).
