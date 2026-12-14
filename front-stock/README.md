# AlphaScreen B3 — Front-end

Aplicação web para consultar rankings fundamentalistas de ações da B3, comparar indicadores e visualizar estratégias de investimento. A interface também oferece cadastro e login, favoritos e contratação do plano Pro.

> **Importante:** os indicadores e filtros são informativos e não constituem recomendação de investimento. Os cálculos, critérios de aprovação e dados de mercado são fornecidos pela API; este front-end os apresenta e permite a navegação entre eles.

## Regras de negócio visíveis na aplicação

- **Planos:** o plano Básico exibe a estratégia de Warren Buffett. As estratégias de Benjamin Graham, Décio Bazin e Joel Greenblatt são apresentadas como recursos Pro.
- **Acesso às estratégias:** quando o usuário não tem acesso Pro, selecionar uma estratégia Pro direciona para `/pro`. Os campos de Graham, Bazin e Greenblatt no Raio-X também são apresentados como exclusivos do Pro.
- **Assinatura:** para iniciar o checkout, é necessário estar autenticado. Após abrir o checkout, a aplicação consulta o perfil periodicamente para identificar a ativação do Pro.
- **Sessão:** login e cadastro salvam o token e os dados básicos do perfil no armazenamento local do navegador. Ao abrir o Radar com token, o perfil é consultado novamente.
- **Rankings:** o Radar inicia na estratégia Buffett e solicita 15 ativos. A quantidade pode ser alterada entre 5 e 500, e os resultados podem ser apresentados em cards ou tabela.
- **Pesquisa e favoritos:** a pesquisa filtra os resultados carregados pelo ticker e também pode consultar um ticker diretamente para abrir seu Raio-X. Favoritos são mantidos localmente e, quando há sessão, sincronizados com a API.
- **Sincronização:** a ação de sincronizar é exibida somente para o e-mail administrativo configurado na interface. Ela solicita a sincronização à API e recarrega o ranking atual.
- **Indicadores agregados:** o Radar calcula, sobre o ranking carregado, as médias de Dividend Yield (DY) e ROE, além da quantidade aprovada na estratégia selecionada. Para Greenblatt, o front-end não recebe um campo de aprovação específico e contabiliza os itens da amostra.

Os textos da página inicial descrevem filosofias e critérios de referência. A aplicação não recalcula esses critérios no navegador: valores como score, preço justo, preço teto, ranking e aprovação vêm da API.

## Telas e navegação

| Rota | Tela | Finalidade |
|---|---|---|
| `/` | Início | Apresenta o produto e as metodologias; direciona ao Radar e aos planos. |
| `/login` | Acesso | Permite entrar ou criar uma conta; aceita `?redirect=...` para retornar à rota solicitada. |
| `/radar` | Radar de Ações | Consulta rankings, pesquisa ativos, gerencia favoritos e abre o Raio-X. |
| `/pro` | Planos | Compara os planos e inicia o checkout Pro. |
| Qualquer outra | Redirecionamento | Retorna à página inicial. |

## Funções principais

### Telas

- `App`: configura as rotas da aplicação.
- `Home`: apresenta o produto e permite explorar os perfis de estratégia.
- `AuthPage`: alterna entre login e cadastro, envia os dados à API e persiste a sessão.
- `Dashboard`: carrega rankings, filtros, favoritos, indicadores agregados e o Raio-X do ativo.
- `ProPricing`: apresenta os planos, inicia o checkout e verifica a ativação do plano.

### Integração com a API (`src/service/Api.ts`)

- `loginUsuario` e `registrarUsuario`: autenticam ou cadastram um usuário.
- `getPerfilAtual`: consulta o perfil associado ao token atual.
- `ativarPlanoPro`: solicita a atualização do plano do usuário.
- `getRanking`: consulta ativos de uma estratégia, com limite opcional (padrão 15).
- `getRaioX`: consulta os indicadores de um ticker.
- `sincronizar`: solicita atualização dos dados de ações; usa Java por padrão.
- `criarCheckoutPro`: cria o checkout e retorna a URL de pagamento.
- `getFavoritos` e `toggleFavorito`: consultam e alternam os ativos favoritos.

As requisições usam `VITE_API_URL` como endereço base. Se a variável não estiver definida, a aplicação usa `http://localhost:8081/api`. O cliente HTTP acrescenta o token salvo à autorização das requisições.

## Modelo de dados apresentado

`StockRanking`, definido em `src/types/Stock.ts`, representa os dados exibidos para cada ação: ticker, empresa, cotação, P/L, P/VP, ROIC, ROE e Dividend Yield. Os dados específicos de estratégia — score/aprovação Buffett, preço justo/margem de Graham, preço teto/aprovação Bazin e posição Greenblatt — são opcionais e somente para os usuarios pro, pois dependem do retorno da API.

## Configuração e execução

Requisitos: Node.js e npm.

1. Instale as dependências:

   ```bash
   npm install
   ```


2. Crie um arquivo `.env` na raiz do front-end e informe a URL da API:

   ```env
   VITE_API_URL=http://localhost:8081/api
   ```

3. Inicie o servidor local:

   ```bash
   npm run dev
   ```

Comandos adicionais:

| Comando | Uso |
|---|---|
| `npm run build` | Verifica os tipos TypeScript e gera a versão de produção. |
| `npm run lint` | Executa o Oxlint. |
| `npm run preview` | Serve localmente a versão de produção gerada. |

## Estrutura relevante

```text
src/
  pages/       Telas e fluxos de navegação
  service/     Cliente HTTP e funções de integração com a API
  types/       Tipos de dados compartilhados
  App.tsx      Rotas da aplicação
  main.tsx     Inicialização do React
```
