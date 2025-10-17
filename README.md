git clone https://github.com/your-username/my-website.git
cd my-website
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Travel Journal</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; }
    header { background: #333; color: white; padding: 1rem; text-align: center; }
    nav { background: #555; }
    nav a { color: white; margin: 0.5rem; text-decoration: none; }
    .container { padding: 1rem; }
    .place { margin-bottom: 2rem; }
    .place img { max-width: 100%; height: auto; display: block; margin-top: 0.5rem; }
  </style>
</head>
<body>
  <header>
    <h1>My Travel Journal</h1>
  </header>
  <nav>
    <a href="#japan">Japan</a> |
    <a href="#bali">Bali (Indonesia)</a> |
    <a href="#malaysia">Malaysia</a>
  </nav>
  <div class="container">
    <section id="japan">
      <h2>Japan</h2>
      <div class="place">
        <h3>Tokyo</h3>
        <p>
          Tokyo is the second favorite place after kyoto, the view is beautiful and I really like the food. However, it's not really my favorite one because it's too crowded.
        </p>
        <img src="https://upload.wikimedia.org/wikipedia/commons/1/14/Tokyo_Tower_and_around_Skyscrapers.jpg" alt="Tokyo">
      </div>
      <div class="place">
        <h3>Kyoto</h3>
        <p>
          Kyoto is the best one so far. I like the view, the food, and the weather too.
        <img src="https://upload.wikimedia.org/wikipedia/commons/4/49/Kiyomizudera_in_Kyoto.jpg" alt="Kyoto">
      </div>
      <div class="place">
        <h3>Osaka</h3>
        <p>
          Osaka is the least favorite place. Even though for me it's not really bad, but when it's snowy, it's so cold.
        </p>
        <img src="https://upload.wikimedia.org/wikipedia/commons/8/87/Osaka_Castle_and_moat.jpg" alt="Osaka">
      </div>
    </section>
    <section id="bali">
      <h2>Bali (Indonesia)</h2>
      <div class="place">
        <h3>Ubud</h3>
        <p>
          I really love this place. The view is so pretty at the point I thought I was inside the fantasy world. The locals are friendly and kind too. In My Opinion, this is the best place in Bali 
        </p>
        <img src="https://upload.wikimedia.org/wikipedia/commons/d/d1/Ubud_temple_Bali.jpg" alt="Ubud">
      </div>
    </section>
    <section id="malaysia">
      <h2>Malaysia</h2>
      <div class="place">
        <h3>Genting Highlands</h3>
        <p>
          For me, Genting Highland is really cold. Especially when it's rainy. I've used 2 layers of jacket and still feel cold.
        </p>
        <img src="https://upload.wikimedia.org/wikipedia/commons/9/9f/Genting_Skyway.jpg" alt="Genting Highlands">
      </div>
      <div class="place">
        <h3>Penang</h3>
        <p>
          I've visited this for three times and I love this place! Especially the street food. However, no offense but I think the locals there aren't as friendly as the other country i've visited.
        <img src="https://upload.wikimedia.org/wikipedia/commons/2/28/George_Town_Penang.jpg" alt="Penang">
      </div>
      <div class="place">
        <h3>Kuala Lumpur</h3>
        <p>
         This place is my least favorite. The food is good, the locals are much more friendly than Penang, but I don't like the hotel experience. 
        </p>
