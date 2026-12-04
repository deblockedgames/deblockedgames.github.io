---
layout: default
title: DeblockedGames - Play Free Online Games
description: Play free online games at DeblockedGames. Browse and enjoy a huge collection of fun games.
---

<div class="page-heading">
  <h1 id="popular">Trending Games</h1>
  <div class="game-count"><strong>{{ site.games | size }}</strong> games and counting</div>
</div>

<div class="category-row" aria-label="Game categories">
  <button class="category-chip active" type="button" data-category="all">All</button>
  <button class="category-chip" type="button" data-category="popular">🔥 Popular</button>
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

<script>
  const games = [
    {% for game in site.games %}
      { title: {{ game.title | jsonify }}, url: {{ game.url | relative_url | jsonify }}, image: {{ game.image | jsonify }} }{% unless forloop.last %},{% endunless %}
    {% endfor %}
  ];
  const categoryKeywords = {
    action: ["basketball", "cattle", "escape", "stickman", "terraria"],
    racing: ["crossy", "road", "dino", "duck life"],
    skill: ["geometry", "flappy", "snake", "minesweeper", "pizzeria", "hook"],
    adventure: ["minecraft", "duck life", "terraria", "cattle"]
  };
  const categoryNames = {
    all: "Trending Games",
    popular: "Popular Games",
    action: "Action Games",
    racing: "Racing Games",
    skill: "Skill Games",
    adventure: "Adventure Games"
  };
  const params = new URLSearchParams(window.location.search);
  const searchInput = document.querySelector('.search-bar input[name="query"]');
  const searchForm = document.querySelector('.search-bar form');
  const gameGrid = document.querySelector(".game-grid");
  const searchStatus = document.querySelector("#search-status");
  const pageHeading = document.querySelector(".page-heading h1");
  let activeCategory = categoryNames[params.get("category")] ? params.get("category") : "all";
  let searchQuery = params.get("query") || "";

  function renderGames() {
    const query = searchQuery.trim().toLocaleLowerCase();
    let filtered = games;

    if (activeCategory === "popular") {
      filtered = filtered.slice(0, 18);
    } else if (activeCategory !== "all") {
      const keywords = categoryKeywords[activeCategory] || [];
      filtered = filtered.filter(game =>
        keywords.some(keyword => game.title.toLocaleLowerCase().includes(keyword))
      );
    }

    if (query) {
      filtered = filtered.filter(game => game.title.toLocaleLowerCase().includes(query));
    }

    gameGrid.replaceChildren();
    if (filtered.length === 0) {
      const emptyMessage = document.createElement("p");
      emptyMessage.textContent = "No games found. Try another search or category.";
      gameGrid.appendChild(emptyMessage);
    } else {
      filtered.forEach(game => {
        const card = document.createElement("a");
        card.href = game.url;
        card.className = "game-card";
        card.title = game.title;

        const image = document.createElement("img");
        image.src = game.image;
        image.alt = game.title;
        const title = document.createElement("div");
        title.className = "game-title";
        title.textContent = game.title;

        card.append(image, title);
        gameGrid.appendChild(card);
      });
    }

    pageHeading.textContent = categoryNames[activeCategory];
    document.querySelectorAll(".category-chip").forEach(chip => {
      chip.classList.toggle("active", chip.dataset.category === activeCategory);
    });
    document.querySelectorAll(".sidebar-nav .nav-item[data-category]").forEach(item => {
      item.classList.toggle("active", item.dataset.category === activeCategory);
    });

    const messages = [];
    if (query) messages.push(`Search: ${searchQuery.trim()}`);
    if (activeCategory !== "all") messages.push(categoryNames[activeCategory]);
    searchStatus.textContent = messages.join(" · ");
    searchStatus.style.display = messages.length ? "block" : "none";
  }

  function updateUrl() {
    const url = new URL(window.location.href);
    url.search = "";
    if (searchQuery.trim()) url.searchParams.set("query", searchQuery.trim());
    if (activeCategory !== "all") url.searchParams.set("category", activeCategory);
    window.history.replaceState({}, "", url);
  }

  searchInput.value = searchQuery;
  searchInput.addEventListener("input", () => {
    searchQuery = searchInput.value;
    updateUrl();
    renderGames();
  });
  searchForm.addEventListener("submit", event => {
    event.preventDefault();
    searchQuery = searchInput.value;
    updateUrl();
    renderGames();
  });

  document.querySelectorAll(".category-chip").forEach(button => {
    button.addEventListener("click", () => {
      activeCategory = button.dataset.category;
      updateUrl();
      renderGames();
    });
  });
  document.querySelectorAll(".sidebar-nav .nav-item[data-category]").forEach(item => {
    item.addEventListener("click", event => {
      event.preventDefault();
      activeCategory = item.dataset.category;
      updateUrl();
      renderGames();
    });
  });

  renderGames();
</script>
