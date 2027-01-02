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
  #winter-canvas {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 9999;
  }
</style>

<canvas id="winter-canvas"></canvas>

<script>
(function() {
  const canvas = document.getElementById('winter-canvas');
  const ctx = canvas.getContext('2d');

  let width = canvas.width = window.innerWidth;
  let height = canvas.height = window.innerHeight;

  // Настройки сугробов
  const colWidth = 4; // Ширина колонки сугроба в пикселях
  let cols = Math.ceil(width / colWidth);
  let snowPile = new Float32Array(cols);
  const maxSnowHeight = 90; // Максимальная высота сугроба (в пикселях)

  // Настройки трактора
  const tractor = {
    x: -140,
    width: 110,
    height: 60,
    speed: 2.2,
    active: false,
    triggerHeight: 45 // Высота сугроба, при которой выезжает трактор
  };

  // Настройки снежинок
  const flakes = [];
  const maxFlakes = 110;
  const symbols = ['❄', '❅', '❆'];
  let wind = 0.5;
  let targetWind = 0.5;

  // Меняем порывы ветра каждые 4 секунды
  setInterval(() => {
    targetWind = (Math.random() - 0.5) * 4;
  }, 4000);

  window.addEventListener('resize', () => {
    width = canvas.width = window.innerWidth;
    height = canvas.height = window.innerHeight;
    cols = Math.ceil(width / colWidth);
    snowPile = new Float32Array(cols);
  });

  function createFlake() {
    return {
      x: Math.random() * (width + 200) - 100,
      y: -20,
      size: Math.random() * 14 + 10,
      speedY: Math.random() * 2 + 1.5,
      symbol: symbols[Math.floor(Math.random() * symbols.length)],
      angle: Math.random() * Math.PI * 2,
      spin: (Math.random() - 0.5) * 0.05,
      opacity: Math.random() * 0.5 + 0.5
    };
  }

  // Начальное заполнение снежинками
  for (let i = 0; i < maxFlakes; i++) {
    const f = createFlake();
    f.y = Math.random() * height;
    flakes.push(f);
  }

  // Плавное сглаживание сугробов, чтобы не было острых пиков
  function smoothSnow() {
    for (let i = 1; i < cols - 1; i++) {
      const diffLeft = snowPile[i] - snowPile[i - 1];
      if (diffLeft > 3) {
        snowPile[i] -= diffLeft * 0.25;
        snowPile[i - 1] += diffLeft * 0.25;
      }
      const diffRight = snowPile[i] - snowPile[i + 1];
      if (diffRight > 3) {
        snowPile[i] -= diffRight * 0.25;
        snowPile[i + 1] += diffRight * 0.25;
      }
    }
  }

  // Отрисовка трактора с отвалом
  function drawTractor(x, y) {
    ctx.save();
    ctx.translate(x, y);

    // Снежный вал перед ковшом
    ctx.fillStyle = '#e0f2fe';
    ctx.beginPath();
    ctx.arc(102, 52, 16, Math.PI, 0);
    ctx.fill();

    // Ковш (отвал) спереди
    ctx.fillStyle = '#f59e0b';
    ctx.beginPath();
    ctx.moveTo(85, 30);
    ctx.quadraticCurveTo(105, 45, 95, 60);
    ctx.lineTo(82, 60);
    ctx.closePath();
    ctx.fill();
    ctx.strokeStyle = '#b45309';
    ctx.lineWidth = 2;
    ctx.stroke();

    // Крепление ковша
    ctx.fillStyle = '#334155';
    ctx.fillRect(68, 45, 18, 6);

    // Корпус трактора (капот)
    ctx.fillStyle = '#0284c7'; // Синий корпус
    ctx.fillRect(42, 26, 36, 22);

    // Выхлопная труба и дымок
    ctx.fillStyle = '#1e293b';
    ctx.fillRect(64, 12, 5, 14);
    ctx.fillStyle = 'rgba(148, 163, 184, 0.5)';
    ctx.beginPath();
    ctx.arc(60 - (Date.now() % 400) * 0.04, 8 - (Date.now() % 400) * 0.02, 5, 0, Math.PI * 2);
    ctx.fill();

    // Кабина
    ctx.fillStyle = '#0369a1';
    ctx.fillRect(14, 8, 30, 36);
    // Окно кабины
    ctx.fillStyle = '#bae6fd';
    ctx.fillRect(19, 13, 20, 16);

    // Мигалка на крыше
    const blink = Math.floor(Date.now() / 250) % 2 === 0;
    ctx.fillStyle = blink ? '#f97316' : '#fed7aa';
    ctx.beginPath();
    ctx.arc(29, 5, 4, 0, Math.PI * 2);
    ctx.fill();

    // Заднее большое колесо
    ctx.fillStyle = '#0f172a';
    ctx.beginPath();
    ctx.arc(24, 48, 15, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#94a3b8';
    ctx.beginPath();
    ctx.arc(24, 48, 6, 0, Math.PI * 2);
    ctx.fill();

    // Переднее колесо
    ctx.fillStyle = '#0f172a';
    ctx.beginPath();
    ctx.arc(66, 52, 11, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#94a3b8';
    ctx.beginPath();
    ctx.arc(66, 52, 4, 0, Math.PI * 2);
    ctx.fill();

    ctx.restore();
  }

  function animate() {
    ctx.clearRect(0, 0, width, height);

    // Плавное изменение ветра
    wind += (targetWind - wind) * 0.02;

    // 1. Обновляем и рисуем снежинки
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';

    let maxCurrentPile = 0;

    for (let i = 0; i < flakes.length; i++) {
      const f = flakes[i];
      f.x += wind + Math.sin(f.angle) * 0.5;
      f.y += f.speedY;
      f.angle += f.spin;

      // Возврат при улёте за боковые границы
      if (f.x > width + 50) f.x = -50;
      if (f.x < -50) f.x = width + 50;

      // Проверка столкновения с сугробом
      const colIndex = Math.floor(f.x / colWidth);
      const pileHeight = (colIndex >= 0 && colIndex < cols) ? snowPile[colIndex] : 0;

      if (f.y >= height - pileHeight) {
        if (colIndex >= 0 && colIndex < cols && snowPile[colIndex] < maxSnowHeight) {
          snowPile[colIndex] += 1.8; // Наращиваем сугроб
        }
        flakes[i] = createFlake();
        continue;
      }

      // Рисуем снежинку (тёмно-голубой цвет)
      ctx.save();
      ctx.translate(f.x, f.y);
      ctx.rotate(f.angle);
      ctx.globalAlpha = f.opacity;
      ctx.fillStyle = '#1e6091';
      ctx.font = `${f.size}px sans-serif`;
      ctx.fillText(f.symbol, 0, 0);
      ctx.restore();
    }

    smoothSnow();

    // 2. Рисуем сугробы
    ctx.fillStyle = '#e0f2fe'; // Светло-голубой оттенок снега, заметный на белом фоне
    ctx.strokeStyle = '#7dd3fc';
    ctx.lineWidth = 1.5;

    ctx.beginPath();
    ctx.moveTo(0, height);
    for (let i = 0; i < cols; i++) {
      if (snowPile[i] > maxCurrentPile) maxCurrentPile = snowPile[i];
      ctx.lineTo(i * colWidth, height - snowPile[i]);
    }
    ctx.lineTo(width, height);
    ctx.closePath();
    ctx.fill();
    ctx.stroke();

    // 3. Логика и отрисовка трактора
    if (!tractor.active && maxCurrentPile >= tractor.triggerHeight) {
      tractor.active = true;
      tractor.x = -130;
    }

    if (tractor.active) {
      tractor.x += tractor.speed;

      // Счищаем снег перед ковшом трактора
      const plowFront = tractor.x + 100;
      const startCol = Math.max(0, Math.floor((tractor.x + 10) / colWidth));
      const endCol = Math.min(cols - 1, Math.floor(plowFront / colWidth));

      for (let c = startCol; c <= endCol; c++) {
        snowPile[c] = Math.max(0, snowPile[c] - 4);
      }

      drawTractor(tractor.x, height - 62);

      // Когда трактор проехал весь экран, прячем его до следующего снегопада
      if (tractor.x > width + 50) {
        tractor.active = false;
      }
    }

    requestAnimationFrame(animate);
  }

  animate();
})();
</script>


