# Portfólio MX Digital

Página de portfólio da MX Digital — 7 sites no ar: terapias, psicologia, consultoria e os
produtos da própria MX (Gatlo AI e Fisga).

Site estático, sem build. Basta servir a pasta.

```
index.html              página inteira (HTML + CSS + JS inline)
assets/mx-prateada.webp   logo da marca (header); icone-32/180.png = favicons
assets/proj-*.webp      prints desktop dos sites (usados acima de 720px)
assets/mob-*.webp       prints mobile dos sites (usados até 720px)
```

A paleta é a mesma do mxdigital.ia.br e da área de membros: fundo cinza
`#1A1A1D` com pontilhado e azul `#1E50F0`/`#7FA6FF` (o roxo saiu em 12/2026). Se o site principal mudar de
identidade, é aqui que precisa acompanhar.

## Rodar local

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Deploy (Vercel)

Add New → Project → importar o repositório → Framework **Other**, Build e Output
vazios, Root Directory na raiz. O `index.html` está na raiz, então não precisa de
configuração extra.

## Editar os projetos

Toda a lista vive no array `PROJECTS`, no `<script>` no fim do `index.html`.
Os contadores dos filtros e o "01 / 13" dos cards são calculados a partir dela —
não precisa mexer em mais nada ao adicionar ou remover um projeto.

```js
{id:'kauana', name:'Kauana Liesenfeld', cat:'estetica', badge:'Estética',
 desc:'...', url:'https://kauana-liesenfeld.vercel.app'}
```

`cat` precisa ser `estetica`, `terapias` ou `psicologia` (é o que os filtros usam).

## Os prints dos sites

Cada card é um frame com uma barra no topo que mostra o domínio real, o nicho e
a numeração. Dentro dela vai o print do site. São **dois prints por projeto**,
servidos por `<picture>` conforme a largura da tela:

```js
{id:'kauana', ...,
 src:   'assets/proj-kauana.webp',   // desktop, acima de 720px
 srcMob:'assets/mob-kauana.webp'}    // mobile, até 720px
```

O navegador baixa só o que vai usar, então nenhum aparelho carrega os dois.

Se um projeto **não** tiver `src`, o card cai automaticamente no modo mockup:
mesmo frame, mas com as iniciais do cliente em degradê no lugar do print. Serve
pra publicar um projeto novo antes de ter a captura pronta. O `srcMob` é
opcional — sem ele o print desktop é usado em qualquer largura.

### Trocar ou adicionar um print

- **Desktop** (`proj-{id}.webp`): captura do hero em ~2:1, 1600px de largura.
  A proporção é preservada, sem corte.
- **Mobile** (`mob-{id}.webp`): captura do site aberto no celular, ~700px de
  largura. Corte a barra de status do sistema (relógio/bateria) antes de salvar.
  No card ela preenche a largura toda e o excedente é cortado pelo rodapé.

Nos dois casos o que importa é o **topo** do print — logo, headline e botão
principal —, porque é o que sempre aparece.

Vale manter os arquivos leves: os 13 prints desktop dão ~356 KB e os 13 mobile
~596 KB, em webp. Os originais em PNG/JPEG davam 3,2 MB e 1,5 MB.

### Ordem dos cards

É a ordem do array `PROJECTS`, e vale para os dois lugares (carrossel e stack de
scroll) ao mesmo tempo. Para promover um cliente, basta mover a linha dele.

## Meta tags e preview de link

As URLs absolutas do `<head>` apontam para `https://www.portfoliomx.online`,
o domínio próprio do portfólio desde 10/09/2026. O apex `portfoliomx.online`
existe e devolve 308 para o `www`, então o `www` é o endereço canônico e é ele
que vai nas meta tags. Se o endereço mudar de novo, são quatro lugares:
`<link rel="canonical">`, `og:url`, `og:image` e `twitter:image`.

O endereço da Vercel (`projeto-portfolio-blue.vercel.app`) continua no ar e
serve o mesmo site, mas não deve aparecer em meta tag: link compartilhado com
dois endereços diferentes para a mesma página divide o histórico e confunde
quem recebe.

O preview que aparece ao compartilhar no WhatsApp usa `assets/og-portfolio.jpg`
— um card 1200×630 na identidade do site. Para regerar depois de mudar o
texto do hero, é mais simples refazer o card no mesmo tamanho e substituir o
arquivo; as dimensões estão declaradas em `og:image:width/height` e precisam
continuar batendo.
