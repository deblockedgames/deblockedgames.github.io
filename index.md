---
layout: default
title: DeblockedGames - Play Free Online Games
description: Play free online games at DeblockedGames. Browse and enjoy a huge collection of fun games.
---

<script>
  const params = new URLSearchParams(window.location.search);
  const games = [
    {% for game in site.games %}
      { title: {{ game.title | jsonify }}, url: {{ game.url | relative_url | jsonify }}, image: {{ game.image | jsonify }} }{% unless forloop.last %},{% endunless %}
    {% endfor %}
  ];

  function renderGames(filtered, status) {
    const grid = document.querySelector(".game-grid");
    const statusElement = document.querySelector("#search-status");
    grid.innerHTML = "";

    if (filtered.length === 0) {
      grid.innerHTML = "<p>No games found.</p>";
    } else {
      filtered.forEach(game => {
        const card = document.createElement("a");
        card.href = game.url;
        card.className = "game-card";
        card.title = game.title;
        card.innerHTML = `<img src="${game.image}" alt="${game.title}"><div class="game-title">${game.title}</div>`;
        grid.appendChild(card);
      });
    }

    if (status) {
      statusElement.textContent = status;
      statusElement.style.display = "block";
    } else {
      statusElement.style.display = "none";
    }
  }

  if (params.has("query")) {
    const query = params.get("query").trim();
    if (query) {
      const filtered = games.filter(game => game.title.toLowerCase().includes(query.toLowerCase()));
      renderGames(filtered, `Searching for: ${query}`);
    }
  }

  document.querySelectorAll(".category-chip").forEach(button => {
    button.addEventListener("click", () => {
      document.querySelectorAll(".category-chip").forEach(chip => chip.classList.remove("active"));
      button.classList.add("active");
      const category = button.dataset.category;
      if (category === "all") {
        renderGames(games);
      } else {
        const keywords = {
          action: ["stickman", "basket", "terraria", "cattle", "escape"],
          racing: ["road", "crossy", "duck"],
          skill: ["geometry", "flappy", "snake", "mine", "pizzeria"],
          adventure: ["minecraft", "duck", "terraria", "road"]
        }[category];
        renderGames(games.filter(game => keywords.some(keyword => game.title.toLowerCase().includes(keyword))));
      }
    });
  });
</script>

<div class="page-heading">
  <h1 id="popular">Trending Games</h1>
  <div class="game-count"><strong>{{ site.games | size }}</strong> games and counting</div>
</div>

<div class="category-row" aria-label="Game categories">
  <button class="category-chip active" type="button" data-category="all">All</button>
  <button class="category-chip" type="button" data-category="action">Action</button>
  <button class="category-chip" type="button" data-category="racing">Racing</button>
  <button class="category-chip" type="button" data-category="skill">Skill</button>
  <button class="category-chip" type="button" data-category="adventure">Adventure</button>
</div>

<p id="search-status"></p>

<section class="game-grid" aria-label="Games">
  {% for game in site.games %}
    <a href="{{ game.url | relative_url }}" class="game-card" title="{{ game.title }}">
      <img src="{{ game.image }}" alt="{{ game.title }}">
      <div class="game-title">{{ game.title }}</div>
    </a>
  {% endfor %}
</section>
