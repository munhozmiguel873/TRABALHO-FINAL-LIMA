Sprint 3 — Otimização, Responsividade e Validação

Objetivo
- Finalizar o site com efeitos CSS avançados, menu responsivo, otimização de imagens e validação W3C.

O que eu apliquei já
- Menu responsivo com `nav-toggle`, submenu e comportamento mobile.
- Efeitos CSS: transitions, transform, keyframe fade-in e shimmer, foco acessível e gradientes.
- `favicon.svg` adicionado à raiz e referenciado nas páginas.
- Script de toggle e busca aplicado em todas as páginas HTML.

Próximos passos recomendados (otimização de imagens e `srcset`)
1) Gerar imagens otimizadas (recomendo criar versões: 480w, 768w, 1024w, 1600w e WebP/AVIF)
   - Ferramentas sugeridas:
     - Squoosh (GUI) — manual e simples para testar.
     - Squoosh CLI / cwebp / cavif / imagemagick — scripts automatizados.
     - TinyPNG/TinyJPG — serviço online para compressão adicional.

2) Exemplo de comandos (Windows PowerShell) — instalação prévia necessária
   - cwebp (libwebp):
     - Instale libwebp (https://developers.google.com/speed/webp/download)
     - Converter para WebP (qualidade 80):
       ```powershell
       cwebp -q 80 input.jpg -o output-1024.webp
       ```
   - cavif (libavif):
     - Instale `cavif` (https://github.com/sonos/avif)
     - Converter para AVIF:
       ```powershell
       cavif -q 80 input.jpg -o output-1024.avif
       ```
   - ImageMagick (redimensionar):
       ```powershell
       magick input.jpg -resize 1024x output-1024.jpg
       magick input.jpg -resize 768x output-768.jpg
       ```

3) Como adicionar `srcset`/`sizes` no HTML (após gerar arquivos otimizados)
   - Exemplo (hero image):
     ```html
     <img
       src="images/hero-1024.jpg"
       srcset="images/hero-480.jpg 480w, images/hero-768.jpg 768w, images/hero-1024.jpg 1024w, images/hero-1600.jpg 1600w"
       sizes="(max-width: 900px) 100vw, 50vw"
       alt="Descrição"
       loading="lazy"
     />
     ```
   - Para WebP/AVIF usar `<picture>` para fornecimento preferencial:
     ```html
     <picture>
       <source type="image/avif" srcset="images/hero-480.avif 480w, images/hero-768.avif 768w">
       <source type="image/webp" srcset="images/hero-480.webp 480w, images/hero-768.webp 768w">
       <img src="images/hero-768.jpg" alt="..." loading="lazy" />
     </picture>
     ```

Validação e testes
- HTML: https://validator.w3.org/ — cole a URL (ou suba o arquivo) e corrija erros listados.
- CSS: https://jigsaw.w3.org/css-validator/
- Testes locais:
  - Abra `index.html` e outras páginas em Chrome/Edge/Firefox.
  - Redimensione a janela e teste o menu hamburger, submenu e efeitos hover.
  - Verifique favicon e links.

Acessibilidade & performance rápidas
- Use `:focus` visível (já aplicado) e verifique navegação por teclado (Tab).
- Use Lighthouse no Chrome para checar performance/SEO e obter sugestões (imagemes, cache, compressão).

Como eu posso ajudar agora
- A) Gerar `srcset` nos HTML substituindo URLs (posso inserir exemplos, mas só funcionará corretamente depois que você criar as imagens otimizadas no diretório `images/`).
- B) Gerar scripts PowerShell para processar todas as imagens do projeto (requer ferramentas instaladas localmente).
- C) Rodar validação W3C manualmente (me envie o relatório ou erro) e eu corrijo os problemas.

Observação
- Não modifiquei imagens reais (resize/convert) porque não tenho permissões para instalar/rodar ferramentas externas aqui; o README contém comandos e passos para você executar localmente. Se quiser, eu posso preparar scripts para quando você tiver as ferramentas instaladas.

---
Se preferir que eu: (responda A, B ou C)
- A: Inserir `srcset` de exemplo nas páginas (index + notícias principais).
- B: Criar scripts PowerShell para geração automática (precisa instalar `magick`, `cwebp`/`cavif`).
- C: Rodar validação e corrigir HTML/CSS (você pode colar resultados ou eu indico próximos passos).