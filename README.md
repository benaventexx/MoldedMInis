# MoldedMinis — React + Vite

E-commerce de figuras 3D em resina. Stack: React 18, Vite, Zustand, Firebase, React Router, Chart.js.

## Início rápido

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # produção em /dist
```

## Estrutura

```
src/
├── App.jsx                  # Router + providers + layout global
├── main.jsx                 # Entry point
│
├── components/              # Componentes reutilizáveis
│   ├── Nav.jsx              # Navbar com lang selector + hamburger
│   ├── Footer.jsx
│   ├── ProductCard.jsx      # Card da grelha de produtos
│   ├── CartSidebar.jsx      # Carrinho lateral
│   ├── CheckoutModal.jsx    # Checkout 3 passos + Stripe + cupões
│   ├── LoginModal.jsx       # Login Google + email
│   ├── Lightbox.jsx         # Zoom de imagens com nav por teclado
│   ├── ReviewsSection.jsx   # Avaliações reais via Firestore
│   ├── ToastStack.jsx       # Notificações empilháveis
│   └── Confetti.jsx         # Animação de celebração pós-compra
│
├── pages/                   # Uma página por ficheiro
│   ├── HomePage.jsx
│   ├── ShopPage.jsx
│   ├── ProductPage.jsx
│   ├── AboutPage.jsx
│   ├── AccountPage.jsx
│   ├── AdminPage.jsx
│   └── OrderConfirmPage.jsx
│
├── store/
│   └── index.js             # Zustand: cart, auth, ui, products, toasts
│
├── lib/
│   └── firebase.js          # Todas as chamadas Firebase + Stripe
│
├── i18n/
│   └── index.js             # Traduções PT / EN / ES / FR
│
├── hooks/
│   ├── useReveal.js         # Scroll animations com IntersectionObserver
│   └── useCursor.js         # Cursor personalizado
│
├── data/
│   └── products.js          # Produtos padrão (seed do Firestore)
│
└── styles/
    ├── global.css           # Reset, tokens CSS, animações
    └── components.css       # Todos os estilos dos componentes
```

## Configurar Firebase

Em `src/lib/firebase.js`, as credenciais já estão. Regras do Firestore necessárias:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /products/{id}  { allow read: if true; allow write: if request.auth != null; }
    match /orders/{id}    { allow read, write: if request.auth != null; }
    match /reviews/{id}   { allow read: if true; allow write: if request.auth != null; }
  }
}
```

## Ativar Stripe

1. Em `src/lib/firebase.js`, muda:
   ```js
   export const FN_BASE  = 'https://us-central1-moldedminis.cloudfunctions.net'
   export const STRIPE_PK = 'pk_live_...'
   ```

2. Na pasta `functions/`:
   ```bash
   npm install
   firebase functions:config:set stripe.secret="sk_live_..."
   firebase deploy --only functions
   ```

## Cupões disponíveis

| Código  | Desconto | Mínimo |
|---------|----------|--------|
| MINI10  | 10%      | €0     |
| MINI20  | 20%      | €50    |
| LAUNCH  | 15%      | €0     |

Para adicionar cupões, edita `functions/index.js` → objeto `COUPONS`.

## Trabalhar a dois

Cada componente e página é um ficheiro independente. Fluxo recomendado:

- **Dev 1** → pages/ShopPage, pages/ProductPage, components/ProductCard
- **Dev 2** → pages/AdminPage, pages/AccountPage, components/CheckoutModal

O estado global está em `src/store/index.js` via Zustand — sem prop drilling.

## Deploy

```bash
npm run build
firebase deploy --only hosting
```
