---
name: "disparo-email-rge-ghl"
description: "Use para subir um e-mail aprovado no RGE Studio para uma campanha no GoHighLevel (GHL) de um hotel da Reprotel e dispará-lo, com revisão e confirmação antes do envio."
---

# Disparo de e-mail RGE Studio → GHL (Reprotel)

Fluxo padrão da Reprotel para levar um e-mail do RGE Studio (Really Good Emails) até o disparo no GoHighLevel. Versão 1, montada a partir do disparo da Black Friday da D'Biagy Premium (27/11/2026). O fluxo vai sendo melhorado aos poucos.

## Conectores usados
- **RGE Studio** (conector "E-mail Marketing"): organização REPROTEL LTDA (customer_id 93186), workspace Reprotel (brand_id 68521). A maioria dos e-mails fica na pasta "reprotel" (project_id 99701); alguns clientes têm pasta própria.
- **GHL** (conector "GHL (Carteiro)"): uma subconta (location) por hotel. Use `list_locations` com o nome do hotel para achar o locationId.
- **Claude in Chrome**: para os passos que a API do GHL não aceita (remetente com custom values e o disparo). O usuário precisa estar logado no GHL (app.gohighlevel.com, painel "Reprotel CRM").

## Entradas
Peça só o que faltar:
1. Qual e-mail no RGE (nome ou parte dele; na dúvida, o mais recente modificado do hotel)
2. Qual hotel / subconta do GHL
3. Público do disparo (todos os contatos, tag, segmento)

## Passo a passo

### 1. Localizar e exportar no RGE
- `list_project_emails` com `search` pelo nome do hotel ou campanha; confirme pela data de modificação.
- `get_email` → pegue o **Name** e o **Preheader**.
- `export_email_html` (sem minify; o RGE não oferece minify).
- `preview_saved_email` para o usuário ver.

### 2. Revisar antes de subir
Aponte para o usuário, sem corrigir por conta própria:
- Datas inválidas ou incoerentes (ex.: 31/11), períodos de compra e hospedagem
- Erros de digitação, compare as versões desktop e mobile (os blocos mobile_hide e desktop_hide costumam divergir)
- Mensagens contraditórias (ex.: "É hoje" × "Últimos dias")
- Links: CTA para o motor de reservas, UTMs presentes e consistentes
- Textos alt genéricos
- Caracteres invisíveis U+2028, que podem ser trocados por espaço
O usuário decide se corrige ou se dispara como está.

### 3. Preparar a campanha no GHL
Padrão da Reprotel: **Marketing > Emails > Campaigns > duplicar a última campanha > subir o HTML.** Não crie template.
- `list-email-campaigns` na subconta. Se já existir um rascunho "(clone)" recente, pergunte se usa esse; senão, `duplicate-email-campaign` da última campanha enviada.
- `update-email-campaign` com `editorType: html` e:

| RGE Studio | GHL |
|---|---|
| **Name** | **Subject line** (`subject`) |
| Preheader | Preview text (`previewText`) |
| HTML exportado | `editorContent` |

- Nome da campanha: padrão `[TAG]` + Name do RGE (ex.: `[BLACK]🔥 Black Friday: ...`).
- `validate-email-campaign` passando o remetente resolvido (veja abaixo) e reporte erros e avisos.

### 4. Remetente (custom values)
No GHL, o remetente sempre usa os custom values da subconta:
- **Sender name:** `{{ custom_values.nome_do_hotel }}`
- **Sender email:** `{{ custom_values.email_principal }}`

A API recusa custom values em `fromEmail` ("must be an email"). Por isso, configure pela interface no Chrome: na tela Send now, clique no ícone de etiqueta do campo → pesquise o custom value ("Nome do Hotel" / "E-mail Principal") → selecione. Ao inserir, o valor substitui o conteúdo do campo. Confira com zoom que os dois campos mostram as chaves.

### 5. Público
- Na tela Send now: Recipient → Contacts → “All contacts”, ou Tags/segmentos, conforme o pedido.
- Antes, rode `estimate-recipients` e informe a contagem (máximo possível; descadastrados e DND são pulados).

### 6. Confirmar e disparar
- **Sempre** peça confirmação explícita antes do envio, mostrando: campanha, subconta, remetente, assunto, número de contatos e erros pendentes. O disparo não pode ser desfeito.
- O disparo pela API (`schedule-campaign`) exige `userId`, e a busca de usuários não retornou resultados. Por enquanto, dispare pela interface: botão **Send** na tela Send now.
- Depois, confirme na lista de campanhas que o status virou "Processing" ou "Sent".

### 7. Fechamento
Resuma: campanha, subconta, remetente, assunto, número de contatos, status e pendências. Ofereça puxar as métricas depois.

## Pendências conhecidas (para melhorar o fluxo)
- Descobrir o userId do GHL para disparar sem a interface
- Confirmar que `{{email.unsubscribe_link}}` e `{{email.view_in_browser_url}}` são resolvidos no envio (o validador não resolve)
- Link da Reprotel no rodapé em `http` (o GHL avisa para usar `https`)