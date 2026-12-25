# Vision Board 2027

Planejador de vida em um único site: metas em formato de história (com fotos), hábitos diários, semanais e mensais, projetos, rotina, financeiro (pessoal e empresa), leitura, networking, viagens, aprendizado e mural dos sonhos. Funciona no celular como app (PWA) e offline. Sem servidor, sem cadastro: os dados ficam no seu aparelho.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | o app inteiro |
| `manifest.webmanifest` | permite instalar como app |
| `sw.js` | uso offline |
| `favicon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | logo VB |
| `.nojekyll` | faz o GitHub Pages publicar os arquivos como estão |

## Publicar no GitHub Pages (pelo navegador)

1. Em github.com, toque em **+ > New repository**.
2. Nome: `vision-board`. Marque **Public** e **Add a README file**. Toque em **Create repository**.
3. **Descompacte o zip** e, no repositório, toque em **Add file > Upload files**. Envie todos os arquivos (não envie o zip). Toque em **Commit changes**.
4. Vá em **Settings > Pages**. Em **Source** escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e toque em **Save**.
5. Espere 1 a 2 minutos. O endereço aparece no topo da página de Pages: `https://SEU-USUARIO.github.io/vision-board/`.

## Publicar pelo terminal (opcional)

```bash
git init
git add .
git commit -m "Vision Board 2027"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/vision-board.git
git push -u origin main
```

Depois ative o Pages como no passo 4.

## Instalar no celular

- iPhone (Safari): Compartilhar > Adicionar à Tela de Início.
- Android (Chrome): menu ⋮ > Instalar app.

## Cuidados

- Os dados (checks, fotos, finanças) ficam no navegador do aparelho. Use sempre o mesmo lugar, de preferência o ícone da tela inicial.
- Faça backup todo mês: aba **Metas**, no fim da página, botão **Exportar**. Para trocar de celular, use **Importar**.
- Para atualizar o app, envie o novo `index.html` (e `sw.js`) ao repositório e reabra o app depois de 1 minuto.

## Financeiro começa zerado

Na primeira abertura desta versão, o Financeiro é zerado uma única vez (sem saldos iniciais nem lançamentos). Tudo o que você lançar depois fica salvo normalmente.
