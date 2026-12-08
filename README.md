# Gorilla King Barber Club

Site institucional da **Gorilla King Barber Club**, barbearia premium em Fortaleza, CE. Cortes de precisão, degradês, barba, sobrancelha e a tradicional recepção de uma casa que trata cada cliente como rei.

> "Estilo de rei não se improvisa."

Site em uma única página com navegação por âncoras, contadores animados, galeria de trabalho e agendamento direto pelo chat da InBarber e WhatsApp.

---

## Sobre

A Gorilla King Barber Club fica na Av. Presidente Castelo Branco, 2794 — Pirambu, Fortaleza, CE. Mais que cortar cabelo, a casa entende o formato do rosto, a textura do fio e o estilo de cada cliente antes de encostar a navalha.

O site reúne em uma única página:

- **Hero** com contadores animados (cortes entregues, nota dos clientes e barbeiros na casa)
- **Serviços**: Social, Degradê, Barba, Sobrancelha, Pigmento, Infantil, Reflexo + corte, Luzes + corte e Nevou + corte
- **Galeria de trabalho** com cortes realizados
- **Horários** e informações da casa
- **Agendamento** direto pelo chat da InBarber e botão de WhatsApp

---

## Funcionalidades

- Navegação por seções com menu fixo e scroll suave
- Contadores animados que disparam ao aparecer na tela (Intersection Observer)
- Efeito de inclinação (tilt) nos cards de serviço ao passar o mouse
- Animações de revelação ao scroll nos elementos da página
- Design responsivo para celular, tablet e desktop
- Links diretos para WhatsApp e Instagram (@gorila.barber)
- Agendamento externo via InBarber

---

## Tecnologias

O site é construído como um único arquivo HTML autossuficiente:

- HTML5 semântico
- CSS3 inline (variáveis CSS, layout responsivo, animações com @keyframes)
- JavaScript vanilla (sem frameworks)
- Fontes: Anton, Inter e JetBrains Mono via Google Fonts
- Imagens e ícones embutidos como Data URIs (base64), sem dependências externas de imagem

---

## Como rodar

Não há instalação nem build. Basta abrir o arquivo no navegador:

```bash
open index.html
```

Ou arraste o arquivo `index.html` para qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

Se preferir servir via HTTP local para testar links e caminhos:

```bash
python -m http.server 8000
# depois acesse http://localhost:8000
```

---

## Estrutura

```text
gorilla-king-barber/
└── index.html    # Página única com HTML, CSS e JavaScript embutidos
```

---

## Como contribuir

1. Faça um fork do repositório
2. Crie uma branch: `git checkout -b minha-melhoria`
3. Faça suas alterações e commit: `git commit -m "feat: descrição da mudança"`
4. Envie: `git push origin minha-melhoria`
5. Abra um Pull Request descrevendo o que foi feito

Sugestões de novos serviços, ajustes na galeria ou melhorias no layout são bem-vindas pelas Issues.

---

## Contato

- WhatsApp: +55 85 99289-4175
- Instagram: [@gorila.barber](https://instagram.com/gorila.barber)
- Agendamento: chat da InBarber (link no site)
- Endereço: Av. Presidente Castelo Branco, 2794 — Pirambu, Fortaleza, CE

---

Feito com atitude por Gorilla King Barber Club. Corte com força. Estilo com presença.
