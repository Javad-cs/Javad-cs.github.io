---
layout: page
permalink: /languages/
title: languages
nav: true
nav_order: 5
---

<style>
.lang-wrap { display: flex; flex-wrap: wrap; align-items: center; gap: 2rem; margin-top: 1rem; }
.lang-text { flex: 1 1 320px; }
.lang-img { flex: 0 0 300px; max-width: 300px; margin-left: auto; }
.lang-img img { width: 100%; height: auto; border-radius: 8px; }

.lang-photos {
  flex: 1 1 400px;
  max-width: 460px;
  min-width: 0;
  margin-left: auto;
}

.lang-stage {
  position: relative;
  width: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.lang-stage.is-interactive {
  display: block;
  aspect-ratio: 1 / 1.18;
  overflow: hidden;
}

.lang-photo {
  position: relative;
  display: block;
  padding: 0;
  border: 0;
  border-radius: 9px;
  background: transparent;
  box-shadow: 0 5px 15px rgba(0,0,0,.22);
  overflow: hidden;
  cursor: grab;
  user-select: none;
  touch-action: none;
}

.is-interactive .lang-photo {
  position: absolute;
  top: 0;
  left: 0;
  width: 42%;
  will-change: transform;
}

.is-interactive .lang-photo:nth-child(3) {
  width: 44%;
}

.lang-photo img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 1;
  object-fit: contain;
  pointer-events: none;
}

.lang-photo:focus-visible {
  outline: 2px solid var(--global-theme-color);
  outline-offset: 3px;
}

.lang-photo-caption {
  display: none;
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 18px 8px 10px;
  background: linear-gradient(transparent, rgba(0,0,0,.9));
  color: white;
  font-size: .8rem;
  line-height: 1.4;
  text-align: center;
  pointer-events: none;
}

.lang-photo[aria-pressed="true"] .lang-photo-caption {
  display: block;
}

.lang-gallery-controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: .75rem;
  opacity: .65;
  margin-top: 8px;
}

.lang-reset {
  border: 0;
  background: none;
  color: inherit;
  cursor: pointer;
  font: inherit;
  padding: 4px;
}

.lang-reset:hover {
  opacity: .8;
  text-decoration: underline;
}

@media (max-width: 700px) {
  .lang-photos {
    flex-basis: 100%;
    margin: 0 auto;
  }
}


@media (min-width: 768px) {
  .lang-wide-gallery {
    position: relative;
    display: block;
    min-height: 540px;
    padding-bottom: 40px;
    isolation: isolate;
  }

  .lang-wide-gallery .lang-text {
    position: relative;
    z-index: 2;
    width: 44%;
    padding: 8px 14px 8px 0;
    border-radius: 8px;
    background: transparent;
    pointer-events: none;
  }

  .lang-wide-gallery .lang-text a {
    pointer-events: auto;
  }

  .lang-wide-gallery .lang-photos {
    position: static;
    width: 100%;
    max-width: none;
    margin: 0;
  }

  .lang-wide-gallery .lang-stage.is-interactive {
    position: absolute;
    top: var(--lang-stage-top, 0px);
    left: 0;
    right: 0;
    bottom: 36px;
    width: 100%;
    aspect-ratio: auto;
    z-index: 1;
  }

  .lang-wide-gallery .is-interactive .lang-photo {
    width: min(24%, 220px);
  }

  .lang-wide-gallery .is-interactive .lang-photo:nth-child(3) {
    width: min(26%, 235px);
  }

  .lang-wide-gallery .lang-gallery-controls {
    position: absolute;
    bottom: 0;
    right: 0;
    width: 48%;
    z-index: 3;
  }

  .lang-floating-header {
    position: relative;
    z-index: 3;
    pointer-events: none;
  }

  .lang-floating-header h1 {
    width: fit-content;
    background: color-mix(
      in srgb, var(--global-bg-color) 88%, transparent
    );
  }
}

</style>

