# Frontend Mentor - Advice Generator App

Solução para o desafio [Advice Generator App](https://www.frontendmentor.io/challenges/advice-generator-app-QdUG-13db) do Frontend Mentor.

## 📋 Índice

- [Visão Geral](#visão-geral)
  - [O Desafio](#o-desafio)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [Meu Processo](#meu-processo)
  - [Tecnologias Utilizadas](#tecnologias-utilizadas)
  - [Dificuldades Encontradas](#dificuldades-encontradas)
  - [Soluções Implementadas](#soluções-implementadas)
  - [O Que Aprendi](#o-que-aprendi)
  - [Desenvolvimento Contínuo](#desenvolvimento-contínuo)
- [Autor](#autor)
- [Agradecimentos](#agradecimentos)

## 🎯 Visão Geral

### O Desafio

Este projeto consiste em consumir a [Advice Slip API](https://api.adviceslip.com/) e exibir frases de conselho dinamicamente, mantendo o layout responsivo e acessível.

**Funcionalidades:**
- ✅ Visualizar layout ideal de acordo com o tamanho da tela
- ✅ Estados de hover em elementos interativos
- ✅ Gerar novo conselho ao clicar no ícone de dado
- ✅ Interface responsiva (mobile e desktop)
- ✅ Acessibilidade com semântica HTML e ARIA

### Screenshot

![Screenshot Desktop](./screenshot-desktop.png)
![Screenshot Mobile](./screenshot-mobile.png)

### Links

- 🔗 **Solução:** [Frontend Mentor](URL_DA_SOLUCAO)
- 🌐 **Site ao vivo:** [Demo](URL_DO_SITE)

## 🛠️ Meu Processo

### Tecnologias Utilizadas

- HTML5 semântico
- CSS3 (Flexbox, variáveis CSS)
- JavaScript (Fetch API)
- Mobile-first workflow
- [Advice Slip API](https://api.adviceslip.com/)

### Dificuldades Encontradas

#### 1. Responsividade da imagem divisor

**Problema:** Dificuldade com o `srcset` da imagem mobile e caminhos incorretos dos arquivos.

**Solução:** Implementei a tag `<picture>` para alternar automaticamente entre versões mobile e desktop:

```html
<picture class="image-divisor">
  <source srcset="./src/images/pattern-divider-mobile.svg" media="(max-width: 768px)">
  <img src="./src/images/pattern-divider-desktop.svg" alt="Divisor decorativo">
</picture>
```

#### 2. Posicionamento do ícone dice

**Problema:** Inicialmente usei `position: fixed` com `translateY`, o que quebrava a responsividade. O ícone ficava preso em um ponto fixo da viewport e não acompanhava o card.

**Solução:** Apliquei o conceito de **"absolute com pai relativo"**:

```css
.gerador-de-conselhos {
  position: relative; /* Contexto de posicionamento */
}

.icone-dice {
  position: absolute; /* Posiciona em relação ao pai */
  bottom: -25px;      /* 25px abaixo da borda inferior */
  left: 50%;          /* Centralização horizontal */
  transform: translateX(-50%);
}
```

✅ **Resultado:** O ícone permanece centralizado na borda inferior do card, independentemente do tamanho da tela.

### Soluções Implementadas

#### Ajustes de Responsividade

- **Padding dinâmico:** Adicionado `padding: 20px` no `main` para espaçamento nas bordas
- **Otimização mobile:** Reduzido padding lateral de 35px para 20px no `.gerador-de-conselhos`
- **Media queries:** Breakpoints específicos para 320px e 768px+ ajustando fontes e espaçamentos

#### Estrutura HTML Semântica

```html
<main>
  <section class="gerador-de-conselhos" role="region" aria-label="Gerador de conselhos">
    <h1 class="ordem-mensagem">ADVICE #<span id="advice-number">117</span></h1>

    <blockquote class="mensagem" id="advice-text">
      "It is easy to sit up and take notice. What's difficult is getting up and taking action."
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
```

#### CSS do Posicionamento

```css
.gerador-de-conselhos {
  position: relative;
  /* Cria contexto para elementos absolute */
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
  cursor: pointer;
  border: none;
  transition: background-color 0.3s ease;
}

.icone-dice:hover {
  background-color: var(--hover-color);
}
```

### O Que Aprendi

Durante este projeto, consolidei conhecimentos importantes:

1. **Posicionamento CSS:** Domínio prático de `position: relative/absolute` para criar layouts complexos sem quebrar a responsividade

2. **Acessibilidade:** Implementação de HTML semântico com `<section>`, `<blockquote>` e atributos ARIA (`role="region"`, `aria-label`)

3. **Elementos HTML:** Compreensão clara entre `<span>` (manipulação dinâmica) e `<a>` (navegação)

4. **Responsive Images:** Uso eficiente da tag `<picture>` para servir imagens otimizadas por breakpoint

5. **APIs REST:** Consumo de API externa com tratamento de erros e atualização dinâmica do DOM

### Desenvolvimento Contínuo

Próximos passos para evolução do projeto:

- [ ] Implementar animações no botão e transições suaves
- [ ] Adicionar loading state durante requisições à API
- [ ] Validar acessibilidade com Lighthouse e axe DevTools
- [ ] Adicionar tratamento robusto de erros da API
- [ ] Implementar cache local de conselhos favoritos
- [ ] Documentar fluxo JavaScript com JSDoc

## 👤 Autor

**Mario Marcos Veiga A Chucarro**

- Frontend Mentor - [@seuperfil](https://www.frontendmentor.io/profile/seuperfil)
- GitHub - [@seugithub](https://github.com/seugithub)

## 🙏 Agradecimentos

Agradeço à comunidade do [Frontend Mentor](https://www.frontendmentor.io) pelos desafios práticos e feedback construtivo.

Ferramentas que apoiaram o desenvolvimento:
- Claude AI, ChatGPT e Notion AI para organização de ideias e debug
- MDN Web Docs pela documentação técnica
- CSS Tricks pelos guias de Flexbox e Grid

---

⭐ Se este projeto foi útil, considere deixar uma estrela!