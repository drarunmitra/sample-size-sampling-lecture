```{=html}
<div id="sr" data-prevent-swipe style="font-size:19px; line-height:1.3">
  <div style="margin-bottom:4px">
    <button type="button" id="sr-b200" style="font-size:18px; padding:5px 12px">Run 200 samples per method</button>
    <button type="button" id="sr-b1000" style="font-size:18px; padding:5px 12px">Run 1000</button>
    <span style="font-size:16px; color:#555">&nbsp; Each bar chart counts the sample estimates. Dashed line = true value (30%).</span>
  </div>
  <svg id="sr-svg" viewBox="0 0 960 300" style="width:100%; height:auto; display:block" role="img" aria-label="Five histograms of sample estimates, one per sampling method"></svg>
  <div id="sr-out" style="min-height:2.6em; margin-top:10px"></div>
</div>
<script>
(function () {
  var svg = document.getElementById('sr-svg'), out = document.getElementById('sr-out');
  if (!svg || !window.SM) { return; }
  var BLUE = '#0072B2', ORANGE = '#D55E00', GREY = '#888', INK = '#222';
  var LO = 10, HI = 60, BIN = 2, PW = 160, BASE = 215, H = 165;
  function txt(x, y, s, anchor, size, fill, weight) {
    return '<text x="' + x + '" y="' + y + '" text-anchor="' + (anchor || 'start') + '" font-size="' + (size || 13) + '" fill="' + (fill || INK) + '"' + (weight ? ' font-weight="' + weight + '"' : '') + '>' + s + '</text>';
  }
  function px(v, ox) { return ox + PW * (v - LO) / (HI - LO); }
  function panelFrame(m, ox, stats) {
    var s = '<line x1="' + ox + '" y1="' + BASE + '" x2="' + (ox + PW) + '" y2="' + BASE + '" stroke="' + GREY + '"/>';
    [10, 30, 50].forEach(function (t) {
      s += '<line x1="' + px(t, ox) + '" y1="' + BASE + '" x2="' + px(t, ox) + '" y2="' + (BASE + 5) + '" stroke="' + GREY + '"/>';
      s += txt(px(t, ox), BASE + 20, t + '%', 'middle', 13, GREY);
    });
    s += '<line x1="' + px(SM.truePct, ox) + '" y1="' + (BASE - H - 8) + '" x2="' + px(SM.truePct, ox) + '" y2="' + BASE + '" stroke="' + ORANGE + '" stroke-width="2" stroke-dasharray="5 4"/>';
    s += txt(ox + PW / 2, BASE + 44, m.name, 'middle', 16, INK, '700');
    if (stats) {
      s += txt(ox + PW / 2, BASE + 63, 'average ' + stats.mean.toFixed(1) + '%', 'middle', 14);
      s += txt(ox + PW / 2, BASE + 81, 'spread (SD) ' + stats.sd.toFixed(1), 'middle', 14);
    }
    return s;
  }
  function run(reps) {
    var results = SM.methods.map(function (m) {
      var est = [], k;
      for (k = 0; k < reps; k++) { est.push(SM.draw(m.id).pct); }
      var mean = est.reduce(function (a, b) { return a + b; }, 0) / reps;
      var sd = Math.sqrt(est.reduce(function (a, b) { return a + Math.pow(b - mean, 2); }, 0) / (reps - 1));
      var nb = (HI - LO) / BIN, bins = [];
      for (k = 0; k < nb; k++) { bins.push(0); }
      est.forEach(function (v) { var b = Math.floor((Math.min(Math.max(v, LO), HI - 0.001) - LO) / BIN); bins[b]++; });
      return { m: m, mean: mean, sd: sd, bins: bins };
    });
    var maxc = 0;
    results.forEach(function (r) { r.bins.forEach(function (c) { if (c > maxc) { maxc = c; } }); });
    var s = '';
    results.forEach(function (r, i) {
      var ox = 12 + i * 190;
      s += panelFrame(r.m, ox, r);
      var bw = PW / r.bins.length;
      r.bins.forEach(function (c, b) {
        if (!c) { return; }
        var h = H * c / maxc;
        s += '<rect x="' + (ox + b * bw + 0.5) + '" y="' + (BASE - h) + '" width="' + (bw - 1) + '" height="' + h + '" fill="' + BLUE + '"/>';
      });
    });
    svg.innerHTML = s;
    out.innerHTML = 'Each method was run <b>' + reps + '</b> times, 100 households each time. Look at two things: where the bars <b>centre</b> (is it on the dashed line?) and how <b>wide</b> they are.';
  }
  var s0 = '';
  SM.methods.forEach(function (m, i) { s0 += panelFrame(m, 12 + i * 190, null); });
  svg.innerHTML = s0;
  out.textContent = 'Press the button to repeat each method many times.';
  document.getElementById('sr-b200').addEventListener('click', function () { run(200); });
  document.getElementById('sr-b1000').addEventListener('click', function () { run(1000); });
})();
</script>
```
