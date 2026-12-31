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

<canvas id="snow-canvas" style="position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;z-index:9999;"></canvas>
<script>
  (function() {
    const canvas = document.getElementById('snow-canvas');
    const ctx = canvas.getContext('2d');
    let width = canvas.width = window.innerWidth;
    let height = canvas.height = window.innerHeight;

    window.addEventListener('resize', () => {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    });

    const snowflakes = [];
    const count = 80; // Количество снежинок
    const color = '#1e6091'; // Тёмно-голубой цвет (можно заменить на #0077b6 или #2b5876)

    for (let i = 0; i < count; i++) {
      snowflakes.push({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 3 + 1.5, // Размер снежинок
        d: Math.random() * count,
        speed: Math.random() * 1 + 0.5 // Скорость падения
      });
    }

    function draw() {
      ctx.clearRect(0, 0, width, height);
      ctx.fillStyle = color;
      ctx.beginPath();
      for (let i = 0; i < count; i++) {
        const f = snowflakes[i];
        ctx.moveTo(f.x, f.y);
        ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2, true);
      }
      ctx.fill();
      update();
      requestAnimationFrame(draw);
    }

    let angle = 0;
    function update() {
      angle += 0.01;
      for (let i = 0; i < count; i++) {
        const f = snowflakes[i];
        f.y += f.speed;
        f.x += Math.sin(angle + f.d) * 0.5;

        if (f.y > height) {
          snowflakes[i] = { x: Math.random() * width, y: -10, r: f.r, d: f.d, speed: f.speed };
        }
      }
    }

    draw();
  })();
</script>
