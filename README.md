# Academia Pro Saúde

Site institucional responsivo da **Academia Pro Saúde**, desenvolvido em React + Vite, com foco em apresentar a estrutura, modalidades, planos, profissionais e diferenciais da academia, além de facilitar o contato e a conversão de novos alunos.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

> Site institucional em desenvolvimento / preparação para produção. O conteúdo comercial (endereço, telefone, WhatsApp, preços, personais, fotos e depoimentos) ainda precisa ser substituído pelos dados oficiais da academia antes da publicação — nenhum dado fictício deve ser publicado como se fosse informação oficial.

## O que o projeto faz

- Hero institucional e apresentação da academia.
- Seções de modalidades, planos e preços, Personal Trainers, galeria de fotos, diferenciais e depoimentos.
- CTA de conversão e seção de contato, com integração com WhatsApp (links centralizados em `src/data/contact.js`).
- Galeria com visualização ampliada por modal (componente `Modal`).
- Menu responsivo (mobile-first) e layout adaptado para smartphones, tablets, notebooks e desktops.
- SEO básico: `title`, `meta description`, Open Graph, HTML semântico e textos alternativos.
- Acessibilidade: contraste, foco visível, navegação por teclado, `aria-label` e suporte a redução de movimento.

## Identidade visual

Paleta baseada no logotipo da Academia Pro Saúde:

| Cor            | Hexadecimal | Uso                |
| -------------- | ----------- | ------------------ |
| Preto          | `#11110F`   | Fundo principal    |
| Preto profundo | `#050505`   | Seções e contraste |
| Branco         | `#FFFFFF`   | Textos             |
| Cinza          | `#D0D0D0`   | Textos secundários |
| Cinza escuro   | `#2A2A2A`   | Bordas e elementos |
| Vermelho       | `#D71920`   | CTAs e destaques   |
| Laranja        | `#F28C18`   | Detalhes secundários |

## Tecnologias

- **Front-end:** React 18.2, React DOM 18.2, `react-icons` 4.12
- **Build/Dev:** Vite 5 (`@vitejs/plugin-react` 4.2)
- **Linguagem:** JavaScript (ES Modules)
- **Estilo:** CSS3 com CSS Modules por componente/seção (`*.module.css`)
- **Fonte:** Inter (Google Fonts, carregada em `index.html`)

## Pré-requisitos

