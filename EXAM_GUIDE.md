# FSD Exam Guide - Search Products by Name

## Changes Required

### 1. Backend: `server/routes/products.js`

**ADD this new route BEFORE the existing `router.get("/", ...)` route:**

```javascript
router.get("/search", async (req, res) => {
  const { query } = req.query;
  
  if (!query) {
    return res.status(400).json({ error: "Query parameter required" });
  }
  
  try {
    const products = await Product.find({
      name: { $regex: query, $options: "i" }
    }).sort({ createdAt: -1 });
    return res.status(200).json(products);
  } catch (err) {
    return res.status(500).json({ error: "Server error" });
  }
});
```

**Full file should look like:**

```javascript
const express = require("express");
const Product = require("../models/Product");

const router = express.Router();

router.get("/search", async (req, res) => {
  const { query } = req.query;
  
  if (!query) {
    return res.status(400).json({ error: "Query parameter required" });
  }
  
  try {
    const products = await Product.find({
      name: { $regex: query, $options: "i" }
    }).sort({ createdAt: -1 });
    return res.status(200).json(products);
  } catch (err) {
    return res.status(500).json({ error: "Server error" });
  }
});

router.get("/", async (req, res) => {
  try {
    const products = await Product.find().sort({ createdAt: -1 });
    return res.status(200).json(products);
  } catch (err) {
    return res.status(500).json({ error: "Server error" });
  }
});

module.exports = router;
```

---

### 2. Frontend: `client/src/App.js`

**REPLACE the entire file with:**

```javascript
import React, { useEffect, useState } from "react";
import ProductTable from "./ProductTable";

function App() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [searchQuery, setSearchQuery] = useState("");

  useEffect(() => {
    fetch("http://localhost:5003/api/products")
      .then((res) => {
        if (!res.ok) {
          throw new Error("Failed to fetch products");
        }
        return res.json();
      })
      .then((data) => {
        setProducts(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err.message);
        setLoading(false);
      });
  }, []);

  const handleSearch = () => {
    if (!searchQuery.trim()) {
      setError("Please enter a search query");
      return;
    }
    
    setLoading(true);
    setError(null);
    
    fetch(`http://localhost:5003/api/products/search?query=${searchQuery}`)
      .then((res) => {
        if (!res.ok) {
          throw new Error("Search failed");
        }
        return res.json();
      })
      .then((data) => {
        setProducts(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err.message);
        setLoading(false);
      });
  };

  const handleReset = () => {
    setSearchQuery("");
    setLoading(true);
    setError(null);
    
    fetch("http://localhost:5003/api/products")
      .then((res) => res.json())
      .then((data) => {
        setProducts(data);
        setLoading(false);
      })
      .catch((err) => {
        setError(err.message);
        setLoading(false);
      });
  };

  return (
    <div className="container">
      <h1>Product Inventory</h1>
      
      <div className="search-box">
        <input
          type="text"
          placeholder="Search products by name..."
          value={searchQuery}
          onChange={(e) => setSearchQuery(e.target.value)}
        />
        <button onClick={handleSearch}>Search</button>
        <button onClick={handleReset}>Reset</button>
      </div>
      
      {loading && <div className="state">Loading products...</div>}
      {error && <div className="state error">{error}</div>}
      {!loading && !error && <ProductTable products={products} />}
    </div>
  );
}

export default App;
```

---

### 3. Frontend: `client/src/index.css`

**ADD these styles at the end of the file:**

```css
.search-box {
  margin: 20px 0;
  display: flex;
  gap: 10px;
}

.search-box input {
  flex: 1;
  padding: 8px 12px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.search-box button {
  padding: 8px 16px;
  font-size: 14px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.search-box button:hover {
  background-color: #0056b3;
}
```

---

## Testing Steps

1. Start MongoDB (if not running)
2. Backend: `cd server && npm start`
3. Frontend: `cd client && npm start`
4. Test search with: "lap", "mouse", "key"
5. Test empty query (should show error)
6. Test no results: "xyz" (should show empty table)

---

## General Pattern for Similar Questions

### For READ operations (GET requests):

#### Backend Pattern:
```javascript
router.get("/endpoint", async (req, res) => {
  // 1. Extract parameters
  const { param } = req.query; // or req.params for /:param
  
  // 2. Validate (if required)
  if (!param) {
    return res.status(400).json({ error: "Error message" });
  }
  
  // 3. Query database
  try {
    const results = await Model.find({ field: condition });
    return res.status(200).json(results);
  } catch (err) {
    return res.status(500).json({ error: "Server error" });
  }
});
```

#### Frontend Pattern:
```javascript
// 1. Add state
const [data, setData] = useState([]);
const [input, setInput] = useState("");

// 2. Create handler
const handleAction = () => {
  fetch(`http://localhost:5003/api/endpoint?param=${input}`)
    .then(res => res.json())
    .then(data => setData(data))
    .catch(err => setError(err.message));
};

// 3. Add UI
<input value={input} onChange={(e) => setInput(e.target.value)} />
<button onClick={handleAction}>Action</button>
```

---

## Common MongoDB Query Patterns

### Case-insensitive search (partial match):
```javascript
{ name: { $regex: query, $options: "i" } }
```

### Exact match:
```javascript
{ field: value }
```

### Range queries:
```javascript
{ price: { $gte: minPrice, $lte: maxPrice } }
```

### Multiple conditions (AND):
```javascript
{ field1: value1, field2: value2 }
```

### Sort:
```javascript
.sort({ createdAt: -1 })  // descending
.sort({ price: 1 })        // ascending
```

---

## Key Points to Remember

1. **Route order matters**: Specific routes (`/search`) BEFORE generic routes (`/`)
2. **Query params**: `req.query.paramName` for `?paramName=value`
3. **URL params**: `req.params.paramName` for `/:paramName`
4. **Always validate**: Check if required parameters exist
5. **Error handling**: Use try-catch and return appropriate status codes
6. **Frontend**: Use `fetch` with template literals for dynamic URLs
7. **State management**: Use `useState` for input and results
8. **No hardcoded filtering**: Always call backend API

---

## Quick Reference: HTTP Status Codes

- `200` - Success
- `400` - Bad Request (missing/invalid parameters)
- `404` - Not Found
- `500` - Server Error
