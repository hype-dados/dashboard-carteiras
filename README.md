# Painel Carteiras

Dashboard estático (um único `index.html`) que lê a planilha **ResultadoPorCarteira_Comprador.xlsx** direto no navegador. Nenhum dado é enviado a servidor: a leitura acontece na máquina de quem abre.

## ⚠️ Antes de tudo: segurança

O GitHub Pages é **sempre público**, mesmo saindo de um repositório privado. Por isso:

- **NUNCA** faça commit da planilha (`.xlsx`) neste repositório. Se subir, os dados ficam públicos e permanecem no histórico do Git para sempre.
- O `.gitignore` já bloqueia `*.xlsx` como seguro. Não remova.
- O que fica público é só o `index.html` — que não contém dado nenhum. Cada pessoa carrega a própria planilha ao abrir o link.

## Publicar (só pela web, sem git)

1. Crie um repositório novo no GitHub (pode ser privado). Ex.: `painel-carteiras`.
2. Em **Add file → Upload files**, arraste o `index.html` e o `.gitignore`. **Não** arraste a planilha.
3. Clique em **Commit changes**.
4. Vá em **Settings → Pages**.
5. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
6. Em **Branch**, selecione `main` e pasta `/ (root)`. Clique em **Save**.
7. Aguarde ~1–2 min. O link aparece no topo da página de Pages:
   `https://SEU-USUARIO.github.io/painel-carteiras/`

Esse é o link para distribuir. Quem abrir carrega a planilha e vê os gráficos.

## Atualizar o painel (quando eu mudar o layout)

Substitua o `index.html` (**Add file → Upload files**, mesmo nome, Commit). O Pages republica sozinho.

## Atualizar os dados

Não mexe no repositório. Basta gerar a planilha nova e distribuí-la pelo canal interno de sempre (rede, e-mail, SharePoint). No painel, quem abre usa **Trocar planilha**.

## Alternativa por git (linha de comando)

```bash
git clone https://github.com/SEU-USUARIO/painel-carteiras.git
cd painel-carteiras
# copie o index.html para cá
git add index.html .gitignore README.md
git commit -m "Publica painel"
git push
```
Depois siga os passos 4–7 acima (uma vez só).
