Grimório Vivo — pacote do projeto

Conteúdo
- index.html, app.js, style.css: interface e lógica principal.
- manifest.webmanifest, sw.js, ícones e ambient-theme.wav: recursos PWA.
- uploads/: cópia de arquivos adicionais existentes no projeto.

Pré-visualização local
1. Extraia o ZIP.
2. Inicie um servidor HTTP nessa pasta, por exemplo: python3 -m http.server 8080
3. Abra http://localhost:8080 no navegador.

A aplicação usa Firebase para autenticação e dados em tempo real. Para publicar em outro ambiente, configure o Firebase e as regras de acesso correspondentes antes de disponibilizar o app.
