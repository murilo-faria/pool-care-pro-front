# Pool Care

Projeto de Programação para Web III com API FastAPI e app Flutter para o
controle de produtos de piscina.

## Backend

Dentro de `backend/`, configure o `.env` com `DATABASE_URL` e `SECRET_KEY` e
execute:

```powershell
poetry install
poetry run alembic upgrade head
poetry run uvicorn app.main:app --reload
```

## App Flutter

Com o backend rodando, dentro de `frontend/` execute:

```powershell
flutter pub get
flutter run -d chrome
```

As telas têm nome em `frontend/lib/routes.dart`, e o `main.dart` liga cada
nome à sua tela. As telas internas passam pelo `RotaProtegida`: sem sessão,
mostram o login.

A sessão (`SessaoService`) fica no topo do app em um
`ChangeNotifierProvider`. As telas usam `context.read` e `context.watch`, sem
receber a sessão pelo construtor.

O cadastro chama `POST /usuarios/` pelas mesmas camadas do login e já entra
com a conta nova. Quando a API recusa um e-mail repetido ou campo inválido, a
frase aparece na tela.

O token fica no aparelho com `shared_preferences` (no navegador, o
`localStorage`), isolado no `TokenRepository`. O app o restaura antes de abrir
as telas; se a API ainda o aceita, o F5 mantém a sessão. O Sair apaga o token.

A tela de produtos chama `GET /produtos/` pelas camadas do app (tela,
`ProdutoService`, `ProdutoRepository`), com o token no cabeçalho, e mostra só
os produtos de quem está logado. Ela tem quatro estados: carregando, erro (com
Tentar de novo), lista vazia e a lista.

Tocar em um produto abre o detalhe pela rota `/produto`, com o id nos
`arguments`: o detalhe busca o produto na API (`GET /produtos/{id}`), para
mostrar os dados atualizados.

O app cria, edita e exclui produtos pelas camadas (tela, `ProdutoService`,
`ProdutoRepository`), com o token no cabeçalho: `POST /produtos/`,
`PATCH /produtos/{id}` e `DELETE /produtos/{id}`. Um formulário só serve para
criar e editar, validando nome e preços antes de enviar. A API continua
validando os dados e sua frase de erro aparece na tela. Excluir pede confirmação
e, depois de cada operação, a lista é carregada de novo.

## Checklist das seis funcionalidades mínimas

- [x] Autenticação: login e cadastro; sem sessão, a tela de entrada.
- [x] CRUD: o + cria; o detalhe edita e exclui produtos.
- [x] Relacionamento com o usuário: cada pessoa vê apenas os próprios produtos.
- [x] Validação nas duas pontas: o formulário valida e a API devolve 422/409 com a frase.
- [x] Busca/filtro: o campo de busca consulta a API pelo parâmetro `?nome=`.
- [x] Feedback visual: faixas verdes e vermelhas avisam o resultado das ações.

## Testes

Os testes não precisam da API no ar nem do Chrome. Eles usam um banco separado
para a API e uma tela controlada para o app.

Na pasta `backend/`:

```powershell
poetry run pytest
```

Na pasta `frontend/`:

```powershell
flutter test
```

## Preparação para a nuvem

No Railway, crie um PostgreSQL e uma API a partir deste repositório, com
diretório raiz `backend`. O Dockerfile instala as dependências e aplica as
migrações antes de iniciar a API. Configure `DATABASE_URL` com o endereço do
PostgreSQL começando por `postgresql+psycopg://` e `SECRET_KEY` com uma chave
aleatória. Após criar o app, configure `ENDERECO_DO_APP` com seu endereço
HTTPS, sem barra no final. Essas variáveis são privadas e não vão para o Git.

Na Vercel, importe o repositório, selecione o diretório raiz `frontend` e o
framework Other. Configure `API_URL` com o endereço HTTPS da API, sem barra no
final, e use como comando de build:

```sh
git clone https://github.com/flutter/flutter.git -b stable --depth 1 sdk && sdk/bin/flutter build web --dart-define=API_URL=$API_URL
```

O diretório de saída é `build/web`. Se o endereço da API mudar, atualize a
variável e faça um novo build. O banco local SQLite permanece separado do banco
na nuvem. Acrescente aqui os endereços públicos do app e da API após publicar.

## No ar

- App: https://web3-eight.vercel.app
- API e suas rotas: https://pool-care-pro-front-production.up.railway.app/docs
