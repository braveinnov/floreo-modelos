# Modelo Clássico

A seção «Serviços» mostra a lista de serviços do salão, que o publicador preenche. Com a agenda aberta, todo serviço leva a ela com «Ver horários», qualquer que seja a duração. As classes `salon-*` e os alvos `tpl-…` ligam o HTML do modelo à folha de estilo da página publicada.

## Regras do page.css

As regras abaixo valem para o `classico/page.css` da mesma revisão do modelo. Antes de servir a folha pelo CDN, num caminho imutável por revisão, o publicador confere essas regras e o SHA-256. Elas são só da folha. No HTML do modelo, `src` e `href` seguem a regra de `asset-hosts` do README da raiz. Na página preenchida pelo BFF, o `src` segue a `asset-hosts` e o `href` segue a `link-hosts`, com as regras de caminho por host do verificador do SM.

- Não use `@import`: o publicador recusa a folha que o tenha.
- Em `url()`, use o endereço completo, sempre começando por `https://cdn.braveinnov.com/`. Isso vale também dentro das funções de imagem, como `image-set()`.
- Dentro das funções de imagem, o publicador recusa o endereço entre aspas, sem `url()`, como em `image-set("…")`, a função `src()` e os valores vindos de `var()`, `env()` e `attr()`.
- Use fontes do sistema ou fontes servidas pelo mesmo CDN. A fonte declarada com `@font-face` segue a mesma regra de `url()`.
