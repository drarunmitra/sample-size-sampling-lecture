```{=html}
<div id="prec" data-prevent-swipe style="font-size:20px; line-height:1.3">
  <div style="display:flex; gap:28px; align-items:center; flex-wrap:wrap">
    <label>Sample size n = <b id="prec-nv">400</b>
      <input type="range" id="prec-n" min="0" max="17" step="1" value="11" style="width:260px; vertical-align:middle"></label>
    <label>True prevalence = <b id="prec-pv">30</b>%
      <input type="range" id="prec-p" min="5" max="95" step="1" value="30" style="width:180px; vertical-align:middle"></label>
    <span>
      <button type="button" data-n="100">n = 100</button>
      <button type="button" data-n="400">n = 400</button>
      <button type="button" data-n="1600">n = 1600</button>
    </span>
  </div>
  <svg id="prec-svg" viewBox="0 0 900 330" style="width:100%; height:auto; display:block" role="img" aria-label="Margin of error falls as sample size grows"></svg>
  <div id="prec-out" style="min-height:3em"></div>
  <div style="font-size:15px; color:#555">Simple random sample. 95% confidence interval from the normal approximation: margin = 1.96 x square root of p(1 - p) / n.</div>
</div>
<script>
(function () {
  var NS = [10, 15, 20, 30, 40, 50, 75, 100, 150, 200, 300, 400, 600, 800, 1000, 1600, 2000, 3000];
  var sl = document.getElementById('prec-n'), pl = document.getElementById('prec-p');
  var nv = document.getElementById('prec-nv'), pv = document.getElementById('prec-pv');
  var svg = document.getElementById('prec-svg'), out = document.getElementById('prec-out');
  if (!sl) { return; }
  var BLUE = '#0072B2', ORANGE = '#D55E00', GREY = '#888', INK = '#222';
  var L = 60, R = 860, TOP = 150, BOT = 300, MAXM = 35;
  function moe(n, p) { return 1.96 * Math.sqrt(p * (1 - p) / n) * 100; }
  function xn(n) { return L + (R - L) * (Math.log(n) - Math.log(10)) / (Math.log(3000) - Math.log(10)); }
  function ym(m) { return BOT - (BOT - TOP) * m / MAXM; }
  function xb(v) { return L + (R - L) * v; }
  function f1(v) { return v.toFixed(1); }
  function txt(x, y, s, anchor, size, fill) {
    return '<text x="' + x + '" y="' + y + '" text-anchor="' + (anchor || 'start') + '" font-size="' + (size || 16) + '" fill="' + (fill || INK) + '">' + s + '</text>';
  }
  function draw() {
    var n = NS[+sl.value], pp = +pl.value, p = pp / 100, m = moe(n, p);
    var lo = Math.max(0, pp - m), hi = Math.min(100, pp + m);
    nv.textContent = n; pv.textContent = pp;
    var s = '';
    /* interval bar */
    s += txt(L, 28, 'Where the true prevalence could be, given one sample of n = ' + n, 'start', 17);
    s += '<line x1="' + xb(0) + '" y1="75" x2="' + xb(1) + '" y2="75" stroke="' + GREY + '" stroke-width="2"/>';
    for (var t = 0; t <= 100; t += 25) {
      s += '<line x1="' + xb(t / 100) + '" y1="70" x2="' + xb(t / 100) + '" y2="80" stroke="' + GREY + '"/>';
      s += txt(xb(t / 100), 100, t + '%', 'middle', 14, GREY);
    }
    s += '<line x1="' + xb(lo / 100) + '" y1="75" x2="' + xb(hi / 100) + '" y2="75" stroke="' + ORANGE + '" stroke-width="9"/>';
    s += '<circle cx="' + xb(p) + '" cy="75" r="7" fill="' + BLUE + '" stroke="#fff" stroke-width="2"/>';
    s += txt(xb(lo / 100) - 6, 52, f1(lo) + '%', 'end', 15, INK);
    s += txt(xb(hi / 100) + 6, 52, f1(hi) + '%', 'start', 15, INK);
    /* margin of error curve */
    s += txt(L, 138, 'Margin of error (plus or minus, percentage points)', 'start', 16);
    for (var y = 0; y <= 30; y += 10) {
      s += '<line x1="' + L + '" y1="' + ym(y) + '" x2="' + R + '" y2="' + ym(y) + '" stroke="#ddd"/>';
      s += txt(L - 8, ym(y) + 5, y, 'end', 14, GREY);
    }
    [10, 30, 100, 300, 1000, 3000].forEach(function (v) {
      s += '<line x1="' + xn(v) + '" y1="' + BOT + '" x2="' + xn(v) + '" y2="' + (BOT + 6) + '" stroke="' + GREY + '"/>';
      s += txt(xn(v), BOT + 22, v, 'middle', 14, GREY);
    });
    s += txt((L + R) / 2, BOT + 44, 'Sample size n (log scale)', 'middle', 16);
    var d = '';
    for (var i = 0; i <= 120; i++) {
      var nn = Math.exp(Math.log(10) + (Math.log(3000) - Math.log(10)) * i / 120);
      d += (i ? 'L' : 'M') + xn(nn).toFixed(1) + ' ' + ym(moe(nn, p)).toFixed(1);
    }
    s += '<path d="' + d + '" fill="none" stroke="' + BLUE + '" stroke-width="3"/>';
    s += '<line x1="' + xn(n) + '" y1="' + ym(m) + '" x2="' + xn(n) + '" y2="' + BOT + '" stroke="' + ORANGE + '" stroke-dasharray="5 4"/>';
    s += '<line x1="' + L + '" y1="' + ym(m) + '" x2="' + xn(n) + '" y2="' + ym(m) + '" stroke="' + ORANGE + '" stroke-dasharray="5 4"/>';
    s += '<circle cx="' + xn(n) + '" cy="' + ym(m) + '" r="8" fill="' + ORANGE + '" stroke="#fff" stroke-width="2"/>';
    s += txt(xn(n) + 14, ym(m) - 10, '±' + f1(m), 'start', 17, INK);
    svg.innerHTML = s;
    var n4 = n * 4, m4 = moe(n4, p);
    out.innerHTML = 'n = <b>' + n + '</b>, true prevalence ' + pp + '%: the 95% interval is <b>' + f1(lo) + '% to ' + f1(hi) +
      '%</b> (margin ±' + f1(m) + ' points). With 4 times the sample (n = ' + n4 + ') the margin is ±' + f1(m4) +
      ' points, about half.';
  }
  sl.addEventListener('input', draw);
  pl.addEventListener('input', draw);
  var bs = document.querySelectorAll('#prec button[data-n]');
  for (var k = 0; k < bs.length; k++) {
    bs[k].addEventListener('click', function () {
      sl.value = NS.indexOf(+this.getAttribute('data-n')); draw();
    });
  }
  draw();
})();
</script>
```
