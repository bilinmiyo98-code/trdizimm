kastrend-site/
├── index.html
├── style.css
├── script.js
└── images/
      ├── batman.jpg
      ├── stranger.jpg
      └── dune.jpg 
      <!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KasTrend - Dizi & Film</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>KasTrend</h1>
  </header>

  <main>
    <div id="movies-container">
      <!-- Filmler JS ile buraya eklenecek -->
    </div>
  </main>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  background-color: #111;
  color: #fff;
  margin: 0;
  padding: 0;
}

header {
  background-color: #222;
  padding: 20px;
  text-align: center;
  font-size: 2rem;
}

#movies-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 15px;
  padding: 20px;
}

.movie-card {
  background-color: #333;
  border-radius: 10px;
  overflow: hidden;
  text-align: center;
  transition: transform 0.2s;
}

.movie-card:hover {
  transform: scale(1.05);
}

.movie-card img {
  width: 100%;
}

.movie-card h3 {
  margin: 10px 0;
}const movies = [
  { title: "The Batman", img: "images/batman.jpg" },
  { title: "Stranger Things", img: "images/stranger.jpg" },
  { title: "Dune", img: "images/dune.jpg" }
];

const container = document.getElementById("movies-container");

movies.forEach(movie => {
  const card = document.createElement("div");
  card.className = "movie-card";
  card.innerHTML = `<img src="${movie.img}" alt="${movie.title}"><h3>${movie.title}</h3>`;
  container.appendChild(card);
});
