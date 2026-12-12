# TP BARBEARIA

Aplicação React + Vite no frontend e Express + tRPC no backend.

## Publicar na Vercel

1. Importe o repositório do GitHub na Vercel.
2. Configure **Root Directory** como `.` (raiz do repositório).
3. Build Command: `pnpm run build:static`.
4. Output Directory: `dist/public`.
5. Install Command: deixe o padrão automático da Vercel (o projeto contém `pnpm-lock.yaml`).
6. Faça o deploy.

O arquivo `api/[...path].ts` é a função Node que atende `/api/*`. Não adicione um bloco `functions` com o padrão `api/index.ts`: esse padrão causou o erro `[unused_function]` quando o arquivo não existia.

As rotas `/admin` e `/404` são encaminhadas para o `index.html` para o roteamento do React.

## Variáveis de ambiente

Cadastre na Vercel, em **Settings → Environment Variables**:

- `DATABASE_URL`: conexão MySQL válida. Sem banco, o site pode abrir, mas os agendamentos e dados administrativos não serão persistidos.
- `ADMIN_PASSWORD`: senha forte para entrar em `/admin`.
- `WHATSAPP_NUMBER`: número com código do país e DDD, somente dígitos.

As variáveis opcionais `MANUS_*` só são necessárias se os recursos de autenticação/integração Manus forem usados.

Depois de cadastrar ou alterar variáveis, faça um novo deploy.

## Banco de dados

O projeto usa MySQL. Crie um banco e aplique as migrações existentes em `drizzle/` na ordem numérica (`0000`, depois `0001`) usando seu provedor MySQL. A configuração `drizzle.config.ts` exige `DATABASE_URL`.

## Desenvolvimento local

- `pnpm install`
- `pnpm dev`
- `pnpm check`
- `pnpm test`
- `pnpm run build:static`

O script `build:static` gera o frontend em `dist/public`.
