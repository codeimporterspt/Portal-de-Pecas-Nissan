# Portal de Disponibilidade de Peças Nissan

Site estático (GitHub Pages) para consultar a disponibilidade de stock de peças Nissan por referência.

## Como funciona
- O `index.html` lê diretamente o ficheiro `PARTS.AVAILABILITY.REPORT.POR.xlsx` que está no repositório.
- Coluna A = referência, coluna B = disponibilidade: `000001` → **Sim**, `000000` → **Não**.
- A leitura do Excel é feita no navegador com a biblioteca SheetJS (`vendor/xlsx.full.min.js`, licença Apache-2.0).
- A página verifica de 5 em 5 minutos se foi publicado um Excel novo e atualiza-se sozinha.

## Atualizar os dados
Substitua o `PARTS.AVAILABILITY.REPORT.POR.xlsx` no repositório por uma versão nova, com o mesmo nome:
- no site do GitHub: **Add file → Upload files**, arraste o Excel e clique em **Commit changes**; ou
- com o GitHub Desktop / git: copie o ficheiro para a pasta, faça *commit* e *push*.

O GitHub Pages volta a publicar o site em cerca de 1 minuto.

## Publicar no GitHub Pages (primeira vez)
1. Crie um repositório e envie estes ficheiros (`index.html`, `PARTS.AVAILABILITY.REPORT.POR.xlsx`, `vendor/`, `.nojekyll`, `README.md`).
2. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, pasta `/ (root)` → **Save**.
3. O site fica disponível em `https://<utilizador>.github.io/<repositorio>/`.

## Logótipo
Para mostrar o logótipo, adicione um ficheiro `logo.png` na raiz do repositório. Sem ele aparece o texto "NISSAN".

## Nota
Abrir o `index.html` diretamente da pasta (file://) não funciona, porque o navegador bloqueia a leitura do Excel.
Para testar localmente: `python -m http.server` na pasta e abrir http://localhost:8000.
