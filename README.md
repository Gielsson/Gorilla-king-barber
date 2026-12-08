# 🦍 Gorilla King Barber Club

[![Status](https://img.shields.io/badge/status-ativo-2ea44f)](#)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](#)
[![License](https://img.shields.io/badge/license-MIT-blue)](#)

> **Estilo de rei não se improvisa.**  
> Site institucional de uma barbearia premium em Fortaleza, CE — feito para marcar presença online com a mesma força que marca presença na cadeira.

---

## ✨ Sobre

A **Gorilla King Barber Club** não é uma barbearia comum. A identidade visual aposta na força do gorila como símbolo de confiança, estilo e cuidado com a aparência. O site traduz essa personalidade em uma experiência digital direta, impactante e fácil de navegar — pensada para quem quer marcar um corte, conferir os serviços ou simplesmente conhecer a casa.

Este repositório contém o site completo: uma única página autossuficiente, sem build, sem dependências, pronta para abrir em qualquer navegador.

---

## 🎯 Funcionalidades

- **Hero com contadores animados** — cortes entregues, nota dos clientes e barbeiros na casa, disparados ao entrar na tela
- **Catálogo de serviços** — Social, Degradê, Barba, Sobrancelha, Pigmento, Infantil, Reflexo + corte, Luzes + corte e Nevou + corte
- **Galeria de trabalho** com cortes realizados
- **Horários e informações da casa**
- **Agendamento direto** via chat da InBarber e botão de WhatsApp
- **Menu fixo** com scroll suave entre seções
- **Efeito tilt** (inclinável) nos cards de serviço ao passar o mouse
- **Animações de revelação** ao scroll (Intersection Observer)
- **Design 100% responsivo** — celular, tablet e desktop
- **Links diretos** para WhatsApp e Instagram da casa

---

## 🛠️ Tecnologias

Tudo em um único arquivo `index.html`, autossuficiente:

| Camada | Tecnologia |
|---|---|
| Estrutura | HTML5 semântico |
| Estilo | CSS3 inline — variáveis, grid, flexbox, animações com `@keyframes` |
| Comportamento | JavaScript vanilla (sem frameworks) |
| Tipografia | Google Fonts — Anton, Inter e JetBrains Mono |
| Imagens/ícones | Data URIs (base64) embutidos — zero dependências externas |

---

## 🚀 Como rodar

Não há instalação, não há build. Basta abrir o arquivo no navegador:

```bash
# macOS / Linux
open index.html

# Windows
start index.html
```

Ou arraste o arquivo `index.html` para qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

Se preferir servir via HTTP local (útil para testar links e caminhos):

```bash
python -m http.server 8000
# depois acesse http://localhost:8000
```

---

## 📁 Estrutura do projeto

```text
gorilla-king-barber/
└── index.html    # Página única com HTML, CSS e JavaScript embutidos
```

---

## 🎨 Personalização

Quer adaptar para outra barbearia ou outro estilo? Os pontos principais estão no próprio `index.html`:

- **Cores e variáveis** — edite o bloco `:root { ... }` no `<style>`
- **Textos e seções** — edite diretamente no HTML
- **Serviços** — adicione ou remova cards dentro de `.service-grid`
- **Imagens** — substitua os Data URIs por arquivos locais em uma pasta `img/` e ajuste os `src`
- **Agendamento** — troque o link da InBarber e do WhatsApp pelos seus

---

## 🤝 Como contribuir

1. Faça um fork deste repositório
2. Crie uma branch: `git checkout -b minha-melhoria`
3. Faça suas alterações e commit: `git commit -m "feat: descrição da mudança"`
4. Envie: `git push origin minha-melhoria`
5. Abra um Pull Request descrevendo o que foi feito

Sugestões de novos serviços, ajustes na galeria ou melhorias no layout são bem-vindas pelas Issues.

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Consulte o arquivo `LICENSE` para mais detalhes.

---

## 👤 Autor

Desenvolvido por **[Seu Nome]** — [seu-email@exemplo.com](mailto:seu-email@exemplo.com)  
Instagram: [@seu-perfil](https://instagram.com/seu-perfil)

---

Feito com atitude. Corte com força. Estilo com presença. 🦍👑
