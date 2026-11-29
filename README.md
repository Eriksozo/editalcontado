# Edital Contado — página de vendas

Site estático. Sem build, sem dependência. O Cloudflare Pages serve a pasta como está.

## Conectar no Cloudflare Pages

1. Cloudflare → Workers & Pages → Create → Pages → Connect to Git
2. Escolher este repositório, branch `main`
3. Framework preset: **None**
4. Build command: **deixar vazio**
5. Build output directory: **`/`** (a raiz)
6. Save and Deploy

O `_headers` já está configurado: as imagens em `/img/` vão com cache de um ano, o HTML sem cache.

## Estrutura

```
index.html   a página inteira, CSS e JS embutidos
img/         26 imagens, tiradas direto dos PDFs do produto
             cap-*.webp   as 16 capas
             p01..p10     as páginas da vitrine
_headers     cache e cabeçalhos de segurança do Cloudflare
robots.txt   bloqueia buscadores enquanto a página não está pronta
```

## Pendências antes de publicar

Em ordem de quanto custa deixar como está.

1. **Bloco "Quem fez essa contagem"** está com `[NOME COMPLETO]`, `[N]` e `[E-MAIL REAL]` na tela.
   É o bloco de maior impacto da página e hoje mostra colchete para quem lê.
2. **Rodapé sem identificação do fornecedor**: razão social, CNPJ, endereço e canal de atendimento.
   Exigência do Decreto 7.962/2013, art. 2º. Também pesa em reprovação de anúncio no Meta.
3. **Pixel da Meta e API de Conversões**, antes de `</head>`.
4. **Termos de Uso, Política de Privacidade e Política de Reembolso**: criar e linkar no rodapé.
5. **URL do checkout**: resta um lugar só, o `href="#checkout"` do botão dentro da caixa de preço.
   Todos os outros botões levam para `#preco`.
6. **Garantia**: a página promete 7 dias por lei e 30 dias por conta da casa, em quatro lugares
   (pilha da oferta, bloco de garantia, letra miúda do fecho e P.S.). Decisão pendente.
7. **Tirar o `noindex`**: a linha no `<head>` e o `robots.txt`.

## Números conferidos no material

Para não divergir de novo entre página e PDF:

| o que | valor |
|---|---|
| arquivos | 16 |
| páginas, total | 348 |
| matérias mais o guia de abertura | 233 páginas |
| matérias com Mapa de Incidência | 6 de 8 (Atualidades e Legislação não têm) |
| assertivas do Caderno de Pegadinhas | 134 |
| itens do Banco de Questões | 112 |
| preço | R$ 47, pagamento único |
