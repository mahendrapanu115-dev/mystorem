<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mera Online Store</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background:#f5f5f5;
}

/* SEARCH */

.search-wrapper{

    background:white;
    padding:12px;
    text-align:center;
}

        
/* HEADER */
header{
    background:#ffffff;
    color:#222;
    text-align:center;
    padding:18px;
    border-bottom:1px solid #eee;
}

header h1,
header p{
    text-align:center;
}
/* Title animation */
header h1{
    animation: textPop 1s ease;
}

/* subtitle animation */
header p{
    animation: fadeUp 1.2s ease;

}

.search-wrapper{
  width:100%;
  display:flex;
  justify-content:center;
}

.search-container{
  width:600px;
  height:55px;
  background:white;
  border-radius:35px;
  display:flex;
  align-items:center;
  padding:6px;
  box-shadow:0 8px 20px rgba(0,0,0,0.15);
}

.search-container input{
  flex:1;
  border:none;
  outline:none;
  padding-left:20px;
  font-size:16px;
}


/* pura button popup effect */
.search-btn{
  height:48px;
  padding:0 35px;
  border:none;
  border-radius:30px;
  background:#0d8cff;
  color:white;
  font-size:16px;
  font-weight:bold;
  cursor:pointer;

  transition:0.25s ease;
  box-shadow:0 6px 15px rgba(0,140,255,0.4);
}


/* mouse le jane par */
.search-btn:hover{
  transform:scale(1.08);
}


/* click karne par pura button bahar pop */
.search-btn:active{
  transform:scale(1.25);
  box-shadow:0 0 35px rgba(0,140,255,0.8);
}
}


}
/* CLEAN TITLE ANIMATION */
@keyframes textPop{
    0%{
        transform:translateY(-10px);
        opacity:0;
    }
    100%{
        transform:translateY(0);
        opacity:1;
    }
}

/* CLEAN TEXT ANIMATION */
@keyframes fadeUp{
    0%{
        opacity:0;
        transform:translateY(15px);
    }
    100%{
        opacity:1;
        transform:translateY(0);
    }
}
}

/* Title effect */
@keyframes textPop{
    0%{
        transform:scale(0.6);
        opacity:0;
        letter-spacing:5px;
    }
    100%{
        transform:scale(1);
        opacity:1;
        letter-spacing:0px;
    }
}

/* Subtitle effect */
@keyframes fadeUp{
    0%{
        opacity:0;
        transform:translateY(20px);
    }
    100%{
        opacity:1;
        transform:translateY(0);
    }
}


/* CONTAINER */
.container{
    width:100%;
    max-width:1200px;
    margin:auto;
    padding:10px;
}

/* PRODUCTS GRID */
.products{
    display:grid;
    grid-template-columns:repeat(2, 1fr); /* MOBILE = 2 per row */
    gap:10px;
}

/* PRODUCT CARD */
.product{
    background:#fff;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 2px 8px rgba(0,0,0,0.1);
    display:flex;
    flex-direction:column;
}

/* IMAGE FIX */
.product img{
    width:100%;
    height:180px;      /* पहले 140px था, अब बड़ा कर दिया */
    object-fit:cover;  /* सभी images same crop + same look */
    background:#fff;
}

/* TEXT AREA */
.product-content{
    padding:8px;
    text-align:center;
}

.product h2{
    font-size:13px;
    margin:5px 0;
}

.price{
    color:green;
    font-size:18px;
    font-weight:bold;
    margin-bottom:5px;
}

/* BUTTONS */
.btn{
    display:block;
    width:100%;
    padding:8px;
    margin-top:5px;
    text-decoration:none;
    color:white;
    border-radius:5px;
    font-size:13px;
}

.buy{
    background:green;
}

