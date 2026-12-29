# 🦍 Gorilla King Barber Club

[![Online](https://img.shields.io/badge/online-netlify-00c537?logo=netlify&logoColor=white)](https://gorillabarber.netlify.app/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](#)
[![License](https://img.shields.io/badge/license-MIT-blue)](#)

> **Estilo de rei não se improvisa.**  
> Site institucional da sua barbearia premium em Fortaleza, CE — com a mesma força que você deixa na cadeira.

---

## ✨ Sobre o projeto

Este repositório contém o site da **Gorilla King Barber Club**, sua barbearia em Fortaleza, CE. Uma única página autossuficiente, sem build e sem dependências externas, pronta para abrir direto no navegador ou publicar no Netlify.

O site entrega:

- **Hero com contadores animados** — cortes entregues, nota dos clientes e barbeiros na casa
- **Catálogo completo de serviços** com preços e descrições
- **Diferenciais da casa** — consulta rápida, navalha e máquina calibradas, produtos de finalização inclusos
- **Horários de funcionamento** por dia da semana
- **Agendamento direto** pelo chat da InBarber e WhatsApp
- **Efeito tilt** nos cards de serviço e animações de revelação ao scroll
- **Design 100% responsivo** — celular, tablet e desktop

---

## 🎯 Serviços no site

| # | Serviço | Preço | Descrição |
|---|---|---|---|
| 01 | Social | R$ 20 / sessão | Corte clássico alinhado na tesoura e máquina, acabamento na navalha. |
| 02 | Degradê | R$ 25 / sessão | Fade navalhado com transição limpa, do baixo ao topo. |
| 03 | Barba | R$ 15 / sessão | Toalha quente, contorno na navalha e hidratação para fechar o visual. |
| 04 | Sobrancelha | R$ 5 / sessão | Acabamento fino na navalha para fechar o rosto sem exagero. |
| 05 | Pigmento | R$ 15 / sessão | Disfarce de falhas e uniformização da barba ou do cabelo. |
| 06 | Infantil | R$ 20 / sessão | Corte para os pequenos, com toda a paciência que a idade pede. |
| 07 | Reflexo + Corte | R$ 80 / sessão | Mechas de contraste combinadas com o corte na mesma sessão. |
| 08 | Luzes + Corte | R$ 70 / sessão | Clareamento em mechas finas para um efeito mais natural, com corte incluso. |
| 09 | Nevou + Corte | R$ 80 / sessão | Descoloração total para quem quer mudar de vez, com corte incluso. |

---

## 🏆 Destaques da página

- **2.400+** cortes entregues
- **4.9** nota dos clientes
- **2** barbeiros na casa
- Funcionamento de terça a domingo, com segunda fechada
- Sem fila, com hora marcada — confirmação na hora e lembrete antes da vez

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

Não há instalação nem build. Basta abrir o arquivo no navegador:

```bash
# macOS / Linux
open index.html

# Windows
start index.html
```

Ou arraste o arquivo `index.html` para qualquer navegador moderno.

Para testar via HTTP local:

```bash
python -m http.server 8000
# depois acesse http://localhost:8000
```

O site já está publicado em: https://gorillabarber.netlify.app/

---

## 📁 Estrutura

```text
gorilla-king-barber/
└── index.html    # Página única com HTML, CSS e JavaScript embutidos
```

---

## 🎨 Personalização

No próprio `index.html` você ajusta:

- **Cores e variáveis** — bloco `:root { ... }` no `<style>`
- **Textos e seções** — edite diretamente no HTML
- **Serviços e preços** — adicione ou remova cards dentro de `.service-grid`
- **Imagens** — substitua os Data URIs por arquivos locais e ajuste os `src`
- **Agendamento** — troque o link do chat InBarber e do WhatsApp pelos seus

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

Este projeto está sob a licença **MIT**.

---


## 👤 Autor
Site da **Gorilla King Barber Club**, sua barbearia em Fortaleza, CE.

Desenvolvido por **[Gielsson Martins](https://github.com/Gielsson)** — [gielssonsilva045@gmail.com](mailto:seu-email@exemplo.com)  


---

Feito com atitude. Corte com força. Estilo com presença. 🦍👑