<div class="lang-wrap">
  <div class="lang-text">
    <p>Life can get quite repetitive if you always stick to the main plot. That's why I enjoy exploring occasional detours along the way, and learning languages has been a pleasant side effect. Here are the languages I speak:</p>
    <ul>
      <li><strong>Azerbaijani</strong> - Native</li>
      <li><strong>English</strong> - Native fluency</li>
      <li><strong>Russian</strong> - Native fluency</li>
      <li><strong>Turkish</strong> - Advanced</li>
    </ul>
    <p> Currently learning Korean and Spanish.</p>
  </div>
  <div class="lang-photos">
  <div class="lang-stage" id="lang-stage">

    <button class="lang-photo" type="button"
            aria-label="Breakdance performance" aria-pressed="false">
      <img src="{{ '/assets/img/languages/breakdance_performance.jpg' | relative_url }}" alt="Breakdance performance" draggable="false">
      <span class="lang-photo-caption">Breaking with Lunatic at KAIST. The only international in our crew.</span>
    </button>

    <button class="lang-photo" type="button"
            aria-label="Elephant" aria-pressed="false">
      <img src="{{ '/assets/img/languages/elephant.jpg' | relative_url }}" alt="Elephant" draggable="false">
      <span class="lang-photo-caption">A 12-day reunion in Thailand with my Spanish mates from TU Berlin. The elephant is a paid actor.</span>
    </button>

    <button class="lang-photo" type="button"
            aria-label="Food festival" aria-pressed="false">
      <img src="{{ '/assets/img/languages/food_fest.jpg' | relative_url }}" alt="Food festival" draggable="false">
      <span class="lang-photo-caption">Representing Azerbaijan at KAIST&#x27;s food festival. Atlama, bozbash, dolma, qurab and plov.</span>
    </button>

    <button class="lang-photo" type="button"
            aria-label="Hiking" aria-pressed="false">
      <img src="{{ '/assets/img/languages/hiking.jpg' | relative_url }}" alt="Hiking" draggable="false">
      <span class="lang-photo-caption">Somewhere around Daedunsan with a fraction of our hiking group.</span>
    </button>

    <button class="lang-photo" type="button"
            aria-label="International dinner" aria-pressed="false">
      <img src="{{ '/assets/img/languages/international_dinner.jpg' | relative_url }}" alt="International dinner" draggable="false">
      <span class="lang-photo-caption">International dinner with my dorm floor in Berlin. We cooked, ate, laughed and cleaned.</span>
    </button>

  </div>

  <div class="lang-gallery-controls">
    <span>Drag, throw, or click the photos</span>
    <button class="lang-reset" id="lang-reset" type="button">
      ↻ Reset
    </button>
  </div>
</div>
</div>