.whatsapp{
    background:#25D366;
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Roasted Sing App - UI Prototype</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', sans-serif; }
  body { background: #e5e7eb; display: flex; justify-content: center; align-items: center; min-height: 100vh; padding: 15px; }
  .phone { width: 375px; height: 760px; background: #fffaf5; border-radius: 38px; border: 10px solid #1f2937; overflow: hidden; display: flex; flex-direction: column; box-shadow: 0 20px 40px rgba(0,0,0,0.2); position: relative; }
  .screen { display: none; flex-direction: column; height: 100%; overflow-y: auto; padding: 18px; }
  .screen.active { display: flex; }
  
  /* Header & Search */
  .top-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
  .loc-label { font-size: 11px; color: #78716c; }
  .loc-city { font-size: 14px; font-weight: 700; color: #292524; }
  .search-box { background: #fff; border: 1px solid #e7e5e4; border-radius: 12px; padding: 10px 14px; font-size: 13px; color: #78716c; margin-bottom: 14px; }
  
  /* Banner */
  .banner { background: linear-gradient(135deg, #f3e2ce, #e6c6a3); border-radius: 18px; padding: 18px; display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
  .banner h2 { font-size: 20px; color: #431407; line-height: 1.2; }
  .tag { display: inline-block; background: #9a3412; color: #fff; font-size: 11px; padding: 3px 10px; border-radius: 20px; margin: 6px 0 10px; }
  .btn-sm { background: #fff; border: none; padding: 6px 12px; border-radius: 8px; font-weight: 600; font-size: 12px; color: #431407; cursor: pointer; }
  .peanut-emoji { font-size: 54px; }

  /* Categories */
  .sec-title { display: flex; justify-content: space-between; font-size: 15px; font-weight: 700; color: #292524; margin-bottom: 10px; }
  .sec-title span { font-size: 12px; color: #ea580c; font-weight: 600; }
  .cats { display: flex; justify-content: space-between; margin-bottom: 18px; text-align: center; }
  .cat-item { width: 23%; }
  .cat-circle { width: 54px; height: 54px; background: #ffedd5; border-radius: 50%; margin: 0 auto 5px; display: flex; align-items: center; justify-content: center; font-size: 24px; }
  .cat-item p { font-size: 11px; font-weight: 600; color: #44403c; }

  /* Product Card */
  .card { background: #fff; border: 1px solid #f5f5f4; border-radius: 16px; padding: 14px; box-shadow: 0 4px 12px rgba(0,0,0,0.04); margin-bottom: 14px; }
  .prod-row { display: flex; gap: 12px; align-items: center; margin-bottom: 12px; }
  .prod-img { width: 72px; height: 84px; background: #fef3c7; border-radius: 12px; display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 28px; border: 1px solid #fde68a; }
  .prod-info h3 { font-size: 15px; color: #1c1917; }
  .prod-sub { font-size: 12px; color: #78716c; margin: 2px 0; }
  .rating { font-size: 12px; color: #d97706; font-weight: 600; }
  .price-row { display: flex; align-items: center; gap: 8px; margin-top: 4px; }
  .price { font-size: 17px; font-weight: 800; color: #1c1917; }
  .mrp { font-size: 13px; color: #a8a29e; text-decoration: line-through; }
  .off { font-size: 12px; color: #ea580c; font-weight: 700; }

  /* Buttons */
  .btn-primary { width: 100%; background: #f97316; color: #fff; border: none; padding: 13px; border-radius: 12px; font-size: 14px; font-weight: 700; cursor: pointer; transition: 0.2s; }
  .btn-primary:hover { background: #ea580c; }
  .btn-outline { width: 100%; background: #fff; color: #292524; border: 1.5px solid #d6d3d1; padding: 12px; border-radius: 12px; font-size: 14px; font-weight: 600; cursor: pointer; margin-top: 10px; }

  /* Bottom Nav */
  .nav { margin-top: auto; display: flex; justify-content: space-around; padding-top: 10px; border-top: 1px solid #e7e5e4; font-size: 11px; color: #78716c; text-align: center; }
  .nav div.active-nav { color: #f97316; font-weight: 700; }

  /* Cart & Payment */
  .header-back { display: flex; align-items: center; gap: 10px; font-size: 17px; font-weight: 700; margin-bottom: 16px; cursor: pointer; }
  .qty-box { display: inline-flex; align-items: center; gap: 10px; border: 1px solid #fed7aa; background: #fff7ed; padding: 4px 10px; border-radius: 8px; font-weight: 700; }
  .qty-box button { background: none; border: none; font-size: 16px; color: #ea580c; cursor: pointer; font-weight: bold; }
  .bill-row { display: flex; justify-content: space-between; font-size: 13px; color: #57534e; margin-bottom: 8px; }
  .bill-total { display: flex; justify-content: space-between; font-size: 16px; font-weight: 800; color: #1c1917; border-top: 1px dashed #d6d3d1; padding-top: 8px; margin-top: 6px; }
  .pay-opt { display: flex; align-items: center; gap: 10px; padding: 10px; border: 1px solid #e7e5e4; border-radius: 10px; margin-bottom: 8px; font-size: 13px; font-weight: 600; cursor: pointer; }
  .pay-opt.selected { border-color: #f97316; background: #fff7ed; }

  /* Success Screen */
  .success-icon { width: 72px; height: 72px; background: #dcfce7; color: #16a34a; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 36px; margin: 16px auto 12px; }
  .center-text { text-align: center; }
  .badge-green { background: #dcfce7; color: #15803d; font-size: 11px; padding: 3px 8px; border-radius: 6px; font-weight: 700; }
</style>
</head>
<body>

<div class="phone">

  <!-- SCREEN 1: HOME PAGE -->
  <div id="homeScreen" class="screen active">
    <div class="top-bar">
      <div>
        <div class="loc-label">📍 Delivering to</div>
        <div class="loc-city">Ahmedabad ▾</div>
      </div>
      <div style="font-size: 20px;">🔔</div>
    </div>

    <div class="search-box">🔍 Search roasted peanuts, snacks...</div>

    <div class="banner">
      <div>
        <h2>Crunchy<br>Roasted Sing</h2>
        <div class="tag">Fresh & Salted</div><br>
        <button class="btn-sm" onclick="goTo('cartScreen')">Shop Now →</button>
      </div>
      <div class="peanut-emoji">🥜</div>
    </div>

    <div class="sec-title">Shop by Category <span>See All</span></div>
    <div class="cats">
      <div class="cat-item"><div class="cat-circle">🥜</div><p>Salted Sing</p></div>
      <div class="cat-item"><div class="cat-circle">🌶️</div><p>Masala Sing</p></div>
      <div class="cat-item"><div class="cat-circle">🟫</div><p>Chikki</p></div>
      <div class="cat-item"><div class="cat-circle">📦</div><p>Combos</p></div>
    </div>

    <div class="sec-title">Best Sellers <span>See All</span></div>
    <div class="card">
      <div class="prod-row">
        <div class="prod-img">🥜<span style="font-size:10px;font-weight:700;">500g</span></div>
        <div class="prod-info">
          <h3>Classic Roasted Peanuts (Sing)</h3>
          <div class="prod-sub">Premium Quality | Salted & Crunchy | 500g</div>
          <div class="rating">★ 4.8 (1,240 reviews)</div>
          <div class="price-row">
            <span class="price">₹149</span>
            <span class="mrp">₹199</span>
            <span class="off">25% OFF</span>
          </div>
        </div>
      </div>
      <button class="btn-primary" onclick="goTo('cartScreen')">ADD TO CART +</button>
    </div>

    <div class="nav">
      <div class="active-nav">🏠<br>Home</div>
      <div>☷<br>Categories</div>
      <div onclick="goTo('cartScreen')" style="cursor:pointer;">🛒<br>Cart</div>
      <div>👤<br>Account</div>
    </div>
  </div>

  <!-- SCREEN 2: CART & PAYMENT -->
  <div id="cartScreen" class="screen">
    <div class="header-back" onclick="goTo('homeScreen')">← My Cart & Checkout</div>

    <div class="card">
      <div class="prod-row" style="margin-bottom: 6px;">
        <div class="prod-img" style="width:56px;height:64px;font-size:22px;">🥜</div>
        <div style="flex:1;">
          <h3 style="font-size:14px;">Classic Roasted Peanuts (Sing)</h3>
          <div class="prod-sub">500g Pack</div>
          <div class="price-row">
            <span class="price" id="itemPrice">₹149</span>
            <span class="mrp">₹199</span>
          </div>
        </div>
        <div class="qty-box">
          <button onclick="updateQty(-1)">-</button>
          <span id="qtyVal">1</span>
          <button onclick="updateQty(1)">+</button>
        </div>
      </div>
      <div style="font-size:12px; color:#ea580c; font-weight:600;">⚡ Delivered in 25-30 mins</div>
    </div>

    <div class="card" style="background:#fff7ed; border-color:#fed7aa;">
      <div style="display:flex; justify-content:space-between; font-size:13px; font-weight:700;">
        <span>🏠 Deliver to: Home</span>
        <span style="color:#ea580c;">Change</span>
      </div>
      <p style="font-size:12px; color:#57534e; margin-top:4px;">B-402, Shivalik Heights, Satellite, Ahmedabad - 380015</p>
    </div>

    <div class="card">
      <h4 style="font-size:14px; margin-bottom:10px;">Bill Summary</h4>
      <div class="bill-row"><span>Item Total</span><span id="billItem">₹149</span></div>
      <div class="bill-row"><span>Delivery Fee</span><span style="color:#16a34a; font-weight:700;">FREE</span></div>
      <div class="bill-total"><span>To Pay</span><span id="billTotal">₹149</span></div>
    </div>

    <h4 style="font-size:14px; margin-bottom:8px;">Select Payment Method</h4>
    <div class="pay-opt selected">🔘 UPI (Google Pay, PhonePe, Paytm)</div>
    <div class="pay-opt">⚪ Credit / Debit / ATM Card</div>
    <div class="pay-opt">⚪ Cash on Delivery (COD)</div>

    <button class="btn-primary" style="margin-top:auto;" id="payBtn" onclick="goTo('successScreen')">Pay ₹149 & Place Order →</button>
  </div>

  <!-- SCREEN 3: ORDER PLACED -->
  <div id="successScreen" class="screen">
    <div class="success-icon">✓</div>
    <div class="center-text">
      <h2 style="font-size:21px; color:#1c1917;">Order Placed Successfully!</h2>
