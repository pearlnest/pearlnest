
const whatsapp = "917719941151";

// Add or edit your products here.
// Put photo paths in the image field when you upload product photos.
const products = [
  {name:"Pearl Hand Purse", category:"Purses", price:"Ask for price", image:"", emoji:"👜"},
  {name:"Beaded Mini Purse", category:"Purses", price:"Ask for price", image:"", emoji:"👛"},
  {name:"Jewellery Set", category:"Jewellery", price:"Ask for price", image:"", emoji:"💎"},
  {name:"Pearl Bracelet", category:"Bracelets", price:"Ask for price", image:"", emoji:"🤍"},
  {name:"Beaded Bracelet", category:"Bracelets", price:"Ask for price", image:"", emoji:"📿"},
  {name:"Hairpins", category:"Hairpins", price:"Ask for price", image:"", emoji:"🎀"},
  {name:"Mini Keychain", category:"Keychains", price:"Ask for price", image:"", emoji:"🧸"},
  {name:"A-shaped Keychain", category:"Keychains", price:"Ask for price", image:"", emoji:"🔑"},
  {name:"Handmade Necklace", category:"Necklaces", price:"Ask for price", image:"", emoji:"📿"},
  {name:"Ladies' Belt", category:"Ladies' belts", price:"Ask for price", image:"", emoji:"✨"}
];

const categories = ["All", ...new Set(products.map(p => p.category))];

const filters = document.getElementById("filters");
const container = document.getElementById("products");

function showFilters() {
  filters.innerHTML = categories.map(category =>
    `<button class="filter ${category === "All" ? "active" : ""}"
    data-category="${category}">${category}</button>`
  ).join("");
}

function showProducts(category = "All") {
  const list = category === "All"
    ? products
    : products.filter(p => p.category === category);

  container.innerHTML = list.map(p => {
    const message = encodeURIComponent(
      `Hi PearlNest! I am interested in ${p.name}. Is it available?`
    );

    const photo = p.image
      ? `<img src="${p.image}" alt="${p.name}">`
      : `<div class="placeholder">${p.emoji}</div>`;

    return `
      <article class="product">
        ${photo}
        <h3>${p.name}</h3>
        <p>${p.price}</p>
        <a href="https://wa.me/${whatsapp}?text=${message}"
           target="_blank" rel="noopener">Enquire on WhatsApp ↗</a>
      </article>
    `;
  }).join("");
}

filters.addEventListener("click", event => {
  const button = event.target.closest("button[data-category]");
  if (!button) return;

  document.querySelectorAll(".filter").forEach(b =>
    b.classList.remove("active")
  );

  button.classList.add("active");
  showProducts(button.dataset.category);
});

document.getElementById("menuBtn").addEventListener("click", () => {
  document.getElementById("nav").classList.toggle("open");
});

showFilters();
showProducts();
