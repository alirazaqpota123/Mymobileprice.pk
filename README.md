# Mymobileprice.pk
Mymobileprice.pk- mobile prices website 
/* Mymobileprice.pk - Single-file React component (App.jsx)

What's included:

Default export React component (App) ready to paste into a Vite + React or CRA project

Tailwind CSS utility classes used for styling (install Tailwind in project)

Sample mobile data with images, specs, price, release date

Search, sort, category filter, pagination, and responsive grid

Lightweight image lazy-loading and accessible markup

Instructions below for setup, running, and GitHub Pages deployment


Quick setup (recommended):

1. Create a Vite React project: npm create vite@latest mymobileprice -- --template react cd mymobileprice


2. Install dependencies and Tailwind CSS (official Tailwind docs): npm install npm install -D tailwindcss postcss autoprefixer npx tailwindcss init -p // configure tailwind.config.js & include Tailwind directives in index.css


3. Replace src/App.jsx with this file. Ensure src/main.jsx imports './index.css'.


4. Run: npm run dev



Deploy to GitHub Pages (simple):

Build: npm run build

Use gh-pages package or GitHub Actions to publish the build/ directory to gh-pages branch

Or enable GitHub Pages in repo settings using the root/docs or gh-pages branch


Notes:

Replace sample images and data with your real content. For production, store images in an object storage (S3, Cloudflare R2) or in the repo under /public.

This file uses placeholder images from unsplash/placeholder; update licensing accordingly. */


import React, { useMemo, useState } from "react";

