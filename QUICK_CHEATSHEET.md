# Quick Exam Cheatsheet

## 3-Step Solution for Any Question

### Step 1: Backend Route (server/routes/products.js)
```javascript
router.get("/YOUR_ENDPOINT", async (req, res) => {
  const { param } = req.query;  // or req.params for /:param
  
  if (!param) {
    return res.status(400).json({ error: "Message" });
  }
  
  try {
    const products = await Product.find({ /* query */ });
    return res.status(200).json(products);
  } catch (err) {
    return res.status(500).json({ error: "Server error" });
  }
});
```

### Step 2: Frontend State & Handler (client/src/App.js)
```javascript
// Add state
const [searchInput, setSearchInput] = useState("");

// Add handler
const handleAction = () => {
  fetch(`http://localhost:5003/api/YOUR_ENDPOINT?param=${searchInput}`)
    .then(res => res.json())
    .then(data => setProducts(data))
    .catch(err => setError(err.message));
};
```

### Step 3: Frontend UI (client/src/App.js)
```javascript
<input 
  value={searchInput} 
  onChange={(e) => setSearchInput(e.target.value)} 
/>
<button onClick={handleAction}>Action</button>
```

---

## MongoDB Query Cheatsheet

| Task | Query |
|------|-------|
| Search (case-insensitive) | `{ name: { $regex: query, $options: "i" } }` |
| Exact match | `{ field: value }` |
| Greater than | `{ price: { $gte: 1000 } }` |
| Less than | `{ quantity: { $lte: 50 } }` |
| Range | `{ price: { $gte: 100, $lte: 500 } }` |
| Sort descending | `.sort({ createdAt: -1 })` |
| Sort ascending | `.sort({ price: 1 })` |

---

## Common Question Types

### 1. Search by Field
**Backend:** `{ fieldName: { $regex: query, $options: "i" } }`
**Frontend:** Input + Search button

### 2. Filter by Range (e.g., price)
**Backend:** `{ price: { $gte: min, $lte: max } }`
**Frontend:** Two inputs (min, max) + Filter button

### 3. Filter by Exact Value (e.g., quantity)
**Backend:** `{ quantity: value }`
**Frontend:** Input + Filter button

### 4. Sort Products
**Backend:** `.sort({ field: 1 })` or `.sort({ field: -1 })`
**Frontend:** Dropdown or buttons

---

## Important Notes

✅ **Route order:** Specific routes BEFORE generic `/`
✅ **Always validate:** Check if parameters exist
✅ **Use try-catch:** Wrap database queries
✅ **Return proper status:** 200, 400, 500
✅ **No frontend filtering:** Always call backend API
✅ **Use fetch:** Not axios
✅ **Functional components:** Use hooks (useState, useEffect)

---

## Port Numbers (Your Setup)
- Backend: `http://localhost:5003`
- Frontend: `http://localhost:3000`
- MongoDB: `mongodb://127.0.0.1:27017/productdb`
