# floreo-modelos

Modelos públicos das páginas do Floreo. O services-manager lê cada modelo em `{base-url}/{revisão}/{caminho}`, sempre numa revisão fixada (o SHA de 40 caracteres) e com o sha256 conferido (CMS-26, beta.3).

## Regras

- Só entram modelos de página. Eles já são públicos na página publicada.
- Nada de segredo, credencial, endereço interno ou dado de cliente.
- Toda mudança entra por pull request, com a revisão do CTO e da CPO da Brave Platform. Ninguém escreve direto na `main`.
- Uma revisão já usada por uma página publicada nunca é reescrita. Mudança gera uma revisão nova.
