```{=html}
<div id="sd" data-prevent-swipe style="display:flex; gap:22px; align-items:flex-start; font-size:19px; line-height:1.3">
  <div style="flex:0 0 45%">
    <svg id="sd-svg" viewBox="0 0 330 345" style="width:100%; height:auto; display:block" role="img" aria-label="Map of 400 simulated households with a sample highlighted"></svg>
    <div style="font-size:14px; color:#555">Simulated village. Orange = has the condition. Ring = chosen for the sample. In real life you cannot see the orange dots.</div>
  </div>
  <div style="flex:1 1 auto">
    <div id="sd-btns" style="display:flex; flex-direction:column; gap:6px; margin-bottom:10px"></div>
    <div id="sd-how" style="font-size:17px; color:#444; min-height:3.6em"></div>
    <div id="sd-out" style="margin-top:8px; min-height:5em"></div>
  </div>
</div>
<script>
(function () {
  var svg = document.getElementById('sd-svg'), box = document.getElementById('sd-btns');
  var how = document.getElementById('sd-how'), out = document.getElementById('sd-out');
  if (!svg || !window.SM) { return; }
  var BLUE = '#0072B2', ORANGE = '#D55E00', GREY = '#bbb', INK = '#222';
  var X0 = 36, Y0 = 44, S = 14, current = null, last = null;
  function txt(x, y, s, anchor, size, fill) {
    return '<text x="' + x + '" y="' + y + '" text-anchor="' + (anchor || 'start') + '" font-size="' + (size || 13) + '" fill="' + (fill || INK) + '">' + s + '</text>';
  }
  function render() {
    var s = '';
    s += '<rect x="2" y="' + (Y0 - 8) + '" width="18" height="' + (20 * S + 8) + '" fill="#999"/>';
    s += txt(2, Y0 - 14, 'Road', 'start', 13);
    s += txt(X0 + 5 * S, 20, 'Area A (45% have it)', 'middle', 13);
    s += txt(X0 + 15 * S, 20, 'Area B (15% have it)', 'middle', 13);
    s += '<line x1="' + (X0 + 10 * S - S / 2) + '" y1="26" x2="' + (X0 + 10 * S - S / 2) + '" y2="' + (Y0 + 20 * S) + '" stroke="#555" stroke-dasharray="4 3"/>';
    var chosen = {}, blocks = {};
    if (last) {
      last.idx.forEach(function (i) { chosen[i] = 1; });
      last.blocks.forEach(function (b) { blocks[b] = 1; });
    }
    for (var br = 0; br < 4; br++) {
      for (var bc = 0; bc < 4; bc++) {
        var on = blocks[br * 4 + bc];
        s += '<rect x="' + (X0 + bc * 5 * S - S / 2 + 1) + '" y="' + (Y0 + br * 5 * S - S / 2 + 1) + '" width="' + (5 * S - 2) + '" height="' + (5 * S - 2) +
          '" fill="' + (on ? '#fff3cc' : 'none') + '" stroke="' + (on ? INK : '#ddd') + '" stroke-width="' + (on ? 2 : 1) + '"/>';
      }
    }
    SM.cells.forEach(function (c) {
      var cx = X0 + c.c * S, cy = Y0 + c.r * S, has = SM.pos[c.i] === 1, ch = !!chosen[c.i];
      s += '<circle cx="' + cx + '" cy="' + cy + '" r="4.6" fill="' + (has ? ORANGE : GREY) + '"' +
        (ch ? ' stroke="' + INK + '" stroke-width="2"' : (last ? ' opacity="0.45"' : '')) + '/>';
    });
    svg.innerHTML = s;
  }
  function pick(id) {
    current = id;
    last = SM.draw(id);
    var m = SM.methods.filter(function (x) { return x.id === id; })[0];
    how.textContent = m.how;
    out.innerHTML = '<b>' + m.name + ':</b> ' + last.hits + ' of ' + last.idx.length + ' chosen households have the condition.<br>' +
      'Sample estimate: <b style="color:' + ORANGE + '">' + last.pct.toFixed(0) + '%</b>. True value: <b>' + SM.truePct.toFixed(0) + '%</b>.<br>' +
      '<span style="font-size:15px; color:#555">Click again for a new sample.</span>';
    var bs = box.querySelectorAll('button');
    for (var k = 0; k < bs.length; k++) {
      var on = bs[k].getAttribute('data-id') === id;
      bs[k].style.fontWeight = on ? '700' : '400';
      bs[k].style.borderColor = on ? INK : '#aaa';
      bs[k].style.background = on ? '#e8f1f8' : '#f4f4f4';
    }
    render();
  }
  SM.methods.forEach(function (m) {
    var b = document.createElement('button');
    b.type = 'button'; b.setAttribute('data-id', m.id);
    b.textContent = 'Draw: ' + m.name;
    b.style.cssText = 'font-size:18px; padding:5px 10px; text-align:left; border:2px solid #aaa; border-radius:4px; background:#f4f4f4; cursor:pointer';
    b.addEventListener('click', function () { pick(m.id); });
    box.appendChild(b);
  });
  how.textContent = 'Choose a method. Each one picks 100 of the 400 households.';
  render();
})();
</script>
```
