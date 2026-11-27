@THIRST — Official Storefront

A minimalist, brutalist-inspired single-file e-commerce storefront for the @THIRST (Thirst@) apparel drop. Built with zero external dependencies using vanilla HTML, CSS, and JavaScript, designed for instant deployment on static hosts like GitHub Pages.

✨ Features

Single-File Architecture: All markup, styles, responsive rules, and interactive store logic live inside index.html—no build tools, bundlers, or frameworks required.

Interactive Shopping Bag Drawer: Slide-out cart drawer with item quantity controls (+ / −), automatic subtotal calculation, and live badge counter.

Product Variant & Size Selection: Support for multi-color variants (e.g., Black / Bone, Raw Bone / Ink) and size selectors (S, M, L, XL).

Lookbook & Detail Modal: Quick-view modal with full-bleed photography, product descriptions, and one-click add-to-bag functionality.

WhatsApp Direct Checkout: Automatically formats the customer's cart items, selected sizes, quantities, and total into a pre-filled WhatsApp order message.

Newsletter / Drop List Signup: Lightweight email capture form for drop notifications.

📁 Project Structure

.
├── index.html      # Complete storefront (HTML, CSS, JS, and product config)
└── README.md       # Project documentation


⚙️ Configuration

Open index.html and locate the CONFIG and PRODUCTS objects inside the <script> tag to customize your store:

1. Store & Checkout Settings (CONFIG)

const CONFIG = {
  brand: 'Thirst@',
  currency: 'R',          // Currency symbol displayed across prices
  whatsapp: '',           // Add digits-only phone number with country code (e.g., '27821234567')
  instagram: 'thirst.za', // Instagram handle
  email: 'hello@thirst.za',
};


Note: Leaving whatsapp blank will prompt users when attempting to send an order. Be sure to add your business WhatsApp number in international format without + or spaces before going live.

# Managing Products (PRODUCTS)

Each entry in the PRODUCTS array controls a card in the drop grid:

id: Unique identifier string.

code: Drop SKU code (e.g., DRP-01).

name: Display title of the garment.

variant: Colorway or edition subtitle.

price: Numeric price value.

sizes: Array of available sizes (['S', 'M', 'L', 'XL']).

image: Image URL or Base64 data URI (defined in the IMG object).

description: Garment details shown inside the quick-view modal.

🚀 Deployment (GitHub Pages)

Push index.html and README.md to the main branch of a public GitHub repository.

Go to Settings → Pages in your repository.

Under Build and deployment, set Source to Deploy from a branch, choose main and / (root), and click Save.

Your storefront will be live at https://<your-username>.github.io/<your-repo>/.

🛠️ Local Development

Because there is no build step, simply open index.html directly in any modern web browser, or serve it locally with:

npx serve .


📄 License

All brand assets, typography treatments, and designs © @THIRST.
