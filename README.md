# TravelX · Landing page de agência de viagens com conversor de moedas (Next.js)

Landing page de uma agência de viagens fictícia, feita com **Next.js**, **TypeScript** e **Tailwind CSS**, com um **conversor de moedas** que consulta cotações em tempo real na [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas).

> Projeto de estudo, feito em dez/2025, para praticar consumo de API pública no front-end, carrosséis e animações. A agência, os destinos e os preços são fictícios.

---

## Funcionalidades

- **Conversor de moedas:** o usuário escolhe o valor, a moeda de origem e a de destino (20 moedas: real, dólar, euro, libra, iene, entre outras). A página busca a cotação na AwesomeAPI (`/json/last/{par}`) e mostra o valor convertido e as taxas nos dois sentidos. Erros de requisição aparecem como mensagem na tela.
- **Destinos e pacotes** em carrosséis responsivos com Swiper (1, 2 ou 3 cards por linha conforme a largura da tela), com navegação e paginação.
- **Hero animado** com Framer Motion.
- **Navbar fixa** com navegação por âncoras e fundo com desfoque.
- Componentes de UI no padrão shadcn/ui (`Button`, `Card`, `Input`, `NavigationMenu`).

---

## Tecnologias

| Item | Uso |
|---|---|
| Next.js 16 (App Router) + React 19 | Estrutura da página |
| TypeScript | Componentes e dados tipados |
| Tailwind CSS | Estilização e layout responsivo |
| shadcn/ui + Radix UI | Componentes de interface |
| Swiper | Carrosséis de destinos e pacotes |
| Framer Motion | Animações do hero |
| AwesomeAPI | Cotações de moedas |

---

## Como executar

```bash
npm install
npm run dev
```

Acesse `http://localhost:3000`. O conversor precisa de acesso à internet para consultar a API.

---

## Organização

```
app/                  # layout.tsx, page.tsx e estilos globais
components/
├── sections/         # Navbar, Hero, Destinos, Pacotes, Contato (conversor), Footer
└── ui/               # Componentes no padrão shadcn/ui
lib/utils.ts          # Utilitário cn() para classes
public/               # Imagens de destinos e pacotes
```

---

## Limitações conhecidas

- O formulário de contato é apenas visual (não envia mensagens), e os botões de reserva e as redes sociais não têm ação real.
- Nem todos os pares de moedas existem na AwesomeAPI; nesses casos o conversor mostra a mensagem de erro.
