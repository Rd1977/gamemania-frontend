# Game Mania — Front-End (Home + Login)

Projeto para **loja gamer** com foco em *front-end responsivo* usando **HTML + CSS3**, **Bootstrap 5**, **Media Queries**, **jQuery** e **JavaScript**.

## ✅ Entregáveis nesta atividade
- `index.html` (*Home*): menu, banner (carousel), **Destaques**, **Novidades** (com alternância *Grid/Lista* via jQuery), **Galeria** (lightbox), Newsletter e rodapé.
- `login.html` (*Login*): formulário com **validação**, *Lembrar-me*, modal de sucesso e redirecionamento simulado.
- `assets/css/styles.css`: tema escuro gamer + *media queries*.
- `assets/js/app.js`: funcionalidades (toast, carrinho, grid/lista, validação de formulários, back-to-top, lightbox).
- `docs/screenshots/`: **prints** ilustrativos para README/AVA.
- `README.md`: instruções de publicação no GitHub Pages e checklist.

## 🖥️ Prints (desktop)
![Home](docs/screenshots/home_desktop.png)
![Login](docs/screenshots/login_desktop.png)

> Dica: você pode adicionar capturas reais do seu navegador no lugar dos *placeholders* acima.

## 🚀 Como executar localmente
1. Baixe/clone o repositório.
2. Abra `index.html` no navegador. Para a tela de login, abra `login.html`.
3. Para evitar bloqueios de CORS em projetos maiores, use um servidor local (ex.: **VS Code Live Server**).

## 🌐 Publicar no GitHub Pages (para enviar o link no AVA)
1. Crie um repositório no GitHub (ex.: `gamemania-frontend`).  
2. Faça *commit/push* de **todos os arquivos**.
3. Em **Settings → Pages**, selecione **Deploy from a branch** → `main` → `/ (root)`.
4. Após a publicação, acesse: `https://SEU_USUARIO.github.io/gamemania-frontend/`.

## 📱 Responsividade
- **Bootstrap 5** + **media queries** no CSS.
- Ajustes de tipografia e alturas do banner para `≤ 992px` e `≤ 576px`.

## 🧩 Funcionalidades JS/jQuery
- **Toast** de boas-vindas e botão *Avisos*.
- **Grid/Lista** em *Novidades* (render dinâmico jQuery).
- **Carrinho** (badge no botão com incremento).
- **Lightbox** simples usando **Modal**.
- **Back-to-top** com *smooth scroll*.
- **Validações**: Newsletter e Login (regex e tamanho de senha).

## 🧪 Checklist de avaliação (sugestão)
- [ ] HTML semântico (header, nav, sections, footer).
- [ ] CSS organizado + comentários.
- [ ] **Bootstrap** bem aplicado (grid, cards, modal, toast, carousel).
- [ ] **Media queries** funcionando.
- [ ] **jQuery/JS** para interações (formulário, carrossel/alternâncias, etc.).
- [ ] **Acessibilidade**: textos alternativos, labels, contraste.
- [ ] **Publicação** no GitHub Pages e **link compartilhado**.

## 🛠️ Personalização rápida
- Troque cores no `:root` de `assets/css/styles.css` (`--gm-primary`, `--gm-accent`).
- Atualize produtos/novidades no array `produtos` em `assets/js/app.js`.
- Substitua imagens da galeria por suas próprias.

---

Criado em 03/11/2025 para fins educacionais.