const SAMPLE_MOBILES = [ { id: "p001", brand: "Samsung", model: "Galaxy S24", pricePKR: 319999, image: "https://images.unsplash.com/photo-1682685790851-91d3b3e6f2c0?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=7f3c8a6f0c3d6a3f8c9f2e8b5a8a2d3e", specs: { display: "6.2" Dynamic AMOLED", chipset: "Exynos / Snapdragon", ram: "8 GB", storage: "128/256 GB", battery: "4000 mAh", }, releaseDate: "2025-01-15", category: "Flagship", }, { id: "p002", brand: "Xiaomi", model: "Redmi Note 13 Pro", pricePKR: 89999, image: "https://images.unsplash.com/photo-1591092333876-0d2a1c5c6f7c?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=0a8e2f6b4f6d9a2b6c3d4e5f6a7b8c9d", specs: { display: "6.67" AMOLED", chipset: "MediaTek", ram: "6/8 GB", storage: "128/256 GB", battery: "5000 mAh", }, releaseDate: "2024-11-05", category: "Midrange", }, { id: "p003", brand: "Apple", model: "iPhone 15", pricePKR: 389999, image: "https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d", specs: { display: "6.1" Super Retina XDR", chipset: "A16 Bionic", ram: "6 GB", storage: "128/256 GB", battery: "3279 mAh", }, releaseDate: "2023-09-22", category: "Flagship", }, { id: "p004", brand: "Infinix", model: "Hot 40", pricePKR: 44999, image: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e", specs: { display: "6.78" IPS", chipset: "UNISOC", ram: "4/6 GB", storage: "64/128 GB", battery: "6000 mAh", }, releaseDate: "2024-06-10", category: "Budget", }, // Add more sample entries here or load from an API ];

function formatCurrencyPKR(n) { return n.toLocaleString("en-PK", { style: "currency", currency: "PKR" }); }

export default function App() { const [query, setQuery] = useState(""); const [category, setCategory] = useState("All"); const [sortBy, setSortBy] = useState("popular"); const [page, setPage] = useState(1); const perPage = 6;

const categories = useMemo(() => { const set = new Set(SAMPLE_MOBILES.map((m) => m.category)); return ["All", ...Array.from(set)]; }, []);

const filtered = useMemo(() => { const q = query.trim().toLowerCase(); let arr = SAMPLE_MOBILES.filter((m) => { if (category !== "All" && m.category !== category) return false; if (!q) return true; return ( m.brand.toLowerCase().includes(q) || m.model.toLowerCase().includes(q) || (m.specs && Object.values(m.specs).join(" ").toLowerCase().includes(q)) ); });

if (sortBy === "price-asc") arr = arr.sort((a, b) => a.pricePKR - b.pricePKR);
if (sortBy === "price-desc") arr = arr.sort((a, b) => b.pricePKR - a.pricePKR);
if (sortBy === "newest") arr = arr.sort((a, b) => new Date(b.releaseDate) - new Date(a.releaseDate));
// 'popular' keeps original order (sample)

return arr;

}, [query, category, sortBy]);

const totalPages = Math.max(1, Math.ceil(filtered.length / perPage)); const visible = filtered.slice((page - 1) * perPage, page * perPage);

function goToPage(n) { const clamped = Math.min(Math.max(1, n), totalPages); setPage(clamped); window.scrollTo({ top: 0, behavior: "smooth" }); }

return ( <div className="min-h-screen bg-gray-50 text-gray-900"> <header className="bg-white shadow-sm sticky top-0 z-30"> <div className="max-w-6xl mx-auto px-4 py-4 flex items-center justify-between"> <div> <h1 className="text-2xl font-extrabold">Mymobileprice.pk</h1> <p className="text-sm text-gray-500">Latest mobile prices in Pakistan — pictures, specs & comparisons</p> </div>

<div className="flex items-center gap-3">
        <input
          aria-label="Search mobiles"
          value={query}
          onChange={(e) => { setQuery(e.target.value); setPage(1); }}
          className="border rounded-md px-3 py-2 w-64 focus:outline-none focus:ring-2 focus:ring-indigo-500"
          placeholder="Search by brand, model or spec..."
        />

        <select
          value={category}
          onChange={(e) => { setCategory(e.target.value); setPage(1); }}
          className="border rounded-md px-3 py-2"
        >
          {categories.map((c) => (
            <option key={c} value={c}>{c}</option>
          ))}
        </select>

        <select value={sortBy} onChange={(e) => setSortBy(e.target.value)} className="border rounded-md px-3 py-2">
          <option value="popular">Popular</option>
          <option value="newest">Newest</option>
          <option value="price-asc">Price: Low to High</option>
          <option value="price-desc">Price: High to Low</option>
        </select>
      </div>
    </div>
  </header>

  <main className="max-w-6xl mx-auto px-4 py-8">
    <section aria-labelledby="results" className="mb-8">
      <div className="flex items-center justify-between mb-4">
        <h2 id="results" className="text-lg font-semibold">Showing {filtered.length} result{filtered.length !== 1 ? 's' : ''}</h2>
        <div className="text-sm text-gray-500">Page {page} of {totalPages}</div>
      </div>

      {visible.length === 0 ? (
        <div className="bg-white border rounded-md p-6 text-center">No mobiles found. Try adjusting filters or search terms.</div>
      ) : (
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {visible.map((m) => (
            <article key={m.id} className="bg-white border rounded-2xl overflow-hidden shadow-sm hover:shadow-md transition-shadow">
              <div className="aspect-[4/3] bg-gray-100">
                <img
                  src={m.image}
                  alt={`${m.brand} ${m.model}`}
                  className="w-full h-full object-cover"
                  loading="lazy"
                />
              </div>
              <div className="p-4">
                <h3 className="font-semibold text-lg">{m.brand} {m.model}</h3>
                <div className="mt-2 flex items-center justify-between">
                  <div className="text-sm text-gray-600">
                    <div>{m.specs.display} • {m.specs.ram} • {m.storage ?? m.specs.storage}</div>
                    <div className="text-xs mt-1">Released: {new Date(m.releaseDate).toLocaleDateString()}</div>
                  </div>
                  <div className="text-right">
                    <div className="text-xl font-bold">{formatCurrencyPKR(m.pricePKR)}</div>
                    <div className="text-xs text-gray-500">({m.category})</div>
                  </div>
                </div>

                <div className="mt-4 flex gap-2">
                  <a
                    href={m.image}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="flex-1 text-center py-2 border rounded-md text-sm hover:bg-gray-50"
                  >View Image</a>
                  <button
                    onClick={() => alert(`${m.brand} ${m.model} — ${formatCurrencyPKR(m.pricePKR)}`)}
                    className="flex-1 bg-indigo-600 text-white rounded-md py-2 text-sm hover:opacity-95"
                  >Quick Price</button>
                </div>
              </div>
            </article>
          ))}
        </div>
      )}
    </section>

    <nav aria-label="Pagination" className="flex items-center justify-center gap-3">
      <button onClick={() => goToPage(page - 1)} disabled={page === 1} className="px-3 py-2 border rounded-md disabled:opacity-50">Prev</button>
      <div className="text-sm">{Math.max(1, (page - 1) * perPage + 1)} - {Math.min(filtered.length, page * perPage)} of {filtered.length}</div>
      <button onClick={() => goToPage(page + 1)} disabled={page === totalPages} className="px-3 py-2 border rounded-md disabled:opacity-50">Next</button>
    </nav>

    <footer className="mt-12 text-center text-gray-500 text-sm">
      <p>© {new Date().getFullYear()} Mymobileprice.pk — Prices may change; verify with local retailers.</p>
    </footer>
  </main>
</div>

); }
