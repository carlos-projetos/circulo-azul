# Metodologia, testes e revisão — Círculo Azul

## Metodologia

- Jogo educativo em arquivo HTML único (`index.html`), publicado via GitHub Pages a partir da branch `main`.
- Progressão por fases (100 fases anunciadas na tela inicial), com mapa de mundos, diário, área do cuidador e controles de som e tamanho da letra.
- A glicemia exibida é simulada e serve apenas ao jogo/aprendizado; não substitui medição real nem orientação profissional de saúde.
- Uso recomendado com acompanhamento de um adulto/cuidador, sobretudo com crianças.

## Testes realizados (mesa de revisão — 26/12/2026)

| Item | Resultado |
|---|---|
| Upload do `index.html` para o repositório público | OK |
| GitHub Pages habilitado (`main` / raiz) | OK |
| Abertura de https://carlos-projetos.github.io/circulo-azul/ | OK após a publicação inicial do Pages; tela inicial carregou com título, avisos de saúde, botões Jogar/Mapa/Diário/Cuidador e controles de som/letra |
| Leitura em tela estreita | OK na revisão visual; textos e botões principais visíveis |

## Usabilidade

- Botões grandes e nomeados, controles de som e de tamanho da letra na tela inicial.
- Avisos de segurança/saúde visíveis antes de jogar.
- Pontos a acompanhar em testes com usuários reais: tempo de carregamento (arquivo grande), leitura em aparelhos antigos e clareza das instruções para crianças.

## Confiabilidade e limites

- Sem servidor próprio: a disponibilidade depende do GitHub Pages e da conexão do usuário.
- Arquivo único grande pode demorar em conexões lentas; recomenda-se testar em rede móvel.
- Conteúdo educativo, sem garantia clínica; decisões de saúde devem seguir profissionais habilitados.
- Não inserir dados pessoais ou de saúde reais em registros do jogo.

## Correções feitas nesta revisão

- Código publicado no repositório (antes havia só o README).
- GitHub Pages habilitado e testado.
- README atualizado com código, demonstração, metodologia, autoria e limites.
- Esta documentação de metodologia/testes criada.

## Pendências sugeridas

- Teste com usuários reais (crianças e cuidadores) e registro de dificuldades.
- Revisão de acessibilidade (contraste, foco por teclado, leitores de tela).
- Avaliar redução/otimização do tamanho do arquivo.
