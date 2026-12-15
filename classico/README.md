# Modelo Clássico

O título «Serviços» acompanha a vitrine do salão. O HTML usa as classes `salon-*` e os alvos `tpl-…` para a folha de estilo da página publicada.

## Regras do page.css

As regras abaixo valem para o `classico/page.css` da mesma revisão do modelo. O publicador confere essas regras e o SHA-256 antes de servir a folha no CDN, num caminho imutável por revisão.

- A folha recusa `@import`.
- Use endereços explícitos em `url()`, sempre com `https://cdn.braveinnov.com/`. Isso também vale para referências dentro de funções de imagem.
- Funções de imagem podem usar `url()` explícito. O publicador recusa endereços em strings, como em `image-set("…")`, e referências por `src()`. Dentro das funções de imagem, também recusa valores indiretos de `var()`, `env()` e `attr()`.
- Use fontes do sistema ou fontes servidas pelo mesmo CDN. As fontes declaradas com `@font-face` seguem a regra de URLs da folha.
