# Sistema de Login

Como funciona o login do Dashboard SEMUSA, como rodar para testar e o que ainda falta. Refere-se às issues #46 e #47 e ao código da branch `cybersecurity`.

## Resumo

O login é feito pelo Supabase Auth, com e-mail e senha. O frontend fala direto com o Supabase para autenticar e guarda a sessão. O backend (NestJS) não faz login: ele só confere o token JWT que o Supabase emitiu e lê dele o papel (role) do usuário.

Não existe cadastro pela tela, e o cadastro público está desligado no Supabase. As contas são criadas por quem administra o projeto, e a role fica presa à conta: quem faz login não escolhe nem consegue mudar a própria role.

## Papéis

| Role | Para quem |
| --- | --- |
| `ADMIN` | TI / administração do sistema |
| `GESTOR` | Secretaria e coordenações |
| `OPERADOR` | Quem alimenta os dados |
| `VISUALIZADOR_UNIDADE` | Coordenação de UBS, só a própria unidade |

Quem não tem role definida entra como `VISUALIZADOR_UNIDADE`.

Por enquanto a role aparece na sidebar e está disponível para o backend, mas nenhuma tela ou rota muda de comportamento por causa dela (ver [Pendências](#pendências)).

## Fluxo

1. O usuário abre o painel. O `AuthContext` pergunta ao Supabase se já existe sessão.
2. Sem sessão, o `App.jsx` mostra a tela de login no lugar do painel.
3. A tela chama `supabase.auth.signInWithPassword`. Se der certo, o Supabase devolve a sessão com o `access_token`.
4. O `AuthContext` atualiza `session`, `user`, `role` e `token`, e o painel aparece.
5. Na sidebar ficam o e-mail, a role e o botão Sair, que chama `supabase.auth.signOut`.
6. Toda chamada à API precisa mandar `Authorization: Bearer <access_token>`. O backend valida a assinatura, o emissor e a validade do token.

## Onde está cada coisa

Frontend (`frontend/src`):

| Arquivo | O que faz |
| --- | --- |
| `services/supabaseClient.js` | Cria o cliente do Supabase a partir das variáveis `VITE_*` |
| `services/api.js` | `apiFetch`, chamada à API do backend já com o token |
| `contexts/AuthContext.jsx` | Guarda a sessão e expõe `useAuth()` com `user`, `session`, `role`, `unidade`, `token`, `loading`, `login`, `logout` e `hasRole` |
| `pages/Login/Login.jsx` e `Login.css` | Tela de login |
| `App.jsx` | Decide entre a tela de login e o painel |
| `components/Sidebar/sidebar.jsx` | Bloco do usuário logado e botão Sair |

Backend (`backend/src/auth`):

| Arquivo | O que faz |
| --- | --- |
| `jwt.strategy.ts` | Valida o token com a chave pública do projeto (JWKS) e monta o usuário da requisição (`userId`, `email`, `role`, `unidade`, `metadata`) |
| `jwt-auth.guard.ts` | Guard global que exige um token válido, exceto em rotas com `@Public()` |
| `roles.decorator.ts` | Lista das roles e `@Roles('ADMIN', 'GESTOR')`, que marca quais roles podem usar a rota |
| `public.decorator.ts` | `@Public()` libera a rota sem login |
| `roles.guard.ts` | Guard global que compara a role do usuário com as exigidas por `@Roles` |
| `current-user.decorator.ts` | `@CurrentUser()` entrega o usuário no handler |
| `auth.controller.ts` | `GET /api/auth/me`, devolve o usuário do token |

Banco: as migrations em `database/migrations/`.

## Banco de dados

A migration cria a tabela `public.perfis`:

| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | uuid | Mesmo id de `auth.users`, apaga em cascata |
| `nome` | text | Vem do `user_metadata.nome` ou da parte do e-mail antes do @ |
| `email` | text | |
| `role` | text | Uma das quatro roles, padrão `VISUALIZADOR_UNIDADE` |
| `unidade_saude` | text | Preenchida à mão pelo administrador, vai para o token |
| `criado_em` | timestamptz | |

A tabela tem RLS ligado, com uma única política: o usuário logado lê somente o próprio perfil.

O trigger `on_auth_user_created` roda a cada usuário novo em `auth.users`. Ele cria a linha em `perfis` e grava a role no `app_metadata` do usuário, que é de onde ela vai parar dentro do JWT. O `app_metadata` não pode ser alterado pelo próprio usuário, por isso a role fica lá e não no `user_metadata`.

A migration `002_enable_rls_all_tables.sql` liga RLS em todas as tabelas do schema `public`, sem criar política de leitura. O efeito é que a chave pública (a que vai no frontend) não lê nem escreve em nenhuma tabela de indicadores, com ou sem login. Só o backend acessa os dados, porque usa a chave secreta, que ignora RLS. Quem decide o que cada role pode ver é o backend.

Tabela nova criada depois dessa migration precisa ter o RLS ligado também (`alter table public.nome enable row level security;`), senão fica aberta para a chave pública.

A migration `003_sync_perfil_to_jwt.sql` faz de `perfis` a fonte da role e da unidade: o trigger `on_perfil_changed` copia as duas para o `app_metadata` sempre que mudam. No backend a unidade chega em `user.unidade` e no frontend em `useAuth().unidade` (`null` para quem não tem unidade).

As quatro migrations já foram aplicadas no projeto do Supabase. Usuários que existiam antes da primeira não ganharam linha em `perfis`.

## Validação do token

O projeto no Supabase assina os tokens com ES256 (chave assimétrica). O backend busca a chave pública em `<SUPABASE_URL>/auth/v1/.well-known/jwks.json`, guarda em cache e confere assinatura, emissor (`<SUPABASE_URL>/auth/v1`), audiência (`authenticated`) e validade. Não há segredo de JWT no `.env`.

O `JwtAuthGuard` é global, então a API inteira responde `401` sem token.

## Variáveis de ambiente

Um único `.env` na raiz do repositório serve aos dois lados (copie do `.env.example`). O backend lê `../.env` e o Vite usa `envDir: '../'`.

| Variável | Usada por | Onde achar no Supabase |
| --- | --- | --- |
| `SUPABASE_URL` | backend | Project Settings > Data API |
| `SUPABASE_KEY` | backend | Project Settings > API Keys (chave secreta) |
| `CORS_ORIGIN` | backend | endereço do frontend em produção; vazio em desenvolvimento |
| `VITE_SUPABASE_URL` | frontend | mesma URL do backend |
| `VITE_SUPABASE_ANON_KEY` | frontend | Project Settings > API Keys (chave pública) |
| `VITE_API_BASE_URL` | frontend | endereço do backend, opcional em desenvolvimento |

A URL pode ser colada com ou sem `/rest/v1` no final.

Tudo que começa com `VITE_` vai para o JavaScript do navegador. Nunca coloque a chave secreta nem o JWT secret numa variável `VITE_`.

## Como rodar e testar

Precisa do `.env` preenchido e de uma conta criada no Supabase.

Backend:

```bash
cd backend
npm install
npm run start:dev
```

Sobe em `http://localhost:3000/api`.

Frontend, em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

Sobe em `http://localhost:5173`. Se a porta estiver ocupada, o Vite avisa no terminal qual usou.

O que conferir:

1. Abrir o endereço do frontend deve mostrar a tela de login, não o painel.
2. Senha errada mostra "E-mail ou senha incorretos".
3. Com a senha certa o painel abre, e a sidebar mostra o e-mail e a role.
4. Recarregar a página mantém o login.
5. Sair volta para a tela de login.

Para testar o backend:

```bash
curl -i http://localhost:3000/api/auth/me
```

Sem token a resposta é `401`. Com token:

```bash
curl -H "Authorization: Bearer SEU_TOKEN" http://localhost:3000/api/auth/me
```

O token é o `access_token` da sessão. No navegador logado, ele fica no Local Storage, na chave que começa com `sb-` e termina com `-auth-token`.

## Criar usuário e definir a role

No painel do Supabase: Authentication > Users > Add user, com e-mail e senha. O trigger cria o perfil como `VISUALIZADOR_UNIDADE`.

Para mudar a role ou a unidade, no SQL Editor:

```sql
update public.perfis
set role = 'GESTOR', unidade_saude = 'UBS Centro'
where email = 'pessoa@exemplo.com';
```

Basta mexer em `perfis`. Um trigger copia a role e a unidade para o `app_metadata` da conta, que é o que vai no token. A pessoa tem que sair e entrar de novo para receber um token com os dados novos.

## Proteger uma rota no backend

Os dois guards são globais (registrados no `AuthModule`). Toda rota nova já nasce exigindo login, sem precisar anotar nada.

Para restringir por role:

```ts
@Roles('ADMIN')
@Post('usuarios')
criar(@CurrentUser() user) {
  // user.userId, user.email, user.role
}
```

Quem está logado mas não tem uma das roles listadas recebe `403`. `@Roles` também pode ir na classe do controller, valendo para todas as rotas dele.

Para liberar uma rota sem login (um health check, por exemplo):

```ts
@Public()
@Get('status')
```

A role vem só do `app_metadata` do token. O `user_metadata` é ignorado, porque o próprio usuário consegue alterá-lo. Token sem role, ou com role desconhecida, vale como `VISUALIZADOR_UNIDADE`.

## Usar no frontend

Chamadas à API passam por `apiFetch`, que já manda o token da sessão:

```js
import { apiFetch } from '../services/api';

const linhas = await apiFetch('/linhas-cuidado');
```

O endereço da API vem de `VITE_API_BASE_URL` (padrão `http://localhost:3000/api`).

Para mostrar ou esconder algo por role:

```jsx
const { hasRole } = useAuth();

{hasRole('ADMIN') && <BotaoGerenciarUsuarios />}
```

Esconder no frontend é só conveniência de interface. Quem barra de verdade é o `@Roles` no backend.

## Auditoria de acessos

Toda requisição à API é registrada na tabela `public.auditoria_acessos` (migration `004_create_auditoria_acessos.sql`), pelo `AuditMiddleware` em `backend/src/audit`.

| Coluna | Conteúdo |
| --- | --- |
| `criado_em` | Data e hora |
| `user_id`, `email`, `role` | Quem chamou; vazios quando a chamada veio sem login válido |
| `metodo`, `rota` | O que foi chamado, sem os parâmetros da URL |
| `status` | Resposta: 200, 401 (sem login), 403 (sem permissão) etc. |
| `ip` | Endereço de origem |

O registro é feito depois da resposta. Se a gravação falhar, a requisição não é afetada e o erro aparece no log do backend.

A tabela tem RLS ligado e nenhuma política: só o backend grava e lê. Para consultar, use o SQL Editor:

```sql
select criado_em, email, role, metodo, rota, status
from public.auditoria_acessos
order by criado_em desc
limit 50;
```

Os logins em si (entrada, saída, senha errada) são registrados pelo próprio Supabase, em Authentication > Logs.

A tabela guarda e-mail e IP, que são dados pessoais. Ainda não há prazo de retenção definido.

## Outras proteções do backend

- Cabeçalhos de segurança com `helmet`.
- Limite de 100 requisições por minuto por IP. Acima disso a API responde `429`.
- CORS: em produção (`NODE_ENV=production`) só os endereços listados em `CORS_ORIGIN`, separados por vírgula, podem chamar a API. Em desenvolvimento, sem a variável, qualquer origem é aceita.
- Erros do banco não são repassados: o cliente recebe só `500 Internal server error`, e o detalhe fica no log do backend.

## Pendências

- As rotas de leitura de indicadores exigem login, mas nenhuma usa `@Roles` ainda: qualquer usuário autenticado lê tudo. As restrições entram junto com as rotas de gestão de usuários e de importação de dados.
- As telas ainda leem dados fixos do próprio frontend. Quando passarem a consumir o backend, usar o `apiFetch`.
- Nenhuma tela esconde ou bloqueia conteúdo por role.
- Não há filtro por unidade para o `VISUALIZADOR_UNIDADE`. A unidade já chega no token, mas os indicadores no banco são municipais, sem coluna de unidade. Depende de a carga de dados passar a vir separada por UBS.
- O RLS bloqueia todo acesso direto ao banco, mas não há política por unidade. Se algum dia o frontend for ler o banco direto, será preciso criar políticas de leitura.
- Não há recuperação de senha pela tela, nem tela de gestão de usuários para o `ADMIN`.
- A auditoria não tem prazo de retenção nem tela de consulta.
