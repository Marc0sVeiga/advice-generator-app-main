# Frontend Mentor - Advice generator app solution

Esta é a minha solução para o desafio [Advice generator app](https://www.frontendmentor.io/challenges/advice-generator-app-QdUG-13db) do Frontend Mentor.  
O objetivo é consumir a [Advice Slip API](https://api.adviceslip.com/) e exibir frases de conselho dinamicamente, mantendo o layout responsivo e acessível.

---

## Índice

- [Visão Geral](#visão-geral)
- [O desafio](#o-desafio)
- [Screenshot](#screenshot)
- [Links](#links)
- [Meu processo](#meu-processo)
- [Dificuldades encontradas](#dificuldades-encontradas)
- [Soluções implementadas](#soluções-implementadas)
- [Ajustes de responsividade](#ajustes-de-responsividade)
- [Checklist de tarefas](#checklist-de-tarefas)
- [Código de destaque](#código-de-destaque)
- [O que aprendi](#o-que-aprendi)
- [Desenvolvimento contínuo](#desenvolvimento-contínuo)
- [Recursos úteis](#recursos-úteis)
- [Autor](#autor)
- [Agradecimentos](#agradecimentos)

---

## Visão Geral

### O desafio

Os usuários devem ser capazes de:

- Visualizar o layout ideal para o app de acordo com o tamanho da tela  
- Ver os estados de hover em todos os elementos interativos  
- Gerar um novo conselho clicando no ícone de dado  

### Screenshot

![](./src/images/Screenshot_laptop_desktop.png)  
![](./src/images/Screenshot_mobile_tablet.png)  

### Links

- Solução: [URL da solução](https://seu-link-aqui.com)  
- Site ao vivo: [URL do site](https://seu-link-aqui.com)  

---

## Meu processo

### Dificuldades encontradas

- **Responsividade da imagem divisor**  
  Tive problemas com o `srcset` da imagem menor e com o caminho correto do arquivo.  

- **Posicionamento do ícone dice**  
  No início, posicionei a `div.icone-dice` fora do container principal usando `translateY` e `position: fixed`.  
  Isso quebrou a responsividade, pois o ícone ficava preso em um ponto da tela e não acompanhava o card.  

---

### Soluções implementadas

Reforcei o conceito de **"absolute com pai"**:

- `position: relative` no `.gerador-de-conselhos` cria o contexto de posicionamento.  
- `position: absolute` no ícone faz com que ele seja posicionado em relação ao card pai.  
- `bottom: -25px` mantém o ícone sempre a 25px abaixo da borda inferior.  
- `left: 50%` + `transform: translateX(-50%)` centraliza horizontalmente.  

✅ Dessa forma, o ícone fica sempre centralizado na borda inferior, independentemente do tamanho do card.  

---

### Ajustes de responsividade

- Substituí a tag `<img>` pela `<picture>` para alternar automaticamente entre imagem mobile e desktop:  

```html
<div class="divisores">
  <picture class="image-divisor">
    <source srcset="./pattern-divider-mobile.svg" media="(max-width:295px)">
    <img src="./src/images/pattern-divider-desktop.svg" alt="Imagem divisória">
  </picture>
</div>
Adicionei padding: 20px; no main para manter espaçamento nas bordas.

Reduzi o padding lateral do .gerador-de-conselhos de 35px para 20px para deixar mais fiel ao layout original.

Adicionei media queries específicas para 320px e 768px+ para ajustar fontes e espaçamentos.

****Código de destaque****

Estrutura HTML

<main>
  <section class="gerador-de-conselhos" role="region" aria-label="Gerador de conselhos">
    <h1 class="ordem-mensagem">ADVICE #<span id="advice-number">117</span></h1>

    <blockquote class="mensagem" id="advice-text">
      "It is easy to sit up and take notice. What’s difficult is getting up and taking action."
    </blockquote>

    <div class="divisores">
      <picture class="image-divisor">
        <source srcset="./src/images/pattern-divider-mobile.svg" media="(max-width: 768px)">
        <img src="./src/images/pattern-divider-desktop.svg" alt="Divisor decorativo">
      </picture>
    </div>

    <button class="icone-dice" aria-label="Gerar novo conselho">
      <img class="icone-image" src="./src/images/icon-dice.svg" alt="Ícone de dado">
    </button>
  </section>
</main>

****CSS do posicionamento****


.gerador-de-conselhos {
  position: relative;
}

.icone-dice {
  display: flex;
  justify-content: center;
  align-items: center;
  position: absolute;
  bottom: -25px;
  left: 50%;
  transform: translateX(-50%);
  background-color: var(--accent-color);
  width: 50px;
  height: 50px;
  border-radius: 50%;
}


****O que aprendi****

Revisão prática de position: relative/absolute para posicionar elementos dentro de containers.

Uso semântico de <section>, <blockquote> e atributos ARIA (role="region") para melhorar acessibilidade.

Diferença entre <span> (para manipulação dinâmica) e <a> (para navegação).

Correções de responsividade com ajustes de padding e max-width em imagens.


****Desenvolvimento contínuo****

Adicionar efeitos de hover e animações no botão.

Implementar feedback visual durante o carregamento da API.

Validar acessibilidade com ferramentas como Lighthouse.

Documentar melhor o fluxo de consumo da API no JavaScript.

Recursos úteis
MDN - ARIA Roles

MDN - <picture>

CSS Tricks - Guia Flexbox

Autor
Mario Marcos Veiga A Chucarro

Agradecimentos
Agradeço à comunidade do Frontend Mentor e às ferramentas de IA (Claude, ChatGPT e Notion AI), que ajudaram a organizar ideias e encontrar soluções durante o desenvolvimento.
