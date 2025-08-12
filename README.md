# my-portfolio
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Black Aura — Luxury Watch</title>
  <style>
    :root{--gold:#d4af37;--bg:#0b0b0b;--muted:#a9a9a9}
    *{box-sizing:border-box;font-family:Inter,system-ui,Arial}
    body{margin:0;background:linear-gradient(180deg,#070707 0%,#0f0f0f 100%);color:#fff}
    .container{max-width:1100px;margin:28px auto;padding:24px}
    .card{display:grid;grid-template-columns:1fr 420px;gap:28px;align-items:start;background:linear-gradient(180deg,rgba(255,255,255,0.02),transparent);border:1px solid rgba(255,255,255,0.04);padding:20px;border-radius:12px}
    .gallery{background:transparent;border-radius:8px;padding:12px}
    .main-img{width:100%;height:520px;border-radius:10px;object-fit:contain;background:linear-gradient(180deg,#111,#000);display:block}
    .thumbs{display:flex;gap:10px;margin-top:12px}
    .thumbs img{width:80px;height:80px;object-fit:cover;border-radius:8px;cursor:pointer;opacity:.9;border:2px solid transparent}
    .thumbs img.active{border-color:var(--gold);opacity:1}
    .badge{display:inline-block;background:var(--gold);color:#000;padding:6px 10px;border-radius:20px;font-weight:700}

    .details h1{margin:0 0 6px 0;font-size:26px;letter-spacing:0.5px}
    .brand{color:var(--muted);font-size:14px;margin-bottom:8px}
    .rating{margin:8px 0}
    .stars{color:var(--gold);font-weight:700}
    .price{margin-top:8px}
    .price .old{color:var(--muted);text-decoration:line-through;margin-right:8px}
    .price .now{font-size:28px;font-weight:800;color:var(--gold)}
    .features{margin-top:12px;color:var(--muted);font-size:14px}

    .buybox{background:rgba(255,255,255,0.02);padding:16px;border-radius:10px;margin-top:18px}
    .row{display:flex;gap:10px;align-items:center}
    .qty select{padding:8px;border-radius:6px;background:#111;border:1px solid rgba(255,255,255,0.06);color:#fff}
    .total{font-weight:700;margin-left:auto}
    .btn{display:inline-block;padding:12px 16px;border-radius:8px;border:0;font-weight:700;cursor:pointer}
    .buy{background:var(--gold);color:#000}
    .cart{background:transparent;border:1px solid rgba(255,255,255,0.06);color:#fff}
    .small{font-size:13px;color:var(--muted);margin-top:8px}

    .payment{margin-top:14px;padding:12px;background:linear-gradient(180deg,rgba(255,255,255,0.01),transparent);border-radius:8px}
    .payment h4{margin:0 0 8px 0}
    .pay-method{display:flex;align-items:center;gap:12px}
    .pay-method img{width:54px;height:34px;object-fit:contain}
    .easypaisa{background:#062b16;padding:8px;border-radius:8px}
    .contact{margin-top:10px;font-size:14px}

    footer{margin-top:18px;color:var(--muted);font-size:13px;display:flex;justify-content:space-between;align-items:center}

    /* responsive */
    @media(max-width:900px){.card{grid-template-columns:1fr;}.main-img{height:420px}}
  </style>
</head>
<body>
  <div class="container">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
      <div style="display:flex;gap:12px;align-items:center"><h2 style="margin:0;color:var(--gold)">Black Aura</h2><span style="color:var(--muted)">— Luxury Watches</span></div>
      <div style="display:flex;gap:12px;align-items:center">
        <a href="https://wa.me/923361025731" target="_blank" style="color:var(--muted);text-decoration:none">WhatsApp: 03361025731</a>
      </div>
    </div>

    <div class="card">
      <div class="gallery">
        <img id="mainImage" class="main-img" src="https://cswatchespk.com/cdn/shop/files/cswatches_5_1.jpg?v=1748787666&width=1024" alt="Black Aura front">
        <div class="thumbs">
          <img class="active" src="https://cswatchespk.com/cdn/shop/files/cswatches_5_1.jpg?v=1748787666&width=1024" data-src="https://cswatchespk.com/cdn/shop/files/cswatches_5_1.jpg?v=1748787666&width=1024">
          <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR9pkXDERxhhfm-A1BU6et9Ay4rRGMHKnyNkVDxInGHcC2y6jMS6J2Vgsf2HnjIhJ0CTt4&usqp=CAU" data-src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR9pkXDERxhhfm-A1BU6et9Ay4rRGMHKnyNkVDxInGHcC2y6jMS6J2Vgsf2HnjIhJ0CTt4">
          <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQrja4VD45mCc1D944mj6OmxWieFKOwIPCCQd0czxLozpPDFgiAm_DJsELXzbp4-cgyukg&usqp=CAU" data-src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQrja4VD45mCc1D944mj6OmxWieFKOwIPCCQd0czxLozpPDFgiAm_DJsELXzbp4-cgyukg&usqp=CAU">
          <img src="https://importedgear.pk/cdn/shop/files/rn-image_picker_lib_temp_12d85b33-1a46-48ad-bf96-dc32bdd248a5.png?v=1750358450&width=1260" data-src="https://importedgear.pk/cdn/shop/files/rn-image_picker_lib_temp_12d85b33-1a46-48ad-bf96-dc32bdd248a5.png?v=1750358450&width=1260">
        </div>
      </div>

      <div class="details">
        <div class="brand">Brand: Black Aura</div>
        <h1>Black Aura Chrono — Full Luxury Edition</h1>
        <div class="rating"><span class="stars">★★★★★</span> <span style="color:var(--muted);margin-left:8px">(16 ratings)</span></div>

        <div class="price">
          <span class="old">Rs. 3,500</span>
          <span class="now">Rs. 2,500</span>
          <span style="margin-left:12px" class="badge">30% OFF</span>
        </div>

        <div class="features">Free delivery • 60 days warranty • No size options (one-size)</div>

        <div class="buybox">
          <div class="row" style="margin-bottom:10px">
            <div class="qty">
              Quantity: <select id="qtySelect">
                <option value="1">1</option>
                <option value="2">2</option>
                <option value="3">3</option>
                <option value="4">4</option>
                <option value="5">5</option>
              </select>
            </div>
            <div class="total">Total: <span id="totalPrice">Rs. 2,500</span></div>
          </div>

          <div style="display:flex;gap:10px;margin-top:8px">
            <button class="btn buy" id="buyNow">BUY NOW</button>
            <button class="btn cart" id="addCart">Add to Cart</button>
          </div>

          <div class="small">Clicking <strong>BUY NOW</strong> will open the order form (Google Form) in a new tab. Fill/submit that form to complete the order process. Payment method: <strong>EasyPaisa only</strong>.</div>

          <div class="payment">
            <h4>Payment — EasyPaisa</h4>
            <div class="pay-method">
              <div class="easypaisa">
                <div style="font-weight:700">EasyPaisa</div>
              </div>
              <div>
                <div class="contact">Holder: <strong>HASAAN SHEIKH</strong></div>
                <div class="contact">Number: <strong>03102405675</strong></div>
                <div class="contact" style="color:var(--muted);font-size:13px;margin-top:6px">After payment, submit the Google Form (opens after BUY NOW) and provide delivery details. We will contact you to confirm delivery.</div>
              </div>
            </div>
          </div>
        </div>

        <footer>
          <div>Contact: +92 336 1025731</div>
          <div style="color:var(--muted)">Black Aura • Luxury Black & Gold Theme</div>
        </footer>
      </div>
    </div>
  </div>

  <script>
    // Data
    const unitPrice = 2500;
    const qtySelect = document.getElementById('qtySelect');
    const totalPriceEl = document.getElementById('totalPrice');

    function formatPKR(n){
      return 'Rs. ' + n.toLocaleString('en-US');
    }

    function updateTotal(){
      const q = parseInt(qtySelect.value,10) || 1;
      const total = q * unitPrice;
      totalPriceEl.textContent = formatPKR(total);
    }

    qtySelect.addEventListener('change', updateTotal);
    updateTotal();

    // Gallery
    const thumbs = document.querySelectorAll('.thumbs img');
    const mainImage = document.getElementById('mainImage');
    thumbs.forEach(t=>t.addEventListener('click', ()=>{
      thumbs.forEach(x=>x.classList.remove('active'));
      t.classList.add('active');
      const src = t.getAttribute('data-src') || t.src;
      mainImage.src = src;
    }));

    // Buy now -> open Google Form in new tab, include quantity and total as query params for user's convenience
    const buyNowBtn = document.getElementById('buyNow');
    const addCartBtn = document.getElementById('addCart');
    const googleForm = 'https://docs.google.com/forms/d/e/1FAIpQLSf5WxNrMgJFijNuEpJx0-zkDLGmEbYcrhE_2sC74npTtV-j1A/viewform';

    buyNowBtn.addEventListener('click', ()=>{
      const q = parseInt(qtySelect.value,10) || 1;
      const total = q * unitPrice;
      // Open form in new tab. We append a small fragment so the user sees quantity/total in URL (form prefill needs field ids).
      const url = googleForm + '#qty=' + encodeURIComponent(q) + '&total=' + encodeURIComponent(total);
      window.open(url, '_blank');
      // show a small in-page prompt as confirmation
      alert('Google Form opened in a new tab. Please submit the form and follow the instructions for EasyPaisa payment.');
    });

    addCartBtn.addEventListener('click', ()=>{
      alert('Added to cart (local demo). Quantity: ' + qtySelect.value + '\nTotal: ' + (qtySelect.value * unitPrice));
    });
  </script>
</body>
</html>
