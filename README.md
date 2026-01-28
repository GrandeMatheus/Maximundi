# Maximundi

Site institucional da **Maximundi**, empresa de soluções logísticas multimodais, com foco em previsibilidade, segurança e clareza operacional.

---

## 🧭 Visão geral

Projeto desenvolvido com **Astro**, utilizando arquitetura modular e CSS organizado por página e componentes  
(`global + home + header + footer`).

Estrutura preparada para **múltiplos idiomas**:
- 🇧🇷 PT-BR
- 🇺🇸 EN
- 🇪🇸 ES

---

## 🛠️ Stack

- **Astro**
- HTML semântico
- CSS modular (global, páginas e componentes)
- JavaScript (preloader e interações leves)
- Estrutura preparada para **i18n**

---

## 📁 Estrutura do projeto

```text
src/
├─ components/
│  ├─ header.astro
│  └─ footer.astro
│
├─ layouts/
│  └─ Layout.astro
│
├─ pages/
│  ├─ pt-br/
│  ├─ en/
│  └─ index.astro        # redirect inicial
│
├─ styles/
│  ├─ global.css
│  ├─ home.css
│  ├─ header.css
│  └─ footer.css
│
└─ i18n/
   └─ contents.ts

public/
├─ images/
└─ videos/

