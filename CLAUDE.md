# CLAUDE.md — New Habits

App pessoal do Ikaro (artista, @occulted). Português do Brasil em toda a interface e nos textos.

## Arquitetura

- Um arquivo: `index.html` com CSS e JS inline, sem build, sem framework. Mantenha assim, a não ser que o Ikaro peça outra coisa.
- O app também é publicado como artifact no claude.ai. Lá vale uma CSP: scripts só inline ou de cdnjs/jsdelivr/unpkg, imagens só data:/blob:/arquivos do próprio artifact, fetch para outros hosts bloqueado. Não quebre isso.
- Banco: API mínima compatível com o `db` do artifact e com `localDB()`:
  - `db.collection(nome).onSnapshot(cb)` → `cb({docs:[{id, data()}]})`
  - `db.doc('colecao/id').set(obj) | .delete() | .onSnapshot(cb)` → `cb({exists, data()})`
  - Se adicionar operações novas, implemente também em `localDB()`.
- Todo valor vindo do banco é texto: use `esc()` ou `textContent`, nunca HTML cru.

## Modelo de dados

- `items/{id}`: `{title, kind:'daily'|'weekly'|'goal'|'reward', cat:'arte'|'dinheiro'|'corpo'|'extra', pts, icon, horizon?:'mes'|'ano', created}`
- `done/{periodo}__{itemId}`: conclusão. Período = data local `YYYY-MM-DD` (diária), `YYYY-Www` (semanal) ou `once` (meta). `{item, title, pts, cat, kind, date, at}`
- `spent/{id}`: resgate na loja. `{item, title, cost, date, at}`
- `meta/settings`: `{anti, why2, vision, petName, petArt?: [url por fase]}`

Não renomeie chaves nem ids: os dados do Ikaro já estão salvos nesse formato.

## Regras do jogo (não mudar sem pedir)

- Dia vencido = um `done` diário com `cat:'arte'` + um com `cat:'dinheiro'` na mesma data.
- 200 XP por nível. Fases do bichinho nos níveis 1, 3, 6, 10, 15.
- Datas sempre no fuso local (`dk()`), nunca `toISOString()`.

## Estilo

Bem-estar em verde-limão: fundo `#e9efd6`, cards brancos arredondados (raio 22–28px), acento `#d4f25a`, botões pretos em pílula, fonte Plus Jakarta Sans, ícones SVG em traço dentro de círculos pastel (sem emoji). Tema escuro via `light-dark()`. Alvo principal: iPhone, 360–430px de largura, áreas de toque de 44px+.

## Bichinho 3D

- GLBs em `assets/pet/3d/fase{1..5}.glb`, carregados por caminho relativo fora do claude.ai. No artifact, `.glb` não é servido como arquivo: os modelos são assets (`upload_asset`, capability `assets`) e o app usa `/_blob/<id>` da lista `GLB_BLOB` em `index.html`. Trocou um GLB? Suba de novo e atualize o id. Sem Draco: o decoder vem de um host bloqueado pela CSP. Texturas em WebP 1024 via `gltf-transform optimize --compress false --texture-compress webp --texture-size 1024 --simplify false`.
- `<model-viewer>` 4.3.1 (UMD, jsDelivr) só é carregado ao abrir a Evolução.

## Antes de gastar créditos

Qualquer geração no Higgsfield/Meshy (imagem, vídeo, 3D): informar o custo estimado e esperar a confirmação do Ikaro.
