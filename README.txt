Grimório Vivo — pacote do projeto

Conteúdo
- index.html, app.js, style.css: interface e lógica principal.
- manifest.webmanifest, sw.js, ícones e ambient-theme.wav: recursos PWA.
- uploads/: cópia de arquivos adicionais existentes no projeto.

Pré-visualização local
1. Extraia o ZIP.
2. Inicie um servidor HTTP nessa pasta, por exemplo: python3 -m http.server 8080
3. Abra http://localhost:8080 no navegador.

A aplicação usa Firebase para autenticação e dados em tempo real. O ponteiro dos segundos do relógio de Yuki avança a vida somente por ele: a cada minuto real, a idade avança um ano. Com ferimentos registrados, avança dois anos e cura um ferimento por minuto. O ponteiro manual apenas seleciona funções e não altera a idade. A função Rejuvenescer do Fragmentado, na posição 12, reduz 8 anos por uso, sem gastar energia e sem passar dos 26 anos. Para publicar em outro ambiente, configure o Firebase e as regras de acesso correspondentes antes de disponibilizar o app.
