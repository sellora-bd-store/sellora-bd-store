# Sellora BD — Online Shopping Website

Free reselling website, GitHub Pages diye host kora.

- **Live website:** https://sellora-bd-store.github.io/sellora-bd-store/
- **Facebook Page:** https://www.facebook.com/share/1AJ8BphwME/
- **Instagram:** https://www.instagram.com/sello_rabd
- **TikTok:** https://www.tiktok.com/@sellora.bd7

## Website-e ja ache

- Product list, category filter ar search
- Cart (product add, quantity barano/komano, remove)
- Order form — naam, mobile, thikana niye order message toiri kore
- Order message copy kore Facebook Page-e pathanor system (Cash on Delivery)
- Mobile-friendly design

## Product / dam bodlano

`index.html` file-er niche `<script>` ongshay `PRODUCTS` list ache.
Okhane product-er naam, dam (`price`), category ar bornona (`desc`) bodlano jay.
Dam na thakle `price: null` thakbe, website-e "Dam jante message korun" dekhabe.
Dam bosate `price: null` er jaygay `price: 850` evabe number bosan.
Notun product jog korte ekta block copy kore notun `id` diye bosan.

Logo, cover ar product chobi `index.html`-er vitorei embedded ache,
tai alada image file upload na koreo website cholbe.

Facebook, TikTok, Instagram link `CONFIG` ongshay ache.

## GitHub Pages live kora (ekbar)

Repository → **Settings** → **Pages** → Source: **Deploy from a branch** →
Branch: **main** / **(root)** → **Save**.
Kichukkhon por website uporer live link-e khulbe.
