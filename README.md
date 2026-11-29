# floreo-modelos

Modelos públicos das páginas do Floreo. O services-manager lê cada modelo em `{base-url}/{revisão}/{caminho}`, sempre numa revisão fixada (o SHA de 40 caracteres) e com o sha256 conferido (CMS-26, beta.3).

## Regras

- Só entram modelos de página. Eles já são públicos na página publicada.
- Em `src` e `href`, use apenas endereços completos com `https://` nos hosts de imagens e estilos da plataforma (`asset-hosts`). Para apontar a um trecho da própria página, use `href="#tpl-…"` com um `id` correspondente no mesmo modelo. Qualquer outro endereço faz o modelo ser recusado.
- Enquanto a lista `asset-hosts` estiver vazia, como hoje, o modelo não pode ter nenhum endereço externo em `src` nem em `href`. Só valem os links `#tpl-…`.
- Todo `id` do modelo começa com `tpl-`, seguido de 1 a 40 letras minúsculas sem acento, números ou hífens, e aparece uma vez só.
- Nada de segredo, credencial, endereço interno ou dado de cliente.
- Toda mudança entra por pull request, com a revisão do CTO e da CPO da Brave Platform. Ninguém escreve direto na `main`.
- Uma revisão já usada por uma página publicada nunca é reescrita. Mudança gera uma revisão nova.
