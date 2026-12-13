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

## Marcadores do «classico»

Quem preenche escapa texto e atributos e aplica os valores a todas as ocorrências. Cada elemento com `data-brave-slot` começa vazio. `data-brave-if` remove o elemento inteiro quando a condição é falsa. As condições são `booking-open`, `booking-closed` e o nome de um slot opcional, verdadeiro quando há valor. Os destinos e o texto visível dos links são preenchidos na publicação, usando o rótulo do modelo em `aria-label`.

| Marcador | Valor e tratamento |
| --- | --- |
| `business-name` | Nome do salão, obrigatório. Preenche o texto. |
| `business-city` | Cidade e estado, obrigatórios. Preenche o texto. |
| `business-cover` | Imagem opcional de capa. Preenche `src` e o texto alternativo quando a capa for informativa. |
| `business-logo` | Imagem opcional do logotipo. Preenche `src`. O `alt` fica vazio quando o nome ao lado já identifica o salão. |
| `business-about` | Apresentação curta, opcional. Preenche o parágrafo vazio da seção condicional. |
| `business-address` | Endereço físico, opcional. Preenche o texto. |
| `business-directions` | Link opcional de rotas derivado do endereço. Preenche `href` quando há endereço e destino. |
| `business-hours` | Texto do expediente, opcional. Preenche o parágrafo do bloco. |
| `business-whatsapp` | Destino obrigatório da conversa no WhatsApp. Preenche `href` com a mensagem «Olá! Vim pela sua página.». |
| `business-socials` | Lista opcional de `{ network, href }`. Cada rede vira um `li` com um link. Rótulos fixos do modelo: `instagram` é «Instagram», `facebook` é «Facebook», `tiktok` é «TikTok» e `site` é «Site». |
| `business-services` | Lista de até 30 itens `{ id, name, durationMinutes, priceFromCents? }`, na ordem recebida. O `id` é estável, `name` tem de 1 a 80 caracteres, `durationMinutes` é um inteiro de 5 a 600 e `priceFromCents` é um inteiro opcional de 0 a 10.000.000 em BRL. Cada serviço vira um `li` com nome, duração e, quando preenchido, o preço «a partir de». Com a agenda aberta, a lista tem pelo menos um serviço. Acima da duração da agenda, o link diz «Combinar pelo WhatsApp» e usa a mensagem «Olá! Vim pela sua página e quero combinar um horário de {serviço}.». Os demais usam «Ver horários» e apontam para o alvo `tpl-service-N` com o nome escolhido. Um serviço único que pode ser agendado abre a agenda direto. Na agenda fechada, a lista é de consulta e o botão geral «Pedir horário» leva ao formulário. |
| `data-brave-booking` | Ponto de montagem do widget no estado aberto. |
| `data-brave-form` | Ponto de montagem do formulário de `classico/form.json` no estado fechado. |

A página usa classes `salon-*` para a folha de estilo de quem publica. O modelo não declara folha de estilo nem estilos em linha.

## Proposta para a prévia do Pêssego

O verificador atual do SM ainda precisa aceitar estas condições e slots opcionais. A mudança de contrato passa pela revisão do CTO.

| Marcador | Valor e tratamento |
| --- | --- |
| `business-cover-secondary` | Segunda imagem, opcional e dependente da capa principal. Preenche `src` e o texto alternativo quando a imagem for informativa. Sem imagem, o publicador remove o elemento. |
| `business-team` | Lista opcional de `{ name, specialty, bio, portrait }`, na ordem recebida. O publicador escreve um `li` por pessoa, com nome, especialidade e biografia escapados, e um retrato opcional de origem aprovada servido pela própria página. Quando falta retrato, exibe as iniciais do nome. Sem lista, a seção inteira sai. |
