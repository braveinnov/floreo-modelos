# floreo-modelos

Modelos públicos das páginas do Floreo. O services-manager lê cada modelo em `{base-url}/{revisão}/{caminho}`, sempre numa revisão fixada (o SHA de 40 caracteres) e com o sha256 conferido (CMS-26, beta.3).

## Regras

- Só entram modelos de página. Eles já são públicos na página publicada.
- Em `src` e `href`, use apenas endereços completos com `https://` nos hosts de imagens e estilos da plataforma (`asset-hosts`). Para apontar a um trecho da própria página, use `href="#tpl-…"` com um `id` correspondente no mesmo modelo. Qualquer outro endereço faz o modelo ser recusado.
- Enquanto a lista `asset-hosts` estiver vazia, como hoje, o modelo não pode ter nenhum endereço externo em `src` nem em `href`. Só valem os links `#tpl-…`. Essas regras valem para o HTML do modelo. Na página preenchida pelo BFF, as imagens continuam a seguir `asset-hosts` e os links externos seguem `link-hosts`: `wa.me`, `www.google.com` só em `/maps/`, e os perfis de `www.instagram.com`, `www.tiktok.com` e `www.facebook.com`, conforme as regras de caminho do verificador do SM.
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
| `business-socials` | Lista opcional de `{ network, href }`. Cada rede publicada vira um `li` com um link. Rótulos fixos do modelo: `instagram` é «Instagram», `facebook` é «Facebook» e `tiktok` é «TikTok». O BFF omite `site` até que esse destino tenha uma regra própria. |
| `business-services` | Lista de até 30 itens `{ id, name, durationMinutes, priceFromCents? }`, na ordem recebida. O `id` é estável, `name` tem de 1 a 80 caracteres, `durationMinutes` é um inteiro de 5 a 600 e `priceFromCents` é um inteiro opcional de 0 a 10.000.000 em BRL. Cada serviço vira um `li` com nome, duração e, quando preenchido, o preço «a partir de». Até a G9, a lista pode vir vazia com a agenda aberta. Nesse caso, a vitrine e o título "Serviços" saem e a agenda fica. A regra de pelo menos um serviço está suspensa até a G9. Se nenhum serviço de uma lista preenchida couber na duração da agenda, o publicador publica a página com a agenda fechada, o botão «Pedir horário» e o formulário. Acima da duração da agenda, o link diz «Combinar pelo WhatsApp» e usa a mensagem «Olá! Vim pela sua página e quero combinar um horário de {serviço}.». Os demais usam «Ver horários» e apontam para o alvo `tpl-service-N` com o nome escolhido, conforme a marcação abaixo. Um serviço único que pode ser agendado abre a agenda direto. Na agenda fechada, a lista é de consulta e o botão geral «Pedir horário» leva ao formulário. |
| `data-brave-booking` | Ponto de montagem do widget no estado aberto. |
| `data-brave-form` | Ponto de montagem do formulário de `classico/form.json` no estado fechado. |

### Marcação dos serviços preenchidos

O publicador emite um `li.salon-service` para cada item. Quando o serviço usa «Ver horários», o cartão contém `a.salon-service__action[href="#tpl-service-N"]` com o texto «Ver horários» e um `span.salon-service__arrow` com a seta e `aria-hidden="true"`. Dentro de `.salon-booking__choices`, emite um `<p class="salon-booking__choice" id="tpl-service-N" tabindex="-1">` com o nome escapado para cada serviço com «Ver horários». O link e a escolha usam o mesmo `N`, contado a partir de 1 pela posição na lista inteira, inclusive os serviços longos.

Quando a lista tem um único serviço e ele pode ser agendado, a folha mostra a agenda imediatamente e oculta a ação «Ver horários» e o resumo. Com vários serviços, o alvo selecionado abre a agenda e mostra o nome correspondente no resumo. O cartão que leva ao WhatsApp usa a ação «Combinar pelo WhatsApp» e não emite um alvo para a agenda.

A folha de estilo do modelo é o `classico/page.css` desta mesma revisão. Quem publica a serve do CDN num caminho imutável por revisão e põe na página publicada o `<link>` dela, com a `integrity`; o modelo em si continua sem `<link>`, `<style>` e `style=`. As classes `salon-*` e os alvos `tpl-…` são o contrato entre a marcação do modelo, o que o publicador emite e essa folha.

## Proposta para a segunda imagem do Pêssego

`business-cover-secondary` é o `<img>` vazio e condicional em `.salon-hero__media`, junto da imagem de capa. Não há `src` no modelo. Se o salão não tiver capa principal ou segunda imagem, o publicador remove o elemento.

A proposta é guardar na configuração visual da página um identificador opcional da segunda foto de capa escolhida pelo salão. O publicador resolve esse identificador na biblioteca de imagens aprovada, escreve o `src` e preenche o `alt` quando a imagem transmite informação. O verificador do SM ainda precisa reconhecer o slot e a condição. O campo de origem depende da aprovação deste contrato.
