# WEB RM — GVG Romaneios

Sistema profissional de criação e gerenciamento de romaneios da **GVG ESQUADRIAS**.
Projeto independente: repositório próprio e projeto Supabase próprio (organização **WEB RM**),
sem nenhuma ligação com o GLOBAL ECOSISTEMA.

## Funcionalidades

- **Dashboard** com dados reais: total de romaneios, finalizados, rascunhos, itens e M² registrado.
- **Gerador de romaneio**: obra/destino, responsável, data, itens com busca inteligente.
- **Busca inteligente de materiais** (autocomplete): digite parte do nome (ex.: `PERFIL`),
  selecione e as regras de cálculo são preenchidas automaticamente.
  Material que não existe pode ser **cadastrado na hora**, sem sair da tela, e já entra no romaneio.
- **Cálculo automático de M²** por linha: `altura × largura × quantidade`, total geral ao vivo,
  medidas em metros ou centímetros (conversão automática). Materiais sem M² pedem só quantidade/unidade
  e não entram no total de M². **Sem valores financeiros/preços.**
- Editar, duplicar e excluir linhas; limpar com confirmação; salvar **rascunho** ou **finalizar**.
- **Histórico permanente** com número único `RM-0001`, pesquisa por número/obra/material/responsável,
  filtros por período (hoje/semana/mês/personalizado) e situação; visualizar, editar, duplicar,
  imprimir, compartilhar e excluir com confirmação. Itens guardam snapshot (nome/unidade/medidas da época).
- **Impressão A4 / PDF** com modelo profissional GVG (flexível para adaptar ao modelo real da empresa).
- **WhatsApp**: envia o romaneio em texto organizado (compartilhamento nativo ou wa.me).
- **Catálogo** completo de materiais (CRUD, ativar/inativar, imagem, categoria, unidade, usa M²).
- **Administração**: categorias, unidades de medida e usuários/perfis.
- **Autenticação** Supabase (e-mail/senha) + RLS: só usuários autenticados acessam os dados.
- Responsivo (desktop, tablet e celular).

## Arquitetura

| Parte | Tecnologia |
|---|---|
| Frontend | HTML/CSS/JS (single-page, `index.html`) |
| Banco/Auth | Supabase (PostgreSQL + Auth + RLS), projeto novo "WEB RM" |
| Hospedagem | GitHub Pages (repositório `higoragenteia/web-rm`) |

Tabelas: `categorias`, `unidades`, `materiais`, `romaneios` (número sequencial único),
`romaneio_itens` (com snapshot), `perfis`. Schema completo em [`supabase/schema.sql`](supabase/schema.sql),
incluindo RLS e seed do catálogo de esquadrias (marcos, folhas, contramarcos, travessas, montantes,
arremates, perfis de alumínio, trilhos, guarnições, borrachas, escovas, fechaduras, dobradiças,
roldanas, puxadores, vidros, ferragens etc.).

## Instalação / ativação do Supabase

1. No projeto Supabase **WEB RM** (nova conta), abra **SQL Editor** e execute [`supabase/schema.sql`](supabase/schema.sql) inteiro.
2. Em **Settings > API**, copie a **Project URL** e a **anon public key**
   (nunca use a `service_role` no frontend).
3. Preencha `config.js`:
   ```js
   window.WEBRM_CONFIG = {
     SUPABASE_URL: "https://SEU-PROJETO.supabase.co",
     SUPABASE_ANON_KEY: "SUA-ANON-KEY"
   };
   ```
4. Crie o primeiro usuário em **Authentication > Users > Add user** (e-mail/senha).
5. Publique (push) e acesse pelo GitHub Pages.

> Enquanto `config.js` estiver vazio, o app roda em **modo local** (dados salvos no navegador),
> útil para teste imediato. Com a configuração preenchida, passa a usar o Supabase automaticamente.

## Uso rápido

1. **Novo romaneio** → informe obra e responsável.
2. Digite o material, selecione na sugestão, informe quantidade e (se usar M²) altura/largura.
3. **Adicionar ao Romaneio** — repita quantos itens precisar; o M² total atualiza sozinho.
4. **Salvar rascunho** ou **Finalizar**; depois **Imprimir/PDF** ou **Enviar pelo WhatsApp**.

## Testes

```bash
node tests/calculo-m2.test.js
```

Cobre o exemplo oficial (0,16 + 0,17 + 1,00 + 0,48 = **1,81 m²**), material sem M²,
conversão cm→m, exclusão de item e várias peças iguais.
