# Unthinkable-Labs-Assignment

visual-product-matcher/
│
├── app/
│   ├── api/
│   │   └── search/
│   │       └── route.ts
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
│
├── components/
│   ├── ImageUploader.tsx
│   └── ProductGrid.tsx
│
├── data/
│   └── products.json
│
├── lib/
│   └── similarity.ts
│
├── public/
│   └── products/
│       └── (add 50 product images here)
│
├── package.json
├── tailwind.config.js
├── tsconfig.json
├── postcss.config.js
└── README.md

{
  "name": "visual-product-matcher",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "axios": "^1.6.7",
    "next": "14.1.0",
    "react": "18.2.0",
    "react-dom": "18.2.0"
  },
  "devDependencies": {
    "typescript": "^5.3.3",
    "tailwindcss": "^3.4.1",
    "postcss": "^8.4.33",
    "autoprefixer": "^10.4.17"
  }
}

export function cosineSimilarity(a: number[], b: number[]) {
  const dot = a.reduce((sum, val, i) => sum + val * b[i], 0);
  const magA = Math.sqrt(a.reduce((sum, val) => sum + val * val, 0));
  const magB = Math.sqrt(b.reduce((sum, val) => sum + val * val, 0));
  return dot / (magA * magB);
}

import { NextRequest, NextResponse } from "next/server";
import axios from "axios";
import products from "@/data/products.json";
import { cosineSimilarity } from "@/lib/similarity";

export async function POST(req: NextRequest) {
  try {
    const { image } = await req.json();

    if (!image) {
      return NextResponse.json({ error: "Image required" }, { status: 400 });
    }

    const response = await axios.post(
      "https://api-inference.huggingface.co/models/openai/clip-vit-base-patch32",
      { inputs: image },
      {
        headers: {
          Authorization: `Bearer ${process.env.HF_TOKEN}`
        }
      }
    );

    const queryEmbedding = response.data;

    const results = products
      .map((product) => ({
        ...product,
        score: cosineSimilarity(queryEmbedding, product.embedding)
      }))
      .sort((a, b) => b.score - a.score)
      .slice(0, 12);

    return NextResponse.json(results);
  } catch (error) {
    return NextResponse.json(
      { error: "Failed to process image" },
      { status: 500 }
    );
  }
}

"use client";

import { useState } from "react";

interface Props {
  onSearch: (image: string) => void;
  loading: boolean;
}

export default function ImageUploader({ onSearch, loading }: Props) {
  const [imageUrl, setImageUrl] = useState("");

  return (
    <div className="flex flex-col gap-3">
      <input
        type="text"
        placeholder="Paste Image URL"
        className="border p-2 rounded"
        value={imageUrl}
        onChange={(e) => setImageUrl(e.target.value)}
      />
      <button
        onClick={() => onSearch(imageUrl)}
        className="bg-blue-600 text-white p-2 rounded"
      >
        {loading ? "Searching..." : "Find Similar Products"}
      </button>
    </div>
  );
}

interface Product {
  id: string;
  name: string;
  image: string;
  score: number;
}

export default function ProductGrid({ products }: { products: Product[] }) {
  return (
    <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mt-6">
      {products.map((item) => (
        <div key={item.id} className="border p-2 rounded shadow-sm">
          <img
            src={item.image}
            alt={item.name}
            className="w-full h-40 object-cover"
          />
          <p className="font-semibold mt-2">{item.name}</p>
          <p className="text-sm text-gray-600">
            Similarity: {item.score.toFixed(2)}
          </p>
        </div>
      ))}
    </div>
  );
}

"use client";

import { useState } from "react";
import axios from "axios";
import ImageUploader from "@/components/ImageUploader";
import ProductGrid from "@/components/ProductGrid";

export default function Home() {
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  const handleSearch = async (image: string) => {
    try {
      setLoading(true);
      const res = await axios.post("/api/search", { image });
      setResults(res.data);
    } catch {
      alert("Search failed.");
    } finally {
      setLoading(false);
    }
  };

  return (
    <main className="p-6 max-w-6xl mx-auto">
      <h1 className="text-3xl font-bold mb-6">
        Visual Product Matcher
      </h1>

      <ImageUploader onSearch={handleSearch} loading={loading} />

      <ProductGrid products={results} />
    </main>
  );
}

[
  {
    "id": "1",
    "name": "White Sneakers",
    "category": "Shoes",
    "image": "/products/shoe1.jpg",
    "embedding": [0.02, -0.31, 0.12, -0.04]
  },
  {
    "id": "2",
    "name": "Black Running Shoes",
    "category": "Shoes",
    "image": "/products/shoe2.jpg",
    "embedding": [0.05, -0.28, 0.10, -0.03]
  }
]

# Visual Product Matcher

## Live Demo
(Deploy on Vercel and paste link here)

## Overview
This application enables users to upload an image and retrieve visually similar products using CLIP embeddings and cosine similarity ranking.

## Tech Stack
- Next.js 14
- TypeScript
- TailwindCSS
- HuggingFace CLIP
- Cosine Similarity

## Features
- Image URL input
- Top visually similar products
- Similarity score display
- Responsive UI
- Error handling
- Loading states

## Setup

npm install
npm run dev

## Deployment
Hosted using Vercel free tier.
