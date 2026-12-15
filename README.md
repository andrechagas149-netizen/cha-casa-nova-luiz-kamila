# Chá de Casa Nova — Luiz & Kamila

Site estático responsivo com lista pública de presentes, reserva atômica via Supabase e painel administrativo.

## Configuração atual
O arquivo `config.js` já contém a URL e a chave pública (publishable) do projeto Supabase. A chave pública é adequada para o navegador desde que as políticas RLS permaneçam ativas. Nunca coloque uma `service_role` key no site.

## Banco de dados esperado
O projeto já possui:
- `public.gifts`: `id`, `name`, `description`, `image_url`, `reserved`, `created_at`.
- `public.reservations`: `id`, `gift_id`, `guest_name`, `created_at`.
- RPC `reserve_gift(p_gift_id uuid, p_guest_name text)`.

A reserva de convidados usa a RPC para impedir que duas pessoas reservem o mesmo presente ao mesmo tempo.

## Publicar
O repositório pode ser conectado ao GitHub Pages, Netlify ou Vercel. Para este site simples, não há etapa de build: a pasta raiz contém `index.html`.

## Observação sobre detalhes do evento
Nesta primeira versão, data, horário e endereço são guardados no navegador do administrador (localStorage), não sincronizados com os convidados. A sincronização global depende da criação de uma tabela de configurações no Supabase e será ativada numa etapa posterior.
