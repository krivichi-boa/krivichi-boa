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
  .snowflake-container {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none; /* Позволяет кликать сквозь снежинки */
    z-index: 9999;
    overflow: hidden;
  }

  .snowflake {
    position: absolute;
    top: -10%;
    color: #1e90ff; /* Тёмно-голубой цвет (DodgerBlue) */
    user-select: none;
    animation: fall linear forwards;
  }

  @keyframes fall {
    0% {
      transform: translateY(0) rotate(0deg);
    }
    100% {
      transform: translateY(115vh) rotate(360deg);
    }
  }
</style>

<div class="snowflake-container" id="snow-container"></div>

<script>
  const container = document.getElementById('snow-container');
  const snowSymbols = ['❄', '❅', '❆','С рождеством и Новым годом!']; // Варианты снежинок (можно оставить только '❄')

  function createSnowflake() {
    const snowflake = document.createElement('div');
    snowflake.classList.add('snowflake');
    
    // Выбираем символ
    snowflake.innerText = snowSymbols[Math.floor(Math.random() * snowSymbols.length)];
    
    // Случайная позиция по горизонтали, размер и прозрачность
    snowflake.style.left = Math.random() * 100 + 'vw';
    snowflake.style.fontSize = (Math.random() * 15 + 12) + 'px'; // от 12px до 27px
    snowflake.style.opacity = Math.random() * 0.6 + 0.4; // от 0.4 до 1.0
    
    // Случайная скорость падения (от 5 до 12 секунд)
    const duration = Math.random() * 7 + 5;
    snowflake.style.animationDuration = duration + 's';
    
    container.appendChild(snowflake);

    // Удаляем снежинку после завершения падения, чтобы не нагружать страницу
    setTimeout(() => {
      snowflake.remove();
    }, duration * 1000);
  }

  // Создаём новую снежинку каждые 250 миллисекунд
  setInterval(createSnowflake, 120);
</script>
