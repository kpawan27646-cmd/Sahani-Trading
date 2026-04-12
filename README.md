<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sahani Trading Company</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100"><!-- Navbar --><nav class="bg-blue-600 p-4 text-white flex justify-between">
  <h1 class="text-xl font-bold">SAHANI TRADING COMPANY</h1>
  <div>
    <a href="#" class="px-3">Home</a>
    <a href="#products" class="px-3">Products</a>
    <a href="#contact" class="px-3">Contact</a>
  </div>
</nav><!-- Hero Section --><section class="text-center p-10 bg-white">
  <h2 class="text-3xl font-bold">Welcome to Sahani Trading Company</h2>
  <p class="mt-3">Best products at best price</p>
</section><!-- Products Section --><section id="products" class="p-10">
  <h2 class="text-2xl font-bold text-center mb-6">Our Products</h2>
  <div class="grid grid-cols-1 md:grid-cols-3 gap-6"><div class="bg-white p-5 shadow rounded">
  <h3 class="font-bold">Product 1</h3>
  <p>₹500</p>
  <button onclick="buyProduct('Product 1')" class="bg-blue-600 text-white px-3 py-1 mt-2">Buy</button>
</div>

<div class="bg-white p-5 shadow rounded">
  <h3 class="font-bold">Product 2</h3>
  <p>₹800</p>
  <button onclick="buyProduct('Product 2')" class="bg-blue-600 text-white px-3 py-1 mt-2">Buy</button>
</div>

<div class="bg-white p-5 shadow rounded">
  <h3 class="font-bold">Product 3</h3>
  <p>₹1200</p>
  <button onclick="buyProduct('Product 3')" class="bg-blue-600 text-white px-3 py-1 mt-2">Buy</button>
</div>

  </div>
</section><!-- Contact Section --><section id="contact" class="p-10 bg-white">
  <h2 class="text-2xl font-bold text-center">Contact Us</h2>
  <form class="max-w-md mx-auto mt-5">
    <input type="text" placeholder="Your Name" class="w-full p-2 border mb-3" required>
    <input type="email" placeholder="Your Email" class="w-full p-2 border mb-3" required>
    <textarea placeholder="Message" class="w-full p-2 border mb-3" required></textarea>
    <button class="bg-blue-600 text-white px-4 py-2">Send</button>
  </form>
</section><script>
function buyProduct(product) {
  alert(product + ' added to cart!');
}
</script></body>
</html>
