# Mercado Nações: como colocar o site no ar

O site é um único `index.html` com tudo pronto. Ele troca sozinho para o tema de Natal entre 20/11 e 25/12. Para ver as versões quando quiser:

- Natal: `?tema=natal` no fim do endereço
- Normal: `?tema=normal`

Endereço previsto: **https://mercadonacoes.vercel.app**

---

## 1. GitHub (repositório)

1. Entre em github.com com a conta **kaynancarlos**.
2. Clique em **New repository**.
3. Nome: `mercadonacoes`. Deixe **Public** ou **Private** (os dois funcionam na Vercel).
4. Não marque README nem .gitignore (o projeto já tem tudo).
5. Envie os arquivos desta pasta. Pelo VS Code, no terminal da pasta:

```bash
git init
git add .
git commit -m "Site Mercado Nações"
git branch -M main
git remote add origin https://github.com/kaynancarlos/mercadonacoes.git
git push -u origin main
```

## 2. Vercel (hospedagem grátis)

1. Entre em vercel.com com a conta do GitHub.
2. **Add New → Project** e escolha o repositório `mercadonacoes`.
3. **Project Name:** `mercadonacoes`.
4. **Framework Preset:** Other. Não precisa de comando de build.
5. Clique em **Deploy**.

Se a Vercel der um endereço diferente de `mercadonacoes.vercel.app` (por exemplo, `mercadonacoes-xyz.vercel.app`), troque o endereço antigo pelo novo nestes 3 arquivos:
`index.html`, `robots.txt` e `sitemap.xml`. Use o "Localizar e substituir" do VS Code. Depois faça `git push` de novo, e a Vercel atualiza sozinha.

## 3. Google Search Console (fazer o site aparecer no Google)

1. Entre em search.google.com/search-console.
2. **Adicionar propriedade → Prefixo do URL** e cole `https://mercadonacoes.vercel.app/`.
3. Escolha verificar por **Tag HTML**. O Google mostra uma linha assim:
   `<meta name="google-site-verification" content="XXXX">`
4. No `index.html` existe um comentário "Google Search Console: cole aqui". Tire o `<!--` e o `-->` da linha de baixo e cole o código no lugar de `COLE-O-CODIGO-AQUI`. Faça o push e clique em **Verificar**.
5. No menu **Sitemaps**, envie: `sitemap.xml`.
6. Em **Inspeção de URL**, cole o endereço do site e clique em **Solicitar indexação**.

O Google costuma levar de alguns dias a algumas semanas para começar a mostrar o site.

## 4. Perfil da Empresa no Google (antigo Google Meu Negócio)

É o que faz o mercado aparecer no **Google Maps** e no quadro à direita da pesquisa. Crie **um perfil para cada loja**:

| Campo | Loja 1 | Loja 2 |
|---|---|---|
| Nome | Mercado Nações | Mercado Nações Outlet |
| Categoria principal | Supermercado | Supermercado |
| Categorias extras (as mais parecidas da lista do Google) | Padaria, Hortifrúti, Peixaria | Delicatessen, Laticínios |
| Endereço | Rua Islândia, 206, Parque das Nações, Americana, SP | Av. Alfredo Contatto, 1267, Jd. Dona Regina, Santa Bárbara d'Oeste, SP |
| Horário | Seg. a sáb. 7h30 às 20h, dom. 7h30 às 13h | Seg. a sex. 8h às 19h, sáb. 8h às 16h |
| Site | https://mercadonacoes.vercel.app | https://mercadonacoes.vercel.app |

1. Acesse business.google.com e entre com a conta Google **do dono do mercado** (o perfil deve ficar no nome dele).
2. Pesquise o nome. Se o mercado já aparecer, use **Reivindicar**. Se não, clique para criar.
3. Preencha com os dados da tabela. Eles precisam ficar **iguais aos do site**, letra por letra, porque isso ajuda o Google a confiar nos dados.
4. Coloque o **telefone** de cada loja (o site ainda não tem, então me passe os números que eu incluo).
5. Faça a **verificação**. O Google escolhe o método (vídeo da loja, ligação, SMS ou carta). Sem verificar, o perfil não aparece.
6. Depois de verificado:
   - Suba de 10 a 20 fotos reais: fachada, caixa, padaria, hortifrúti, prateleiras e equipe.
   - Escreva a descrição (modelo abaixo).
   - Publique as ofertas da semana como **Postagem** (as mesmas do grupo).
   - Peça avaliações aos clientes e responda todas.

Descrição sugerida, Loja 1:
> Mercado Nações, 36 anos de história no Parque das Nações, em Americana. Mercearia, padaria com pão fresquinho, hortifrúti, frios, laticínios, pizzas e pescados. Entre no nosso grupo do WhatsApp e receba as ofertas da semana.

Descrição sugerida, Loja 2:
> Mercado Nações Outlet, no Jardim Dona Regina, em Santa Bárbara d'Oeste. Variedade em frios, laticínios e pães com preço baixo. Entre no nosso grupo do WhatsApp e receba as ofertas da semana.

## 5. Coloque o link do site em todo lugar

- Na bio dos dois Instagrams (@omercadonacoes e @omercadonacoes2).
- Na descrição dos dois grupos do WhatsApp.
- Num QR code no caixa.

Cada link desses ajuda o Google a entender que o site é oficial.

---

## O que já está pronto no site (SEO)

- Título e descrição com "supermercado em Americana" e "Santa Bárbara d'Oeste".
- Dados estruturados (schema.org) das **duas lojas**, com endereço, horário, mapa e Instagram, mais as perguntas frequentes.
- Imagem de compartilhamento: quando o link é enviado no WhatsApp, aparece um card com a logo e as frutas.
- Favicon, ícone de app e manifest.
- `sitemap.xml` e `robots.txt`.
- Endereço e horário das lojas também no rodapé, em texto.
- Fotos com cache longo e cabeçalhos de segurança (`vercel.json`).

## Fotos

As fotos de frutas, panetone e enfeites são do Unsplash (licença gratuita para uso comercial), com o fundo recortado.
