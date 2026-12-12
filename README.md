# Burguer House — landing pública

Página institucional da Burguer House. O sistema operacional (cardápio
digital, PDV, gestão/CRM e precificação) fica no repositório irmão
`card-pio-`; esta landing só apresenta a loja e leva o cliente ao cardápio
oficial. O sistema ainda está **em teste** e o WhatsApp oficial da loja
**não foi definido** — por isso a landing não exibe número de WhatsApp,
horário nem endereço: nada disso deve ser inventado aqui.

## Páginas

- **Oficial:** `burguer-house-landing-v2.html`
  (https://danymalaguttimika-afk.github.io/burger-house/burguer-house-landing-v2.html)
- **Redirecionamentos:** `index.html` e `burguer-house-landing-link.html`
  apontam para a landing oficial.
- **Rollback:** arquivos `*-anterior-*` e `*-familia-zoom-anterior-*` são
  cópias datadas de versões anteriores, não páginas de uso diário. Preserve
  as essenciais.
- **Imagens:** `burguer-house-banner-familia.webp` (hero/OG),
  `burguer-house-logo-landing.webp` (marca) e `favicon.ico`. A foto da seção
  de história vem do repositório `card-pio-`.

## Contrato com o cardápio

Todos os CTAs ("Ver cardápio", "Escolher meu lanche", "Pedir agora") apontam
para o cardápio oficial:

https://danymalaguttimika-afk.github.io/card-pio-/burguer-house-cardapio-dados.html

Se essa URL mudar, atualize a landing e os redirecionamentos dos dois
repositórios juntos, e confira os links de cupom antigos.

## Publicação (GitHub Pages)

1. Trabalhe em branch e revise o diff — a landing é um HTML único, sem build.
2. Confira no celular e no computador: hero, CTAs, leitura, foco de teclado.
3. Faça merge na branch publicada pelo GitHub Pages e aguarde a publicação;
   teste em aba anônima (cache pode segurar a versão antiga).
4. **Rollback:** reverta o commit/merge ou restaure a cópia `*-anterior-*`
   correspondente e republique.

A verificação estática do repositório `card-pio-`
(`tests/verificacao-estatica.py`) também confere esta landing (CTA oficial,
`alt`, meta description/OG, imagem preguiçosa abaixo da dobra e ausência de
número de exemplo) quando os dois repositórios estão lado a lado.

## Acessibilidade e SEO (estado atual)

- `lang="pt-BR"`, título e meta description próprios, Open Graph com imagem
  e URL canônica.
- Imagens com `alt` (logo decorativa ao lado do nome da marca), hero com
  `fetchpriority="high"` e foto abaixo da dobra com `loading="lazy"`.
- Navegação com `aria-label`, seções rotuladas, link "pular para o conteúdo",
  foco visível (`:focus-visible`) e respeito a `prefers-reduced-motion`.
- Zoom liberado (sem `user-scalable=no`) e layout responsivo a partir de
  320 px.

## Por que não há SRI/CSP aqui

A única dependência externa da landing são as fontes do Google Fonts. Não
foi adicionado SRI (`integrity`) porque a folha de estilos das fontes é
gerada dinamicamente (varia conforme o navegador), então não existe um hash
único e estável para fixar — um hash errado quebraria as fontes. Também não
foi adicionada CSP via `<meta>`: a página usa CSS inline, e uma política
útil exigiria `unsafe-inline` ou refatorar os estilos para arquivo externo,
com teste em todos os navegadores-alvo. Se um dia entrarem scripts de
terceiros na landing, reavaliar SRI/CSP como mudança própria e testada —
não adicionar "no escuro". As páginas operacionais têm a mesma pendência,
documentada no README do `card-pio-`.

## Segurança

Repositório **público**: nada de credenciais, tokens, chaves de serviço ou
dados de clientes. A landing não acessa Firebase nem coleta dados; se isso
mudar, a mudança precisa de revisão própria (regras do Firestore, privacidade
e homologação no repositório `card-pio-`).

## Pendências

- [ ] Definir WhatsApp oficial/horário/endereço reais antes de exibir
      qualquer um deles na landing.
- [ ] Confirmar domínio próprio (se houver) e atualizar canonical/OG/CTAs.
- [ ] Reavaliar SRI/CSP se entrarem scripts/estilos externos novos.