<script>
(function () {
  const stage = document.getElementById('lang-stage');
  const reset = document.getElementById('lang-reset');

  if (!stage || !reset) return;

  const reducedMotion = window.matchMedia(
    '(prefers-reduced-motion: reduce)'
  );

  const positions = [
    [0.04, 0.02, -6],
    [0.96, 0.07,  5],
    [0.50, 0.49, -3],
    [0.03, 0.96,  4],
    [0.97, 0.99, -5]
  ];

  const cards = Array.from(
    stage.querySelectorAll('.lang-photo')
  ).map((el, i) => ({
    el,
    x: 0,
    y: 0,
    vx: 0,
    vy: 0,
    angle: positions[i][2],
    phase: i * 1.7
  }));

  stage.classList.add('is-interactive');

  const wrap = stage.closest('.lang-wrap');
  const textPanel = wrap.querySelector('.lang-text');
  const desktop = window.matchMedia('(min-width: 768px)');

  const header =
    wrap.closest('.post')?.querySelector('.post-header') ||
    document.querySelector('header.post-header');

  wrap.classList.add('lang-wide-gallery');

  if (header) {
    header.classList.add('lang-floating-header');
  }

  function syncStageTop() {
    const offset = desktop.matches && header
      ? Math.min(
          0,
          header.getBoundingClientRect().top -
          wrap.getBoundingClientRect().top
        )
      : 0;

    wrap.style.setProperty('--lang-stage-top', offset + 'px');
  }

  let active = null;
  let topLayer = cards.length;
  let last = performance.now();

  function bounds(card) {
    const pad = 12;

    return {
      minX: pad,
      minY: pad,
      maxX: Math.max(
        pad, stage.clientWidth - card.el.offsetWidth - pad
      ),
      maxY: Math.max(
        pad, stage.clientHeight - card.el.offsetHeight - pad
      )
    };
  }

  function render(card, time) {
    const floating =
      reducedMotion.matches || active?.card === card
        ? 0
        : Math.sin(time / 1800 + card.phase) * 4;

    card.el.style.transform =
      `translate(${card.x}px, ${card.y + floating}px) ` +
      `rotate(${card.angle}deg)`;
  }

  function resetPositions() {
    syncStageTop();
    active = null;
    topLayer = cards.length;

    cards.forEach((card, i) => {
      const b = bounds(card);
      const [px, py] = positions[i];

      const startX = desktop.matches
        ? Math.min(
            b.maxX,
            Math.max(
              b.minX,
              textPanel.getBoundingClientRect().right -
              stage.getBoundingClientRect().left + 12
            )
          )
        : b.minX;

      const startY = desktop.matches
        ? Math.min(b.maxY, Math.max(b.minY, -stage.offsetTop + 12))
        : b.minY;

      card.x = startX + px * (b.maxX - startX);
      card.y = startY + py * (b.maxY - startY);
      card.vx = 0;
      card.vy = 0;

      card.el.style.zIndex = i + 1;
      card.el.style.cursor = 'grab';
      card.el.setAttribute('aria-pressed', 'false');

      render(card, performance.now());
    });
  }

  function toggleCaption(card) {
    const visible =
      card.el.getAttribute('aria-pressed') === 'true';

    card.el.setAttribute('aria-pressed', String(!visible));
  }

  cards.forEach(card => {
    const el = card.el;

    el.addEventListener('pointerdown', e => {
      if (active || e.button !== 0) return;

      el.setPointerCapture(e.pointerId);
      el.style.cursor = 'grabbing';
      el.style.zIndex = ++topLayer;

      card.vx = 0;
      card.vy = 0;

      active = {
        card,
        id: e.pointerId,
        x: e.clientX,
        y: e.clientY,
        startX: e.clientX,
        startY: e.clientY,
        time: performance.now(),
        moved: false
      };
    });

    el.addEventListener('pointermove', e => {
      if (!active || active.card !== card ||
          active.id !== e.pointerId) return;

      const now = performance.now();
      const dt = Math.max(8, now - active.time);

      const dx = e.clientX - active.x;
      const dy = e.clientY - active.y;

      const b = bounds(card);

      card.x = Math.max(
        b.minX, Math.min(b.maxX, card.x + dx)
      );

      card.y = Math.max(
        b.minY, Math.min(b.maxY, card.y + dy)
      );

      card.vx = Math.max(-1200, Math.min(1200, dx / dt * 1000));
      card.vy = Math.max(-1200, Math.min(1200, dy / dt * 1000));

      if (Math.hypot(
        e.clientX - active.startX,
        e.clientY - active.startY
      ) > 5) {
        active.moved = true;
      }

      active.x = e.clientX;
      active.y = e.clientY;
      active.time = now;
    });

    function release(e) {
      if (!active || active.card !== card ||
          active.id !== e.pointerId) return;

      if (!active.moved && e.type === 'pointerup') {
        toggleCaption(card);
      }

      if (!active.moved ||
          e.type === 'pointercancel' ||
          reducedMotion.matches ||
          performance.now() - active.time > 100) {
        card.vx = 0;
        card.vy = 0;
      }

      el.style.cursor = 'grab';
      active = null;
    }

    el.addEventListener('pointerup', release);
    el.addEventListener('pointercancel', release);

    el.addEventListener('click', e => {
      if (e.detail === 0) toggleCaption(card);
    });
  });

  function animate(now) {
    const dt = Math.min(0.033, (now - last) / 1000);
    last = now;

    cards.forEach(card => {
      if (active?.card !== card) {
        const b = bounds(card);

        if (reducedMotion.matches) {
          card.vx = 0;
          card.vy = 0;
        }

        card.x += card.vx * dt;
        card.y += card.vy * dt;

        if (card.x < b.minX || card.x > b.maxX) {
          card.x = Math.max(b.minX, Math.min(b.maxX, card.x));
          card.vx *= -0.65;
        }

        if (card.y < b.minY || card.y > b.maxY) {
          card.y = Math.max(b.minY, Math.min(b.maxY, card.y));
          card.vy *= -0.65;
        }

        const friction = Math.pow(0.22, dt);

        card.vx *= friction;
        card.vy *= friction;

        if (Math.abs(card.vx) < 1) card.vx = 0;
        if (Math.abs(card.vy) < 1) card.vy = 0;
      }

      render(card, now);
    });

    requestAnimationFrame(animate);
  }

  reset.addEventListener('click', resetPositions);

  resetPositions();

  new ResizeObserver(resetPositions).observe(stage);
  window.addEventListener('resize', resetPositions);

  requestAnimationFrame(animate);
})();
</script>
