```{=html}
<div id="pw" data-prevent-swipe style="font-size:19px; line-height:1.3">
  <div style="display:flex; gap:22px; align-items:center; flex-wrap:wrap">
    <label>n per group = <b id="pw-nv">99</b>
      <input type="range" id="pw-n" min="5" max="400" step="1" value="99" style="width:200px; vertical-align:middle"></label>
    <label>Real difference = <b id="pw-dv">10</b> mg/dl
      <input type="range" id="pw-d" min="2" max="20" step="1" value="10" style="width:150px; vertical-align:middle"></label>
    <label>SD = <b id="pw-sv">25</b> mg/dl
      <input type="range" id="pw-s" min="10" max="50" step="1" value="25" style="width:150px; vertical-align:middle"></label>
  </div>
  <div style="margin:4px 0">
    Significance level:
    <button type="button" data-a="0.10">10%</button>
    <button type="button" data-a="0.05">5%</button>
    <button type="button" data-a="0.01">1%</button>
    &nbsp; Set n for:
    <button type="button" id="pw-b80">80% power</button>
    <button type="button" id="pw-b90">90% power</button>
  </div>
  <svg id="pw-svg" viewBox="0 0 900 300" style="width:100%; height:auto; display:block" role="img" aria-label="Two bell curves showing alpha, beta and power"></svg>
  <div id="pw-out" style="min-height:3.4em"></div>
  <div style="font-size:15px; color:#555">Two groups of equal size, two-sided test of two means (normal approximation). Blue curve: no real difference. Orange curve: a real difference. Dark blue tails: alpha. Orange fill: power. Grey fill: beta, the chance of missing a real difference.</div>
</div>
<script>
(function () {
  var nl = document.getElementById('pw-n'), dl = document.getElementById('pw-d'), sl = document.getElementById('pw-s');
  var nv = document.getElementById('pw-nv'), dv = document.getElementById('pw-dv'), sv = document.getElementById('pw-sv');
  var svg = document.getElementById('pw-svg'), out = document.getElementById('pw-out');
  if (!nl || !window.SS) { return; }
  var alpha = 0.05;
  var BLUE = '#0072B2', ORANGE = '#D55E00', GREY = '#888', INK = '#222';
  var X0 = -40, X1 = 60, L = 40, R = 860, BASE = 235, H = 170;
  function px(x) { return L + (R - L) * (x - X0) / (X1 - X0); }
  function dens(x, mu, se) { return Math.exp(-0.5 * Math.pow((x - mu) / se, 2)); }
  function py(x, mu, se) { return BASE - H * dens(x, mu, se); }
  function curve(mu, se) {
    var d = '';
    for (var x = X0; x <= X1 + 0.01; x += 0.5) { d += (x === X0 ? 'M' : 'L') + px(x).toFixed(1) + ' ' + py(x, mu, se).toFixed(1); }
    return d;
  }
  function area(mu, se, a, b) {
    a = Math.max(a, X0); b = Math.min(b, X1);
    if (b <= a) { return ''; }
    var d = 'M' + px(a).toFixed(1) + ' ' + BASE;
    for (var x = a; x <= b + 0.001; x += 0.25) { d += 'L' + px(Math.min(x, b)).toFixed(1) + ' ' + py(Math.min(x, b), mu, se).toFixed(1); }
    return d + 'L' + px(b).toFixed(1) + ' ' + BASE + 'Z';
  }
  function txt(x, y, s, anchor, size, fill) {
    return '<text x="' + x + '" y="' + y + '" text-anchor="' + (anchor || 'start') + '" font-size="' + (size || 16) + '" fill="' + (fill || INK) + '">' + s + '</text>';
  }
  function pct(v) { return (v * 100).toFixed(1) + '%'; }
  function draw() {
    var n = +nl.value, D = +dl.value, sd = +sl.value;
    nv.textContent = n; dv.textContent = D; sv.textContent = sd;
    var se = sd * Math.sqrt(2 / n), za = SS.zinv(1 - alpha / 2), crit = za * se;
    var pw = SS.power(D, sd, alpha, n);
    var s = '';
    s += '<line x1="' + L + '" y1="' + BASE + '" x2="' + R + '" y2="' + BASE + '" stroke="' + GREY + '"/>';
    for (var t = -30; t <= 50; t += 10) {
      s += '<line x1="' + px(t) + '" y1="' + BASE + '" x2="' + px(t) + '" y2="' + (BASE + 6) + '" stroke="' + GREY + '"/>';
      s += txt(px(t), BASE + 24, t, 'middle', 14, GREY);
    }
    s += txt((L + R) / 2, BASE + 50, 'Observed difference between the two group means (mg/dl)', 'middle', 16);
    s += '<path d="' + area(D, se, X0, crit) + '" fill="#999" fill-opacity="0.55"/>';
    s += '<path d="' + area(D, se, crit, X1) + '" fill="' + ORANGE + '" fill-opacity="0.35"/>';
    s += '<path d="' + area(0, se, crit, X1) + '" fill="' + BLUE + '" fill-opacity="0.9"/>';
    s += '<path d="' + area(0, se, X0, -crit) + '" fill="' + BLUE + '" fill-opacity="0.9"/>';
    s += '<path d="' + curve(0, se) + '" fill="none" stroke="' + BLUE + '" stroke-width="3"/>';
    s += '<path d="' + curve(D, se) + '" fill="none" stroke="' + ORANGE + '" stroke-width="3"/>';
    s += '<line x1="' + px(crit) + '" y1="40" x2="' + px(crit) + '" y2="' + BASE + '" stroke="' + INK + '" stroke-dasharray="6 4"/>';
    s += txt(px(crit) + 6, 34, 'critical value', 'start', 15);
    s += txt(px(0), 30, 'no real difference', 'middle', 15, BLUE);
    s += txt(px(D) + 50, 62, 'real difference = ' + D, 'start', 15, ORANGE);
    svg.innerHTML = s;
    var n80 = SS.nPerGroup(D, sd, alpha, 0.80), n90 = SS.nPerGroup(D, sd, alpha, 0.90);
    out.innerHTML = '<b>Power = ' + pct(pw) + '</b> &nbsp; (beta = ' + pct(1 - pw) + ', alpha = ' + (alpha * 100) + '%)<br>' +
      'For 80% power you need <b>' + n80 + '</b> per group. For 90% power, <b>' + n90 + '</b> per group.';
    out.setAttribute('data-n80', n80); out.setAttribute('data-n90', n90);
  }
  function setN(v) { nl.value = Math.max(+nl.min, Math.min(+nl.max, v)); draw(); }
  [nl, dl, sl].forEach(function (e) { e.addEventListener('input', draw); });
  var ab = document.querySelectorAll('#pw button[data-a]');
  for (var k = 0; k < ab.length; k++) {
    ab[k].addEventListener('click', function () { alpha = +this.getAttribute('data-a'); draw(); });
  }
  document.getElementById('pw-b80').addEventListener('click', function () { setN(+out.getAttribute('data-n80')); });
  document.getElementById('pw-b90').addEventListener('click', function () { setN(+out.getAttribute('data-n90')); });
  draw();
})();
</script>
```
