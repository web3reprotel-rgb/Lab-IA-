---
name: "skill-disparar-emkt"
description: "Use quando o Samuel chamar /skill-disparar-emkt com o nome do cliente e o mês: busca o e-mail marketing no Figma, fatia e monta no RGE Studio com alt e links, e sobe e dispara a campanha no GHL."
---

# /skill-disparar-emkt — Figma → RGE Studio → GHL

Uso: `/skill-disparar-emkt <Nome do Cliente> <Mês>`
Exemplo: `/skill-disparar-emkt D'Biagy Premium Dezembro`

Faz o fluxo completo do e-mail marketing mensal de um hotel cliente da Reprotel: acha a arte no Figma, monta o e-mail fatiado no RGE Studio (com alt e links), cria a headline, exporta o HTML, prepara a campanha no GHL e dispara **depois da confirmação do Samuel**.

## Conectores necessários
- **Figma**: arquivos e dashboards dos clientes, de onde sai o e-mail pronto
- **RGE Studio** (conector "E-mail Marketing"): organização REPROTEL LTDA (customer_id 93186), workspace Reprotel (brand_id 68521). A pasta geral é "reprotel" (project_id 99701); alguns clientes têm pasta própria, procure com `list_projects` pelo nome do cliente.
- **GHL** (conector "GHL (Carteiro)"): uma subconta por hotel, achada com `list_locations` e `query` = nome do cliente.
- **Claude in Chrome**: para a tela Send now do GHL (custom values no remetente e disparo). O Samuel precisa estar logado em app.gohighlevel.com (painel "Reprotel CRM").

Se algum conector não estiver disponível, avise logo no começo qual falta e pare antes de criar qualquer coisa.

## Passo 1 — Achar o e-mail no Figma
1. Procure o arquivo ou dashboard do cliente pelo nome.
2. Dentro dele, ache a página ou frame do e-mail marketing do mês pedido (nomes como "E-mail Marketing Dezembro", "EMKT Dez", etc.).
3. Se houver mais de um candidato ou nenhum, mostre o que encontrou e pergunte. Não adivinhe.
4. Mostre um preview/screenshot do e-mail encontrado.

## Passo 2 — Fatiar
1. Divida o e-mail em fatias horizontais na ordem de leitura: topo/logo, banner principal, blocos de texto/oferta, CTA, blocos secundários, contatos, selo/rodapé.
2. Se o design já tiver frames ou camadas separadas por bloco, use essa divisão. Se for uma imagem única, corte nos limites naturais entre blocos e nunca no meio de um texto.
3. Exporte cada fatia como imagem (PNG, largura do e-mail, sem perda) e obtenha uma URL pública para cada uma.
4. Guarde para cada fatia: ordem, imagem, o que ela mostra (texto legível dela) e se é clicável.

## Passo 3 — Montar no RGE Studio
1. `open_email_editor` na organização e workspace acima, em branco, com `styles: free`.
2. Em um único script `use_email_editor`:
   - `uploadFile` de cada fatia (sourceUrl = URL exportada) → use o `data.url` retornado
   - uma seção de 1 coluna por fatia, `addImage` com src, **alt** e **href**, sem padding e sem width (tamanho natural)
   - mantenha o link "Ver Online" no topo e o rodapé padrão (D'Biagy-style: links das unidades • "Sair da lista" `{{email.unsubscribe_link}}` • "Enviado por Reprotel" com https)
3. **Textos alt**: descritivos e úteis, a partir do conteúdo da fatia (ex.: "Black Friday D'Biagy Premium: 30% OFF em hospedagens até março/2027"). Em fatias de botão, o alt é a chamada ("Reserve agora"). Em contatos, escreva o telefone/e-mail no alt. Nunca deixe alt genérico ("E-mail", "Contato", "imagem").
4. **Links**: use o site do cliente, achado no Figma, nos e-mails anteriores do RGE ou no site oficial:
   - CTA de reserva → motor de reservas do hotel
   - banner e imagens de experiência → página do hotel no site
   - WhatsApp, telefone, e-mail e redes → os do hotel
   - acrescente UTMs no padrão: `utm_medium=mkt&utm_source=Email&utm_campaign=<campanha-do-mes>`
   - copie o motor de reservas e os contatos do último e-mail do mesmo cliente no RGE quando existir
5. **Headline → Name**: crie uma headline curta e atrativa (até ~60 caracteres, com 1 emoji no início), no estilo das campanhas anteriores do cliente. Ela vai no **Name** do e-mail no RGE e depois no Subject line do GHL.
6. **Preheader**: crie um complemento da headline que diga a oferta ou o benefício.
7. `create_email` salvando na pasta do cliente, com o Name = headline. Depois `preview_saved_email`.

## Passo 4 — Revisão
Antes de ir para o GHL, revise e reporte:
- datas válidas e coerentes, ofertas e percentuais iguais em todas as fatias
- erros de digitação visíveis nas artes (aponte, porque a correção é no Figma)
- todos os links abrindo os destinos certos, todas as fatias com alt

## Passo 5 — Exportar e preparar no GHL
1. `export_email_html` do e-mail salvo.
2. Ache a subconta do cliente com `list_locations`.
3. Padrão Reprotel: **Marketing > Emails > Campaigns > duplicar a última campanha > subir o HTML**. Não crie template.
   - `list-email-campaigns` → `duplicate-email-campaign` da última enviada (se já houver um rascunho "(clone)" recente, pergunte se usa esse)
   - `update-email-campaign` com `editorType: html`, `editorContent` = HTML, `subject` = **Name do RGE**, `previewText` = preheader, `name` = `[MÊS]` + headline (ex.: `[DEZEMBRO]🎄 ...`)
4. `validate-email-campaign` (passe o remetente já resolvido a partir de `get-custom-values`) e `estimate-recipients` com `type: all`.

## Passo 6 — Remetente e público (no Chrome)
Abra a campanha → **Send or schedule** → aba **Send now**:
- **Sender name**: clique na etiqueta → pesquise "Nome do Hotel" (Custom Values) → selecione, para ficar `{{ custom_values.nome_do_hotel }}`
- **Sender email**: clique na etiqueta → pesquise "E-mail Principal" (Custom Values) → selecione, para ficar `{{ custom_values.email_principal }}`
- confira com zoom que os dois campos mostram as chaves dos custom values
- **Recipient**: Contacts → marque **All contacts** e anote o número selecionado

(A API do GHL recusa custom values no fromEmail e exige um userId para disparar, por isso esses passos são feitos na interface.)

## Passo 7 — Confirmar e disparar
**Nunca dispare sem o OK explícito do Samuel nesta execução.** Mostre o resumo:
- cliente, subconta e campanha
- headline / Subject line e preheader
- remetente (custom values)
- número de contatos selecionados
- link do preview
- pendências encontradas na revisão

Com o OK, clique em **Send** e confirme na lista de campanhas que o status virou "Processing" ou "Sent". Se o Samuel não estiver disponível para confirmar, deixe tudo pronto em rascunho e avise.

## Passo 8 — Fechamento
Resumo curto: e-mail no RGE (link), campanha no GHL, status, número de contatos e pendências. Ofereça puxar as métricas depois.

## Regras a confirmar com o Samuel (atualizar quando ele definir)
- Como o design marca as fatias no Figma (frames separados ou imagem única)
- Destino de cada tipo de link e o padrão de `utm_campaign`
- Padrão da headline (tag do mês, emoji, tamanho)