- [Node.js](https://nodejs.org/) (versão atual, compatível com o Vite 5) e [npm](https://www.npmjs.com/) (vem com o Node.js)

## Como rodar

### 1. Clonar o repositório

```bash
git clone https://github.com/Benevanio/acad_ps.git
cd acad_ps
```

### 2. Instalar as dependências

```bash
npm install
```

### 3. Rodar em desenvolvimento

```bash
npm run dev
```

O Vite abre a aplicação em `http://localhost:3000` — a porta está fixada em `3000` no `vite.config.js` (com abertura automática do navegador).

### 4. Gerar o build de produção

```bash
npm run build
```

O resultado é criado no diretório `dist/`, com os arquivos estáticos prontos para publicação em qualquer hospedagem de frontend estático.

### 5. Pré-visualizar o build de produção

```bash
npm run preview
```

## Configuração de conteúdo

As informações que mudam com frequência ficam centralizadas em `src/data/` — não é preciso mexer nos componentes para atualizar o conteúdo:

| Arquivo | O que configura |
| ------- | --------------- |
| `src/data/plans.js` | Planos: nome, preço, período, benefícios, plano recomendado |
| `src/data/personals.js` | Personal Trainers: nome, especialidade, descrição, Instagram, WhatsApp, imagem |
| `src/data/modalities.js` | Modalidades oferecidas |
| `src/data/testimonials.js` | Depoimentos exibidos no site |
| `src/data/differentials.js` | Diferenciais da academia |
| `src/data/gallery.js` | Imagens da galeria |
| `src/data/contact.js` | Endereço, telefone, WhatsApp, Instagram e horários de funcionamento |

> ⚠️ **Antes de publicar, substitua os placeholders pelos dados oficiais:** endereço, telefone, WhatsApp, Instagram, horários, preços dos planos, nomes dos personais, fotos oficiais, depoimentos reais, link do mapa, logo e favicon. O número de WhatsApp, por exemplo, está vazio no código e precisa ser configurado.

Exemplo do fluxo de atualização:

```text
Alterar preço
     ↓
src/data/plans.js
     ↓
PlanCard
     ↓
Site atualizado
```

## Estrutura

```text
acad_ps/
├── index.html               # HTML base (pt-BR, title, meta description, Open Graph, fonte Inter)
├── vite.config.js           # Vite: plugin React, servidor na porta 3000, build em dist/
├── package.json             # Dependências e scripts (dev, build, preview)
├── eslint.config.js
├── public/
│   ├── favicon.svg
│   └── icons.svg
└── src/
    ├── main.jsx             # Entrada da aplicação React
    ├── App.jsx
    ├── images/
    │   └── logo.png         # Logo da academia
    ├── components/
    │   ├── Header/
    │   ├── Footer/
    │   ├── Modal/           # Modal usado pela galeria
    │   └── PlanCard/
    ├── data/                # Conteúdo editável (planos, personais, modalidades, etc.)
    │   ├── plans.js
    │   ├── personals.js
    │   ├── modalities.js
    │   ├── testimonials.js
    │   ├── differentials.js
    │   ├── gallery.js
    │   └── contact.js
    ├── sections/            # Seções da página (cada uma com .jsx + .module.css)
    │   ├── Hero/
    │   ├── About/
    │   ├── Modalities/
    │   ├── Plans/
    │   ├── PersonalTrainers/
    │   ├── Gallery/
    │   ├── Differentials/
    │   ├── Testimonials/
    │   ├── CTA/
    │   └── Contact/
    ├── styles/
    │   └── globals.css
```

## Validação antes do deploy

```bash
npm install
npm run build
npm run preview
```

Depois, valide: site abrindo corretamente, sem erros no console, menus desktop e mobile funcionando, todos os links funcionando, WhatsApp e Instagram configurados, mapa configurado, planos corretos, imagens carregando, modal da galeria funcionando, layout mobile e desktop corretos, SEO e favicon configurados e informações oficiais substituídas.

## Divergências encontradas no README original

- **Porta do servidor de desenvolvimento:** o README original dizia `http://localhost:5173`, mas o `vite.config.js` fixa a porta em `3000` — a porta correta é **3000**.
- **Estrutura de pastas:** o README original descrevia `src/assets/images/`, `src/assets/logo/`, `src/components/Button/`, `SectionTitle/`, `TestimonialCard/`, `Lightbox/`, `src/data/statistics.js`, `src/styles/variables.css` e `src/utils/whatsapp.js` — nenhum deles existe no repositório. A estrutura real usa `src/images/logo.png`, um componente `Modal` (em vez de `Lightbox`) e os arquivos de dados `differentials.js` e `gallery.js` (não há `statistics.js`).
- **Imagem Open Graph:** o `index.html` referencia `/og-image.png`, mas esse arquivo não existe em `public/` — a imagem precisa ser criada antes da publicação.
- **Favicon:** o `index.html` aponta o favicon para `/src/images/logo.png`, embora exista um `public/favicon.svg` — vale alinhar os dois.
- **Licença:** não há arquivo `LICENSE` no repositório, por isso este README não inclui seção de licença. Os direitos sobre identidade visual, logotipo, fotografias e textos institucionais pertencem à Academia Pro Saúde e aos respectivos titulares.

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para a sua mudança (`git checkout -b minha-mudanca`).
3. Faça commit das alterações (`git commit -m "Descreva a mudança"`).
4. Envie para o seu fork (`git push origin minha-mudanca`) e abra um Pull Request.

Sugestões bem-vindas: criar a imagem Open Graph, alinhar o favicon, preencher os dados oficiais da academia e adicionar testes.

## Autor

- [Benevanio Santos](https://github.com/Benevanio) — [LinkedIn](https://www.linkedin.com/in/bene-tesla/) · [Portfólio](https://bene-teslav1.vercel.app/) · [Instagram](https://www.instagram.com/bene_tesla/)

## Referências

- [React](https://react.dev/)
- [Vite](https://vite.dev/)
