# Furdunço

Festival cultural imersivo conceitual, Projeto 09/14 da LMX Soluções Digitais. A demonstração apresenta quatro cenas narrativas, programação cultural e ferramentas locais para planejar a visita.

## Execução

Requer Node.js 24 e npm.

```bash
npm ci
npm run build
npm test
npm run typecheck
npx playwright install chromium
npm run test:e2e
```

Para servir a compilação localmente, execute `node scripts/serve.mjs` e abra http://127.0.0.1:4321. O modo de desenvolvimento usa `npm run dev`. Em ambientes sem Chromium instalado, a suíte também aceita `SPARTICUZ=1 npm run test:e2e`.

## Arquitetura

Astro gera a página estática. React controla os módulos interativos. GSAP e ScrollTrigger oferecem movimento progressivo, com alternativa estática. A rolagem nativa preserva a navegação por âncoras. A cena de universos culturais fixa temporariamente a composição no desktop e alterna seis universos pela rolagem ou pelos controles. No mobile e em movimento reduzido, a navegação permanece direta. O menu oferece prévias visuais por foco e a galeria inclui filtros, navegação ampliada e gestos. Canvas e Web Audio criam a experiência audiovisual sob controle do visitante.

O catálogo público é servido por um Worker Cloudflare conectado ao D1 `furdunco`. A página mantém uma cópia do catálogo para uso caso a API fique indisponível. A API expõe somente leitura em `/catalog`. O esquema, os dados e o Worker estão em `db/`.

Agenda, favoritos, reservas, inscrições e formulários demonstrativos permanecem no navegador, em IndexedDB com alternativa localStorage. Não há processamento financeiro, emissão de ingressos válidos ou envio de dados pessoais. O visitante pode apagar os dados em Preferências.

## Conteúdo

18 atrações, 36 sessões, 5 espaços, 4 modalidades de ingresso, 3 cupons e 12 perguntas frequentes. Imagens editoriais originais possuem arquivos individuais e variantes responsivas de 800 e 1600 pixels. O manifesto está em `db/assets-manifest.json`. Os seis cartazes são gerados por `node db/posters.mjs`.

## Banco

O esquema está em `db/schema.sql` e a carga inicial em `db/seed.sql`. Para regenerar a carga, execute `node db/seed.mjs > db/seed.sql`. A implantação do Worker exige autorização da conta Cloudflare e vínculo D1. Nenhuma credencial é incluída no código.

## Testes

Vitest verifica dados, referências, conflitos e preços. Playwright verifica descoberta, persistência da agenda, inscrição, idioma, navegação mobile, universos culturais, galeria e movimento reduzido. A suíte inclui verificações de transbordamento entre 320 e 2560 pixels. Os testes de navegador usam a compilação em `dist/`.

## Revisão e evidências

Consulte primeiro a [correção e homologação local](docs/correcao-homologacao.md) e a [rastreabilidade do escopo original](docs/rastreabilidade-original.md). A versão publicada não foi alterada.

Consulte o [escopo consolidado e a matriz das 19 técnicas](docs/escopo-consolidado.md), a [homologação anterior](docs/aderencia-ao-escopo.md) e [o storyboard](docs/storyboard.md). A gravação de navegação está em `docs/evidence/motion-preview.webm`. As auditorias locais de acessibilidade e desempenho podem ser repetidas com os scripts em `scripts/`.

## Limites

Festival, espaços, sessões, disponibilidade e valores são fictícios. Os comprovantes e códigos QR são exclusivamente demonstrativos. A inscrição não concede acesso a um evento real.

Desenvolvido por LMX Soluções Digitais/Segundo Almeida
