(() => {
  'use strict';

 
   
  const HOURS = [
    { open: '06:00', close: '13:00' }, // Domingo
    { open: '06:00', close: '21:00' }, // Segunda-feira
    { open: '06:00', close: '21:00' }, // Terça-feira
    { open: '06:00', close: '21:00' }, // Quarta-feira
    { open: '06:00', close: '21:00' }, // Quinta-feira
    { open: '06:00', close: '21:00' }, // Sexta-feira
    { open: '06:00', close: '21:00' }, // Sábado
  ];
  const DAY_NAMES = ['Domingo', 'Segunda-feira', 'Terça-feira', 'Quarta-feira', 'Quinta-feira', 'Sexta-feira', 'Sábado'];
  const DAY_ORDER = [1, 2, 3, 4, 5, 6, 0]; 

  
  const PEAK = [0.15, 0.25, 0.35, 0.30, 0.28, 0.45, 0.85, 1.00, 0.55, 0.30, 0.28, 0.35, 0.60, 0.75, 0.50, 0.20];

  const toMinutes = (t) => { const [h, m] = t.split(':').map(Number); return h * 60 + m; };
  const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  const navToggle = document.getElementById('navToggle');
  const mainNav = document.getElementById('mainNav');
  if (navToggle && mainNav) {
    navToggle.addEventListener('click', () => {
      const isOpen = mainNav.classList.toggle('open');
      navToggle.setAttribute('aria-expanded', String(isOpen));
      navToggle.setAttribute('aria-label', isOpen ? 'Fechar menu' : 'Abrir menu');
    });
    mainNav.querySelectorAll('.nav-link').forEach((link) => {
      link.addEventListener('click', () => {
        mainNav.classList.remove('open');
        navToggle.setAttribute('aria-expanded', 'false');
      });
    });
  }


  const navLinks = Array.from(document.querySelectorAll('.nav-link[data-nav]'));
  const spySections = navLinks
    .map((link) => document.querySelector(link.getAttribute('href')))
    .filter(Boolean);

  if ('IntersectionObserver' in window && spySections.length) {
    const spyObserver = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (!entry.isIntersecting) return;
        const id = `#${entry.target.id}`;
        navLinks.forEach((link) => link.classList.toggle('active', link.getAttribute('href') === id));
      });
    }, { rootMargin: '-40% 0px -55% 0px', threshold: 0 });
    spySections.forEach((section) => spyObserver.observe(section));
  }

  const revealEls = document.querySelectorAll('.reveal');
  if ('IntersectionObserver' in window && !prefersReducedMotion) {
    const revealObserver = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('in-view');
          revealObserver.unobserve(entry.target);
        }
      });
    }, { threshold: 0.12 });
    revealEls.forEach((el) => revealObserver.observe(el));
  } else {
    revealEls.forEach((el) => el.classList.add('in-view'));
  }

 
  const statusPill = document.getElementById('statusPill');
  const statusText = document.getElementById('statusText');
  const hoursToday = document.getElementById('hoursToday');

  function computeStatus() {
    const now = new Date();
    const day = now.getDay();
    const nowMin = now.getHours() * 60 + now.getMinutes();
    const today = HOURS[day];
    const openMin = toMinutes(today.open);
    const closeMin = toMinutes(today.close);

    if (nowMin >= openMin && nowMin < closeMin) {
      return { open: true, text: `Aberto · Fecha às ${today.close}` };
    }
    if (nowMin < openMin) {
      return { open: false, text: `Fechado · Abre hoje às ${today.open}` };
    }
    const nextIdx = (day + 1) % 7;
    return { open: false, text: `Fechado · Abre amanhã às ${HOURS[nextIdx].open}` };
  }

  function renderStatus() {
    const status = computeStatus();
    if (statusPill && statusText) {
      statusPill.classList.toggle('open', status.open);
      statusPill.classList.toggle('closed', !status.open);
      statusText.textContent = status.text;
    }
    if (hoursToday) {
      const today = HOURS[new Date().getDay()];
      hoursToday.textContent = `${today.open} – ${today.close}${status.open ? ' · aberto agora' : ''}`;
    }
  }
  renderStatus();
  setInterval(renderStatus, 60000);


  const hoursTableBody = document.querySelector('#hoursTable tbody');
  if (hoursTableBody) {
    const todayIdx = new Date().getDay();
    hoursTableBody.innerHTML = DAY_ORDER.map((idx) => {
      const d = HOURS[idx];
      const isToday = idx === todayIdx;
      return `<tr class="${isToday ? 'today' : ''}"><td>${DAY_NAMES[idx]}${isToday ? ' · hoje' : ''}</td><td>${d.open} – ${d.close}</td></tr>`;
    }).join('');
  }

  const peakChart = document.getElementById('peakChart');
  const todayNameEl = document.getElementById('todayName');
  if (peakChart) {
    const currentHour = new Date().getHours();
    peakChart.innerHTML = PEAK.map((value, i) => {
      const hour = 6 + i;
      const isNow = hour === currentHour;
      const pct = Math.round(value * 100);
      return `<div class="bar-col${isNow ? ' is-now' : ''}" title="${String(hour).padStart(2, '0')}h — ${pct}% do movimento típico">
        <div class="bar-fill" style="height:${prefersReducedMotion ? pct : 0}%" data-h="${pct}"></div>
      </div>`;
    }).join('');

    requestAnimationFrame(() => {
      peakChart.querySelectorAll('.bar-fill').forEach((bar) => {
        bar.style.height = `${bar.dataset.h}%`;
      });
    });
  }
  if (todayNameEl) {
    todayNameEl.textContent = DAY_NAMES[new Date().getDay()].toLowerCase();
  }


  const pillNote = document.getElementById('pillNote');
  document.querySelectorAll('[data-pill]').forEach((pill) => {
    pill.addEventListener('click', () => {
      document.querySelectorAll('[data-pill]').forEach((p) => p.classList.remove('active'));
      pill.classList.add('active');
      if (pillNote) pillNote.textContent = pill.dataset.note || '';
    });
  });

 
  const menuTabs = document.querySelectorAll('.menu-tab');
  const menuPanels = document.querySelectorAll('.menu-list');
  menuTabs.forEach((tab) => {
    tab.addEventListener('click', () => {
      menuTabs.forEach((t) => { t.classList.remove('active'); t.setAttribute('aria-selected', 'false'); });
      tab.classList.add('active');
      tab.setAttribute('aria-selected', 'true');
      menuPanels.forEach((panel) => {
        panel.hidden = panel.dataset.panel !== tab.dataset.tab;
      });
    });
  });

  
  const filterChips = document.querySelectorAll('.chip[data-filter]');
  const galleryCards = document.querySelectorAll('.gallery-card');
  filterChips.forEach((chip) => {
    chip.addEventListener('click', () => {
      filterChips.forEach((c) => c.classList.remove('active'));
      chip.classList.add('active');
      const filter = chip.dataset.filter;
      galleryCards.forEach((card) => {
        const show = filter === 'tudo' || card.dataset.cat === filter;
        card.classList.toggle('is-hidden', !show);
      });
    });
  });

  
  document.querySelectorAll('[data-like]').forEach((btn) => {
    btn.addEventListener('click', () => {
      const liked = btn.classList.toggle('liked');
      btn.textContent = liked ? '👍 Você curtiu' : '👍 Gostei';
    });
  });

  const moreReviewsBtn = document.getElementById('moreReviewsBtn');
  if (moreReviewsBtn) {
    moreReviewsBtn.addEventListener('click', () => {
      document.querySelectorAll('.extra-review').forEach((card) => { card.hidden = false; });
      moreReviewsBtn.remove();
      showToast('Mais avaliações carregadas');
    });
  }

 
  const shareBtn = document.getElementById('shareBtn');
  if (shareBtn) {
    shareBtn.addEventListener('click', async () => {
      const shareData = {
        title: 'Padaria JD',
        text: 'Padaria JD — Vila Carlina, Mauá. Pão quentinho, feijoada e frango empanado.',
        url: window.location.href,
      };
      if (navigator.share) {
        try { await navigator.share(shareData); } catch (err) { /* usuário cancelou */ }
        return;
      }
      try {
        await navigator.clipboard.writeText(shareData.url);
        showToast('Link copiado para a área de transferência');
      } catch (err) {
        showToast('Não foi possível copiar o link');
      }
    });
  }

  document.querySelectorAll('.share-btn').forEach((btn) => {
    btn.addEventListener('click', () => showToast('Link da avaliação copiado'));
  });

  
  let toastTimer = null;
  function showToast(message) {
    const toast = document.getElementById('toast');
    if (!toast) return;
    toast.textContent = message;
    toast.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => toast.classList.remove('show'), 2600);
  }

  
  const heroVisual = document.getElementById('heroVisual');
  const stampSvg = document.querySelector('.stamp-svg');
  if (heroVisual && stampSvg && !prefersReducedMotion && window.matchMedia('(hover: hover)').matches) {
    heroVisual.addEventListener('mousemove', (e) => {
      const rect = heroVisual.getBoundingClientRect();
      const x = (e.clientX - rect.left) / rect.width - 0.5;
      const y = (e.clientY - rect.top) / rect.height - 0.5;
      stampSvg.style.transform = `rotate(${-8 + x * 10}deg) scale(1.03)`;
    });
    heroVisual.addEventListener('mouseleave', () => {
      stampSvg.style.transform = 'rotate(-8deg)';
    });
  }
})();
