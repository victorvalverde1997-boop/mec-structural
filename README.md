# MEC Structural V1.1 — pré-dimensionamento
Publicação: extraia os arquivos na raiz do repositório GitHub Pages. Mantenha engine.js, manifest, ícones e sw.js junto de index.html. Abra o site HTTPS e atualize a página. No Safari, use Compartilhar > Adicionar à Tela de Início.

Modelo elástico de viga prismática, cargas uniformizadas e carga pontual no meio do vão. Seção idealizada sem raios. Torção Saint-Venant. Esforço axial estimado conservadoramente pela resultante longitudinal total; não representa distribuição real de reações axiais. Guarda-corpo: ação isolada transversal, sem combinação simultânea com ocupação; excentricidade permanente de um lado incluída. Frequências locais desacopladas, sem aceleração ou conforto. Euler e esbeltez são triagem, não verificações normativas de resistência. Coeficientes e cargas iniciais são exemplos editáveis, não valores certificados. Referências ABNT NBR 6120, 8681, 8800, 16239 e AISC DG11 (2016) precisam de conferência de aplicabilidade. Não utilizar para liberar fabricação. Sem análise de ligações, degraus, empenamento ou interação normativa completa.

Validação executada: sintaxe JS e sete verificações analíticas (momento e flecha biapoiada e biengastada, torção com uma e duas restrições, frequências positivas). Não testado em Safari/iPad real nem validado por software independente. Repositório remoto não acessado; base local utilizada. O módulo anterior de degrau individual foi retirado do escopo desta versão.


V1.1.1: revisão visual SVG offline, sem alteração do motor. Figuras esquemáticas; biblioteca mantém os valores indicativos anteriores.
