---
layout: home
title: "Сайт Белорусского Общества Аквариумистов"
excerpt: "Сайт аквариумиста: заметки о запуске, уходе за рыбками, живых растениях и подводном мире Беларуси."
author_profile: true
---

Приветствуем вас в блоге **Белорусского общества аквариумистов**! 

Это уютный электронный портал, созданный исключительно для души и хобби. Здесь публикуются личные заметки, хроники запуска домашних аквариумов, наблюдения за поведением рыбок, креветок и улиток, а также эксперименты с аквариумными растениями (травниками) в условиях белорусских регионов.

### Последние записи в блоге:

<style>
  /* 1. Скрываем английский заголовок Recent Posts */
  .archive__subtitle, .page__header {
    display: none !important;
  }
  
  /* 2. Скрываем английское слово Updated в статьях */
  .page__meta-label {
    display: none !important;
  }

  /* 3. СКРЫВАЕМ ТОЛЬКО АНГЛИЙСКУЮ НАДПИСЬ И КНОПКУ FOLLOW */
  .author__urls-wrapper button, 
  .author__urls-wrapper .btn,
  .author__urls-wrapper h3 {
    display: none !important;
  }
   /* 4. СКРЫВАЕМ КНОПКИ НАВИГАЦИИ PREVIOUS И NEXT В СТАТЬЯХ */
  .initialism, .page__nav {
    display: none !important;
  }
</style>


<style>
  :root {
    --wind: 45vw; /* Усиленная начальная сила ветра */
  }
  .snowflake-container {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 9999;
    overflow: hidden;
  }
  .snowflake {
    position: absolute;
    top: -10%;
    color: #1e90ff; /* Тёмно-голубой цвет (DodgerBlue) */
    user-select: none;
    will-change: transform;
    animation: fall linear forwards;
  }
  @keyframes fall {
    0% {
      transform: translate(0, 0) rotate(0deg);
    }
    100% {
      /* Сильный сдвиг по горизонтали и более быстрое вращение */
      transform: translate(var(--wind), 115vh) rotate(1080deg);
    }
  }
</style>

<div class="snowflake-container" id="snow-container"></div>

<script>
  const container = document.getElementById('snow-container');
  const snowSymbols = ['❄', '❅', '❆'];
  const maxSnowflakes = 140; // Увеличено количество снежинок для плотной метели
  let currentWind = 45;
  let targetWind = 45;

  // Каждые 3 секунды задаём новый мощный порыв ветра (от -75vw влево до +75vw вправо)
  setInterval(() => {
    targetWind = Math.floor(Math.random() * 151) - 75;
  }, 3000);

  // Чуть более резкая смена порывов (0.05 вместо 0.03)
  function updateWind() {
    currentWind += (targetWind - currentWind) * 0.03;
    document.documentElement.style.setProperty('--wind', currentWind.toFixed(2) + 'vw');
    requestAnimationFrame(updateWind);
  }
  updateWind();

  function createSnowflake() {
    if (container.children.length >= maxSnowflakes) return;

    const snowflake = document.createElement('div');
    snowflake.classList.add('snowflake');
    snowflake.innerText = snowSymbols[Math.floor(Math.random() * snowSymbols.length)];

    // Расширенный запас по бокам (от -75vw до 175vw), чтобы при сильном ветре не было пустот
    snowflake.style.left = (Math.random() * 250 - 75) + 'vw';
    snowflake.style.fontSize = (Math.random() * 14 + 10) + 'px';
    snowflake.style.opacity = Math.random() * 0.7 + 0.3;

    // При сильном порыве снег несётся почти горизонтально и очень быстро
    const windSpeedBoost = Math.abs(currentWind) * 0.015;
    const duration = Math.max(0.7, (Math.random() * 9.6 + 9.5) - windSpeedBoost);
    snowflake.style.animationDuration = duration + 's';

    container.appendChild(snowflake);

    setTimeout(() => {
      snowflake.remove();
    }, duration * 1000);
  }

  // Частый спавн снежинок (каждые 15 мс)
  setInterval(createSnowflake, 300);
</script>

